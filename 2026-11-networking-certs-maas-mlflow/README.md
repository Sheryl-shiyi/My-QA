# Networking, certificates, Models-as-a-Service and MLflow

**Applies to:** OpenShift AI 3.5. **Date:** November 2026.

| Question | What it covers |
|---|---|
| [What network traffic does OpenShift AI need in a deny-all environment?](01-networking-and-networkpolicies-answers.md) | Traffic flows between components and namespaces, the NetworkPolicies the operator creates and the ones you add, cluster service dependencies, flows for MaaS, EvalHub and MLflow, and outbound traffic in disconnected environments |
| [How do we make OpenShift AI trust our internal CA?](02-certificates-and-internal-ca-answers.md) | Distributing a custom root CA, which components use the CA bundle, EvalHub to NeMo Guardrails with a custom CA, and certificates for exposed endpoints |
| [How do Models-as-a-Service maturity, multi-tenancy and subscriptions work?](03-models-as-a-service-maas-answers.md) | GA versus Technology Preview, tenant isolation, API keys, per-user token limits, users in several groups, and current limitations |
| [How is MLflow integrated into OpenShift AI, and how do we run it securely?](04-mlflow-answers.md) | Integration and support status, workspaces and access control, PostgreSQL and S3 storage, and TLS with an internal CA |
