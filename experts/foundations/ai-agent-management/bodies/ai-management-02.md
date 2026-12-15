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
