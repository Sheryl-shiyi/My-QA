# 3. Models-as-a-Service (MaaS)

**Applies to:** Red Hat OpenShift AI (RHOAI) 3.5 Self-Managed, generative AI components. Red Hat Connectivity Link links point to version 1.4, the version RHOAI 3.5 requires for Models-as-a-Service.

---

## 3.1 What is available today, and what is GA versus Tech Preview? Tech Preview is mentioned in several places, so we want to understand what it means for support and whether we can use it in production.

**Short answer:** The core of Models-as-a-Service (MaaS) is Generally Available (GA) and fully supported in RHOAI 3.5: a governed gateway in front of models served with llm-d, subscriptions with token limits, authorization policies and API keys. GA capabilities also include external OIDC authentication and OpenAI-compatible routing on `/v1/chat/completions`. Multi-tenancy, external models, the plain vLLM runtime option and the usage dashboards are Technology Preview (TP). The external metering integration is Developer Preview (DP). TP features are not covered by production SLAs, Red Hat does not recommend them for production, and support cases for them can only be opened at Severity 3 or 4. We recommend running production on the GA scope and evaluating the TP pieces on a non-production cluster.

### What is in 3.5, and at which maturity

| Capability | Maturity in 3.5 | Notes |
|---|---|---|
| Governed gateway for models served with llm-d (`LLMInferenceService`), published to MaaS as a `MaaSModelRef` | GA | The gateway applies authentication, authorization and token limits without changes to the model server |
| Subscriptions (`MaaSSubscription`): token limits per model, priority for users who hold several subscriptions | GA | See 3.3 |
| Authorization policies (`MaaSAuthPolicy`): which groups may call which models | GA | |
| API keys (`sk-oai-` prefix): self-service and administrator-managed, with expiry and revocation | GA | See 3.2 |
| Usage metrics in OpenShift user workload monitoring | Part of the GA deployment (no TP label) | User Workload Monitoring is a MaaS prerequisite |
| OpenAI-compatible body-based routing: `POST /v1/chat/completions` with the model name in the request body | GA | Path-based routing remains supported |
| External OIDC authentication | GA | Users from your identity provider don't need OpenShift accounts |
| Dashboard: *MaaS governance* page in Settings, *Subscriptions* tab in Gen AI studio | GA | |
| Models deployed with the *vLLM on MaaS* option (plain vLLM without the llm-d scheduler, dashboard flag `vLLMDeploymentOnMaaS`) | TP | |
| External models (`ExternalProvider`, `ExternalModel`): OpenAI, Anthropic, AWS Bedrock, Azure OpenAI, Google Vertex AI, including the *External models* dashboard tab | TP | The MaaS gateway calls the provider, so traffic leaves the cluster |
| Multi-provider API passthrough (`/v1/messages`, `/v1/responses`) for external models | TP | Not metered by MaaS subscriptions (see 3.4) |
| Multi-tenancy (`AITenant`): a gateway, namespace and MaaS API instance per tenant | TP | See 3.2 |
| MaaS observability dashboard and CSV export | TP | Showback, not billing |
| Loki-based showback with 30-day retention, and user-scoped usage dashboards | TP | Announced in the release notes; the 3.5 documentation has no procedure for it yet |
| External metering integration (per-request usage webhook, pre-inference credit check) | DP | |

**Platform scope:**
- MaaS is GA on x86_64 and aarch64. It isn't offered on IBM Power or IBM Z.
- Prerequisites: OpenShift 4.20 or later (the MaaS prerequisites say 4.19.9 or later, but the 3.5 installation requirements require 4.20 or later for llm-d, which MaaS depends on), llm-d distributed inference, Red Hat Connectivity Link 1.4.x (which provides Kuadrant, Authorino and Limitador), User Workload Monitoring, and a PostgreSQL 14 or later database that you provide.
- Red Hat Connectivity Link is included in Red Hat AI subscriptions for MaaS use cases only.
- Only models served as `LLMInferenceService` and external models can be published. The documentation recommends `LLMInferenceService` for generative workloads that should move to MaaS, and the 3.5 `MaaSModelRef` CRD accepts no other backend. A model served as a classic KServe `InferenceService` therefore can't be put behind MaaS.

### What Technology Preview means

Every TP feature in the RHOAI documentation carries this statement:

> Technology Preview features are not supported with Red Hat production service level agreements (SLAs) and might not be functionally complete. Red Hat does not recommend using them in production. These features provide early access to upcoming product features, enabling customers to test functionality and provide feedback during the development process.

The Red Hat *Technology Preview Features Support Scope* adds the following:

- **Support cases:** "Customers can open support cases for Technology Preview features only at Severity 3 or 4."
- **No guarantee of GA:** "Red Hat cannot guarantee that a Technology Preview feature will become generally available or supported."
- **Upgrades and data:** you "might not be able to upgrade seamlessly to a subsequent release of that feature", and there "may not be any migration path from the Technology Preview to General Availability (GA) release installations".
- **Security fixes:** "Technology Preview releases, features, and components are exempt from Red Hat's standard vulnerability management processes." The exemption doesn't apply when the TP functionality is enabled by default or can't be isolated from supported components.

Red Hat's article comparing the two preview types summarises TP support as "LIMITED support by Red Hat. Customers can open support cases, file bugs, and request feature enhancements. However, support is provided with NO commercial SLA and no commitment to implement any changes." It also says TP functionality is, "with rare exceptions, on Red Hat's product roadmap for a future release".

### What Developer Preview means

> Developer Preview features are not supported by Red Hat in any way and are not functionally complete or production-ready. Do not use Developer Preview features for production or business-critical workloads.

DP features might have no documentation, can change or disappear at any time, and you can't open support cases for them.

### Can we use Technology Preview in production?

Red Hat doesn't block it technically, but we advise against it for anything business-critical:
- A problem in a TP component gets at most a Severity 3 response, without an SLA.
- A later release can change the API or require a reinstall.
- Vulnerability fixes for the TP part aren't guaranteed, which matters for your security team.

In practice:
- **Production:** use the GA scope: llm-d models, subscriptions, authorization policies, API keys and external OIDC.
- **Non-production:** evaluate multi-tenancy, external models and the dashboards now, so you're ready when they reach GA.
- **The TP pieces are opt-in.** You switch them on with a dashboard flag (`vLLMDeploymentOnMaaS`, `externalModels`), by creating their resources (`AITenant` for additional tenants, `ExternalProvider` and `ExternalModel`), or by setting up the observability stack the dashboard needs.
- **If one of them is critical for you,** tell your Red Hat account team. Customer demand is an input to GA priorities.

**Learn more:**
- Models-as-a-Service overview: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/deploy-and-manage-models-as-a-service#maas-overview_maas-deploy (the capability list, with the TP label on each TP capability)
- MaaS prerequisites: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/deploy-and-manage-models-as-a-service#maas-prerequisites_maas-deploy (OpenShift, Connectivity Link, PostgreSQL and monitoring requirements)
- RHOAI 3.5 release notes, Technology Preview features: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/release_notes/technology-preview-features_relnotes#three_5_ga_technology_preview_features (multi-tenancy, passthrough, the External models tab and Loki-based showback (the 3.4 TP items are further down the same page))
- RHOAI 3.5 release notes, Developer Preview features: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/release_notes/developer-preview-features_relnotes#three_5_ga_developer_preview_features (external metering integration for MaaS)
- RHOAI 3.5 release notes, new features and enhancements: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/release_notes/new-features-and-enhancements_relnotes (external OIDC, body-based routing, the MaaS governance page and the Subscriptions tab)
- RHOAI 3.4 release notes, new features: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.4/html/release_notes/new-features-and-enhancements_relnotes ("Models-as-a-Service now Generally Available")
- Technology Preview Features Support Scope: https://access.redhat.com/support/offerings/techpreview
- Developer Preview Support Scope: https://access.redhat.com/support/offerings/devpreview
- Developer and Technology Previews: how they compare: https://access.redhat.com/articles/6966848
- Red Hat OpenShift AI: supported configurations: https://access.redhat.com/articles/rhoai-supported-configs (MaaS GA per architecture, and Connectivity Link entitlement for MaaS)

---

## 3.2 How does multi-tenancy work? We are interested in how teams and tenants are isolated, and in authentication, API keys and tokens, quotas, rate limiting and cost allocation per tenant.

