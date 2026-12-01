# 4. MLflow

**Applies to:** Red Hat OpenShift AI (RHOAI) 3.5 Self-Managed, generative AI use of MLflow: experiment tracking, tracing, prompts and evaluation results.

---

## 4.1 How is MLflow integrated into OpenShift AI 3.5, and what is supported?

**Short answer:** MLflow is generally available (GA) in RHOAI 3.5. It is a `DataScienceCluster` component (`mlflowoperator`) that is disabled by default. A cluster administrator enables it and creates one `MLflow` resource, which deploys a single shared, multi-tenant MLflow tracking server in `redhat-ods-applications`. Every data science project is an MLflow workspace on that server. The dashboard and workbenches use it out of the box. AI pipelines and EvalHub use it once you enable MLflow on the pipeline server (`spec.mlflow` in the `DataSciencePipelinesApplication`) and set the MLflow tracking URI on the EvalHub resource. Several generative AI features built on top of MLflow are still Technology Preview: playground tracing, prompt management in Gen AI studio, global prompt registry namespaces and the EvalHub comparison view.

### What is supported

| Capability | Status in 3.5 | What it gives you |
|---|---|---|
| MLflow Operator and tracking server: experiments, runs, traces, registered models, prompts, evaluation datasets | GA | One shared server with project-scoped workspaces and OpenShift RBAC (see 4.2) |
| Dashboard page **Develop & train > Experiments (MLflow)** | GA | The MLflow UI embedded in the dashboard, with a **GenAI** view (Overview, Traces, Sessions) and a **Model training** view (Runs, Models, Traces). The full MLflow UI is also in the dashboard **Applications** menu. |
| Workbench integration | GA | Workbenches get the tracking URI, `MLFLOW_TRACKING_AUTH=kubernetes-namespaced` and an MLflow RoleBinding automatically. All workbench images except the minimal one include the MLflow SDK. |
| AI pipelines integration (`DataSciencePipelinesApplication` `spec.mlflow`) | GA | One parent MLflow run per pipeline run and a nested run per task, with inputs, scalar metrics and status (not artifacts). Optionally injects the tracking variables into task containers. A pipeline run still completes if MLflow is unreachable. |
| Kubeflow Trainer, Kubeflow SDK and AI Hub integration | GA | Listed in the 3.5 release notes. The 3.5 documentation has no separate procedure for these yet. |
| Trace archival to S3-compatible storage | GA | A CronJob moves older trace payloads out of PostgreSQL; archived traces stay searchable (see 4.3) |
| EvalHub results in MLflow | GA | Evaluation jobs that name an experiment log their results as MLflow runs |
| IBM Power | Supported | |
| Playground tracing in Gen AI studio | Technology Preview | Playground requests are traced with OpenTelemetry and stored in MLflow. Needs the platform observability stack and the `genAiTracing` dashboard flag. The Gen AI playground itself is Technology Preview. |
| Prompt management in Gen AI studio | Technology Preview | Saves and versions system instructions in the MLflow prompt registry, scoped to the project |
| Global prompt registry namespaces | Technology Preview | A shared namespace of curated prompts that all teams can read and only administrators can change (see 4.2) |
| EvalHub side-by-side run comparison | Technology Preview | An embedded MLflow comparison view in the dashboard |
| OpenCode coding agent with MLflow tracing | Technology Preview | |
| Claude Code and OpenClaw agent starter kits with MLflow tracing | Developer Preview | |

**Not included in 3.5.** The MLflow AI Gateway, the MLflow Assistant and server-side job execution are switched off in the RHOAI 3.5 MLflow server. Storage options are limited to PostgreSQL or SQLite for metadata and S3-compatible or file storage for artifacts (see 4.3).

### How it is deployed

1. **Enable the component.** The default `managementState` is `Removed`.

   ```bash
   oc patch datasciencecluster default-dsc --type=merge \
     -p '{"spec":{"components":{"mlflowoperator":{"managementState":"Managed"}}}}'
   ```

   This deploys the MLflow Operator in `redhat-ods-applications`, configures the workbench controller for MLflow and turns on the MLflow pages in the dashboard. The `dashboardConfig.mlflow` flag is deprecated; `mlflowPipelines` still controls the MLflow column in pipeline run tables.

