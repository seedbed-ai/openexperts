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
