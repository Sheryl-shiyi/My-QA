# 1. Networking and NetworkPolicies

**Applies to:** Red Hat OpenShift AI (RHOAI) 3.5 Self-Managed, generative AI components. OpenShift links point to OpenShift Container Platform 4.20. The answers use the default namespace names (`redhat-ods-applications`, `redhat-ods-operator`, `redhat-ods-monitoring`). Substitute your own if you configured custom namespaces.

---

## 1.1 Is there a documented traffic matrix for OpenShift AI 3.5? We need to know the source, destination, port and protocol for each component, both within and between namespaces.

**Short answer:** No. Red Hat doesn't publish a traffic matrix for RHOAI 3.5. The 3.5 documentation only has port details scattered across individual component guides. The tables below are the most complete substitute we can give: they cover the generative AI scope. They are not a Red Hat-verified matrix, so validate them on a test cluster before you base production policies on them.

### Where things run

| Namespace | What runs there | Created by |
|---|---|---|
| `redhat-ods-operator` | RHOAI Operator | You, when you install the operator |
| `redhat-ods-applications` | Dashboard and its module back ends (Gen AI studio, MaaS, MLflow, EvalHub and model registry pages), KServe and llm-d controllers, `odh-model-controller`, notebook controller, TrustyAI operator (manages EvalHub and NeMo Guardrails), MLflow server, MaaS controller | RHOAI Operator |
| `redhat-ods-monitoring` | RHOAI observability stack (Technology Preview): Prometheus, OpenTelemetry collector `data-science-collector`, Tempo, Thanos Querier, Alertmanager | RHOAI Operator, when monitoring is enabled in the DSCInitialization |
| `rhoai-model-registries` | Model registries and the model catalog | RHOAI Operator |
| `redhat-ai-gateway-infra` | Models-as-a-Service (MaaS) API, `maas-api` | RHOAI Operator |
| `openshift-ingress` | OpenShift router; Gateway API gateways (`data-science-gateway`, plus the two you create: `openshift-ai-inference` for llm-d and `maas-default-gateway` for MaaS); `kube-auth-proxy`; the Gateway API control plane `istiod-openshift-gateway` | OpenShift Ingress Operator, RHOAI Operator, you |
| `kuadrant-system` | Red Hat Connectivity Link (RHCL): Authorino and Limitador | You, when you install RHCL |
| Data science projects | Workbenches, KServe and llm-d model deployments, NeMo Guardrails, EvalHub evaluation jobs, pipelines | Users |
| Your EvalHub namespace | EvalHub server. The docs recommend a dedicated namespace (see 1.5). | You |

### Flow tables

The last column says whether a NetworkPolicy that RHOAI creates already admits the flow at the destination:

- **Yes:** an RHOAI policy allows it.
- **No:** no policy allows it, so under deny-all you add it.
- **Open:** no policy selects the destination today, so it works until you restrict that namespace.
- **No (same namespace):** source and destination are in the same namespace and no RHOAI policy allows it. Under deny-all, an `allow-same-namespace` policy covers it (see 1.7).
- **Egress:** the destination isn't selected by any RHOAI policy (for example the Kubernetes API, DNS, S3 or an external service), so nothing is needed at the destination. If you deny egress, allow it at the source.
- **Not RHOAI-managed:** the destination is an OpenShift component (for example Thanos Querier in `openshift-monitoring`), whose access OpenShift governs.

Some cells add a short qualification in parentheses.

RHOAI 3.5 declares egress rules for only a few pods (see 1.2). If you also deny egress, you must allow the source side of every row as well.

**Platform**

| Source | Destination | Port / protocol | RHOAI policy |
|---|---|---|---|
| Browsers, CLI and SDK clients | Router, then Route `data-science-gateway`, then the `data-science-gateway` pods (`openshift-ingress`) | 443 HTTPS. Re-encrypt Route in the default `OcpRoute` mode, or a LoadBalancer Service | Not RHOAI-managed |
| Gateway pods | `kube-auth-proxy` (`openshift-ingress`) | 8443 TLS (external authorization) | Yes |
| `kube-auth-proxy` | Kubernetes API (TokenReview); OpenShift OAuth server or external OIDC provider | 6443; 443 HTTPS | Yes (its policy allows all egress) |
| Gateway pods | Dashboard `rhods-dashboard` (`redhat-ods-applications`) | 8443 TLS | Yes |
| Gateway pods | Dashboard module UIs: model registry 8043, Gen AI studio 8143, MaaS 8243, MLflow 8343, EvalHub 8543 | TLS | Yes |
| Gateway pods | MLflow (`redhat-ods-applications`), path `/mlflow` | 8443 TLS | Yes |
| Gateway pods | Model registries and catalog (`rhoai-model-registries`) | 8443 TLS | Yes |
| Gateway pods | Workbenches (projects) | 8443 TLS (kube-rbac-proxy) | Yes |
| RHOAI controllers, dashboard back ends, kube-rbac-proxy sidecars | Kubernetes API: `kubernetes.default.svc:443`, translated to 6443 on the control-plane nodes | 6443 HTTPS | Egress |
| All pods | Cluster DNS (`openshift-dns`) | Service 53, pods 5353, UDP and TCP | Egress |
| Kubernetes API server (host network) | Admission webhooks: RHOAI Operator, KServe, llm-d, `odh-model-controller`, TrustyAI, model registry and MaaS controller on 9443; notebook controller on 8443 | TLS | Partly. Explicitly allowed for the KServe, llm-d, `odh-model-controller` and notebook controller webhooks. The others rely on the namespace baseline. Nothing is created in `redhat-ods-operator`. |
| Dashboard | Thanos Querier (`openshift-monitoring`) | 9092 (tenancy port) and 9091, HTTPS | Not RHOAI-managed |
| Notebook controller | Workbench pods (projects) | 8888 | Yes |
| `odh-model-controller` | Model registry (`rhoai-model-registries`) | 8443 TLS | Yes |
| MaaS controller and dashboard MaaS UI (`redhat-ods-applications`) | `maas-api` (`redhat-ai-gateway-infra`) | 8443 TLS | Yes (ingress side, `maas-api-allow-deployment-ns`) |

**Per data science project**

| Source | Destination | Port / protocol | RHOAI policy |
|---|---|---|---|
| Gateway pods of `openshift-ai-inference` or `maas-default-gateway` (`openshift-ingress`) | llm-d scheduler (endpoint picker) | 9002 gRPC (ext_proc) | No |
| Same gateways | vLLM pods (llm-d) | 8000 HTTPS. TLS is on by default. In prefill/decode deployments a routing sidecar listens on 8000 and vLLM on 8001. | No |
| Router (`openshift-ingress`) | KServe model Route, then the predictor | 8080 HTTP, or 8443 when token authentication is on | No |
| Router | NeMo Guardrails Route | Pod port 8443 (authentication on) or 8000 (off) | No |
| llm-d scheduler | vLLM pods | 8000 (metrics); 5557 ZMQ with precise prefix caching | No (same namespace) |
| llm-d prefill pods | llm-d decode pods | 5600 TCP (NIXL side channel). KV-transfer data ports and LeaderWorkerSet multi-node ports: not documented. If KV transfer runs over a secondary (SR-IOV or RDMA) network, NetworkPolicy doesn't cover it; use MultiNetworkPolicy. | No (same namespace) |
| vLLM data-parallel ranks (wide expert parallelism, Developer Preview) | Each other | 8000-8007; supervisor admin port 9256 | No (same namespace) |
| llm-d scheduler | Kubernetes API | 6443 (watches pods and InferencePools) | Egress |
| kube-rbac-proxy sidecars (workbenches, NeMo Guardrails, KServe with authentication) | Kubernetes API | 6443 (TokenReview, SubjectAccessReview) | Egress |
| KServe storage initializer (init container) | S3, HTTPS server or Hugging Face | 443 or your S3 port | Egress |
| Gen AI studio back end (`redhat-ods-applications`) | Gen AI studio playground server in the project | 8321 | Yes (operator policy) |
| Gen AI studio back end | NeMo Guardrails; MCP servers | 443 (pod 8443); the MCP server's port | No |
| Playground server | Playground database `genai-pgvector` | 5432 | Yes |
| Playground server, NeMo Guardrails | Model endpoints | 8000, 8080 or 8443 in-cluster, or 443 through a gateway | No |
| Workbenches, pipelines | MLflow, MaaS and model Routes through their public hostnames | 443 to the ingress VIP or router | Egress |

