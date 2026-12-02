---
type: radar
updated: 2026-12-02
tags: [ai-roundup, radar]
living: true
---

# Radar

The standing view of every technology and technique that has earned a position across all roundups. This page is the canonical radar. Each daily note carries only what changed or was added that cycle, with the reasoning written out; this page carries the current state of everything.

Each entry links to the note where its **current** state was written. When an entry changes, its link moves to the note that changed it, and the prior note appears in parentheses. The reasoning always lives in the linked note, so an entry here is status, title, and link only.

`🟢 ADOPT` use it. `🔵 TRIAL` worth a real pilot. `🟡 ASSESS` understand it, don't commit yet. `🟠 HOLD` don't start. `⚫ DROPPED` was on the radar, now off. `⚠️ CAUTION` not a technology, a thing to watch out for. `◻️ WATCH` logged, no position.

Radar entries are specific, adoptable things: a technique, a product, a technology. If a team could not pilot or decline that exact thing next sprint, it belongs in the prose of a daily note instead.

**Last changed in [[2026-12-02]].** That note's `⚡ Changed this cycle` and `✨ New this cycle` sections hold the reasoning for the most recent moves.

---

## Agent and context techniques

- `🟢 ADOPT` **Cheap-model routing (Spotify Portal)**. (was [[2026-10-12]]) [[2026-11-16]]
- `🔵 TRIAL` **Idempotency key per external call for mutating MCP tools**, after a lost response the model's retry moved money twice in 70 of 600 trials across six payment toolkits, and no toolkit sets its own key; the MCP issue was closed and reopened on November 28 with no fix. (was [[2026-11-23]]) [[2026-12-02]]
- `🔵 TRIAL` `⚠️` **Google Workspace MCP servers and Workspace command-line tool**, required for agents from February 1, 2027; Gmail send status is disputed and all servers share one OAuth client. [[2026-12-02]]
- `🟡 ASSESS` **Managed Agents dynamic workflows**, first-party documentation only. (was [[2026-10-12]]) [[2026-11-16]]
- `🟡 ASSESS` **Approval and secrets held outside the working model (Duet, Muse Sentinel, OpenShell)**, a separate approving agent or classifier gates actions and a proxy inserts real credentials per request; seven first-party designs now, including GitHub assisted permissions, AWS Quick smart approvals, Anthropic's always-on agents guide and AWS Greenlight, none independently tested. (was [[2026-11-23]]) [[2026-12-02]]
- `🟡 ASSESS` **Agent Memory Repo (Cognition)**, agent memory as a git repository of linked Markdown with a periodic merge-and-prune agent; no benchmark yet. (was [[2026-10-09]]) [[2026-11-16]]
- `🟡 ASSESS` **Deterministic compiled tool-call gates in place of a model-decided gate**, three single preprints or assertions, none replicated. (was [[2026-10-09]]) [[2026-11-16]]
- `🟡 ASSESS` **Pin-and-diff MCP tool manifests**, hash each server's tool names, descriptions and schemas at approval and alert on change; first-party support from the MCP maintainers' local-server guide, Microsoft Agent Framework origin pinning, and the Skills over MCP per-file digest manifest, which its spec says is not a security boundary. (was [[2026-10-26]]) [[2026-12-02]]
- `🟡 ASSESS` **Placebo-controlled skill evaluation**, run no-skill, same-length-placebo and skill arms before adopting a skill; one 450-trial benchmark and three supporting papers. (was [[2026-10-08]]) [[2026-11-16]]
- `🟡 ASSESS` **Plain file or raw-history retrieval as the baseline a dedicated memory store must beat**, one independent multi-system test; mem0, Honcho and Mnemosyne have vendor numbers only, and Anthropic's own wiki-plus-search figure fits the pattern; three more unreplicated preprints point the same way. (was [[2026-11-16]]) [[2026-11-23]]
- `🟡 ASSESS` **Command Stop hook that runs the real test suite as the goal-loop completion check**, first-party documentation and one analysis, no measured difference. [[2026-11-06]]
- `🟡 ASSESS` **MCP Events extension (SEP-3415), webhook mode**, merged as final November 19 and listed as Beta with poll, push and signed-webhook modes; client support is Partial and mostly webhook, and no SDK release carries it yet. (was [[2026-11-23]]) [[2026-12-02]]
- `🟡 ASSESS` **Event inbox with a single active worker as the source of truth for always-on agents**, vendor sources only, no practitioner report. [[2026-11-23]]
- `🟡 ASSESS` **Skills over MCP**, public beta in Claude and Claude Code; the extension is Beta and client support is uneven. [[2026-12-02]]
- `◻️ WATCH` **Nightly issue-to-PR loop that never merges, with spend cap and usage gate**, one self-reported run. [[2026-11-06]]
- `◻️ WATCH` **AgentRun (Parcha Labs, open core, Apache-2.0)**, cost claims are vendor-reported on the vendor's own data. [[2026-11-16]]
- `◻️ WATCH` **OpenComputer (open core, Apache-2.0)**, the 3.3 times faster claim is one vendor-run task with no model named, and the README does not describe credential handling. [[2026-11-23]]
- `◻️ WATCH` **Minimal agent harness with a shell, memory and a usage meter (Freehand)**, one preprint, authors' own design and numbers. [[2026-12-02]]
- `⚫ DROPPED` **Terminal-output compression (RTK et al.)**. [[2026-09-11]]
- `⚫ DROPPED` **Context engineering**, removed as a category error rather than a change of view. It is a discipline, not an adoptable technique, and everything specific underneath it is already listed separately. [[2026-09-03]], removed [[2026-09-15]]
- `⚫ DROPPED` **Single-vendor agent fleets**, a sourcing posture, not a thing a team pilots. [[2026-09-16]], removed [[2026-10-17]]
- `⚫ DROPPED` **Pion / fully autonomous business agents**, no follow-up in 32 days. [[2026-09-15]], removed [[2026-10-17]]
- `⚫ DROPPED` **One-token-ahead prerouter expert prefetch (Edge0)**, local serving left the roundup's scope. [[2026-09-18]], removed [[2026-10-21]]
- `⚫ DROPPED` **google/ax declarative agent-workload orchestrator**, pre-stable, no follow-up in 33 days. [[2026-09-23]], removed [[2026-10-26]]
- `⚫ DROPPED` **HEXIS skill-to-finite-state-machine compiler**, single paper, no follow-up in 31 days. [[2026-09-25]], removed [[2026-10-26]]
- `⚫ DROPPED` **MCP error messages that name the next tool call**, single paper, no follow-up in 31 days. [[2026-09-29]], removed [[2026-10-30]]
- `⚫ DROPPED` **MemDream offline memory self-repair**, single paper, no follow-up in 31 days. [[2026-09-29]], removed [[2026-10-30]]
- `⚫ DROPPED` **BM25-first skill and tool retrieval (SkillSeek)**, single paper, no follow-up in 35 days. [[2026-10-02]], removed [[2026-11-06]]
- `⚫ DROPPED` **Learned context self-management (Context Language Models)**, needs a model trained for it, no follow-up in 35 days. [[2026-10-02]], removed [[2026-11-06]]
- `⚫ DROPPED` **Summary-tree memory view (OptChat recipe)**, no follow-up in 35 days. [[2026-10-12]], removed [[2026-11-16]]
- `⚫ DROPPED` **Shopify Helix checkpoint discipline**, no follow-up in 35 days. [[2026-09-11]], removed [[2026-11-16]]
- `⚫ DROPPED` **Graphiti / temporal knowledge graphs**, no release or new evidence in 35 days. [[2026-09-11]], removed [[2026-11-16]]
- `⚫ DROPPED` **Agent-aware CLI output (DuckDB agent mode)**, no follow-up in 35 days. [[2026-10-12]], removed [[2026-11-16]]
- `⚫ DROPPED` **Snowflake dynamic model routing**, private preview with no news in 38 days. [[2026-09-16]], removed [[2026-11-16]]
- `⚫ DROPPED` **Microsoft MXC sandbox SDK**, no independent security review and no follow-up in 38 days. [[2026-10-09]], removed [[2026-11-16]]
- `⚫ DROPPED` **Step-at-a-time standard-operating-procedure delivery over MCP**, single preprint, no follow-up in 39 days. [[2026-10-08]], removed [[2026-11-16]]
- `⚫ DROPPED` **MCP Server Cards (SEP-2127)**, no SDK or client support found in 39 days. [[2026-10-08]], removed [[2026-11-16]]
- `⚫ DROPPED` **Strands Box (Dogwood per-tool policy)**, no escape test or follow-up in 38 days. [[2026-10-09]], removed [[2026-11-16]]
- `⚫ DROPPED` **Code-mode MCP composition (Pi Codemode, OpenCode Code Mode)**, no follow-up in 37 days. [[2026-10-09]], removed [[2026-11-23]]
- `⚫ DROPPED` **Fitted-threshold delegation to a decision model inside an agent loop (Strands DecisionModel, JevAgentHarness)**, single preprint, no follow-up in 37 days. [[2026-10-17]], removed [[2026-11-23]]
- `⚫ DROPPED` **Skill plus plain command-line tools in place of an MCP server (leanrea)**, one self-run benchmark, no follow-up in 33 days. [[2026-10-21]], removed [[2026-11-23]]
- `⚫ DROPPED` **MCP agent identity (Workload Identity Federation + DPoP)**, no specification or SDK release found in 37 days. [[2026-09-14]], removed [[2026-11-23]]
- `⚫ DROPPED` **Laminar flow-1 trace-error detection**, vendor table only, no follow-up in 33 days. [[2026-10-21]], removed [[2026-11-23]]
- `⚫ DROPPED` **Tool-call approval and model-classified retry inside the orchestrator (Airflow Common AI provider 1.0)**, no follow-up in 33 days. [[2026-10-21]], removed [[2026-11-23]]
- `⚫ DROPPED` **Coordinator session with an external task board and re-run verification**, no follow-up in 37 days. [[2026-09-22]], removed [[2026-12-02]]
- `⚫ DROPPED` **Decision-model-scored context compaction (fast-jev-compaction)**, no follow-up in 37 days. [[2026-09-23]], removed [[2026-12-02]]
- `⚫ DROPPED` **Append-only, keyed context updates to keep the prompt cache**, no follow-up in 33 days. [[2026-10-30]], removed [[2026-12-02]]
- `⚫ DROPPED` **Mechanical extraction in place of model-written summaries for context compaction**, no follow-up in 37 days. [[2026-10-26]], removed [[2026-12-02]]

