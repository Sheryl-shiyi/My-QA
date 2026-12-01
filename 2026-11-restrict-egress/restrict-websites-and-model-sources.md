# Can we stop OpenShift AI users from reaching a website, a registry or Hugging Face?

**Applies to:** Red Hat OpenShift AI 3.5 Self-Managed. The OpenShift links point to OpenShift Container Platform 4.20, and the cluster must use the default OVN-Kubernetes network plugin.

Yes, but the controls live in OpenShift, not in OpenShift AI. OpenShift AI has no setting that blocks a URL or a registry. Its closest options, disabling a connection type or a model catalog source, only change what the dashboard offers. The documentation describes the connection webhook validation as ["advisory, not restrictive"](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_on_projects/using-connections_projects#using-connections-api_projects), so a user can still create the same connection through the API.

Which OpenShift control you need depends on **where the download happens**:

| Where the download happens | Examples | Control | Scope |
|---|---|---|---|
| Inside a pod in the user's project | Code in a workbench (`huggingface_hub`, `curl`, `pip`), pipeline steps, and the model download KServe runs when a deployment starts from an `hf://` or `https://` location | [EgressFirewall](#block-a-website-or-hugging-face-with-an-egressfirewall) | One project |
| On the node, by the container runtime (CRI-O) | `oci://` models (ModelCar), and every other container image | [Image registry sources](#block-a-registry-with-image-registry-sources) | Whole cluster |

So a website and Hugging Face are both jobs for the EgressFirewall, and a model registry is a job for image registry sources. Neither control can tell users apart: an EgressFirewall applies to everyone working in a project, and registry sources apply to the whole cluster. If some users need access and others don't, put them in different projects.

## Block a website or Hugging Face with an EgressFirewall

An [EgressFirewall](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/network_security/egress-firewall) is a per-project list of Allow and Deny rules for traffic leaving the cluster. Rules match a DNS name (`dnsName`) or an IP range (`cidrSelector`), optionally with ports, and the first matching rule wins. Each project can have one EgressFirewall object, named `default`, holding up to 8,000 rules. Creating, editing and deleting it are cluster administrator tasks, so the admins of a data science project cannot remove it.

A deny list for one project:

```yaml
apiVersion: k8s.ovn.org/v1
kind: EgressFirewall
metadata:
  name: default
  namespace: my-ds-project
spec:
  egress:
  # A website
  - {type: Deny, to: {dnsName: blocked-site.example.com}}
  # Hugging Face Hub: every download starts here, then redirects to the hosts below
  - {type: Deny, to: {dnsName: huggingface.co}}
  - {type: Deny, to: {dnsName: hf.co}}
  - {type: Deny, to: {dnsName: huggingface.com}}
  # Hugging Face storage and CDN hosts
  - {type: Deny, to: {dnsName: cas-server.xethub.hf.co}}
  - {type: Deny, to: {dnsName: cas-server.xethub-eu.hf.co}}
  - {type: Deny, to: {dnsName: transfer.xethub.hf.co}}
  - {type: Deny, to: {dnsName: transfer.xethub-eu.hf.co}}
  - {type: Deny, to: {dnsName: cdn-lfs.hf.co}}
  - {type: Deny, to: {dnsName: cdn-lfs-us-1.hf.co}}
  - {type: Deny, to: {dnsName: cdn-lfs-eu-1.hf.co}}
  - {type: Deny, to: {dnsName: us.aws.cdn.hf.co}}
  - {type: Deny, to: {dnsName: us.gcp.cdn.hf.co}}
```

Apply it with `oc apply -f egressfirewall.yaml`, then check it with `oc get egressfirewall -n my-ds-project`. The Hugging Face hostnames come from Hugging Face's own [firewall guidance](https://huggingface.co/docs/hub/en/models-downloading) and its machine-readable list at `https://huggingface.co/.well-known/meta.json`, which also names regional CDN hosts. The Hub entries do most of the work, because standard clients cannot start a download without them. The storage and CDN entries close the gap for anyone who already holds a direct file URL.

If you'd rather allow only what's approved, which is more robust, invert the list and end it with a catch-all Deny:

```yaml
  egress:
  - {type: Allow, to: {cidrSelector: 10.0.0.0/8}}        # your internal networks: API server, S3, Git, package mirror
  - {type: Allow, to: {dnsName: registry.example.com}}
  - {type: Deny,  to: {cidrSelector: 0.0.0.0/0}}
```

A Deny on `0.0.0.0/0` also blocks the Kubernetes API server unless an earlier rule allows it, so test the allow list against a real workbench and pipeline before you roll it out.

### Things to plan for

- **No wildcards on production clusters.** A rule such as `*.hf.co` needs the DNS name resolver feature, which is Technology Preview and only available through the `TechPreviewNoUpgrade` feature set. That feature set permanently prevents cluster upgrades, so list the exact hostnames instead.
- **DNS rules suit stable addresses.** OpenShift resolves each name to IP addresses and refreshes them periodically, and the documentation recommends DNS rules only for domains whose IP addresses change infrequently. CDN hostnames change often and share addresses with other sites, so a rule can briefly lag behind a change, or also affect another site on the same CDN address.
- **A deny list only blocks what it names.** Clients can point at a third-party mirror with `HF_ENDPOINT`, and Hugging Face adds hostnames over time. If the requirement is strict, use the allow list above.
- **Leave the shared AWS hostnames alone.** Hugging Face's list includes `s3.us-east-1.amazonaws.com` and `s3.eu-west-3.amazonaws.com`. Those are shared AWS S3 endpoints, and denying them breaks any other S3 access in those regions.
- **Every new project needs its own EgressFirewall.** Users create their own data science projects, so automate it: for example, a GitOps or Red Hat Advanced Cluster Management policy that targets namespaces labelled `opendatahub.io/dashboard=true`, or the project request template.
- **Other namespaces that download models need one too.** If you use Model Cache (Technology Preview), its download jobs run in the `kserve-localmodel-jobs` namespace, not in the user's project.
- **Some OpenShift AI features use Hugging Face inside the project.** Blocking it also stops precise prefix caching for llm-d, whose tokenizer downloads at startup, and LMEval jobs that allow online access. That's usually the point, but worth telling users.
- **Known bypasses.** Anyone who can create a Route can point it at a forbidden destination, and pods on the host network are not covered. Ordinary users run under the `restricted-v2` security context constraint, which does not allow host networking.

### Alternatives and complements

| Option | When to use it | Limitation |
|---|---|---|
| [AdminNetworkPolicy](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/network_security/admin-network-policy) | You want one cluster-scoped policy that covers every project automatically, including new ones, and that project admins cannot override. Generally available since OpenShift 4.16. | [No DNS names](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/network_security/network-policy-apis), only IP ranges. It works best as "deny all egress except the corporate proxy and internal networks". |
| [NetworkPolicy](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/network_security/network-policy) | We wouldn't use it for this. | Project admins can edit and delete it, and it has no DNS names either. |
| Corporate proxy or perimeter firewall | You already have one, and want suffix matching on `hf.co` and `huggingface.co`, which Hugging Face recommends because it covers future hosts too. | A proxy only enforces anything if pods cannot go around it, so pair it with an EgressFirewall or AdminNetworkPolicy that denies direct egress. |

## Block a registry with image registry sources

`oci://` models are packaged as container images (ModelCar), and the node's container runtime pulls them, using the cluster's global pull secret or the deployment's image pull secret. That pull runs in the node's host network, which an EgressFirewall does not cover. To block a registry, configure the cluster-wide [image settings](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/images/image-configuration-classic) instead.

Check what is already set, because you cannot combine a block list with an allow list:

```bash
oc get image.config.openshift.io/cluster -o jsonpath='{.spec.registrySources}'
```

Then add the registries to block:

```yaml
# oc edit image.config.openshift.io/cluster
apiVersion: config.openshift.io/v1
kind: Image
metadata:
  name: cluster
spec:
  registrySources:
    blockedRegistries:
    - docker.io
    - ghcr.io/some-org      # an entry can be a whole registry or a single organisation or repository
```

You can choose a block list or an allow list, not both:

| | `blockedRegistries` | `allowedRegistries` |
|---|---|---|
| Behaviour | Rejects pulls from the listed registries and allows everything else. | Allows pulls only from the listed registries. |
| Good for | Blocking one specific registry, as asked. | Strict governance, such as "models only from our internal registry". |
| Watch for | Do not add `registry.redhat.io` or `quay.io`, or platform pods will fail. | You must list everything the cluster needs, including `registry.redhat.io`, `quay.io`, the internal image registry and any mirrors. Anything missing fails to pull. |

If the real goal is "models only from our own registry", we'd use `allowedRegistries` with your internal registry plus the platform registries, rather than chasing individual public registries with a block list.

### Things to plan for

- **It's cluster-wide.** It cannot be scoped to OpenShift AI projects, and it applies to every image, including workbench images and serving runtimes.
- **The rollout touches every node.** The Machine Config Operator cordons each node, restarts CRI-O and uncordons it, without rebooting. Some changes also drain the node; allow-list changes don't, so schedule block-list changes in a maintenance window. Watch progress with `oc get mcp` until every pool shows `UPDATED=True`.
- **Pods can still fetch OCI artifacts themselves.** Code in a workbench using tools such as `skopeo` or `oras`, or the model registry job that downloads a model and pushes it as a ModelCar image, runs as pod traffic. Add the registry's hostname to the project's EgressFirewall as well.

## Read more

- [Configuring an egress firewall for a project](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/network_security/egress-firewall) — rule syntax, DNS name behaviour and limitations
- [AdminNetworkPolicy](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/network_security/admin-network-policy) and [network policy APIs compared](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/network_security/network-policy-apis) — includes the table showing DNS name peers are not supported
- [Image configuration resources](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/images/image-configuration-classic) — `blockedRegistries`, `allowedRegistries` and how the Machine Config Operator applies them
- [Configuring the cluster-wide proxy](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/configuring_network_settings/enable-cluster-wide-proxy)
- [Using OCI containers for model storage](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/deploying_models/deploying-models_rhoai-user#using-oci-containers-for-model-storage_rhoai-user) — how ModelCar deployments work in OpenShift AI
- [Downloading models behind a proxy or firewall (Hugging Face)](https://huggingface.co/docs/hub/en/models-downloading) — the hostnames Hugging Face downloads use
- [Using the AdminNetworkPolicy API to secure OpenShift cluster networking (Red Hat blog)](https://www.redhat.com/en/blog/using-adminnetworkpolicy-api-to-secure-openshift-cluster-networking)