**Monitoring**

| Source | Destination | Port / protocol | RHOAI policy |
|---|---|---|---|
| User workload monitoring Prometheus (`openshift-user-workload-monitoring`) | vLLM pods (PodMonitor) | 8000 HTTPS, `/metrics` | No |
| Same | llm-d scheduler (ServiceMonitor) | 9090, `/metrics` | No |
| Same | KServe model metrics Service (created by `odh-model-controller`) | The runtime's metrics port | No |
| Same | Limitador and Authorino (`kuadrant-system`); MaaS gateway Envoy (`openshift-ingress`) | 8080; 15090 | No |
| Platform Prometheus (`openshift-monitoring`); for EvalHub in a dedicated namespace, user workload monitoring Prometheus | RHOAI controllers in `redhat-ods-applications`; EvalHub | 8080 or 8443; EvalHub 8081 HTTP | Yes in `redhat-ods-applications`. No for EvalHub in its own namespace. |
| RHOAI collector (`redhat-ods-monitoring`, Technology Preview) | Pods and monitors labelled `monitoring.opendatahub.io/scrape=true`; `maas-api` | 8080 for pod scraping; `maas-api` 9090 | No (Yes for `maas-api`) |
| Workloads | RHOAI collector `data-science-collector` | 4317 OTLP gRPC, 4318 OTLP HTTP | Open |
| RHOAI collector | MLflow, for Gen AI studio traces (Technology Preview) | 8443 HTTPS | Yes |

**MaaS, EvalHub to NeMo Guardrails, and MLflow:** see the three tables in 1.5.

### Validating on a test cluster

1. **Exercise everything first, unrestricted.** Install RHOAI with no restrictive policies, enable the components you plan to use, and run each use case once: dashboard sign-in, a workbench, an llm-d deployment, a MaaS call, an evaluation job and MLflow logging.
2. **Record the flows.** The Network Observability Operator shows the flows between namespaces. For an inventory of what listens where:

   ```bash
   for ns in redhat-ods-applications redhat-ods-monitoring rhoai-model-registries \
             redhat-ai-gateway-infra kuadrant-system <project>; do
     oc get svc,endpointslices -n $ns -o wide
   done
   oc get networkpolicy -A | grep -E 'redhat-ods|rhoai|redhat-ai-gateway|openshift-ingress|<project>'
   ```

3. **Apply deny-all plus your allow set, then turn on audit logging.** OVN-Kubernetes logs every allowed and denied connection for annotated namespaces in `/var/log/ovn/acl-audit-log.log` on each node. Re-run the use cases and fix each drop:

   ```bash
   oc annotate namespace <project> k8s.ovn.org/acl-logging='{"deny": "alert", "allow": "notice"}'
   ```

**Learn more:**
- Architecture of OpenShift AI Self-Managed: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/installing_and_uninstalling_openshift_ai_self-managed/architecture-of-openshift-ai-self-managed_install (the operator and applications namespaces)
- Enabling metrics collection for llm-d: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/deploy_models_using_distributed_inference_with_llm-d/monitoring-llmd-deployments#llmd-enabling-metrics-collection_monitoring-llmd (vLLM on 8000, scheduler on 9090)
- NIXL connector KV transfer reference: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/deploy_models_using_distributed_inference_with_llm-d/llmd-configuring-pd-disaggregation_distributed-inference#llmd-nixlconnector-kv-transfer-reference_distributed-inference (side-channel port 5600)
- Troubleshooting the Gateway API: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/managing_openshift_ai/configuring-external-oidc-provider_managing-rhoai#troubleshooting-common-problems-gateway-api_managing-rhoai (`data-science-gateway` and `kube-auth-proxy` services)
- Logging for egress firewall and network policy rules (OpenShift 4.20): https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/network_security/logging-network-security (ACL audit logging)
- Network Observability (OpenShift 4.20): https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/network_observability/index

---

## 1.2 Which NetworkPolicies does the operator create itself, and which are we expected to add? Is there a risk that the operator overwrites or conflicts with our own policies?

**Short answer:** In 3.5 the RHOAI Operator and its component operators create ingress policies in some namespaces only: `redhat-ods-applications`, `redhat-ai-gateway-infra` (MaaS), `rhoai-model-registries`, `openshift-ingress` (the authentication proxy and MaaS), `redhat-ods-monitoring` (when the RHOAI observability stack is enabled), and for some workloads in data science projects. They create none in `redhat-ods-operator`, and Red Hat Connectivity Link creates none in `kuadrant-system`. A namespace without any policy is open by default, so it stays reachable until your deny-all covers it. They create almost no egress policies, and none at all for model serving pods, NeMo Guardrails or EvalHub. Policies are additive allow rules, so they don't conflict with your deny-all. Keep three things in mind:

- you can't narrow an operator policy by adding your own;
- the operator reverts edits to its own policies, so add separate policies instead of editing theirs;
- an egress deny-all in an RHOAI namespace breaks the 3.5 controllers unless you also allow the API server and DNS.

### What the operators create

In 3.5 the platform operator deploys component ("module") operators for the dashboard, KServe, workbenches, MLflow and MaaS, and each one owns the policies for its own workloads. The table below lists the policies that 3.5 creates. List what is actually on your cluster with:

```bash
oc get networkpolicy -A -o custom-columns=NS:.metadata.namespace,NAME:.metadata.name,TYPES:.spec.policyTypes \
  | grep -E 'redhat-ods|rhoai|redhat-ai-gateway|openshift-ingress|<project>'
```

