# 2. Certificates and internal CA

**Applies to:** Red Hat OpenShift AI (RHOAI) 3.5 Self-Managed, generative AI components. OpenShift links point to OpenShift Container Platform 4.20.

---

## 2.1 What is the recommended way to distribute a custom root CA to all components in OpenShift AI? How does it interact with the cluster-wide trusted CA and `trustedCABundle`/`customCABundle` in DSCInitialization?

**Short answer:** Add your internal root CA, plus any intermediates your servers don't send, to the OpenShift cluster-wide trusted CA bundle, and keep `spec.trustedCABundle.managementState: Managed` in the DSCInitialization. Red Hat OpenShift AI then copies that trust into every data science project. Use `customCABundle` only for CAs that OpenShift AI workloads should trust but the rest of the cluster should not.

### How the pieces fit together

1. **OpenShift.** `proxy/cluster` `spec.trustedCA` references a ConfigMap in `openshift-config`. The Cluster Network Operator (CNO) merges it with the RHCOS system CAs and injects the result into every ConfigMap labelled `config.openshift.io/inject-trusted-cabundle: "true"`. The same bundle is added to the node trust store, so CRI-O trusts it when pulling images.
2. **OpenShift AI.** With `managementState: Managed`, the RHOAI Operator creates a ConfigMap named `odh-trusted-ca-bundle` in every non-reserved namespace, carrying that label. This covers all data science projects and `redhat-ods-applications`, but not `default`, `openshift`, `openshift-*` or `kube-*`.
3. **The result** is one ConfigMap per namespace with two keys:

| Key | Written by | Contains |
|---|---|---|
| `ca-bundle.crt` | Cluster Network Operator | RHCOS system CAs plus the cluster-wide `trustedCA`, which is where your internal root lands if you follow the recommendation |
| `odh-ca-bundle.crt` | RHOAI Operator | The PEM content of `spec.trustedCABundle.customCABundle` |

4. **Each component** then decides whether to mount that ConfigMap. Having it in a namespace doesn't mean every pod trusts it; see 2.2.

### Why we recommend the cluster-wide bundle

- **Some components read only `ca-bundle.crt`.** NeMo Guardrails, for example, doesn't pick up `odh-ca-bundle.crt` without extra configuration, so a CA placed only in `customCABundle` doesn't reach it.
- **It covers trust outside OpenShift AI too:** image pulls from an internal registry (including OCI ModelCar model images) and the OpenShift platform components.
- **Some namespaces never receive `odh-trusted-ca-bundle`.** `openshift-ingress` is one of them, and the Gateway API gateways run there.

### Steps

```bash
# 1. Check whether the cluster already references a trusted CA ConfigMap
#    (often user-ca-bundle, created at install time from additionalTrustBundle)
oc get proxy/cluster -o jsonpath='{.spec.trustedCA.name}{"\n"}'

# 2a. If a name comes back, append your root CA to the ca-bundle.crt key of that ConfigMap.
# 2b. If nothing comes back, create a ConfigMap and point the proxy at it:
oc create configmap custom-ca -n openshift-config \
  --from-file=ca-bundle.crt=internal-root-ca.pem
oc patch proxy/cluster --type=merge \
  -p '{"spec":{"trustedCA":{"name":"custom-ca"}}}'

# 3. Confirm that OpenShift AI distributes the bundle
oc get dscinitialization default-dsci \
  -o jsonpath='{.spec.trustedCABundle.managementState}{"\n"}'      # expect: Managed
oc get configmap odh-trusted-ca-bundle -n <project> \
  -o jsonpath='{.data.ca-bundle\.crt}' | grep -c 'BEGIN CERTIFICATE'
```

Changing `trustedCA` rolls the new trust out to every node through the Machine Config Operator, so plan it like any other node configuration change.

The DSCInitialization stays at its default, with `customCABundle` reserved for CAs you want to scope to OpenShift AI:

```yaml
apiVersion: dscinitialization.opendatahub.io/v2
kind: DSCInitialization
metadata:
  name: default-dsci
spec:
  trustedCABundle:
    managementState: Managed
    customCABundle: |        # optional: CAs to trust only inside OpenShift AI
      -----BEGIN CERTIFICATE-----
      ...
      -----END CERTIFICATE-----
```