2. **Create the `MLflow` resource** (`mlflow.opendatahub.io/v1`). It is cluster-scoped and must be named `mlflow`, so there is exactly one per cluster. The operator runs the server in `redhat-ods-applications`. A production example with PostgreSQL and S3 is in 4.3.

3. **Verify:**

   ```bash
   oc get mlflow mlflow -o jsonpath='{.status.version}{"\n"}{range .status.conditions[*]}{.type}={.status}{"\n"}{end}'
   oc get pods -n redhat-ods-applications -l app=mlflow
   ```

### How clients reach it

| Client | Address | Authentication |
|---|---|---|
| Users, workbenches, your own pods and workstations | `https://rh-ai.apps.<cluster-domain>/mlflow`, through the platform gateway | OpenShift user token or service account token, through the `kubernetes-namespaced` SDK plugin (MLflow SDK 3.11 or later: `pip install "mlflow[kubernetes]>=3.11"`) |
| Platform components | `https://mlflow.redhat-ods-applications.svc:8443/mlflow`, the internal Service (published in `.status.address.url`) | The caller's own token |

The dashboard back end and AI pipelines use the internal address from the `MLflow` status. EvalHub uses the `MLFLOW_TRACKING_URI` you set on the EvalHub resource. TLS on both paths is covered in 4.4, and the network flows in 1.5 (Networking).

### Things to know

- **Create `MLflow` before EvalHub.** Known issue RHOAIENG-67534: if the `MLflow` resource is created after the evaluation resource, new evaluation runs from the dashboard fail with "Workspace context is required for this request". Create `MLflow` first.
- **Workbenches managed with GitOps.** The dashboard adds the annotation `opendatahub.io/mlflow-instance: mlflow` to workbenches it creates. If you manage `Notebook` resources yourself, add it in your manifests. To remove it, stop the workbench first; a webhook rejects the change otherwise.
- **Server version.** Check `.status.version` on your cluster. Clients need MLflow SDK 3.11 or later.

**Learn more:**
- MLflow for experiment tracking: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_with_mlflow/about-mlflow_mlflow (the single shared instance, workspaces and the RBAC model)
- Install and configure MLflow: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_with_mlflow/installing-mlflow_mlflow (the DSC patch and the `MLflow` resource examples)
- Track experiments with MLflow in workbenches: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_with_mlflow/tracking-experiments-with-mlflow-in-workbenches (the annotation, injected variables and RoleBinding)
- Track pipeline experiments with MLflow: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_with_ai_pipelines/tracking-pipeline-experiments-with-mlflow_ai-pipelines (the DSPA `spec.mlflow` settings)
- Track and compare MLflow experiments: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_with_mlflow/track-and-compare-mlflow-experiments_mlflow (the dashboard page and its GenAI view)
- How tracing works in the playground (https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/experimenting_with_models_in_the_gen_ai_playground/how-tracing-works-in-the-playground_rhoai-user) (Technology Preview)
- Configure MLflow experiment tracking for evaluation jobs: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/evaluating_ai_systems/evaluating-llms-with-evalhub_evaluate#evalhub-configure-mlflow-experiment-tracking_evaluate
- Technology Preview features: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/release_notes/technology-preview-features_relnotes ("MLflow is no longer a Technology Preview feature" and the Technology Preview generative AI features listed above)
- New features and enhancements: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/release_notes/new-features-and-enhancements_relnotes (the 3.5 pipelines and training integration and trace archival)
- Known issue RHOAIENG-67534: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/release_notes/known-issues_relnotes#known-issues_RHOAIENG-67534_relnotes

---

## 4.2 How are multi-tenancy and access control handled between projects and teams?

**Short answer:** Through OpenShift projects and RBAC; there is no separate MLflow user management. Each project is an MLflow workspace on the shared server. MLflow authorizes API calls with SelfSubjectAccessReviews made with the caller's own token: it asks the Kubernetes API whether the caller may perform that action on an MLflow pseudo-resource in that project's namespace. Users with the admin, edit or view role on a project get the matching MLflow rights there and nowhere else. Isolation is logical: all workspaces share one metadata database and, by default, one artifact bucket with a separate prefix per project. A project can move its artifacts to its own bucket.

