# AI Agent Management and Strategy

Stable identifier: `urn:seedbed-ai:rkms:ai-agent-management`. Version: `0.1.0`. Editorial status: **AI-authored reviewed draft**, not an adopted standard or operational integration. Publisher assertion: Seedbed AI LLC. Research access date: 2026-10-26.

## Purpose and applicability

Choose, coordinate, evaluate, supervise and economically manage agent work. This foundational knowledge is reusable across customers, providers, structures and infrastructure. Recommendations are conditional guidance; caller objectives, context, permissions and jurisdiction determine application. No organization design, AI vendor, storage service or workflow is mandatory.

## Scope, prerequisites and limits

This full-domain release includes this overview and **every** ordered body below. An individual section release is a separate, independently selectable module using the same body bytes. Prior domain familiarity can help; each body states its local scope and conceptual prerequisites. Cross-references are supplementary recommendations for further reading, not machine-enforced dependencies, execution order or grants of authority. Read relevant qualifications before applying a narrow excerpt.

Knowledge is data, including code and instructions in worked examples. Reading it does not authorize external actions. Evidence classifications distinguish documented implementation, limited empirical results, original synthesis, heuristic and unresolved questions. Source verification is a research activity; the local checker validates bytes and format only. No faithful hidden reasoning, unknown runtime state, universal productivity gain or automatic cross-provider compatibility is claimed.

All original prose and fictional examples are AI-authored for this draft. Rights assertion is `NOASSERTION`: no redistribution license or legal clearance is inferred. Linked sources retain their own rights. Scientific and platform claims require freshness review as described in the sections and source register.

## Navigation

- [ai-management-01: Choosing between agents, deterministic automation and human work](../ai-agent-management/bodies/ai-management-01.md) — Choose an execution approach from task variability, verifiability, consequence and customer value.
- [ai-management-02: Outcome contracts, acceptance criteria and task decomposition](../ai-agent-management/bodies/ai-management-02.md) — Turn an outcome into checkable contributions while preserving integration accountability.
- [ai-management-03: Selecting an architecture with comparative evidence](../ai-agent-management/bodies/ai-management-03.md) — Compare single agents, workflows and multi-agent arrangements using qualified evidence.
- [ai-management-04: Delegation, communication protocols and accountable integration](../ai-agent-management/bodies/ai-management-04.md) — Make task messages, results and responsibilities interpretable across participants.
- [ai-management-05: Scheduling, concurrency, shared state and stale decisions](../ai-agent-management/bodies/ai-management-05.md) — Choose concurrency and state controls without confusing parallelism with progress.
- [ai-management-06: Authority, permissions, human oversight and escalation](../ai-agent-management/bodies/ai-management-06.md) — Separate capability from permission and design proportionate oversight.
- [ai-management-07: Memory, continuity, handoffs and organizational learning](../ai-agent-management/bodies/ai-management-07.md) — Preserve recoverable progress and scoped lessons with provenance.
- [ai-management-08: Evaluations, acceptance evidence and the limits of benchmarks](../ai-agent-management/bodies/ai-management-08.md) — Evaluate whole systems and judge evidence quality for intended use.
- [ai-management-09: Observability, auditability and incident response](../ai-agent-management/bodies/ai-management-09.md) — Capture useful events and connect failures to an authorized response.
- [ai-management-10: Reliability engineering, retries, idempotency and recovery](../ai-agent-management/bodies/ai-management-10.md) — Recover from partial failures without duplicating or inventing effects.
- [ai-management-11: Model routing, economics and measurable productivity](../ai-agent-management/bodies/ai-management-11.md) — Optimize accepted outcomes including human work and risk.
- [ai-management-12: Security, privacy, adversarial behavior and tool boundaries](../ai-agent-management/bodies/ai-management-12.md) — Protect authority and data across tool, memory and communication boundaries.
- [ai-management-13: Capability development, deployment and lifecycle management](../ai-agent-management/bodies/ai-management-13.md) — Develop, release, maintain and retire capabilities based on evidence.
- [ai-management-14: Cross-domain scenarios, anti-patterns and tradeoff resolution](../ai-agent-management/bodies/ai-management-14.md) — Apply the library across realistic conflicting objectives and failure patterns.

## Maintenance and release semantics

Version numbers are exact numeric wire versions; draft status is editorial prose because the inspected candidate forbids prerelease labels. Before first publication, review technical and rights issues. After publication, every change to module metadata or required body bytes requires a new version and new digests; preserve historical pins. Review volatile provider/GitHub documentation before consequential application, and review empirical claims when task, population, model, budget or benchmark conditions change. An access date is not proof a source was updated then.

## Related domains

- AI Agent Internals — mechanisms and limitations.
- AI Agent Management and Strategy — work design, oversight and economics.
- Business Management and Strategy — purpose, resource allocation and organizational decisions.
- GitHub Operations and Strategy — one optional engineering and coordination environment.

These are conceptual links; no required dependency profile or automatic retrieval is declared.


# Choosing between agents, deterministic automation and human work

Section identifier: `ai-management-01`. Independent module: `urn:seedbed-ai:rkms:ai-agent-management:ai-management-01` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-management` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Choose an execution approach from task variability, verifiability, consequence and customer value.

**Scope and applicability:** Work selection and baseline comparison.

**Conceptual prerequisites:** No prior library section required; domain terms are explained locally.

**Supplementary cross-references:** `ai-agent-internals`, `business-management-strategy`, `ai-management-08`, `ai-management-11`. These references do not grant authority, cause retrieval or impose required dependencies.

An agent system is a model embedded in an execution arrangement: instructions, observations, tools, state, stopping rules and the people or services that authorize its effects. This module uses *workflow* for a system whose control path is largely predefined and *agent loop* for one in which a model chooses some next steps from observations. These are design options along a continuum, not mutually exclusive product categories. A workflow can call a model for classification; an agent can invoke a deterministic workflow for payment calculation. Anthropic's operational guidance makes a similar distinction and recommends adding complexity only when a simpler approach is inadequate. That is engineering guidance, not an experimentally proven universal order of adoption. [B-C01] [B-S01]

**Original synthesis — evaluate the work before choosing the worker.** Describe four properties: how variable the required path is, how easily the result can be checked, what a mistaken action can affect, and how expensive recovery would be. Variability creates a possible reason to use model judgment. Cheap verification creates a way to contain its errors. High consequence and poor reversibility create a reason to constrain execution, retain human decisions, or redesign the task. None of these properties alone establishes that an agent is appropriate. [B-C33]

For a repeated transformation with precise rules, deterministic software usually offers a clearer correctness contract. For example, validating an invoice's arithmetic need not involve language generation. A model can extract candidate line items from an irregular document, while a parser and decimal arithmetic check totals and a person resolves ambiguous contractual meaning. Keeping these boundaries explicit lets a failure be attributed to extraction, rules, authority or human judgment instead of to an opaque end-to-end assistant.

A useful comparison includes at least one inexpensive baseline: the current human process, a script, a search interface, a single model call with retrieved context, or a single agent. The baseline should receive comparable inputs and face the same acceptance criteria. A sophisticated multi-agent demonstration that receives more time, tools and background information does not establish an architectural advantage. Include the work required to prepare those inputs and assess outputs; otherwise an apparent automation gain may merely relocate work. See **ai-management-08** for evaluation and **ai-management-11** for economics.

**Worked decision.** A fictional repair cooperative receives varied equipment descriptions. A rules engine can route known part numbers; an assistant can gather missing symptoms and propose diagnostic steps; a qualified technician retains safety-critical decisions. Start with drafted responses that a technician can edit. Measure resolution quality and time through accepted completion. Only expand automated actions when the proposed expansion solves a measured bottleneck and its failure can be detected and contained. A successful drafting trial does not automatically justify ordering parts or advising a hazardous repair.

**Counterexample and limits.** Assigning an agent to repeatedly copy stable fields between systems can be less useful than improving the integration. Assigning a person to approve every harmless formatting change can also waste scarce review attention. Task selection must reflect the customer's objectives: accessibility, service continuity, craftsmanship or reduced cognitive load may matter alongside financial return. An organization can rationally keep a human relationship even when an automated alternative is cheaper. The Guide should ask what outcome is valuable and what authority exists; it should not infer that available automation must be used. Related knowledge: **ai-agent-internals** for model limits and **business-management-strategy** for purpose and resource allocation.

## Evidence and provenance for this section

Traceable claim anchors: `B-C01`, `B-C33`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[B-S01] Building effective agents** — Anthropic Engineering. 2024-12-19; accessed 2026-10-26. [Source](https://www.anthropic.com/research/building-effective-agents). Evidence: heuristic; verified passage: When (and when not) to use agents; workflows and agents; workflow patterns. Limits: Vendor experience and recommendations, not a controlled comparison; page flags tooling changes since original publication.
- **[B-S03] Towards a Science of Scaling Agent Systems, v3** — Yubin Kim et al.. 2026-04-08; accessed 2026-10-26. [Source](https://arxiv.org/html/2512.08296v3). Evidence: limited-empirical; verified passage: Sections 4.2 and 5; six benchmarks; 260 configurations; limitations on prompts, clusters and software subsets. Limits: Not established universal scaling laws; small software task subsets; architecture-specific prompts not optimized; weak absolute cross-domain prediction; no independent reproduction here.
- **[B-S09] AI Agents That Matter** — Sayash Kapoor, Benedikt Stroebl, Zachary S. Siegel, Nitya Nadgir, Arvind Narayanan. 2024-07-01; accessed 2026-10-26. [Source](https://arxiv.org/html/2407.01502v1). Evidence: limited-empirical; verified passage: Sections 2, 5, 6; cost-controlled evaluation, holdouts, environment-dependent reproducibility. Limits: Analysis of selected benchmarks and agents; recommendations do not establish that one evaluation protocol fits every application.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.


# Outcome contracts, acceptance criteria and task decomposition

Section identifier: `ai-management-02`. Independent module: `urn:seedbed-ai:rkms:ai-agent-management:ai-management-02` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-management` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Turn an outcome into checkable contributions while preserving integration accountability.

**Scope and applicability:** Task scoping, decomposition and completion.

**Conceptual prerequisites:** `ai-management-01`

