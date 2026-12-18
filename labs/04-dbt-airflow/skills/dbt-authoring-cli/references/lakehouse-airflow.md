# Native Lakehouse dbt and Airflow orchestration

## Select the execution engine, not just the project location

| Target | Adapter | SQL dialect | Materialized output |
|---|---|---|---|
| Fabric Warehouse | `dbt-fabric` | T-SQL | Warehouse tables |
| Fabric Lakehouse | `dbt-fabricspark` | Spark SQL via Fabric Livy | Delta tables in OneLake |

`project.projectType` describes where the **project files** live; it does not
select the transformation engine. A project stored in a Lakehouse can still
target a Warehouse. The Lakehouse SQL analytics endpoint is read-only for table
data and cannot execute dbt writes.

Checked against Microsoft Learn on 2026-11-30, the documented managed runtime V1.0 includes dbt Core 1.11,
Python 3.12, `dbt-fabric` 1.10.0 and `dbt-fabricspark` 1.12.2. Consult the
[runtime matrix](https://learn.microsoft.com/en-us/fabric/data-factory/dbt-job-overview#supported-adapters-and-runtime)
before pinning assumptions; these are managed-runtime versions, not a request
to install adapters locally.

For a Lakehouse target, select **Fabric Lakehouse** in the dbt job's adapter
settings and choose the target Lakehouse. Retrieve its saved definition using
[definition-workflow.md](definition-workflow.md), preserve the profile and
connection fields, and overlay the project. The observed native Lakehouse
profile is now documented in [api-first-lakehouse.md](api-first-lakehouse.md):
`profileType=Lakehouse`, target schema `dbo`, and nested connection type
`Lakehouse`. It was saved and read back through the public definition API.
This is observed compatibility evidence, not an expansion of the older public
definition article's examples into a universal contract.

For schema-enabled Lakehouses, keep `lakehouse` and `schema` distinct:
`lakehouse: sales_lakehouse`, `schema: dbo`. In adapter 1.12.2, setting both
to the Lakehouse name can select legacy/non-schema naming behavior. Declare a
source's catalog with `database: "{{ target.lakehouse }}"`, `schema: seed`;
inspect its rendered relation instead of promising three-part SQL. The verified
native run rendered sources as `seed.customers` in the bound Lakehouse.

**Adapter-specific schema behavior:** the managed 1.12.2 macro delegates to
`generate_schema_name_for_env`, not dbt's default concatenating macro.
For a non-`prod` target it returns `target.schema`, even when `+schema: gold`
is configured. The tested native run put all six models in `dbo`; it did **not**
create `dbo_gold` or `dbo_staging`. With a `prod` target, the macro can use the
custom schema as-is. Inspect the actual target and manifest. For a minimal
native lab, omit custom schema settings and use the explicitly saved target
schema; folders still organize the project without selecting physical schemas.

## Layered SQL project

Use a project name that matches the key under `models` and `seeds`. Confirm
adapter schema behavior instead of assuming that folder names become schemas.

```yaml
name: analytics_project
version: 1.0.0
config-version: 2
profile: analytics_project
model-paths: ["models"]
seed-paths: ["seeds"]
models:
  analytics_project:
    staging:
      +materialized: table
      +file_format: delta
    marts:
      +materialized: table
      +file_format: delta
```

Use small seeds only for static reference data or demonstrations, not bulk
production ingestion. Use `ref()` between models; add `not_null`, `unique`, and
relationship tests on the relevant keys. Confirm that Spark staging views are
visible on the intended consumption surface; Direct Lake consumes curated
physical Delta tables, not Spark views.

For adapter **1.12.2**, explicitly using `file_format: delta` selects the
Delta replace-table materialization path. Do not copy options such as
`auto_optimize` from a newer GitHub main branch without checking that exact
managed adapter tag. The upstream dbt setup guide describes **self-hosted**
`profiles.yml` and pip installation too; native Fabric jobs do not require
either a local adapter install or credentials in the project ZIP.

## Constrain Spark separately from dbt threads

Start a tiny lab with one 4-vCore / 28-GB driver and one executor of the same
size, dynamic executors 1–1. A custom MemoryOptimized/Small pool must allow
**two nodes** (for example autoscale 1–2). A maximum of one node caused
`SparkSettingsComputeExceedsPoolLimit`: 8 claimed vCores versus a 4-vCore
pool limit. `threads=1` alone cannot fix that error.

Select the pool for the notebook. Change a workspace default only with explicit
approval in a dedicated lab workspace, save its original value, and restore
that field afterwards. Verify actual session details; do not assume native dbt
uses the notebook's `%%configure` cell or that a successful notebook proves
dbt's resource allocation. The tested native dbt session independently reported
4 driver cores / 28 GB, 4 executor cores / 28 GB, one executor and dynamic
allocation maximum one. Stop only owned sessions; never pause a shared
capacity. Spark startup/idle also consume resources; a CU figure requires
Capacity Metrics, not extrapolation from row count.

For seed-loading Spark SQL, alias VALUES columns **inside** a SELECT subquery:

```sql
MERGE INTO seed.example AS target
USING (SELECT * FROM VALUES (1, 'sample')
       AS sample(id, label)) AS source
ON target.id = source.id
WHEN NOT MATCHED THEN INSERT (id, label) VALUES (source.id, source.label);
```

`USING (VALUES ...) AS source(id, label)` failed with
`COLUMN_ALIASES_NOT_ALLOWED` in the tested Spark runtime. Before any inserts,
compare existing rows with the expected sample and reject conflicts/duplicates.
An insert-only MERGE is repeatable but does not repair conflicting existing
values. Never solve a small lab load by dropping existing tables.

## Orchestrate the existing native job

### Before the browser step

1. Resolve `dbt_lab_job` in the participant's workspace. Check the Challenge 3
   build, native scheduling off, and no active build or model refresh. Do not
   start another build from the CLI.
2. Create or reuse the [Notebook connection](#api-preparation-and-permission-boundaries).
   Keep its **GUID**. The connector supplies workspace identity authentication;
   the target remains `dbt_lab_job`. Do not create a notebook.
3. Create `dbt_lab_airflow` only if absent: `POST /v1/workspaces/{workspaceId}/apacheAirflowJobs`
   with `{"displayName":"dbt_lab_airflow"}`. Creation starts compute. Keep the
   default Starter pool. Do not change pool settings or enable triggerers.
4. Give the participant the exact connection name and
   `https://app.fabric.microsoft.com/groups/{workspaceId}/apacheairflowprojects/{airflowId}`.
   Wait for **Explorer → Connections → All available connections → +**.

### After the browser step

Use `GET /v1/workspaces/{workspaceId}/items/{airflowId}/connections` to
confirm the exact connection GUID, following pagination. If not yet visible,
allow for propagation and check again. Do not upload without a match.

Below, `{airflow}` means `/v1/workspaces/{workspaceId}/apacheAirflowJobs/{airflowId}`.
List `GET {airflow}/files?rootPath=dags&beta=true` and check `_results` if
present. If the DAG or its result already exists, inspect it and resume
monitoring only. Never overwrite it, rename the DAG to retry, or trigger it
manually. For a fresh run, check `GET {airflow}/environment?beta=true`. If
Stopped, request `POST {airflow}/environment/start?beta=true` once. Wait for
`Started`. Recheck for active work and record **all** existing instance IDs
from `GET /v1/workspaces/{workspaceId}/items/{dbtJobId}/jobs/instances`.

### Scheduled DAG template

Generate `dags/schedule_dbt_lab.py` for Fabric Airflow 2.10.5 using the three
resolved GUIDs (connection, workspace, **dbt job**, not Airflow item).

1. DAG `schedule_dbt_lab`: `schedule="@once"`, fixed past UTC start date,
   `catchup=False`, `max_active_runs=1`, `is_paused_upon_creation=False`.
   One `PythonOperator`, task `run_dbt_build`, `retries=0`, 30-minute timeout.
   Run all I/O inside the task, never when importing the DAG.
2. Require `context["dag_run"].run_type == "scheduled"`. Create `_results`
   beside `__file__` and open `_results/schedule_dbt_lab.json` in exclusive
   creation mode (`"x"`) before submitting. If already present, fail without
   submitting. Record the Airflow run ID and type. Keep this file on failure.
3. In the synchronous task use `asyncio.run` for the Fabric calls. Import
   `MSFabricRestConnection` from `airflow.providers.microsoft.fabric.hooks.connection.rest_connection`
   and `AsyncRetrying`, `stop_after_attempt` from `tenacity`. Construct
   `client = MSFabricRestConnection(connection_id, tenacity_retry=AsyncRetrying(stop=stop_after_attempt(1), reraise=True))`.
   The provider handles authentication; never extract tokens. In `finally`,
   `await client.close()` if created.
4. Use `await client.request(method, url, "https://api.fabric.microsoft.com/.default", allow_redirects=False, timeout=60)`.
   **POST once, no body** to
   `https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/dataBuildToolJobs/{dbtJobId}/jobs/execute/instances`.
   Do not use `MSFabricRunJobOperator`, the generic scheduler POST or a second
   endpoint on error. Require `reply["status_code"] == 202`. Read
   `reply["headers"]` case-insensitively. Parse the last path segment of
   `Location` as a UUID and save it as `dbt_run_id` in the result immediately.
5. Wait at least `Retry-After` seconds (default 60). GET
   `https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/items/{dbtJobId}/jobs/instances/{dbt_run_id}`.
   Poll `reply["body"]["status"]` every 30 seconds or longer if directed
   while `NotStarted` or `InProgress`. Only `Completed` succeeds. Fail the task
   on any other outcome, missing ID, timeout or exception.
6. In the task's `finally`, pause with `DagModel.get_dagmodel("schedule_dbt_lab").set_is_paused(is_paused=True)`
   from `airflow.models.dag`. Finish the result file with `run_type`,
   `dag_run_id`, `dbt_run_id`, `status`, `dag_paused`, `run_dbt_build` (`success` or `failed`) and
   any safe error code. Preserve failures: never return from `finally` or use
   an unconditional successful `all_done` leaf. Never save request headers.

### Upload, verify and stop

- Syntax-check without importing Airflow locally. PUT the UTF-8 file as
  `application/octet-stream` to `{airflow}/files/dags/schedule_dbt_lab.py?beta=true`.
  GET the same path and compare bytes. Airflow schedules the run on import.
- Poll `{airflow}/files/dags/_results/schedule_dbt_lab.json?beta=true` and
  the dbt instance list until the task writes its final outcome. A missing
  file can return HTTP 500: check the directory listing and **Monitor DAG**
  for import errors. A green DAG alone isn't proof.
- Require a scheduled, successful task and a paused DAG. Match `dbt_run_id`
  to the **only** new instance, `Completed`. Fabric may label it `Manual`;
  use Airflow's `run_type` for the schedule. Read that run's OneLake
  `{workspaceId}/{dbtJobId}/Output/{dbt_run_id}/target/run_results.json`.
  Require exactly six `model.*` results with `success` and six `test.*` with
  `pass`. Never substitute Challenge 3's result.
- Even after failure, check for remote work: an Airflow timeout doesn't
  cancel dbt. Wait for terminal runs. Confirm the DAG is paused if created;
  if necessary guide the participant through **Monitor DAG**. Once Started
  and idle, POST `{airflow}/environment/stop?beta=true` once and poll the
  environment until `Stopped`. Recheck no active dbt runs. Report any
  missing evidence or cleanup failure; never retry the build.

### Runtime evidence (2026-12-18)

In a trial workspace, **Notebook** appeared in the Airflow connection picker;
the code-first `DataBuildToolJob` connection did not. The attached Notebook
GUID worked with the provider 0.1.1 REST client and the dedicated dbt API:
one scheduled build, six successful models and six passing tests. This was
not a timing test on F2. The identity had Contributor; the
[execute API](https://learn.microsoft.com/en-us/rest/api/fabric/databuildtooljob/background-jobs/run-on-demand-execute)
documents Member. Report `MissingMinimalPermissions` to the organizer;
never elevate roles.

`conn_id ... isn't defined` can mask a `FabricSecretBackend` authentication
error. Check attachment and the first error in **Monitor DAG**. `AADSTS700038`
with an all-zero client ID occurred before submission; don't override reserved
identity variables. A separate generic scheduler run reached dbt but failed
with `UserAccessTokenException`. Check job history before taking any action.

## API preparation and permission boundaries

Do not treat all Airflow preparation as administrator-only:

| Action | Documented requirement / verified outcome |
|---|---|
| Create an Airflow item | Contributor; supported by the [create API](https://learn.microsoft.com/en-us/rest/api/fabric/apacheairflowjob/items/create-apache-airflow-job). Creation can start compute. |
| Create a code-first connection | Signed-in caller with `Connection.ReadWrite.All`; verify the returned connection before starting compute. |
| Grant workspace access to its identity | Member or Admin, per [Add Workspace Role Assignment](https://learn.microsoft.com/en-us/rest/api/fabric/core/workspaces/add-workspace-role-assignment). Contributor cannot grant it. |
| Attach a Fabric connection | The [workspace-identity guide](https://learn.microsoft.com/en-us/fabric/data-factory/apache-airflow-jobs-workspace-identity#add-connections-to-your-airflow-job) documents the item's **All available connections → +** UI. No public attachment API was established in this rehearsal. |

List `GET /v1/connections`, following pagination. Replace `<suffix>` with the
full workspace name after `agentic-data-labuser-`. Reuse only an exact match
on name, type, authentication and code-first access. Stop on conflicts.
Use `POST https://api.fabric.microsoft.com/v1/connections`:

```json
{
  "connectivityType": "ShareableCloud",
  "displayName": "dbt_lab_<suffix>",
  "connectionDetails": {
    "type": "Notebook",
    "creationMethod": "Notebook.Actions",
    "parameters": []
  },
  "privacyLevel": "Organizational",
  "credentialDetails": {
    "credentials": {"credentialType": "WorkspaceIdentity"},
    "singleSignOnType": "None",
    "connectionEncryption": "NotEncrypted",
    "skipTestConnection": false
  },
  "allowUsageInUserControlledCode": true
}
```

Read back `GET /v1/connections/{connectionId}` and verify `connectionDetails.type`,
`credentialDetails.credentialType` and `allowUsageInUserControlledCode`.
This [documented connection API](https://learn.microsoft.com/en-us/rest/api/fabric/core/connections/create-connection)
needs no client secret. A successful creation/test is **not** proof of
attachment, target execution rights, or access through the source shortcut.

An authorized organizer must grant the workspace identity target access and
source read permissions. For DBTSource Spark/OneLake reads, share the source
Lakehouse with **Read** plus **Read all with Apache Spark**, or equivalent
existing authorization; SQL-only read access is insufficient. See
[Lakehouse sharing](https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-sharing).
Confirm the tenant permits that identity to call Fabric public APIs; do not
change the tenant setting from a participant session.

### Isolated trial rehearsal

On 2026-12-16, an explicitly requested separate workspace was created on an
accessible **FTL64 trial**, with the participant as workspace Admin. Native dbt
and Direct Lake passed again (six models, six tests and three DAX checks).
The identity received Contributor in that new workspace. The account's
existing Member access in DBTSource allowed source Viewer plus a separate
OneLake role granting Read on only the three source tables; existing roles
were preserved. Role names must start with a letter and contain only letters
and digits; an underscore-containing name was rejected before creation.

Airflow creation auto-started compute. One stop request reached Stopped after
eleven 30-second polling waits, excluding request time. The paused-on-creation
DAG was uploaded and read back, but item connections remained empty and no
scheduled run/provider import was verified. The documented environment GET
also returned `airflowWebUrl`; a credential-free REST probe at that host
timed out while stopped, which does not establish running-state reachability.
Environment-settings GET returned HTTP 500 even as workspace Admin.

The trial removes the target permission-administration blocker, not the
unverified attachment/monitoring steps. It does not certify F2 consumption or
the 15-minute Airflow budget. Keep this explicit test/organizer route separate
from the normal participant workshop; do not require participants to create
trials or administer permissions on shared source workspaces.

The DAG above runs dbt only. It **does not refresh a semantic model**.
If requested, hand off Direct Lake model creation, framing/refresh, and DAX
verification to `semantic-model-authoring`. Make downstream refresh depend on
successful dbt termination, not just an accepted trigger.

## Verify the actual outputs

Check the dbt job's terminal status, failed/skipped models, and tests; then
validate target row counts, key uniqueness, nulls, orphan foreign keys, and
business aggregates. For a Lakehouse, verify that curated tables are Delta.
For Airflow, confirm the task links to the expected dbt job instance and the DAG
finished successfully. For Direct Lake, separately verify relationships,
measures, framing/refresh and DAX results against the curated tables. Do not
substitute counts from a demonstration or claim live execution from saved logs.

Sources:
- [Common dbt job patterns](https://learn.microsoft.com/en-us/fabric/data-factory/common-dbt-job-patterns)
- [Configure a dbt job](https://learn.microsoft.com/en-us/fabric/data-factory/dbt-job-configure)
- [Run Fabric items with Airflow](https://learn.microsoft.com/en-us/fabric/data-factory/apache-airflow-jobs-run-fabric-item-job)
- [Fabric Airflow provider: job types and GUID secrets backend](https://pypi.org/project/apache-airflow-providers-microsoft-fabric/)
- [Airflow workspace identity and limitations](https://learn.microsoft.com/en-us/fabric/data-factory/apache-airflow-jobs-workspace-identity)
- [Lakehouse adapter tag v1.12.2](https://github.com/microsoft/dbt-fabricspark/tree/v1.12.2)
- [Self-hosted adapter setup (not a native-job install step)](https://docs.getdbt.com/docs/local/connect-data-platform/fabricspark-setup)