| `managementState` | What the RHOAI Operator does |
|---|---|
| `Managed` (default on new installs) | Creates and updates `odh-trusted-ca-bundle` in every non-reserved namespace, including namespaces created later. Reverts manual edits to `odh-ca-bundle.crt`. |
| `Unmanaged` | Leaves existing ConfigMaps alone and creates none in new namespaces. Intended for organisations that distribute trust with their own automation. |
| `Removed` | Deletes the ConfigMap from every namespace. This is the state after an upgrade from 2.7 or earlier, so check it on upgraded clusters. |

### Things to know

- **Opting out a namespace:** `oc annotate ns <namespace> security.opendatahub.io/inject-trusted-ca-bundle=false` removes the ConfigMap from that namespace only.
- **Validation:** a webhook checks `customCABundle` and accepts only PEM `CERTIFICATE` blocks. AI pipelines in FIPS mode also reject certificates signed with MD5 or using RSA keys shorter than 2048 bits.
- **Restarts:** pods read the bundle when they start. Restart existing workbenches and other long-running workloads after you change it.

**Learn more:**
- Work with certificates: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/installing_and_uninstalling_openshift_ai_self-managed/working-with-certificates_certs (the two options, the `managementState` values and the per-namespace opt-out)
- Adding certificates to a cluster-wide CA bundle: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/installing_and_uninstalling_openshift_ai_self-managed/working-with-certificates_certs#adding-certificates-to-a-cluster-ca-bundle_certs
- Adding certificates to a custom CA bundle: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/installing_and_uninstalling_openshift_ai_self-managed/working-with-certificates_certs#adding-certificates-to-a-custom-ca-bundle_certs
- Managing certificates without the Operator: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/installing_and_uninstalling_openshift_ai_self-managed/working-with-certificates_certs#managing-certificates-without-the-operator_certs
- Configuring a custom PKI (OpenShift 4.20): https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/configuring_network_settings/configuring-a-custom-pki (how `trustedCA` is merged and injected into labelled ConfigMaps)

---

## 2.2 Which components actually carry the injected CA bundle into their pods, and which do not?

**Short answer:** Not all of them. The RHOAI Operator puts the bundle in every project, but each component decides whether to mount it:

- **Automatically:** the dashboard, workbenches, AI pipelines, MLflow and LM-Eval jobs.
- **Only the cluster-wide part (`ca-bundle.crt`):** NeMo Guardrails.
- **Only with an explicit reference:** the model registry database connection, and some Technology Preview components.
- **For S3 model downloads only:** the KServe storage initializer.
- **Not at all:** the model server containers and llm-d, EvalHub jobs, Models-as-a-Service and the model catalog.


| Component | Uses the bundle? | How |
|---|---|---|
| **Dashboard**, including the back ends for Gen AI studio and playground, MaaS, EvalHub, MLflow and model registry pages | Yes, both keys | Mounted into the dashboard pod and into each page's back-end pod |
| **Workbenches** | Yes, both keys | Combined bundle at `/etc/pki/tls/custom-certs/ca-bundle.crt`, which also includes the OpenShift service CA. `SSL_CERT_FILE`, `REQUESTS_CA_BUNDLE`, `PIP_CERT` and `GIT_SSL_CAINFO` point to it. Restart existing workbenches after a change. |
| **AI pipelines** (pipeline server and step pods) | Yes, both keys | Merged into `dsp-trusted-ca-<name>`. Step pods get `REQUESTS_CA_BUNDLE`, `AWS_CA_BUNDLE` and `SSL_CERT_FILE`. Add more CAs with `spec.apiServer.cABundle`. |
| **MLflow** server | Yes, both keys | Combined bundle. Sets `SSL_CERT_FILE`, `REQUESTS_CA_BUNDLE`, `AWS_CA_BUNDLE` and `PGSSLROOTCERT`. Add more CAs with `spec.caBundleConfigMap` (see 4.4). |
| **LM-Eval** jobs | Yes, for HTTPS model URLs | Merged bundle, with `REQUESTS_CA_BUNDLE` set. |
| **NeMo Guardrails** | Partly: `ca-bundle.crt` only | Loads `ca-bundle.crt` and the OpenShift service CA when the pod starts. To add CAs from `customCABundle` or any other ConfigMap, use `spec.caBundleConfig`. In 3.5, set `configMapName`, `configMapNamespace` and `configMapKeys` explicitly. |
| **Gen AI studio playground server**, Technology Preview | Only on request | Trusts only public CAs unless you reference `odh-trusted-ca-bundle` in its server configuration. |
| **Model registry** (database connection) | Only on request | When you create the registry, choose the cluster-wide bundle, the OpenShift AI bundle or your own ConfigMap. |
| **KServe model download** (storage initializer) | S3 only | For S3 connections with an `https://` endpoint, the storage initializer gets a merged bundle (`odh-kserve-custom-ca-bundle`) through `AWS_CA_BUNDLE`. Downloads from `https://` or `hf://` locations don't use it in 3.5. OCI ModelCar images are pulled by the node, so they use the node trust store. |
| **vLLM and other KServe model server containers, llm-d router and scheduler** | No | Their internal TLS uses certificates from the OpenShift service CA. The model server itself rarely makes outbound TLS calls, because the storage initializer downloads the model. |
| **EvalHub** (API server and evaluation jobs), GA | No | See 2.3. |
| **Models-as-a-Service** (`maas-api`, external model routing) | No | `maas-api` trusts the system CAs plus the OpenShift service CA. External model routing has no CA setting. |
| **Model catalog** | No | Hugging Face catalog sources need direct internet access. |
| **MCP servers** (MCP lifecycle operator) | No | Mount a CA yourself through the `MCPServer` storage and environment fields. |
| **Platform gateway** (`kube-auth-proxy`) calling your OIDC provider | No | Has its own setting: `GatewayConfig` `spec.providerCASecretName`. |
| **FMS Guardrails Orchestrator** (deprecated in 3.5) | No | OpenShift service CA plus `spec.tlsSecrets`. |

