---
type: topic
tags: [topic, token-cost, model-routing]
updated: 2026-12-02
living: true
---

# Token Cost and Model Routing

What actually drives the cost of running agents, which interventions survive independent benchmarking, and the shift from cheap tokens to choosing how hard a model tries.

## Where this stands

A cost intervention is credible only if it reduces calls, output or re-sent context. Shrinking one input channel's bytes fails the test, which is why terminal-output compression was dropped after benchmarks showed it made coding 1 to 17 percent more expensive. The October measurements point the same way: Pensieve cut tool calls 43% and cost 18% on 72 tasks, with one model and four repos, and the Terse plugin cut total cost only 2% because thinking tokens roughly doubled. None reports task success. The dominant driver is still quadratic context accumulation: a 10-step agent loop costs roughly 23x a single pass and a 20-step loop about 85x. Prompt caching is the largest single lever, near 90 percent below uncached input, and Sonnet 5.5 cache reads on Bedrock fell 50% to \$0.10 per million tokens from October 7. OpenAI's 12-hour prompt caching writes at 2.5 times the input price, so a cache now has a write premium to net against the read saving. Requesty, an AI gateway vendor, says Claude users lost 23.1% of their bill to rebuilding prompt caches after pauses, against 9.3% for GPT, but the figure is vendor-reported and contested. An Anthropic employee on Hacker News says it includes breaks over 30 minutes that expire both caches, and the defensible row is 5 to 30 minute pauses: 15.2% against 0.8%.

Cheap-model routing is the one behavioural pattern at adopt, and its ring stands on the original Spotify Portal evidence. The gateway is becoming where model choice is argued with traffic data. Databricks says traffic from more than 10,000 companies on its Unity Gateway shows single-provider use falling from about 64% in July to 28% by November 2, and open-weight token share rising from 7.3% to 30.9% (vendor-reported). The sample is firms that already chose a gateway, so some of the fall is selection. The firmer result is the cost spread: median user spend of \$2.49 against \$699.74 at the 99th percentile, which argues for per-user quotas over one shared cap. Databricks (Unity Gateway Insights, November 18) and LiteLLM (Lens Profiles, November 19) both turn agent traces plus gateway spend into task-level cost reports, and both publish only self-estimated or illustrative numbers: Databricks estimates seven small MCP server bugs wasted \$499K in tokens, and LiteLLM labels its figures "Illustrative demo data". No one has shown that discovered task categories stay stable enough to compare models. Databricks' Smart Router claims a cut of more than 30% in average task cost with no method, and AWS AgentCore Gateway falls back to another target when throttled, but each attempt bills as a gateway invocation and the caller cannot see which destination answered. AWS entered the model gateway market on December 1 with Bedrock Gateway (gated preview), which sets dollar limits per user, group or role and stops requests "before they reach a model". AWS says smart routing gives "comparable quality" at 40 to 50% lower cost and names no method. AWS Billing's new AI budgets hard-stop only Bedrock and only per account, so only the gateway has a per-user stop, and LiteLLM admits its own budgets are not a strict hard stop. The radar holds Bedrock Gateway at watch.

Spend caps need a correction. The November 6 edition said Cortex AI Gateway budget actions take up to eight hours. Snowflake's cost-management page says budget evaluation is periodic, so spend can pass a threshold before an action runs, up to 6.5 hours, or one hour with the low-latency option, while quota blocks apply within minutes. Only per-user quotas block, so test overshoot on a looping agent before relying on a budget as a cap; the radar entry moved on November 23. Decision models are the newest cost claim. Amazon says its Strands Decider replaced Claude Sonnet 4.6 on a 20-label ticket-routing job "just as well at 98% less cost", at about \$0.0222 a ticket against \$0.0005, with no volume or accuracy figure, and Google shipped a Gemini Decisions API at \$0.10 per million input tokens. Both are vendor numbers, and the useful part is Amazon's live three-way switch with a 45-second rollback. The fitted-threshold delegation preprint (agents 81.1 to 89.0 percent cheaper, but only with a threshold fitted on the agent's own trajectories, and 19.0 points lost unfitted) left the radar on November 23 after 37 days with no follow-up.

Model terms keep changing, and list price again says little about cost per task. OpenAI released GPT-6.2 Astra at \$8 input and \$40 output per million tokens and GPT-6.2 Sol at \$2 and \$10 on November 17, as reported by aiweekly.co, because the first-party page was not reachable. Google released Gemini 4 Neon on November 18 at \$3 and \$15 (vendor-reported). Anthropic's Claude Fable 5.2 and the restricted Mythos 5.2 launched November 9 at \$8 and \$40, and on Bedrock refusals return HTTP 200, Fable 5.2 requires `aws_review` data retention, output burndown against quota is 10x for Fable 5.2 and 2.5x for Mythos 5.2, and neither supports In-Region routing (assess). Gemini 4 Carbon costs \$2 and \$10 until November 30, then \$4 and \$20. Haiku 5.5 (trial, with caution) lists at \$0.10 and \$0.50 up to 100,000 prompt tokens, counts about 30% more tokens, and measured near three times GPT-6 Luna per task. GPT-6.1 Terra on Bedrock adds a 10% In-Region fee and a 10x output burndown, and the radar dropped it on December 2 after 33 days with no follow-up, while DeepSeek V4.1 Flash stays at trial. Artificial Analysis put Sonnet 5.5 near \$7.60 per task, and Gemini 4 Argon spends 62,000 output tokens per task against 27,000 for GPT-6 Astra. Cost checks belong at the chosen thinking effort, not at list price. Amazon released Ergo, its first open-weight model, on December 1 at \$1 input and \$3 output per million tokens on Bedrock, per CNBC citing vendor figures. Google's Antigravity command-line tool billed custom agents at exactly 4 times the Gemini quota per token, per a GitHub issue. Google called that intentional on November 27, then reverted it on November 30. Other spend data remains averages and self-reports: Ramp says company AI token spend grew 8.9% while token volume rose 37.1%, its data lead advises a \$1,000-a-month soft cap per engineer, and automated sessions rose from 12% to 58% of its Inspect agent's cost (per The Pragmatic Engineer, December 1, all Ramp's figures), and dbt State at \$0.094 per daily active target table counts each skipped test as a table. Zipher says its agents cut customer data-workload cost 40 to 60%, with no baseline, sample or method, and its one named-customer range (Hertz, 25 to 40%) sits below the headline. The radar holds it at watch.

