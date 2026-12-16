# Tokens, context windows and deliberate context construction

Section identifier: `ai-internals-02`. Independent module: `urn:seedbed-ai:rkms:ai-agent-internals:ai-internals-02` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-internals` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Choose what the model needs to receive and preserve.

**Scope and applicability:** Token budgets, context provenance and retrieval-sized work packets.

**Conceptual prerequisites:** `ai-internals-01`

**Supplementary cross-references:** `ai-agent-management`. These references do not grant authority, cause retrieval or impose required dependencies.

A **token** is a model vocabulary unit, not necessarily a word or character. Subword tokenizers can split unfamiliar names, code, numbers or multilingual text differently. Token counts therefore depend on the tokenizer and exact input, including whitespace or normalization. Estimate for planning; use the relevant tokenizer or reported usage when capacity or cost matters. A character-to-token rule of thumb is not a contract. [A-C04; A-S03]

The **context window** bounds the information processed in a model interaction under that implementation's accounting rules. It is distinct from training data and external storage. In documented Claude API accounting, messages, tool definitions, tool results, images/documents and output can consume context. Other products expose different limits and compaction behavior. The Guide should read the actual runtime's documentation or telemetry before claiming exact remaining space. [A-C05; A-S36]

**Original engineering synthesis — construct a decision packet.** Include the user's current objective, constraints and authorization; the minimum relevant state with timestamps or versions; evidence needed to decide; available tool contracts; and a clear requested output. Keep instructions distinguishable from quoted evidence. Preserve exceptions near the rule they qualify. A short summary is useful when it retains provenance and uncertainty; a polished summary that deletes a permission boundary is dangerous compression.

Treat inclusion, retrieval and comprehension as separate events. Lost in the Middle showed position sensitivity on multi-document QA and key-value retrieval; RULER tested tracing and aggregation beyond a simple needle. Neither yields a universal “put everything at the end” recipe. They support testing whether the actual model can use the relevant information under realistic length and distraction. [A-C06; A-S16, A-S17]

**Worked example.** An agent reviewing one release needs its acceptance criteria, candidate commit, changed files, test evidence and unresolved risk. Loading a year's entire issue archive can crowd out the current exception and force compression. A better packet links the archive for follow-up and includes the relevant decision with its revision. If a defect requires historical context, retrieve that history deliberately rather than assuming the short packet is complete.

**Counterexample.** Aggressive fragmentation fails when a question requires relations across a whole design. A small chunk can contain a recommendation but omit its prerequisites. For a broad architectural review, retrieve the overview and connected sections; for a narrow question, retrieve the local explanation plus qualifications. Chunk size is a tradeoff between relevance, relations, retrieval cost and loss of context, not a fixed magic number.

**Failure recovery.** When an answer overlooks a known constraint, first verify the constraint was actually supplied and not truncated, then test a clearer packet or smaller task. Do not diagnose a hidden attention defect from a single failure. A continuation record should say which sources were consulted and which were only linked, so the next session can recover evidence without treating absent history as remembered fact.

## Evidence and provenance for this section

Traceable claim anchors: `A-C04`, `A-C05`, `A-C06`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[A-S03] SentencePiece: A simple and language independent subword tokenizer and detokenizer for Neural Text Processing** — Taku Kudo and John Richardson. 2018-11; accessed 2026-10-26. [Source](https://aclanthology.org/D18-2012/). Evidence: documented-behavior; verified passage: Abstract; system description in linked paper. Limits: Tokenizer design example, not evidence that every provider uses SentencePiece.
- **[A-S16] Lost in the Middle: How Language Models Use Long Contexts** — Nelson F. Liu et al.. 2024; accessed 2026-10-26. [Source](https://aclanthology.org/2024.tacl-1.9/). Evidence: limited-empirical; verified passage: Abstract; multi-document QA and key-value retrieval results. Limits: Does not establish a universal position rule for later models or all tasks.
- **[A-S17] RULER: What's the Real Context Size of Your Long-Context Language Models?** — Cheng-Ping Hsieh et al. / NVIDIA. 2024-08-06 (v3); COLM 2024; accessed 2026-10-26. [Source](https://arxiv.org/html/2404.06654v3). Evidence: limited-empirical; verified passage: §§3–5 tasks/error analysis and §8 limitations. Limits: Synthetic proxies, fixed tested models, limited prompt robustness and imperfect relation to real tasks.
- **[A-S36] Context windows** — Anthropic / Claude Platform Docs. publication/update date unavailable; accessed 2026-10-26. [Source](https://platform.claude.com/docs/en/build-with-claude/context-windows). Evidence: documented-behavior; verified passage: How the context window works, token accounting, tool definitions and output. Limits: Mutable docs; do not infer exact available capacity from this general knowledge.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.