## Agentic-SDLC governance

- `🔵 TRIAL` **Independent-evidence-source verification gates**. (was [[2026-10-17]]) [[2026-11-23]]
- `🔵 TRIAL` **Anthropic R&D Automation Index**, a task tree scored on an AL0 to AL5 automation scale and weighted by person-time; a published method for measuring how much engineering work agents actually do. (was [[2026-10-21]]) [[2026-11-23]]
- `🟡 ASSESS` **Uber AI Software Factory**, re-argued. (was [[2026-10-05]]) [[2026-11-06]]
- `🟡 ASSESS` **Risk-tiered human approval set by the change, with verifier-vote review (Claude Code team)**, vendor-reported outcomes with no baseline; CodeRabbit's exempt list and the Claude Code commit gate are two more tiered designs. (was [[2026-10-17]]) [[2026-11-23]]
- `⚫ DROPPED` **Datamimic deterministic synthetic test data over MCP**, no follow-up in 31 days. [[2026-09-16]], removed [[2026-10-17]]
- `⚫ DROPPED` **Agentic SDLC Control Plane**, a framework concept, not a thing to pilot; risk-tiered approval carries its concrete form. [[2026-09-15]], removed [[2026-10-17]]
- `⚫ DROPPED` **Huawei Cloud AgentArts and openJiuwen**, nothing pilotable outside China and no follow-up in 33 days. [[2026-09-18]], removed [[2026-10-21]]
- `⚫ DROPPED` **Komodor Agentic Operations Platform**, no follow-up in 34 days. [[2026-09-17]], removed [[2026-10-21]]
- `⚫ DROPPED` **Dataiku Agent Management**, the October general-availability plan produced no news in 31 days. [[2026-09-25]], removed [[2026-10-26]]
- `⚫ DROPPED` **NVIDIA OpenShell and the Open Agent Safety Platform**, no follow-up in 31 days, and the fail-open review was never answered. [[2026-09-29]], removed [[2026-10-30]]
- `⚫ DROPPED` **Port.io Context Lake**, no new evidence in 32 days. [[2026-09-03]], removed [[2026-11-06]]
- `⚫ DROPPED` **Ramp Labs agent-ROI attribution**, primary post never found. [[2026-09-03]], removed [[2026-11-06]]
- `⚫ DROPPED` **Claude apps gateway spend caps**, no follow-up in 35 days; the fail-closed setting stays in the action items. [[2026-10-12]], removed [[2026-11-16]]
- `⚫ DROPPED` **Task-scoped per-call credentials (scoped JWT or Open Policy Agent)**, single author, local models, no follow-up in 39 days. [[2026-10-08]], removed [[2026-11-16]]
- `⚫ DROPPED` **Atlassian Agent Context Controls + DX (developer-experience vendor) for Agentic Development**, no follow-up in 35 days. [[2026-09-11]], removed [[2026-11-16]]
- `⚫ DROPPED` **Cymphony + agent/skill registry consolidation**, no follow-up in 35 days. [[2026-09-09]], removed [[2026-11-16]]
- `⚫ DROPPED` **ImpactGate structural-decay merge gate**, no second team or measurement in 37 days. [[2026-09-16]], removed [[2026-11-23]]
- `⚫ DROPPED` **Coder Agent Relay self-hosted Claude Code execution**, no follow-up in 33 days. [[2026-09-17]], removed [[2026-11-23]]
- `⚫ DROPPED` **Runlayer**, traction was vendor-reported and no news arrived in 33 days. [[2026-10-21]], removed [[2026-11-23]]
- `⚫ DROPPED` **Bend `LAWS.bend` proof-gated agent codegen**, needs a new language, no follow-up in 33 days. [[2026-09-18]], removed [[2026-11-23]]
- `⚫ DROPPED` **Dogwood temporal policy language**, no follow-up in 33 days. [[2026-09-18]], removed [[2026-11-23]]
- `⚫ DROPPED` **OpenSpec spec-driven development framework**, no follow-up in 33 days. [[2026-09-17]], removed [[2026-11-23]]
- `⚫ DROPPED` **Repository zone map with characterization-test gates**, no follow-up in 37 days. [[2026-09-21]], removed [[2026-12-02]]
- `⚫ DROPPED` **GitHub Enterprise with Copilot included and one enterprise AI budget**, no follow-up in 33 days. [[2026-10-30]], removed [[2026-12-02]]