### Workspaces

- **One workspace per project.** A workspace exists as long as its project does. The MLflow API can't create or delete workspaces; you manage them as projects in the dashboard or with `oc`.
- **Choosing the workspace.** With `MLFLOW_TRACKING_AUTH=kubernetes-namespaced`, the SDK uses the pod's service account namespace, or the namespace of the current `kubeconfig` context on a workstation. To work in another project, call `mlflow.set_workspace("<project>")` or set `MLFLOW_WORKSPACE`. That only works where the caller has RBAC in that project. `mlflow.list_workspaces()` shows what a caller can access.
- **Which namespaces appear.** Platform namespaces (`openshift-*`, `kube-*`, `redhat-ods-*` and a few others) are never workspaces. The `MLflow` resource also has a `spec.workspaceLabelSelector` field (not yet documented) that limits workspaces to labelled namespaces, for example `opendatahub.io/dashboard: "true"` for data science projects.

### Authorization model

| Pseudo-resource (API group `mlflow.kubeflow.org`) | Covers |
|---|---|
| `experiments` | Experiments, runs, traces, artifacts, logged models and scorers |
| `registeredmodels` | Registered models, model versions and prompts |
| `datasets` | Evaluation datasets |

These are not real Kubernetes objects; they exist only for RBAC checks. Reading uses `get` and `list`, writing into an existing experiment (new runs, metrics, traces) uses `update`, and `create` and `delete` do what they say. Whether a request arrives through the gateway or the internal Service, MLflow makes the check itself.

| OpenShift role on the project | Dashboard project role | MLflow access in that project |
|---|---|---|
| `view` | Not offered in the dashboard; bind it with `oc` | Read |
| `edit` | Contributor | Read, create, update and delete. Can also create the project's `MLflowConfig` (per-project bucket, below). |
| `admin` | Admin | Same as `edit` |

The MLflow roles are aggregated into these standard roles (`mlflow-operator-mlflow-view` into view, edit and admin; `mlflow-operator-mlflow-edit` into edit and admin), so people need nothing extra. If you bind `mlflow-operator-mlflow-edit` directly instead of `edit`, also bind `mlflow-operator-mlflow-view`, because the edit role alone doesn't grant read. The dashboard's Experiments page calls MLflow with the signed-in user's token, so each user sees only the projects they can access.

### Service accounts and automation

| Workload | MLflow access | How it is granted |
|---|---|---|
| Workbenches | Read and write in their own project | Automatic RoleBinding `<workbench>-mlflow` to the ClusterRole `mlflow-operator-mlflow-integration`, deleted with the workbench |
| AI pipelines | Write experiments in their own project | Authentication is preconfigured: the pipeline runner Role grants `get`, `list`, `create` and `update` on `experiments`. |
| EvalHub jobs | Their tenant project | Labelling the tenant namespace creates a RoleBinding for the job service account |
| Your own applications, agents and CI jobs | What you grant | A RoleBinding to `mlflow-operator-mlflow-integration` (`get`, `list`, `create`, `update`; no delete), or a narrower Role |

Standard integration access for an agent's service account:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: rag-agent-mlflow
  namespace: team-a
subjects:
- kind: ServiceAccount
  name: rag-agent
  namespace: team-a
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: mlflow-operator-mlflow-integration
```

Limit a production agent to writing traces into one experiment, matched by name:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: chatbot-trace-writer
  namespace: team-a
rules:
- apiGroups: ["mlflow.kubeflow.org"]
  resources: ["experiments"]
  resourceNames: ["chatbot-prod"]
  verbs: ["get", "list", "update"]
```

`create` can't be limited by name, so create the experiment beforehand.

**We recommend RoleBindings in each project, not ClusterRoleBindings.** The check is made per namespace, so a ClusterRoleBinding to `mlflow-operator-mlflow-integration` lets that service account write into every team's workspace. The same applies to people: a cluster-wide `view` binding gives read access to all workspaces.

### Sharing between teams

