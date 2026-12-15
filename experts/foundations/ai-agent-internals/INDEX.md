# AI Agent Internals

**Status:** Proposed navigation draft. All linked destinations below are proposed and await staging.

Use this specialty to understand model and agent mechanisms, their limits, and the checks needed before relying on a system's output.

Choose the question closest to the task and read the linked reference, including its prerequisites, evidence qualifications and limits. Cite the actual reference path and immutable OpenExperts revision read. These topic descriptions are routing aids, not evidence for a professional claim.

| Question | Reference section | What it covers |
| --- | --- | --- |
| Which component supplies capability, state or authority? | [ai-internals-01: Model, agent and runtime: identify the system boundary](bodies/ai-internals-01.md) | Distinguishes the model, agent and runtime boundaries. |
| What belongs in the model's context? | [ai-internals-02: Tokens, context windows and deliberate context construction](bodies/ai-internals-02.md) | Explains tokens, context limits and construction of a relevant evidence packet. |
| How do attention and transformers affect engineering choices? | [ai-internals-03: Transformers and attention: mechanisms relevant to engineering](bodies/ai-internals-03.md) | Explains attention mechanisms and architecture exceptions without assuming proprietary details. |
| What changes through training versus use? | [ai-internals-04: Training, post-training and what changes during use](bodies/ai-internals-04.md) | Separates weight updates, preference shaping, retrieval and runtime adaptation. |
| What can a reasoning trace establish? | [ai-internals-05: Reasoning, inference-time computation and limits of introspection](bodies/ai-internals-05.md) | Distinguishes reasoning behavior, inference-time computation and checkable evidence from introspection. |
| How should a tool call be interpreted and checked? | [ai-internals-06: Tools: discovery, contracts, invocation and error handling](bodies/ai-internals-06.md) | Covers discovery, callable contracts, execution results and error handling. |
| How should an agent plan, observe and stop? | [ai-internals-07: Control loops: planning, acting, observing, reflecting and revising](bodies/ai-internals-07.md) | Explains control loops, feedback, progress checks and recovery. |
| What is remembered, stored or recoverable? | [ai-internals-08: Working context, external memory and persistent state](bodies/ai-internals-08.md) | Distinguishes working context, external memory and durable state with provenance. |
| Does retrieved material support the claim? | [ai-internals-09: Retrieval-augmented generation and knowledge provenance](bodies/ai-internals-09.md) | Covers retrieval stages, source identity, applicability and conflicting evidence. |
| Which uncertainty needs verification? | [ai-internals-10: Uncertainty, calibration, hallucinations and verification](bodies/ai-internals-10.md) | Explains calibration, unsupported generation and checks suited to the claim. |
| Can external content change the task's authority? | [ai-internals-11: Prompt injection, instruction hierarchy and trust boundaries](bodies/ai-internals-11.md) | Explains prompt injection, instruction hierarchies and trust boundaries. |
| What can an image, recording or video establish? | [ai-internals-12: Multimodal capabilities: observation pipelines and constraints](bodies/ai-internals-12.md) | Covers multimodal input pipelines, perception limits and verification. |
| What must change when switching models or providers? | [ai-internals-13: Model and provider differences: portable semantics, explicit adapters](bodies/ai-internals-13.md) | Explains portable task semantics, explicit adapters and migration checks. |
| Why can a successful call still fail the task? | [ai-internals-14: Reliability, latency, context degradation and recovery](bodies/ai-internals-14.md) | Connects serving latency, context degradation, interruptions and task recovery. |
| What does an evaluation establish about this agent? | [ai-internals-15: Agent evaluation and decisions about the Guide’s own limits](bodies/ai-internals-15.md) | Covers benchmark limits, task acceptance and bounded self-assessment. |

For broader context, read the [existing domain overview](overview.md) or the [complete compiled domain view](../compiled/ai-agent-internals.md). The compiled view is an alternative reading view; each original section remains individually linked above. Select the smallest relevant reference rather than preloading the full domain.

The [shared scenarios, S01–S08](../SCENARIOS.md) retain all eight fictional cross-domain exercises: changed review head, conflicting support instructions, research costs, cash forecasts, incident recovery, misleading metrics, possible public release, and provider outage with conflicting knowledge.

No separate procedure file is proposed for this specialty. When a recommendation requires a method, inspect the applicable guidance and required inputs in the selected reference; this index alone is insufficient for action.

## Limits and freshness

The underlying version 0.1.0 material is an AI-authored reviewed draft, with a recorded research access date of 2026-10-26. That date does not establish currentness or independent human approval. Read the selected section’s evidence classes, scope, conceptual prerequisites and maintenance caveats before applying it. Do not infer hidden model reasoning or runtime state, current provider capabilities, or cross-provider equivalence from these references.

Recommendations depend on the caller’s objectives, context, permissions and jurisdiction. No organization structure, provider, storage service or workflow is mandatory. Reading these documents grants no authority to use tools, change customer state or take external action. The original source version records `NOASSERTION` as historical rights metadata. Any proposed public distribution requires separately approved, file-specific OpenExperts licensing and notice decisions; this index does not grant rights or establish clearance.