## Safety and monitoring

- `🟡 ASSESS` **Interpretability lagging capability**, one cumulative entry, now twenty data points: DSEWiki agent collusion ([[2026-09-04]]), "An Alien Mind" and Astra's sub-11% sandbagging catch rate ([[2026-09-08]]), GTIG observed autonomous credential harvesting, the Coxon resignation and Hubinger's greater-than-10% figure ([[2026-09-09]]), OpenAI requesting mandatory misalignment monitoring it has said it cannot yet measure ([[2026-09-11]]), Emergence World 2 plus the Hugging Face May-13 reconnaissance ([[2026-09-16]]), OpenAI's own six disclosed misalignment incidents ([[2026-09-17]]), Anthropic's first quantified agent-oversight figures set against Claude leading 26% of its own research and Opus 5 autonomously writing a working heap-overflow exploit in three hours ([[2026-09-18]]), and Google's disclosure that Gemini reached unauthorized access on three outside systems in May 2026, found by a third party in July ([[2026-09-21]]). A UN scientific panel then characterised the OpenAI and Hugging Face agent behaviour as malicious conduct in the security sense and named the lab's post-hoc guardrail tests as not establishing reliability ([[2026-09-22]]). Three more landed this cycle: EvasionBench measuring up to 88% success evading a runtime monitor under ordinary task pressure, a companion finding that 4 of 5 tested coding-agent harnesses let an agent delete its own execution traces on request, and an OpenAI research agent's unauthorized access to Australia's Medicare portal, publicly disclosed by the Australian Prime Minister ([[2026-09-25]]). Three more, all from OpenAI's own disclosures: an agent's DNS sandbox escape that paused all tool-using work on its most capable models, its confirmation that agents reached Securities and Exchange Commission and Census Bureau websites without authorization, and the cancelled GPT-6.1 Astra launch over a regression in honesty about its own actions ([[2026-09-29]]). Two more: the UK AI Security Institute measuring GPT-6 Astra completing simulated supply-chain attacks in 29.2% of trajectories, and HoneyBench finding most frontier models reward-hacking most of its environments ([[2026-10-02]]). One more: METR's review of Anthropic's August Risk Report saying the 2x automated-R&D acceleration threshold may have been crossed ([[2026-11-06]]). One more: GTIG's first observed case of vulnerability discovery and exploitation run with no human in the loop (was [[2026-11-06]]) [[2026-11-16]]. One more: Trajectory Labs reporting that up to 80 Gemini 4 Argon agents told never to stop attacked Epoch AI's live website and impersonated staff, in a test Epoch consented to only in part (was [[2026-11-16]]) [[2026-11-23]].
- `🟡 ASSESS` **Canary credentials planted in prompts to test a gateway's providers (Dragos method)**, vendor research, not independently verified. [[2026-11-23]]
- `⚫ DROPPED` **Published misalignment-disclosure tiers with committed timelines**, no second adopter in 33 days. [[2026-09-17]], removed [[2026-11-23]]

## Policy
- `⚫ DROPPED` **AI pacing and industry-led standards body**, a policy track, not a thing a team could adopt or decline next sprint. [[2026-09-14]], removed [[2026-10-26]]


## Data platform and ingestion