- **Project to project:** give the other team's group `view` (read) or `edit` on your project. They then select your workspace with `mlflow.set_workspace()`.
- **Global prompt registry namespace (Technology Preview):** an administrator selects a project under **Settings > General settings > Global project** in the dashboard (or sets `spec.globalMLflowNamespaces` in `OdhDashboardConfig`) and labels the namespace `opendatahub.io/global-mlflow-workspace=mlflow`. The MLflow Operator then creates RoleBindings in it: read for the groups in the `Auth` resource's `allowedGroups` and `adminGroups`, write for `adminGroups` only. Users can load those prompts in Gen AI studio and use **Save As** to copy one into their own project. Only one global namespace is supported.

### Data isolation

- **Metadata:** one database for all workspaces. Every record belongs to a workspace and the server enforces the boundary on each request. The documentation describes this as logical isolation of experiments, runs, registered models, prompts, datasets and traces per workspace.
- **Artifacts, default:** stored under `<artifact root>/workspaces/<project>` in the storage configured on the `MLflow` resource. With `serveArtifacts: true`, only the MLflow server holds the bucket credentials, and clients can't choose their own artifact location while workspaces are enabled.
- **Artifacts, per-project bucket:** the project creates an S3 connection named `mlflow-artifact-connection` and an `MLflowConfig` named `mlflow`. New experiments in that project then use that bucket. MLflow doesn't proxy these artifacts, so clients in the project need the S3 credentials, network access to the endpoint and trust for its certificate.
- **Physical separation:** 3.5 runs one MLflow server per cluster, so a separate database per team isn't possible. A team that requires that would need its own cluster.
- **Network:** the MLflow Operator creates a NetworkPolicy named `mlflow` in `redhat-ods-applications` that admits TCP 8443 to the MLflow pods from all namespaces, and the `MLflow` resource has no field to narrow it. Separation between tenants is therefore done by authentication and RBAC, not by network rules. See 1.2 (NetworkPolicies).

