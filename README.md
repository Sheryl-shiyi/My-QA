# My Q&A

A working set of answers to real questions about the Red Hat AI product portfolio. All responses are based on publicly available documentation and do not contain any sensitive or customer-specific information.

## Contents

Each folder holds one batch of questions and has its own README with a summary table. Newest batches first.

### [November 2026: Networking, certificates, Models-as-a-Service and MLflow](2026-11-networking-certs-maas-mlflow/)

| Question | Product | What it covers |
|---|---|---|
| [What network traffic does OpenShift AI need in a deny-all environment?](2026-11-networking-certs-maas-mlflow/01-networking-and-networkpolicies-answers.md) | OpenShift AI 3.5 | Traffic flows between components and namespaces, the NetworkPolicies the operator creates and the ones you add, cluster service dependencies, flows for MaaS, EvalHub and MLflow, and outbound traffic in disconnected environments |
| [How do we make OpenShift AI trust our internal CA?](2026-11-networking-certs-maas-mlflow/02-certificates-and-internal-ca-answers.md) | OpenShift AI 3.5 | Distributing a custom root CA, which components use the CA bundle, EvalHub to NeMo Guardrails with a custom CA, and certificates for exposed endpoints |
| [How do Models-as-a-Service maturity, multi-tenancy and subscriptions work?](2026-11-networking-certs-maas-mlflow/03-models-as-a-service-maas-answers.md) | OpenShift AI 3.5 | GA versus Technology Preview, tenant isolation, API keys, per-user token limits, users in several groups, and current limitations |
| [How is MLflow integrated into OpenShift AI, and how do we run it securely?](2026-11-networking-certs-maas-mlflow/04-mlflow-answers.md) | OpenShift AI 3.5 | Integration and support status, workspaces and access control, PostgreSQL and S3 storage, and TLS with an internal CA |

### [November 2026: Restricting outbound access from OpenShift AI](2026-11-restrict-egress/)

| Question | Product | What it covers |
|---|---|---|
| [Can we stop OpenShift AI users from reaching a website, a registry or Hugging Face?](2026-11-restrict-egress/restrict-websites-and-model-sources.md) | OpenShift AI 3.5 | Blocking websites and Hugging Face with an EgressFirewall, and blocking model registries with image registry sources |

### [October 2026: Getting started with OpenShift AI](2026-10-getting-started/)

| Question | Product | What it covers |
|---|---|---|
| [Which components of OpenShift AI should we enable?](2026-10-getting-started/which-components-to-enable.md) | OpenShift AI 3.5 | What each DataScienceCluster component does, the console defaults, and the dashboard flags and operator prerequisites that catch people out |
| [What level of permissions should users have — admin or user?](2026-10-getting-started/admin-or-user-permissions.md) | OpenShift AI 3.5 | Platform user types, group configuration, and project-level roles |
| [Where should we point users to learn OpenShift AI?](2026-10-getting-started/where-to-point-users.md) | OpenShift AI 3.5 | In-product learning resources, Red Hat Developer learning paths, and the documentation by role and task |
