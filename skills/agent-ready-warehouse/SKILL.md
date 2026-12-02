---
name: agent-ready-warehouse
description: Use when setting up an AI agent (Claude, ChatGPT, a Slack data bot, or an in-house agent) to answer business or analytics questions from company data, when such an agent gives wrong or made-up answers about data, or when someone plans to connect an agent to Salesforce, Jira, HubSpot, or Slack MCP servers to answer data questions. Sets up the open Agents Schema standard - a self-documenting AGENTS schema in the data warehouse - plus searchable unstructured text and answer evals.
license: MIT
metadata:
  author: amanyadav721
  version: "1.0"
---

# Agent-ready warehouse

Agents answer data questions correctly when they query the **modeled data warehouse** and get a **map** of it. Two setups give wrong answers: wiring the agent to each source system's MCP server, or pointing it at the raw database and telling it to look around.

The fix is the open-source [Agents Schema](https://github.com/dbt-labs/agents_schema) standard (MIT). It adds an `AGENTS` schema inside the warehouse, and its `AGENTS.ROOT` table tells the agent what the data means and where to look. The warehouse you already built for dashboards becomes the agent's source of truth.

## When to use

- "Connect our AI to our data", "build a data agent", "a Slack bot that answers metric questions"
- The agent gets numbers wrong, invents columns, joins the wrong tables, or disagrees with the dashboards
- Someone plans to give the agent Salesforce, Jira, HubSpot, or Slack MCP servers to answer analytics questions
- Call transcripts, tickets, or docs need to be searchable by the agent alongside the numbers

## When not to use

- The agent needs to **take an action** or read **one record changed seconds ago**: use the source system's MCP tool. Those tools are for actions and single records. They are not for gathering context.
- `AGENTS.ROOT` already exists and the user just wants an answer: use the `agents-schema-search` skill from the official plugin (`claude plugin marketplace add dbt-labs/agents_schema`, then `claude plugin install agents-schema@agents-schema`).
- There is no warehouse yet: replicating the sources into one comes first.

## Steps

### 1. Confirm the problem

1. **Find where the agent gets data now.** If the source is MCP servers on the systems of record, that is the cause. Source data is messy and unmodeled. The agent is stuck with weak query languages (SOQL, JQL, Slack keyword search). It can't join across systems. Move it to the warehouse.
2. **Check whether the map exists:**

   ```sql
   SELECT provider, key, content FROM AGENTS.ROOT ORDER BY provider, key;
   ```

   An error or zero rows means it isn't set up.
3. **Record a baseline.** Take 10-20 real questions whose answers you already know, for example from existing dashboards. Run them through the agent and note the score. These become the evals in step 5.

### 2. Publish the map

Use the first option that matches what the repo already has:

- **dbt project** (or a `target/manifest.json`): add the official workflow. It publishes `AGENTS.DBT_MODEL`, `AGENTS.DBT_COLUMN`, `AGENTS.DBT_DEPENDENCY`, and their `ROOT` rows.

  ```yaml
  # .github/workflows/agents-schema.yml
  name: Agents Schema
  on:
    workflow_dispatch:
    push:
      branches: [main]
  permissions:
    contents: read
    id-token: write
  jobs:
    agents-schema-dbt:
      uses: dbt-labs/agents_schema/.github/workflows/agents-schema-dbt.yml@v0
      with:
        dbt-project-dir: dbt_project
      secrets:
        WAREHOUSE_CREDENTIALS: ${{ secrets.WAREHOUSE_CREDENTIALS }}
  ```

  The `WAREHOUSE_CREDENTIALS` secret format for each warehouse is in the [dbt setup guide](https://github.com/dbt-labs/agents_schema/blob/main/dbt-setup.md).
- **LookML, Omni, OSI, or Sigma**: use the matching workflow from the same repo (`agents-schema-looker.yml`, `agents-schema-omni.yml`, `agents-schema-osi.yml`, or `agents-schema-sigma.yml`). To publish several sources at once, combine their jobs in one workflow.
- **No dbt or semantic layer**: write one markdown file per business domain (for example `warehouse-skills/revenue.md`). Publish the files with `agents-schema-skills.yml` (inputs: `skills-dir`, `provider`). Each file becomes a `skill/<name>` row in `ROOT`. Cover three things per domain, which is what an agent needs most:
  - **Tables**: what each one is for, and which to ignore (raw copies, deprecated tables)
  - **Columns**: meaning, units, currency, and the allowed values of status fields
  - **Joins**: the keys that connect tables, especially when names differ across systems

  ```markdown
  ---
  uses:
    tables:
      - ANALYTICS.FCT_SUBSCRIPTIONS
      - ANALYTICS.DIM_CUSTOMERS
  ---
  # Revenue
  Use for ARR, MRR, churn, and revenue trend questions.
  - ARR = 12 * SUM(mrr_cents) / 100 from ANALYTICS.FCT_SUBSCRIPTIONS where status = 'active'. Amounts are USD cents.
  - Exclude is_test_account = true.
  - Join to ANALYTICS.DIM_CUSTOMERS on customer_id (called account_id in billing).
  ```

- **Warehouse the CLI doesn't support** (it supports Snowflake, BigQuery, Databricks, and ClickHouse): create the table yourself following [SPEC.md](https://github.com/dbt-labs/agents_schema/blob/main/SPEC.md), and keep the SQL in the repo.

  ```sql
  CREATE SCHEMA IF NOT EXISTS AGENTS;
  CREATE TABLE IF NOT EXISTS AGENTS.ROOT (
    provider VARCHAR NOT NULL,
    key      VARCHAR NOT NULL,
    content  TEXT    NOT NULL,
    PRIMARY KEY (provider, key)
  );
  -- then one row per domain, with the same content as the markdown above
  ```

Whichever option you use, keep the definitions in code (dbt, LookML, markdown in git) and publish from CI, so the map is reviewed and stays current.

### 3. Make unstructured text searchable (only if questions need it)

1. Load the text into ordinary `TEXT` columns in the warehouse, next to the structured data. Don't put it in S3 or a separate store.
2. Embed it with an incremental dbt model, so only new rows get embedded. Then add the warehouse's built-in vector index. All major warehouses have one, so a separate vector database isn't needed.
3. Add a `ROOT` row that says which column is searchable and how to call the search function.

Having everything in one database lets the agent write **hybrid queries**: a semantic search predicate ("complaints about tire wear") combined with structured filters (`season = 2025`) and joins.

### 4. Point the agent at the map

- Keep the system prompt to essentially one instruction: *"Before answering any data question, run `SELECT provider, key, content FROM AGENTS.ROOT ORDER BY provider, key;` and follow what it says. Run read-only queries only."* The map lives in the warehouse, so it updates without prompt changes.
- Connect the agent with a **read-only** warehouse role scoped to the modeled schemas and `AGENTS`. Never give it the CI credentials that write `AGENTS`.
- Expect small probing queries before the real one. That's the agent orienting itself, which is how it's supposed to work.

### 5. Verify with evals

1. Re-run the baseline questions from step 1. The score should go up. If it doesn't, read the agent's queries to see where it went wrong.
2. Put the questions in CI with known answers, and run them whenever models or `AGENTS` content change. Multiple-choice grading (one correct answer among about 10 options) keeps checks deterministic.
3. When a question fails, fix the **map**: add the missing join, definition, or gotcha to `ROOT` content. Don't patch the system prompt.

## Gotchas

- Wiring an agent to source-system MCP servers looks like the obvious path ("ask Salesforce about Salesforce"), but it fails on analytics questions: messy data, SOQL/JQL, and no joins across systems. Keep those servers for actions.
- A raw database without a map gives answers that look right but aren't, because the agent guesses metric definitions and join keys.
- You don't need to buy a context catalog or a separate vector database. Metadata is data; keep it in the warehouse.
- `AGENTS` and its tables are canonically **uppercase** on every warehouse, including case-sensitive BigQuery and ClickHouse. Older releases created a lowercase `agents` dataset on BigQuery.
- On Postgres, create the schema **unquoted**: it folds to `agents.root`, so the standard unquoted `AGENTS.ROOT` query still finds it. A quoted `"AGENTS"` can only be reached by quoted queries.
- The calling GitHub workflow must grant `contents: read` and `id-token: write`. Without both, the run fails at startup before any step runs.
- Publish each `provider` value from exactly one skills directory. Two directories using the same provider (the default is `user`) delete each other's skills on every run. An empty skills directory is an error by design, so to remove the last skill, delete its rows by hand.
- Pin `@v0` (moves only on stable releases) or an exact tag like `@v0.0.11`. Don't pin `@main`.
- In hybrid queries, apply structured filters **before** the vector search's top-k limit. Filtering afterwards throws away most of the nearest matches.