**Short answer:** MaaS offers two levels of separation. In the GA setup, all teams share one MaaS gateway and one control plane, and the platform team separates them by group: an authorization policy decides which groups may call which models, and a subscription sets their token limits. With multi-tenancy (`AITenant`, Technology Preview in 3.5), each tenant also gets its own gateway, namespace, MaaS API instance and, optionally, its own identity provider. GPUs and models, the PostgreSQL database, Authorino and Limitador, and the monitoring stack stay shared. Applications call models with API keys that are bound to one subscription and always expire. Limits count tokens, are enforced per user by Limitador, and return HTTP 429 when reached. Usage can be reported per subscription, model, cost center and (optionally) user, as showback rather than billing-grade metering.

### Separation in the GA setup: groups, subscriptions and authorization policies

- One gateway, `maas-default-gateway` in `openshift-ingress`, serves all models and the MaaS API.
- All subscriptions and authorization policies live in the default tenant's namespace, `models-as-a-service`, and RHOAI administrators manage them. Model owners publish models from their own projects; the `MaaSModelRef` stays in the model's namespace.
- A team is a group: an OpenShift group, or a group claim from your identity provider when you use external OIDC (GA).
- A request succeeds only if the user is covered by **both** an authorization policy for the model (otherwise `403 Forbidden`) and a subscription that includes the model (otherwise `429 Too Many Requests`, because no quota is defined).
- Users manage their own API keys. Administrators see all keys with owner, subscription, status and last use, and can create and revoke keys for users.

This works when one platform team governs access for everyone. It doesn't give a team its own endpoint, identity provider or administrators.

### Multi-tenancy with `AITenant` (Technology Preview)

| | GA setup (shared gateway) | Multi-tenancy (`AITenant`, TP) |
|---|---|---|
| Gateway | `maas-default-gateway` for everyone | One dedicated Gateway per tenant, which you create (`openshift-default` GatewayClass, HTTPS listener on port 443, unique hostname) |
| Subscriptions and authorization policies | Namespace `models-as-a-service` | Tenant namespace `ai-tenant-<name>`, managed by the tenant's administrators |
| MaaS API (`maas-api`) | One instance | One instance per tenant |
| Identity | OpenShift, or one external OIDC provider | Per tenant: its own OIDC provider, or OpenShift `TokenReview` |
| API keys | Valid on the shared gateway | Valid only on the tenant's own gateway. Another tenant's gateway answers `404` with "API key not found". |
| Delegated administration | No | The controller creates tenant-admin Roles. You create the RoleBindings. |
| Usage data | Labelled by subscription and model | Metrics, traces and logs also carry the tenant name |
| External models (TP) | Supported | Default tenant only |

**Still shared between tenants:** GPU compute and model weights, the PostgreSQL database that stores the API keys, the cluster itself, Authorino and Limitador, and the monitoring stack (Prometheus, Grafana, OpenTelemetry collectors). Tenants are separated at the API and identity level, not at the infrastructure level.

**Things to know:**
- **Who creates what:** you create the `AITenant` in the `ai-tenants` namespace. The controller then creates the tenant namespace, the tenant's `maas-api`, the gateway authentication and rate-limit policies, and the Roles. The Gateway, its Route and the RoleBindings are yours to create.
- **Networking:** label the infrastructure namespace and the model namespaces `maas.opendatahub.io/gateway-access-<tenant>=true` so their HTTPRoutes can attach to the tenant's Gateway. For the flows see 1.5 (Networking); for the listener certificate see 2.4 (Certificates).
- **Deleting a tenant:** delete its RoleBindings as well. The documentation warns that stale RoleBindings "can silently re-enable access for former authorized users if you re-create a tenant with the same name".
- **Sharing one model with several tenants:** the release notes mention "an access grant mechanism for exposing shared foundation models to specific tenants", but the 3.5 documentation doesn't describe how to configure it.
- **Prerequisites:** cert-manager, and tenant names of at most 41 characters.

### Authentication

| Caller | Credential | Used for |
|---|---|---|
| Applications and SDKs | API key: `Authorization: Bearer sk-oai-...` | Inference through the gateway (`/v1/chat/completions` and the per-model paths) |
| Users and automation that manage keys | OpenShift token (`oc whoami -t`), or a token from your OIDC provider | MaaS management API: create, list and revoke keys, list models and subscriptions |
| Dashboard users | OpenShift login | Gen AI studio and the playground. The playground and the *Endpoints* dialog create temporary keys that expire after 1 hour. |

