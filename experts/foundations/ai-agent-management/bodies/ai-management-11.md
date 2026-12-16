# Model routing, economics and measurable productivity

Section identifier: `ai-management-11`. Independent module: `urn:seedbed-ai:rkms:ai-agent-management:ai-management-11` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-management` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Optimize accepted outcomes including human work and risk.

**Scope and applicability:** Routing, total cost, productivity evidence and economic decisions.

**Conceptual prerequisites:** `ai-management-01`, `ai-management-08`

**Supplementary cross-references:** `business-management-strategy`, `ai-agent-internals`, `ai-management-03`. These references do not grant authority, cause retrieval or impose required dependencies.

*Routing* selects a model or execution path for a request; *escalation* moves a case to a more capable or differently authorized path when a defined condition is met. Routing by capability and routing by permission are distinct. A cheaper model should never receive data or tools it is not permitted to use, and a stronger model does not inherit authority to perform a blocked action.

RouteLLM demonstrates learned strong/weak-model routing on response-quality benchmarks. Its Arena-only routers performed poorly on some out-of-distribution academic tasks; targeted data augmentation improved results. This supports testing routing as an economic technique, not assuming a trained router transfers to whole agent trajectories, new model pools or a customer's specialized tasks. Model prices, tool abilities and failure profiles are time-sensitive. [B-C11] [B-S10]

**Original synthesis — optimize accepted outcomes under constraints.** A useful bookkeeping model is:

`net value = value of accepted outcomes − model/tool cost − human preparation/review/rework − integration/maintenance − expected failure and delay costs`.

This is a decision aid, not a measured law. Some harms are unacceptable constraints rather than costs to average away. A charity, cooperative or stable small business may value continuity, autonomy or service quality over growth. If value cannot responsibly be monetized, compare those outcomes explicitly alongside expenditure. Do not count generated words, agent count or total tool calls as productivity. [B-C36]

A routing policy can start with transparent task classes: a low-cost extractor for constrained fields; deterministic validation; a stronger model for ambiguity; human escalation for reserved decisions. Evaluate errors of the router itself. Sending a hard case down a weak path may cost more rework than always using the stronger path. Blind “cheap first, strong second” cascades pay for both calls on difficult cases and may let the first answer anchor later judgment. Conversely, always using the most expensive model may waste resources on verified simple transformations. Test complete trajectories, including context construction and tool latency.

**Evidence that resists a universal productivity story.** The final QJE *Generative AI at Work* study reports 15% more issues resolved per hour on average among 5,172 support workers, with heterogeneous effects. It studies assistance to people in a particular workplace, not unsupervised agent replacement. METR's early-2025 randomized trial found 16 experienced open-source developers took 19% longer on 246 familiar-repository tasks when AI use was allowed. These studies examine different workers, tasks and systems; their estimates should not be averaged into a general AI uplift. [B-C12] [B-C05] [B-S11] [B-S04]

METR's February 2026 update explicitly warns that later recruitment/task-selection changes and concurrent-agent time measurement make its new productivity signal unreliable. Do not treat either the earlier slowdown as permanent or the later raw estimates as a clean proof of current speedup. Local measurement should include which work was selected into a pilot and what was left out. [B-C06] [B-S05]

For parallel agents, distinguish wall-clock latency from total effort and compute. Two workers may finish faster while doubling review burden; an asynchronous queue may improve throughput while worsening tail latency. Measure arrival rate, accepted completions, work in progress, resource saturation and reviewer backlog. Coordination cost includes duplicated search, messages, conflicting artifacts and reconciliation. An additional worker is useful when its marginal contribution to the desired outcome exceeds those costs within the customer's constraints, not because another agent is available.

**Worked fictional calculation.** Suppose an organization estimates that a recurring report costs four human hours to prepare and review. An agent-assisted pilot uses one hour of preparation, one hour of review and thirty minutes of correction plus service expenditure. These are explicit example assumptions, not research results. The comparison must also include report quality, failures that escaped review, recurring harness maintenance and whether saved time can be used productively. A single impressive report is insufficient to estimate those quantities.

**Selection and stopping guidance.** Track cost per accepted outcome with the same denominator across alternatives; record retries and rejected outputs. Use a budget per task and a stop condition when repeated attempts no longer add verified information. Cache only when privacy, freshness and input identity permit it. Precompute stable knowledge where useful, but do not reuse a stale authorization decision as if it were cached content. Related knowledge: **business-management-strategy** for unit economics, opportunity cost and capital allocation; **ai-agent-internals** for model variability and latency.

## Evidence and provenance for this section

Traceable claim anchors: `B-C05`, `B-C06`, `B-C11`, `B-C12`, `B-C36`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[B-S04] Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity** — Joel Becker, Nate Rush, Beth Barnes, David Rein / METR. 2025-07-10; accessed 2026-10-26. [Source](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/). Evidence: limited-empirical; verified passage: Methodology; Core Result; claims not supported table. Limits: 16 experienced developers, 246 tasks in familiar mature projects, early-2025 tools, not representative of all coding or later systems.
- **[B-S05] We are Changing our Developer Productivity Experiment Design** — Joel Becker, Nate Rush, Tom Cunningham, David Rein, Khalid Mahamud / METR. 2026-02-24; accessed 2026-10-26. [Source](https://metr.org/blog/2026-02-24-uplift-update/). Evidence: limited-empirical; verified passage: Opening summary; Wider adoption of AI has made it more difficult to measure task-level productivity. Limits: Later productivity estimates have recruitment/task-selection bias and concurrent-agent time measurement problems; direction and magnitude not reliably established.
- **[B-S09] AI Agents That Matter** — Sayash Kapoor, Benedikt Stroebl, Zachary S. Siegel, Nitya Nadgir, Arvind Narayanan. 2024-07-01; accessed 2026-10-26. [Source](https://arxiv.org/html/2407.01502v1). Evidence: limited-empirical; verified passage: Sections 2, 5, 6; cost-controlled evaluation, holdouts, environment-dependent reproducibility. Limits: Analysis of selected benchmarks and agents; recommendations do not establish that one evaluation protocol fits every application.
- **[B-S10] RouteLLM: Learning to Route LLMs with Preference Data, v4** — Isaac Ong et al.. 2025-02-23; accessed 2026-10-26. [Source](https://arxiv.org/html/2406.18665v4). Evidence: limited-empirical; verified passage: Sections 5.1–5.5; MMLU, MT Bench, GSM8K; Tables 1–3. Limits: Routing response-quality benchmarks is not routing complete agent trajectories or authorization; model pool, prices and distribution may change.
- **[B-S11] Generative AI at Work** — Erik Brynjolfsson, Danielle Li, Lindsey Raymond. 2025-02-04; accessed 2026-10-26. [Source](https://academic.oup.com/qje/article/140/2/889/7990658). Evidence: limited-empirical; verified passage: Abstract and Introduction, final QJE 140(2):889–942, DOI 10.1093/qje/qjae044. Limits: Staggered workplace rollout in a particular customer-support setting; human assistance, not unsupervised agents; heterogeneous effects.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.
