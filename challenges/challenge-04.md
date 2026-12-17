# Challenge 04: Lab 04 - Sales pipeline with dbt and Airflow

**[Home](../Readme.md)** - [Previous Challenge](challenge-03.md) - [Next Challenge](challenge-05.md)

## Goal

Build a tested sales pipeline with GitHub Copilot as your engineering partner.
Connect shared, read-only **DBTSource** data through one Lakehouse schema shortcut,
build and test a star schema with a native Fabric dbt Job, verify a Direct Lake
semantic model, then prove one scheduled Airflow build and shut its compute down.

## When it runs

Run Lab 04 during your session, when your **F2** capacity is active.
Allow about **50 minutes after pre-work** with Option A (bundled skills).

Use your own `agentic-data-labuser-...` workspace, shared with Labs 02 and 03.
Leave their items alone and keep **DBTSource read-only**. You and your workspace
identity both need read access. If either is missing, ask the organizer.

## Actions

**Before the timer:** If you haven't prepared your codespace, complete
[Lab 01, Challenge 3](https://github.com/hackathon-orange-beaver-76/agentic-data-bootcamp/blob/main/labs/01-foundations/ChallengesCodespaces/challenge-3-install-everything-in-codespace.md) once.
[Open or resume your event codespace](https://codespaces.new/hackathon-orange-beaver-76/agentic-data-bootcamp?quickstart=1).
Select **File** > **Open Folder…** and enter `/workspaces/agentic-data-bootcamp/labs/04-dbt-airflow/`.
Run [Challenge 0: tools, sign-in and workspace access](https://github.com/hackathon-orange-beaver-76/agentic-data-bootcamp/blob/main/labs/04-dbt-airflow/challenges/challenge-0-foundation-setup.md).

Follow the [Lab 04 overview](https://github.com/hackathon-orange-beaver-76/agentic-data-bootcamp/blob/main/labs/04-dbt-airflow/challenges/README.md)
and run the prompts in order:

1. [Choose your dbt guidance: reuse skills, create skills or use Learn MCP](https://github.com/hackathon-orange-beaver-76/agentic-data-bootcamp/blob/main/labs/04-dbt-airflow/challenges/challenge-1-dbt-skills.md).
2. [Create your Lakehouse and one schema shortcut](https://github.com/hackathon-orange-beaver-76/agentic-data-bootcamp/blob/main/labs/04-dbt-airflow/challenges/challenge-2-lakehouse-and-shortcuts.md).
3. [Build and test the star schema](https://github.com/hackathon-orange-beaver-76/agentic-data-bootcamp/blob/main/labs/04-dbt-airflow/challenges/challenge-3-dbt-pipeline.md).
4. [Create and verify the Direct Lake semantic model](https://github.com/hackathon-orange-beaver-76/agentic-data-bootcamp/blob/main/labs/04-dbt-airflow/challenges/challenge-4-semantic-model.md).
5. [Schedule one Airflow build, then stop the environment](https://github.com/hackathon-orange-beaver-76/agentic-data-bootcamp/blob/main/labs/04-dbt-airflow/challenges/challenge-5-airflow-schedule.md). When Copilot asks, open **dbt_lab_airflow → All available connections** and select **+** next to `dbt_lab_<suffix>`. Tell Copilot you attached it.

Sequence compute: dbt, then model refresh, then Airflow. Keep threads at 1,
full refresh off and native dbt scheduling off. Run one interactive build and
one Airflow-triggered build; do not duplicate queued or timed-out submissions.
Do not resize capacity, change pools or grant roles. Follow the workshop's F2
safety guidance and always verify Airflow shutdown, even after failure.

## Success criteria

* One schema shortcut in `dbt_lab_lakehouse` exposes the shared source:
  **5 customers, 5 products and 10 orders**.
* The native dbt build completes with **6 successful models and 6 passing tests**;
  SQL reconciles source and fact sales to **6423.00**, without orphan fact keys.
* `dbt_lab_model` refreshes successfully; DAX returns **6423.00** and **10 orders**,
  and filtered results agree with SQL.
* One successful **scheduled** Airflow run triggers exactly one additional dbt
  build. The DAG is **Paused**, the environment is **Stopped**, and no dbt run
  remains active.

An uploaded project, saved model or submitted job is not proof of success.
Record any failed or unavailable checks honestly.