**API keys:**
- **Storage:** the key is shown once, at creation. MaaS stores only a SHA-256 hash of the key, in PostgreSQL.
- **Expiry:** every key expires. The MaaS overview page says keys "can be permanent", but the key-creation options always set an expiry. Users pick 30, 60, 90 (default), 180 or 365 days, or a custom value, within the maximum the administrator sets (`maxExpirationDays`, 90 days if not set). A request above the maximum gets `400 Bad Request`. Changing the maximum doesn't affect existing keys.
- **One subscription per key:** the key is bound to a subscription when it is created. Deleting the subscription invalidates all of its keys.
- **Group snapshot:** a key keeps the user's groups from when it was created. Removing a user from a group doesn't stop their existing keys, so revoke them (single keys, or all keys of a user).
- **Inference only:** API keys are rejected on the key-management endpoints, so keys are created and revoked with an OpenShift or OIDC token, or in the dashboard.
- **Revocation delay:** revocation and policy changes take effect "after the Authorino cache expires". By default, this takes up to 60 seconds.

**External OIDC (GA):**
- **Configuration:** `clientId`, `issuerUrl` and `ttl` (signing-key cache, default 300 seconds) on the default tenant's `AITenant` resource, which the controller creates automatically.
- **Groups:** tokens must carry a `groups` claim, and group names in subscriptions and policies must match it exactly. No OpenShift group sync is needed. The token's `azp` claim must match the client ID.
- **Key creation:** OIDC users create API keys through the API, for example with `curl`. The dashboard uses OpenShift OAuth, so it can't create keys for them.
- **Internal CA:** the gateway's authentication service (Authorino, part of Connectivity Link) fetches the signing keys from your identity provider. The MaaS documentation doesn't cover trusting an issuer whose certificate comes from your internal CA. Validate this on a test cluster before you rely on it.

### Quotas and rate limiting

- **Token limits only:** limits are set per model in each subscription, with one or more windows in seconds, minutes or hours (for example `1m` and `24h`). The documentation describes no request-count limits.
- **Per user:** limits are counted per user, per subscription and model. There is no shared total for a group or a tenant (see 3.3).
- **Enforcement:** the MaaS controller generates the Connectivity Link policies (Kuadrant `TokenRateLimitPolicy`), and Limitador enforces them. You don't write these policies yourself.
- **At the limit:** the gateway returns HTTP 429 with `"type": "token_limit_error"` and the headers `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` and `Retry-After`.
- **What is metered:** MaaS reads the token usage from OpenAI Chat Completions responses. Requests in the passthrough formats (`messages`, `openai-responses`, TP) are not metered by MaaS subscriptions.
- **External models (TP):** the provider's own limit on the shared provider API key applies to all users together, on top of the per-user MaaS limits.
- **Per tenant (TP):** each tenant defines its own subscriptions, and therefore its own limits.

### Cost allocation per team or tenant

| What | Maturity | Details |
|---|---|---|
| Usage metrics in Prometheus | Part of the GA deployment | `authorized_hits_total` (tokens, by subscription and model), `authorized_calls_total` (requests, by subscription), `limited_calls_total` (rate-limited requests). With multi-tenancy (TP), the MaaS API metrics, traces and logs carry the tenant name. |
| Metric labels | Part of the GA deployment | Organization and model labels are on by default. The user and group labels (`captureUser`, `captureGroup`) are off by default, for privacy and cardinality reasons. |
| Cost metadata on subscriptions | Part of the GA deployment | Set in `spec.tokenMetadata` (`organizationId`, `costCenter`, `labels`) on the `MaaSSubscription`, and the cost center and organization ID appear as labels on the usage metrics. |
| Observability dashboard and CSV export | TP | Cluster administrators only. Filters by user, subscription and model, for up to 14 days or a custom range. |
| Loki-based showback and user-scoped dashboards | TP | 30-day retention for monthly cycles; users see only their own usage. Release notes only, no procedure yet. |
| External metering integration | DP | A usage event per request (identity, subscription, model, input and output tokens) sent to your HTTP endpoint, plus a pre-inference credit check. Invoices and rates are the external system's job. |

Red Hat positions all of this as showback: "The observability dashboard is designed for showback reporting, not as a billing-grade metering system. For production chargeback workflows that require precise billing data, access the `Limitador` metrics endpoint directly rather than using Prometheus or the dashboard CSV export."