**Learn more:**
- MLflow for experiment tracking: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_with_mlflow/about-mlflow_mlflow (workspaces, SelfSubjectAccessReview and the role mapping)
- RBAC model for MLflow API usage: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_with_mlflow/installing-mlflow_mlflow#rbac-model-api-usage_mlflow (pseudo-resources, `resourceName` granularity and the global namespace RoleBindings)
- Aggregate cluster roles: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_with_mlflow/installing-mlflow_mlflow#reference-aggregate-cluster-roles_mlflow (`mlflow-operator-mlflow-view`, `-edit` and `-integration`)
- Configure project-specific S3 artifact storage: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_with_mlflow/installing-and-authenticating-mlflow-sdk_mlflow#configuring-project-specific-s3-artifact-storage_mlflow (`MLflowConfig` and `mlflow-artifact-connection`)
- MLflow workbench environment variables and annotations: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_with_mlflow/tracking-experiments-with-mlflow-in-workbenches#mlflow-workbench-environment-variables-reference_mlflow (the `<workbench>-mlflow` RoleBinding)
- Configure global prompt registry namespaces (https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/managing_resources/customizing-the-dashboard#configuring-global-prompt-registry-namespaces_dashboard) (Technology Preview)
- MLflow workspaces (mlflow.org): https://mlflow.org/docs/latest/self-hosting/workspaces/getting-started/ (the upstream workspace concept the RHOAI server uses)

---

## 4.3 What is recommended for the backend and artifact storage, for example a database and S3-compatible storage?

**Short answer:** For production, use PostgreSQL for metadata (tracking data and the model and prompt registry) and S3-compatible object storage for artifacts, with artifacts served through the MLflow server. SQLite on a persistent volume is for development and testing only and limits you to one replica. Keep the database URI in a Secret (`backendStoreUriFrom`), run two or more replicas, and turn on trace archival so that generative AI traces don't keep growing the database. MySQL, Google Cloud Storage and Azure Blob Storage are not options in 3.5. Red Hat doesn't publish sizing, high-availability or backup guidance for MLflow, so plan PostgreSQL availability, database backups and bucket protection as for any other stateful service.

### Supported combinations

| | Production | Development and test |
|---|---|---|
| Metadata store (`backendStoreUri` or `backendStoreUriFrom`) | PostgreSQL (`postgresql://`) | SQLite (`sqlite://`) on the volume from `spec.storage` |
| Model and prompt registry (`registryStoreUri`) | Defaults to the same database | Same |
| Artifacts | S3-compatible object storage (`s3://`) | Files on the volume (`file://`) |
| Replicas | 2 or more | 1, because a PVC doesn't support multiple writers |

### Production example

Both Secrets go in `redhat-ods-applications`:

```bash
# Database URI, in the standard PostgreSQL format.
# sslmode=verify-full is explained in 4.4.
oc create secret generic mlflow-db-credentials -n redhat-ods-applications \
  --from-literal=backend-store-uri='postgresql://mlflow:<password>@pg.example.internal:5432/mlflow?sslmode=verify-full'

# S3 credentials and endpoint, passed to MLflow through envFrom.
# AWS_DEFAULT_REGION and AWS_SESSION_TOKEN are optional.
oc create secret generic mlflow-s3-credentials -n redhat-ods-applications \
  --from-literal=AWS_ACCESS_KEY_ID=<access-key> \
  --from-literal=AWS_SECRET_ACCESS_KEY=<secret-key> \
  --from-literal=MLFLOW_S3_ENDPOINT_URL=https://s3.example.internal
```

```yaml
apiVersion: mlflow.opendatahub.io/v1
kind: MLflow
metadata:
  name: mlflow                         # cluster-scoped; the name must be mlflow
spec:
  replicas: 2
  backendStoreUriFrom:
    name: mlflow-db-credentials
    key: backend-store-uri
  artifactsDestination: s3://my-mlflow-bucket/artifacts
  serveArtifacts: true                 # clients go through MLflow; only MLflow holds the S3 credentials
  envFrom:
    - secretRef:
        name: mlflow-s3-credentials
  traceArchival:                       # optional, recommended for generative AI tracing
    enabled: true
    schedule: "0 */6 * * *"
    location: s3://mlflow-trace-archive
    retention: 30d
```

With `serveArtifacts: true`, don't set `defaultArtifactRoot` to an `s3://` URI: clients would then bypass the server and try to reach the bucket directly. Run `oc explain mlflow.spec` for the full field list, including `resources` for the server container.

For development and test, the minimal form is:

```yaml
spec:
  backendStoreUri: sqlite:////mlflow/mlflow.db
  artifactsDestination: file:///mlflow/artifacts
  serveArtifacts: true                 # the 3.5 API rejects a file:// destination without it
  storage:
    accessModes: [ReadWriteOnce]
    resources:
      requests:
        storage: 10Gi
```

### Why we recommend serving artifacts through MLflow

- **Fewer flows and secrets.** Only the MLflow pods need the S3 credentials, a network path to the bucket and trust for its certificate. Pods in data science projects need only HTTPS to MLflow, which suits a deny-all network model.
- **When clients talk to S3 directly.** A per-project bucket (`MLflowConfig`, see 4.2) and the optional `MLFLOW_ENABLE_PROXY_MULTIPART_UPLOAD` and `MLFLOW_ENABLE_PROXY_MULTIPART_DOWNLOAD` client settings both make clients transfer artifacts to and from S3 themselves. Each client then needs credentials, egress to the S3 endpoint and the CA, too.

### Database

- **A dedicated database, owned by the MLflow user.** MLflow creates and upgrades its own schema, so give it a database of its own rather than a schema inside a shared one.
- **PostgreSQL only.** RHOAI 3.5 supports PostgreSQL, plus SQLite for development and test. The MLflow server doesn't include a MySQL driver.
- **Versions and providers.** Red Hat doesn't publish a list of supported PostgreSQL versions or tested S3-compatible providers.
- **Credential rotation.** Changing a Secret that the `MLflow` resource references triggers a rolling restart of MLflow.

### Availability, upgrades and backup

- **High availability:** two or more replicas, which requires PostgreSQL and S3 (PVC storage can't be shared between replicas). The operator doesn't create a PodDisruptionBudget or topology spreading constraints; the `MLflow` resource has `affinity`, `nodeSelector` and `tolerations` fields if you need to spread the pods.
- **Upgrades:** when the MLflow version changes, the operator scales MLflow to zero, runs a one-off migration Job and then restores the replicas. Expect a short MLflow outage during RHOAI upgrades that bring a new MLflow version, and back up the database first.
- **Backup and restore:** there is no built-in backup. Back up PostgreSQL (ideally with point-in-time recovery) and enable versioning or replication on the buckets. Restore the two together, because runs in the database point to artifacts in S3.
- **Sizing:** Red Hat doesn't publish figures. Size the server (`spec.resources`), the database and the buckets from a proof of concept. For generative AI workloads, traces are usually what grows the database, which is what trace archival addresses.

### Trace archival

Trace archival is GA. An operator-managed CronJob moves span payloads older than `retention` from PostgreSQL to `location` and keeps the trace metadata in PostgreSQL. Archived traces still open in the MLflow UI and API. The CronJob uses the same credentials as the server (`env` and `envFrom`). `location` should be S3; `file://` only works on shared ReadWriteMany storage. Users with edit or admin access to a project can set a per-experiment retention in the dashboard (**Edit Experiment > Trace archival retention**). A shorter retention takes effect automatically; a longer one only for experiments listed in `spec.traceArchival.longRetentionAllowlist`.

### Network policies toward the database and S3

The NetworkPolicy that the MLflow Operator creates already allows egress from the MLflow pods, and from its migration and archival jobs, to any destination on these ports:

| Port (TCP unless noted) | Purpose |
|---|---|
| 5432 | PostgreSQL |
| 443, 9000, 8333, 8334 | S3-compatible storage |
| 443, 6443, 8443 | Kubernetes API and other HTTPS services |
| 3306 | MySQL (not usable in 3.5, see above) |
| 53 and 5353, UDP and TCP | DNS |

If your database or object store listens on another port, add an egress rule through `spec.networkPolicyAdditionalEgressRules` (not yet documented). To pin MLflow's egress to your own database and S3 addresses instead of "any destination", `spec.networkPolicyEgressRules` (also not yet documented) replaces the default egress block. If the database or object store runs in the cluster behind its own deny-all policy, allow ingress from pods in `redhat-ods-applications` labelled `app.kubernetes.io/instance: mlflow`, which covers the server and its jobs. See 1.5 (Networking).

**Learn more:**
- Install and configure MLflow: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_with_mlflow/installing-mlflow_mlflow (the S3 credentials Secret and the development and production examples)
- MLflow and MLflowConfig configuration parameters: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_with_mlflow/installing-mlflow_mlflow#mlflow-configuration-parameters_mlflow (`replicas`, `backendStoreUriFrom`, `serveArtifacts` and the `traceArchival` fields)
- MLflow storage and database compatibility: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_with_mlflow/installing-and-authenticating-mlflow-sdk_mlflow#mlflow-storage-database-compatibility_mlflow (PostgreSQL and S3 for production, SQLite and file for development)
- Trace archival for MLflow: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_with_mlflow/mlflow-trace-archival-overview_mlflow
- Configure trace archival: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_with_mlflow/mlflow-trace-archival-overview_mlflow#configuring-mlflow-trace-archival_mlflow
- Configure project-specific S3 artifact storage: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_with_mlflow/installing-and-authenticating-mlflow-sdk_mlflow#configuring-project-specific-s3-artifact-storage_mlflow

---

## 4.4 How does TLS work toward internal services whose certificates are signed by our internal CA?

**Short answer:** Once your internal root CA is in the cluster-wide trusted CA bundle (see 2.1 (Certificates)), the MLflow server trusts your internal PostgreSQL and S3 endpoints with no MLflow-specific configuration. The MLflow pod builds a combined CA bundle and points its PostgreSQL, S3 and HTTP clients at it. PostgreSQL connections then use full certificate verification (`verify-full`), so the database must serve TLS with a certificate that chains to a trusted CA and matches the host name in the connection URI; otherwise MLflow doesn't start. In the other direction, clients reach MLflow over HTTPS, either through the dashboard address (the default ingress certificate, see 2.4 (Certificates)) or through the internal Service (an OpenShift service CA certificate).

### MLflow server to PostgreSQL and S3

The MLflow pod combines three sources into `/etc/pki/tls/certs/combined/ca-bundle.crt`:

| Source | Contains | How it gets there |
|---|---|---|
| Image trust store | Public CAs | Built in |
| `odh-trusted-ca-bundle` in `redhat-ods-applications`, both keys | `ca-bundle.crt`: the cluster-wide bundle, where your root lands if you follow 2.1. `odh-ca-bundle.crt`: the DSCInitialization `customCABundle`. | Automatic, as long as `trustedCABundle.managementState` is `Managed` |
| Optional ConfigMap named in `spec.caBundleConfigMap` (not yet documented) | Extra CAs for MLflow only | You create it in `redhat-ods-applications` |

The operator then sets these variables on the MLflow server, its migration Job and the trace archival CronJob:

| Variable | Read by | Value |
|---|---|---|
| `PGSSLROOTCERT` | PostgreSQL client (libpq) | The combined bundle |
| `PGSSLMODE` | PostgreSQL client (libpq) | `verify-full` |
| `AWS_CA_BUNDLE` | S3 client (boto3) | The combined bundle |
| `MLFLOW_S3_IGNORE_TLS` | MLflow S3 artifact store | `false` |
| `SSL_CERT_FILE`, `REQUESTS_CA_BUNDLE`, `CURL_CA_BUNDLE` | Python TLS and HTTP clients | The combined bundle |

**What your PostgreSQL server needs:**
- TLS enabled.
- A certificate whose subject alternative names include the exact host name used in the URI. For an in-cluster database, use the same `<service>.<namespace>.svc` name in both the URI and the certificate.
- A chain to a CA in the bundle: your internal root in the cluster-wide bundle, with the database sending any intermediates.

If verification fails, the migration Job and the server can't connect, and the `MLflow` resource doesn't become available. We recommend also putting `sslmode=verify-full` in the URI itself, as in the 4.3 example. URI parameters take precedence over the environment, so if the CA bundle is ever missing (for example, when the DSCInitialization `trustedCABundle` isn't `Managed`), MLflow fails to connect rather than connecting without verifying the server. In that case, give MLflow its CAs with `spec.caBundleConfigMap` (below). Don't use `sslmode=require` or `prefer` in production: they encrypt without verifying the server. Setting `PGSSLMODE` through `spec.env` doesn't work, because the operator's own value takes precedence; use the URI.

**S3:** with `MLFLOW_S3_ENDPOINT_URL=https://...` in the credentials Secret, the S3 client verifies the endpoint against the same bundle. The default egress rules cover ports 443, 9000, 8333 and 8334 (see 4.3).

**In-cluster services with OpenShift service CA certificates** (for example an object store or database inside the cluster): the cluster-wide bundle doesn't contain the service CA. Either add it to the DSCInitialization `customCABundle`, which affects all of RHOAI, or give it to MLflow only:

```bash
# openshift-service-ca.crt exists in every namespace and holds the service CA under service-ca.crt
oc patch mlflow mlflow --type=merge \
  -p '{"spec":{"caBundleConfigMap":{"name":"openshift-service-ca.crt"}}}'
```

**Check the result:**

```bash
# Variables on the server container
oc get deploy mlflow -n redhat-ods-applications \
  -o jsonpath='{range .spec.template.spec.containers[?(@.name=="mlflow")].env[*]}{.name}={.value}{"\n"}{end}' \
  | grep -E 'PGSSL|CA_BUNDLE|SSL_CERT'
# Number of CAs in the combined bundle
oc exec -n redhat-ods-applications deploy/mlflow -c mlflow -- \
  cat /etc/pki/tls/certs/combined/ca-bundle.crt | grep -c 'BEGIN CERTIFICATE'
# Conditions and error messages
oc get mlflow mlflow -o jsonpath='{range .status.conditions[*]}{.type}={.status} {.reason}: {.message}{"\n"}{end}'
# From a workstation: the certificate chain your database presents
openssl s_client -starttls postgres -connect pg.example.internal:5432 -showcerts </dev/null
```

A sidecar rebuilds the combined bundle when the source ConfigMaps change. Restart the MLflow pods after you rotate a CA anyway, so that existing connections and clients pick it up.

### Clients to MLflow

| Path | Certificate MLflow presents | What the client must trust |
|---|---|---|
| `https://rh-ai.apps.<cluster-domain>/mlflow` (dashboard, workbenches, your pods, workstations) | The OpenShift default ingress certificate. The gateway then re-encrypts to MLflow on port 8443; you don't manage that certificate. | Your internal root, once the ingress certificate comes from your CA (see 2.4 (Certificates)) |
| `https://mlflow.redhat-ods-applications.svc:8443/mlflow` (internal Service) | A certificate from the OpenShift service CA | `service-ca.crt` from the `openshift-service-ca.crt` ConfigMap |

- **Workbenches** already trust both: their combined bundle contains the cluster-wide bundle and the service CA, and `REQUESTS_CA_BUNDLE` and `SSL_CERT_FILE` point to it. The MLflow SDK uses those settings, so no MLflow-specific TLS setting is needed.
- **Your own pods** (agents, applications, jobs) get no bundle automatically. Mount `odh-trusted-ca-bundle`, which exists in every data science project, and point the SDK at it. `MLFLOW_TRACKING_SERVER_CERT_PATH` is a standard MLflow SDK setting; `REQUESTS_CA_BUNDLE` works as well.

  ```yaml
      containers:
      - name: agent
        env:
        - name: MLFLOW_TRACKING_URI
          value: https://rh-ai.apps.<cluster-domain>/mlflow
        - name: MLFLOW_TRACKING_AUTH
          value: kubernetes-namespaced
        - name: MLFLOW_TRACKING_SERVER_CERT_PATH
          value: /etc/pki/tls/custom/ca-bundle.crt
        volumeMounts:
        - name: trusted-ca
          mountPath: /etc/pki/tls/custom
          readOnly: true
      volumes:
      - name: trusted-ca
        configMap:
          name: odh-trusted-ca-bundle
          items:
          - key: ca-bundle.crt
            path: ca-bundle.crt
  ```

- **Workstations** need your root CA in their trust store, or `MLFLOW_TRACKING_SERVER_CERT_PATH` pointing to it.
- **Platform components:** the dashboard back end and AI pipelines use the internal Service. EvalHub trusts the service CA for its MLflow connection in 3.5, so point it at the internal address.
- **`MLFLOW_TRACKING_INSECURE_TLS=true`**, which the SDK documentation offers for clusters without trusted certificates, turns verification off completely. Use it only for a short test, never in production.
- **Network:** clients using the dashboard address need egress to the OpenShift ingress on 443; clients using the internal Service need egress to `redhat-ods-applications` on 8443. See 1.5 (Networking).

**Learn more:**
- Work with certificates: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/installing_and_uninstalling_openshift_ai_self-managed/working-with-certificates_certs (how `odh-trusted-ca-bundle` reaches every non-reserved namespace, including `redhat-ods-applications`)
- Adding certificates to a cluster-wide CA bundle: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/installing_and_uninstalling_openshift_ai_self-managed/working-with-certificates_certs#adding-certificates-to-a-cluster-ca-bundle_certs
- Accessing S3-compatible object storage with self-signed certificates: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/installing_and_uninstalling_openshift_ai_self-managed/working-with-certificates_certs#accessing-s3-compatible-object-storage-with-self-signed-certificates_certs (the general procedure for in-cluster object storage and databases)
- Configuring a certificate for workbenches: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/installing_and_uninstalling_openshift_ai_self-managed/working-with-certificates_certs#configuring-a-certificate-for-workbenches_certs (the combined bundle and the variables workbenches get)
- Install and authenticate the MLflow SDK: https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/working_with_mlflow/installing-and-authenticating-mlflow-sdk_mlflow (tracking URI, authentication and `MLFLOW_TRACKING_INSECURE_TLS`)
- SSL support in libpq (PostgreSQL): https://www.postgresql.org/docs/current/libpq-ssl.html (what `verify-full` checks and how `sslmode` and `sslrootcert` work)