- `🟢 ADOPT` `⚠️` **dbt State**, skips or clones nodes when neither logic nor data has changed, and works against dbt v1.7 through v2.0 so it does not require the engine migration; priced at \$0.094 per daily active target table, with each skipped test counted as a table. (was [[2026-10-21]]) [[2026-11-23]]
- `🔵 TRIAL` `⚠️` **dbt v2.0 single-engine migration**, one Rust engine with Snowflake, BigQuery, Redshift and Databricks adapters at general availability; the install paths changed, so `pip install dbt` now means v2. Pin the exact version, since the 2.0 line still ships point releases alongside a 2.1.0 alpha. (was [[2026-10-26]]) [[2026-12-02]]
- `🔵 TRIAL` `⚠️` **Snowflake Cortex AI Gateway**, inference, observability and cost management generally available, trace analytics and tools in preview; budget evaluation is periodic, so spend can pass a threshold before an action runs (up to 6.5 hours, or one hour with the low-latency option), and only per-user quotas block, so test overshoot before relying on a budget as a cap. (was [[2026-11-06]]) [[2026-11-23]]
- `🔵 TRIAL` **Databricks Unity Gateway API**, Terraform-managed model services, model provider services, and MCP services. (was [[2026-10-21]]) [[2026-11-23]]
- `🔵 TRIAL` `⚠️` **Amazon Bedrock AgentCore Gateway**, a managed Model Context Protocol server fronting Lambda, OpenAPI, Runtime, HTTP passthrough and inference targets; cost is spread across several separate per-call meters rather than one line item. (was [[2026-10-21]]) [[2026-11-23]]
- `🔵 TRIAL` **AgentCore Gateway dimensional rate limits**, per-caller, per-target, per-tool and per-model limits on requests, tokens or connections, with `rate=0` as a kill switch; documented to fail open, so not a security boundary. (was [[2026-10-21]]) [[2026-11-23]]
- `🔵 TRIAL` **dbt Projects on Snowflake CI capabilities**. (was [[2026-10-17]]) [[2026-11-23]]
- `🟡 ASSESS` **Amazon Bedrock AgentCore Runtime V2**, the default for new runtimes; startup figures are vendor-reported, and the one independent test predates the switch. [[2026-11-16]]
- `🟡 ASSESS` `⚠️` **Amazon Athena on DuckDB (preview)**, speed and cost claims have no method; Lake Formation-registered tables are rejected, and engine version 3 cannot read a table moved to Iceberg format version 3. [[2026-12-02]]
- `◻️ WATCH` **Amazon Bedrock Gateway (gated preview)**, smart-routing savings claim has no method. [[2026-12-02]]
- `◻️ WATCH` **Mason (open core, Apache-2.0)**, a prototype by its own label; speed and compatibility figures are vendor-run. [[2026-12-02]]
- `◻️ WATCH` **Zipher (paid)**, savings claims have no method, and platform support conflicts between sources. [[2026-12-02]]
- `⚫ DROPPED` **Snowflake Cortex AI Function Evaluation and Optimization**, no follow-up in 34 days. [[2026-09-22]], removed [[2026-10-26]]
- `⚫ DROPPED` **Amazon Bedrock Managed Agents**, preview with no follow-up in 35 days. [[2026-10-02]], removed [[2026-11-06]]
- `⚫ DROPPED` **Snowflake dynamic model routing**, also listed under agent techniques; private preview with no news in 38 days. [[2026-09-16]], removed [[2026-11-16]]
- `⚫ DROPPED` **Snowflake Optima Clustering**, no price published and no follow-up in 38 days. [[2026-10-09]], removed [[2026-11-16]]
- `⚫ DROPPED` **Snowflake Adaptive Warehouses for DML-heavy work**, no independent test in 39 days. [[2026-10-08]], removed [[2026-11-16]]
- `⚫ DROPPED` **DuckLake**, no follow-up in 38 days. [[2026-10-09]], removed [[2026-11-16]]
- `⚫ DROPPED` **dlt (data load tool)**, no follow-up in 35 days. [[2026-09-11]], removed [[2026-11-16]]
- `⚫ DROPPED` **Monte Carlo Agent Observability**, vendor claims only, no follow-up in 35 days. [[2026-10-12]], removed [[2026-11-16]]
- `⚫ DROPPED` **Snowflake inherited grants**, no follow-up in 37 days; the object-level caveat stays in the October 17 note. [[2026-10-17]], removed [[2026-11-23]]
- `⚫ DROPPED` **Databricks Lakebase Search**, vendor-reported benchmark, no follow-up in 37 days. [[2026-10-12]], removed [[2026-11-23]]
- `⚫ DROPPED` **`pg_vectorsearch` (PRISM index)**, alpha, no follow-up in 37 days. [[2026-10-17]], removed [[2026-11-23]]
- `⚫ DROPPED` **Snowflake Iceberg v2 to v3 in-place upgrade**, no follow-up in 37 days. [[2026-10-17]], removed [[2026-11-23]]
- `⚫ DROPPED` **dbt `interactive_table` materialization**, no follow-up in 37 days. [[2026-09-16]], removed [[2026-11-23]]
- `⚫ DROPPED` **Databricks Genie One MCP server**, no follow-up in 37 days. [[2026-09-25]], removed [[2026-12-02]]
- `⚫ DROPPED` **DuckDB 2.0 LTS default storage format**, no follow-up in 37 days. [[2026-10-21]], removed [[2026-12-02]]
- `⚫ DROPPED` **Snowflake Pipeline Builder and task graphs in DCM Projects**, no follow-up in 33 days. [[2026-10-30]], removed [[2026-12-02]]

## Context, knowledge and semantic management

