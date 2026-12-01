# My Q&A

A working set of answers to real questions about the Red Hat AI product portfolio. All responses are based on publicly available documentation and do not contain any sensitive or customer-specific information.

## Contents

| Question | Product | What it covers |
|---|---|---|
| [Which components of OpenShift AI should we enable?](rhoai-35-which-components-to-enable.md) | OpenShift AI 3.5 | What each DataScienceCluster component does, the console defaults, and the dashboard flags and operator prerequisites that catch people out |
| [What level of permissions should users have — admin or user?](rhoai-35-admin-or-user-permissions.md) | OpenShift AI 3.5 | Platform user types, group configuration, and project-level roles |
| [Where should we point users to learn OpenShift AI?](rhoai-35-where-to-point-users.md) | OpenShift AI 3.5 | In-product learning resources, Red Hat Developer learning paths, and the documentation by role and task |
| [What network traffic does OpenShift AI need in a deny-all environment?](Nov2027_QA/01-networking-and-networkpolicies-answers.md) | OpenShift AI 3.5 | Traffic flows between components and namespaces, the NetworkPolicies the operator creates and the ones you add, cluster service dependencies, flows for MaaS, EvalHub and MLflow, and outbound traffic in disconnected environments |
| [How do we make OpenShift AI trust our internal CA?](Nov2027_QA/02-certificates-and-internal-ca-answers.md) | OpenShift AI 3.5 | Distributing a custom root CA, which components use the CA bundle, EvalHub to NeMo Guardrails with a custom CA, and certificates for exposed endpoints |
| [How do Models-as-a-Service maturity, multi-tenancy and subscriptions work?](Nov2027_QA/03-models-as-a-service-maas-answers.md) | OpenShift AI 3.5 | GA versus Technology Preview, tenant isolation, API keys, per-user token limits, users in several groups, and current limitations |
| [How is MLflow integrated into OpenShift AI, and how do we run it securely?](Nov2027_QA/04-mlflow-answers.md) | OpenShift AI 3.5 | Integration and support status, workspaces and access control, PostgreSQL and S3 storage, and TLS with an internal CA |
