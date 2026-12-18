# Challenge 5 - Schedule one dbt build with Airflow

**15 minutes · workshop clock 35–50**

In your Codespace, open `labs/04-dbt-airflow` as the folder. Paste these
two prompts into the **same Copilot Chat**, with the Fabric step in between.

## 1. Prepare Airflow

```text
Read .github/copilot-instructions.md and the Airflow section of
skills/dbt-authoring-cli/references/lakehouse-airflow.md.
Confirm Challenge 3 passed in my workspace and no build or refresh is active.
Create or reuse dbt_lab_<suffix> as a Fabric Notebook connection with
Workspace identity and Allow Code-First Artifacts enabled.
Verify it and keep its GUID. Create or reuse dbt_lab_airflow on the default
Starter pool. Give me the Fabric link and exact connection name, then wait
for me. Do not upload a DAG or run dbt yet.
```

## 2. Attach the connection

1. Open Copilot's link with your **lab account**. In **dbt_lab_airflow**, select
   **Explorer → Connections → All available connections**.
2. Select **+** beside the name Copilot gave you. Confirm it appears under
   the job's connections. **Notebook** is the connection type; you don't
   create a notebook.

If it's missing, check **Settings → Environment configuration → Enable Fabric
connections**. If off, turn it on and select **Apply**. Refresh and reopen
**Connections**. Don't select **Run DAG**.

## 3. Schedule, verify and stop

```text
I attached the connection. Verify its GUID on dbt_lab_airflow and wait for
Started. Save the current dbt_lab_job run IDs. Follow "Scheduled DAG template"
in skills/dbt-authoring-cli/references/lakehouse-airflow.md. Upload and read
back schedule_dbt_lab.py once. Only the @once DAG may start dbt. Use the
attached connection and the dedicated dataBuildToolJobs execute endpoint.
Match the scheduled DAG result to exactly one new dbt run. Show its ID,
status and model/test counts from that run's OneLake run_results.json.
Even on failure, check for active dbt runs, wait for them to finish and
stop dbt_lab_airflow. Verify Stopped. Never retry the build or change roles.
```

**Done:** one scheduled run, **6 successful models / 6 passing tests**, DAG
**Paused**, Airflow **Stopped**, no active dbt run.

**Stuck or interrupted?** Ask Copilot to check the existing run and stop
Airflow safely without submitting another build. Share the first error from
**Monitor DAG** with the organizer, not credentials.

**Next:** [Optional extensions](optional-extras.md) after shutdown.