| Namespace | Policy | Applies to | What it allows | Egress rules | Edits reverted? |
|---|---|---|---|---|---|
| `redhat-ods-applications` | `redhat-ods-applications` (namespace baseline) | Every pod | Ingress on any port from: namespaces labelled `opendatahub.io/generated-namespace=true` (the RHOAI namespaces) or `opendatahub.io/application-namespace=true`; namespaces labelled `network.openshift.io/policy-group=ingress` (router and gateways); and `openshift-host-network`, `openshift-monitoring` and `openshift-cluster-observability-operator`. Data science projects and `openshift-user-workload-monitoring` are not admitted. Red Hat's release notes call this the namespace's "deny-all" default. | No | Yes, immediately |
| `redhat-ods-applications` | `kserve-controller-manager`, `llmisvc-controller-manager`, `odh-model-controller-webhook-allow-ingress` | KServe, llm-d and model controller pods | Ingress from any source on any port | No | Yes |
| `redhat-ods-applications` | `odh-notebook-controller-allow-ingress`, workbenches operator policy | Notebook controller, workbenches operator | Notebook controller: 8443 (webhook), 8080 and 8081 from any source. Workbenches operator: 9443 (webhook) and 8081 from any source, 8443 (metrics) from monitoring namespaces. | No | Yes |
| `redhat-ods-applications` | `gen-ai-allow-ports`, `maas-allow-ports`, `mlflow-allow-ports`, `eval-hub-allow-ports`, `model-registry-allow-ports` (plus AutoML, AutoRAG and agent ops) | Dashboard module UI pods | Ingress on the module port from router and gateway namespaces. Egress to DNS, to the API server on 6443, and to any address on 443 and 80. The Gen AI studio and EvalHub UIs may also reach every namespace on any port. | Yes | Yes, on the next reconcile |
| `redhat-ods-applications` | `mlflow` | MLflow server and its jobs | Ingress on 8443 from every namespace | Yes: DNS; 443, 6443 and 8443; 5432; 3306; 9000, 8333 and 8334, to any destination | Yes |
| `redhat-ods-applications` | `maas-controller-allow-monitoring` | MaaS controller | Metrics 8080 from monitoring | No | Yes |
| `redhat-ai-gateway-infra` | `maas-api-allow-gateway`, `maas-authorino-allow`, `maas-api-allow-deployment-ns`, `maas-api-allow-monitoring`, plus two cleanup-job policies | `maas-api` | 8443 from `openshift-ingress`, from Authorino pods and from the MaaS controller namespace; 9090 from `redhat-ods-monitoring` | Only for the cleanup job | Yes |
| `openshift-ingress` | `kube-auth-proxy` | `kube-auth-proxy` | 8443 from the `data-science-gateway` pods; metrics 9000 from both monitoring namespaces | All egress allowed | Re-applied. Turn it off with `GatewayConfig` `spec.networkPolicy.ingress.enabled: false`. |
| `openshift-ingress` | `payload-processing` (MaaS) | MaaS request processing | 9004 from gateway pods; metrics from monitoring | DNS, 443, 6443 | Yes |
| `rhoai-model-registries` | `<name>-https-route`, `<name>-postgres` (for each registry and the catalog) | Registry and catalog pods, their PostgreSQL | 8443 from router and gateway namespaces and from RHOAI namespaces; 5432 only from the registry's own pods | No | Yes |
| `redhat-ods-monitoring` (observability stack enabled) | `data-science-prometheus-instance-ingress`, `data-science-prometheus-proxy-ingress`, `perses-operator-access` | Prometheus, its proxy, Perses | Prometheus only from its own proxies and Thanos; proxy 8443 from `openshift-ingress` and Alertmanager | No | Yes |
| Data science project | `<workbench>-ctrl-np` | Each workbench | 8888 from `redhat-ods-applications` | No | Yes |
| Data science project | `<workbench>-kube-rbac-proxy-np` | Each workbench | 8443 from any source | No | Yes |
| Data science project | `<name>-network-policy` (Gen AI studio playground, Technology Preview) | Playground server | 8321 from the same namespace and from the operator namespace; metrics from monitoring namespaces | No (by default) | Yes |
| Data science project | `genai-pgvector` (documented; Gen AI studio playground is Technology Preview) | Playground PostgreSQL | 5432 from the playground server pods | No | Created with the playground. To restore it, recreate the playground. |

The MCP Lifecycle Operator (Technology Preview) documents that it creates NetworkPolicies for the MCP servers it deploys, but not what they allow.

**Not created in 3.5:**
- KServe and llm-d model pods (vLLM, llm-d scheduler).
- NeMo Guardrails, LM-Eval jobs, and the EvalHub server and its evaluation jobs.
- The core dashboard pod (only the namespace baseline applies to it).
- Anything in `redhat-ods-operator`.
- Anything in `kuadrant-system`: RHCL 1.4 doesn't create policies for Authorino or Limitador.

### Does the operator overwrite or conflict with your policies?

- **No conflict.** NetworkPolicies only add allow rules. Once any policy selects a pod, traffic not allowed by some policy is dropped, and the result is the union of your allows and the operator's allows. Your deny-all doesn't fight the operator's policies, and the operator doesn't delete policies it didn't create.
- **You can't narrow operator allows.** Where an operator policy admits any source (the KServe, llm-d and model controller webhooks, MLflow on 8443 from all namespaces, workbenches on 8443), adding a more restrictive NetworkPolicy changes nothing. Only an OpenShift AdminNetworkPolicy, which is evaluated before NetworkPolicies, can override them (see 1.7).
- **Don't edit operator policies.** The operators reconcile their policies and revert manual changes, in most cases immediately. Put your rules in separate policies with your own names and labels.
- **Ingress deny-all in `redhat-ods-applications` changes nothing.** The baseline already selects every pod there.
- **Egress deny-all breaks 3.5.** Apart from the dashboard module UIs, MLflow, `kube-auth-proxy` and MaaS payload processing, no 3.5 pod has an egress rule. A namespace-wide egress deny-all stops the controllers from reaching the API server and DNS, so they stop working and the DataScienceCluster reports components as unhealthy.

### What you add