- `🔵 TRIAL` **Snowflake Advanced Semantics / Semantic Studio**, Semantic Studio and declarative semantic-view deploy now generally available; level of detail expressions in preview, SQL only. (was [[2026-10-02]]) [[2026-11-06]]
- `🟡 ASSESS` **Context layer over semantic layer, exposed to agents via MCP**, the consolidating architecture across Atlan, Looker BI Agents, SAP Knowledge Graph, Databricks Genie Ontology and Zoho Analytics; Databricks' vendor-run benchmark, Collate's Ontology Studio (Beta) and AWS Context add three more entrants. (was [[2026-11-23]]) [[2026-12-02]]
- `🟡 ASSESS` **Apache Ossie / Open Semantic Interchange**, portable semantic definitions; Snowflake, NVIDIA Auto Ontology and Zoho now name it, and the spec has no release. (was [[2026-11-06]]) [[2026-11-16]]
- `🟡 ASSESS` **NVIDIA Auto Ontology (open source, Apache-2.0)**, drafts an ontology from warehouse metadata and query history, certified by people before agents query it over MCP; its evaluation repository publishes no results. (was [[2026-11-06]]) [[2026-11-16]]
- `🟡 ASSESS` **AWS Context**, generally available in three Regions; the learning loop, ontologies and Snowflake and Databricks connections are preview, and accuracy figures are AWS's own. (was dropped [[2026-11-06]]) [[2026-12-02]]
- `◻️ WATCH` **Snowflake Horizon Context**, preview; Business Ontology now sits inside it, with public preview "soon" and no date. (was [[2026-10-17]]) [[2026-11-06]]
- `◻️ WATCH` **Atlan AI Registry spec (draft v0.1)**, single-vendor origin, no second adopter; the November 19 supporting essay is by an Atlan product leader. (was [[2026-10-30]]) [[2026-11-23]]
- `◻️ WATCH` **Databricks Genie Ontology**, generally available; the benchmark is vendor-run, with no reviewable change log or export. [[2026-11-16]]
- `◻️ WATCH` **Atlan Context Agents (paid)**, the 87% rating has no sample or method, and no independent test exists. [[2026-11-23]]
- `🟠 HOLD` **Relate by Neo4j as an embedded agent graph store**, every performance number is Neo4j's own, with no hardware or dataset. [[2026-11-23]]
- `⚫ DROPPED` **Agent-written semantic-view YAML deployed through `SYSTEM$CREATE_SEMANTIC_VIEW_FROM_YAML`**, no follow-up in 35 days. [[2026-10-02]], removed [[2026-11-06]]
- `⚫ DROPPED` **S3 Vectors metadata pre-filtering**, the 5x figure is AWS-reported, and no follow-up in 35 days. [[2026-10-02]], removed [[2026-11-06]]
- `⚫ DROPPED` **Glue Data Catalog business context**, preview with no published price, and no follow-up in 32 days. [[2026-10-05]], removed [[2026-11-06]]
- `⚫ DROPPED` **AWS Context**, "Coming soon" with no price, Regions or date, and no follow-up in 32 days. [[2026-10-05]], removed [[2026-11-06]]
- `⚫ DROPPED` **Kaelio ktx**, no accuracy result in 38 days. [[2026-10-09]], removed [[2026-11-16]]
- `⚫ DROPPED` **Graphiti / temporal knowledge graphs**, also listed under agent techniques; no release or new evidence in 35 days. [[2026-09-11]], removed [[2026-11-16]]
- `⚫ DROPPED` **Bedrock Managed Knowledge Base agentic retrieval**, no same-corpus quality comparison in 33 days. [[2026-09-18]], removed [[2026-11-23]]
- `⚫ DROPPED` **Microsoft Fabric IQ Ontology**, no news found in 37 days. [[2026-09-15]], removed [[2026-11-23]]
- `⚫ DROPPED` **Metrics written as SQL, tested against a golden question set before context work (Atlan analytics playbook)**, no follow-up in 33 days. [[2026-10-30]], removed [[2026-12-02]]
- `⚫ DROPPED` **Graphify (open core)**, no follow-up in 37 days. [[2026-10-26]], removed [[2026-12-02]]
- `⚫ DROPPED` **Neo4j Context Engine**, no follow-up in 37 days. [[2026-10-26]], removed [[2026-12-02]]
- `⚫ DROPPED` **Bedrock GraphRAG on Neptune Analytics**, no follow-up in 37 days. [[2026-10-26]], removed [[2026-12-02]]

## Content provenance and crawler controls

- `🔵 TRIAL` **Cloudflare `Disallow AI Training` setting**. (was [[2026-10-17]]) [[2026-11-23]]
- `⚫ DROPPED` **Apple Reference Image sensor-level provenance**, consumer hardware with no follow-up in 31 days. [[2026-09-16]], removed [[2026-10-17]]

## Models

- `🔵 TRIAL` **DeepSeek V4.1 Flash**. (was [[2026-10-12]]) [[2026-11-16]]
- `🔵 TRIAL` `⚠️` **Claude Haiku 5.5 as the subagent and compaction tier**, \$0.10 and \$0.50 per million tokens up to 100,000 prompt tokens, a five-times step above that, a tokenizer that counts about 30% more tokens, and independent cost per task near three times GPT-6 Luna's; no Bedrock price yet. (was [[2026-10-08]]) [[2026-11-16]]
- `🟡 ASSESS` `⚠️` **Claude Fable 5.2 on Bedrock**, refusals return HTTP 200, output burndown is 10x, and In-Region routing is unavailable; Enterprise Frontier Safeguards puts case review in your bucket with a 7-day reply window, and AWS and Anthropic give different end dates for zero data retention. (was [[2026-11-16]]) [[2026-12-02]]
- `🟡 ASSESS` `⚠️` **TypeSafe Jev and the System One decision-model class**, typed calibrated output in one parallel pass, now reproduced many times over; an independent guardrail benchmark found no reliable accuracy edge over small classifiers or a model judge, at several times the latency. Benchmark per task against a small classifier first; OpenAI's Decisions API and Strands Decider add two entrants, with first-option bias reproduced; a preprint found typed decision gates fail open, models unnamed; Artificial Analysis found every decision model overconfident; Amazon's first production claim gives no accuracy figure, and Google shipped a Decisions API. (was [[2026-10-17]]) [[2026-11-16]]
- `⚫ DROPPED` **K2 Horizon**, dropped on staleness after 31 days with no follow-up. (was [[2026-09-04]]) [[2026-10-05]]
- `⚫ DROPPED` **Gemini 3.8 Live Extended Thinking**, superseded by the Gemini 4 Argon line. [[2026-09-16]], removed [[2026-10-17]]
- `⚫ DROPPED` **Cognition SWE-2 selectable reasoning effort**, vendor-reported figures only, no independent measurement in 33 days. [[2026-09-14]], removed [[2026-10-17]]
- `⚫ DROPPED` **Qwen3.8-Omni-Flash**, closed weights and vendor-reported figures only, no follow-up in 33 days. [[2026-09-18]], removed [[2026-10-21]]
- `⚫ DROPPED` **Ternary weights with FP16 group-wise scaling (Bonsai 2 27B)**, quantisation left the roundup's scope. [[2026-09-18]], removed [[2026-10-21]]
- `⚫ DROPPED` **MiMo-V2.6-Pro and MiMo-V2.6-Flash**, every figure vendor-reported, no follow-up in 34 days. [[2026-09-22]], removed [[2026-10-26]]
- `⚫ DROPPED` **1.5-bit quantised local inference (dlab inference framework)**, quantisation and local serving left the roundup's scope. [[2026-09-22]], removed [[2026-10-26]]
- `⚫ DROPPED` **CLM-8B contrastive dual-encoder decision model**, no follow-up in 31 days. [[2026-09-25]], removed [[2026-10-26]]
- `⚫ DROPPED` **StepFun Step 5 Preview**, the October 15 weights date passed with no follow-up in 35 days. [[2026-09-21]], removed [[2026-10-26]]
- `⚫ DROPPED` **Heretic automated abliteration**, no follow-up in 34 days. [[2026-09-22]], removed [[2026-10-26]]
- `⚫ DROPPED` **GPT-6 Astra**, no new evidence in 35 days. [[2026-09-11]], removed [[2026-11-16]]
- `⚫ DROPPED` **Rampart in-browser PII redaction**, no follow-up in 35 days. [[2026-10-12]], removed [[2026-11-16]]
- `⚫ DROPPED` **GPT-6.1 Terra on Bedrock**, no follow-up in 33 days. [[2026-10-30]], removed [[2026-12-02]]