### What this means with an internal CA

- **Works once the root is in the cluster-wide bundle:**
  - notebooks and pipelines calling internal services
  - MLflow to PostgreSQL and S3
  - the dashboard back ends
  - NeMo Guardrails calling an LLM
  - model downloads from internal S3
- **Needs extra configuration:**
  - EvalHub evaluation jobs (2.3)
  - the model registry database connection
  - NeMo Guardrails, for CAs that are only in `customCABundle`
- **No custom CA support in 3.5:**
  - Model downloads from an internal HTTPS server or Hugging Face mirror. Use S3 or OCI ModelCar images instead.
  - MaaS external models whose provider endpoint uses an internal CA.
  - The model catalog's Hugging Face sources.

**Learn more:**
- Work with certificates: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/installing_and_uninstalling_openshift_ai_self-managed/working-with-certificates_certs (includes the per-component sections for workbenches and pipelines)
- Configuring a certificate for workbenches: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/installing_and_uninstalling_openshift_ai_self-managed/working-with-certificates_certs#configuring-a-certificate-for-workbenches_certs
- Configuring a certificate for pipelines: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/installing_and_uninstalling_openshift_ai_self-managed/working-with-certificates_certs#configuring-a-certificate-for-pipelines_certs
- NeMo Guardrails custom resource reference: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/enabling_ai_safety_with_guardrails/enabling-ai-safety-with-nemo-guardrails_nemo-guardrails#nemo-guardrails-custom-resource-configuration-reference_nemo-guardrails (the `caBundleConfig` field)

---

## 2.3 EvalHub to NeMo Guardrails requires a trusted CA, but it does not seem possible to load a custom CA that the pods then trust. Is there a solution or workaround, or is it a known gap that is on the roadmap?

**Short answer:** It's a known gap in 3.5, and there is a per-job workaround that is available today. EvalHub evaluation jobs don't mount the OpenShift AI CA bundle, so adding your CA to the cluster or to the DSCInitialization doesn't reach them. Instead, put the CA certificates in the Secret the job already uses for model authentication, under the key `ca_cert`.

### Why it fails

- EvalHub (GA) runs each benchmark as a Kubernetes Job in the tenant namespace. All model traffic from the evaluation adapter goes through a proxy sidecar in the job pod, and that sidecar opens the TLS connection to the target, in this case NeMo Guardrails.
- The sidecar trusts only the CAs built into its container image. For model calls, it uses neither `odh-trusted-ca-bundle` nor the OpenShift service CA, and the EvalHub custom resource has no CA field.
- **Mounting the bundle yourself doesn't help either.** Adding `odh-trusted-ca-bundle`, `SSL_CERT_FILE` or `REQUESTS_CA_BUNDLE` to the EvalHub server deployment doesn't reach the calls that matter: they come from the per-job pods, which EvalHub creates for each evaluation and which have no setting for extra volumes or environment variables.
- So any HTTPS target that isn't signed by a public CA fails certificate verification. That includes a Route with a certificate from your internal CA, and an internal Service whose certificate comes from the OpenShift service CA.