A practical pattern: one subscription per team or cost center, with the cost center set in its metadata, and your FinOps tooling reading the subscription and cost-center labels from Prometheus or Limitador. Turn on the user label only after your privacy review.

**Learn more:**
- Multi-tenancy overview: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/deploy-and-manage-models-as-a-service#maas-multi-tenancy-overview_maas-multi-tenancy (what is isolated per tenant and what is shared)
- Multi-tenancy known limitations: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/deploy-and-manage-models-as-a-service#maas-multi-tenancy-known-limitations_maas-multi-tenancy (cross-tenant rejection, external models on the default tenant only)
- Tenant RBAC reference: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/deploy-and-manage-models-as-a-service#maas-tenant-rbac-reference_maas-multi-tenancy (what the tenant-admin Roles may do)
- Authorization policies: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/deploy-and-manage-models-as-a-service#maas-authorization-policies_maas-deploy (the gateway-scoped `AuthPolicy` and the cache behaviour)
- About external OIDC for MaaS: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/deploy-and-manage-models-as-a-service#about-maas-external-oidc_maas-oidc (authentication flow, group claims, key lifecycle)
- Manage API keys as an administrator: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/deploy-and-manage-models-as-a-service#managing-admin-api-keys_maas-deploy (view, create, revoke, and the group snapshot warning)
- Configure the API key expiration limit: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/deploy-and-manage-models-as-a-service#configure-api-key-expiration-limit_maas-deploy
- Create an API key (user): https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/use-models-as-a-service_maas-deploy#create-user-api-key_maas-user (subscription selection and expiry options)
- Token limit responses: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/use-models-as-a-service_maas-deploy#maas-token-limit-responses_maas-user (the 429 body and headers)
- MaaS observability overview: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/deploy-and-manage-models-as-a-service#maas-observability-overview_maas-deploy (metrics, labels and the showback statement)
- Enable MaaS telemetry: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/deploy-and-manage-models-as-a-service#enable-maas-telemetry_maas-deploy (`captureUser`, `captureGroup`, `captureOrganization`, `captureModelUsage`)
- Export MaaS usage data: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/deploy-and-manage-models-as-a-service#export-maas-usage-data_maas-deploy
- Token rate limiting in Kuadrant 1.4: https://docs.kuadrant.io/1.4.x/kuadrant-operator/doc/overviews/token-rate-limiting/ (how `TokenRateLimitPolicy` counts tokens (upstream of Connectivity Link))

---

## 3.3 How do subscriptions work in MaaS: are rate limits and quotas set on the group as a whole or per user? Can they be combined, for example a shared limit for the group and a per-user limit within it? What happens when a user belongs to multiple groups?

**Short answer:** Limits are set per model inside a subscription and enforced **per user**: every member of the subscription's groups gets the full limit individually. There is no shared pool for the group, and RHOAI 3.5 has no supported way to combine a group-wide cap with per-user limits. A user who belongs to several groups can hold several subscriptions. Each API key is bound to exactly one of them, chosen when the key is created (by default the one with the highest priority). Because budgets are counted per subscription, a user with keys for two subscriptions can use both budgets, so plan your subscriptions with that in mind.

### How a subscription is built

- **Who:** `owner.groups` (OpenShift groups or OIDC group names) and, optionally, `owner.users` (individual usernames). The dashboard form offers groups only.
- **What:** `modelRefs`, a list of models, each with one or more token limits (`limit` plus a `window` in seconds, minutes or hours). Each model needs at least one limit.
- **Priority:** a number that decides which subscription a new API key gets when the user doesn't choose one.
- **Access:** a subscription only defines quota. Users also need an authorization policy for the model. The dashboard can create a matching policy with the subscription, but later changes to the subscription aren't copied to it.

```yaml
apiVersion: maas.opendatahub.io/v1alpha1
kind: MaaSSubscription
metadata:
  name: team-a-standard
  namespace: models-as-a-service     # ai-tenant-<name> for an additional tenant (multi-tenancy, TP)
spec:
  owner:
    groups:
      - name: team-a                 # OpenShift group, or the group name in your OIDC token
    users: []                        # optional: individual usernames
  modelRefs:
    - name: granite-8b-instruct
      namespace: llm-models
      tokenRateLimits:
        - limit: 20000               # tokens per user per minute
          window: 1m
        - limit: 2000000             # and per user per day
          window: 24h
  priority: 10
```