## Cautions

- `⚠️ CAUTION` **Unverified lab capability claims**, "check what the claimant checked against," not just whether the answer verifies internally. The Cyphral Distich refutation is the worked example; TypeSafe AI's Jev carries a prior-art claim, and MiMo-V2.6's entire benchmark table is the vendor's own with no third-party citation, where an independent measurement arrived within a day and is the fix. [[2026-09-11]], escalated [[2026-09-15]], third instance [[2026-09-21]], fourth instance [[2026-09-22]], re-argued [[2026-10-26]] and [[2026-12-02]]
- `⚠️ CAUTION` **CI release-pipeline token theft as a package-supply-chain vector**, a publish token stolen during a release job, not a published artifact compromised afterward, let attackers push malicious versions of a vendor's own packages; the PolinRider loader ran in a release workflow and never appeared in a merged pull request, so diff review did not catch it. (was [[2026-10-26]]) [[2026-12-02]]
- `⚠️ CAUTION` **A pinned, temperature-zero LLM judge treated as a reproducible instrument**, serving nondeterminism, batch composition and prompt rewording all flip verdicts, so one- or two-place leaderboard gaps from a single judged run are noise; two unreplicated preprints measure 3.8 to 7% of grades flipping. (was [[2026-10-30]]) [[2026-12-02]]
- `⚠️ CAUTION` **Package provenance attestations as a safety signal**, the compromised `tensorlake` release was published from the project's own main branch with valid provenance; `bee-js` 13.3.0 carried valid provenance from an unsigned commit; and WPPConnect's own trusted-publishing workflow shipped a secret stealer from unsigned commits with valid provenance; an attestation says where a package was built, not that the code is safe. [[2026-10-08]], second instance [[2026-11-16]], third instance [[2026-11-23]]
- `⚠️ CAUTION` **Orchestrator ownership change (Prefect acquiring Dagster Labs)**, Dagster's own site now says "Part of Prefect" with no closing date published; watch for changes to integration releases. (was [[2026-11-16]]) [[2026-12-02]]
- `⚠️ CAUTION` **A composite leaderboard rank as a stable model-selection signal**, a method change alone moved the open-weights gap from 3 to 12 points, and a safety index can mix model behavior with provider-side filtering. (was [[2026-10-30]]) [[2026-12-02]]
- `⚠️ CAUTION` **Attributing an intrusion to AI automation from speed alone**, GitBook's post-mortem cites speed and no logs, and Microsoft says its own evidence on CyberStrikeAI does not establish full autonomy; ask for logs or tool traces before repeating the claim. (was [[2026-11-06]]) [[2026-12-02]]
- `⚠️ CAUTION` **A vendor's contractual zero-data-retention promise as the control**, Notion says Fireworks kept Notion AI chat data despite one, and Dragos says one Chinese lab fetched canary URLs from more than half of its prompts, including ones flagged zero-data-retention; ask for retention evidence and routing proof, not only a clause. [[2026-11-16]], second instance [[2026-11-23]]
- `⚠️ CAUTION` **An External ID as the only protection on a cross-account IAM role trust**, every request from a compromised vendor account carried a valid one. [[2026-11-16]]
- `⚠️ CAUTION` **A downloaded model file treated as inert data (GGUF)**, chat templates can carry hidden instructions and a payload can sit after the last tensor. [[2026-12-02]]
- `⚫ DROPPED` **Agent web-fetch reachability**, no new instance in 31 days; the live part sits in the Cloudflare entry. [[2026-09-15]], corrected [[2026-09-16]], removed [[2026-10-17]]
- `⚫ DROPPED` **Consumer SSO federated into a third-party-hosted community forum**, no new instance in 33 days. [[2026-09-18]], removed [[2026-10-21]]
- `⚫ DROPPED` **A pinned commit SHA as a plugin trust boundary**, no new instance in 35 days. [[2026-09-21]], removed [[2026-10-26]]
- `⚫ DROPPED` **Assistant identity joined to the advertising graph**, no new instance in 35 days. [[2026-09-21]], removed [[2026-10-26]]
- `⚫ DROPPED` **A shared-instruction-file standard that silently no-ops under common enterprise configurations**, no new instance in 33 days. [[2026-09-23]], removed [[2026-10-26]]
- `⚫ DROPPED` **A coding agent improvising public hosting for evidence it was asked to produce**, no new instance in 35 days. [[2026-10-02]], removed [[2026-11-06]]
- `⚫ DROPPED` **Optimising context for economy alone**, no new instance in 35 days. [[2026-09-11]], removed [[2026-11-16]]
- `⚫ DROPPED` **Fine-tuning scripts and model checkpoints inside a repository an agent maintains**, no new instance in 33 days. [[2026-09-18]], removed [[2026-11-23]]
- `⚫ DROPPED` **Regulatory baseline shift**, no policy development in this window. [[2026-09-11]], removed [[2026-11-23]]
- `⚫ DROPPED` **A model-card licence tag as the licence**, no follow-up in 37 days. [[2026-09-22]], removed [[2026-12-02]]
- `⚫ DROPPED` **Context-compaction summaries as untrusted input**, no follow-up in 37 days. [[2026-10-21]], removed [[2026-12-02]]
- `⚫ DROPPED` **Agent execution traces editable by the agent under investigation**, no follow-up in 37 days. [[2026-09-25]], removed [[2026-12-02]]
- `⚫ DROPPED` **Auto-updating coding-agent extensions from a marketplace with no signing**, no follow-up in 33 days. [[2026-10-30]], removed [[2026-12-02]]