### The workaround: a `ca_cert` key in the model auth Secret

If the Secret referenced by `model.auth.secret_ref` contains a `ca_cert` key, the sidecar uses that PEM as its trust store. It **replaces** the built-in CAs instead of adding to them, so include every CA the job needs, including public roots if the job also calls public endpoints such as a hosted judge model.

The CA you need depends on how the job reaches NeMo Guardrails:

| Target URL | Certificate presented | Put in `ca_cert` |
|---|---|---|
| `https://<name>.<namespace>.svc.cluster.local` (authentication enabled; port 443 goes to kube-rbac-proxy) | OpenShift service CA | `service-ca.crt` from the `openshift-service-ca.crt` ConfigMap |
| `https://<route-host>` (the NeMo Guardrails Route) | Default ingress certificate | If you haven't replaced the ingress certificate: the default ingress CA from the `default-ingress-cert` ConfigMap in `openshift-config-managed`. Once it is replaced as in 2.4 |
| `http://<name>.<namespace>.svc.cluster.local` (authentication disabled; port 80) | None | Nothing, but the traffic is neither encrypted nor authenticated |

The simplest bundle that covers all three cases is the cluster-wide bundle plus the service CA:

```bash
NS=<tenant-namespace>

# System CAs + cluster-wide trustedCA (includes your internal root if you followed 2.1)
oc get configmap odh-trusted-ca-bundle -n $NS \
  -o jsonpath='{.data.ca-bundle\.crt}' > evalhub-ca.pem
# OpenShift service CA, for internal *.svc HTTPS endpoints
oc get configmap openshift-service-ca.crt -n $NS \
  -o jsonpath='{.data.service-ca\.crt}' >> evalhub-ca.pem

# The key name must be ca_cert (underscore). Add api-key as well if the target needs one.
oc create secret generic nemo-target -n $NS --from-file=ca_cert=evalhub-ca.pem
```

Then reference the Secret in the job's `model` object:

```json
"model": {
  "url": "https://<nemo-name>.<nemo-namespace>.svc.cluster.local/v1",
  "name": "<model-name>",
  "auth": {
    "secret_ref": "nemo-target"
  }
}
```

### Things to know

- **Authentication.** For an endpoint protected by kube-rbac-proxy, EvalHub can send the job's ServiceAccount token automatically. Grant that ServiceAccount access as described in *Authenticate models with a ServiceAccount token*.
- **The dashboard connection check.** In 3.5 it doesn't read `ca_cert`, so it can report a failure even when the job itself would succeed. Test by submitting a job through the API or SDK.
- **The other direction**, NeMo Guardrails calling its LLM, is configured on the NeMo side with `spec.caBundleConfig` (see 2.2).

### Status and roadmap

- **Documentation:** the `ca_cert` key isn't in the 3.5 product documentation yet. It is described in the Red Hat Developer article listed below.
- **Roadmap:** we have found no published roadmap item for automatic trust of the platform CA bundle on model and guardrails endpoints.
- **Next step:** if automatic CA trust for EvalHub jobs matters to you, you can request it as a feature enhancement (RFE) through a Red Hat support case.

**Learn more:**
- Connect EvalHub to protected production model servers (Red Hat Developer): https://developers.redhat.com/articles/2026/06/23/connect-evalhub-protected-production-model-servers (the `ca_cert` key and how it is mounted)
- Configure API key authentication for model endpoints: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/evaluating_ai_systems/evaluating-llms-with-evalhub_evaluate#evalhub-configure-api-key-authentication_evaluate (the `model.auth.secret_ref` field)
- Authenticate models with a ServiceAccount token: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/evaluating_ai_systems/evaluating-llms-with-evalhub_evaluate#evalhub-authenticate-models-with-serviceaccount-token_evaluate
- Enabling AI safety with NeMo Guardrails: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/enabling_ai_safety_with_guardrails/enabling-ai-safety-with-nemo-guardrails_nemo-guardrails
- How to Submit Feature Enhancements (RFE) Process for Red Hat Products: https://access.redhat.com/solutions/73513 (requesting an enhancement through a support case (Customer Portal login required))

---

## 2.4 How should we handle certificates for exposed endpoints (model serving, gateways, dashboard) when they are signed by our internal CA?