The structure follows the YAML in the documented tier-to-subscription migration procedure. The second window and `priority` correspond to *Add token rate limit* and *Priority* in the dashboard form; their YAML names come from the 3.5 `MaaSSubscription` CRD (check with `oc explain maassubscription.spec`).

### Per group or per user?

Per user. The documentation states: "Token limits configured in MaaS subscriptions apply per-user within MaaS. These limits control individual user consumption." The counter is keyed on the subscription, the model and the username.

| Situation (subscription `team-a-standard`, 20,000 tokens per minute on one model) | Result |
|---|---|
| 50 members of `team-a` | Each member can use 20,000 tokens per minute. Together the group can use up to 1,000,000. |
| One user with three API keys for this subscription | The three keys share that user's 20,000 tokens per minute. |
| Limits of 20,000 per `1m` and 2,000,000 per `24h` | Both apply to each user. Whichever is reached first blocks. |
| A second model in the same subscription | It has its own limits. |
| The same user also has a key for another subscription that includes the model | That key has its own, separate budget. |

Changing a limit in a subscription "affects all users in the subscription groups": the setting is shared, the counters are not.

### Can a group cap and per-user caps be combined?

Not in 3.5. No field defines a shared group budget, and MaaS always counts per user. What you can do today:

1. **Several windows per user** in one subscription: a short window against bursts and a long one (for example `24h`) as a daily ceiling.
2. **Different per-user limits for different populations:** separate subscriptions, for example for `team-a` and `team-a-power-users`, each with its own limits.
3. **Derive and watch the group total:** the theoretical maximum is the number of members times the per-user limit. Monitor `authorized_hits_total` per subscription and alert on it.
4. **External models (TP):** the provider-side limit on the shared provider key acts as a cap for all users of that model, but once it is reached nobody can use the model until the provider resets it.
5. **External metering integration (DP):** its pre-inference credit check lets an external system enforce budgets. It is Developer Preview and not for production.

We don't recommend adding your own Connectivity Link rate-limit policies next to the ones MaaS generates; the MaaS documentation doesn't cover that. If a shared group budget is a firm requirement, you can request it as a feature enhancement (RFE) through a Red Hat support case.

### Users who belong to several groups

- **Access is the union:** any authorization policy that names one of the user's groups grants access, and every subscription that names one of their groups is available to them.
- **One subscription per key:** when creating a key in the dashboard, the user picks the subscription from a list. In the API they can name it; if they don't, the subscription with the highest priority is used. In the words of the documentation, "Priority only applies during API key creation."
- **After that, the key decides:** every request made with the key counts against the key's subscription. Some documentation pages describe priority more loosely ("the subscription with the highest priority level is used"); that refers to the default at key creation.
- **Both budgets are usable:** a user in two subscriptions that include the same model can create a key for each and use both limits. If you don't want that, don't give the same users overlapping subscriptions for the same model, or keep the limit of the secondary subscription small. The usage dashboard (TP) shows a separate row per subscription for each user, so this is visible.
- **Priority values:** use distinct, non-negative values such as 0, 10, 50 and 100. The documentation suggests -10 for sandbox subscriptions, but negative values are treated as 0 when the default is picked. Equal priorities are flagged on the subscription, and the documentation doesn't define which one wins, so use distinct values.
- **Group changes:** a key keeps the groups the user had when it was created. After joining a group, the user needs a new key to use that group's subscription. After leaving a group, their existing keys keep working until you revoke them or they expire.

**Learn more:**
- Models-as-a-Service subscriptions: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/deploy-and-manage-models-as-a-service#maas-subscriptions_maas-deploy (subscription properties and token limits)
- Priority levels: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/deploy-and-manage-models-as-a-service#priority_levels (selection at key creation, with examples)
- Create a subscription: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/deploy-and-manage-models-as-a-service#creating-maas-subscription_maas-deploy (groups, several token limits per model, the matching authorization policy)
- Migrate tiers to subscriptions: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/deploy-and-manage-models-as-a-service#migrate-maas-tiers-to-subscriptions_maas-deploy (the `MaaSSubscription` and `MaaSAuthPolicy` YAML structure, and the 403 versus 429 behaviour)
- About external models: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/deploy-and-manage-models-as-a-service#about-maas-external-models_maas-external-models (per-user subscription limits versus the shared provider limit)
- View your subscription limits (user): https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/use-models-as-a-service_maas-deploy#view-maas-subscription-limits_maas-user (choosing among several subscriptions for a model)
- Create an API key (user): https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/use-models-as-a-service_maas-deploy#create-user-api-key_maas-user (binding a key to a subscription)
- Token rate limiting in Kuadrant 1.4: https://docs.kuadrant.io/1.4.x/kuadrant-operator/doc/overviews/token-rate-limiting/ (the underlying policy type)
- How to Submit Feature Enhancements (RFE) Process for Red Hat Products: https://access.redhat.com/solutions/73513 (requesting an enhancement through a support case (Customer Portal login required))