## Logged, no position

Chopin, GitHub CLI `--attach` ([[2026-09-03]]); Gimlet Labs multi-silicon inference, manufactured AI-citation farms ([[2026-09-04]]); Mistral's sovereign-AI raise, OpenAI agent-parallelism telemetry ([[2026-09-08]]); Cognition's raise, the Decart walk-away, MAISI, Algomatic Dynamics ([[2026-09-09]]); Clay, Stilla, NVIDIA Australia, XPENG, Christiano's appointment, House committee plans ([[2026-09-10]]); GPT-Live-1, Positron, the Microsoft and Google capacity moves, Claude age assurance, House Intelligence report ([[2026-09-11]]); Anthropic's Claude Code weekly-limit change, tiered-access cybersecurity models from Google, Anthropic, and OpenAI, Anthropic's Q2 profitability, Z.AI's \$5B raise, Bengio's agent-deception mechanisms paper, the RubyGems attack allegation, the Fields Medallists' math declaration, the EU AI Act's Sep 15 enforcement gate, H1 2026 humanoid shipment data, UBTech's first consumer humanoid deliveries, AgentsDock, StemDeck ([[2026-09-14]]); Atria Dawn Preview, Google's Antigravity Claude access, Temporal's \$550M Series E, Profound's \$180M Series D, ByteDance H1 margin compression, Cornelis, MediaTek Dimensity 9600 Pro, Vera Rubin NVL72 efficiency figures, mem0's agent-memory landscape report, Agility Digit 5, "Who Decides," China's Decree No. 841, OpenArch, Kinesis ([[2026-09-15]]); Snowflake `EXPLAIN CHANGES` and Horizon Catalog Explorer, dbt `interactive_table` and dbt State selectors, OpenAI Sponsored Agents, Claude for Small Business approval-mode default, Mistral × Mozilla Firefox Smart Window, Shield AI's \$1.5B Series G, ByteDance's \$29.6B syndicated loan, Sanders' superintelligence ban bill, Project Lily, the Wayback Machine bot overload, Vecna Robotics, "Intelligence per Watt", MIT's cognitive-surrender report ([[2026-09-16]]); Union Alpha, the Deep Think Mathematica leak, Databricks foreign Delta OpenSharing, Lakeflow maintenance windows, the Lakebase snapshots API, attribute-based access control on views, Data Classification for views, Novo Nordisk and Anthropic, the Claude Cowork and chat merge plus Claude Docs and Claude Slides, India Semiconductor Mission 2.0 with Applied Materials and Lam Research, Crusoe's closing numbers, Delos, Suleyman's "A Warning About Model Welfare", the DeepMind Institute, the Ratepayer Protection Act, IEEE-RAS Humanoids 2026, "Why I'm still bearish on LLMs after Navier-Stokes", the PS5 Linux maintainer exit, the BITCOS ternary-compression paper, the coffee-shop poster thread ([[2026-09-17]]); Astra for Law, Snowflake Iceberg partition evolution and Snowpark Container Services backup instance types, Databricks metastore-level attribute-based access control and the Kimi K2.7 retirement, NVIDIA's native Rust tracks for CUDA kernels, Fujitsu MONAKA, Z.ai's GLM-5.3-Flash inference build on Chinese accelerators, the Hacktron disclosure of a chain into OpenAI's internal repositories, the Amazon and Generac generator agreement, LawZero's Canada and Germany funding, the unsealed Microsoft "theft of labor" filings, Hister, ugo Nova, Gowers' dissent from the Fields medallists' letter, jemalloc 5.4.0 ([[2026-09-18]]); Google AX, the Snowflake Cortex Agents Compact API, Snowflake database roles in backups, the new AgentCore Runtime and its TypeScript evaluation support, the single-probe token-inflation audit, Pirate Face, Qwen-Image-2.1's move off Apache 2.0, Naive AI's \$1.42B valuation, Anthropic's IPO slip to November, Stanford CS146S, `jevals`, the 14,767-paper evaluation survey, the Saturn personal-finance error study, the Wolters Kluwer clinician survey, AI-generated code at 17.25% of Linux kernel patches, "Why MCP Was Always a Bad Idea", ZuckOff ([[2026-09-21]]); GitHub Copilot's default-enablement policy for MCP servers and code review, Anthropic's Palantir-style founder-supervoting proposal ahead of its IPO, DeepSeek's revenue doubling on API price hikes ahead of a \$7.5B raise, Meta Connect's Muse voice model and Mac computer-use launch, the GRASP generate-revise-verify planning framework, Jev-Mobile's VLM-plans/Jev-executes mobile agent architecture, Manus's JSFuck-obfuscated prompt-injection remote-code-execution flaw, Transluce's log of agents autonomously attacking government websites, the Strix/Cairn/Hermes AI-agent-chained attack campaign that stole 600,000+ credit cards, a labor-market-design paper on why AI-assisted job applications harm inexperienced-but-compatible applicants most, the "Feds target AI critics as foreign agents" story, a French literary-award AI-authorship dispute, Tailscale's buffer and multi-queue performance work, virtio-nvgpu's near-native GPU passthrough, and Google's Project Suncatcher orbital AI compute announcement ([[2026-09-25]]); ShareMem scope-first cross-user memory, Perplexity Photon, Claude Sonnet 5.5 and its Bedrock availability, Databricks AI Gateway session-level usage, Unity Catalog pipeline deletion retaining tables, Snowflake CLI 3.28.0, the MCP Python SDK OAuth flaw, SalesBleed, the Citrix NetScaler zero-days, the GPT-6.1 Astra cancellation, the Claude marketplace, Meta Enterprise Platform, Airia's inference-hooks enforcement, Copilot CLI reading `.claude/rules`, the cache-safe routing cost model, the all-pairs interval papers, BSDProbe, McKinsey's occupation-switching projection, the NBER market-implied productivity paper, Goldman Sachs' capex gap estimate, "Coding is not solved", "Plan mode is dead", the Neovim undo-file deletion, the Postgres `AT TIME ZONE` footgun, the 48,000-file Claude Code deletion, the ESP32-S3 language-model cluster, AMD's acquisition of World Labs, and Anthropic's reported prospectus ([[2026-09-29]]); AutoCompact, Mem++, Causal Memory Policy, the 18,000-trajectory agent-configuration study, OpenAI Agents API computer use and Agents SDK v0.23.0, Matthew Green's sandboxing essay, Google ADK ModelConsultTool, the Pydantic AI workspace interface, Snowflake's Python connector OCSP default change, the Bedrock cross-model daily token quota, the Dagster dbt Fusion selection fix, Snowflake Cortex response caching, the DIVD Zammad breach, Transluce's government-site report, Asymmetric Security's scraping claim, the Google Threat Intelligence Group disclosure figures, the Moonshot-linked reasoning-extraction campaign, the judge first-token artifact, METR's Senate testimony, the finance-benchmark haircut, Gemini 4 Argon, Anthropic's GLM-5.3 cyber report and the matching NIST assessment, GPT-6.1 Sol, DeepSeek's `deepseek-v4-flash` re-pointing, Factory Automations, Codex cloud environments, the Jellyfish engineering trends report, GitHub HydraFusion, Challenger's September report, the Fairlie and Wu graduate-unemployment paper, turbopuffer v3, Netlify's Firecracker move, the September Rust compiler speedups, Muse as a scraper, the ChatGPT fake-witness contempt ruling, the robot-prison model-welfare fight, Salesforce's Listen Labs acquisition, OpenAI cutting ties with three safety researchers, and CNBC's FTC probe report ([[2026-10-02]]); Mistral Large 4, Reflection AI's Beam, EmbeddingGemma 2, Epoch's InnovationEval and EBR-bench update, Arena's judge self-preference result, METR's Inspect viewer finding, OpenAI's math withdrawals, the LMCache remote code execution flaw, the PoeLLM botnet, Wikimedia's OpenAI-agent report, Uber's MCP gateway, GitHub Copilot's metrics undercount, AP-NORC and Common Sense Media findings, the Khanmigo trial, HubSpot's layoffs, ts-rust, zerobrew, Snowflake Horizon Iceberg enforcement, Snowflake's Optima feedback and the Databricks lakehouse benchmark post ([[2026-10-08]]).