**Short answer:** Replace the OpenShift default ingress certificate with a wildcard certificate for `*.apps.<cluster-domain>` signed by your internal CA. Almost every endpoint OpenShift AI exposes is a Route that presents the default ingress certificate, so this one change covers the dashboard, model serving routes, NeMo Guardrails and EvalHub. The two Gateway API gateways that you create yourself, for llm-d and for Models-as-a-Service, take your certificate in their listener configuration.

| Endpoint | How it is exposed | Certificate clients see | How to use your CA |
|---|---|---|---|
| Dashboard (`https://rh-ai.apps.<cluster-domain>`), including the MLflow UI and API at `/mlflow` | Gateway `data-science-gateway` in `openshift-ingress`, behind a re-encrypt Route (default `OcpRoute` ingress mode) | Default ingress certificate | Replace the default ingress certificate |
| KServe model deployments with an external route | Route created by OpenShift AI | Default ingress certificate | Replace the default ingress certificate |
| llm-d (`LLMInferenceService`) | Gateway `openshift-ai-inference` in `openshift-ingress`, which you create (Helm chart or manually) | The Secret the listener references | Reference your TLS Secret in the listener `certificateRefs` |
| Models-as-a-Service | Gateway `maas-default-gateway` in `openshift-ingress`, which you create | The Secret the listener references | Same as llm-d. The tenant example in the docs references `router-certs-default`; reference your own Secret instead. |
| NeMo Guardrails, EvalHub | Routes | Default ingress certificate | Replace the default ingress certificate |

### Replace the default ingress certificate

This is the standard OpenShift procedure. OpenShift expects the signing root to be in the cluster-wide trusted bundle first (see 2.1).

```bash
# Wildcard certificate for *.apps.<cluster-domain> (full chain) and its key, issued by your internal CA
oc create secret tls custom-ingress-cert -n openshift-ingress \
  --cert=wildcard-apps-fullchain.pem --key=wildcard-apps.key

oc patch ingresscontroller.operator default -n openshift-ingress-operator --type=merge \
  -p '{"spec":{"defaultCertificate":{"name":"custom-ingress-cert"}}}'
```

### Gateways you create (llm-d and MaaS)

Put a certificate from your internal CA in a TLS Secret in `openshift-ingress` and reference it from the HTTPS listener:

```yaml
  listeners:
  - name: https
    protocol: HTTPS
    port: 443
    tls:
      mode: Terminate
      certificateRefs:
      - kind: Secret
        name: inference-gateway-tls     # issued by your internal CA, in openshift-ingress
```

### Automate issuance and rotation with cert-manager

The cert-manager Operator for Red Hat OpenShift is already a prerequisite for OpenShift AI 3.5. A `ClusterIssuer` backed by your internal CA can issue and renew both the ingress certificate and the gateway listener Secrets, and the router and the gateways pick up renewed Secrets without a restart.

### Inside the cluster

- **Internal TLS:** traffic between platform components uses certificates from the OpenShift service CA, which OpenShift creates and rotates automatically. Examples are the gateway to model servers, kube-rbac-proxy sidecars and Authorino. You don't replace these. In-cluster clients that call `https://<service>.<namespace>.svc` directly must trust the service CA; workbenches already do.
- **OIDC provider:** if the dashboard authenticates against an external OIDC provider whose certificate comes from your internal CA, give the platform gateway that CA with `GatewayConfig` `spec.providerCASecretName`. For Models-as-a-Service with external OIDC, tokens are validated by Authorino (part of Red Hat Connectivity Link), which must trust that CA separately. The MaaS documentation doesn't cover this, so see 3.2 (MaaS) and validate it on a test cluster.
- **Clients outside the cluster:** they need your root CA in their trust store, for example `curl --cacert`, or `SSL_CERT_FILE` for Python and the OpenAI SDK.

**Learn more:**
- Replacing the default ingress certificate (OpenShift 4.20): https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/security_and_compliance/configuring-certificates#replacing-default-ingress
- cert-manager Operator for Red Hat OpenShift (OpenShift 4.20): https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/security_and_compliance/cert-manager-operator-for-red-hat-openshift (issuing certificates for the Ingress Controller and routes)
- Configuring a custom CA for the OIDC provider: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/managing_openshift_ai/configuring-external-oidc-provider_managing-rhoai#configuring-custom-ca-certs-oidc_managing-rhoai
- Gateway configuration for llm-d on OpenShift: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/deploy_models_using_distributed_inference_with_llm-d/gateway-discovery-for-llmd_gateway-discovery
- Models-as-a-Service gateway requirements: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/deploy-and-manage-models-as-a-service#maas-gateway-requirements_maas-deploy

