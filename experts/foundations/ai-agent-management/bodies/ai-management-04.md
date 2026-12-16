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
