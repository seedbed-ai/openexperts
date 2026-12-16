# Retrieval-augmented generation and knowledge provenance

Section identifier: `ai-internals-09`. Independent module: `urn:seedbed-ai:rkms:ai-agent-internals:ai-internals-09` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-internals` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Use external knowledge without laundering retrieval into truth.

**Scope and applicability:** RAG mechanisms, source support, access control, freshness and completeness.

**Conceptual prerequisites:** `ai-internals-02`, `ai-internals-08`

**Supplementary cross-references:** `ai-agent-management`, `github-operations-strategy`, `business-management-strategy`. These references do not grant authority, cause retrieval or impose required dependencies.

**Retrieval-augmented generation (RAG)** supplies retrieved external material to a generator. The original RAG work combined a parameterized sequence-to-sequence model with a dense Wikipedia retriever. Contemporary usage also includes simpler retrieve-then-prompt systems, hybrid searches and tool-mediated evidence gathering. This module uses the broader operational meaning while keeping the original architecture identifiable. Retrieval changes what evidence is available; it does not establish that the evidence is correct, current or sufficient. [A-C20; A-S15]

**Original engineering synthesis — inspect five stages.** Ingestion must preserve useful structure and source identity. Indexing must represent retrievable content and current access rules. Retrieval must find decision-relevant material. Evidence assessment must resolve quality, contradictions and applicability. Generation must faithfully connect the final claim to that evidence. Failure at one stage can look like failure at another. A confident wrong answer might reflect a stale source, missed retrieval, removed qualification or unsupported synthesis rather than a defective embedding model. [A-C21]

Use precise provenance: stable source identifier, canonical location, version/date where available, access date, supporting passage or section, and the specific claim supported. A citation can establish where text came from without establishing that text is true. A digest verifies correspondence to particular bytes, not authenticity or scientific quality. A source saying that a vendor advertises a capability supports the advertising claim; it does not independently validate the capability.

Match retrieval to the question. Lexical search can preserve exact names and error codes; semantic search can locate paraphrases; metadata filters can narrow time, product version or authorized audience. A broad strategic question may require several perspectives and their boundaries. A narrow API question often needs a current official contract. No method guarantees completeness. If a source was inaccessible, distinguish an abstract, cached excerpt, third-party retelling and full primary text.

**Worked example.** A fictional Guide asks whether a project can move from private to public. The retrieved licensing note says “allowed” but applies to the organization's own original code. A dependency license, unpublished data or customer material can change the decision. Retrieve the policy's scope and the candidate's actual contents; retain unresolved legal questions and human decision rights. An answer that merely quotes the note is locally grounded but globally incomplete.

**Counterexample.** Fetching ten near-identical blog posts can create apparent corroboration while all repeat one unverified announcement. Independent support concerns evidence origin, not URL count. Conversely, one current authoritative specification may be the right source for a narrowly documented interface; forcing multiple secondary citations adds noise.

**Failure and recovery.** When retrieval is incomplete, do not fill the gap with fabricated references. Expand the query, inspect an overview/index, follow related sections, or qualify the answer. When sources disagree, preserve what differs: date, version, population, task, method or value judgment. Access checks belong before material enters the model's context as well as before external output. Module B covers organizational knowledge stewardship; Module D covers versioned repository evidence as one storage option.

## Evidence and provenance for this section

Traceable claim anchors: `A-C20`, `A-C21`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[A-S15] Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks** — Patrick Lewis et al.. 2021-04-12 (v4); NeurIPS 2020; accessed 2026-10-26. [Source](https://arxiv.org/abs/2005.11401). Evidence: documented-behavior; verified passage: Abstract: parametric seq2seq generator and dense Wikipedia retriever. Limits: Inspected abstract supports architecture/motivation only; modern RAG is broader and operational patterns below are original synthesis.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.