## Open questions

- Does Amazon publish a method for Bedrock Gateway's 40 to 50% smart-routing saving, and does its per-user dollar stop hold once the gateway leaves gated preview?
- Does Requesty publish the pause-length split behind its 23.1% against 9.3% cache-rebuild figures, and does the 5 to 30 minute row (15.2% against 0.8%) replicate?
- Does Zipher publish a baseline and method for its 40 to 60% workload-cost cut?
- What does Amazon's Ergo cost per task at the chosen effort, beyond its \$1 input and \$3 output list price per million tokens?
- Does a measured overshoot test show how far past a per-user quota or a budget a looping agent runs on Cortex AI Gateway, given evaluation that can lag up to 6.5 hours?
- Does Databricks publish the method behind its gateway sample, and does the fall in single-provider use hold outside firms that already chose a gateway?
- Do Unity Gateway Insights or Lens Profiles publish real, non-illustrative task-category figures, and do the categories stay stable enough to compare models?
- Does Amazon publish volume and an accuracy figure for the Strands Decider switch, and does Google publish accuracy as numbers for the Gemini Decisions API?
- What do GPT-6.2 Astra and Sol cost per task at the chosen effort once OpenAI's first-party page is readable, and what does Gemini 4 Neon cost?
- What does Claude Fable 5.2 cost per task at the chosen effort, and does the 10x output burndown make it cheaper or dearer than Mythos 5.2 in practice?
- Does Gemini 4 Carbon's price doubling on November 30 change the routing choice, and does Qwen4-Max-Preview get a pay-per-token price?
- Does Devin publish numeric quotas for its plans, and what does SWE-2 cost per task once the free period for self-serve plans ends on November 30?
- Does Anthropic ship the cheaper `agent_summary` mode or an off switch, and does an audit settle 2% against 16.4% of spend?
- Does the Ramp pattern of spend growth well below token growth, and its advice of a \$1,000-a-month soft cap per engineer, hold in a sample with a stated method?
- Does Terra's cost per task still beat the current cheap tier once the 10% In-Region fee and the 10x output burndown are counted?
- Does Databricks publish a method, task set and quality measure for the Smart Router's claimed 30% cost cut?
- What failover latency does AgentCore Gateway add when a primary is throttled, and how do callers audit which destination answered?
- There is no good public writeup of cache-hit-rate engineering for agent loops. Does OpenAI's 2.5 times cache-write price change the break-even?
- Is Gemini 4 Argon's cost advantage still there when introductory pricing doubles and its higher token use is counted?
- What does Haiku 5.5 cost on Bedrock, and does its cost per task still beat the alternatives once the tokenizer and the 100,000-token step are counted?
- Does HydraFusion's per-task workflow choice beat a fixed model choice on cost and quality once numbers appear?
- Nobody has published what happens when selectable reasoning effort and external routing are used together.
- Do hard spending caps by default become standard on usage-billed services, and what do revenue-critical applications do instead?
- Does anyone publish a measured dbt State bill, with skipped tests counted, for a test-heavy project?
- The token-inflation audit has been run once, by its authors, against unnamed providers. Nobody has reproduced it or published an output-length commitment.

## 2026-12-02