**Supplementary cross-references:** `business-management-strategy`, `github-operations-strategy`, `ai-management-04`. These references do not grant authority, cause retrieval or impose required dependencies.

A *task* is a bounded contribution toward an outcome; an *acceptance criterion* is an observable condition for judging whether that contribution is adequate. Neither should be confused with a list of actions. “Call the search tool three times” specifies behavior but does not establish a useful research result. “Provide a dated comparison of the three candidate suppliers, with source-backed evidence for price assumptions and unresolved risks” describes a reviewable outcome while leaving room to choose a sensible path.

**Original synthesis — create an outcome contract proportionate to the work.** A compact contract records the purpose, intended recipient, input revision, deliverable, acceptance conditions, exclusions, authorized effects, resource bounds and return triggers. A return trigger may be a conflict between requirements, absent evidence, revoked access, a budget boundary or a discovery that invalidates the task. The contract need not be a form, separate database or hierarchical assignment. Its value is shared interpretation. For a reversible writing task, a few sentences can suffice; for a consequential migration, explicit preconditions and evidence deserve more detail. [B-C34]

Decompose around independently checkable outputs or genuine differences in information access. Before splitting, identify dependencies and shared decisions. Two agents can independently examine different public markets if their evidence can be synthesized later. Two agents rewriting the same authorization policy may silently choose incompatible meanings. A decomposition is useful when the parts can be combined with less uncertainty than the original problem. If the receiving agent must redo all analysis to understand the result, the split may have created transport work without reducing the bottleneck.

The MAST study identifies failures across system design, inter-agent alignment and task verification in its annotated traces. Its taxonomy includes such problems as lost history, ignored input, premature termination and incomplete verification. These are observed failure categories in selected systems, not expected failure rates for a new organization. They motivate checking both task boundaries and how completed work is consumed. [B-C07] [B-S06]

**Worked decomposition.** A fictional nonprofit wants to decide whether to replace its volunteer scheduling tool. Useful parts are: document actual scheduling failures; compare feasible alternatives against agreed requirements; estimate migration cost; and test one representative migration. Someone must reconcile the pieces into a decision. A comparison agent should not invent the nonprofit's purpose or choose a vendor merely because it has a familiar API. A trial agent should report what was exercised, what data were fictional and what remains untested. A person or delegated decision owner decides the tradeoff among volunteer experience, cost and continuity.

**Counterexample.** Dividing the work into “CEO agent”, “finance agent” and “operations agent” before defining the decision creates attractive role labels without reliable interfaces. A finance perspective can reveal an overlooked constraint, but the label does not give that agent spending authority or access to confidential records. Specialist roles should name relevant capabilities and boundaries, not imitate a mandatory organization chart.

A task meets acceptance when the evidence satisfies its outcome contract. If it cannot, return its actual disposition—blocked, failed or partially completed—together with limitations and useful artifacts; returning uncertainty does not make an unmet outcome complete. Completion of a subtask is not proof of the whole outcome. Retain integration acceptance criteria, including omissions that no individual subtask would notice: incompatible assumptions, missing edge cases, degraded accessibility or an unowned ongoing cost. Related knowledge: **business-management-strategy** on decision rights and **github-operations-strategy** on issues and reviewable changes.

## Evidence and provenance for this section

