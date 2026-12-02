---
type: topic
tags: [topic, data-platform, dbt, snowflake, databricks, bedrock]
updated: 2026-12-02
living: true
---

# Data Platform and Ingestion

Movement in the warehouse and transformation layer: Snowflake's and Databricks' semantic, governance, and agent-control features, dbt's 2.0 progression and its Snowflake-native CI story, and the ingestion shift toward agent-written pipelines.

## Where this stands

Both major warehouses have moved the agent problem inside the warehouse, and the evidence is architectural. Databricks' Genie One MCP server is generally available through Unity Gateway with Unity Catalog permissions checked per request, and the radar dropped its entry on December 2 after 37 days with no follow-up. Snowflake's Cortex AI Gateway reached general availability for inference, observability and cost management on November 3, enforces policy per tool call across 100-plus MCP servers, and has dynamic routing only in "private preview soon". The earlier "eight hours" figure for its budget actions needs a correction: Snowflake's cost-management page says budget evaluation is periodic, so spend can pass a threshold before an action runs, up to 6.5 hours, or one hour with the low-latency option, and only per-user quotas block. The radar entry moved on November 23, and the practical read is to test overshoot before relying on a budget as a cap. AWS's Bedrock AgentCore Gateway is generally available and priced per call, with cost spread across several separate meters, and its dimensional rate limits (with `rate=0` as a kill switch) are documented to fail open, so they are not a security boundary. AgentCore Runtime V2 is the default for new runtimes, with vendor-reported startup figures and one independent test that predates the switch. The radar dropped Snowflake dynamic routing, Optima Clustering, Adaptive Warehouses, DuckLake, dlt, Monte Carlo Agent Observability and DuckDB agent mode on November 16. Nobody has compared what each gateway can stop.

The engine layer gained several more vendor-claimed moves on December 1 and 2. AWS put Amazon Athena "powered by DuckDB" in preview, with EMR and Redshift to follow in 2027, and says it runs up to 2x faster and costs up to 50% less than engine version 3. AWS publishes no method, and the cost comparison sets two billing models against each other: \$5 per terabyte scanned against \$0.35 per data processing unit hour with no scan charge, and the preview does not enforce the per-query scan cap. Tables in Lake Formation-registered locations are unsupported and engine version 3 cannot read format version 3 Iceberg tables, so the radar holds it at assess with a caution, and no one has tested it independently. Databricks says a Lakebase read replica is a second compute on the same storage, takes seconds to create, needs no extra storage and suspends after 5 minutes idle, with no benchmark, replication lag or availability status. Embeddable's Mason, an open-core Postgres replica that syncs into DuckDB and calls itself a prototype, says it answers 94% of 8,352 test queries exactly as Postgres does against 23% for plain DuckDB, and Zipher says its agents cut data-workload cost 40 to 60%. Both sets of figures are vendor-run with no independent test, and the radar holds both at watch.

The semantic layer keeps moving, and the newest result is about definitions. Databricks says agents plus a governed metric layer lift Genie One accuracy from 64% on tables alone to 95%, on a fictional insurer and 125 questions (vendor-run), and that agents kept an old metric formula in 92% of answers outside Genie One after the metric changed. Genie Ontology is generally available at 91% against 45% and 58% on an invented workspace, and the radar holds it at watch pending a reviewable change log. Snowflake made semantic view materializations generally available (November 11) and put many-to-many relationships in preview (November 13), each with a carve-out: rewrites apply only to Semantic SQL, and `CREATE OR REPLACE SEMANTIC VIEW` drops every materialization. Apache Ossie moved up to assess on November 16 because Snowflake, NVIDIA Auto Ontology and Zoho now name it, though the spec has no release. Semantic Studio is at trial, and Business Ontology inside Horizon Context is "soon" with no date. Collate launched Ontology Studio on November 17 with a read-only MCP server, and its docs now label it Beta. Snowflake's docs say Business Ontology is private preview "to selected accounts". Both statuses come from vendor docs alone. The radar dropped Microsoft Fabric IQ Ontology on November 23, and Bedrock Managed Knowledge Base agentic retrieval left the radar the same day with no same-corpus comparison after 33 days.

Transformation is where the cost lever sits, and the bill is now part of the story. dbt State, now at adopt with a caution, skips or clones unchanged nodes on dbt v1.7 through v2.0 at \$0.094 per daily active target table, counting each skipped test as a table, and nobody has published a measured bill. dbt v2.0 is at trial with a caution: `dbt` 2.0.9 reached PyPI with no changelog and no tag, so pin the exact version. dbt 2.0.11 (November 3) renames `--run-cache-mode` to `--state-mode` and ignores `flags:` in installed packages, the radar entry updated on December 2 says the 2.0 line still ships point releases alongside a 2.1.0 alpha, and 1.13.0rc1 was yanked, so ignore the 1.13 line until a final release. Dagster 1.13.30 (November 12) dropped Python 3.10, as `snowflake-connector-python` 4.8.1 did on October 26, so continuous integration and container images need Python 3.11 or later. Databricks says Genie ZeroOps is in public beta after seeing more than 80,000 customer pipeline issues, with "over half" needing company-specific knowledge to fix, and gives no resolution rate, time saved or price. Databricks and Snowflake now describe the same loop, an agent that reads lineage and logs and opens a pull request for a person to review, and Snowflake's under-16-minutes claim is self-reported. Databricks also says agent-written Spark Declarative Pipelines used about 34 times less compute across 528 builds, yet its table shows more silent wrong-output bugs (85 of 264 against 73 of 264). Databricks SQL AI Functions stop working below Runtime 17.3 LTS from February 1, 2027.

Access control and silent behaviour changes remain the practical risk. Snowflake's bundle 2026_07 is enabled by default in the 10.37 release: owner-executed ownership transfers need the target role active or `MANAGE GRANTS`, new string columns get corrected byte lengths, and Information Schema views honour inherited grants. Admins can disable it until a "Generally Enabled" release Snowflake has not dated. The radar dropped the inherited-grants entry on November 23, though the object-level caveat stays in the October 17 note. Snowflake also put temporary role grants in preview, made per-user quota overrides generally available and put a `PLAN` privilege on DCM Projects in preview, and `PLAN` runs with the owner role's privileges, so a PLAN-only role can read definitions of objects it cannot otherwise access. DuckDB 2.0 LTS ships a one-way default storage format that DuckDB below 2.0 cannot read, with 114 issues in five days by October 26, so hold writers on 1.5 until 2.0.1. Snowflake's connector 5.0.0 went stable with 30-plus breaking changes, and `dbt-snowflake` 1.12.5 now allows connector versions below 6.0.0 with no test evidence for 5.x. Dagster 1.13.26 makes `dbt-core` an extra of `dagster-dbt`, and installing `dbt-core` beside Fusion's `dbt` package makes both overwrite each other with no pip error. Prefect said on July 13 it is acquiring Dagster Labs. Dagster's own site now says "Part of Prefect", but no first-party page gives a closing date, and the July 13 letter's title still reads "Prefect is Acquiring Dagster". Onehouse's Lakegres, a vector search served from an index stored inside Hudi and Iceberg tables, claims 79 milliseconds warm median against 582 for Databricks AI Search on 1 billion vectors, from one vendor-run dataset that did not measure continuous index maintenance. The radar dropped Databricks Lakebase Search, `pg_vectorsearch`, the Iceberg v2 to v3 in-place upgrade, `interactive_table` and the Airflow Common AI provider on November 23 after 33 to 37 days with no follow-up. It dropped the DuckDB 2.0 LTS storage-format and Snowflake Pipeline Builder entries on December 2 after 33 to 37 days with no follow-up.

## Open questions

- Does AWS publish the method behind Athena on DuckDB's "up to 2x faster and up to 50% cheaper" claim, enforce the per-query scan cap after preview, and does anyone test it independently?
- Does Databricks publish a benchmark, replication lag and an availability status for Lakebase read replicas, and a comparison with Aurora or Snowflake Postgres?
- Does anyone rerun Mason against a tuned Postgres, count the queries it refuses, and see a Mason Cloud price and a second maintainer?
- Does Zipher publish a baseline, a written platform list and a rollback description for its 40 to 60% saving?
- How much of a real project's DAG is unchanged between runs? Without that distribution, dbt State's saving and its per-table bill are both unmeasured outside vendor framing.
- Does a measured overshoot test show how far past a per-user quota or budget a looping agent runs on Cortex AI Gateway, given evaluation that can lag up to 6.5 hours?
- Does anyone rerun the Spark Declarative Pipelines comparison on their own tasks, priced in dollars and counting silent wrong-output bugs?
- Does Databricks publish the 125 questions and method behind the 64% to 95% Genie One result, and a reviewable change log and export path for Genie Ontology?
- Does Databricks state a price and a resolution rate for Genie ZeroOps now that it is in public beta, and does an independent comparison confirm Lakehouse//RT's claimed 6 to 10 times lower cost?
- Does Snowflake publish refresh billing for semantic view materializations, and does Cortex Analyst or Cortex Agents add support for them?
- Does Snowflake say whether per-user quota overrides are a hard stop, and does it document what a PLAN-only role can read on DCM Projects?
- Does DuckDB 2.0.1 arrive with the open wrong-result issues closed, and do `dbt-duckdb` jobs and Dagster assets that share a file move together?
- Does dbt publish a changelog and a tag for 2.0.9, and what does the 2.1.0 alpha change beyond 2.0.11?
- Does any `dbt-snowflake` release cite test results on `snowflake-connector-python` 5.x, now that the cap is lifted without them?
- When does Snowflake date the "Generally Enabled" release that ends the bundle 2026_07 opt-out, and which accounts have already tested grant transfers and column widths?
- The new dbt Semantic Layer YAML specification has no published migration path and no statement on how long both will be supported.
- Does Snowflake state the stage of its Apache Ossie import and export, and does any vendor ship them natively, with Microsoft absent while shipping a competing ontology layer?
- Does the Cortex AI Gateway boundary hold, or does it become a second permission system beside Cortex database roles?
- Does Genie One re-check permissions on every call in a multi-turn conversation, or carry state across it?
- Does the Terraform provider show a clean plan for inherited grants, and what is the precedence when metastore-level and view-level attribute-based access control both match a column?
- Does an independent test of AgentCore Runtime V2 confirm the vendor-reported startup figures?
- AgentCore Gateway rate limiting fails open on transient errors. How often does that happen in practice?
- Dagster's site now says "Part of Prefect". Does a first-party page give a closing date for the Dagster Labs acquisition, and does dagster-dbt keep its release cadence?
- Does Onehouse measure continuous index maintenance for Lakegres and rerun the comparison with named hardware, and does the cost case hold against a separate vector store?
- Does a dbt 2.0.11 pilot find package `flags:` or `DBT_ENGINE_` variables breaking CI?
- Does Snowflake Pipeline Builder reach general availability with a plan for how it sits beside Dagster-run dbt?
- Does a staging run of `dbt-databricks` 1.13.0 break on Hive metastore views or `tblproperties` overrides?
- Does PostHog publish a cost or latency figure for HogLake?