![[2026-12-02#^ep-bedrock-gateway]]

![[2026-12-02#^pr-requesty-cache]]

![[2026-12-02#^pr-antigravity-quota]]

![[2026-12-02#^sdlc-ramp]]

![[2026-12-02#^tert-ergo]]

![[2026-12-02#^tool-zipher]]

Source note: [[2026-12-02]]

## 2026-11-23

![[2026-11-23#^ep-databricks-ai-index]]

![[2026-11-23#^ep-gateway-trace-analytics]]

![[2026-11-23#^tert-gpt62]]

![[2026-11-23#^tert-gemini-neon]]

![[2026-11-23#^correction-cortex-gateway-lag]]

Source note: [[2026-11-23]]

## 2026-11-16

![[2026-11-16#^ac-decision-models]]

![[2026-11-16#^headline-fable-bedrock]]

![[2026-11-16#^ep-fable-bedrock-terms]]

![[2026-11-16#^tert-fable-mythos-release]]

![[2026-11-16#^tert-other-models]]

Source note: [[2026-11-16]]

## 2026-11-06

![[2026-11-06#^ep-cortex-ai-gateway]]

![[2026-11-06#^radar-cortex-ai-gateway]]

![[2026-11-06#^sdlc-ramp-ai-spend]]

![[2026-11-06#^sdlc-spend-controls]]

![[2026-11-06#^sdlc-swe-2-free]]

![[2026-11-06#^sdlc-parallel-agent-cost]]

![[2026-11-06#^prac-lawson-framework-cost]]

![[2026-11-06#^spotlight-claude-mem]]

Source note: [[2026-11-06]]

## 2026-10-30

![[2026-10-30#^headline-agent-summary]]

![[2026-10-30#^agent-agent-summary]]

![[2026-10-30#^ep-terra-bedrock]]

![[2026-10-30#^ep-bedrock-batch]]

![[2026-10-30#^sdlc-copilot-fusion]]

![[2026-10-30#^models-terra]]

![[2026-10-30#^radar-terra-bedrock]]

Source note: [[2026-10-30]]

## 2026-10-26

![[2026-10-26#^ep-agentcore-fallback]]

![[2026-10-26#^ep-databricks-smart-router]]

![[2026-10-26#^biz-openai-discounts]]

Source note: [[2026-10-26]]

## 2026-10-21

![[2026-10-21#^ep-litellm-spend]]

![[2026-10-21#^essay-siegel-proxy]]

![[2026-10-21#^models-minimax-deepseek-caching]]

![[2026-10-21#^sec-wiz-llmjacking]]

![[2026-10-21#^de-dbt-state-price]]

![[2026-10-21#^spotlight-laminar]]

Source note: [[2026-10-21]]

## 2026-10-17

![[2026-10-17#^ep-agentcore-memory-pricing]]

![[2026-10-17#^agent-decision-delegation]]

![[2026-10-17#^corr-litellm-1105]]

![[2026-10-17#^rn-litellm-1105-1]]

![[2026-10-17#^radar-decision-delegation]]

Source note: [[2026-10-17]]

## 2026-10-12

![[2026-10-12#^headline-claude-apps-gateway]]

![[2026-10-12#^sdlc-claude-apps-gateway]]

![[2026-10-12#^ep-cloudflare-gateway-cost]]

![[2026-10-12#^agent-context-tooling-measured]]

![[2026-10-12#^radar-cheap-routing]]

![[2026-10-12#^radar-economy-caution]]

![[2026-10-12#^radar-duckdb-agent-mode]]

![[2026-10-12#^prac-context-mode]]

Source note: [[2026-10-12]]

## 2026-10-09

![[2026-10-09#^sdlc-factory-mentlio]]

![[2026-10-09#^ep-cortex-gateway]]

![[2026-10-09#^ep-sol-ultrafast]]

![[2026-10-09#^ep-bedrock-cost-attribution]]

![[2026-10-09#^zaney-vegalabs-invoice]]

![[2026-10-09#^rn-aws-sonnet-cache]]

![[2026-10-09#^radar-dynamic-routing]]

![[2026-10-09#^radar-cortex-gateway]]

![[2026-10-09#^de-duckdb-agent-mode]]

Source note: [[2026-10-09]]

## 2026-10-08

![[2026-10-08#^haiku-55-cost]]

![[2026-10-08#^meta-ms-claude-cuts]]

![[2026-10-08#^output-compression]]

![[2026-10-08#^radar-haiku-55]]

![[2026-10-08#^bedrock-sonnet4-eol]]

Source note: [[2026-10-08]]

## 2026-10-05

![[2026-10-05#^willison-hard-caps]]

Source note: [[2026-10-05]]

## 2026-10-02

![[2026-10-02#^headline-sonnet-55-cost]]

![[2026-10-02#^aa-sonnet-55-cost]]

![[2026-10-02#^sonnet-55-read-revised]]

![[2026-10-02#^gemini-4-argon]]

![[2026-10-02#^gpt-61-sol]]

![[2026-10-02#^hydrafusion]]

![[2026-10-02#^jellyfish-trends]]

Source note: [[2026-10-02]]

## 2026-09-29

![[2026-09-29#^claude-sonnet-55]]

![[2026-09-29#^sonnet-55-bedrock]]

![[2026-09-29#^cache-safe-routing]]

![[2026-09-29#^databricks-gateway-session-usage]]

![[2026-09-29#^perplexity-photon]]

Source note: [[2026-09-29]]

## 2026-09-23

**Inference cost is falling roughly 47 percent per quarter, and that trend line matters more than any single release logged on this page.** Marginal Revolution's Alex Tabarrok, citing Epoch AI's cost analysis, reports that the price of hitting a fixed capability level (75 percent on GPQA Diamond) fell from about \$0.30 per question with OpenAI's o3 in January 2025 to about \$0.0004 with GPT-5.6 Luna in mid-2026, a roughly 725-fold drop in under 18 months, "an average of some 47 percent per quarter" sustained over three years. The framing worth carrying on this page specifically: falling inference cost cuts both ways on the open-weight-versus-frontier argument tracked here, since frontier labs get cheaper at any fixed capability level too, which is a reason to discount how permanent any single open-weight price advantage looks. ([Marginal Revolution](https://marginalrevolution.com/marginalrevolution/2026/09/the-price-of-intelligence-is-falling.html))

**Claude Opus 5.5 is the frontier-tier version of that same trend line, landing the same day.** Input drops to \$4/Mtok from \$5, output to \$20/Mtok from \$25, cache reads to \$0.20/Mtok from \$0.50, a 60 percent cut on caching specifically, which matters most for this page since prompt caching is already the largest single lever tracked here. Anthropic reports a 40 percent lower typical task cost and over 30 percent faster output versus Opus 5, at a 1M-token context. This is the first deliverable under Anthropic's own "pace the frontier" commitment, and the number attached to that commitment is a straight price cut rather than a capability claim. ([Anthropic](https://www.anthropic.com/news/claude-opus-5-5))

**Google's Gemini 3.8 Flash TTS and Flash-Lite TTS cut audio-modality pricing by roughly 55 percent, GA with no waitlist.** Audio output falls to \$9.00/1M tokens from \$20.00/1M tokens on the prior Flash TTS Preview. Voice cloning and voice design both ship GA, and 150-plus prebuilt and custom voices are available. This is the same pattern the frontier-labs section of this roundup has flagged as invisible to text-only trackers: a modality price cut that changes what a voice pipeline reaches for, landing on the same day as two other price cuts elsewhere in the stack. ([Google](https://ai.google.dev/gemini-api/docs/changelog))

Source note: [[2026-09-23]]

## 2026-09-22

**MiMo-V2.6-Pro is independently priced below the median while scoring far above the open-weight median, which collapses the price argument and the capability argument for reaching past open weights into one fact.** Artificial Analysis measured it at \$0.43 per million input tokens and \$0.87 per million output, against a \$0.45 and \$1.68 median for comparable models, a roughly-half discount on output specifically. It scored 46 on Artificial Analysis' Intelligence Index, against an 18 open-weight median, at 124.5 output tokens per second, ranked twelfth of 114 models on speed, with a 2.34-second time to first token and a 99 percent cache discount available. The structural point for a routing table: an open-weight model no longer trades capability for price against the paid median. It is cheaper than that median on output by roughly half and scores far above the open-weight median on intelligence, so reaching past open weights for either reason has stopped being a clean tradeoff.

**Xiaomi's own reported cost to produce it is post-training only, and more precise figures circulating in trade press are not sourced to the primary report.** The technical report states reinforcement-learning post-training cost "\$2.6M and \$0.9M" for Pro and Flash respectively. Read that narrowly: it covers RL post-training, not pretraining or total training cost, and Xiaomi has not published a total-cost figure to weigh it against.

**Grok 4.7 shipped Sep 21 at unchanged pricing, and the lack of a price move is itself the data point.** \$2 per million input tokens and \$6 per million output, identical to Grok 4.6, with a 2x-speed variant at 2x the output price (\$12 per million output) and no tier above 200K tokens. The commonly cited 500K context figure is not confirmed on xAI's own announcement page. A same-price, same-posture release changes nothing about a routing table today; it is a capability claim to evaluate later, not a routing decision to make now.

**The local-serving path is a cost floor rather than a price point, and only one of its three headline claims carries a number.** The measured result, a Qwen 3.6 35B-A3B model at 450 tokens per second at 1.5 bits per weight, roughly a tenth of half-precision memory, is a per-token cost of zero at the margin once the hardware exists. The same post's other two claims, a 125B model on a single 24GB GPU and a 550B model on a 128GB MacBook, carry no throughput numbers at all, so they are not yet a costed option, only an unmeasured one worth watching rather than routing around today.

Source note: [[2026-09-22]]

## 2026-09-21

**A paper showed that a hosted provider can inflate your token bill more than tenfold without degrading output quality, and that a single probe detects it.** Leilei Chen and seven co-authors set out the threat model for pay-per-token services where a dishonest provider lengthens outputs for billing gain. They identify five attacks operating at the query, prompt, representation and model levels of the provider-controlled pipeline, all working by sharply reducing end-of-sequence token probability, and measure output inflation at more than 10.2 times the clean baseline while task utility is retained. Detection is a lightweight single probe applying a controlled lengthening intervention, requiring no trusted reference model and no historical data, reporting an 85.1 percent average detection rate with false-positive rates below 2 percent across open-weight models. Applied to production services it flagged 7 of 15 real model APIs for suspicious behaviour; that is the authors' own classification, no providers are named, so read it as evidence the audit finds things rather than as a count of confirmed fraud. Submitted Sep 17, 2026.

This is the first item on this page that attacks the meter rather than the workload. Every intervention logged here so far assumes the token count is an honest measurement of work done, and the credibility test that governs this page (reduce calls, reduce output, or reduce re-sent context) presumes the same. If output length is partly a provider choice rather than a model property, the second clause of that test is not fully under the buyer's control, and a routing layer that optimises on reported token counts is optimising on a number the counterparty can move. The probe is cheap enough to sit in a router, which makes this actionable rather than theoretical. ([arXiv 2609.20370](https://arxiv.org/abs/2609.20370))

**StepFun's Step 5 Preview moved the frontier price floor, and the announcement says so in its title.** Released Sep 20, 2026: a 600B-total, 27B-active sparse mixture of experts with a 1M-token context window and native image input, at \$1.00 per million input tokens and \$2.70 per million output on `platform.stepfun.ai`, with an Artificial Analysis Intelligence Index score of 44 and open weights scheduled for Oct 15, 2026. "Advancing the Pareto Frontier" is a claim about cost per unit of intelligence rather than about top-line capability. Every figure except the pricing is vendor-reported. For routing purposes the combination that matters is the price and the 1M context together, because the dominant cost driver on this page is quadratic context accumulation across a long agent loop, and a long-context model at a third of frontier pricing changes the arithmetic on exactly that workload. The caveat until Oct 15 is that there is no version to pin and the only access is a Chinese-hosted API. ([MarkTechPost](https://www.marktechpost.com/2026/09/20/stepfun-launches-step-5-preview/))

**Snowflake's Cortex Agents Compact API is the managed form of the third credible intervention.** Preview on Sep 21, 2026. The `agent:compact` endpoint summarizes a conversation and returns a compact representation for subsequent `agent:run` calls, which reduces re-sent context and therefore passes this page's credibility test on the third clause. The caution is not economic but correctness: context-compaction summaries are untrusted input, a model can write fabricated constraints into its own summary, and a managed endpoint hides the summarisation prompt. Worth a test that plants a false constraint and checks whether it survives compaction, before the saving is banked. ([Snowflake release notes](https://docs.snowflake.com/en/release-notes/new-features))

Source note: [[2026-09-21]]

## 2026-09-18

**A Sep 16 paper makes a 35B mixture-of-experts model run from SSD at usable speed, and the mechanism is a routing predictor.** Edge0's contribution is a per-layer "prerouter," a small neural head that predicts the *next* layer's routing decisions one token ahead. That matters because naive SSD offload does not work on its own: layer N+1's experts must be chosen before layer N has produced output, so the storage reads cannot start early enough to hide behind compute. Predicting one token ahead lets the reads overlap with compute instead of stalling it. An unmerged recovery LoRA compensates for the quality loss from int4 quantization and from replacing the routing. Measured: 20.4 tok/s in 2.9 GiB of peak active memory on a Mac mini M4 Pro, against 3.9 tok/s and 18.2 GiB fully resident, staying within a few points of the fp16 teacher across five public benchmarks. Why it matters: the constraint on local inference has been memory capacity, and this reframes it as a prefetch scheduling problem, which applies to any expert-sparse model served from slower storage including server-side tiering. [arXiv:2609.18063](https://arxiv.org/abs/2609.18063) · [Edge0 on GitHub](https://github.com/Edge0-AI/edge0)

**PrismML released Ternary Bonsai 2 27B on Sep 17 under Apache 2.0.** It compresses Qwen3.8 27B to ternary weights (−1, 0, +1) with FP16 group-wise scaling, landing at 1.76 effective bits per weight and a 5.9GB total footprint, 9x smaller than full precision while retaining a claimed 98.2 percent of aggregate benchmark performance. The retention gap against full precision closed from 95 percent on the first Bonsai 27B to over 98 percent here in two months. Custom low-bit kernels run it on NVIDIA GPUs via CUDA and on Mac, iPhone and iPad via MLX. Why it matters: same ternary direction as the BITCOS compression paper from [[2026-09-17]], but shipped with open weights and working kernels, which makes it testable rather than interesting. [PrismML](https://prismml.com/news/bonsai-2-27b)

**Qwen3.8-Omni-Flash landed on Sep 18 and reset the floor for audio and video input.** Text, image, audio and video in a single request, 1M-token context window (991K input, 131K output, 262K reasoning), text-only output. Input \$0.15 per million tokens, output \$0.47 per million, cache hits \$0.016 per million. Qwen reports audio input costs down more than 98 percent per hour against its predecessor and audio-visual input down more than 93 percent per hour, plus a 19.5-point average agent gain and a rise from 63.4 to 67.8 on OmniVideoBench. All vendor-reported, with no independent results at publication. Weights are closed and self-hosting is not offered. Why it matters for routing: a whole class of multimodal triage step becomes economically ordinary, but there is no version you can pin against a change you did not ask for. [Qwen release writeup](https://www.marktechpost.com/2026/09/18/alibaba-qwen-releases-qwen3-8-omni-flash/)

Source note: [[2026-09-18]]

## 2026-09-17

**TypeSafe's Jev prices input at \$0.042 per million tokens and charges nothing for output, because it generates no text.** Output is a typed value from one of three primitives: Choice (pick a category), Score (a number on a scale), or Noul (a probability from 0 to 1), each returned with a calibrated confidence figure from a single parallel pass rather than token by token. Vendor-reported performance: 70ms to 500ms end to end, 40x to 200x faster and 40x to 400x cheaper than frontier models at equivalent intelligence, and 193.6x faster and 444.6x cheaper on TypeSafe's own workflow evaluation. Early access, text input only, and a 255-choice cardinality ceiling above which it falls back to two-stage scoring.

Against the general test this page uses, Jev reduces output rather than reducing bytes on one input channel, which is why it is worth taking seriously where terminal-output compression was not. The genuine secondary saving is that it removes the retry-and-parse wrapper a caller needs around a frontier model asked for structured output, because the model cannot emit a value outside the declared schema. That is also the claim most likely to be repeated wrongly. TypeSafe lists a 0 percent hallucination rate, and that is a statement about types, not facts: Jev cannot return a malformed answer and can still return a confidently wrong one. ([TypeSafe announcement](https://typesafe.ai/blog/introducing-system-one-models-and-jev), [System One docs](https://docs.typesafe.ai/concepts/system-one))

**A ternary-weight compression paper beat the apparent information-theoretic bound by measuring the weights instead of assuming them.** "Breaking the 1.58-bit Barrier for Ternary LLMs" introduces BITCOS, compressing ternary weights from 1.58 to 1.48 bits each. The 1.58 figure is log base 2 of 3, the entropy of three states under a uniform distribution, and the authors' observation is that the distribution is not uniform: across 29 ternary models, zeros account for up to 51.5 percent of all weights, so they design distribution-adaptive encoding layouts to match. Ternary weights make each multiply an add, a subtract, or a no-op, so inference gets cheap on ordinary processors, and memory bandwidth is usually the binding constraint anyway. This is the same axis as "Intelligence per Watt" from the previous cycle, which is still climbing at 159 points: cost per unit of capability measured in hardware terms rather than in vendor pricing. 128 points. ([arXiv 2609.16338](https://arxiv.org/abs/2609.16338), [HN](https://news.ycombinator.com/item?id=49732931))

**A free frontier-class endpoint appeared and burned 2 billion tokens in a day.** Union Alpha is an anonymous stealth model on OpenRouter as `stealth/union-alpha`, multimodal, 262,144-token context, up to 131,072 completion tokens, tool calling and structured output, priced at zero for both prompt and completion during a preview of about a week. No named lab, no parameter count, no architecture paper, no weights. Relevant here only as a distortion: for one week the marginal cost of a frontier-class coding call is zero, which is long enough to change how people evaluate and short enough that nothing built on it survives. ([OpenRouter listing](https://openrouter.ai/stealth/union-alpha))

Source note: [[2026-09-17]]

## 2026-09-16

**Google's Gemini 3.8 Live undercut GPT-Live-1 by roughly half.** Pricing is \$3/1M input and \$12/1M output tokens, which works out to about \$0.005 per minute of audio in and \$0.018 per minute out, against \$3-plus per hour for GPT-Live-1. Gemini 3.8 Live Extended Thinking takes first place on Artificial Analysis' Speech-to-Speech Quality Index at 82.6, with 68.6 percent on τ-Voice, 35.1 percent on Sierra's τ-Voice-banking, and 97.7 percent on Big Bench Audio. The banking number is the honest one: a first-place speech model still fails two thirds of a realistic domain task, so size expectations by that rather than the leaderboard position. ([MarkTechPost](https://www.marktechpost.com/2026/09/15/google-releases-gemini-3-8-live-and-3-8-live-extended-thinking-for-production-grade-voice-agents/))

**Snowflake shipped dynamic model routing as a managed feature of Cortex AI Gateway.** It routes each request on cost, latency, capability, and **data residency**, sending simple or repetitive work to efficient models and reasoning-heavy work to frontier ones, and re-adapting when model pricing changes without an application rebuild. Administrators still control which models and providers are available. Snowflake's internal testing claims agents building data pipelines with dynamic routing hit up to **3x greater token efficiency** than a frontier-only route, and engineering teams completed identical work at **25 percent greater token efficiency** on a mixed-model approach. Both vendor-reported. The reason to take the mechanism seriously despite discounting the multiplier is that it matches the independently-measured Spotify Portal result. Available in the gateway, CoCo, CoWork, and third-party agents using the gateway. Data residency as a routing input is the novel part; nothing else in this thread treats geography as a routing dimension. ([Techzine](https://www.techzine.eu/news/analytics/143712/snowflake-lets-cortex-ai-gateway-choose-models-itself/))

**"Intelligence per Watt" resurfaced at 103 points on Hacker News, and it is a November 2025 paper rather than a new one.** Stanford and Together AI propose intelligence per watt, meaning task accuracy per unit of power, as a single metric spanning capability and efficiency across model-accelerator pairs, measured over a million-plus queries, 20-plus local models, and consumer through data-centre accelerators. Local models answer 88.7 percent of single-turn chat and reasoning queries accurately, and local intelligence efficiency improved 5.3x from 2023 to 2025, decomposing into 3.1x from models and 1.7x from accelerators. It also covers hybrid routing, easy queries local and hard queries to cloud, which is the same shape as cheap-model routing with a power budget attached instead of a token budget. ([arXiv 2511.07885](https://arxiv.org/abs/2511.07885), [Stanford Scaling Intelligence](https://scalingintelligence.stanford.edu/blogs/ipw))

Source note: [[2026-09-16]]

## 2026-09-15

**mem0's State of AI Agent Memory 2026 makes a claim worth testing independently: harness configuration, not model choice, is the dominant performance lever.** The report covers 21 frameworks, 20 vector stores, and three hosting models, managed cloud, self-hosted open source, and local MCP. Useful as a map rather than a verdict, since the vendor publishing it sells memory infrastructure, so the comparative rankings are positioned. ([mem0](https://mem0.ai/blog/state-of-ai-agent-memory-2026))

**SemiAnalysis measured Vera Rubin NVL72 at 59.4M tokens/sec/MW against 28.5M for GB300 on DeepSeek V4 Pro**, roughly 2x rather than the 7x that got repeated in headlines. Read the methodology before quoting it. MediaTek launched the 2nm Dimensity 9600 Pro, which runs 30B-parameter models on-device with 51 percent faster prefill. ([SemiAnalysis](https://newsletter.semianalysis.com/p/vera-rubin-nvl72-agentic-inference))

Source note: [[2026-09-15]]

## 2026-09-14

**Cognition's SWE-2 is the strongest data point yet for the cheap-model-routing thesis, and it comes from a vendor with skin in the game rather than a benchmark shop.** Released Sep 10, post-trained from Moonshot's Kimi K3 (2.8T parameters), scoring 50.0 percent on FrontierCode 1.1 Main. Cognition claims parity with Fable 5.1 at **64 percent lower cost**, and roughly a quarter the cost of GPT-6 Astra. The mechanism is the part that matters: it is Cognition's first model with **selectable reasoning-effort levels** (medium, high, max), all trained in a single RL run, and medium effort cut average FrontierCode steps from **127 to 53** while costing 81 percent less than SWE-1.7. Fewer steps at lower cost with held accuracy is a different claim from "cheaper tokens." It is the model deciding how hard to try, which is the same proposer-delegator split showing up as a knob instead of an architecture. All figures are Cognition's own. ([MarkTechPost](https://www.marktechpost.com/2026/09/12/cognition-releases-swe-2-a-kimi-k3-post-trained-coding-model-that-matches-fable-5-1-on-frontiercode-at-64-lower-cost/))

**Anthropic cut Claude Code's weekly limits by 17 percent, announced as a permanent 25 percent increase.** Both numbers are true against different baselines. The temporary 50 percent boost that had run since May, extended four times, expired Sep 13. The new permanent limits sit 25 percent above the pre-promotion baseline, which Anthropic's own follow-up post concedes is "a 17 percent reduction" against what was available the day before. Directly relevant if you have been sizing agent workloads against the boosted ceiling. ([BleepingComputer](https://www.bleepingcomputer.com/news/artificial-intelligence/anthropic-is-cutting-claude-codes-current-weekly-limits-by-17-percent/))

**Cursor Projects is a second data point for the coordinator-plus-subagents bet.** A single coordinator agent plans extended work such as migrations or multi-week maintenance and delegates tasks to cloud subagents while holding shared context across the whole span. The practical constraint is the cost shape: parallel subagents multiply token cost roughly linearly, so five subagents use about five times one agent's usage, making it suited to long-lived work with disciplined PR review rather than quick fixes. Cursor's own framing, "the model is a commodity, the workflow is the moat," is the tell that persistent-context orchestration rather than model choice is where coding-agent vendors now compete. ([eesel.ai](https://www.eesel.ai/blog/cursor-projects-review))

Source note: [[2026-09-14]]

## 2026-09-11

**Correction: the RTK token-savings claim does not hold up under independent benchmarking, and the 09-10 note flagged it too favourably.** Quesma ran RTK on Terminal-Bench 2.1 across 1,740 attempts, five runs each with and without RTK, on 85 Fable tasks and 89 DeepSeek tasks, measuring actual token spend rather than terminal-output reduction, with task-level weighting so expensive outliers could not skew the result. Findings: Claude Code on Fable 5.0 came out **1 percent more expensive** per task on average, OpenCode on DeepSeek **17 percent more expensive**, and pass rates were 1 to 2 percent *lower* with RTK enabled. The mechanism matters more than the numbers. Terminal output is only about 7 percent of context in modern models, which already compress their own output; the extra agent turns RTK's filtering induces eat whatever compression saves; and RTK's self-reported "rtk gain" metric measures output reduction, not cost. Their conclusion is flat: "RTK does not make AI coding cheaper." ([Quesma](https://quesma.com/blog/does-rtk-make-ai-coding-cheaper/))

**The useful generalisation: terminal-output compression and cheap-model routing are different bets and should stop being lumped together.** Spotify's Portal result came from routing low-stakes calls to a cheaper model, which changes the price of the tokens. RTK-style tools shrink one input channel that turns out to be about 7 percent of context, and pay for it in extra turns. The first mechanism has a plausible theory of savings; the second does not, and now has evidence against it.

**What actually drives token cost.** The dominant cost driver in agentic workloads is **quadratic context accumulation**, not the size of any individual input. In a naive agent loop the entire message history is re-serialised and re-injected at every step, so while history grows linearly with iterations, billed input tokens grow quadratically. The published rule of thumb: a 10-step loop costs roughly 23x a single pass rather than 10x, and a 20-step loop about 85x. Four things actually move the number. **Call volume beats per-token price**, since per-token rates have fallen steadily but agentic products now make dozens to hundreds of calls per task. **Output costs 4 to 6x input** across every major provider, which makes verbose generation far more expensive than verbose input. **Idle context** is the silent tax: step one's planning output is still sitting in the window at step ten whether or not it is relevant, and without explicit pruning policies, rejected approaches, superseded plans, and stale tool output ride along for the whole workflow. **Redundant retrieval** compounds it, since agents without memory management re-read documents they have already loaded. Against that, the interventions rank clearly: prompt caching is the largest single lever, with cache reads roughly 90 percent below uncached input, which is why Fable 5.1 dropping cache reads to \$0.25 mattered more than it looked. ([Augment Code](https://www.augmentcode.com/guides/ai-agent-loop-token-cost-context-constraints), [prompt caching evaluation](https://arxiv.org/pdf/2601.06007))

**An operational writeup on OpenRouter hit 290 points, from the author of Olly, an assistant that has run 18M-plus messages partly through it.** The core finding is that identical model weights perform materially differently by host: DeepSeek V4 Flash ranged from 90 percent down to 75 percent on knowledge benchmarks and 81 percent down to 58 percent on tool-calling depending on which provider served it. The failure modes are mostly silent, which is the real hazard: providers dropping images while returning 200 OK, ignoring `reasoning.effort` entirely, leaving raw tool-call markup unparsed, and returning null content with null reasoning and missing usage data as an apparent success. Quantization labels turn out not to predict quality reliably in either direction. His recommendations: check benchmark boards before picking providers, test from production infrastructure rather than a dev machine since IP-based rate limiting makes them behave differently, handle these failures client-side, and never pin a single provider. ([mmoustafa.com](https://mmoustafa.com/blog/so-you-want-to-use-openrouter/))

**OpenAI shipped GPT-Live-1 in the API**, a full-duplex voice model that listens and speaks simultaneously and explicitly delegates deeper reasoning and actions to whatever models and tools you pair it with. Pricing is \$0.05 per minute for the voice layer, billed per second, with backend model and tool usage billed separately, so the headline rate is a floor rather than a total. The architectural choice is the interesting part: rather than one model doing conversation and reasoning, the voice layer is deliberately thin and stateless about the hard work. Same proposer-delegator split showing up as a product boundary.

Source note: [[2026-09-11]]

## 2026-09-10

**A context-efficiency tooling cluster appeared on GitHub trending.** `mksglu/context-mode` (+379 stars) cuts tool output by about 98 percent via MCP, `rtk-ai/rtk` (+192) is a CLI proxy claiming 60 to 90 percent token reduction, `experientiallabs/experiential` (+686) is a multi-model gateway that routes on traffic analysis, and the day's breakout `ayghri/i-have-adhd` (+4,650) exists purely to stop coding agents burying the answer in verbose output. All self-reported numbers. The RTK entry in this cluster was benchmarked the following day and came back negative, which is the reason this whole thread now runs on the calls-output-context test rather than on reduction claims. ([GitHub trending digest](https://startupcorners.com/digest/devtools-digest-2026-09-10))

**DeepSeek retired V4-Pro outright**, rerouting all V4-Pro requests to V4.1-Flash at Flash rates from Sep 14. A lab deprecating its own flagship because the cheap tier beat it is the strongest possible version of the price-per-capability claim.

Source note: [[2026-09-10]]

## 2026-09-08

**Spotify's Portal team published how they cut their own Claude Code token usage by 90 percent**, at 274 points on Hacker News. A Claude Code plugin called "shunt" routes routine reads and predictable code generation to Gemini 2.5 Flash running in two declarative Backstage/Portal modes, bulk-reader and code-writer, enforcing a hard 30-second delegation timeout and explicitly keeping debugging, architecture, and mission-critical reasoning on the frontier model. No new infrastructure, no platform team, just cheap-model routing for the low-stakes 90 percent of calls. Both modes are public via AiKA. A broader search for other cheap-model-routing writeups turned up only generic undated explainer content, so this stands alone rather than being part of a cluster. It is the independently-grounded anchor the whole routing thesis rests on. ([Spotify Engineering](https://engineering.atspotify.com/2026/9/portal-by-spotify-cut-my-claude-code-token-usage-by-90))

Source note: [[2026-09-08]]

## On the radar

- `🟢 ADOPT` **Cheap-model routing (Spotify Portal)**. (was [[2026-10-12]]) [[2026-11-16]]
- `🟢 ADOPT` `⚠️` **dbt State**. (was [[2026-10-21]]) [[2026-11-23]]
- `🔵 TRIAL` `⚠️` **Snowflake Cortex AI Gateway**. (was [[2026-11-06]]) [[2026-11-23]]
- `🔵 TRIAL` **DeepSeek V4.1 Flash**. (was [[2026-10-12]]) [[2026-11-16]]
- `🔵 TRIAL` `⚠️` **Claude Haiku 5.5 as the subagent and compaction tier**. (was [[2026-10-08]]) [[2026-11-16]]
- `🟡 ASSESS` `⚠️` **Claude Fable 5.2 on Bedrock**. (was [[2026-11-16]]) [[2026-12-02]]
- `🟡 ASSESS` `⚠️` **TypeSafe Jev and the System One decision-model class**. (was [[2026-10-17]]) [[2026-11-16]]
- `◻️ WATCH` **Amazon Bedrock Gateway (gated preview)**. [[2026-12-02]]
- `◻️ WATCH` **Zipher (paid)**. [[2026-12-02]]
- `⚫ DROPPED` **GPT-6.1 Terra on Bedrock**. [[2026-10-30]], removed [[2026-12-02]]
- `⚫ DROPPED` **Fitted-threshold delegation to a decision model inside an agent loop (Strands DecisionModel, JevAgentHarness)**. [[2026-10-17]], removed [[2026-11-23]]
- `⚫ DROPPED` **Laminar flow-1 trace-error detection**. [[2026-10-21]], removed [[2026-11-23]]
- `⚫ DROPPED` **Snowflake dynamic model routing**. [[2026-09-16]], removed [[2026-11-16]]
- `⚫ DROPPED` **Claude apps gateway spend caps**. [[2026-10-12]], removed [[2026-11-16]]
- `⚫ DROPPED` **Agent-aware CLI output (DuckDB agent mode)**. [[2026-10-12]], removed [[2026-11-16]]
- `⚫ DROPPED` **Optimising context for economy alone**. [[2026-09-11]], removed [[2026-11-16]]
- `⚫ DROPPED` **StepFun Step 5 Preview**. [[2026-09-21]], removed [[2026-10-26]]
- `⚫ DROPPED` **MiMo-V2.6-Pro and MiMo-V2.6-Flash**. [[2026-09-22]], removed [[2026-10-26]]
- `⚫ DROPPED` **1.5-bit quantised local inference (dlab inference framework)**. [[2026-09-22]], removed [[2026-10-26]]
- `⚫ DROPPED` **Qwen3.8-Omni-Flash**. [[2026-09-18]], removed [[2026-10-21]]
- `⚫ DROPPED` **One-token-ahead prerouter expert prefetch (Edge0)**. [[2026-09-18]], removed [[2026-10-21]]
- `⚫ DROPPED` **Ternary weights with FP16 group-wise scaling (Bonsai 2 27B)**. [[2026-09-18]], removed [[2026-10-21]]
- `⚫ DROPPED` **Cognition SWE-2 selectable reasoning effort**. [[2026-09-14]], removed [[2026-10-17]]
- `⚫ DROPPED` **Gemini 3.8 Live Extended Thinking**. [[2026-09-16]], removed [[2026-10-17]]
- `⚫ DROPPED` **Terminal-output compression (RTK et al.)**. [[2026-09-11]]

## Related

[[Topics/Agent Memory and Context Engineering|Agent Memory and Context Engineering]] · [[Topics/Data Platform and Ingestion|Data Platform and Ingestion]] · [[Topics/Cognition|Cognition]] · [[Topics/DeepSeek|DeepSeek]] · [[Topics/Sovereign AI Compute|Sovereign AI Compute]] · [[Topics/Open Weights and Licensing|Open Weights and Licensing]] · [[Topics/Jev and Decision Models|Jev and Decision Models]] · [[Topics/Frontier Lab Economics|Frontier Lab Economics]]