---

## 3.4 What does the roadmap toward GA look like, and which limitations should we be aware of already now?

**Short answer:** MaaS itself is already GA, so the road to GA is about the Technology Preview pieces: multi-tenancy, external models, API passthrough, the vLLM runtime option and the usage dashboards. Red Hat hasn't published GA dates for them. The 3.6 Early Access release notes don't promote any of them; they add two new MaaS TP features instead. For production, plan around the GA scope, the MaaS known issues in the 3.5 release notes and the design limits below, and track the 3.6 and 3.7 release notes.

### Roadmap signals

- **No published GA dates.** For roadmap detail, ask your Red Hat account team for a roadmap briefing.
- **Announced in the 3.6 Early Access release notes (both TP):**
  - *Automatic tenant references:* MaaS derives a model's tenant from the gateway its HTTPRoute is attached to, so `spec.tenantRef` can be omitted.
  - *Embedding models under MaaS governance:* `/v1/embeddings` with authentication, rate limiting on input tokens, dedicated subscriptions and showback.
- **Unchanged in 3.6 EA:** none of the 3.5 MaaS TP features changes maturity.
- **Deprecations to plan for:**
  - The MaaS setting in the DataScienceCluster moved from `spec.components.kserve.modelsAsService` to `spec.components.aigateway.modelsAsAService`. The old field keeps working through 3.6.
  - The `Tenant` resource is deprecated and being replaced by `AITenant` and `MaasTenantConfig`.
- **Lifecycle:** 3.5 has an Extended Update Support channel (`eus-3.5`). Dates are on the RHOAI Self-Managed life cycle page.

### Known issues in the 3.5 release notes

| Issue | Symptom | Workaround |
|---|---|---|
| RHOAIENG-71638 | HTTP 500 or 503 under high concurrent load, even with healthy models: the gateway's call to Authorino times out after the 200 ms default, and timed-out calls are denied | Set `AUTH_SERVICE_TIMEOUT=2s` on the Connectivity Link Operator Subscription. Affects 3.4 and 3.5. |
| RHOAIENG-80360 | A gateway with `allowedRoutes.namespaces.from: All` lets any namespace attach an HTTPRoute that intercepts traffic for a model endpoint, including API keys, prompts and responses | Use a label-based namespace selector, as described in KCS 7145755 |
| RHOAIENG-83207 | With a secured gateway that selects namespaces by label, the internal MaaS API route in `redhat-ods-applications` is rejected and the dashboard's API Keys page shows "Error loading components" | `oc label namespace redhat-ods-applications maas-gateway-access=true` |
| RHOAIENG-76586 | With Connectivity Link 1.4.0 or 1.4.1 and batch gateway deployments, rate limiting silently stops working, and gateway pods can be OOMKilled | Connectivity Link 1.3.5 for batch gateways, or on 1.4.x a 2 Gi gateway memory limit plus an identity filter in the `AuthPolicy`, as described in the release notes |

### Limitations to design around

**Quotas and usage**
- Token limits only, counted per user and subscription. There are no request-count limits and no shared group or tenant budget (see 3.3).
- Passthrough formats (`messages`, `openai-responses`, TP) are not metered.
- Usage reporting is showback. The dashboards are TP and for cluster administrators only, and the per-user metric label is off by default.
- The MaaS documentation doesn't cover counter persistence. By default Limitador keeps counters in memory, so a Limitador restart resets the current windows. Connectivity Link documents Redis storage for persistent counters.

**API keys and identity**
- Every key expires (default maximum 90 days), so long-running applications need key rotation.
- Keys keep the user's groups from creation time. Revoke keys when someone leaves a team.
- Revocation and policy changes take effect after the authentication cache expires (60 seconds by default).
- Users from an external OIDC provider (GA) can't create keys in the dashboard.
- Changes to a subscription aren't copied to its authorization policy.