| Where | What to add | Details |
|---|---|---|
| Every namespace where you deny egress | DNS and Kubernetes API egress | YAML below |
| `redhat-ods-applications`, if you deny egress | Component egress | Dashboard to Thanos Querier (9091, 9092) and to project services (the playground server, NeMo Guardrails, MCP servers); `odh-model-controller` to the model registry (8443); notebook controller to workbench pods (8888); TrustyAI operator to EvalHub (8443); MaaS controller to the API server and to `maas-api` in `redhat-ai-gateway-infra` (8443) |
| `redhat-ods-operator`, if you deny ingress | Webhook ingress from the API server | 9443 from the host network (OpenShift's `allow-from-hostnetwork` pattern), plus DNS and API egress |
| Data science projects | Ingress and egress for models, guardrails and jobs | See 1.3 and the starter set in 1.7 |
| EvalHub namespace | EvalHub API ingress | See 1.5 |
| `redhat-ai-gateway-infra`, `kuadrant-system`, if restricted | MaaS flows | See 1.5 |
| `openshift-ingress` | Nothing for RHOAI unless you restrict it | If you do, see 1.4 |

Allow DNS and the API server in each namespace where you deny egress. The DNS pods listen on 5353, so a rule that allows only port 53 isn't enough. The RHOAI components reach the API server through `kubernetes.default.svc:443`, but OVN-Kubernetes evaluates egress rules after that Service address is translated to the API servers on port 6443, so allow 6443 to the control-plane addresses:

```bash
# API server addresses to put in the ipBlock
oc get endpoints kubernetes -n default -o jsonpath='{.subsets[*].addresses[*].ip}{"\n"}'
```

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-egress-dns-and-apiserver
  namespace: redhat-ods-applications      # repeat in every namespace where you deny egress
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
  - to:                                   # cluster DNS: Service port 53, pod port 5353
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: openshift-dns
    ports:
    - {protocol: UDP, port: 5353}
    - {protocol: TCP, port: 5353}
    - {protocol: UDP, port: 53}
    - {protocol: TCP, port: 53}
  - to:                                   # Kubernetes API servers (host network)
    - ipBlock:
        cidr: <control-plane-node-CIDR>   # or one /32 entry per API server address
    ports:
    - {protocol: TCP, port: 6443}
```

For the RHOAI platform namespaces, the simplest workable model in 3.5 is: ingress as RHOAI configures it, egress allowed inside the cluster, and external egress controlled per namespace with an OpenShift EgressFirewall. Enumerating every egress flow of every controller is possible, but nothing in 3.5 is designed or tested for it.

### What changes after 3.5

The set of policies that RHOAI creates changes between releases, so re-check your policy set at each upgrade.

**Learn more:**
- Known issue RHOAIENG-53206: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/release_notes/known-issues_relnotes#known-issues_RHOAIENG-53206_relnotes (Red Hat describes the `redhat-ods-applications` baseline as a "deny-all" default)
- Resources created when you create a playground: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/experimenting_with_models_in_the_gen_ai_playground/testing-your-model-with-rag_rhoai-user#resources-created-when-you-create-a-playground_rhoai-user (the `genai-pgvector` policy)
- Set up a tenant namespace for EvalHub: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/evaluating_ai_systems/evaluating-llms-with-evalhub_evaluate#evalhub-set-up-a-tenant-namespace_evaluate (the documented interaction with the `redhat-ods-applications` policies)
- Network policy (OpenShift 4.20): https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/network_security/network-policy (additive semantics and the host-network rules)
- Egress firewall (OpenShift 4.20): https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/network_security/egress-firewall (controlling external egress per namespace)

---

## 1.3 What traffic is needed between data science projects and platform namespaces (e.g. redhat-ods-applications and redhat-ods-monitoring)?

**Short answer:** Most cross-namespace traffic flows from the platform into projects: gateways and the router, monitoring, and the dashboard back ends. The RHOAI policies open that traffic only for workbenches and the Gen AI studio playground. For model serving, NeMo Guardrails and EvalHub you add the allows yourself. In the other direction, projects can't reach pods in `redhat-ods-applications` unless a component has its own policy. MLflow is the main exception, because its 8443 port is open to all namespaces. In `redhat-ods-monitoring`, projects can send traces to the collector, and the collector needs your allow to scrape project pods.

### Flows across the boundary

| Direction | Flow | Port | Allowed by an RHOAI policy? | Under deny-all |
|---|---|---|---|---|
| Platform to project | `data-science-gateway` (`openshift-ingress`) to workbenches | 8443 | Yes | Nothing to add |
| Platform to project | Router to Routes in the project: KServe models, NeMo Guardrails | 8080 or 8443 | No | Allow from the ingress namespaces |
| Platform to project | `openshift-ai-inference` or `maas-default-gateway` to llm-d | 9002 (scheduler), 8000 (vLLM, HTTPS) | No | Allow from `openshift-ingress` |
| Platform to project | User workload monitoring and platform Prometheus to model pods | 8000 (vLLM), 9090 (llm-d scheduler), 8080 | No | Allow from the monitoring namespaces |
| Platform to project | RHOAI collector (`redhat-ods-monitoring`, Technology Preview) to pods labelled `monitoring.opendatahub.io/scrape=true` | 8080 by default | No | Allow from `redhat-ods-monitoring` if you use the stack |
| Platform to project | Notebook controller to workbenches | 8888 | Yes | Nothing to add |
| Platform to project | Gen AI studio back end to the playground server | 8321 | Yes | Nothing to add |
| Platform to project | Gen AI studio back end to NeMo Guardrails (playground guardrails, Technology Preview) and to MCP servers | 443 (pod 8443); MCP server port | No | Allow from `redhat-ods-applications` |
| Project to platform | Workbenches, pipelines, EvalHub to MLflow Service `mlflow.redhat-ods-applications.svc` | 8443 | Yes (open to all namespaces) | Allow egress from the project |
| Project to platform | Workbenches to public hostnames: MLflow at `https://<gateway-host>/mlflow`, MaaS, llm-d | 443 | Not applicable (traffic goes through the router or load balancer) | Allow egress to the ingress VIP or router |
| Project to platform | EvalHub job sidecars to an EvalHub server in `redhat-ods-applications` | 8443 | No | Add a policy for the EvalHub pods (see 1.5) |
| Project to platform | Projects to model registry or catalog Services directly | 8443 | No (router, gateways and RHOAI namespaces only) | Go through the gateway route, or add a policy |
| Project to platform | Projects to any other pod in `redhat-ods-applications` | Any | No | Intended. Keep it blocked. |
| Project to platform | Workloads to the RHOAI collector (traces) | 4317, 4318 | Open | Allow egress; if you deny ingress in `redhat-ods-monitoring`, admit your projects |
| Project to cluster | DNS, Kubernetes API | 5353, 6443 | Not applicable | Egress policy from 1.2 |

### About the `opendatahub.io/generated-namespace` label

The EvalHub documentation suggests labelling tenant namespaces with `opendatahub.io/generated-namespace=true` when EvalHub runs in `redhat-ods-applications`. The baseline admits labelled namespaces to every pod in `redhat-ods-applications` on every port, so the label opens far more than EvalHub. In a deny-all design we recommend one of these instead:

- Run EvalHub in a dedicated namespace, as the documentation also recommends.
- Keep EvalHub in `redhat-ods-applications` and add a policy that admits only the tenant namespaces, only to the EvalHub pods, and only on 8443 (YAML in 1.5).

### Example customer policies for a project

Two representative policies for a project that serves models. They select all pods but only open the serving and metrics ports. You can narrow them with pod labels: llm-d pods carry `app.kubernetes.io/part-of: llminferenceservice`, and KServe predictor pods carry `serving.kserve.io/inferenceservice: <name>`. Check yours with `oc get pods --show-labels`.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-model-serving-from-ingress
  namespace: <project>
spec:
  podSelector: {}
  policyTypes: [Ingress]
  ingress:
  - from:
    - namespaceSelector:                       # Gateway API gateways (llm-d, MaaS)
        matchLabels:
          kubernetes.io/metadata.name: openshift-ingress
    - namespaceSelector:                       # OpenShift router, also when it runs on the host network
        matchLabels:
          policy-group.network.openshift.io/ingress: ""
      podSelector: {}
    ports:
    - {protocol: TCP, port: 8000}              # vLLM (llm-d)
    - {protocol: TCP, port: 9002}              # llm-d scheduler, gRPC ext_proc
    - {protocol: TCP, port: 8080}              # KServe predictor without authentication
    - {protocol: TCP, port: 8443}              # kube-rbac-proxy: KServe with authentication, NeMo Guardrails
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-metrics-scraping
  namespace: <project>
spec:
  podSelector: {}
  policyTypes: [Ingress]
  ingress:
  - from:
    - namespaceSelector:
        matchExpressions:
        - key: kubernetes.io/metadata.name
          operator: In
          values:
          - openshift-monitoring
          - openshift-user-workload-monitoring
          - redhat-ods-monitoring               # only if you use the RHOAI observability stack
    ports:
    - {protocol: TCP, port: 8000}              # vLLM metrics (HTTPS)
    - {protocol: TCP, port: 9090}              # llm-d scheduler metrics
    - {protocol: TCP, port: 8080}              # KServe runtime metrics, pods labelled for RHOAI scraping
```

**Learn more:**
- Collecting metrics from user workloads: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/managing_openshift_ai/managing-observability_managing-rhoai#collecting-metrics-from-user-workloads_managing-rhoai (the `monitoring.opendatahub.io/scrape` label)
- Enabling distributed inference with llm-d: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/deploy_models_using_distributed_inference_with_llm-d/deploying-models-using-distributed-inference_distributed-inference#enabling-distributed-inference_distributed-inference (the `openshift-ai-inference` gateway in `openshift-ingress`)
- Gateway configuration for llm-d: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/deploy_models_using_distributed_inference_with_llm-d/gateway-discovery-for-llmd_gateway-discovery (restricting which namespaces can attach routes to the gateway)
- Deploy EvalHub with the TrustyAI Operator: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/evaluating_ai_systems/evaluating-llms-with-evalhub_evaluate#evalhub-deploy-with-the-trustyai-operator_evaluate (the dedicated-namespace recommendation)
- Multitenant isolation with network policy (OpenShift 4.20): https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/network_security/network-policy#multitenant-network-policy (the OpenShift ingress and monitoring namespace selectors)

---

## 1.4 What dependencies are there on cluster services such as the API server, OAuth, ingress/gateway, monitoring and Service Mesh, if it is used?

**Short answer:** Every RHOAI controller, dashboard back end and kube-rbac-proxy sidecar needs the Kubernetes API server and cluster DNS. User sign-in goes through the Gateway API stack in `openshift-ingress`: a gateway managed by the Ingress Operator plus `kube-auth-proxy`, which authenticates against the OpenShift OAuth server or an external OIDC provider. llm-d and MaaS also depend on Red Hat Connectivity Link and cert-manager. Metrics come from OpenShift user workload monitoring, optionally complemented by the RHOAI observability stack. Model serving in 3.5 doesn't use a service mesh. The Gateway API controller runs its own lightweight Red Hat OpenShift Service Mesh (OSSM) 3 control plane, and OSSM 2 must not be installed.

| Cluster service | Who depends on it | Traffic | Notes for deny-all |
|---|---|---|---|
| **Kubernetes API server** | All RHOAI controllers and dashboard back ends; kube-rbac-proxy sidecars (TokenReview, SubjectAccessReview); `kube-auth-proxy`; MLflow (SelfSubjectAccessReviews for API requests); EvalHub (TokenReview, SubjectAccessReview, creates Jobs); llm-d scheduler; `maas-api` and the MaaS controller; Authorino (TokenReview) | Pods to `kubernetes.default.svc:443`, translated to 6443 on the control-plane nodes. The API server calls the admission webhooks on 9443 (8443 for the notebook controller). | Allow egress on 6443 wherever you deny egress (YAML in 1.2). Webhook ingress: see 1.2. |
| **Cluster DNS** | All pods | `dns-default.openshift-dns`: Service port 53, pods 5353 | Allow both ports |
| **Authentication** (OpenShift OAuth or external OIDC) | Sign-in to the dashboard and every UI and API behind `data-science-gateway`. The centralized authentication service needs OpenShift 4.19.9 or later. Also MaaS with external OIDC. | `kube-auth-proxy` to the OAuth server or the OIDC provider on 443; browser redirect back to `https://<gateway-host>/oauth2/callback`. Service account tokens are validated against the API server. | `kube-auth-proxy` already allows all egress. With an external OIDC provider on OpenShift 4.20 and later, the built-in OAuth server is disabled, which breaks oauth-proxy sidecars; RHOAI 3.x uses `kube-auth-proxy` at the gateway and kube-rbac-proxy sidecars instead. If the provider uses your internal CA, see 2.4 (Certificates). |
| **Ingress and Gateway API** | All RHOAI UIs and APIs; llm-d; MaaS | Router plus Gateway API gateways in `openshift-ingress`. The Ingress Operator implements the GatewayClass controller `openshift.io/gateway-controller/v1` by installing a lightweight OSSM 3 control plane (`istiod-openshift-gateway`) and Envoy gateway deployments there. RHOAI creates `data-science-gateway`; you create `openshift-ai-inference` and `maas-default-gateway`, exposed through a LoadBalancer Service (MetalLB on bare metal) or a Route. | If you restrict `openshift-ingress`, allow: router or load balancer to the gateway pods on 443; gateway pods to their backends; gateway pods to `kube-auth-proxy` (8443), Authorino, Limitador and MaaS payload processing (9004); gateway pods to `istiod-openshift-gateway` (ports not documented by Red Hat for this deployment). |
| **Red Hat OpenShift Service Mesh** | Not needed for model serving in 3.5. KServe Serverless and ModelMesh modes were retired in 3.0; 3.5 serves models in RawDeployment mode. OSSM 3 is required for some Technology Preview features, such as RAG workloads and the llm-d Workload Variant Autoscaler. OSSM 2 must not be installed, because it conflicts with the Gateway API's OSSM 3. | None of its own for RHOAI | If you run your own mesh for mTLS, llm-d can turn off its built-in TLS (`spec.tls.enabled: false` on the `LLMInferenceService`). NeMo Guardrails enforcement on MCP Gateway tool calls (Technology Preview) needs Istio `EnvoyFilter` support. |
| **cert-manager Operator** | Required for KServe and llm-d, among others | Its controller to the API server; API server to its webhook | Standard OpenShift operator |
| **Red Hat Connectivity Link** (Authorino, Limitador) | llm-d authentication (only when enabled); MaaS authentication and token rate limiting | Gateway to Authorino on 50051 (gRPC, TLS); gateway to Limitador; Authorino to `maas-api` on 8443, to the API server and to an external OIDC provider | RHCL 1.4 creates no NetworkPolicies. Flows in 1.5. |
| **Leader Worker Set Operator** | llm-d multi-node and wide expert parallelism (Developer Preview) | Controller to the API server; API server to its webhook | Same-namespace traffic between leader and worker pods (ports not documented) |
| **Monitoring** | User workload monitoring is required for model, llm-d and MaaS metrics. The dashboard reads Thanos Querier. The optional RHOAI observability stack (Technology Preview) needs the Cluster Observability Operator, and Tempo plus the Red Hat build of OpenTelemetry for traces. | See the monitoring table in 1.1 | The `redhat-ods-applications` baseline admits `openshift-monitoring` but not `openshift-user-workload-monitoring` |
| **Optional:** Custom Metrics Autoscaler (KEDA), Red Hat build of Kueue | KServe autoscaling; EvalHub job queueing (Technology Preview) | Controller to the API server | Standard OpenShift operators |

**Learn more:**
- Component requirements: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/installing_and_uninstalling_openshift_ai_self-managed/installing-and-deploying-openshift-ai_install#component_requirements (cert-manager, RHCL, Leader Worker Set and OSSM 3 per component)
- About the centralized authentication service: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/managing_openshift_ai/configuring-external-oidc-provider_managing-rhoai#about-centralized-auth-oidc_managing-rhoai (Gateway API, `kube-auth-proxy`, OpenShift 4.19.9 or later)
- Configuring OIDC authentication for the Gateway API: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/managing_openshift_ai/configuring-external-oidc-provider_managing-rhoai#configuring-oidc-auth-gateway-api_managing-rhoai
- Gateway API on OpenShift (OpenShift 4.20): https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html-single/ingress_and_load_balancing/index#ingress-gateway-api (the OSSM 3 control plane in `openshift-ingress` and the OSSM 2 conflict)
- Configuring authentication for llm-d: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/deploy_models_using_distributed_inference_with_llm-d/configuring-authentication-for-llmd_distributed-inference (when RHCL is needed)
- Configure TLS for MaaS: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/deploy-and-manage-models-as-a-service#configure-tls-for-maas_maas-deploy (gateway-to-Authorino TLS)
- Enabling the observability stack: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/managing_openshift_ai/managing-observability_managing-rhoai#enabling-the-observability-stack_managing-rhoai

---

## 1.5 Which flows are needed for MaaS (gateway, authentication, rate limiting and model serving), for EvalHub to NeMo Guardrails, and for MLflow to the database and object storage?

**Short answer:** The tables below list each flow with its port and whether a 3.5 policy already admits it (the last column uses the same values as in 1.1). In short:

- **MaaS:** everything enters through `maas-default-gateway` in `openshift-ingress`. The gateway calls Authorino and Limitador in `kuadrant-system`, MaaS's own `maas-api`, and the llm-d pods in the model namespace. `maas-api` needs PostgreSQL. MaaS ships policies for `maas-api`, for its payload processing in `openshift-ingress` and for the MaaS controller metrics port; you add the rest.
- **EvalHub to NeMo Guardrails:** there is no built-in integration. The evaluation job's proxy sidecar calls NeMo Guardrails as an OpenAI-compatible model endpoint. Neither EvalHub nor NeMo Guardrails has a policy in 3.5.
- **MLflow:** MLflow ships its own policy, which admits clients on 8443 from all namespaces and allows egress to PostgreSQL on 5432 and to S3 on the common ports. Add rules only for non-standard ports and on the client side.

### MaaS (GA; multi-tenancy and external models are Technology Preview)

| # | From | To | Port / protocol | RHOAI policy |
|---|---|---|---|---|
| 1 | Clients, in or outside the cluster | Gateway `maas-default-gateway` (`openshift-ingress`), host `maas.<cluster-domain>` | 443 HTTPS, TLS terminated at the gateway (LoadBalancer or Route) | Not RHOAI-managed |
| 2 | Gateway pods | Authorino (`authorino-authorino-authorization.kuadrant-system`) | 50051 gRPC, TLS | No |
| 3 | Authorino | `maas-api` (`redhat-ai-gateway-infra`) for API key validation and subscription selection | 8443 HTTPS | Yes |
| 4 | Authorino | Kubernetes API (TokenReview for OpenShift tokens); external OIDC provider (signing keys) | 6443; 443 | Egress |
| 5 | Gateway pods | Limitador (`kuadrant-system`) for token rate limiting | gRPC, port not documented by Red Hat | No |
| 6 | Gateway pods | `maas-api` management API (`/maas-api/...`) | 8443 HTTPS | Yes |
| 7 | Gateway pods | MaaS payload processing (`openshift-ingress`) | 9004 gRPC | Yes |
| 8 | Gateway pods | llm-d scheduler and vLLM pods in the model namespace | 9002 gRPC; 8000 HTTPS | No |
| 9 | Gateway pods | External model providers (`ExternalModel`, Technology Preview) | 443 by default, TLS originated by the gateway; port configurable | Egress from `openshift-ingress` |
| 10 | `maas-api` | PostgreSQL (yours) | Typically 5432; the docs example uses `sslmode=require` | Egress (no `maas-api` egress policy in 3.5) |
| 11 | `maas-api`, MaaS controller | Kubernetes API | 6443 | Egress |
| 12 | Prometheus (user workload monitoring, `redhat-ods-monitoring`) | Limitador and Authorino 8080, gateway Envoy 15090, `maas-api` 9090, MaaS controller 8080 | HTTP | Yes from `redhat-ods-monitoring` only, for `maas-api` and the controller; No for the others |
| 13 | Optional | Gateway to an OpenTelemetry collector for usage logs (4317, Technology Preview showback); `maas-api` to your OTLP endpoint; Limitador to Redis if you enable persistence | As configured | No |

Route attachment to the MaaS gateway is controlled by namespace labels, not by NetworkPolicy: label `redhat-ods-applications` with `maas-gateway-access=true` (known issue RHOAIENG-83207 (https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/release_notes/known-issues_relnotes#known-issues_RHOAIENG-83207_relnotes) in the 3.5 release notes), and for tenant gateways label the infrastructure and model namespaces. See 3.2 (MaaS).

### EvalHub to NeMo Guardrails (both GA)

EvalHub doesn't have a dedicated NeMo Guardrails integration. To evaluate a guarded model, point the evaluation's `model.url` at the NeMo Guardrails OpenAI-compatible base URL (ending in `/v1`). All model calls from the job go through the proxy sidecar in the job pod. Run the EvalHub server in a dedicated namespace, as the 3.5 documentation recommends. Note that, according to known issue RHOAIENG-66068 (https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/release_notes/known-issues_relnotes#known-issues_RHOAIENG-66068_relnotes) in the 3.5 release notes, the dashboard supports an EvalHub instance only in `redhat-ods-applications`. If you need the dashboard pages, keep EvalHub there and use the policy below instead of the `generated-namespace` label (see 1.3).

| # | From | To | Port / protocol | RHOAI policy |
|---|---|---|---|---|
| 1 | Users, SDK, CLI | EvalHub Route (re-encrypt), then the EvalHub API | Pod 8443 HTTPS (kube-rbac-proxy) | No |
| 2 | Dashboard EvalHub UI and TrustyAI operator (`redhat-ods-applications`) | EvalHub Service | 8443 HTTPS | No, unless EvalHub runs in `redhat-ods-applications` |
| 3 | EvalHub server | Kubernetes API (TokenReview, SubjectAccessReview, creates Jobs in tenant namespaces) | 6443 | Egress |
| 4 | EvalHub server | PostgreSQL (from the `db-url` Secret) | Typically 5432 | Egress |
| 5 | EvalHub server and job sidecars | MLflow (`https://mlflow.redhat-ods-applications.svc:8443`) | 8443 HTTPS | Yes at MLflow; egress at the source |
| 6 | Job sidecar (tenant namespace) | EvalHub API (`https://<evalhub>.<namespace>.svc:8443`) | 8443 HTTPS | No |
| 7 | Job sidecar | NeMo Guardrails Service | 443 to pod 8443 when authentication is on (`security.opendatahub.io/enable-auth: "true"`); 80 to pod 8000 when it's off. Or the NeMo Guardrails Route on 443. | No |
| 8 | NeMo Guardrails | The guarded LLM, a separate self-check model, classifier endpoints | Per URL: KServe predictor 8080 or 8443, llm-d or MaaS gateway 443 | Egress; ingress at the model |
| 9 | NeMo Guardrails (kube-rbac-proxy, authentication on) | Kubernetes API | 6443 | Egress |
| 10 | Job init container; job sidecar | S3 (test data); OCI registry (results export); MLflow | 443 or your S3 port | Egress |
| 11 | Platform Prometheus (EvalHub in `redhat-ods-applications`) or user workload monitoring Prometheus (EvalHub in a dedicated namespace) | EvalHub metrics | 8081 HTTP | Yes in `redhat-ods-applications`; No in a dedicated namespace |

For the TLS side of flow 7, see 2.3 (EvalHub to NeMo Guardrails CA).

A policy for the EvalHub API, in a dedicated namespace or in `redhat-ods-applications`:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-evalhub-api
  namespace: <evalhub-namespace>            # dedicated namespace, or redhat-ods-applications
spec:
  podSelector:
    matchLabels:
      app: eval-hub
      component: api
  policyTypes: [Ingress]
  ingress:
  - from:
    - namespaceSelector:                    # evaluation job sidecars in tenant namespaces
        matchExpressions:
        - key: evalhub.trustyai.opendatahub.io/tenant
          operator: Exists
    - namespaceSelector:                    # dashboard EvalHub UI and the TrustyAI operator
        matchLabels:
          kubernetes.io/metadata.name: redhat-ods-applications
    - namespaceSelector:                    # EvalHub Route through the OpenShift router
        matchLabels:
          policy-group.network.openshift.io/ingress: ""
      podSelector: {}
    ports:
    - {protocol: TCP, port: 8443}
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: openshift-monitoring
    - namespaceSelector:                    # EvalHub in a dedicated namespace is scraped by user workload monitoring
        matchLabels:
          kubernetes.io/metadata.name: openshift-user-workload-monitoring
    ports:
    - {protocol: TCP, port: 8081}           # metrics
```

On the NeMo Guardrails side, admit the tenant namespaces on 8443 (or 8000 without authentication), `redhat-ods-applications` for the Gen AI studio playground, and the router for the Route. The project starter set in 1.7 covers the last two.

### MLflow (GA)

MLflow runs as a single cluster-wide instance in `redhat-ods-applications`.

| # | From | To | Port / protocol | RHOAI policy |
|---|---|---|---|---|
| 1 | Browsers, workbenches, SDK clients | `data-science-gateway`, path `/mlflow`, then the MLflow Service | 443, then 8443 TLS | Yes |
| 2 | Pipelines, EvalHub, dashboard back end, in-cluster clients | `https://mlflow.redhat-ods-applications.svc:8443/mlflow` | 8443 HTTPS | Yes (all namespaces); egress at the client |
| 3 | MLflow | Kubernetes API (SelfSubjectAccessReviews for API requests, namespace watch) | 6443 | Yes |
| 4 | MLflow, plus its migration Job and garbage-collection and trace-archival CronJobs | PostgreSQL | 5432, TLS. Verification defaults to `verify-full` when a CA bundle is present (see 4.4 (MLflow)). | Yes for 5432 only |
| 5 | MLflow (when it serves artifacts), garbage-collection and trace-archival jobs | S3-compatible storage | 443, 9000, 8333 or 8334 | Yes for those ports |
| 6 | RHOAI collector (`redhat-ods-monitoring`) | MLflow Service, OTLP traces from the Gen AI studio playground (Technology Preview) | 8443 HTTPS | Yes; egress at the collector |
| 7 | Clients using a per-project artifact override (`MLflowConfig`) or direct multipart transfers | S3 directly | Your S3 port | Egress at the client |
| 8 | Prometheus | MLflow `/metrics` | 8443 HTTPS | Yes |

If your PostgreSQL or S3 listens on another port, add it with `spec.networkPolicyAdditionalEgressRules` in the `MLflow` resource; the operator adds it to its own policy. For the storage options, see 4.3 (MLflow).

**Learn more:**
- MaaS gateway requirements: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/deploy-and-manage-models-as-a-service#maas-gateway-requirements_maas-deploy (`maas-default-gateway` in `openshift-ingress`)
- Configure TLS for MaaS: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/deploy-and-manage-models-as-a-service#configure-tls-for-maas_maas-deploy (gateway, Authorino and `maas-api` TLS)
- Configure the PostgreSQL secret for MaaS: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/deploy-and-manage-models-as-a-service#configure-postgresql-secret-for-maas_maas-deploy
- Configure routing to external model providers: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/deploy-and-manage-models-as-a-service#configure-routing-external-model-providers_maas-external-models (TLS origination and port annotations)
- EvalHub architecture: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/evaluating_ai_systems/evaluating-llms-with-evalhub_evaluate#evalhub-architecture-overview_evaluate (jobs, sidecar proxy, MLflow logging)
- Set up a tenant namespace for EvalHub: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/evaluating_ai_systems/evaluating-llms-with-evalhub_evaluate#evalhub-set-up-a-tenant-namespace_evaluate
- Deploy NeMo Guardrails with an LLM: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/enabling_ai_safety_with_guardrails/enabling-ai-safety-with-nemo-guardrails_nemo-guardrails#configuring-nemo-guardrails-basic-deployment_nemo-guardrails (`enable-auth` and the model URL)
- MLflow configuration parameters: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_with_mlflow/installing-mlflow_mlflow#mlflow-configuration-parameters_mlflow
- Configure project-specific S3 artifact storage: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_with_mlflow/installing-and-authenticating-mlflow-sdk_mlflow#configuring-project-specific-s3-artifact-storage_mlflow (clients go to S3 directly)
- How tracing works in the playground: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/experimenting_with_models_in_the_gen_ai_playground/how-tracing-works-in-the-playground_rhoai-user
- Known issue RHOAIENG-66068: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/release_notes/known-issues_relnotes#known-issues_RHOAIENG-66068_relnotes (dashboard support for EvalHub only in `redhat-ods-applications`)
- Known issue RHOAIENG-83207: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/release_notes/known-issues_relnotes#known-issues_RHOAIENG-83207_relnotes (labelling `redhat-ods-applications` for a secure MaaS gateway)

---

## 1.6 What outbound traffic is required, for example for model registries, image pulls and S3? Is there anything that assumes internet access, and how do we solve that in an isolated environment?

**Short answer:** At install time RHOAI needs the Red Hat registries and content endpoints. At run time it needs your S3 storage, your model sources, a Python package index, and any external model providers you choose to use. Several features assume internet access: Hugging Face catalog sources and `hf://` model downloads, the llm-d precise prefix-cache tokenizer, `pip install` at run time, LM-Eval online mode, and the risk assessment translation models. RHOAI 3.5 supports disconnected installation: mirror the images with oc-mirror v2, serve models as OCI ModelCar images from your internal registry, and keep S3 and a Python index mirror inside the isolated network.

### Who makes the connection matters

- **Image pulls are made by the node, not by pods.** That includes OCI ModelCar model images. CRI-O pulls them, so they are governed by the cluster image configuration: mirror sets, pull secret and cluster-wide proxy. NetworkPolicy doesn't apply to them.
- **HTTP(S) downloads are made by pods** and are governed by NetworkPolicy, EgressFirewall and proxy settings. Examples: the KServe storage initializer fetching from S3 or Hugging Face, `pip` in workbenches and pipelines, EvalHub jobs, MaaS external models, OIDC providers.

### Outbound destinations

| Destination | Who connects | When | In an isolated environment |
|---|---|---|---|
| `registry.redhat.io`, `registry.access.redhat.com`, `quay.io` | Nodes (CRI-O) | All RHOAI and dependent operator images, workbench and runtime images, catalog models as ModelCars (`oci://registry.redhat.io/rhai/...`, `oci://registry.redhat.io/rhelai1/...`) | Mirror to your registry with oc-mirror v2; the generated `ImageDigestMirrorSet` redirects pulls |
| `cdn.redhat.com`, `subscription.rhn.redhat.com` | Installation (listed in the install requirements) | Install and update | Needed only on the mirroring host |
| `packages.redhat.com` (Red Hat Python index) | Workbench and pipeline pods | `pip install`; 3.5 workbench and runtime images default to this index instead of PyPI | Mirror the index, or create a "Python package index" connection type that sets `PIP_INDEX_URL` to your internal mirror |
| `pypi.org` and other indexes | Pipeline steps that install packages at run time | `pip install` in a component | Build images with dependencies included, or point at your mirror |
| `huggingface.co` | Model catalog Hugging Face sources; KServe storage initializer for `hf://` URIs; llm-d precise prefix-cache tokenizer sidecar; risk assessment translation models | When those features are used | Hugging Face catalog sources aren't supported disconnected. Use ModelCars or S3 instead of `hf://`. Don't enable precise prefix caching (the default scorer needs no network). Pre-stage translation models in S3 or turn translation off. |
| S3-compatible storage | Storage initializer, MLflow, EvalHub jobs, pipelines | Model and artifact storage | Required inside the disconnected network (install requirement) |
| Model registry database | RHOAI model registry | Registry metadata | Your MySQL (component requirement) or the PostgreSQL the operator provisions in `rhoai-model-registries` |
| External model providers (for example `api.openai.com`) | MaaS gateway (`ExternalModel`, Technology Preview); Gen AI studio custom endpoints with external providers enabled (off by default) | Only if configured | Use internal models, or route through your egress proxy |
| External OIDC provider | `kube-auth-proxy`, Authorino | Sign-in, token validation | Internal identity provider |
| OCI registry | EvalHub job sidecar | Exporting evaluation results | Internal registry |
| Dashboard usage data | **The user's browser**, not the cluster | Enabled by default except on disconnected installs | Turn it off: `oc patch configmap odh-segment-key-config -n redhat-ods-applications --type=merge -p '{"data":{"segmentKeyEnabled":"false"}}'` |
| NVIDIA download domains | Only when you build your own CUDA images | Not needed for standard installs | Not needed |

The dashboard sends this usage data from the user's browser to Red Hat's `console.redhat.com` collection endpoint.

### Setting up an isolated environment

1. **Mirror the platform.** Use oc-mirror v2 with the RHOAI disconnected installation helper's image list for your exact 3.5.z (the image set is about 75 GB). Apply the generated `ImageDigestMirrorSet` and `CatalogSource`, and install from the `cs-redhat-operator-index` catalog source. Mirror the dependent operators too: cert-manager, RHCL, Leader Worker Set, Cluster Observability Operator, OSSM 3 and Kueue, as your components need.
2. **Mirror the models.** Copy the ModelCar images you need (for example from `registry.redhat.io/rhai/`) to your registry and deploy them with `oci://` URIs, or store the weights in internal S3. To show your mirrored models in the catalog, add a custom catalog source that lists your internal URIs.
3. **Provide Python packages.** Mirror the Red Hat Python index, or run an internal index, and set it for users with a Python package index connection type.
4. **Keep data services internal.** S3, PostgreSQL for MaaS, EvalHub and MLflow, and the identity provider.
5. **Avoid internet-dependent features.** Hugging Face catalog sources, precise prefix caching, LM-Eval `allowOnline` (off by default), and playground external providers (off by default).
6. **Proxy, if you use one.** Nodes and the OpenShift operators honour the cluster-wide proxy. RHOAI 3.5 doesn't document cluster-wide proxy support for each of its components, so test every outbound path you rely on through the proxy.
7. **Trust your internal CA** for the registry, S3 and the proxy. See 2.1 (Certificates).
8. **Control what may leave.** With an EgressFirewall per namespace you can allow only your S3, registry and index addresses. If it denies `0.0.0.0/0`, add explicit allow rules for the API server addresses, as the OpenShift documentation requires.

**Learn more:**
- Requirements for OpenShift AI Self-Managed: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/installing_and_uninstalling_openshift_ai_self-managed/installing-and-deploying-openshift-ai_install#requirements-for-openshift-ai-self-managed_install (the domains needed during installation)
- Mirroring images to a private registry for a disconnected installation: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/installing_and_uninstalling_openshift_ai_self-managed_in_a_disconnected_environment/deploying-openshift-ai-in-a-disconnected-environment_install#mirroring-images-to-a-private-registry-for-a-disconnected-installation_install
- Limitations for Hugging Face model sources: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/manage_and_govern_model_catalog_sources/manage-model-catalog-sources-in-dashboard_manage-govern-model-catalog-sources#limitations_for_hugging_face_model_sources (not supported disconnected)
- Deploying a model from the model catalog: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_with_the_model_catalog/deploying-a-model-from-the-model-catalog_working-model-catalog (ModelCars pulled with the global pull secret)
- Enabling precise prefix caching: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/deploy_models_using_distributed_inference_with_llm-d/configuring-llm-scheduler#enabling-precise-prefix-caching_configuring-llm-scheduler (needs `huggingface.co`, not for air-gapped clusters)
- Prepare a disconnected cluster for risk assessment: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/evaluating_ai_systems/test-model-safety-with-automated-risk-assessment_evaluate#prepare-a-disconnected-cluster-for-risk-assessment_evaluate
- Creating a connection type for a Python package index: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/managing_resources/managing-connection-types#creating-a-connection-type-for-a-python-package-index_resource-mgmt
- Managing the collection of usage data: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/managing_resources/managing-collection-of-usage-data
- oc-mirror plugin v2 (OpenShift 4.20): https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/disconnected_environments/about-installing-oc-mirror-v2
- Configuring the cluster-wide proxy (OpenShift 4.20): https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/configuring_network_settings/enable-cluster-wide-proxy
- Egress firewall (OpenShift 4.20): https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/network_security/egress-firewall (including the API server allow rule)

---

## 1.7 Are there reference examples of NetworkPolicies that Red Hat has verified for a "deny all" environment?

**Short answer:** No. Red Hat doesn't publish a verified NetworkPolicy set for RHOAI 3.5 in a deny-all environment. What exists:

- component-level material: the EvalHub notes on `redhat-ods-applications` and the resources the playground creates;
- the generic OpenShift 4.20 network policy examples;
- OpenShift's AdminNetworkPolicy and BaselineAdminNetworkPolicy APIs.

Below is a starter set for a data science project. It is a starting point, not Red Hat-verified, so test it on a non-production cluster first. If a verified traffic matrix and reference policy set matter to you, you can request them as a feature enhancement (RFE) through a Red Hat support case.

### What exists today

| Source | What it gives you |
|---|---|
| RHOAI 3.5 EvalHub guide | How tenant namespaces interact with the `redhat-ods-applications` policies, and the recommendation to use a dedicated namespace |
| RHOAI 3.5 Gen AI studio guide | The `genai-pgvector` policy created with each playground |
| OpenShift 4.20 network policy docs | `allow-from-openshift-ingress`, `allow-from-openshift-monitoring`, `allow-same-namespace` and `allow-from-hostnetwork`. These are generic examples, not tested against RHOAI. |
| OpenShift 4.20 AdminNetworkPolicy and BaselineAdminNetworkPolicy | Cluster-wide rules. A BaselineAdminNetworkPolicy is evaluated after NetworkPolicies, so it can act as a cluster-wide default deny that the RHOAI policies and yours still open up. An AdminNetworkPolicy is evaluated before NetworkPolicies, so it's the only way to enforce rules that operator policies can't bypass. Test carefully: a broad AdminNetworkPolicy deny can break RHOAI. Neither has been tested by Red Hat with RHOAI. |

### Starter set for a data science project

These policies assume a project that runs workbenches, llm-d or KServe models, NeMo Guardrails and EvalHub evaluation jobs. The complete set is:

1. `default-deny-all`: your baseline, shown below.
2. `allow-same-namespace`: covers llm-d scheduler to vLLM, prefill to decode, the playground server to its database and NeMo Guardrails to a model in the same project. Shown below.
3. `allow-model-serving-from-ingress` and `allow-metrics-scraping`: the two policies in 1.3.
4. `allow-from-rhoai-applications`: the notebook controller, Gen AI studio calls to the playground server, NeMo Guardrails and MCP servers. Shown below.
5. `allow-egress-dns-and-apiserver`: the policy in 1.2, applied in the project. The kube-rbac-proxy sidecars and the llm-d scheduler need the API server.
6. `allow-egress-platform-and-data`: MLflow, the RHOAI collector, the public hostnames, S3 and your Python index. Shown below.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: <project>
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-same-namespace
  namespace: <project>
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
  ingress:
  - from:
    - podSelector: {}
  egress:
  - to:
    - podSelector: {}
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-from-rhoai-applications
  namespace: <project>
spec:
  podSelector: {}
  policyTypes: [Ingress]
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: redhat-ods-applications
    # Narrow with ports once you know which back ends you use:
    # 8888 workbench (notebook controller), 8321 playground server, 8443 NeMo Guardrails, your MCP server ports
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-egress-platform-and-data
  namespace: <project>
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
  - to:                                   # MLflow Service (and EvalHub, if it runs there)
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: redhat-ods-applications
    ports:
    - {protocol: TCP, port: 8443}
  - to:                                   # traces to the RHOAI collector (observability stack, Technology Preview)
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: redhat-ods-monitoring
    ports:
    - {protocol: TCP, port: 4317}
    - {protocol: TCP, port: 4318}
  - to:                                   # public hostnames (/mlflow, MaaS, llm-d, Routes) resolve to the router or ingress VIP
    - namespaceSelector:
        matchLabels:
          policy-group.network.openshift.io/ingress: ""
      podSelector: {}
    - ipBlock:
        cidr: <ingress-VIP-or-load-balancer-CIDR>
    ports:
    - {protocol: TCP, port: 443}
  - to:                                   # S3 and the Python index mirror
    - ipBlock:
        cidr: <s3-endpoint-CIDR>
    - ipBlock:
        cidr: <python-index-mirror-CIDR>
    ports:
    - {protocol: TCP, port: 443}
  # Add peers for anything else the project calls: a dedicated EvalHub namespace (8443),
  # shared models or NeMo Guardrails in other projects, PostgreSQL, an OCI registry.
```

Additions for specific cases:

- **Evaluation jobs calling NeMo Guardrails in another project:** in the NeMo Guardrails project, admit the tenant namespaces on 8443, or on 8000 without authentication.
- **EvalHub namespace:** the policy in 1.5.
- **Platform namespaces:** the guidance in 1.2. The ingress side is handled by RHOAI; for egress, allow DNS and the API server and control external egress with an EgressFirewall.

**Learn more:**
- Multitenant isolation with network policy (OpenShift 4.20): https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/network_security/network-policy#multitenant-network-policy (`allow-from-openshift-ingress`, `allow-from-openshift-monitoring`, `allow-same-namespace`)
- Allowing traffic from the host network (OpenShift 4.20): https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/network_security/network-policy#nw-networkpolicy-allow-from-hostnetwork_about-network-policy
- Network policy APIs compared (OpenShift 4.20): https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/network_security/network-policy-apis (evaluation order of AdminNetworkPolicy, NetworkPolicy and BaselineAdminNetworkPolicy)
- AdminNetworkPolicy (OpenShift 4.20): https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/network_security/admin-network-policy#adminnetworkpolicy_ovn-k-anp
- BaselineAdminNetworkPolicy (OpenShift 4.20): https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/network_security/admin-network-policy#BaselineAdminNetworkPolicy_ovn-k-banp (includes a default-deny example)
- How to Submit Feature Enhancements (RFE) Process for Red Hat Products: https://access.redhat.com/solutions/73513 (requesting an enhancement through a support case (Customer Portal login required))