## 2026-12-02

![[2026-12-02#^headline-athena-duckdb]]

![[2026-12-02#^de-athena-duckdb]]

![[2026-12-02#^de-postgres-read-path]]

![[2026-12-02#^de-ontology-status]]

![[2026-12-02#^de-dagster-prefect]]

![[2026-12-02#^tool-mason]]

![[2026-12-02#^tool-zipher]]

Source note: [[2026-12-02]]

## 2026-11-23

![[2026-11-23#^de-genie-one-accuracy]]

![[2026-11-23#^de-zeroops-public-beta]]

![[2026-11-23#^de-lakegres]]

![[2026-11-23#^de-collate-ontology-studio]]

![[2026-11-23#^correction-cortex-gateway-lag]]

Source note: [[2026-11-23]]

## 2026-11-16

![[2026-11-16#^de-genie-ontology]]

![[2026-11-16#^de-semantic-view-materializations]]

![[2026-11-16#^de-python-floor]]

![[2026-11-16#^de-zeroops-lakehouse-rt]]

![[2026-11-16#^de-snowflake-governance]]

![[2026-11-16#^de-ai-functions-runtime]]

![[2026-11-16#^essay-fivetran-founders]]

Source note: [[2026-11-16]]

## 2026-11-06

![[2026-11-06#^de-dbt-snowflake-1-12-5]]

![[2026-11-06#^de-posthog-hoglake]]

![[2026-11-06#^de-snowflake-business-ontology]]

![[2026-11-06#^de-dbt-2-0-11]]

![[2026-11-06#^ep-cortex-ai-gateway]]

![[2026-11-06#^radar-cortex-ai-gateway]]

![[2026-11-06#^radar-horizon-context]]

![[2026-11-06#^radar-semantic-studio]]

Source note: [[2026-11-06]]

## 2026-10-30

![[2026-10-30#^headline-dbt-databricks]]

![[2026-10-30#^de-dbt-databricks-1-13]]

![[2026-10-30#^de-snowflake-pipeline-builder]]

![[2026-10-30#^de-databricks-rtm-serverless]]

![[2026-10-30#^de-snowflake-connector-5]]

![[2026-10-30#^de-dbt-env-rename]]

![[2026-10-30#^radar-snowflake-pipeline-builder]]

Source note: [[2026-10-30]]

## 2026-10-26

![[2026-10-26#^headline-duckdb-2-issues]]

![[2026-10-26#^de-duckdb-2-issues]]

![[2026-10-26#^de-databricks-sdp]]

![[2026-10-26#^de-snowpark-connect]]

![[2026-10-26#^de-apache-ossie]]

![[2026-10-26#^radar-duckdb-2-issues]]

![[2026-10-26#^radar-dbt-v2]]

![[2026-10-26#^radar-genie-one-mcp]]

Source note: [[2026-10-26]]

## 2026-10-21

![[2026-10-21#^headline-duckdb-2]]

![[2026-10-21#^de-duckdb-2]]

![[2026-10-21#^de-bundle-2026-07]]

![[2026-10-21#^de-dbt-state-price]]

![[2026-10-21#^de-connector-pr]]

![[2026-10-21#^de-governance-ga]]

![[2026-10-21#^de-databricks-transactions-ga]]

![[2026-10-21#^agent-airflow-ai-provider]]

![[2026-10-21#^spotlight-orkes-conductor]]

![[2026-10-21#^rn-sf-bundle-2026-07]]

![[2026-10-21#^rn-sf-bundles-06-08]]

![[2026-10-21#^rn-sf-parquet-direct]]

![[2026-10-21#^rn-sf-openflow-endpoints]]

![[2026-10-21#^rn-sf-schema-variables]]

![[2026-10-21#^rn-sf-provided-tags]]

![[2026-10-21#^rn-sf-sensitive-reports]]

![[2026-10-21#^rn-sf-dbt-projects]]

![[2026-10-21#^rn-sf-postgres-mirroring]]

![[2026-10-21#^rn-sf-event-sharing]]

![[2026-10-21#^rn-sf-snowpark]]

![[2026-10-21#^rn-dbx-transactions]]

![[2026-10-21#^rn-dbx-classification]]

![[2026-10-21#^rn-dbx-terraform-1138]]

![[2026-10-21#^rn-dbx-october-minor]]

![[2026-10-21#^rn-dbx-uc-register]]

![[2026-10-21#^rn-dbx-dbt-guide]]

![[2026-10-21#^rn-dbx-retire-connectors]]

![[2026-10-21#^rn-dbt-state-price]]

![[2026-10-21#^rn-dbt-2-0-9]]

![[2026-10-21#^rn-dbt-snowflake-pr]]

![[2026-10-21#^rn-dbt-databricks-1127]]

![[2026-10-21#^rn-dbt-platform-oct]]

![[2026-10-21#^rn-dagster-unchanged]]

![[2026-10-21#^rn-duckdb-2]]

![[2026-10-21#^rn-airflow-common-ai]]

![[2026-10-21#^radar-dbt-state-price]]

![[2026-10-21#^radar-duckdb-2]]

![[2026-10-21#^radar-unity-gateway]]

![[2026-10-21#^radar-airflow-approval]]

Source note: [[2026-10-21]]

## 2026-10-17

![[2026-10-17#^headline-connector-5]]

![[2026-10-17#^de-connector-5]]

![[2026-10-17#^de-inherited-grants]]

![[2026-10-17#^de-dbt-core-patches]]

![[2026-10-17#^de-iceberg-v3]]

![[2026-10-17#^de-databricks-transactions]]

![[2026-10-17#^de-horizon-context]]

![[2026-10-17#^de-postgres-19]]

![[2026-10-17#^rn-sf-inherited-grants]]

![[2026-10-17#^rn-sf-connector-5]]

![[2026-10-17#^rn-sf-iceberg-v3]]

![[2026-10-17#^rn-sf-postgres-mirroring]]

![[2026-10-17#^rn-sf-replication]]

![[2026-10-17#^rn-sf-terraform-2-22]]

![[2026-10-17#^rn-sf-horizon-context]]

![[2026-10-17#^rn-sf-listing-history]]

![[2026-10-17#^rn-sf-classification-errors]]

![[2026-10-17#^rn-sf-cortex-agent-sdk]]

![[2026-10-17#^rn-sf-minor]]

![[2026-10-17#^rn-sf-10-37]]

![[2026-10-17#^rn-db-transactions]]

![[2026-10-17#^rn-db-external-access]]

![[2026-10-17#^rn-db-state-repartitioning]]

![[2026-10-17#^rn-db-tag-propagation]]

![[2026-10-17#^rn-db-oct-12]]

![[2026-10-17#^rn-db-oct-15]]

![[2026-10-17#^rn-db-jobs-system-tables]]

![[2026-10-17#^rn-dbt-core-1-12-6]]

![[2026-10-17#^rn-dbt-prereleases]]

![[2026-10-17#^rn-dbt-2-0-8]]

![[2026-10-17#^rn-dbt-snowflake-1-12-3]]

![[2026-10-17#^rn-dbt-platform-scim]]

![[2026-10-17#^rn-dagster-unchanged]]

![[2026-10-17#^radar-inherited-grants]]

![[2026-10-17#^radar-iceberg-v3]]

![[2026-10-17#^radar-dbt-projects-ci]]

![[2026-10-17#^radar-interactive-table-watch]]

![[2026-10-17#^radar-lakebase-rearg]]

Source note: [[2026-10-17]]

## 2026-10-12

![[2026-10-12#^headline-dagster-dbt]]

![[2026-10-12#^de-dagster-dbt-core]]

![[2026-10-12#^de-snowflake-bundles]]

![[2026-10-12#^corr-snowflake-bundles]]

![[2026-10-12#^corr-version-bumps]]

![[2026-10-12#^de-salesforce-spark]]

![[2026-10-12#^de-databricks-budgets]]

![[2026-10-12#^de-duckdb-parquet-speed]]

![[2026-10-12#^ep-lakebase-search]]

![[2026-10-12#^spotlight-monte-carlo]]

![[2026-10-12#^rn-sf-workload-identity]]

![[2026-10-12#^rn-sf-snowsight-tags]]

![[2026-10-12#^rn-dagster-1-13-26]]

![[2026-10-12#^rn-dbt-databricks-1-12-7]]

![[2026-10-12#^rn-dbt-snowflake-1-12-2]]

![[2026-10-12#^rn-duckdb-versions]]

![[2026-10-12#^radar-dlt-watch]]

![[2026-10-12#^radar-lakebase-search]]

![[2026-10-12#^radar-monte-carlo]]

![[2026-10-12#^radar-duckdb-agent-mode]]

Source note: [[2026-10-12]]

## 2026-10-09

![[2026-10-09#^de-optima-clustering]]

![[2026-10-09#^de-dbt-208]]

![[2026-10-09#^de-duckdb-agent-mode]]

![[2026-10-09#^spotlight-ducklake]]

![[2026-10-09#^corrections-missed-items]]

![[2026-10-09#^rn-sf-marketplace]]

![[2026-10-09#^rn-sf-1036]]

![[2026-10-09#^rn-sf-lineage]]

![[2026-10-09#^rn-sf-decision]]

![[2026-10-09#^rn-sf-models]]

![[2026-10-09#^rn-sf-clients]]

![[2026-10-09#^rn-db-discover]]

![[2026-10-09#^rn-db-workday]]

![[2026-10-09#^rn-db-obo]]

![[2026-10-09#^rn-db-google-connector]]

![[2026-10-09#^rn-db-lakebase]]

![[2026-10-09#^rn-db-package-repos]]

![[2026-10-09#^rn-dbt-mcp]]

![[2026-10-09#^rn-dbt-platform]]

![[2026-10-09#^rn-pypi-versions]]

![[2026-10-09#^rn-duckdb-view-only]]

![[2026-10-09#^radar-optima-clustering]]

![[2026-10-09#^radar-ducklake]]

![[2026-10-09#^essay-bauer-data-teams]]

Source note: [[2026-10-09]]

## 2026-10-08

![[2026-10-08#^dt-aggregates]]

![[2026-10-08#^adaptive-dml]]

![[2026-10-08#^prefect-dagster]]

![[2026-10-08#^snowflake-bcr-bundles]]

![[2026-10-08#^databricks-lakehouse-ifco]]

![[2026-10-08#^radar-adaptive-warehouses]]

![[2026-10-08#^radar-prefect-dagster]]

![[2026-10-08#^rn-sf-lineage]]

![[2026-10-08#^rn-dbt-v2-docs]]

Source note: [[2026-10-08]]

## 2026-10-05

![[2026-10-05#^thrive-custom-incremental]]

![[2026-10-05#^rn-sf-dt-failover]]

![[2026-10-05#^rn-sf-role-grant-option]]

Source note: [[2026-10-05]]

## 2026-10-02

![[2026-10-02#^sf-connector-ocsp-default]]

![[2026-10-02#^silent-breakers]]

![[2026-10-02#^bedrock-managed-agents]]

![[2026-10-02#^sonnet-55-read-revised]]

![[2026-10-02#^rn-sf-connector-480]]

![[2026-10-02#^rn-sf-openflow-gen2]]

![[2026-10-02#^rn-dagster-11325]]

![[2026-10-02#^rn-dbt-behavior-flags]]

![[2026-10-02#^rn-bedrock-cross-model-quota]]

![[2026-10-02#^rn-bedrock-managed-agents]]

![[2026-10-02#^rn-sf-cortex-response-cache]]

![[2026-10-02#^rn-dbx-abac-views-beta]]

![[2026-10-02#^radar-bedrock-managed-agents]]

![[2026-10-02#^expanded-semantic-view-git-deploy]]

![[2026-10-02#^expanded-bma-what]]

![[2026-10-02#^expanded-bma-openai-agentcore]]

![[2026-10-02#^expanded-bma-governance]]

Source note: [[2026-10-02]]

## 2026-09-29

![[2026-09-29#^corrections-2026-09-25]]

![[2026-09-29#^sonnet-55-bedrock]]

![[2026-09-29#^databricks-gateway-session-usage]]

![[2026-09-29#^uc-pipeline-delete-retains]]

![[2026-09-29#^snowflake-cli-3-28]]

![[2026-09-29#^sf-cortex-openai-models]]

![[2026-09-29#^sf-trust-center-notifications]]

![[2026-09-29#^sf-code-bundles-page]]

![[2026-09-29#^sf-hybrid-inline-procedures]]

![[2026-09-29#^sf-cli-3-28-detail]]

![[2026-09-29#^dbx-apps-horizontal-scaling]]

![[2026-09-29#^dbx-lakeflow-security-connectors]]

![[2026-09-29#^dbx-inkling-retirement]]

![[2026-09-29#^dbx-gateway-usage-fields]]

![[2026-09-29#^dbx-uc-delete-retains]]

![[2026-09-29#^dbx-genie-code-doc-pipelines]]

![[2026-09-29#^dbx-ai-search-lakebase]]

![[2026-09-29#^bedrock-sonnet-55]]

![[2026-09-29#^bedrock-grok-47]]

![[2026-09-29#^agentcore-gateway-tools-list]]

Source note: [[2026-09-29]]

## 2026-09-25

**Snowflake shipped six items dated September 24, closing gaps rather than opening new capability.** CHECK constraints on hybrid tables reached general availability, closing a schema-enforcement gap relative to standard tables. Snowpipe Streaming into partitioned Apache Iceberg tables reached general availability, removing a previous ingestion limitation specific to partitioned Iceberg. Dynamic tables now support a `VALUES` clause at general availability, while keeping incremental, not full, refresh. Snowpipe Streaming also gained event-table monitoring, an observability addition rather than a capability change. Two items are title-only with no expanded description reachable: "Code Bundles" entered preview, and Data Collaboration Manager Projects and Snowflake Data Clean Rooms both received incremental updates. ([Snowflake release notes](https://docs.snowflake.com/en/release-notes/new-features))

**Databricks' Genie One MCP server (`system.ai.genie_one_mcp`) reached general availability on September 25.** It is served through Unity Gateway with Unity Catalog permissions enforced per request, exposing Genie as an MCP tool to clients like Claude, ChatGPT, or Cursor. The prior beta endpoint sunsets October 31, 2026. This is the item flagged as a forward notice across the last three dated sections on this page; it has now landed. ([Databricks blog](https://www.databricks.com/blog/genie-one-mcp-now-generally-available))

**Tagging for dashboards, notebooks, Databricks apps, and Genie Agents reached general availability on September 25**, making Genie Agents a taggable Unity Catalog asset for the first time. ([Databricks release notes](https://docs.databricks.com/en/release-notes/product/2026/september.html))

**Sharing metric views via OpenSharing reached general availability on September 24**, queryable with `MEASURE(...)` on serverless compute. ([Databricks release notes](https://docs.databricks.com/en/release-notes/product/2026/september.html))

**dbt, Bedrock/AgentCore, and the major vector databases were confirmed quiet in this window (September 24-25), checked directly rather than assumed.** dbt (Core, Cloud/platform, the Fusion/v2 engine, and the Semantic Layer) has nothing dated since the mid-September Summit cluster. Amazon Bedrock and AgentCore's own "What's New" feed and AgentCore devguide release notes have nothing dated in-window. Pinecone, Weaviate, Qdrant, Milvus, and pgvector were each checked against their own release notes or API directly, and the most recent release for each predates the window.

Source note: [[2026-09-25]]

## 2026-09-23

**Catching up from the missed 09-22 items: two Bedrock model-catalog additions reached general availability.** Claude Opus 5.5 is now available on Amazon Bedrock with zero-data-retention support by default and Knowledge Bases and Guardrails integration. OpenAI's GPT-6 Sol and GPT-6 Luna also reached general availability on Bedrock the same day. Stack read: adopt the Opus 5.5 swap if a workload already targets Claude on Bedrock, since it is a straight price and latency improvement with no migration cost. Watch GPT-6 Sol/Luna on Bedrock only if a workload already depends on OpenAI models specifically; it does not change the calculus for a Snowflake/dbt/Dagster/Bedrock stack otherwise. No Snowflake, Databricks, dbt, or vector-database entries are dated 2026-09-23 itself. ([Opus 5.5](https://aws.amazon.com/about-aws/whats-new/2026/09/claude-opus-5-5-aws/), [GPT-6 Sol/Luna](https://aws.amazon.com/about-aws/whats-new/2026/09/openai-gpt-6-sol-luna-on-amazon-bedrock/))

Source note: [[2026-09-23]]

## 2026-09-22

**Snowflake put two paired Cortex previews out on September 21, and they are halves of the same loop.** AI Function Evaluation (Public Preview) will "measure the output quality, cost, and token usage of custom AI Functions and Cortex AI calls against labeled datasets". AI Function Optimization (Public Preview) will "automatically search across prompts and models for improved implementations of custom AI Functions". The read is watch, both of them. Neither does anything for a team that does not yet author custom AI Functions, and both are previews. The trigger to move them to a pilot is the first production Cortex AI Function worth measuring, at which point the evaluation half is the one to enable first, and the optimisation half should wait for a labelled dataset good enough to optimise against.

One forward notice: the Databricks Genie One MCP server is listed for general availability on September 25, 2026.

The honest negative finding is worth one plain sentence. Databricks, the dbt platform and Core, Bedrock and AgentCore, and the major vector databases all had nothing dated inside this window. This page's value is partly that it records quiet windows accurately rather than padding them.

Source note: [[2026-09-22]]

## 2026-09-21

**dbt v2.0 is generally available and Fusion is gone as a separate name.** Announced at dbt Summit in Las Vegas on Sep 16, 2026, dbt v2.0 is the next major version running on a single Rust engine, deployable on a laptop, in a virtual private cloud, or on the dbt platform. The naming reorganisation changes the install paths with it: dbt v2, also called dbt OSS and Apache 2.0 licensed, replaces both "Fusion" and "dbt Core v2.x" and installs with `pip install dbt`; dbt v1 replaces "dbt Core v1.x", stays open source, and installs with `pip install dbt-core`, migrating to `pip install dbt-oss`. Adapters for dbt v2.0 reached general availability for Snowflake, BigQuery, Redshift and Databricks for both local and platform use, with DuckDB local-only. The direct read for this stack is adopt on a plan. The single-engine story ends the two-engine ambiguity that has made every dbt version conversation conditional since Fusion previewed, and Snowflake and Databricks adapters at general availability removes the blocker that mattered here. What it would take is a version and install-path audit across every repository and continuous-integration image, because `pip install dbt` now means something different from what it meant a week earlier. ([dbt release notes](https://docs.getdbt.com/docs/dbt-versions/release-notes), [dbt v2.0 is GA](https://docs.getdbt.com/blog/dbt-v2-is-ga))

**dbt State is generally available and it is the reason to care about v2.0.** It skips or clones nodes when neither the logic nor the data has changed, works locally against dbt v1.7 through v2.0, on the dbt platform, and with external orchestrators, and the interface now carries lag-tolerance recommendations. The standalone dbt State app at `app.state.dbt.com` is being retired. The read is adopt. Backwards compatibility to v1.7 means this does not have to wait for a v2.0 migration, and "do not rebuild what did not change" is the single largest warehouse-cost lever available in a dbt project. What it would take is wiring it into orchestrator-driven runs rather than only the platform scheduler, and choosing a lag tolerance per model group.

**The rest of the Summit set is preview and beta, and one piece points straight at the semantic layer.** dbt Charts is in public beta, converting YAML to dashboards. Lake Compute is in private beta as a DuckDB-based engine for Apache Iceberg tables. Wizard Desktop is in private beta as a native application with rendered tables, charts and inline diffs. ClickHouse connections for dbt v2.0 on the platform are in private beta, and an Apache Spark adapter for dbt v2.0 local use is in beta. Alongside these, the new Semantic Layer YAML specification is available on the Latest release track, and Fivetran announced a Fivetran Context Layer. The read is watch, except the Semantic Layer specification, which is assess now: a new specification for semantic definitions is a migration paid for later if the current YAML drifts from it. What it would take is reading the new specification against existing semantic models before anything else is added to them. The Summit's stated theme was "agents and context engineering" as the successor to analytics engineering, which is vendor positioning, but the Context Layer and the new specification are its concrete expression.

**Snowflake shipped the Cortex Agents Compact API in preview on Sep 21.** The `agent:compact` endpoint summarizes a conversation and returns a compact representation to pass into subsequent `agent:run` requests, to cut token consumption and keep a conversation inside the model context window. The read is assess, with a specific caution attached. Context compaction as an untrusted input is already a standing caution, because a model can write fabricated constraints into its own summary and the next context window obeys them silently. A managed compaction endpoint inherits that failure mode and puts a vendor between the operator and the summary. What it would take is a test that plants a false constraint in a conversation, compacts it, and checks whether the constraint survives into the next turn. ([Snowflake release notes](https://docs.snowflake.com/en/release-notes/new-features))

**Snowflake also brought database roles in backups to general availability on Sep 18.** The read is watch. It closes a restore-time gap rather than enabling anything new, and it matters only at the point where a restored database's grants are expected to still work.

**The new AgentCore Runtime went generally available on Sep 18, and the cold-start numbers are the reason to move.** AWS reports a P75 cold start of 1.9 to 2.0 seconds for container images from 200 MB to 2 GB, against 5.4 to 30 seconds on V1, achieved by snapshotting the prepared agent environment once and restoring subsequent instances from that snapshot rather than repeating initialization. Elastic memory management starts a session with a minimal footprint, allocates as the workload grows, and reclaims unused memory during the session instead of holding it until termination, so billing follows actual consumption rather than peak allocation. Available in `us-east-1`, `us-east-2`, `us-west-2`, `eu-west-1` and `ap-northeast-1`. Adoption requires setting `platformVersion` to `V2` when creating or updating a runtime. The read is adopt, and it is a one-line change. Both figures are vendor-reported, but a 3x-to-15x cold-start improvement and per-session memory reclaim are the two things that make an agent runtime affordable to leave running. ([AWS what's new](https://aws.amazon.com/about-aws/whats-new/2026/09/new-agentcore-runtime-generally-available/))

**Two smaller AgentCore items.** AgentCore Evaluations now evaluates agents built with the TypeScript versions of Strands Agents, LangGraph and OpenAI Agents, plus the TypeScript-only Vercel AI SDK. And runtime agents can deliver spans to the agent's own Amazon CloudWatch log group in a `spans` log stream instead of the shared `aws/spans` group, arriving alongside the agent's structured logs and standard output. The read is adopt the span logging change: one log group per agent instead of a shared one is the difference between a usable trace and a grep across every agent in the account. ([AgentCore release notes](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html))

**Databricks has nothing dated inside the window, and two changes land within the next week and a half.** Secrets in Unity Catalog becomes available by default for workspaces with the compliance security profile enabled in late September 2026, storing and governing secrets as securable objects. Also in late September, Genie Agents will be restricted to using only the data sources explicitly attached under an agent's Sources. Both are watch-then-verify, and the Genie restriction is the one that can break something, because an agent relying on ambient access to a catalog will stop working when it lands. What it would take is listing the attached Sources on every Genie Agent now rather than after the change. Separately, Chat in Genie One can now use Databricks-managed Model Context Protocol connectors for Google Drive, Gmail, Microsoft 365, Atlassian and Slack. ([Databricks release notes](https://docs.databricks.com/aws/en/release-notes/product/2026/september))

Source note: [[2026-09-21]]

## 2026-09-18

**Snowflake shipped partition evolution for Apache Iceberg tables to general availability on Sep 18.** Partitioning can now change without rewriting the table. Why it matters: partition choice stops being a one-way door at table creation, which removes the main reason large Iceberg tables get rebuilt. [Snowflake release notes](https://docs.snowflake.com/en/release-notes/new-features)

**Snowpark Container Services got backup instance types on Sep 17, generally available.** A service can fall back to an alternate instance type when the primary type is unavailable. Why it matters: it removes a capacity-related failure mode for long-running container services, which bites hardest on the specialised GPU instance types.

**Databricks put metastore-level attribute-based access control policies into beta on Sep 17.** A row filter, column mask, GRANT or DENY can now attach at the metastore level and apply across every catalog, rather than being replicated per catalog. Why it matters: this is the piece that was missing from the view-level attribute-based access control beta on Sep 15. One policy definition, one place, consistent across catalogs, which is a different unit of management from anything previously available here. [Databricks release notes](https://docs.databricks.com/aws/en/release-notes/product/2026/september)

**Two smaller Databricks items.** Databricks Apps is on by default for workspaces with the compliance security profile enabled as of Sep 18, so the change flagged on Sep 17 is live rather than pending. Moonshot AI's Kimi K2.7 retires on Oct 30, 2026 with Kimi K3 named as the migration target, giving anything pinned to K2.7 on Databricks model serving about six weeks.

**AWS is the third warehouse-adjacent vendor with a managed tool gateway, and AgentCore Gateway is the most complete of the three.** It is a managed Model Context Protocol (MCP) server fronting backend tools so agents get one endpoint with one authentication and policy surface. Tools register as targets, and the target list now runs well past the original AWS Lambda functions and REST APIs described by OpenAPI or Smithy models. June 2026 added AgentCore Runtime agents at general availability, HTTP passthrough targets that route to any HTTP endpoint with no protocol translation (agent URLs, external APIs, agent-to-agent agents, external MCP servers, custom inference endpoints), and inference targets that front model providers with automatic model discovery, model identifier translation, path rewriting and per-model token limits. A built-in `x_amz_bedrock_agentcore_search` tool handles semantic tool discovery so an agent does not see every registered tool at once. The same release closed the obvious hole: a Runtime can be configured to accept invocations only when they originate from your gateway, through an `aws:SourceArn` resource-based policy condition for Signature Version 4 runtimes and `allowedWorkloadConfiguration` for JSON Web Token runtimes. Without that the gateway was a control plane callers could route around. On protocol support, Gateway took the MCP 2026-07-28 specification through an `UpdateGateway` call: four protocol versions (2025-03-26, 2025-06-18, 2025-11-25, 2026-07-28) coexist on one gateway with clients selecting per request, the stateless shift is handled by carrying protocol version, client info and capabilities in each request's `_meta` rather than a one-time handshake, multi-round-trip requests replace persistent server-sent-event streams using `InputRequiredResult` and opaque `requestState` tokens, and header binding for `Mcp-Method` and `Mcp-Name` is enforced with mismatches rejected as `-32020`. One stated gap: cross-version translation does not cover elicitation and sampling calls from servers to clients when an older client reaches a 2026-07-28 target. Pricing is three meters: \$0.005 per 1,000 invocations for ListTools, InvokeTool and Ping, \$0.025 per 1,000 Search invocations, and \$0.02 per 100 tools indexed per month. Read for a warehouse-centred stack: trial it. It is the only one of the three gateways that is generally available, priced per call, and current with the newest MCP specification, and a pilot needs only a gateway with JSON Web Token inbound authentication wired to the existing identity provider, one Lambda or OpenAPI target, and source validation on from day one. ([Gateway introduction](https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-agentcore-gateway-transforming-enterprise-ai-agent-tool-development/), [MCP 2026-07-28 support](https://aws.amazon.com/blogs/machine-learning/how-agentcore-gateway-supports-the-mcp-2026-07-28-spec/), [AgentCore release notes](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html), [AgentCore pricing](https://aws.amazon.com/bedrock/agentcore/pricing/))

**Gateway rate limiting became customer-configurable in August 2026, and the scoping model is why it is worth a position.** Previously there was a static service-managed default per gateway with manual per-account overrides. Now each limit declares `dimensionKeys`, the axes traffic buckets along, and `entries`, specific dimension-value combinations with their own rates. Supported dimensions include JSON Web Token claims such as `$.context.jwt.sub`, IAM principals via `iam.sourceIdentity`, target names, tool names and qualified model identifiers, with a wildcard `*` default bucket and most-specific-match-wins evaluation so a group-level fairness limit and an individual cap coexist. Three enforcement metrics: requests per second or per minute across all target types, tokens per minute for inference targets on the known operation paths `/v1/chat/completions`, `/v1/messages` and `/v1/responses` using pre-check estimation with post-response reconciliation, and new connections per second to protect downstream targets from connection exhaustion independently of request rate. Multiple limits evaluate with AND semantics and the effective rate is the minimum of the service ceiling and your configuration, so you can tighten but never raise. Two operational details matter more than the feature list: `rate=0` is an explicit block, making it a per-caller kill switch that needs no gateway reconfiguration, and configuration changes reach the data plane fleet within 30 seconds. Against that, the system fails open, allowing an affected request when individual enforcement fails. Read: trial it as a cost and multi-tenant isolation control, and do not present it internally as a security boundary, because fail-open is the documented behaviour. ([AgentCore release notes](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html))

**Two products share nearly the same name, and the naming is the trap.** Bedrock Knowledge Bases, the older feature, is `knowledgeBaseConfiguration.type = VECTOR`: you provision the vector store and keep control of index schema, embedding dimensions, storage configuration and parsing logic while Bedrock orchestrates queries against it. Bedrock Managed Knowledge Base, generally available since Jun 17, 2026, is `type = MANAGED`: AWS owns the datastore, the embedding model and the reranker, nothing is provisioned, and scaling and rate limits are AWS's problem. The self-managed backend list in 2026 covers Amazon OpenSearch Serverless and managed clusters, Aurora PostgreSQL with pgvector, Amazon S3 Vectors, Neptune Analytics, Pinecone, MongoDB Atlas and Redis Enterprise Cloud. A Sep 17 AWS blog narrows first-party guidance to three with per-use-case picks: OpenSearch Serverless for real-time product search on low-millisecond latency and hybrid search, S3 Vectors for deep-research agents where AWS claims up to 90 percent cost reduction with elastic scaling, and Aurora PostgreSQL for customer chatbots on sub-100ms latency with flexible indexing and relational-data integration, framed as complementary tiers rather than a one-way door. On the managed side, retrieval goes past hybrid search: an agentic retriever plans queries, connects concepts across documents and reranks, and ingestion handles text, video, audio and image content. Read: watch the managed variant, do not make it the default. The retrieval implementation and the store are both opaque, so index schema and embedding dimensions stop being yours to tune, AWS's own framing concedes that high queries-per-second workloads are better served by a store you can tune explicitly, and adopting managed means accepting AWS's embedding model as a dependency that cannot be pinned. The self-managed path keeps both the store and the embedding choice under Terraform beside everything else. ([Selecting a vector store](https://aws.amazon.com/blogs/machine-learning/selecting-a-vector-store-for-amazon-bedrock-knowledge-bases/), [Managed Knowledge Base launch](https://aws.amazon.com/blogs/aws/introducing-amazon-bedrock-managed-knowledge-base-for-faster-more-accurate-enterprise-ai-applications/))

**Three Managed Knowledge Base changes landed on Sep 4, all ingestion-side, and the retrieval pricing is now legible enough to model.** ServiceNow became a native connector, crawling knowledge articles and service catalog items including file attachments, scoped by system-identifier inclusion lists, with crawling, metadata extraction and incremental sync handled rather than hand-built. User-managed setup arrived for SharePoint, OneDrive and Confluence using three-legged OAuth, so a user signs in with their own third-party credentials instead of generating two-legged credentials on the third-party side, which previously needed administrator-level access and was the usual reason setup stalled; AWS is explicit that this complements rather than replaces service-account authentication, which stays the enterprise option. Automatic sync scheduling arrived for all native connectors on daily, weekly or monthly cadences, replacing manual triggers and custom schedulers. That brings the connector count to seven alongside the six at general availability (Amazon S3, SharePoint, Confluence, Google Drive, OneDrive and a web crawler). On cost: index storage is \$5.00 per GB of raw data per month, with multimodal document parsing, embeddings generation and the managed reranker included at no charge. The standard Retrieve API for hybrid semantic and keyword search is \$1.00 per 1,000 calls. Agentic retrieval is \$4.00 per 1,000 Agentic Retrieve calls plus \$1.00 per 1,000 underlying Retrieve calls, so the agentic path costs 5x the standard path per call, and bringing your own embedding or reranking model adds the provider's rates on top. Read: ignore agentic retrieval for now, because the entire case for a 5x premium is retrieval quality and nobody has published a same-corpus comparison against the standard path. Do adopt automatic sync scheduling wherever a custom scheduler is driving ingestion, since that is a scheduler that can be deleted. Do not use user-managed three-legged setup for a production knowledge base: it binds ingestion to one person's third-party credentials, which is exactly what the service-account path exists to avoid. ([ServiceNow connector](https://aws.amazon.com/about-aws/whats-new/2026/09/amazon-bedrock-managed-knowledge-base-servicenow-native-data-source-connector/), [user-managed setup](https://aws.amazon.com/about-aws/whats-new/2026/09/amazon-bedrock-managed-knowledge-base-user-managed-setup-sharepoint-onedrive-confluence/), [automatic sync scheduling](https://aws.amazon.com/about-aws/whats-new/2026/09/amazon-bedrock-managed-knowledge-base-automatic-sync-scheduling-data-source-connectors/), [Bedrock pricing](https://aws.amazon.com/bedrock/pricing/))

Source note: [[2026-09-18]]

## 2026-09-17

**Databricks put the Unity Gateway API into general availability, managed through Terraform.** Create, read, update, list, and delete across three object types: model services, model provider services, and MCP services. Client support on day one is broad: the Terraform provider from 1.132.0, the Databricks command-line interface from v1.17.0, the Python software development kit from 0.136.0, Go from v0.178.0, Java from 0.153.0, and JavaScript from 0.19.0, with Declarative Automation Bundles support in beta through the command-line interface.

Read against Snowflake's Cortex AI Gateway preview from the previous day, this is the same architectural bet placed twice: the layer governing how applications and agents reach models belongs inside the warehouse, behind the privilege model that already exists, not in a separate vendor. The distinguishing property here is the infrastructure-as-code surface. An external MCP server becomes a registered catalog object declared in the same repository as everything else, which is a materially different operational story from a connection string in a config file, and it makes model access reviewable in a pull request. ([Databricks release notes](https://docs.databricks.com/aws/en/release-notes/product/), [Unity Gateway API reference](https://docs.databricks.com/api/workspace/aigateway))

**Attribute-based access control reached views in beta, and Data Classification can now scan them.** Row filters and column masks previously stopped at tables and now extend to views, so a policy can govern sensitive data exposed through a view rather than only at its source. Requires Databricks Runtime 19 or above, and an account administrator must enable the "ABAC on Views" preview from the account console's Previews page. Data Classification picked up Unity Catalog views the same day, classifying view columns for sensitive data with the same detection engine it uses on tables.

Together these close the most common hole in a column-level tagging scheme: the tag sits on the table, the consumer reads a view, and the mask never fires. Anyone whose sensitive-data controls are defined at the table level should assume that gap existed until now and check which views sit over tagged columns. ([Databricks release notes](https://docs.databricks.com/aws/en/release-notes/product/))

**Three smaller Databricks items, all dated Sep 15.** Sharing foreign Delta tables through OpenSharing reached general availability, covering tables federated from OneLake, a Hive metastore, or AWS Glue, without copying data into the platform; this completes the set alongside foreign Iceberg tables and foreign schemas, which both went generally available on Sep 11. Continuous Lakeflow pipelines can now carry a maintenance window, specified as a day of the week, a start hour, and a time zone, so restart-requiring platform updates such as new runtime versions land inside a one-hour slot rather than arriving unannounced; configurable from the Jobs user interface, the Pipelines user interface, or the Jobs REST API. And the Lakebase snapshots application programming interface went to beta, with create, get, list, and delete on point-in-time snapshots of a project branch plus restore by creating a new branch from a snapshot. ([Databricks release notes](https://docs.databricks.com/aws/en/release-notes/product/))

**Snowflake shipped nothing of substance in this window.** The only entry dated Sep 16 is CoCo Desktop v1.21.5. The Cortex AI Gateway preview, `EXPLAIN CHANGES` for dynamic tables, and Horizon Catalog Explorer becoming the default object browser remain the freshest items, all dated Sep 15. ([Snowflake release notes](https://docs.snowflake.com/en/release-notes/new-features))

Source note: [[2026-09-17]]

## 2026-09-16

**Snowflake put Cortex AI Gateway into public preview, and it is much bigger than the release note implies.** The release note reads like a modest routing-and-quota feature. It is the public-preview surfacing of a product line Snowflake launched at Black Hat on Jul 28, and the full shape changes the assessment. The gateway is positioned as "the connective layer for all trusted agent activity," and it governs four things, not one: **models, data, MCP servers, and enterprise tools.**

The MCP part is what the release note omits entirely. The gateway manages **100-plus MCP servers**, including bring-your-own and VPC-connected ones, with automatic discovery and monitoring, and it enforces identity, policy, and audit **at the tool-call level**, a capability that came from Snowflake's integration of Natoma, a centralised MCP gateway. Tool-call-level enforcement is a materially different control than model-access-level enforcement, and it is what makes this comparable to the agent-governance vendors on the radar rather than a warehouse feature.

The third-party coverage is the other surprise. It governs first-party Snowflake agents (CoCo, CoWork) and third-party ones: Amazon Bedrock, Azure AI Foundry, ChatGPT, **Claude Code, Cursor**, and custom LangChain or LlamaIndex applications. An organisation can therefore put its coding-agent traffic behind the same policy and audit plane as its Cortex functions, which is a real answer to a question most teams currently answer with "we don't know what our coding agents are reaching."

**Availability is fragmented and worth getting straight.** The core gateway object is **public preview**: one per account, auto-provisioned, named `SNOWFLAKE`, with role-granted model access, per-user quotas, custom-budget integration as a shared resource, per-gateway trace tables, and the `AI_GATEWAY_USAGE_HISTORY` view covering gateway, user, model, and token consumption. It speaks OpenAI Chat Completions and Anthropic Messages formats and works with coding agents including OpenCode. In **private preview** around it: Access Governance and Sprawl Control, Context-Aware Access Policies that evaluate identity, network, and client context jointly, AI Cost Control with unified consumption visibility by team, agent, or workload plus budget guardrails, Agent Action Auditability with real-time tool-call capture, and a Wide Model Catalog covering GPT, Gemini, Claude, Grok, Mistral, and GLM with geographic residency controls. **Generally available**: Agent Identity, and ransomware protection via multi-party approval.

**The boundary matters and is easy to misread:** "the gateway governs the path traffic takes, not the set of models a user is entitled to." Requests still need access to the models themselves, so the database roles behind Cortex functions remain the entitlement layer. Practically, the gateway is an additive control plane, not a replacement for grants. You still design the role hierarchy; the gateway constrains and observes what flows through it. For a team that already does grants through Terraform to roles rather than individuals, the pilot shape is obvious: put the gateway object under Terraform alongside the existing role definitions, point one non-critical agent workload at it, and use the trace tables to answer what that agent actually calls. ([Snowflake release note](https://docs.snowflake.com/en/release-notes/2026/other/2026-09-15-cortex-ai-gateway), [Black Hat announcement](https://www.snowflake.com/en/blog/enterprise-ai-security-agentic-mcp-governance/))

**Dynamic model routing shipped alongside it.** It routes requests automatically on cost, latency, capability, and data residency, sending simple or repetitive work to efficient models and reasoning-heavy work to frontier ones, and re-adapting when model pricing changes without an application rebuild. Administrators still choose which models and providers are available. Snowflake's internal testing claims agents building data pipelines with dynamic routing hit **up to 3x greater token efficiency** than a frontier-only route, and engineering teams completed identical work at **25 percent greater token efficiency** on a mixed-model approach. Both vendor-reported. The direction matches the independent Spotify Portal result already at adopt, which is the reason to take the mechanism seriously while discounting the multiplier. ([Techzine](https://www.techzine.eu/news/analytics/143712/snowflake-lets-cortex-ai-gateway-choose-models-itself/))

**Snowflake also shipped `EXPLAIN CHANGES` for dynamic tables and made Horizon Catalog Explorer the default.** `EXPLAIN CHANGES` predicts a dynamic table's refresh behaviour before it happens, for a manual refresh or as part of a DDL change, without applying the change, which is a dry run for the thing dynamic tables are most often surprising about. Horizon Catalog Explorer replaces Database Explorer as the default object-browsing experience in Snowsight, keeping existing tabs and actions. App Runtime went GA.

**dbt added an `interactive_table` materialization in beta, and the Snowflake feature underneath it has sharp edges.** Start with the Snowflake side. **Interactive tables and interactive warehouses are a matched pair**, both in public preview, aimed at sub-second query latency at high concurrency. The table is a specialised storage layout; the warehouse is a specialised engine with extra metadata, better indexing, and dedicated local caching. They only deliver the latency together, so an interactive table queried from a standard warehouse buys very little. Target workloads are explicitly narrow: live dashboards serving thousands of concurrent users, data-powered APIs needing predictable latency, alerting, and some agentic workloads. The query shape that benefits is a `SELECT` with a selective `WHERE`, optionally a `GROUP BY` on a few dimensions, repeated many times. One published benchmark measured 144ms on a standard warehouse against 41ms on an interactive one, roughly 3.5x. Snowflake's docs decline to give a number and say "sub-second."

**The constraints are where the decision gets made.** Interactive warehouses cap query timeout at **5 seconds**, auto-retrying anything longer on a fallback standard warehouse. Minimum auto-suspend is **24 hours**, and billing has a **one-hour minimum** then per-second granularity, with suspend-and-resume starting a new minimum billable period. Read those together: this is not a warehouse you spin up per query, it is one you leave on, which makes it a standing cost line rather than an elastic one. Interactive tables require a `CLUSTER BY` at creation, reject DML (`UPDATE`, `DELETE`), reject `CALL`, reject the `->>` pipe operator, cannot participate in streams, and cannot take `ALTER TABLE` structural changes.

**The dbt materialization is open source, Apache 2.0, in `dbt-labs/dbt-adapters`.** It landed in PR #2142, requires dbt v2 with dbt-snowflake v1.13+, and is beta in both the v1 and v2 engines. It shipped with 418 unit tests and 86 live Snowflake functional tests, and it also fixed a real pre-existing bug where `cluster_by`, `target_lag`, and `snowflake_initialization_warehouse` were compared without normalisation on dynamic tables, firing needless `ALTER` statements on every run. If you use dynamic tables today, that fix alone is worth the version bump. Config surface: `cluster_by` is **required**. `target_lag` is the switch between the two modes, since without it you get a static interactive table that only rebuilds when dbt runs, and with it Snowflake refreshes automatically, making it a dynamic interactive table, at which point dbt requires either `refresh_warehouse` or `snowflake_warehouse` at parse time. Three warehouse configs let you split the work: `snowflake_warehouse` for DDL, `refresh_warehouse` so automatic refreshes can run smaller, and `snowflake_initialization_warehouse` so the initial build can run larger than steady state. `on_configuration_change` alters in place for `target_lag` value changes, `refresh_warehouse`, and `snowflake_initialization_warehouse`, but does a `CREATE OR REPLACE` rebuild for `cluster_by` and any static-to-dynamic flip.

**Five limitations to know before anyone proposes this in a design review.** Column drops are unsupported. **Model contracts are unsupported**, which rules the materialization out for any contract model. Interactive tables cannot be cloned or created in a personal database. Converting one to an `incremental` model needs `--full-refresh`. And the footgun: a dynamic interactive table downstream of a plain `table` model can serve **stale data**, because `CREATE OR REPLACE` on the upstream model destroys Snowflake's change-tracking history. The workaround is a post-hook on the upstream model re-enabling change tracking:

```sql
{{ config(
    materialized='table',
    post_hook="alter table {{ this }} set change_tracking = true",
) }}
```

That failure is silent. It does not error, it does not warn, the downstream table just stops reflecting reality. Anyone adopting this needs a freshness test on the interactive table specifically, not a trust in the refresh schedule. Where it is genuinely useful: a dashboard or API layer at the very edge of the warehouse, fed by a small number of wide pre-aggregated tables with a known query shape, where you are already paying for a warm standard warehouse. Where it is a mistake: anywhere in the transformation graph, anywhere a contract is required, and anywhere the query shape is unpredictable. ([dbt Snowflake configs](https://docs.getdbt.com/reference/resource-configs/snowflake-configs), [PR #2142](https://github.com/dbt-labs/dbt-adapters/pull/2142), [Snowflake interactive analytics](https://docs.snowflake.com/en/user-guide/interactive))

**dbt's other September items and one default flip.** dbt State now backs the `state:*` selectors as a comparison source in beta, with lag-tolerance recommendations and an **Explain tab on run details that says why each model was rebuilt, reused, or cloned**, which is the difference between trusting state-based selection and reverse-engineering it. Analyst Read reached all accounts. And **AI features in the dbt platform are now enabled by default**, which is a change worth checking deliberately rather than discovering later. ([dbt release notes](https://docs.getdbt.com/docs/dbt-versions/dbt-cloud-release-notes))

Source note: [[2026-09-16]]

## 2026-09-15

**dbt shipped Analyst Read to all accounts, plus distinct Semantic Layer error prefixes for Snowflake.** Authentication and permission failures through the Semantic Layer now return `[WAREHOUSE_AUTHENTICATION_FAILED]` or `[WAREHOUSE_PERMISSION_DENIED]` instead of one indistinguishable message. Small, but it is the difference between a grep-able alert and a human reading a stack trace. Model query history for Redshift and Databricks also went GA. ([dbt release notes](https://docs.getdbt.com/docs/dbt-versions/release-notes))

**Microsoft Fabric IQ Ontology moved further into preview, with sharing, permissions, and rules.** Ontologies define entity types, properties, and relationships, bind to real OneLake data, and can be bootstrapped from existing Power BI semantic models. Two details matter beyond the announcement: rules let the ontology itself initiate business processes via alerts and actions, and there is a Fabric IQ Ontology MCP server for Copilot Studio. Same shape as the context-layer-over-semantic-layer architecture, from the vendor whose absence was the main objection to Open Semantic Interchange.

Source note: [[2026-09-15]]

## 2026-09-14

**Backfill: dbt Projects on Snowflake went GA with Slim CI, defer-to-production, failed-execution recovery, and concurrent execution on Sep 10, the most directly actionable data-platform item in weeks.** dbt Projects on Snowflake itself is not new, having gone GA on November 10, 2025, as a way to build, run, and monitor dbt projects natively inside Snowflake's Workspaces editor without a separate orchestrator such as Airflow or dbt Cloud. Snowflake's own framing of the problem it solves: logs and performance data scattered across an orchestrator plus Snowflake's query logs make debugging harder than it needs to be, and standing up a new team's pipeline access on external infrastructure is slower than doing it inside the platform the team already has.

**What went GA is four capabilities aimed at the CI/CD half of the workflow.** **Slim CI** imports dbt artifacts from the latest successful production run, then uses `--state` and `--select state:modified+` to build and test only changed resources plus everything downstream, instead of a full rebuild on every pull request. **Defer to production** resolves references to upstream models a branch has not built yet by pointing at the existing production relation, so a PR touching one model does not also have to materialize everything it depends on. **Concurrent execution** lets independent slices of the same deployed dbt project object run at the same time on different cadences, using `DEFAULT_WRITEBACK` settings or distinct `--target-path` and `--log-path` values so parallel runs do not overwrite each other. **Failed-execution recovery** reuses artifacts from a failed run and reruns only the errored resources and their downstream dependencies via a `result:error+` selector. Together these replace the artifact store most teams hand-roll to get slim-CI and defer-to-prod behavior out of dbt Core or dbt Cloud. Snowflake now holds the state instead of a team-maintained S3 bucket or dbt Cloud's artifact cache.

**There is a real adoption cost attached, not just a flag to flip.** All four capabilities depend on the **`2026_06` behavior change bundle**, which moves dbt project objects to a single mutable live version instead of the versioned-object model dbt Projects on Snowflake shipped with at its original GA. Until that bundle is generally enabled account-wide, teams have to opt in explicitly, and any existing versioned dbt project objects need a one-time migration via `SYSTEM$MIGRATE_DBT_PROJECT`. That is the detail worth checking before turning this on. It is not purely additive; it changes how the underlying objects version.

**The Snowflake CLI integration is what makes this a full CI/CD story** rather than a warehouse feature on its own. Snowflake CLI plus these system functions let a team separate deployment from execution, spin up an isolated database per pull request, pull the artifacts for a specific query or the most recent run, and record the Git branch and commit against each deployment so a dbt project object stays traceable back to the commit that produced it. `AUTO_COMPILE = FALSE` is available for teams that want compilation out of the default path for governance reasons, useful when the role deploying dbt projects is more restricted than the role writing them. ([Snowflake release note](https://docs.snowflake.com/en/release-notes/2026/other/2026-09-10-dbt-artifacts-slim-ci-defer-to-production-ga), [dbt Projects on Snowflake docs](https://docs.snowflake.com/en/user-guide/data-engineering/dbt-projects-on-snowflake))

**A Snowflake behaviour change scheduled for this month can break incremental dbt models on older adapters.** Snowflake is increasing the default column size for string and binary data types in September 2026, and **dbt-snowflake below v1.10.6 may fail to build certain incremental models** when it deploys. The exact deploy date could not be confirmed from the release notes, so treat the date as unpinned but the version floor as real.

**Snowflake also put External Secret Providers into preview**, letting queries pull secrets from AWS Secrets Manager, Azure Key Vault, or GCP Secret Manager instead of duplicating sensitive values inside Snowflake. **dbt Core is at 2.0.0-rc.2**, adding ClickHouse unit-test support, better statement splitting for backslash escapes, expanded ClickHouse table, materialized-view, and projection handling, and improved Databricks full-refresh and metadata behaviour.

Source note: [[2026-09-14]]

## 2026-09-11

**No developments in the warehouse layer, so this window carried a full readout on dlt instead.**

**Current state.** dlt (data load tool, from dltHub) is at **1.30.0**, released 11 August 2026, with a 1.30.1a0 pre-release cut on 10 September. Apache 2.0, about 5.8k GitHub stars, Python 3.10 to 3.14 with 3.14 flagged experimental. It hit 1.0.0 production-stable in September 2024 and the project dates back to 2018, so it is mature rather than emerging.

**What it is.** A declarative Python library for extract-and-load: you describe a source and it handles schema inference, type coercion, pagination, and incremental state. Sources cover REST APIs, SQL databases, cloud filesystems (S3, GCS, Azure), DataFrames, and Arrow tables. Destinations number 20-plus and switch on a single parameter, including Snowflake, Databricks, BigQuery, Postgres, Redshift, DuckDB, Athena, ClickHouse, MotherDuck, filesystem, Iceberg, and Delta. The design details that matter operationally: **schema contracts with three enforcement modes** (evolve, freeze, discard), decorators for declaring merge strategy, primary keys, and data-quality rules, and Ibis integration for Python-to-SQL transformation.

**Recent releases.** 1.30.0 added cross-destination joins, meaning datasets on different platforms joined together, plus Snowflake nested-type support, input and output lineage tracking in traces, and changed failed load packages to no longer auto-abort by default. 1.29.0 brought a ClickHouse staging-optimised replace strategy, AWS Secrets Manager integration, and explicit joins in the Relation API. 1.28.0 fixed replace and refresh truncation behaviour and added refreshable cloud credentials for long-running loads. The lineage-in-traces and Snowflake nested-type items are the two most relevant to a data-platform context.

**The number that actually matters.** dltHub reports the community created **2,400 pipelines in January 2025**, almost entirely hand-written, and **81,000 in January 2026, with 91 percent written by agents.** That is 34x year-over-year growth, with agents now building roughly 10x more pipelines per month than human developers. Vendor-reported and unaudited, and they have an obvious interest in the framing. But the strategic conclusion does not depend on the exact figure: **when pipelines become cheap and agents write most of them, the bottleneck moves to the transformation layer**, meaning turning a firehose of new and constantly-changing sources into a clean consistent model the business can read. That is a direct argument that modelling capacity, not ingestion capacity, becomes the constraint.

**Commercial side.** The library stays Apache 2.0. dltHub is the managed offering, with managed runtime, observability, data-quality metrics and checks, hosted Marimo notebooks, an AI Workbench, and collaboration workflows, from \$1,190 per month, with dltHub Transformation in public preview. The company positions the whole thing as "Claude/Codex/Cursor-native data engineering," and the library docs claim it is "built from the ground up for LLMs and coding agents," which given the 91 percent figure is less marketing than description. Funding is modest for the profile: \$8M in August 2025, about \$14.2M total across three rounds. ([dlt on PyPI](https://pypi.org/project/dlt/), [GitHub](https://github.com/dlt-hub/dlt), [dltHub on agent-built pipelines](https://dlthub.com/blog/dlthub-for-teams))

**Open Semantic Interchange became an Apache project** the same window, with reference converters merged for dbt MetricFlow, GoodData, Salesforce, and Apache Polaris, and no vendor shipping native import or export. Full treatment in [[Topics/Semantic Layer and Knowledge Graphs|Semantic Layer and Knowledge Graphs]].

Source note: [[2026-09-11]]

## 2026-09-10

**Second quiet day in a row.** dbt Core 2.0.0-rc.2 was the only movement: ClickHouse unit-test support, better statement splitting for backslash escapes, expanded ClickHouse table, materialized-view, and projection handling, improved Databricks full-refresh and metadata behavior, invocation IDs in default Databricks query comments, and preserved run-operation connection names. On the platform side, broader permissions, clearer Snowflake error messages, safer schedule validation, and Explain visibility for dbt State runs. ([dbt Core updates](https://releasebot.io/updates/dbt-labs/dbt-core))

Source note: [[2026-09-10]]

## 2026-09-09

**Quiet day, nothing shipped.** The month's real item was dbt: dbt Core 2.0 progressing through release candidates, with 2.0.0-rc.2 improving Databricks full-refresh and metadata behavior, and model query history for Redshift and Databricks going GA. **dbt Core 2.0 itself, the Apache-2.0 Rust-based Fusion foundation with Snowflake, BigQuery, Databricks, and Redshift adapters at launch, has been in alpha since June**, so this is progress toward a known release rather than news. ([dbt Core v2 announcement](https://docs.getdbt.com/blog/dbt-core-v2-is-here))

Source note: [[2026-09-09]]

## 2026-09-08

**Databricks Model Serving added Google Gemini 3.8 Flash as a hosted model via the Foundation Model APIs**, and Genie One and Genie Agents can now use OpenAI-hosted models when partner-powered AI is enabled. Databricks is opening its serving layer to non-Databricks frontier models rather than routing everything through its own. Genie One also gained public web search with cited sources, closing a real gap against chat-native competitors for anything needing current information. ([Databricks release notes](https://docs.databricks.com/aws/en/release-notes/product/2026/september))

**Snowflake's Cortex AI Guardrails prompt-injection protection extended to the AWS_EU, AWS_JP, and AWS_APJ cross-region settings**, and the AIM Agent for Data Warehouses picked up SAS-workload migration support.

Source note: [[2026-09-08]]

## 2026-09-04

**Databricks added Unity Gateway spend tracking and hard caps for external model providers** (Bedrock, Azure AI Foundry), not just Databricks-hosted models. Closes a real gap for anyone routing agent workloads through Bedrock from a Databricks control plane. ([Databricks release notes](https://docs.databricks.com/aws/en/release-notes/product/))

**Snowflake is increasing the default column size for string and binary types this month.** dbt-snowflake versions below v1.10.6 can fail to build certain incremental models once the change lands. This is the first appearance of this action item.

Source note: [[2026-09-04]]

## 2026-09-03

**Snowflake's Advanced Semantics and Semantic Studio were in private preview** since the June Summit announcement: level of detail calculations, composable semantic definitions, and an AI-assisted semantic model IDE with CoCo integration.

**Snowflake Horizon Context was the more structurally interesting move.** Semantics get enforced **at query time inside the governance engine**, not copied or cached the way Semantic Views works today. Worth understanding before it reaches GA, since it changes where the source of truth for semantics actually lives. ([Snowflake blog](https://www.snowflake.com/en/blog/horizon-context-governed-context/))

**Bedrock Managed Knowledge Base launched**, aimed at cutting the hand-rolled retrieval infrastructure tax for enterprise RAG. Also new that cycle: **AWS Agent Registry reached GA**, auto-discovering AgentCore runtimes and gateways org-wide, and Bedrock AgentCore Evaluations extended to TypeScript agent frameworks (Strands, LangGraph, OpenAI Agents, Vercel AI SDK) alongside Python. ([AWS News Blog](https://aws.amazon.com/blogs/machine-learning/get-to-your-first-working-agent-in-minutes-announcing-new-features-in-amazon-bedrock-agentcore/))

Source note: [[2026-09-03]]

## On the radar

- `🟢 ADOPT` `⚠️` **dbt State**. (was [[2026-10-21]]) [[2026-11-23]]
- `🔵 TRIAL` `⚠️` **dbt v2.0 single-engine migration**. (was [[2026-10-26]]) [[2026-12-02]]
- `🔵 TRIAL` `⚠️` **Snowflake Cortex AI Gateway**. (was [[2026-11-06]]) [[2026-11-23]]
- `🔵 TRIAL` **Databricks Unity Gateway API**. (was [[2026-10-21]]) [[2026-11-23]]
- `🔵 TRIAL` `⚠️` **Amazon Bedrock AgentCore Gateway**. (was [[2026-10-21]]) [[2026-11-23]]
- `🔵 TRIAL` **AgentCore Gateway dimensional rate limits**. (was [[2026-10-21]]) [[2026-11-23]]
- `🔵 TRIAL` **dbt Projects on Snowflake CI capabilities**. (was [[2026-10-17]]) [[2026-11-23]]
- `🔵 TRIAL` **Snowflake Advanced Semantics / Semantic Studio**. (was [[2026-10-02]]) [[2026-11-06]]
- `🟡 ASSESS` **Amazon Bedrock AgentCore Runtime V2**. [[2026-11-16]]
- `🟡 ASSESS` **Apache Ossie / Open Semantic Interchange**. (was [[2026-11-06]]) [[2026-11-16]]
- `🟡 ASSESS` `⚠️` **Amazon Athena on DuckDB (preview)**. [[2026-12-02]]
- `◻️ WATCH` **Snowflake Horizon Context**. (was [[2026-10-17]]) [[2026-11-06]]
- `◻️ WATCH` **Databricks Genie Ontology**. [[2026-11-16]]
- `◻️ WATCH` **Mason (open core, Apache-2.0)**. [[2026-12-02]]
- `◻️ WATCH` **Zipher (paid)**. [[2026-12-02]]
- `⚠️ CAUTION` **Orchestrator ownership change (Prefect acquiring Dagster Labs)**. (was [[2026-11-16]]) [[2026-12-02]]
- `⚫ DROPPED` **Databricks Genie One MCP server**. [[2026-09-25]], removed [[2026-12-02]]
- `⚫ DROPPED` **DuckDB 2.0 LTS default storage format**. [[2026-10-21]], removed [[2026-12-02]]
- `⚫ DROPPED` **Snowflake Pipeline Builder and task graphs in DCM Projects**. [[2026-10-30]], removed [[2026-12-02]]
- `⚫ DROPPED` **Bedrock Managed Knowledge Base agentic retrieval**. [[2026-09-18]], removed [[2026-11-23]]
- `⚫ DROPPED` **Snowflake inherited grants**. [[2026-10-17]], removed [[2026-11-23]]
- `⚫ DROPPED` **dbt `interactive_table` materialization**. [[2026-09-16]], removed [[2026-11-23]]
- `⚫ DROPPED` **Microsoft Fabric IQ Ontology**. [[2026-09-15]], removed [[2026-11-23]]
- `⚫ DROPPED` **Databricks Lakebase Search**. [[2026-10-12]], removed [[2026-11-23]]
- `⚫ DROPPED` **`pg_vectorsearch` (PRISM index)**. [[2026-10-17]], removed [[2026-11-23]]
- `⚫ DROPPED` **Snowflake Iceberg v2 to v3 in-place upgrade**. [[2026-10-17]], removed [[2026-11-23]]
- `⚫ DROPPED` **Tool-call approval and model-classified retry inside the orchestrator (Airflow Common AI provider 1.0)**. [[2026-10-21]], removed [[2026-11-23]]
- `⚫ DROPPED` **Snowflake dynamic model routing**. [[2026-09-16]], removed [[2026-11-16]]
- `⚫ DROPPED` **Snowflake Optima Clustering**. [[2026-10-09]], removed [[2026-11-16]]
- `⚫ DROPPED` **Snowflake Adaptive Warehouses for DML-heavy work**. [[2026-10-08]], removed [[2026-11-16]]
- `⚫ DROPPED` **DuckLake**. [[2026-10-09]], removed [[2026-11-16]]
- `⚫ DROPPED` **dlt (data load tool)**. [[2026-09-11]], removed [[2026-11-16]]
- `⚫ DROPPED` **Monte Carlo Agent Observability**. [[2026-10-12]], removed [[2026-11-16]]
- `⚫ DROPPED` **Agent-aware CLI output (DuckDB agent mode)**. [[2026-10-12]], removed [[2026-11-16]]
- `⚫ DROPPED` **Amazon Bedrock Managed Agents**. [[2026-10-02]], removed [[2026-11-06]]
- `⚫ DROPPED` **Snowflake Cortex AI Function Evaluation and Optimization**. [[2026-09-22]], removed [[2026-10-26]]

## Open action items

- The Databricks Genie One MCP server reached general availability September 25, 2026; confirm any existing Genie deployment is compatible with its per-request Unity Catalog permission model before the prior beta endpoint sunsets October 31, 2026. This lands alongside the already-noted Genie Agent explicit-Sources restriction, so do both checks in one pass. First noted [[2026-09-22]], landed [[2026-09-25]].
- Snowflake AI Function Evaluation and AI Function Optimization are both public previews and need preview enablement in an account before either can be tried. First noted [[2026-09-22]].
- Audit every repository and continuous-integration image for dbt install paths before upgrading, because `pip install dbt` now installs v2 and dbt v1 is moving from `dbt-core` to `dbt-oss`. First noted [[2026-09-21]].
- Read the new dbt Semantic Layer YAML specification before extending existing semantic models. First noted [[2026-09-21]].
- Setting `platformVersion` to `V2` on an existing AgentCore runtime picks up the new runtime's cold-start and elastic-memory behaviour, and runtime spans can be delivered to the agent's own Amazon CloudWatch log group instead of the shared `aws/spans` group. First noted [[2026-09-21]].
- List the explicitly attached Sources on every Databricks Genie Agent, since the restriction was due in late September 2026 and an agent relying on ambient catalog access will stop working. First noted [[2026-09-21]].
- Before the Snowflake Cortex `agent:compact` endpoint reaches a production agent, plant a false constraint in a conversation, compact it, and check whether the constraint survives into the next turn. First noted [[2026-09-21]].
- Snowflake's bundle 2026_07 is now enabled by default in release 10.37, and it corrects the byte length of new string columns and tightens ownership transfers, so run a grant-transfer and column-width test in a non-production account before the opt-out ends. Teams on `dbt-snowflake` should also be on v1.10.6 or later. First noted [[2026-09-04]], restated [[2026-09-14]], updated [[2026-10-21]].
- AI features in the dbt platform are now enabled by default, so it is worth checking whether that is wanted in an account. First noted [[2026-09-16]].
- Attribute-based access control on views and Data Classification for views both require account-admin preview enablement and Databricks Runtime 19 or above, and are worth enabling in a non-production account where column masks are currently bypassed by views. First noted [[2026-09-17]].
- Metastore-level attribute-based access control policies entered beta on Sep 17, 2026 and are worth enabling alongside those view-level policies, since one metastore-level definition replaces per-catalog replication. First noted [[2026-09-18]].
- Anything pinned to Kimi K2.7 on Databricks model serving needs migrating to Kimi K3 before Oct 30, 2026. First noted [[2026-09-18]].
- The AgentCore Identity Consent Portal replaces a self-hosted OAuth callback service for agent consent to third-party tools. Prerequisites are a gateway with JSON Web Token inbound authentication and `openid` in the identity provider's permitted scopes. First noted [[2026-09-18]].
- Bedrock Managed Knowledge Base index storage is charged on raw data rather than the resulting index, at \$5.00 per GB per month, so the figure is worth modelling before a large document estate is ingested. First noted [[2026-09-18]].

## Related

[[Topics/Semantic Layer and Knowledge Graphs|Semantic Layer and Knowledge Graphs]] · [[Topics/Token Cost and Model Routing|Token Cost and Model Routing]] · [[Topics/MCP|MCP]] · [[Topics/Vector Databases and Retrieval|Vector Databases and Retrieval]] · [[Topics/Agentic SDLC Governance|Agentic SDLC Governance]]