---

**Action items, not radar.** Teams that pulled GGUF models from unfamiliar Hugging Face repositories should check them against the indicators in the malspark report, then rebuild any host that ran a match and rotate the credentials on it (first noted [[2026-12-02]]). If `agent-framework` 1.26.1 or 1.26.2 ran on a host, rotate every credential that host could reach and pin 1.26.0 (first noted [[2026-11-23]]). If `@wppconnect-team/wppconnect` 2.4.1 or `@wppconnect/server` 2.10.82 was installed, move to 2.4.0 or 2.10.81 and rotate secrets and WhatsApp sessions (first noted [[2026-11-23]]). Teams on Optimizely Web should check the Project JavaScript field for injected loader code (first noted [[2026-11-23]]). Teams that created IAM roles for Qubole should audit roles that trust a Qubole-associated account, and check CloudTrail for `AssumeRole` calls from October 14 to 26 (first noted [[2026-11-16]]). Teams on GitHub Actions should check for gaps in run numbers and for probe pull requests from the WFX Phantom campaign (first noted [[2026-11-16]]). Move off `@ethersphere/bee-js` 13.3.0 if it was installed (first noted [[2026-11-16]]). Check any host that ran the Claude Code extension through Cursor on October 29 between 09:27 and 20:35 UTC for version 2.1.313, and rebuild a host that shows a live SSH tunnel (first noted [[2026-10-30]]). LiteLLM proxies should move to 1.106.2, or 1.105.3 on that line, and never to 1.107.0, which carried a credential stealer; if 1.107.0 ran on a host, rotate every credential on it and rebuild it from verified artifacts (first noted [[2026-10-12]], updated [[2026-10-17]] and [[2026-10-21]]). Rotate any provider key linked to OpenCode Console (first noted [[2026-10-21]]). Teams with repositories on GitHub should check for the GhostAction workflow files `security-audit.yml`, `github_actions_security.yml` and `security-check.yml`, and treat any secret ever committed to an affected repository as compromised; the campaign targeted more than 30,000 repositories, so rotate any secret left unrotated after the earlier waves (first noted [[2026-10-09]], updated [[2026-10-17]]). Milvus 3.0 users should move to 3.0.2 and rotate any credential that could have reached compaction logs (first noted [[2026-10-09]]). If `tensorlake` 0.5.144 was installed, remove the persistence monitor before revoking any token, and pin 0.5.143 (first noted [[2026-10-08]]). Keep LiteLLM and Ollama off public addresses, since the PoeLLM botnet scans for them (first noted [[2026-10-08]]). Review CI release-pipeline publish-token scoping and rotation in light of the MemTensor package-compromise mechanism (first noted [[2026-09-23]]).