**Platform and networking**
- **Dependencies:** OpenShift 4.20 or later (required for llm-d; the MaaS prerequisites page says 4.19.9); Connectivity Link 1.4.x, where the gateway-scoped authorization policy needs Kuadrant v1.4.2 or later, so we recommend the latest 1.4.z; a PostgreSQL 14 or later database that you run; User Workload Monitoring, without which MaaS reports `Degraded`. Multi-tenancy also needs cert-manager.
- **Platform setup:** parts of it (Gateway, Kuadrant, Authorino) are covered by example manifests in a separate MaaS companion guide rather than in the product documentation.
- **Backends:** only `LLMInferenceService` models and external models (TP) can be published.
- **NetworkPolicies:** the documentation has no NetworkPolicy guidance for MaaS (see 1.5 (Networking)).
- **External models (TP):**
  - no custom CA for provider endpoints (see 2.2 (Certificates));
  - the provider key's quota is shared by all users;
  - if any external model uses the `messages` format, the gateway accepts `x-api-key` headers cluster-wide;
  - request bodies over 16 KB can be truncated unless OpenShift Service Mesh is 3.3.1 or later;
  - streaming responses are buffered during format translation.
- **Multi-tenancy (TP):** external models only on the default tenant; Gateways, Routes and RoleBindings are yours to create and clean up.

### Our recommendation

- Run production on the GA scope, and apply the RHOAIENG-71638 workaround and the KCS 7145755 gateway hardening from the start.
- Size token limits for automated workloads such as evaluation jobs. They consume far more tokens than interactive users and reach 429 quickly.
- Automate key rotation, and revoke keys when group membership changes.
- Evaluate the TP pieces on a non-production cluster and follow the 3.6 and 3.7 release notes.
- Request feature enhancements (RFEs) through a Red Hat support case for the gaps that matter to you, for example shared group budgets, CA trust for external models and a NetworkPolicy reference for MaaS.

**Learn more:**
- RHOAI 3.5 known issues: RHOAIENG-71638: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/release_notes/known-issues_relnotes#known-issues_RHOAIENG-71638_relnotes (HTTP 500 under load, with the full workaround)
- RHOAIENG-80360 (https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/release_notes/known-issues_relnotes#known-issues_RHOAIENG-80360_relnotes), RHOAIENG-83207 (https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/release_notes/known-issues_relnotes#known-issues_RHOAIENG-83207_relnotes) and RHOAIENG-76586 (https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/release_notes/known-issues_relnotes#known-issues_RHOAIENG-76586_relnotes): the other MaaS-related known issues
- KCS 7145755: Insecure MaaS gateway configuration can allow unauthorized route hijacking: https://access.redhat.com/solutions/7145755
- 3.6 Early Access release notes, Technology Preview features: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/3.6_early_access_release_notes/release-notes-3-6-ea2_release-notes-3-6-ea2#technology-preview-3-6-ea2_release-notes-3-6-ea2 (automatic tenant references and embedding models)
- Passthrough limitations: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/deploy-and-manage-models-as-a-service#passthrough-limitations_maas-external-models (metering, 16 KB bodies, streaming)
- Multi-tenancy known limitations: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/deploy-and-manage-models-as-a-service#maas-multi-tenancy-known-limitations_maas-multi-tenancy
- MaaS configuration: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/deploy-and-manage-models-as-a-service#maas-configuration_maas-deploy (the move to `spec.components.aigateway` and the deprecated field)
- Red Hat Connectivity Link 1.4 release notes: https://docs.redhat.com/en/documentation/red_hat_connectivity_link/1.4/html/release_notes/rhcl-release-notes (the 1.4.z updates)
- Configure Redis storage for rate limiting (Connectivity Link 1.4): https://docs.redhat.com/en/documentation/red_hat_connectivity_link/1.4/html/install_connectivity_link/rhcl-install-on-ocp#configure-redis_install-on-ocp
- Red Hat OpenShift AI Self-Managed life cycle: https://access.redhat.com/support/policy/updates/rhoai-sm/lifecycle
- How to Submit Feature Enhancements (RFE) Process for Red Hat Products: https://access.redhat.com/solutions/73513 (requesting an enhancement through a support case (Customer Portal login required))

