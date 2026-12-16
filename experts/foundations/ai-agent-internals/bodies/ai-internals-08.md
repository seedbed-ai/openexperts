# Working context, external memory and persistent state

Section identifier: `ai-internals-08`. Independent module: `urn:seedbed-ai:rkms:ai-agent-internals:ai-internals-08` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-internals` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Make continuity explicit and avoid treating stored text as authority.

**Scope and applicability:** Memory layers, durable task state, provenance, invalidation and handoffs.

**Conceptual prerequisites:** `ai-internals-02`, `ai-internals-04`, `ai-internals-07`

**Supplementary cross-references:** `ai-agent-management`, `github-operations-strategy`. These references do not grant authority, cause retrieval or impose required dependencies.

The term **memory** can refer to several different things: information encoded in weights, current input context, a provider's conversation store, a summary, a retriever's index, explicit task state or an application database. These have different owners, update paths and retention rules. MemGPT demonstrates explicit movement between external stores and limited main context; Reflexion stores feedback text for later attempts. Neither makes all prior experience simultaneously available or inherently reliable. [A-C18; A-S14, A-S11]

**Working context** is what is supplied for the current computation. **Persistent state** survives according to a storage contract. **Retrieval** selects stored material for a current need. A memory can be durable but never retrieved, retrieved but stale, or present but misunderstood. A summary can preserve continuity while losing the exception that mattered. The Guide should identify the actual layer and available evidence before saying it remembers or has saved something.

**Original engineering synthesis — separate facts, decisions and hypotheses.** A useful record carries content, source, time, version, scope, confidence/evidence status, owner if appropriate and any expiry or supersession link. Preferences can change; an old approval can apply only to a particular action; an experiment's interpretation may be contested. “Customer permits automated deployment” without its project, boundaries and date can become a dangerous invented standing authority. Store the qualified record, not a broader paraphrase. [A-C19]

Choose memory by need. A small task ledger can support execution continuity. A searchable document library can support reference knowledge. A relational store can preserve structured entities and constraints. An event log can preserve changes. These choices are alternatives or complements; no universal vector database is required. Embedding similarity is one retrieval mechanism, not a substitute for identity, version comparison or access control.

**Worked example.** A fictional distributed design team agrees to evaluate a proposal but not publish it. A handoff should retain the proposal version, rationale, unresolved evidence, authorized next actions and publication boundary. If the next assistant receives only “proposal approved,” it may incorrectly treat evaluation approval as release authorization. Explicit state prevents that semantic expansion without forcing a particular management hierarchy.

**Counterexample.** Saving every message indefinitely can worsen privacy, relevance, cost and contradiction handling. Deleting all raw observations after summarization can destroy audit evidence that a later dispute needs. Retention should follow customer purpose, legal obligations, consent and recovery needs. Separate evidence preservation from unrestricted access; durable storage does not entitle every agent to retrieve it.

**Failure and recovery.** When memory conflicts, preserve both records and their provenance until a valid resolution exists. Mark superseded guidance; do not silently overwrite history that explains past actions. A handoff should distinguish finished work, attempted work, unknown outcomes and unverified assumptions. For organizational ownership, revocation and lifecycle design, use Module B. For storing reviewable state in repositories, use Module D as one possible implementation.

## Evidence and provenance for this section

Traceable claim anchors: `A-C18`, `A-C19`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[A-S11] Reflexion: Language Agents with Verbal Reinforcement Learning** — Noah Shinn et al.. 2023-10-10 (v4); NeurIPS 2023; accessed 2026-10-26. [Source](https://arxiv.org/abs/2303.11366). Evidence: limited-empirical; verified passage: Abstract: linguistic feedback and episodic memory instead of weight updates. Limits: Inspected abstract supports method only; no benchmark number imported.
- **[A-S14] MemGPT: Towards LLMs as Operating Systems** — Charles Packer et al.. 2024-02-12 (v2); accessed 2026-10-26. [Source](https://arxiv.org/html/2310.08560v2). Evidence: emerging; verified passage: §2 context tiers, queue manager and function executor. Limits: An OS analogy and evaluated research architecture, not literal unlimited working memory or mandatory design.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.
