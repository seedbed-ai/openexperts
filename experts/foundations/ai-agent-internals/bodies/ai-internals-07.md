# Control loops: planning, acting, observing, reflecting and revising

Section identifier: `ai-internals-07`. Independent module: `urn:seedbed-ai:rkms:ai-agent-internals:ai-internals-07` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-internals` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Choose a bounded loop that can detect progress and recover.

**Scope and applicability:** Control state, plans, tool observations, reflection and stopping conditions.

**Conceptual prerequisites:** `ai-internals-05`, `ai-internals-06`

**Supplementary cross-references:** `ai-agent-management`. These references do not grant authority, cause retrieval or impose required dependencies.

A useful **control-loop** description is: establish the task and constraints; choose a next action; execute; observe; update state; decide whether to continue, revise, escalate or finish. Some systems expose each step, others combine or constrain them. ReAct is a studied interleaving of generated reasoning, actions and observations. A fixed workflow, a planner-executor design, a state machine or an event-driven controller can implement different versions of this pattern. [A-C16; A-S10]

A **plan** is a proposed route, not proof that the route will work. It can identify dependencies and likely evidence needs, but should change when observations invalidate assumptions. Reflection can store a useful lesson or critique. It can also rationalize a failure with another unsupported story. Intrinsic self-correction has shown failures and degradation, while targeted key-condition verification has produced gains in other studies. The practical lesson is to inspect the feedback and task conditions rather than declaring reflection either universally effective or useless. [A-C17; A-S12, A-S13]

**Original engineering synthesis — design visible control state.** For a consequential task, track the goal, current known facts, unresolved assumptions, completed actions with evidence, pending actions and termination criteria. The runtime, a file or an authorized datastore can hold this state; it need not live solely in prose. Mark an action complete after the relevant postcondition is observed. A generated “done” is not equivalent to an executed and verified effect.

Use short feedback loops where assumptions are uncertain and corrections cheap. Use more up-front planning when dependencies, expensive setup or irreversible effects make late discovery costly. Avoid both an elaborate plan that assumes unknown APIs and random local actions with no outcome model. The appropriate balance depends on consequence, observability and reversibility, as discussed in Module B.

**Worked example.** A fictional research agent plans to compare three public datasets. On opening the first, it discovers incompatible licensing and missing provenance. It should update eligibility criteria and evaluate substitutes, preserving why the first was excluded. A rigid plan that still computes an aggregate produces a precise answer to an invalid comparison. A reflection that merely says “be more careful” adds little; a specific rule identifying the eligibility failure is reusable.

**Counterexample.** A deterministic conversion with a stable contract may need a single model decision followed by code and validation. Forcing planning, reflection and debate into every row can add cost and opportunities for error. Conversely, a long-horizon migration may require checkpoints, rollback and human decisions that a single unstructured call cannot reliably represent.

**Stop and recover.** Define what counts as progress, what evidence remains missing and what budget applies. Repeated identical errors, lack of a new hypothesis, expired authority, stale state or a required human preference can justify pausing dependent work. Preserve artifacts and precise next actions. Do not reinterpret a pause as permission to bypass a control, and do not repeatedly ask for approval already supplied within the task's authorized scope.

## Evidence and provenance for this section

Traceable claim anchors: `A-C16`, `A-C17`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[A-S10] ReAct: Synergizing Reasoning and Acting in Language Models** — Shunyu Yao et al.. 2023-03-10 (v3); ICLR 2023; accessed 2026-10-26. [Source](https://arxiv.org/html/2210.03629v3). Evidence: limited-empirical; verified passage: Abstract and §2 method; results/failure sections located, not used for effect-size claims. Limits: Task-specific experiments, not proof that every agent uses or benefits from ReAct.
- **[A-S12] Large Language Models Cannot Self-Correct Reasoning Yet** — Jie Huang et al.. 2024; accessed 2026-10-26. [Source](https://proceedings.iclr.cc/paper_files/paper/2024/hash/8b4add8b0aa8749d80a34ca5d941c355-Abstract-Conference.html). Evidence: limited-empirical; verified passage: Abstract, intrinsic self-correction without external feedback. Limits: Historical task/model evidence is not an impossibility theorem.
- **[A-S13] Large Language Models Can Self-Correct with Key Condition Verification** — Zhenyu Wu et al.. 2024-11; accessed 2026-10-26. [Source](https://aclanthology.org/2024.emnlp-main.714/). Evidence: limited-empirical; verified passage: Abstract: ProCo key-condition verification and evaluated task families. Limits: Abstract supports bounded counterevidence; no universal benefit or benchmark number imported.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.
