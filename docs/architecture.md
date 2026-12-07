# Architecture

## Operating model

The solution separates deployment, recurring discovery, and benefit validation:

1. `Deploy_SMO_Analytics.ipynb` creates or updates all Fabric items.
2. A published Fabric Environment supplies the Semantic Link Labs extension without per-run installation; SemPy comes from the selected Fabric Runtime.
3. The scanner initializes the technical evidence and V2 business contracts once.
4. `Load_SMO_Data` runs the scanner for an explicit workspace/model scope.
5. The scanner preserves technical history and refreshes each model's latest usable business state.
6. Deterministic quality rules retain every finding while grading actionability, suppression, and implementation priority.
7. A post-scan quality gate validates required rows, overview/detail counts, latest-analysis consistency, opportunity rollups, link integrity, priority bands, and implementation guidance before the Pipeline can report success.
8. The Direct Lake semantic model uses one shared SQL endpoint expression, dynamically bound to the deployed Lakehouse SQL analytics endpoint ID and TDS connection string, to read eleven meaningful consumption tables centered on `semantic_models`.
9. The report presents three visible pages: Start here, Review issues, and Storage, with synchronized workspace/model scope and issue/action/evidence review.
10. CU savings, if pursued, are measured separately with controlled before/after capacity metrics.

## Runtime flow

```mermaid
flowchart TD
    A[Pipeline parameters] --> B[Read-only scanner]
    B --> C[(Technical evidence)]
    B --> D[(Latest business state)]
    D --> Q[Quality grading]
    Q --> V[Contract validation]
    V --> E[Direct Lake model]
    E --> F[Three-page report]
```

Historical TEST and PROD acceptance is indexed in [docs index](README.md). Current environment selection and Track C validation status are maintained in [status](status.md).

## Deployment flow

```mermaid
flowchart TD
    A[Deployment notebook] --> B[Create schema-enabled Lakehouse]
    B --> C[Publish scanner Environment]
    C --> D[Import scanner and pipeline]
    D --> E[Initialize V2 tables]
    E --> F[Sync SQL endpoint and import model]
    F --> G[Validate model refresh]
    G --> H[Import and bind report]
```

The scanner Notebook contains no `%pip` cell. Both standard and High Concurrency
Pipeline sessions use the attached `SMO_Scanner_Environment`; deployment waits for
its publish state and verifies that the required extension is present before the
scanner is imported. Exact package versions are diagnostic only. The scanner checks
the callable APIs required by its selected authentication mode and enabled analyses,
so a compatible Fabric Runtime is not rejected merely because its version differs.

## Identity

The existing M6 implementation defaults to the signed-in Fabric user (`auth_mode = "user"`) and
the `workspace_user` scan profile. A pipeline-triggered notebook runs under the
identity of the pipeline's last modifying user, which must have target-workspace
and XMLA access. This default profile uses `sempy.fabric` workspace/model APIs and
the semantic-model XMLA surface only. It does not call Fabric Admin APIs and does
not require a Fabric or tenant administrator role.

Service-principal modes remain available for later unattended operation. Their
precheck proves effective access by resolving only the configured workspace and
listing semantic models inside that workspace; it does not enumerate tenant
workspaces, principals, or roles. Production secret management is an environment decision. The code also supports a test-only direct SPN credential mode. Credentials must stay outside committed source and saved notebook outputs. See [Track C](track-c.md) for the current POC decisions.

The optional `governance_admin` profile adds an item-access snapshot through
`list_item_access_details`. That is the only Fabric Admin API path in the existing scanner. It is isolated
from core discovery and optimization status: a denied or unavailable governance
snapshot is retained as an enrichment warning and cannot downgrade a successful
BPA/VertiPaq analysis.

## Lakehouse organization

The V2 report/AI contract uses the approved business schemas `analysis_control`, `semantic_model_metadata`, `semantic_model_vertipaq`, `semantic_model_best_practice`, and `semantic_model_optimization`. Eleven business tables are exposed by Direct Lake. The deprecated `smopt` namespace remains a technical history layer only.

Direct Lake uses the deployed Lakehouse's SQL analytics endpoint for table
discovery, permission checks, and lineage; data remains in OneLake and no
on-premises data gateway is required. The deployment engine waits for the endpoint,
performs a selective metadata sync for all eleven source tables, validates every
table result (`Success`, or `NotRun` with a prior successful sync), binds the endpoint
by GUID, and treats a failed semantic-model refresh
as a failed deployment.

Optional evidence is explicit rather than silently blank. For example, Import
models record Direct Lake checks as `NOT_APPLICABLE`; the standard profile records
object-usage analysis as `NOT_RUN`; the `workspace_user` profile records item
access as `NOT_APPLICABLE_WORKSPACE_USER_PROFILE`; and a successful refresh-history
call with no observations records a zero count plus a plain-language explanation.
Unavailable capacity labels and model-size metadata are written under
`optional_enrichment_warnings` in the analysis error payload without changing the
core analysis status.

## Agent consumption and Track C

Fabric Data Agent, Copilot Studio and Teams configuration and historical acceptance are indexed in [data-agent](data-agent/README.md). Track C V1 plans workspace-level temporary authorization around model-scoped scanning. The design was confirmed on 2026-12-07; implementation and runtime acceptance are pending. The existing governance_admin enrichment snapshot is distinct from that planned lifecycle.

## Track C V1 target execution (planned, not deployed)

![Track C V1 — Workspace-level authorization, model-level scanning](assets/track-c-v1-execution-architecture.svg)

The SVG is the visual overview; the following Mermaid flow and [Track C specification](track-c.md) retain detailed control-flow and security constraints. Update the SVG together with the specification when the execution design changes.

```mermaid
flowchart TD
    A[Admin-hosted orchestration] --> B[Access baseline]
    B --> C[Admin user grants temporary workspace role]
    C --> D[Verify SPN effective access]
    D --> E[Existing scanner with explicit model scope]
    E --> F[Lakehouse and quality gate]
    F --> G[Admin user revokes run-owned grant]
    C -. failure .-> G
    D -. failure .-> G
    E -. failure .-> G
    G --> H[Verify baseline restoration and audit]
```

Authorization scope is workspace-wide; scan scope remains restricted by existing parameters. The scanner SPN is distinct from the privileged admin user and notebook execution identity. No additional Entra Power BI/Graph API permissions or Fabric administrator role are planned for the scanner. Direct runtime credentials are sufficient for the POC; Key Vault is optional. Member is a proposed initial controlled-test role, not a proven least-privilege role. Production cancellation recovery, concurrency ownership, credential management and distribution/RLS follow the POC. See [Track C specification](track-c.md) for security boundaries, implementation order and acceptance criteria.