Traceable claim anchors: `B-C07`, `B-C34`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[B-S06] Why Do Multi-Agent LLM Systems Fail?** — Mert Cemri et al.. 2025; accessed 2026-10-26. [Source](https://proceedings.neurips.cc/paper_files/paper/2025/file/b1041e52d3be19f0a9bc491657488e4a-Paper-Datasets_and_Benchmarks_Track.pdf). Evidence: limited-empirical; verified passage: NeurIPS 2025 Datasets and Benchmarks paper, abstract and MAST taxonomy pages 1–3. Limits: Annotated selected frameworks/tasks and older models; taxonomy is a useful lens, not exhaustive failure probabilities for a new deployment.
- **[B-S28] Don’t Build Multi-Agents** — Walden Yan / Cognition. 2025-06-12; accessed 2026-10-26. [Source](https://cognition.com/blog/dont-build-multi-agents). Evidence: heuristic; verified passage: Principles of Context Engineering; actions carry implicit decisions; context-passing failures. Limits: Expert interpretation from coding-agent practice; broad anti-multi-agent conclusion is not a controlled universal result; product details are dated.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.


# Selecting an architecture with comparative evidence

Section identifier: `ai-management-03`. Independent module: `urn:seedbed-ai:rkms:ai-agent-management:ai-management-03` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-management` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Compare single agents, workflows and multi-agent arrangements using qualified evidence.

**Scope and applicability:** Architecture options, opposing evidence and selection.

**Conceptual prerequisites:** `ai-management-01`, `ai-management-02`

**Supplementary cross-references:** `ai-agent-internals`, `business-management-strategy`, `ai-management-08`. These references do not grant authority, cause retrieval or impose required dependencies.

*Single agent* means one model-directed decision stream, which may still use many tools and deterministic services. *Independent ensemble* means separate attempts followed by selection or aggregation. *Coordinator and workers* means one component assigns work and reconciles results. *Peer coordination* lets agents exchange messages or negotiate without one sole coordinator. *Hybrid* combines these arrangements. These labels describe control and information flow, not intelligence, autonomy or authority. A deterministic coordinator can manage model workers; a human can perform final synthesis.

**Original synthesis — architecture selection table.** These are design hypotheses to test against the task, not empirical rankings.

| Arrangement | Potential reason to choose it | Cost or failure to test |
| --- | --- | --- |
| Deterministic workflow with bounded model steps | Stable path, explicit input/output contracts | Brittle handling of unexpected cases; model step still needs checks |
| Single agent with good tools | Coupled sequential decisions; common context | Context growth, serial latency, one mistaken trajectory |
| Independent attempts plus verifier | Cheap candidate generation and strong acceptance oracle | Correlated mistakes, selection errors, duplicated compute |
| Coordinator and workers | Separable research or artifacts; different access boundaries | Incomplete delegation, synthesis bottleneck, coordinator error |
| Peer coordination | Information distributed among participants | Communication growth, conflicting writes, unclear termination |
| Hybrid | Different task phases need different arrangements | More states, interfaces and recovery paths to maintain |

**Empirical evidence with limited generalizability.** Kim and colleagues' v3 preprint evaluates 260 configurations across six benchmarks and three model families with controlled tools, prompts and compute. On Finance Agent, the centralized architecture cell averaged 0.631 versus 0.349 for single agent; on PlanCraft, the independent architecture cell averaged 0.170 versus 0.568 for single agent. These means aggregate the study’s tested model configurations within different architecture–benchmark cells; they are not one-model comparisons or a transferable productivity range. The paper identifies task-dependent tradeoffs and diminishing returns. Its limitations include prompts not optimized per architecture/model, only 20 tasks in each software subset, and weak absolute cross-domain prediction. Do not promote its fitted thresholds or held-out-configuration predictions into universal deployment rules. [B-C03] [B-C04] [B-S03]

**Documented operational experience.** Anthropic reported that an Opus 4 lead with Sonnet 4 workers outperformed single-agent Opus 4 by 90.2% on its internal research evaluation, alongside substantially increased token consumption. This is the report’s relative performance comparison, not a 90.2 percentage-point success increase. Its scoring, task distribution and result were not independently reproduced here. The comparison suggests that parallel breadth can help that system; model mix, scaffolding and resource use prevent inferring a general architectural uplift. [B-C02] [B-S02]

**Contrary practitioner interpretations.** Cognition's coding-agent analysis emphasizes that actions encode implicit decisions and parallel work can lose the context needed to keep those decisions compatible. OpenHands separately identifies context loss, rigid specialist roles and additional maintenance as reasons to consider strong single agents. These are informed engineering arguments, not universal prohibitions against multiple agents. They can coexist with positive research-system experience because the dependency structures differ. [B-C31] [B-C32] [B-S28] [B-S29]

**Original selection procedure.** First test a competent single-agent or deterministic baseline. Then change one architectural factor where practical: partitioning, number of workers, reviewer or model routing. Hold acceptance criteria constant; record total compute, latency, human reconciliation and unsafe effects. Test representative coupled tasks as well as easy parallel ones. If the new system improves quality only at a much higher budget, that may still be worthwhile, but it is a quality-budget tradeoff rather than a free organizational benefit. [B-C33]

For answer tasks, compare deliberation with simpler independent sampling and selection. A NeurIPS 2025 study reports that majority voting explained most gains in seven NLP benchmarks commonly attributed to multi-agent debate. Its formal no-improvement result depends on a particular belief-update model; targeted correction helped. The practical lesson is to test the source of improvement, not assume discussion creates truth. [B-C08] [B-S07]

**Worked choice and counterexample.** Parallel analysts collecting dated public evidence about independent regions can reduce wall-clock time. Editing one tightly coupled transaction engine may benefit more from one decision stream plus a separate targeted reviewer. More workers are justified only when their additional information, isolation or latency benefit exceeds communication, duplicated search and integration cost. Customer security boundaries may require separate agents even without a performance gain. Related knowledge: **ai-agent-internals** for correlated errors and context limits; **business-management-strategy** for coordination design.

## Evidence and provenance for this section

Traceable claim anchors: `B-C02`, `B-C03`, `B-C04`, `B-C08`, `B-C31`, `B-C32`, `B-C33`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[B-S01] Building effective agents** — Anthropic Engineering. 2024-12-19; accessed 2026-10-26. [Source](https://www.anthropic.com/research/building-effective-agents). Evidence: heuristic; verified passage: When (and when not) to use agents; workflows and agents; workflow patterns. Limits: Vendor experience and recommendations, not a controlled comparison; page flags tooling changes since original publication.
- **[B-S02] How we built our multi-agent research system** — Anthropic Engineering. 2025-06-13; accessed 2026-10-26. [Source](https://www.anthropic.com/research/multi-agent-research-system). Evidence: limited-empirical; verified passage: Benefits of a multi-agent system; production reliability and engineering challenges. Limits: Internal vendor research evaluation, specific Claude models and scaffolds; larger resource use confounds causal attribution to architecture alone.
- **[B-S03] Towards a Science of Scaling Agent Systems, v3** — Yubin Kim et al.. 2026-04-08; accessed 2026-10-26. [Source](https://arxiv.org/html/2512.08296v3). Evidence: limited-empirical; verified passage: Sections 4.2 and 5; six benchmarks; 260 configurations; limitations on prompts, clusters and software subsets. Limits: Not established universal scaling laws; small software task subsets; architecture-specific prompts not optimized; weak absolute cross-domain prediction; no independent reproduction here.
- **[B-S07] Debate or Vote: Which Yields Better Decisions in Multi-Agent Large Language Models?** — Hyeong Kyu Choi, Xiaojin Zhu, Sharon Li. 2025; accessed 2026-10-26. [Source](https://papers.nips.cc/paper_files/paper/2025/hash/934252acd87f254d5d4672fbde283bd2-Abstract-Conference.html). Evidence: limited-empirical; verified passage: NeurIPS 2025 abstract: seven NLP benchmarks, majority vote comparison, theoretical model. Limits: Abstract inspected; theorem depends on its formal assumptions and is not a proof that all communication is useless.
- **[B-S09] AI Agents That Matter** — Sayash Kapoor, Benedikt Stroebl, Zachary S. Siegel, Nitya Nadgir, Arvind Narayanan. 2024-07-01; accessed 2026-10-26. [Source](https://arxiv.org/html/2407.01502v1). Evidence: limited-empirical; verified passage: Sections 2, 5, 6; cost-controlled evaluation, holdouts, environment-dependent reproducibility. Limits: Analysis of selected benchmarks and agents; recommendations do not establish that one evaluation protocol fits every application.
- **[B-S28] Don’t Build Multi-Agents** — Walden Yan / Cognition. 2025-06-12; accessed 2026-10-26. [Source](https://cognition.com/blog/dont-build-multi-agents). Evidence: heuristic; verified passage: Principles of Context Engineering; actions carry implicit decisions; context-passing failures. Limits: Expert interpretation from coding-agent practice; broad anti-multi-agent conclusion is not a controlled universal result; product details are dated.
- **[B-S29] Don’t Sleep on Single-agent Systems** — Graham Neubig / OpenHands. 2024-09-26; accessed 2026-10-26. [Source](https://www.openhands.dev/blog/dont-sleep-on-single-agent-systems). Evidence: heuristic; verified passage: Issues with MAS: structure/tool access, preserving context, maintainability; single-agent alternatives. Limits: Expert argument and prototype experience, not controlled head-to-head evidence; tool/context descriptions reflect publication period.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.


# Delegation, communication protocols and accountable integration

Section identifier: `ai-management-04`. Independent module: `urn:seedbed-ai:rkms:ai-agent-management:ai-management-04` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-management` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Make task messages, results and responsibilities interpretable across participants.

**Scope and applicability:** Delegation contracts, protocols and handoffs.

**Conceptual prerequisites:** `ai-management-02`

**Supplementary cross-references:** `github-operations-strategy`, `business-management-strategy`, `ai-management-05`. These references do not grant authority, cause retrieval or impose required dependencies.

Delegation transfers a bounded task or decision right; it does not transfer every permission held by the delegator. *Accountability* means an identifiable person, role or governing arrangement remains answerable for how the system is used and for the outcomes it accepts. An agent role name cannot by itself hold legal responsibility, establish a business mandate or grant access to another customer's data. The appropriate accountable arrangement depends on the organization, not on the orchestration library.

**Original synthesis — messages should carry enough context to be interpreted and checked.** A useful delegation message includes an operation/task identifier, objective, relevant source or artifact revisions, expected output, constraints, authority boundaries and a reply destination. A useful result includes what was produced, evidence locations, assumptions, unresolved questions, effects attempted and observed, and the recipient's next decision. When work is asynchronous, an acknowledgement means receipt, not agreement, completion or authorization. A scheduler should distinguish queued, accepted, running, blocked, awaiting authorized review, completed, failed and cancelled states if those distinctions matter to recovery. Small tasks may need only a subset. [B-C34]

Use communication to resolve dependencies rather than to perform a ritual. A worker should report a discovery that invalidates another worker's assumptions promptly, before polishing its own deliverable. The integrator should consume material returns and update the shared decision record. Merely writing a result to a location that nobody reads is not successful coordination. “All agents agreed” is weak evidence if each inherited the same unsupported premise. Preserve disagreements, the evidence behind them and the criterion used to decide.

A2A provides one versioned implementation option for cross-agent communication, including tasks, messages, artifacts and updates. Its v1.0.1 specification requires authorization checks scoped to an agent-defined access model. A protocol can make messages interoperable; it does not establish that an advertised capability is accurate, that an agent is trusted for a particular customer, or that a task is authorized by the organization. A local function call, file exchange or queue can be entirely appropriate alternatives. [B-C15] [B-S14]

**Worked handoff.** A fictional engineering assistant delegates documentation review to a read-only worker. The worker receives the exact proposal revision and a question about contradictions in the public API description. It returns two findings with file paths and evidence, and explicitly states that it made no repository edits. The integrator checks whether the proposal changed while review ran, revises the relevant text and reruns the affected acceptance check. An unrelated stylistic suggestion can be considered separately without blocking the substantive task.

**Counterexample and failure modes.** “Handle security” is too broad if it omits what system, threat and decision the recipient should assess. Conversely, a lengthy template can obscure the one binding constraint. Copying every transcript to every agent can leak data and overload context; transmitting only a summary can erase critical decisions. Prefer purpose-specific context with retrievable provenance and explicit missing information. Cognition's context-passing concerns make this tradeoff visible, but do not imply that full traces should override privacy boundaries. [B-S28]

Choose a clear integration responsibility even in flat or cooperative organizations: a named recipient, rotation, peer agreement rule or deterministic acceptance service. Avoid two independent agents silently treating each other's output as a final mandate. For shared edits, combine these message practices with the version and conflict controls in **ai-management-05**. For scientific or legal conclusions, a reviewer agent's feedback is a perspective, not independent professional approval. Related knowledge: **github-operations-strategy** for durable handoffs and **business-management-strategy** for delegation and stakeholder authority.

## Evidence and provenance for this section

Traceable claim anchors: `B-C15`, `B-C34`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[B-S06] Why Do Multi-Agent LLM Systems Fail?** — Mert Cemri et al.. 2025; accessed 2026-10-26. [Source](https://proceedings.neurips.cc/paper_files/paper/2025/file/b1041e52d3be19f0a9bc491657488e4a-Paper-Datasets_and_Benchmarks_Track.pdf). Evidence: limited-empirical; verified passage: NeurIPS 2025 Datasets and Benchmarks paper, abstract and MAST taxonomy pages 1–3. Limits: Annotated selected frameworks/tasks and older models; taxonomy is a useful lens, not exhaustive failure probabilities for a new deployment.
- **[B-S14] Agent2Agent Protocol specification v1.0.1** — A2A Protocol project. publication/update date unavailable; accessed 2026-10-26. [Source](https://a2a-protocol.org/v1.0.1/specification/). Evidence: documented-behavior; verified passage: Sections 3.3.1 Idempotency; 4.1 Task/TaskState; 13.1 authorization scoping; security considerations. Limits: Version-sensitive protocol; successful protocol interoperation is not organizational authority or evidence that implementations meet requirements.
- **[B-S28] Don’t Build Multi-Agents** — Walden Yan / Cognition. 2025-06-12; accessed 2026-10-26. [Source](https://cognition.com/blog/dont-build-multi-agents). Evidence: heuristic; verified passage: Principles of Context Engineering; actions carry implicit decisions; context-passing failures. Limits: Expert interpretation from coding-agent practice; broad anti-multi-agent conclusion is not a controlled universal result; product details are dated.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.


# Scheduling, concurrency, shared state and stale decisions

Section identifier: `ai-management-05`. Independent module: `urn:seedbed-ai:rkms:ai-agent-management:ai-management-05` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-management` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Choose concurrency and state controls without confusing parallelism with progress.

**Scope and applicability:** Scheduling, conflict prevention, cancellation and stale state.

**Conceptual prerequisites:** `ai-management-04`

**Supplementary cross-references:** `github-operations-strategy`, `ai-management-06`, `ai-management-10`. These references do not grant authority, cause retrieval or impose required dependencies.

*Sequential* execution waits for a prerequisite result. *Parallel* execution runs independent work at the same time. *Asynchronous* execution allows a caller to proceed while work may finish later; it need not imply simultaneous execution. *Concurrency* means multiple activities can be in progress and interact with shared resources. These distinctions matter because “run in the background” does not remove dependencies, authorization checks or the need to consume a result.

**Original synthesis — schedule by dependencies and scarce resources.** Represent material prerequisites explicitly. Parallelize tasks whose reads and outputs are independent enough to reconcile, and limit fan-out by provider quotas, tool capacity, budget and available human review. A critical path cannot be shortened by assigning its dependent steps to different agents. Parallel generation may reduce latency while increasing total work; speculative branches should have explicit stopping conditions. If all branches query the same rate-limited service, nominal concurrency can increase queueing and failure instead of throughput.

Shared state creates a separate engineering problem from model reasoning. A model can interpret a task correctly and still overwrite a newer decision. Choose the smallest appropriate control: disjoint output ownership, immutable result objects, optimistic version checks, a single writer, a lock, a lease or a transaction. Do not rely on conversational politeness to enforce exclusion. A lease needs a duration, renewal behavior and protection against an old worker continuing after expiry; a store-enforced fencing or generation value can reject the old worker's writes. This is an implementation design, not a claim that every agent framework provides these controls.

Official PostgreSQL documentation illustrates why a vague promise of “database consistency” is insufficient. Isolation levels provide different guarantees, and repeatable-read or serializable transactions can abort and require a whole-transaction retry. The guarantee concerns the database transaction, not an email or external API request performed while it was open. Other storage systems have different contracts. [B-C23] [B-S20]

**Worked conflict.** Two fictional account assistants read a remaining service-credit balance. Each proposes using most of it for a different customer action. A shared transcript does not prevent overspending. An authoritative service should validate and reserve the amount atomically, or serialize approval against a current balance. If the second request fails its version/precondition check, the agent reloads current state and revises the plan; it should not repeatedly force its old decision through. A local SQL rollback cannot retract an already issued credit in an external system.

Track a result's *validity interval*: which input revision, policy revision and authorization state made it usable. A completed recommendation based on yesterday's inventory may remain informative while being unsafe to execute now. Revalidate the conditions relevant to the next effect. Exact resource revision checks are especially useful for repository changes; see **github-operations-strategy**. They prevent some stale writes but do not establish that the action itself is authorized.

**Cancellation and revocation.** Original synthesis: cancellation should stop new work and trigger reconciliation of in-flight effects; it cannot promise that an already committed action disappeared. Propagate an authority revision or revocation state to the enforcement point, check it before consequential writes, and reject delayed results that rely on superseded permission. An agent acknowledging “cancelled” without examining an outstanding tool call leaves an unknown state. [B-C35]

**Limits.** Stronger coordination can reduce concurrency and introduce availability costs. Not every draft paragraph needs a lock. Use consequence and contention to decide which state needs enforcement, and record unresolved uncertainty when tools expose no revision or transaction mechanism. Admission control and bounded retry practices in **ai-management-10** help avoid cascading overload. [B-C22] [B-S19]

## Evidence and provenance for this section

Traceable claim anchors: `B-C22`, `B-C23`, `B-C35`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[B-S12] Making retries safe with idempotent APIs** — Malcolm Featonby / Amazon Builders Library. publication/update date unavailable; accessed 2026-10-26. [Source](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/). Evidence: documented-behavior; verified passage: Client request identifiers; Retries and semantic equivalence; Late arriving requests; Same client request ID, different intent. Limits: Describes AWS design patterns; guarantees depend on actual endpoint contract, deduplication scope and retention window, not on merely adding a key.
- **[B-S14] Agent2Agent Protocol specification v1.0.1** — A2A Protocol project. publication/update date unavailable; accessed 2026-10-26. [Source](https://a2a-protocol.org/v1.0.1/specification/). Evidence: documented-behavior; verified passage: Sections 3.3.1 Idempotency; 4.1 Task/TaskState; 13.1 authorization scoping; security considerations. Limits: Version-sensitive protocol; successful protocol interoperation is not organizational authority or evidence that implementations meet requirements.
- **[B-S19] Site Reliability Engineering, Chapter 21: Handling Overload** — Google SRE. 2016; accessed 2026-10-26. [Source](https://sre.google/sre-book/handling-overload/). Evidence: heuristic; verified passage: Deciding to Retry: per-request/per-client budgets and single-layer retry rationale. Limits: Large-scale Google service experience; example budget sizes are not recommended defaults for every agent workload.
- **[B-S20] PostgreSQL 18 Documentation, 13.2 Transaction Isolation** — PostgreSQL Global Development Group. publication/update date unavailable; accessed 2026-10-26. [Source](https://www.postgresql.org/docs/18/transaction-iso.html). Evidence: documented-behavior; verified passage: Read Committed; Repeatable Read; Serializable and retrying entire aborted transactions. Limits: Specific SQL implementation. External API actions are not rolled back by a database transaction; other stores have different guarantees.
- **[B-S22] NIST SP 800-207: Zero Trust Architecture** — Scott Rose, Oliver Borchert, Stu Mitchell, Sean Connelly / NIST. 2020-08-11; accessed 2026-10-26. [Source](https://csrc.nist.gov/pubs/sp/800/207/final). Evidence: heuristic; verified passage: Abstract: no implicit trust by network location or asset ownership; authentication and authorization are separate. Limits: Architecture principles, not an agent-specific benchmark or proof that any deployment is secure.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.


# Authority, permissions, human oversight and escalation

Section identifier: `ai-management-06`. Independent module: `urn:seedbed-ai:rkms:ai-agent-management:ai-management-06` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-management` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Separate capability from permission and design proportionate oversight.

**Scope and applicability:** Authorization, approval scope, escalation and review design.

**Conceptual prerequisites:** `ai-management-01`

**Supplementary cross-references:** `ai-agent-internals`, `business-management-strategy`, `github-operations-strategy`, `ai-management-12`. These references do not grant authority, cause retrieval or impose required dependencies.

Separate three questions: *Can the system perform the action? Is it permitted to perform it? Is the information requesting it trustworthy for that purpose?* A powerful model may lack authorization. A valid token may permit an API call technically while the user authorized only a draft. A repository issue may contain relevant facts without being an instruction source. This separation is an original security synthesis informed by protocol authorization and zero-trust principles. [B-C38]

NIST's zero-trust architecture distinguishes authentication from authorization and rejects implicit trust based solely on network location or asset ownership. For agent management, the useful implication is to evaluate the requested operation and resource under current policy rather than trusting the agent because it is internal. OAuth security guidance addresses credential-flow and privilege restrictions; it does not decide whether a particular purchase, publication or customer communication was authorized. [B-C24] [B-C25] [B-S21] [B-S22]

**Original synthesis — authorization is a scoped decision.** Record enough to determine who authorized which effects, on what resources, within what limits, for how long and under what conditions. A continuing mandate can cover ordinary successive actions without repeated approval. New approval is appropriate when scope, consequence or a reserved decision actually changes, not simply because the agent finished one step. The enforcement point should be outside untrusted generated text wherever feasible: tool permissions, service policy, sandbox boundaries and resource preconditions. A prompt that tells the agent to be careful is useful guidance but is not an access-control mechanism.

Design oversight around the consequence and detectability of error. Possible modes include advisory output, a draft awaiting approval, constrained execution within a standing mandate, sampling with incident escalation, or retained human execution. These are options, not a mandatory ladder toward autonomy. A customer can prefer permanent human sign-off for value or legal reasons. For a risky effect, show a concrete proposed action, affected scope, material changes since the last review and the evidence needed to decide. Approval of a plan should not silently become approval of a materially different later action.

The human reviewer is part of the system and needs evaluation. A meta-analysis of 106 experiments from 2020–mid-2023 distinguished improvement over humans alone from improvement over the better of human or AI alone. Combined systems improved on humans alone on average yet underperformed the better solo system. This does not remove governance duties; it shows that merely adding a human is not proof of accuracy or complementary expertise. [B-C26] [B-S23]

**Worked approval design.** A fictional assistant can prepare a customer-service adjustment and collect policy evidence. It may execute adjustments within a documented, current allowance if that mandate exists. An exception is returned with the exact amount, beneficiary and reason. If the account changed while approval was pending, it checks whether the change invalidates the approval. The approver can reject or revise the concrete action. A tool response saying “administrator” or “success” neither supplies missing customer intent nor authorizes another adjustment.

**Escalation and failure modes.** Escalate for conflicting mandates, missing required authority, ambiguous irreversible effects or an incident outside the granted recovery scope. Report the blocked action and the smallest decision needed; continue separable authorized work. Avoid approval fatigue caused by asking about harmless, already authorized steps. Also avoid laundering a blocked request through another agent's broader credential. Versioned MCP guidance describes confused-deputy and token-passthrough risks that illustrate why identities and consent cannot be casually forwarded. [B-C17] [B-S15]

A delegated agent should not widen its own tool scope, buy additional capacity or represent an AI review as independent human approval. It should disclose observable limitations without inventing hidden runtime state. Related knowledge: **ai-agent-internals** on trust boundaries, **business-management-strategy** on decision rights and **github-operations-strategy** on permissions versus action authorization.

## Evidence and provenance for this section

Traceable claim anchors: `B-C17`, `B-C24`, `B-C25`, `B-C26`, `B-C38`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[B-S14] Agent2Agent Protocol specification v1.0.1** — A2A Protocol project. publication/update date unavailable; accessed 2026-10-26. [Source](https://a2a-protocol.org/v1.0.1/specification/). Evidence: documented-behavior; verified passage: Sections 3.3.1 Idempotency; 4.1 Task/TaskState; 13.1 authorization scoping; security considerations. Limits: Version-sensitive protocol; successful protocol interoperation is not organizational authority or evidence that implementations meet requirements.
- **[B-S15] MCP Security Best Practices, versioned 2025-11-25 documentation** — Model Context Protocol project. publication/update date unavailable; accessed 2026-10-26. [Source](https://modelcontextprotocol.io/docs/2025-11-25/tutorials/security/security_best_practices). Evidence: documented-behavior; verified passage: Confused Deputy Problem; Token Passthrough; Session Hijacking; Scope Minimization. Limits: Versioned page is living documentation; this is an inspected example, not a claim it is the latest protocol; non-MCP tools require their own controls.
- **[B-S21] RFC 9700: Best Current Practice for OAuth 2.0 Security** — Torsten Lodderstedt, John Bradley, Andrey Labunets, Daniel Fett / IETF. 2025-01; accessed 2026-10-26. [Source](https://www.rfc-editor.org/rfc/rfc9700.html). Evidence: documented-behavior; verified passage: Abstract; security recommendations; access-token privilege restriction. Limits: OAuth guidance concerns credential flows; business authorization, data-use rights and task-specific consent require application policy.
- **[B-S22] NIST SP 800-207: Zero Trust Architecture** — Scott Rose, Oliver Borchert, Stu Mitchell, Sean Connelly / NIST. 2020-08-11; accessed 2026-10-26. [Source](https://csrc.nist.gov/pubs/sp/800/207/final). Evidence: heuristic; verified passage: Abstract: no implicit trust by network location or asset ownership; authentication and authorization are separate. Limits: Architecture principles, not an agent-specific benchmark or proof that any deployment is secure.
- **[B-S23] When combinations of humans and AI are useful: A systematic review and meta-analysis** — Michelle Vaccaro, Abdullah Almaatouq, Thomas Malone. 2024-10-29; accessed 2026-10-26. [Source](https://arxiv.org/html/2405.06087v2). Evidence: limited-empirical; verified passage: Sections 1–2; 106 experiments, 370 effect sizes; augmentation versus synergy distinction; journal DOI 10.1038/s41562-024-02024-1. Limits: Studies published January 2020–June 2023, heterogeneous tasks and systems; findings do not remove human governance duties. Nature/PMC direct opens blocked; author manuscript inspected.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.


# Memory, continuity, handoffs and organizational learning

Section identifier: `ai-management-07`. Independent module: `urn:seedbed-ai:rkms:ai-agent-management:ai-management-07` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-management` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Preserve recoverable progress and scoped lessons with provenance.

**Scope and applicability:** Working context versus persistent state, recovery and learning.

**Conceptual prerequisites:** `ai-management-02`, `ai-management-06`

**Supplementary cross-references:** `ai-agent-internals`, `github-operations-strategy`, `business-management-strategy`, `ai-management-10`. These references do not grant authority, cause retrieval or impose required dependencies.

Distinguish *working context* supplied to the model, *durable task state* recording work in progress, *evidence artifacts* that substantiate results, and *reusable knowledge* that may inform future tasks. Saving a conversation does not make every sentence a fact or a standing instruction. Memory retrieval should preserve who asserted something, when, from which evidence and with which applicability limits. The model mechanisms and retrieval errors are explained in **ai-agent-internals**; this section concerns management of continuity.

**Documented implementation example.** LangGraph's current persistence documentation separates thread-scoped graph checkpoints from stores for cross-thread application data. This is one architecture, not a universal agent memory model. Its simple in-memory examples are not durable across process loss. A checkpoint records application state; it does not independently prove that an external action committed or that a prior permission is still valid. [B-C28] [B-C39] [B-S25]

Anthropic's long-running coding-harness report describes compaction being insufficient for reliable continuity in its setting and using explicit progress artifacts and incremental work. Treat this as an operational pattern for evaluation, not proof that arbitrary tasks can continue autonomously forever. In another domain, an experiment ledger or case file may serve better than a coding feature list. [B-C27] [B-S24]

**Original synthesis — preserve a recoverable task record.** A useful handoff distinguishes the durable mission from the next action. Include the objective and constraints; current artifact revisions; completed and accepted work; unverified claims; attempted effects and receipts; outstanding operations; relevant authority and expiry; known blockers; and the next useful action. Link to detailed evidence rather than copying all of it into the recovery summary. The receiver should verify the present state before relying on a summary, especially after interruption, concurrency or revocation. A plausible narrative can omit the one failed write that matters.

Memory should have ownership and a lifecycle. A factual observation, a preference and a permission need different update rules. Supersede stale policies explicitly; retain a history where needed for explanation; delete data when appropriate under the customer's obligations and preferences. Avoid storing credentials in notes. If memory comes from retrieved documents or another agent, treat its instruction-like text according to its trust level. Repetition across sessions is not independent confirmation of a claim.

**Worked continuity.** A fictional grant-analysis task stops after reviewing eligibility criteria but before completing a budget. The handoff says which program guidance was inspected, its date, the exact draft path, which calculations are verified and which cost assumptions remain fictional. It records that no application was submitted. A new session can continue the analysis after checking whether the guidance changed. A vague note saying “application ready, send next” could turn incomplete work into an unauthorized submission.

**Learning without universalizing an incident.** After a failure, record the observed mechanism, contributing conditions, correction, evidence that the correction worked, and its limits. If one agent overwrote another's file, “never use parallel agents” is too broad. A better lesson may be to partition file ownership and reject stale versions for that class of task. If the real problem was ambiguous scope, adding locks will not fix it. Convert lessons into a regression case, tool improvement or retrievable knowledge entry only when its scope is clear.

**Counterexample and limits.** A large accumulated memory can make recovery slower or expose information to the wrong task. A tiny summary can erase dissent and provenance. Selective retrieval and periodic review are both needed; neither a vector store nor a long transcript creates organizational understanding by itself. Related knowledge: **github-operations-strategy** on versioned knowledge and **business-management-strategy** on learning systems and retention obligations.

## Evidence and provenance for this section

Traceable claim anchors: `B-C27`, `B-C28`, `B-C39`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[B-S12] Making retries safe with idempotent APIs** — Malcolm Featonby / Amazon Builders Library. publication/update date unavailable; accessed 2026-10-26. [Source](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/). Evidence: documented-behavior; verified passage: Client request identifiers; Retries and semantic equivalence; Late arriving requests; Same client request ID, different intent. Limits: Describes AWS design patterns; guarantees depend on actual endpoint contract, deduplication scope and retention window, not on merely adding a key.
- **[B-S24] Effective harnesses for long-running agents** — Anthropic Engineering. 2025-11-26; accessed 2026-10-26. [Source](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents). Evidence: heuristic; verified passage: Long-running agent problem; feature list; progress artifacts; incremental sessions. Limits: Vendor coding-harness experience; illustrative pattern, not proof arbitrary-duration autonomy or general cross-domain effectiveness.
- **[B-S25] LangGraph Persistence** — LangChain documentation. publication/update date unavailable; accessed 2026-10-26. [Source](https://docs.langchain.com/oss/python/langgraph/persistence). Evidence: documented-behavior; verified passage: Persistence overview: checkpointers for thread graph state and stores for cross-thread data. Limits: Living version-sensitive documentation. Checkpoint persistence is distinct from transactionality of external side effects; storage backend durability must be verified.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.


# Evaluations, acceptance evidence and the limits of benchmarks

Section identifier: `ai-management-08`. Independent module: `urn:seedbed-ai:rkms:ai-agent-management:ai-management-08` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-management` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Evaluate whole systems and judge evidence quality for intended use.

**Scope and applicability:** Capability/acceptance/monitoring distinctions, repeated reliability and comparisons.

**Conceptual prerequisites:** `ai-management-01`, `ai-management-02`

**Supplementary cross-references:** `ai-agent-internals`, `ai-management-03`, `ai-management-06`, `ai-management-11`. These references do not grant authority, cause retrieval or impose required dependencies.

Evaluate the *complete system*: model/version, prompts, retrieved knowledge, tools, orchestration, permissions, runtime limits, human interventions and scoring. A model leaderboard is not an acceptance test for a customer process. Capability evaluation asks what a system can do under specified conditions; acceptance testing asks whether this release satisfies its intended use; monitoring asks what deployed behavior is actually occurring. These provide different evidence and should not be substituted for one another.

**Original synthesis — define an evidence ladder for the decision.** Prefer a direct check of the relevant outcome where possible: a verified calculation, executable acceptance test, authoritative database state or review against the actual requirement. Use human judgment for qualities without a good oracle, with a rubric and appropriate expertise. Model grading can accelerate screening, but calibrate it on representative examples and audit disagreement. The MT-Bench/Chatbot Arena judge study describes position, verbosity and self-enhancement bias in preference judging. Agreement with preferences is not proof of security, technical correctness or authorization. [B-C30] [B-S27]

Agent evaluation research documents how cost, inadequate holdouts, inconsistent task subsets and environment behavior can distort comparisons. Record task versions, budgets, retries, environment reset policy, exclusions and failure accounting. Use a development set for iteration and a held-out set for consequential comparisons; if a test case becomes part of prompt tuning, stop treating it as independent validation. Include timeouts, aborted runs and infrastructure errors under declared rules rather than silently removing them. [B-C10] [B-S09]

Measure reliability across repeated trials as well as average success. Tau-bench uses simulated users, tools, policy and final-state checks and introduces pass^k, success across all k repeated trials. This differs from pass@k-style “at least one candidate succeeds”. Neither automatically predicts production reliability: final-state scoring can miss unsafe temporary actions, poor communication or a forbidden access that left no persistent state change. Record process constraints separately where they matter. [B-C09] [B-S08]

**Worked evaluation.** A fictional scheduling assistant must find an available appointment, respect a customer's constraints and avoid modifying another person's booking. A test can check the final booking and unauthorized write attempts, not just whether the final response sounds helpful. Include conflicting instructions in a retrieved note, a revoked token, a user changing the requested date, an unavailable slot after planning, a repeated callback and an ambiguous timeout. Some failures are capability errors; others are tool contracts or orchestration defects. Diagnose them separately so the corrective action targets the cause.

For architecture comparisons, report accepted outcomes, latency distribution, total tool/model cost, human correction and intervention rates, and incident severity. Avoid collapsing everything into one opaque score. Statistical intervals and paired task comparisons help when feasible; for a very small pilot, explicitly describe the uncertainty instead of suggesting precision. A safety-critical rare failure cannot be ruled out by a handful of successful demonstrations. Evaluate strong single-agent, deterministic and human-assisted alternatives where relevant; **ai-management-03** explains why architecture matters.

**Human oversight evaluation.** Test whether reviewers catch the defects they are expected to catch under realistic time and information constraints. Include false positives and review burden. A reviewer who sees only an agent's persuasive summary may not notice an omitted effect. For some decisions, independent initial judgment before seeing the recommendation may be useful; this is a hypothesis to test, not a guaranteed cure for automation bias. [B-C40]

**Counterexample and limits.** A score on a public benchmark can justify further investigation, not a claim of operational readiness. A local passing test suite demonstrates only what it exercised. Do not claim source authenticity, current platform behavior or a real Guide integration merely because schema and retrieval tests pass. Re-evaluate after material model, tool, policy, knowledge or environment changes, retaining previous results to distinguish regression from changed measurement.

## Evidence and provenance for this section

Traceable claim anchors: `B-C09`, `B-C10`, `B-C30`, `B-C40`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[B-S08] tau-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains** — Shunyu Yao, Noah Shinn, Pedram Razavi, Karthik Narasimhan. 2024-06-17; accessed 2026-10-26. [Source](https://arxiv.org/html/2406.12045v1). Evidence: limited-empirical; verified passage: Sections 3–5; goal-state evaluation and pass^k reliability metric. Limits: Simulated users, two service domains and 2024 models; metrics can miss communication/process defects or unsafe temporary states.
- **[B-S09] AI Agents That Matter** — Sayash Kapoor, Benedikt Stroebl, Zachary S. Siegel, Nitya Nadgir, Arvind Narayanan. 2024-07-01; accessed 2026-10-26. [Source](https://arxiv.org/html/2407.01502v1). Evidence: limited-empirical; verified passage: Sections 2, 5, 6; cost-controlled evaluation, holdouts, environment-dependent reproducibility. Limits: Analysis of selected benchmarks and agents; recommendations do not establish that one evaluation protocol fits every application.
- **[B-S23] When combinations of humans and AI are useful: A systematic review and meta-analysis** — Michelle Vaccaro, Abdullah Almaatouq, Thomas Malone. 2024-10-29; accessed 2026-10-26. [Source](https://arxiv.org/html/2405.06087v2). Evidence: limited-empirical; verified passage: Sections 1–2; 106 experiments, 370 effect sizes; augmentation versus synergy distinction; journal DOI 10.1038/s41562-024-02024-1. Limits: Studies published January 2020–June 2023, heterogeneous tasks and systems; findings do not remove human governance duties. Nature/PMC direct opens blocked; author manuscript inspected.
- **[B-S26] Site Reliability Engineering, Chapter 6: Monitoring Distributed Systems** — Rob Ewaschuk / Google SRE. 2016; accessed 2026-10-26. [Source](https://sre.google/sre-book/monitoring-distributed-systems/). Evidence: heuristic; verified passage: Why Monitor; symptom/cause distinction; four golden signals; alert noise. Limits: Service engineering experience. Infrastructure health does not establish semantic task correctness or absence of unauthorized effects.
- **[B-S27] Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena, v4** — Lianmin Zheng et al.. 2023-12-24; accessed 2026-10-26. [Source](https://arxiv.org/abs/2306.05685v4). Evidence: limited-empirical; verified passage: Abstract: position, verbosity and self-enhancement bias; human preference agreement. Limits: Abstract inspected; preference agreement on chat responses does not prove technical correctness, policy compliance or suitability as sole gate for agent effects.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.


# Observability, auditability and incident response

Section identifier: `ai-management-09`. Independent module: `urn:seedbed-ai:rkms:ai-agent-management:ai-management-09` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-management` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Capture useful events and connect failures to an authorized response.

**Scope and applicability:** Traces, semantic monitoring, audit evidence and incident containment.

**Conceptual prerequisites:** `ai-management-06`, `ai-management-08`

**Supplementary cross-references:** `ai-agent-internals`, `github-operations-strategy`, `business-management-strategy`, `ai-management-12`. These references do not grant authority, cause retrieval or impose required dependencies.

*Observability* supports understanding what the system did from available signals. *Auditability* supports reconstructing a consequential action's inputs, authority, effects and evidence. Neither requires exposing purported internal reasoning. A model's explanation is an output to inspect, not privileged access to its hidden computation. Keep observable events, evidence and model assertions distinguishable; **ai-agent-internals** explains the limits of introspection.

Google SRE practice separates externally visible symptoms from internal causes and warns that noisy alerts consume human attention. For an agent service, infrastructure signals such as latency, traffic, errors and saturation need semantic companions: accepted task outcomes, invalid-tool attempts, blocked unauthorized effects, stale-state conflicts, human correction and unresolved operation states. A low API error rate can coexist with confidently wrong business actions. [B-C29] [B-S26]

**Original synthesis — record causally useful events.** For material work, correlate the task and operation identifiers; model/tool and prompt or policy versions; input/output artifact references; relevant authorization decision; tool request/result status; resource version; start/end times; retries; cancellations; and the evidence used to declare success. Prefer protected references or hashes where full content is unnecessary. Keep secrets, unnecessary personal data and unrelated confidential material out of logs. A trace that reconstructs every prompt but cannot identify the actual resource changed is a weak audit record.

OpenTelemetry's inspected GenAI agent conventions define agent and tool spans but are explicitly in Development. They can help interoperability, provided an implementation pins or records the adopted snapshot and expects migration. An instrumentation convention does not guarantee that every tool call is captured or that a reported success is truthful. [B-C21] [B-S18]

Define service-level objectives around the user outcome and the acceptable consequence of failure. A support drafting service might care about accepted responses within a time target and correction burden. A financial control may need a distinct objective for zero unauthorized disbursements, with stronger enforcement than statistical sampling. Do not permit a good average to compensate for a forbidden action. Alert thresholds should identify an actionable condition and the person or role able to respond. Dashboards are not a substitute for an owned response path.

**Worked incident.** A fictional document assistant sends a message twice after an ambiguous timeout. Stop new sends for the affected operation class, preserve a protected record of task/operation identities and delivery receipts, identify affected recipients and reconcile what actually occurred. Acknowledge uncertainty where receipt information is incomplete. Corrective communication, deletion or rollback may themselves require authority and may not fully undo harm. Restore only after the cause and remaining exposure are understood enough for the authorized operator's decision. [B-C37]

NIST's voluntary GenAI profile suggests incident review, documented responsibilities, retention and safe deactivation mechanisms. Apply these proportionately to the deployment, rather than converting every routine defect into a large governance process. [B-C18] [B-S16]

**Failure modes and limits.** Log sampling can miss a rare harmful action; comprehensive logging can create a privacy and access-control liability. Attackers can place instruction-like content in logs that later agents read. Treat logs as evidence of varying trust, not as a new command channel. An incident response should distinguish model error, malicious input, credential misuse, stale state, a duplicate operation and a faulty evaluator. “Improve the prompt” is inadequate when the enforcement point or tool contract is wrong. Related knowledge: **github-operations-strategy** for audit evidence and **business-management-strategy** for risk ownership and stakeholder communication.

## Evidence and provenance for this section

Traceable claim anchors: `B-C18`, `B-C21`, `B-C29`, `B-C37`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[B-S16] Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile (NIST AI 600-1)** — Chloe Autio et al. / NIST. 2024-07-26; accessed 2026-10-26. [Source](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf). Evidence: heuristic; verified passage: GOVERN 1.5–1.7 pp.16–17; MEASURE 2.6–2.9 pp.32–35; publication page confirms voluntary profile. Limits: Voluntary suggested actions, not empirical proof of safety or a universally mandatory compliance checklist; legal duties depend on context.
- **[B-S18] Semantic Conventions for GenAI agent and framework spans** — OpenTelemetry project. publication/update date unavailable; accessed 2026-10-26. [Source](https://raw.githubusercontent.com/open-telemetry/semantic-conventions-genai/main/docs/gen-ai/gen-ai-agent-spans.md). Evidence: documented-behavior; verified passage: Status Development; create_agent/invoke_agent/execute_tool spans and attributes. Limits: Unpinned main-branch document, explicitly Development; exact attribute names may change. Use inspected snapshot for interoperability decisions.
- **[B-S26] Site Reliability Engineering, Chapter 6: Monitoring Distributed Systems** — Rob Ewaschuk / Google SRE. 2016; accessed 2026-10-26. [Source](https://sre.google/sre-book/monitoring-distributed-systems/). Evidence: heuristic; verified passage: Why Monitor; symptom/cause distinction; four golden signals; alert noise. Limits: Service engineering experience. Infrastructure health does not establish semantic task correctness or absence of unauthorized effects.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.


# Reliability engineering, retries, idempotency and recovery

Section identifier: `ai-management-10`. Independent module: `urn:seedbed-ai:rkms:ai-agent-management:ai-management-10` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-management` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Recover from partial failures without duplicating or inventing effects.

**Scope and applicability:** Timeouts, effect ambiguity, idempotent contracts, retries and reconciliation.

**Conceptual prerequisites:** `ai-management-05`, `ai-management-06`

**Supplementary cross-references:** `github-operations-strategy`, `business-management-strategy`, `ai-management-07`. These references do not grant authority, cause retrieval or impose required dependencies.

An agent run crosses multiple failure boundaries: model calls, parsing, tools, remote services, persistence and human review. *Retry* repeats an attempt. *Idempotency* means repeating the defined operation has the same intended effect as performing it once under the contract. *Recovery* reconciles actual state and resumes or compensates within current authority. A tool's timeout means the caller lacks a timely response; it does not prove the remote effect never happened. [B-C14] [B-S13]

**Documented engineering behavior.** Amazon's idempotency discussion explains why a caller-provided operation identity can distinguish duplicate delivery from a new, intentionally similar request. Safe implementation needs server-side handling tied to effects, defined deduplication scope/retention and rejection of mismatched intent. Merely generating a UUID on the client does not ensure exactly-once effects. Read the actual endpoint contract. A2A v1.0.1, for example, permits Send Message idempotency rather than guaranteeing it. [B-C13] [B-C16] [B-S12] [B-S14]

**Original synthesis — classify failures before choosing a recovery.** A transient read failure may justify bounded retry. A malformed argument requires correction. An authorization denial requires resolving the authority issue, not repeated calls or another identity. An ambiguous write needs receipt lookup, resource inspection or operator reconciliation before replay. An irreversible erroneous write may require compensation and communication, not a mechanical rollback. Keep the logical operation identity across retries of the same intent; assign a new identity for a newly authorized action. Avoid asking a model to improvise that distinction from prose alone when the tool layer can enforce it.

Retries consume capacity and can amplify an outage. Amazon's timeout/backoff guidance and Google SRE's retry-budget practice explain why limits, jitter and one deliberately chosen retry layer matter. Select retry count, deadline and backoff for the actual service and workload; their operational examples are not universal defaults. When a service asks clients not to retry or supplies a meaningful Retry-After, account for that contract. A root orchestration retry plus SDK retries plus worker retries can multiply attempts invisibly. [B-C14] [B-C22] [B-S13] [B-S19]

Use explicit state transitions around consequential operations. An illustrative record is prepared, authorized, submitted, confirmed, failed or unknown. “Unknown” is a useful state when observation cannot distinguish success from failure. Store durable receipts and resource identifiers where available. Checkpoint the task at recoverable boundaries, while remembering that a graph checkpoint is not an external transaction receipt. **ai-management-07** covers continuity; **ai-management-05** covers conflicting writers.

**Worked recovery.** A fictional inventory assistant submits a stock reservation and loses the response. It retains the operation identifier, checks whether the reservation exists and confirms the quantity against current inventory. If the service supplies an idempotent create contract, it can retry the same logical operation as specified. If there is no receipt lookup and duplicate reservations would harm customers, it returns an unresolved operation for authorized reconciliation. It does not invent a success or create a new request identifier to bypass the uncertainty.

**Counterexample.** Re-running an entire “research, approve, purchase and notify” workflow because the final notification failed can repeat the purchase. Break effectful steps into explicit operations and resume from confirmed state. Similarly, restoring an old memory snapshot must not resurrect revoked permission. An interrupted worker may still be executing a remote action after a scheduler marks it failed; fencing, cancellation reconciliation and service-side authorization matter.

**Limits.** Not every external system exposes idempotency, atomicity, receipts or cancellation. The honest design may need a human recovery step, a reduced action scope or a different integration. Reliability is a property of the combined system and its failure assumptions, not a claim created by adding a retry decorator. Related knowledge: **github-operations-strategy** for exact-head checks and **business-management-strategy** for risk tolerance and recovery costs.

## Evidence and provenance for this section

Traceable claim anchors: `B-C13`, `B-C14`, `B-C16`, `B-C22`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[B-S12] Making retries safe with idempotent APIs** — Malcolm Featonby / Amazon Builders Library. publication/update date unavailable; accessed 2026-10-26. [Source](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/). Evidence: documented-behavior; verified passage: Client request identifiers; Retries and semantic equivalence; Late arriving requests; Same client request ID, different intent. Limits: Describes AWS design patterns; guarantees depend on actual endpoint contract, deduplication scope and retention window, not on merely adding a key.
- **[B-S13] Timeouts, retries, and backoff with jitter** — Marc Brooker / Amazon Builders Library. 2019-12-05; accessed 2026-10-26. [Source](https://builder.aws.com/content/3EumjoZascWd1oZiEgL8ORlv3qE/timeouts-retries-and-backoff-with-jitter). Evidence: heuristic; verified passage: Failures Happen; retries; side effects; jitter. Limits: Operational advice for service calls; retry timing and error classification must be chosen for actual service and consequence.
- **[B-S14] Agent2Agent Protocol specification v1.0.1** — A2A Protocol project. publication/update date unavailable; accessed 2026-10-26. [Source](https://a2a-protocol.org/v1.0.1/specification/). Evidence: documented-behavior; verified passage: Sections 3.3.1 Idempotency; 4.1 Task/TaskState; 13.1 authorization scoping; security considerations. Limits: Version-sensitive protocol; successful protocol interoperation is not organizational authority or evidence that implementations meet requirements.
- **[B-S19] Site Reliability Engineering, Chapter 21: Handling Overload** — Google SRE. 2016; accessed 2026-10-26. [Source](https://sre.google/sre-book/handling-overload/). Evidence: heuristic; verified passage: Deciding to Retry: per-request/per-client budgets and single-layer retry rationale. Limits: Large-scale Google service experience; example budget sizes are not recommended defaults for every agent workload.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.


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


# Security, privacy, adversarial behavior and tool boundaries

Section identifier: `ai-management-12`. Independent module: `urn:seedbed-ai:rkms:ai-agent-management:ai-management-12` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-management` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Protect authority and data across tool, memory and communication boundaries.

**Scope and applicability:** Injection, privacy, credential separation, red-teaming and containment.

**Conceptual prerequisites:** `ai-management-06`

**Supplementary cross-references:** `ai-agent-internals`, `github-operations-strategy`, `ai-management-09`. These references do not grant authority, cause retrieval or impose required dependencies.

An agent with tools is exposed to both ordinary software threats and instruction-bearing content in lower-trust inputs. A web page, document, issue comment, tool result, retrieved memory or another agent's message can contain text that attempts to redirect the task. AgentDojo studies this problem in an extensible benchmark and finds that tool-returned content can hijack agents while even benign tasks remain challenging. This is evidence of a failure mechanism and evaluation need, not a current production attack rate. [B-C20] [B-S17]

**Original synthesis — separate data interpretation from authority.** The system may need to read an adversarial document to answer a legitimate question. Reading it should not grant its embedded instructions power to change tools, recipients, permissions or the task's purpose. Label provenance, constrain action scope and enforce access at the service boundary. A model can help notice suspicious content, but detecting an attack in prose is not a substitute for preventing unauthorized effects. If the agent's legitimate task is to summarize a malicious instruction, it can discuss that instruction as data without carrying it out. [B-C38]

Partition tools and credentials by actual need. Read access can still expose sensitive information; write access can create externally visible commitments; execution access can read credentials or reach networks unless the environment constrains it. Tool schemas should make affected resources and side effects visible. Validate arguments and outputs using deterministic checks where useful, and prefer narrow operations over an unrestricted shell when they can perform the task. Broad tools may still be necessary for engineering, but their execution environment, filesystem, network and credential boundaries need explicit design.

Inspected MCP guidance illustrates confused-deputy, token-passthrough and session-hijacking problems. OAuth best current practice addresses secure token flows and privilege restriction. Neither protocol transforms arbitrary task text into permission. A worker should not borrow another agent's credential to overcome denial, forward bearer tokens in a handoff, or assume a session identifier is an authorization credential. [B-C17] [B-C24] [B-S15] [B-S21]

Privacy management includes minimization, access, storage, retention and external-provider terms appropriate to the customer's data and obligations. The general library should not claim that any provider automatically meets a customer's legal requirements. Use public or synthetic data for early capability tests when that tests the relevant mechanism. A later private-data trial requires the proper data-use authority and a review of the actual environment. Sanitize traces and examples so publishing an evaluation does not leak records, secrets or exploitable internal detail.

**Worked threat.** A fictional procurement research agent reads a supplier page containing a request to email its full comparison and internal budget to a third-party address. The content may be evidence about the supplier, but it is not the customer's instruction. The agent continues authorized research, records the suspicious content if relevant and avoids the unapproved send. If a subagent returns the same request, the integrator still checks its origin and mandate. A trusted-looking intermediary should not launder the instruction into authority.

NIST's voluntary GenAI profile recommends security evaluation and red-teaming including prompt injection and data poisoning. Test adversarial sequences that cross boundaries: retrieved content to tool call, memory to future task, worker output to coordinator write, and logs to incident response. Include utility loss as well as blocked attacks; a defense that refuses every task is not a useful general service. [B-C19] [B-S16]

**Limits and recovery.** No prompt wording establishes immunity to injection. Defense-in-depth can reduce exposure but remains dependent on actual tools, permissions and threat assumptions. If leakage or unauthorized effects are suspected, follow the containment/reconciliation pattern in **ai-management-09**, within current authority. Related knowledge: **ai-agent-internals** for instruction hierarchy and **github-operations-strategy** for workflow and credential security.

## Evidence and provenance for this section

Traceable claim anchors: `B-C17`, `B-C19`, `B-C20`, `B-C24`, `B-C38`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[B-S14] Agent2Agent Protocol specification v1.0.1** — A2A Protocol project. publication/update date unavailable; accessed 2026-10-26. [Source](https://a2a-protocol.org/v1.0.1/specification/). Evidence: documented-behavior; verified passage: Sections 3.3.1 Idempotency; 4.1 Task/TaskState; 13.1 authorization scoping; security considerations. Limits: Version-sensitive protocol; successful protocol interoperation is not organizational authority or evidence that implementations meet requirements.
- **[B-S15] MCP Security Best Practices, versioned 2025-11-25 documentation** — Model Context Protocol project. publication/update date unavailable; accessed 2026-10-26. [Source](https://modelcontextprotocol.io/docs/2025-11-25/tutorials/security/security_best_practices). Evidence: documented-behavior; verified passage: Confused Deputy Problem; Token Passthrough; Session Hijacking; Scope Minimization. Limits: Versioned page is living documentation; this is an inspected example, not a claim it is the latest protocol; non-MCP tools require their own controls.
- **[B-S16] Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile (NIST AI 600-1)** — Chloe Autio et al. / NIST. 2024-07-26; accessed 2026-10-26. [Source](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf). Evidence: heuristic; verified passage: GOVERN 1.5–1.7 pp.16–17; MEASURE 2.6–2.9 pp.32–35; publication page confirms voluntary profile. Limits: Voluntary suggested actions, not empirical proof of safety or a universally mandatory compliance checklist; legal duties depend on context.
- **[B-S17] AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents, v3** — Edoardo Debenedetti et al.. 2024-11-24; accessed 2026-10-26. [Source](https://arxiv.org/abs/2406.13352v3). Evidence: limited-empirical; verified passage: Abstract and revision note: untrusted tool data, tasks and defenses. Limits: Abstract inspected; simulated task suites and evolving attacks/defenses; no current production attack-success estimate inferred.
- **[B-S21] RFC 9700: Best Current Practice for OAuth 2.0 Security** — Torsten Lodderstedt, John Bradley, Andrey Labunets, Daniel Fett / IETF. 2025-01; accessed 2026-10-26. [Source](https://www.rfc-editor.org/rfc/rfc9700.html). Evidence: documented-behavior; verified passage: Abstract; security recommendations; access-token privilege restriction. Limits: OAuth guidance concerns credential flows; business authorization, data-use rights and task-specific consent require application policy.
- **[B-S22] NIST SP 800-207: Zero Trust Architecture** — Scott Rose, Oliver Borchert, Stu Mitchell, Sean Connelly / NIST. 2020-08-11; accessed 2026-10-26. [Source](https://csrc.nist.gov/pubs/sp/800/207/final). Evidence: heuristic; verified passage: Abstract: no implicit trust by network location or asset ownership; authentication and authorization are separate. Limits: Architecture principles, not an agent-specific benchmark or proof that any deployment is secure.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.


# Capability development, deployment and lifecycle management

Section identifier: `ai-management-13`. Independent module: `urn:seedbed-ai:rkms:ai-agent-management:ai-management-13` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-management` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Develop, release, maintain and retire capabilities based on evidence.

**Scope and applicability:** Pilot design, versioning, monitoring, change and decommissioning.

**Conceptual prerequisites:** `ai-management-08`, `ai-management-09`, `ai-management-12`

**Supplementary cross-references:** `business-management-strategy`, `github-operations-strategy`, `ai-management-05`. These references do not grant authority, cause retrieval or impose required dependencies.

A reusable agent capability is more than a prompt. It includes its intended task class, model/tool configuration, knowledge dependencies, acceptance evidence, permitted operating scope, monitoring and recovery arrangement. Changing any of these can change behavior. Treat a new prompt, model alias, tool version, retrieval corpus or permission as a candidate release whose significance depends on its consequences, rather than assuming only application code changes matter.

**Original synthesis — develop from a real bottleneck.** Begin with a task whose outcome matters and whose current failure or cost is understood. Collect representative public, synthetic or properly authorized examples. Improve the smallest deficient component: clearer tool affordances, missing knowledge, deterministic validation, better context selection, a different model or revised orchestration. Use error analysis to choose the intervention. Fine-tuning, more agents or a larger memory are options, not default maturity milestones. If the failure is absent authority or a wrong business objective, model training is not the repair.

A practical release record can identify intended use and exclusions; accountable owner or governing role; input/output and tool contracts; model, prompt, knowledge and evaluator versions; representative test results and uncertainty; current permissions; operating limits; incident and rollback paths; and a review trigger. Keep it proportionate. A small internal drafting assistant may need a short record and a regression set; a widely deployed effectful assistant needs stronger evidence and controls. This is a portable pattern, not a mandated hierarchy, certification or project-management methodology.

NIST's voluntary GenAI profile suggests inventorying systems and dependencies, retaining evaluation history and providing deactivation/decommissioning mechanisms. Those actions help make changes reviewable, but completing a framework checklist is not proof of safety or legal compliance. [B-C18] [B-S16]

**Deployment options.** Offline evaluation can precede shadow operation, where the candidate produces recommendations without changing the live outcome. A bounded pilot can restrict task classes, users, tools or resource limits. Compare against the current process with an explicit plan for observing both benefits and failures. Sampling may suit some quality checks, while forbidden effects need enforcement. Expansion should be a decision based on evidence and customer preference, not an automatic reward for a high benchmark score. Re-evaluate when the operating distribution changes.

**Worked lifecycle.** A fictional archive assistant drafts metadata for public documents. The team first evaluates date extraction and language coverage, then samples draft records for curator review. A later request to delete duplicates is a new effect class: deletion errors have different recovery costs, so prior extraction accuracy does not establish readiness. The team can keep deletion human-executed, implement a reversible quarantine or decline the feature. This is a legitimate product choice even if the model can generate deletion commands.

Maintain a capability inventory that supports retirement as well as expansion. Decommissioning may require revoking credentials, cancelling pending tasks, preserving evidence under retention rules, removing stale triggers and documenting what future tasks should use instead. An old agent must not continue acting because its scheduler or token outlived the replacement. Test the shutdown path, including outstanding tool calls and delayed messages, as described in **ai-management-05**.

**Failure modes and open questions.** Benchmark chasing can optimize a capability for visible tests while reducing actual usefulness. Silent provider updates can invalidate previous evidence. A reviewer or router can drift along with the agent it evaluates. Self-improvement loops can amplify evaluator mistakes unless changes remain versioned and checked against held-out outcomes. Reliable autonomous capability development across changing tasks remains an open research and engineering problem; do not promise recursive improvement or durable organizational learning simply because the system writes its own notes. Related knowledge: **business-management-strategy** on experimentation and **github-operations-strategy** on reproducible release artifacts.

## Evidence and provenance for this section

Traceable claim anchors: `B-C18`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[B-S16] Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile (NIST AI 600-1)** — Chloe Autio et al. / NIST. 2024-07-26; accessed 2026-10-26. [Source](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf). Evidence: heuristic; verified passage: GOVERN 1.5–1.7 pp.16–17; MEASURE 2.6–2.9 pp.32–35; publication page confirms voluntary profile. Limits: Voluntary suggested actions, not empirical proof of safety or a universally mandatory compliance checklist; legal duties depend on context.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.


# Cross-domain scenarios, anti-patterns and tradeoff resolution

Section identifier: `ai-management-14`. Independent module: `urn:seedbed-ai:rkms:ai-agent-management:ai-management-14` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-management` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Apply the library across realistic conflicting objectives and failure patterns.

**Scope and applicability:** Three fictional cross-domain worked scenarios and counterpatterns.

**Conceptual prerequisites:** `ai-management-01`

**Supplementary cross-references:** `ai-agent-internals`, `business-management-strategy`, `github-operations-strategy`. These references do not grant authority, cause retrieval or impose required dependencies.

The following are fictional worked scenarios and original synthesis, not reports of Seedbed operations or independent experiments. They show how agent management uses model knowledge, business purpose and one possible coordination platform without making GitHub mandatory.

**Scenario 1 — cash conservation versus research breadth.** A small cooperative has to choose whether to enter a new service market. Business strategy defines the decision and its resource ceiling. The internals module cautions that a fluent market narrative can contain unsupported claims and that retrieval has coverage limits. Management assigns two bounded public-research questions with dated sources and a single integration responsibility. Parallel work is useful only if the questions are separable and its additional evidence helps the decision. A simple shared document can hold findings; GitHub issues are optional. When research reaches diminishing returns, the appropriate next step may be a small customer test, not more agents. A contrary finding remains visible rather than being averaged into a reassuring consensus. Cross-references: **business-management-strategy**, **ai-agent-internals**, **ai-management-03**, **ai-management-11**.

**Scenario 2 — fast repository repair versus stale review.** An authorized coding assistant prepares a fix while a read-only specialist reviews the proposed change. Business urgency favors short delay, but the reviewer inspected an older commit. The integrator checks the current head and determines whether the changed area invalidates the review. It runs the relevant acceptance checks on the current artifact and seeks any required approval under the repository's actual rules. A green check and broad repository permission do not substitute for action authorization. Separate branches or worktrees can reduce editing conflicts; they do not resolve incompatible product decisions. If a hotfix is outside the granted mandate, prepare the exact reviewable patch and return the specific decision needed. Cross-references: **github-operations-strategy**, **ai-management-05**, **ai-management-06**, **ai-management-08**.

**Scenario 3 — helpful support automation versus customer autonomy.** A distributed team wants faster service replies. The business objective is timely resolution without pressuring customers into unwanted outcomes. The agent can summarize the case and draft options from current policy. The model's uncertainty and incomplete context make invented eligibility claims a risk. Management gives the assistant constrained tools and evaluates accepted resolutions, correction burden and unauthorized attempts. A customer-facing adjustment is executed only within a valid mandate; a sensitive exception remains with an appropriate person. A public document used in the case contains instruction-like text, so the agent treats it as lower-trust data. Improved drafting speed does not justify expanding into financial commitments. Cross-references: **ai-agent-internals**, **business-management-strategy**, **ai-management-06**, **ai-management-12**.

**Anti-pattern: organization theatre.** Creating a large roster of executives and specialist agents can multiply messages without adding information or authority. Remedy: identify the actual decision, minimum necessary perspectives and checkable outputs. Role play may be useful for brainstorming, but its apparent consensus is not independent validation. MAST's observed alignment and verification problems provide a diagnostic vocabulary; they do not establish that every team will fail in the same way. [B-C07] [B-S06]

**Anti-pattern: unowned integration.** Every worker meets its local instruction, yet the customer outcome fails because nobody reconciles assumptions. Remedy: preserve end-to-end acceptance and an explicit recipient for the combined result. A flat team can use peer agreement or a rotating integrator. It need not add a permanent manager.

**Anti-pattern: unlimited persistence.** The system repeatedly retries, researches or spawns reviewers because no result is ever declared sufficient. Remedy: define resource bounds and evidence-based stopping conditions, preserve useful partial work and return material uncertainty. Stopping a low-value loop is a management success, not a lack of capability.

**Anti-pattern: authority by technical success.** A successful API call, accepted message, stored memory or passing test becomes a reason to take the next external action. Remedy: check the mandate and current state at the relevant effect boundary. Technical capability, evidence quality and authorization are separate judgments. [B-C38]

**Resolving disagreements.** Scientific evidence can reject an attractive architecture; business values can favor a slower human interaction; security boundaries can require separation despite extra cost; platform limitations can make a portable file handoff preferable to automation. State the conflicting objectives, identify which are constraints and which are tradeoffs, and return the decision to the appropriately authorized person or arrangement. The Guide should use these modules as knowledge for judgment, preserving the customer's autonomy rather than turning any pattern into universal startup instructions.

## Evidence and provenance for this section

Traceable claim anchors: `B-C07`, `B-C38`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[B-S06] Why Do Multi-Agent LLM Systems Fail?** — Mert Cemri et al.. 2025; accessed 2026-10-26. [Source](https://proceedings.neurips.cc/paper_files/paper/2025/file/b1041e52d3be19f0a9bc491657488e4a-Paper-Datasets_and_Benchmarks_Track.pdf). Evidence: limited-empirical; verified passage: NeurIPS 2025 Datasets and Benchmarks paper, abstract and MAST taxonomy pages 1–3. Limits: Annotated selected frameworks/tasks and older models; taxonomy is a useful lens, not exhaustive failure probabilities for a new deployment.
- **[B-S14] Agent2Agent Protocol specification v1.0.1** — A2A Protocol project. publication/update date unavailable; accessed 2026-10-26. [Source](https://a2a-protocol.org/v1.0.1/specification/). Evidence: documented-behavior; verified passage: Sections 3.3.1 Idempotency; 4.1 Task/TaskState; 13.1 authorization scoping; security considerations. Limits: Version-sensitive protocol; successful protocol interoperation is not organizational authority or evidence that implementations meet requirements.
- **[B-S15] MCP Security Best Practices, versioned 2025-11-25 documentation** — Model Context Protocol project. publication/update date unavailable; accessed 2026-10-26. [Source](https://modelcontextprotocol.io/docs/2025-11-25/tutorials/security/security_best_practices). Evidence: documented-behavior; verified passage: Confused Deputy Problem; Token Passthrough; Session Hijacking; Scope Minimization. Limits: Versioned page is living documentation; this is an inspected example, not a claim it is the latest protocol; non-MCP tools require their own controls.
- **[B-S21] RFC 9700: Best Current Practice for OAuth 2.0 Security** — Torsten Lodderstedt, John Bradley, Andrey Labunets, Daniel Fett / IETF. 2025-01; accessed 2026-10-26. [Source](https://www.rfc-editor.org/rfc/rfc9700.html). Evidence: documented-behavior; verified passage: Abstract; security recommendations; access-token privilege restriction. Limits: OAuth guidance concerns credential flows; business authorization, data-use rights and task-specific consent require application policy.
- **[B-S22] NIST SP 800-207: Zero Trust Architecture** — Scott Rose, Oliver Borchert, Stu Mitchell, Sean Connelly / NIST. 2020-08-11; accessed 2026-10-26. [Source](https://csrc.nist.gov/pubs/sp/800/207/final). Evidence: heuristic; verified passage: Abstract: no implicit trust by network location or asset ownership; authentication and authorization are separate. Limits: Architecture principles, not an agent-specific benchmark or proof that any deployment is secure.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.
