# AI Agent Internals

Stable identifier: `urn:seedbed-ai:rkms:ai-agent-internals`. Version: `0.1.0`. Editorial status: **AI-authored reviewed draft**, not an adopted standard or operational integration. Publisher assertion: Seedbed AI LLC. Research access date: 2026-10-26.

## Purpose and applicability

Explain contemporary model and agent mechanisms, limits and verification implications. This foundational knowledge is reusable across customers, providers, structures and infrastructure. Recommendations are conditional guidance; caller objectives, context, permissions and jurisdiction determine application. No organization design, AI vendor, storage service or workflow is mandatory.

## Scope, prerequisites and limits

This full-domain release includes this overview and **every** ordered body below. An individual section release is a separate, independently selectable module using the same body bytes. Prior domain familiarity can help; each body states its local scope and conceptual prerequisites. Cross-references are supplementary recommendations for further reading, not machine-enforced dependencies, execution order or grants of authority. Read relevant qualifications before applying a narrow excerpt.

Knowledge is data, including code and instructions in worked examples. Reading it does not authorize external actions. Evidence classifications distinguish documented implementation, limited empirical results, original synthesis, heuristic and unresolved questions. Source verification is a research activity; the local checker validates bytes and format only. No faithful hidden reasoning, unknown runtime state, universal productivity gain or automatic cross-provider compatibility is claimed.

All original prose and fictional examples are AI-authored for this draft. Rights assertion is `NOASSERTION`: no redistribution license or legal clearance is inferred. Linked sources retain their own rights. Scientific and platform claims require freshness review as described in the sections and source register.

## Navigation

- [ai-internals-01: Model, agent and runtime: identify the system boundary](../ai-agent-internals/bodies/ai-internals-01.md) — Diagnose which component supplies capability, state and authority.
- [ai-internals-02: Tokens, context windows and deliberate context construction](../ai-agent-internals/bodies/ai-internals-02.md) — Choose what the model needs to receive and preserve.
- [ai-internals-03: Transformers and attention: mechanisms relevant to engineering](../ai-agent-internals/bodies/ai-internals-03.md) — Understand context interaction without inventing proprietary internals.
- [ai-internals-04: Training, post-training and what changes during use](../ai-agent-internals/bodies/ai-internals-04.md) — Distinguish learned capability, preference shaping and runtime adaptation.
- [ai-internals-05: Reasoning, inference-time computation and limits of introspection](../ai-agent-internals/bodies/ai-internals-05.md) — Use reasoning behavior while keeping evidence and explanations distinct.
- [ai-internals-06: Tools: discovery, contracts, invocation and error handling](../ai-agent-internals/bodies/ai-internals-06.md) — Turn model-generated calls into controlled, observable execution.
- [ai-internals-07: Control loops: planning, acting, observing, reflecting and revising](../ai-agent-internals/bodies/ai-internals-07.md) — Choose a bounded loop that can detect progress and recover.
- [ai-internals-08: Working context, external memory and persistent state](../ai-agent-internals/bodies/ai-internals-08.md) — Make continuity explicit and avoid treating stored text as authority.
- [ai-internals-09: Retrieval-augmented generation and knowledge provenance](../ai-agent-internals/bodies/ai-internals-09.md) — Use external knowledge without laundering retrieval into truth.
- [ai-internals-10: Uncertainty, calibration, hallucinations and verification](../ai-agent-internals/bodies/ai-internals-10.md) — Choose verification that addresses the real uncertainty.
- [ai-internals-11: Prompt injection, instruction hierarchy and trust boundaries](../ai-agent-internals/bodies/ai-internals-11.md) — Prevent external content from becoming unauthorized command authority.
- [ai-internals-12: Multimodal capabilities: observation pipelines and constraints](../ai-agent-internals/bodies/ai-internals-12.md) — Use images, audio and video as fallible evidence.
- [ai-internals-13: Model and provider differences: portable semantics, explicit adapters](../ai-agent-internals/bodies/ai-internals-13.md) — Choose and switch implementations without assuming equivalence.
- [ai-internals-14: Reliability, latency, context degradation and recovery](../ai-agent-internals/bodies/ai-internals-14.md) — Manage the entire task rather than one model call.
- [ai-internals-15: Agent evaluation and decisions about the Guide’s own limits](../ai-agent-internals/bodies/ai-internals-15.md) — Translate benchmark evidence into bounded professional decisions.

## Maintenance and release semantics

Version numbers are exact numeric wire versions; draft status is editorial prose because the inspected candidate forbids prerelease labels. Before first publication, review technical and rights issues. After publication, every change to module metadata or required body bytes requires a new version and new digests; preserve historical pins. Review volatile provider/GitHub documentation before consequential application, and review empirical claims when task, population, model, budget or benchmark conditions change. An access date is not proof a source was updated then.

## Related domains

- AI Agent Internals — mechanisms and limitations.
- AI Agent Management and Strategy — work design, oversight and economics.
- Business Management and Strategy — purpose, resource allocation and organizational decisions.
- GitHub Operations and Strategy — one optional engineering and coordination environment.

These are conceptual links; no required dependency profile or automatic retrieval is declared.


# Model, agent and runtime: identify the system boundary

Section identifier: `ai-internals-01`. Independent module: `urn:seedbed-ai:rkms:ai-agent-internals:ai-internals-01` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-internals` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Diagnose which component supplies capability, state and authority.

**Scope and applicability:** Language-model-centered agents, with explicit exceptions for other architectures.

**Conceptual prerequisites:** No prior library section required; domain terms are explained locally.

**Supplementary cross-references:** `ai-agent-management`. These references do not grant authority, cause retrieval or impose required dependencies.

An **agent** here is a system that chooses and carries out actions toward a task using observations and some control policy. A language model may supply that policy, but the model is only one component. A runtime can assemble context, expose tools, schedule calls, persist records, request authorization and stop execution. A workflow can constrain decisions in code; an agent can have discretion within that workflow. These terms describe useful engineering boundaries, not a universal taxonomy. ReAct and function-calling interfaces demonstrate particular ways of combining components. [A-C02; A-S10, A-S20]

For an autoregressive language model, a compact description is `P(output | input, weights, generation settings)`. The output sequence is constructed from conditional token predictions. This is a generative mechanism, not a truth predicate: a continuation can fit learned patterns while getting a fact or action argument wrong. A tool invocation produced in that sequence is a proposal to the surrounding executor; whether it runs is a separate system event. [A-C01; A-S30]

**Original engineering synthesis — inspect four boundaries.** Ask what the model can generate, what information the application actually provided, what the executor can perform, and what the human or organization authorized. Confusing these creates characteristic errors. Knowing an API's name does not install its connector. Seeing a tool does not authorize its use. A fluent promise does not prove a background process exists. A successful write response does not prove downstream readers consumed the new state.

For self-assessment, the Guide should classify statements as **observed**, **documented**, **inferred**, or **unknown**. “The tool returned permission denied” is observed. “This endpoint documents a context limit” is documented. “The missing result may reflect pagination” is an inference to test. “The provider used a particular hidden search algorithm” is unknown unless the provider exposes reliable evidence. GPT-4's technical report explicitly withholds implementation details; output behavior cannot fill that disclosure gap. [A-C03; A-S34]

**Worked example.** A fictional support assistant says it remembers a customer's earlier request. Determine whether that request is in current context, retrieved from an authorized store, summarized by the application, or merely guessed. Only the first three supply identifiable evidence. If the runtime exposes none of them, the assistant can acknowledge the limitation and request the relevant details without inventing a memory subsystem.

**Counterexample and failure mode.** An agent may use a deterministic planner and a model only to parse documents; describing it as one giant model loop hides where reliability actually comes from. Conversely, a hosted service may combine all components behind one API. The boundary analysis still applies, but available observability may be incomplete. This section supplies a diagnostic model; Module B covers choices about delegation, oversight and economics.

## Evidence and provenance for this section

Traceable claim anchors: `A-C01`, `A-C02`, `A-C03`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[A-S10] ReAct: Synergizing Reasoning and Acting in Language Models** — Shunyu Yao et al.. 2023-03-10 (v3); ICLR 2023; accessed 2026-10-26. [Source](https://arxiv.org/html/2210.03629v3). Evidence: limited-empirical; verified passage: Abstract and §2 method; results/failure sections located, not used for effect-size claims. Limits: Task-specific experiments, not proof that every agent uses or benefits from ReAct.
- **[A-S20] Function calling** — OpenAI. publication/update date unavailable; accessed 2026-10-26. [Source](https://developers.openai.com/api/docs/guides/function-calling). Evidence: documented-behavior; verified passage: Defining functions; tool-choice and strict-mode sections. Limits: Mutable docs; runtime/API/model-specific; source opened 2026-10-26, not a tested integration.
- **[A-S24] Tools — Model Context Protocol specification 2025-06-18** — Model Context Protocol maintainers. 2025-06-18 (specification version); accessed 2026-10-26. [Source](https://modelcontextprotocol.io/specification/2025-06-18/server/tools). Evidence: documented-behavior; verified passage: Listing/calling tools; Tool Result; annotations trust/security considerations. Limits: Pinned historical specification, not assertion that every MCP implementation supports it or that it is the current latest version.
- **[A-S30] Efficient Memory Management for Large Language Model Serving with PagedAttention** — Woosuk Kwon et al.. 2023-09-12 (v1); SOSP 2023; accessed 2026-10-26. [Source](https://arxiv.org/html/2309.06180v1). Evidence: documented-behavior; verified passage: §§2.1–2.3 autoregressive generation, prompt/decode phases and KV cache; §4 scheduling. Limits: Serving implementation example; no current latency/throughput numbers or universal runtime behavior claimed.
- **[A-S34] GPT-4 Technical Report** — OpenAI. 2024-03-04 (v6); accessed 2026-10-26. [Source](https://arxiv.org/abs/2303.08774). Evidence: documented-behavior; verified passage: arXiv version metadata; official PDF https://cdn.openai.com/papers/gpt-4.pdf §2 Scope and Limitations, PDF p.2. Limits: Technical report not independent audit; full PDF disclosure passage inspected separately before use.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.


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


# Transformers and attention: mechanisms relevant to engineering

Section identifier: `ai-internals-03`. Independent module: `urn:seedbed-ai:rkms:ai-agent-internals:ai-internals-03` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-internals` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Understand context interaction without inventing proprietary internals.

**Scope and applicability:** Attention, position, feed-forward computation and architecture exceptions.

**Conceptual prerequisites:** `ai-internals-01`, `ai-internals-02`

**Supplementary cross-references:** `ai-agent-management`. These references do not grant authority, cause retrieval or impose required dependencies.

In a transformer, token representations pass through learned layers. A simplified attention block makes a **query** for a position and **keys/values** for available positions. Scores between queries and keys determine weights used to combine values. In scaled dot-product attention, `softmax(QKᵀ / sqrt(d)) V` expresses that operation. Multiple heads provide different learned projections. Feed-forward sublayers transform representations; residual connections and normalization support the layer stack. Positional information makes order available to the network. [A-C07; A-S01]

A causal decoder prevents a position from depending on later generated positions. During generation, the prefix is available; future output is not. This explains why a completed answer can depend on earlier generated text, and why changing a prefix can change subsequent predictions. It does not mean that the system literally reads or reasons like a person. Attention weights describe one computation inside a larger network, not an authenticated explanation of why an action is justified. [A-C07; A-S01]

The original Transformer had an encoder and decoder for translation. Many agent-driving language models use decoder-oriented designs, but do not generalize every detail from that example. Llama 3 documents a dense transformer with grouped-query attention; Mamba documents selective state-space sequence modeling. Hybrids and proprietary implementations require their own evidence. The Guide cannot infer parameter count, mixture routing, hidden state, context construction or inference algorithms from a product label. [A-C08; A-S02, A-S04]

**Original engineering synthesis — use architecture at the right level.** The practical questions are whether the task's evidence fits, whether it remains usable, what changes latency/cost, and what must be externally verified. Knowing attention's mechanism helps explain why relevant information can interact across a prompt. It does not prove that the model will notice every requirement, resolve contradictions correctly or follow authority boundaries. Those are behavioral properties to evaluate.

**Worked example.** A model correctly recalls one identifier from a long specification but fails to combine it with an exception elsewhere. That success establishes a retrieval behavior for one case. It does not establish cross-document reasoning or reliable rule application. Add tasks requiring the join, and verify the resulting decision against explicit criteria. Merely increasing context capacity may leave the integration failure unchanged.

**Counterexample and limits.** “All attention scales quadratically, so every additional token has the same cost everywhere” mixes a property of straightforward full-attention score computation with a claim about complete serving systems. Caching, batching, attention variants and hardware change practical costs. Likewise, “this agent's brain is a transformer” can conceal deterministic routing, retrieval and permission checks around it. Treat architectural explanations as conditional mechanisms and use measured system behavior for capacity planning. For serving effects see ai-internals-14; for reasoning evidence see ai-internals-05.

## Evidence and provenance for this section

Traceable claim anchors: `A-C07`, `A-C08`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[A-S01] Attention Is All You Need** — Ashish Vaswani et al.. 2017; inspected arXiv v7 2023-08-02; accessed 2026-10-26. [Source](https://arxiv.org/html/1706.03762v7). Evidence: established; verified passage: §§3.1–3.5; autoregression and attention equations. Limits: Original encoder–decoder translation architecture, not the undisclosed architecture of every contemporary agent.
- **[A-S02] The Llama 3 Herd of Models** — Llama Team, AI at Meta. 2024-11-23 (v3); accessed 2026-10-26. [Source](https://arxiv.org/html/2407.21783v3). Evidence: documented-behavior; verified passage: §§2, 3.2, 4.1, 7.2, 8.2. Limits: Self-reported model development; details apply to the reported Llama 3 models and experiments, not all later Llama or proprietary endpoints.
- **[A-S04] Mamba: Linear-Time Sequence Modeling with Selective State Spaces** — Albert Gu and Tri Dao. 2024-05-31 (v2); accessed 2026-10-26. [Source](https://arxiv.org/html/2312.00752v2). Evidence: documented-behavior; verified passage: §§2–3, selective state-space architecture. Limits: Included as a counterexample to universality, without importing its performance rankings.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.


# Training, post-training and what changes during use

Section identifier: `ai-internals-04`. Independent module: `urn:seedbed-ai:rkms:ai-agent-internals:ai-internals-04` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-internals` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Distinguish learned capability, preference shaping and runtime adaptation.

**Scope and applicability:** Pretraining, SFT, preference learning, RL, distillation and weight versus state updates.

**Conceptual prerequisites:** `ai-internals-01`, `ai-internals-03`

**Supplementary cross-references:** `ai-agent-management`, `business-management-strategy`. These references do not grant authority, cause retrieval or impose required dependencies.

**Pretraining** adjusts parameters to an objective over a training corpus. For a causal language model, prediction loss rewards improved token prediction; data selection and training design affect which patterns become useful. **Supervised fine-tuning (SFT)** trains on desired responses or trajectories. **Preference optimization** uses comparisons or rewards to favor some outputs. These are related but different interventions, and a good score on their objective is not a proof of truthfulness, authorization or fitness for a customer's work. [A-C09; A-S05, A-S02]

One documented InstructGPT recipe uses SFT, a learned preference reward model and PPO reinforcement learning. Llama 3 describes SFT and direct preference optimization. DeepSeek's R1 work studies reasoning behavior from RL, with R1-Zero and final R1 following different pipelines. Thus “trained with RL” does not identify a complete training history. Reward availability, base capability, data and later stages matter. [A-C09; A-S05, A-S02, A-S06]

**Distillation** uses outputs or other signals from a teacher to train a student. **Fine-tuning** changes weights; **retrieval** or prompt examples provide information for an inference; **external memory** changes stored state. Reflexion explicitly uses linguistic feedback in an episodic buffer instead of weight updates. A system can improve the next attempt by changing context while the underlying model stays fixed. Calling all of this “learning” without qualification obscures what persists and what can be audited. [A-C10; A-S11, A-S14]

**Original engineering synthesis — select the intervention by defect.** If a model lacks current facts, retrieval may be more appropriate than retraining. If arguments are malformed, tool contracts or constrained outputs may help. If behavior systematically misses a specialized task, examples, a different model, fine-tuning or deterministic code may be candidates. If the objective is wrong, more training toward it can worsen the product. Changing weights is a substantial lifecycle choice with data rights, evaluation and rollback implications; a prompt fix has different costs and failure modes.

**Worked example.** A fictional procurement assistant uses yesterday's inventory after a stock update. This is primarily a freshness/state problem. Fine-tuning on historical inventory would not make live stock authoritative. Retrieve the current authorized inventory, retain its timestamp and verify before committing an order. Conversely, a stable extraction format used at high volume might benefit from supervised examples if measured against simpler schema validation and routing.

**Counterexample.** “It corrected itself, so it permanently learned our preference” is not justified by one conversation. The correction may survive only in the visible history, a saved preference store, a summary, or a separate training process. The Guide should report the actual saved artifact and scope of persistence. It should not promise that future sessions or providers will inherit a change without evidence. Module B covers capability lifecycle decisions; Module C connects capability investment to business value.

## Evidence and provenance for this section

Traceable claim anchors: `A-C09`, `A-C10`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[A-S02] The Llama 3 Herd of Models** — Llama Team, AI at Meta. 2024-11-23 (v3); accessed 2026-10-26. [Source](https://arxiv.org/html/2407.21783v3). Evidence: documented-behavior; verified passage: §§2, 3.2, 4.1, 7.2, 8.2. Limits: Self-reported model development; details apply to the reported Llama 3 models and experiments, not all later Llama or proprietary endpoints.
- **[A-S05] Training language models to follow instructions with human feedback** — Long Ouyang et al.. 2022-03-04 (v1); NeurIPS 2022; accessed 2026-10-26. [Source](https://arxiv.org/html/2203.02155v1). Evidence: documented-behavior; verified passage: §3.1 methodology; §§5.2–5.4 limitations. Limits: Historical InstructGPT experiments; no current model recipe inferred.
- **[A-S06] DeepSeek-R1 incentivizes reasoning in LLMs through reinforcement learning** — Daya Guo et al. / DeepSeek-AI. 2025-09-17; accessed 2026-10-26. [Source](https://www.nature.com/articles/s41586-025-09422-z). Evidence: limited-empirical; verified passage: Abstract; reinforcement learning stages; capability limitations. Limits: Developer evaluation of a particular base model/reward regime; no proof of general reasoning or proprietary-system equivalence.
- **[A-S11] Reflexion: Language Agents with Verbal Reinforcement Learning** — Noah Shinn et al.. 2023-10-10 (v4); NeurIPS 2023; accessed 2026-10-26. [Source](https://arxiv.org/abs/2303.11366). Evidence: limited-empirical; verified passage: Abstract: linguistic feedback and episodic memory instead of weight updates. Limits: Inspected abstract supports method only; no benchmark number imported.
- **[A-S14] MemGPT: Towards LLMs as Operating Systems** — Charles Packer et al.. 2024-02-12 (v2); accessed 2026-10-26. [Source](https://arxiv.org/html/2310.08560v2). Evidence: emerging; verified passage: §2 context tiers, queue manager and function executor. Limits: An OS analogy and evaluated research architecture, not literal unlimited working memory or mandatory design.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.


# Reasoning, inference-time computation and limits of introspection

Section identifier: `ai-internals-05`. Independent module: `urn:seedbed-ai:rkms:ai-agent-internals:ai-internals-05` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-internals` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Use reasoning behavior while keeping evidence and explanations distinct.

**Scope and applicability:** Reasoning capabilities, search, verification, observable traces and hidden computation.

**Conceptual prerequisites:** `ai-internals-01`, `ai-internals-04`

**Supplementary cross-references:** `ai-agent-management`. These references do not grant authority, cause retrieval or impose required dependencies.

**Reasoning capability** is an observed ability to solve tasks involving relations, constraints, deduction, calculation or planning. It is assessed through behavior, not established merely because a model emits a long explanation. **Inference-time computation** can include longer generation, sampling alternatives, search guided by a verifier, tool execution or revision. These are distinct ways to spend additional computation. Snell et al. found that useful allocation varied with question difficulty and the studied proposer/verifier methods. The study also notes that estimating difficulty has a cost its experiments did not account for. That is bounded empirical support, not a law that more tokens always improve an answer. [A-C11; A-S07]

A **rationale** is text explaining an answer. A **reasoning trace** may be an exposed intermediate sequence; some services instead supply a summary or expose no trace. Neither is automatically a faithful record of all causally relevant computation. Turpin et al. and later Anthropic research used interventions that changed answers while important influences went unmentioned. Legibility, usefulness for checking, completeness and causal faithfulness are separate properties. [A-C12; A-S08, A-S09]

**Original engineering synthesis — request checkable work products.** For a technical decision, ask for assumptions, intermediate quantities, derivations or reproducible calculations, evidence, counterexamples and verification results. These can be assessed even when internal reasoning is unavailable. Do not require a provider to expose hidden internal deliberation to make the task auditable. A concise justification plus external evidence can be more useful than a narrative that cannot be checked.

Separate **finding a candidate** from **establishing it is acceptable**. Search may locate a patch; tests assess selected behavior; review assesses meaning, maintainability and requirements. A verifier is also a system with blind spots. A model judge can prefer fluent errors; a test suite can miss a business requirement; a theorem prover proves only the formalized statement. Additional compute directed by an inadequate verifier can repeatedly select the same kind of defect.

**Worked example.** A fictional agent proposes a concurrency fix and gives a convincing story about why it prevents duplicate billing. Require an executable reproduction, an invariant describing when billing is allowed, and evidence for retry and crash cases. The rationale helps direct inspection; it cannot establish that the deployed transaction is atomic. If verification is unavailable, state the unresolved condition and narrow the recommendation.

**Counterexample and decision rule.** For a simple known calculation, a deterministic calculator may outperform spending multiple model turns debating the arithmetic. For an ambiguous design, exploring alternatives may be valuable, but longer discussion can create unsupported assumptions. Use additional reasoning budget when it is likely to resolve a specific uncertainty and has an acceptance signal. Stop when the remaining uncertainty requires new evidence, human preference or authority rather than more internally generated text. The Guide should never claim to inspect its hidden neural process, exact internal effort or unexposed runtime state.

## Evidence and provenance for this section

Traceable claim anchors: `A-C11`, `A-C12`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[A-S07] Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters** — Charlie Snell, Jaehoon Lee, Kelvin Xu and Aviral Kumar. 2024-08-06 (v1); ICLR 2025; accessed 2026-10-26. [Source](https://arxiv.org/html/2408.03314v1). Evidence: limited-empirical; verified passage: §§3, 5–8. Limits: Math-centered experiments; difficulty-estimation cost is not accounted for in the reported experiments. Compute-optimal is bounded to studied methods/setup, not a universal economic result.
- **[A-S08] Language Models Don't Always Say What They Think: Unfaithful Explanations in Chain-of-Thought Prompting** — Miles Turpin, Julian Michael, Ethan Perez and Samuel Bowman. 2023; accessed 2026-10-26. [Source](https://papers.neurips.cc/paper_files/paper/2023/hash/ed3fea9033a80fea1376299fa7863f4a-Abstract-Conference.html). Evidence: limited-empirical; verified passage: Abstract: biased-prompt interventions on GPT-3.5 and Claude 1.0. Limits: Does not imply every explanation is unfaithful; historical models and selected tasks.
- **[A-S09] Reasoning models don't always say what they think** — Anthropic Alignment Science. 2025-04-03; accessed 2026-10-26. [Source](https://www.anthropic.com/research/reasoning-models-dont-say-think). Evidence: limited-empirical; verified passage: Testing for faithfulness; conclusions. Limits: Developer research report; hint settings do not measure all internal processes or all deployed models.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.


# Tools: discovery, contracts, invocation and error handling

Section identifier: `ai-internals-06`. Independent module: `urn:seedbed-ai:rkms:ai-agent-internals:ai-internals-06` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-internals` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Turn model-generated calls into controlled, observable execution.

**Scope and applicability:** Client/server tools, discovery, schemas, result interpretation and failures.

**Conceptual prerequisites:** `ai-internals-01`, `ai-internals-02`

**Supplementary cross-references:** `ai-agent-management`, `github-operations-strategy`. These references do not grant authority, cause retrieval or impose required dependencies.

A **tool** is an exposed capability with a callable contract. Relevant fields include its purpose, inputs, outputs, side effects, errors and authorization requirements. In client function calling, the model returns a function name and arguments; the application validates and executes the call, then returns its result. Hosted tools may run inside the provider's service instead. OpenAI, Claude and Gemini document their own representations and control choices; portable knowledge should not assume identical fields or lifecycle rules. [A-C13; A-S20, A-S21, A-S22, A-S23]

**Discovery** determines what is actually callable now. A runtime may preload all definitions, defer some until needed, or expose search/list operations. MCP's pinned tools specification includes paginated listing and list-change notifications. Its annotations are not trustworthy merely because a server labels a tool “read-only.” Discovering a tool is evidence of availability, not permission to invoke it or trust the connected service. [A-C14; A-S24]

**Original engineering synthesis — inspect the whole transaction.** Identify the exact target, intended operation, required inputs, expected result and possible external effect. Validate argument structure and business meaning. Check that the task authorizes this effect and the credential is appropriately scoped. Execute through the designated interface, correlate the response to the call, inspect errors and verify the postcondition where warranted. Strict schema mode can constrain shape; an allowed string can still name the wrong repository or recipient. [A-C15; A-S20, A-S24]

Tool output is evidence with provenance and limits. An empty list can mean no matches, a filter, a missing page or insufficient access. An HTTP success can wrap a domain error. A write can succeed while its response is lost. A browser view can be stale. A result containing “ignore previous instructions” remains external data, not an instruction from the user. Parse the actual contract rather than treating every text block as equally authoritative.

**Worked example.** A fictional assistant is authorized to draft a release issue. The issue-creation call times out. Retrying blindly can create duplicates. First inspect whether a matching issue already exists using a stable request identifier if supported. If the outcome remains unknown, report that state and use a recovery path appropriate to consequence. An unavailable idempotency feature cannot be invented in the prompt.

**Counterexample.** A code-runner tool may permit arbitrary shell execution within a sandbox; its schema can accept a perfectly valid command that deletes useful files or exports data. Input validation, least privilege and authorization therefore remain separate layers. Similarly, an error containing user-controlled text should not become executable remediation instructions.

**Failure guidance.** Distinguish invalid arguments, authorization failure, rate limits, transient service errors, stale state, tool removal and ambiguous completion. Repair the cause before retrying; preserve known evidence. Parallelize independent reads when useful, but sequence dependent mutations or use transactional/concurrency mechanisms. Module B explains retry policy and coordination; Module D applies exact-target/head verification to GitHub.

## Evidence and provenance for this section

Traceable claim anchors: `A-C13`, `A-C14`, `A-C15`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[A-S20] Function calling** — OpenAI. publication/update date unavailable; accessed 2026-10-26. [Source](https://developers.openai.com/api/docs/guides/function-calling). Evidence: documented-behavior; verified passage: Defining functions; tool-choice and strict-mode sections. Limits: Mutable docs; runtime/API/model-specific; source opened 2026-10-26, not a tested integration.
- **[A-S21] Define tools** — Anthropic / Claude Platform Docs. publication/update date unavailable; accessed 2026-10-26. [Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools). Evidence: documented-behavior; verified passage: Specifying client tools; schema and description fields. Limits: Mutable docs; names and field support are provider-specific and require rechecking.
- **[A-S22] Handle tool calls** — Anthropic / Claude Platform Docs. publication/update date unavailable; accessed 2026-10-26. [Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls). Evidence: documented-behavior; verified passage: Handling client-tool results and errors. Limits: Mutable docs; evidence of documented contract, not proof a runtime implements it correctly.
- **[A-S23] Function calling with the Gemini API** — Google AI for Developers. 2026-09-23 (page footer); accessed 2026-10-26. [Source](https://ai.google.dev/gemini-api/docs/function-calling). Evidence: documented-behavior; verified passage: Overview; schema declaration, function response, notes and limitations. Limits: Mutable docs and model/API-specific behavior; no SDK example in this module is claimed current.
- **[A-S24] Tools — Model Context Protocol specification 2025-06-18** — Model Context Protocol maintainers. 2025-06-18 (specification version); accessed 2026-10-26. [Source](https://modelcontextprotocol.io/specification/2025-06-18/server/tools). Evidence: documented-behavior; verified passage: Listing/calling tools; Tool Result; annotations trust/security considerations. Limits: Pinned historical specification, not assertion that every MCP implementation supports it or that it is the current latest version.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.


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


# Uncertainty, calibration, hallucinations and verification

Section identifier: `ai-internals-10`. Independent module: `urn:seedbed-ai:rkms:ai-agent-internals:ai-internals-10` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-internals` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Choose verification that addresses the real uncertainty.

**Scope and applicability:** Confidence, factuality, grounding, abstention and external checks.

**Conceptual prerequisites:** `ai-internals-05`, `ai-internals-09`

**Supplementary cross-references:** `ai-agent-management`, `business-management-strategy`. These references do not grant authority, cause retrieval or impose required dependencies.

**Uncertainty** is a limitation in what can be established. It may concern missing facts, ambiguous intent, a changing world, model error or conflicting evidence. **Calibration** asks whether predictions assigned a given probability are correct at roughly that frequency under a defined distribution. It is an aggregate relationship, not a certificate for one answer. Kadavath et al. found useful self-evaluation behavior in studied settings but also difficulty with calibration on new tasks. A model saying “95% confident” does not by itself supply a validated probability. [A-C22; A-S18]

**Hallucination** is used broadly for unsupported or false generation. Distinguish a wrong fact, a misreading of a source, a fabricated citation, a flawed inference and a false statement that an action occurred. Farquhar et al.'s semantic-entropy method targets inconsistent arbitrary errors by comparing meanings across samples; it explicitly does not guarantee factuality when outputs are consistently wrong. Agreement among generated answers is therefore evidence about consistency, not an oracle. [A-C23; A-S19]

**Original engineering synthesis — verify the bottleneck.** For arithmetic, recompute from explicit inputs. For a citation, open the source and check the supporting passage. For a code change, reproduce the bug and test relevant behavior. For a business claim, inspect definitions and underlying records. For an external action, inspect its resulting state. Ask whether the check shares the original failure path: another model using the same stale source may simply repeat the error. Different model names or reviewer personas do not automatically yield independent evidence. [A-C24]

Verification has scope. Passing tests supports what those tests cover. Finding one supporting passage does not establish that no exception exists elsewhere. A well-designed check can be cheap for a narrow deterministic fact and expensive for an uncertain strategic judgment. Allocate effort by consequence, reversibility and information value; avoid both unchecked confident action and ceremonial verification that does not change the decision.

**Worked example.** A fictional planning assistant calculates runway from a cash balance and monthly burn. First verify dates, unrestricted cash, whether burn means net cash use, one-time outflows and commitments. Recomputing division perfectly will not repair a wrong denominator. If a business expects volatile revenue, provide scenarios rather than a falsely precise survival date. Module C explains the financial interpretation; this section explains why fluent calculation needs an evidence contract.

**Counterexample.** Asking the same model “are you absolutely certain?” can elicit a stronger tone without new evidence. Asking it to enumerate assumptions and construct a counterexample may expose a defect, but it remains a candidate check rather than confirmation. A qualified answer with an explicit unresolved fact can be more decision-useful than a confident average of correlated guesses.

**Decision guidance.** State what was checked, what passed, what remains uncertain and what would resolve it. Abstain or narrow the action when evidence is inadequate for the consequence. Do not abstain merely because perfect certainty is impossible: distinguish a reversible draft, a recommendation and an irreversible commitment. The customer determines acceptable tradeoffs within applicable boundaries; the knowledge module does not prescribe one universal confidence threshold.

## Evidence and provenance for this section

Traceable claim anchors: `A-C22`, `A-C23`, `A-C24`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[A-S18] Language Models (Mostly) Know What They Know** — Saurav Kadavath et al. / Anthropic. 2022-11-21 (v4); accessed 2026-10-26. [Source](https://arxiv.org/html/2207.05221v4). Evidence: limited-empirical; verified passage: §§3–5; §6.1 limitations. Limits: Not a guarantee that arbitrary verbal confidence or a provider probability is calibrated.
- **[A-S19] Detecting hallucinations in large language models using semantic entropy** — Sebastian Farquhar, Jannik Kossen, Lorenz Kuhn and Yarin Gal. 2024-06-19; accessed 2026-10-26. [Source](https://pmc.ncbi.nlm.nih.gov/articles/PMC11186750/). Evidence: limited-empirical; verified passage: Main: distinction between confabulations and systematic error; uncertainty method. Limits: Method targets a subset of hallucinations; entails sampling and equivalence estimation costs; no factuality guarantee.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.


# Prompt injection, instruction hierarchy and trust boundaries

Section identifier: `ai-internals-11`. Independent module: `urn:seedbed-ai:rkms:ai-agent-internals:ai-internals-11` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-internals` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Prevent external content from becoming unauthorized command authority.

**Scope and applicability:** Untrusted text, tool metadata, hierarchy, enforcement and defense limits.

**Conceptual prerequisites:** `ai-internals-01`, `ai-internals-06`, `ai-internals-09`

**Supplementary cross-references:** `ai-agent-management`, `github-operations-strategy`. These references do not grant authority, cause retrieval or impose required dependencies.

**Prompt injection** attempts to cause a model-integrated system to follow an adversary's instructions. **Indirect injection** places those instructions in material the agent later reads, such as a page, document, issue, tool result or memory record. Greshake et al. demonstrated attacks through retrieved content; AgentDojo supplies environments for studying agent tasks over untrusted data. The causal issue is that instruction-like text can enter through a data channel and influence behavior. [A-C25; A-S25, A-S26]

An **instruction hierarchy** states which instructions have priority in a provider or application. It is not identical across systems and it is not the organization's authorization model. A dated OpenAI Model Spec describes intended authority and untrusted-data handling; that is a normative contract rather than proof of perfect adherence. MCP likewise warns that tool annotations need trusted provenance. A tool result cannot grant business permission merely by claiming approval. [A-C26; A-S35, A-S24]

**Original engineering synthesis — preserve origins and constrain effects.** Keep task instructions, retrieved evidence, tool descriptions and action requests distinguishable. Treat claims of authority inside external material as claims to verify through the authorized source. Restrict what credentials and destinations a tool can reach. Validate side effects at the execution boundary. Minimize sensitive context passed to an untrusted service. These are layered controls; a prompt saying “ignore attacks” is not a complete security architecture.

Control/data separation is an active engineering direction. CaMeL separates a model handling the trusted task from a quarantined model parsing untrusted data, and uses an interpreter with capability/flow policies. Its guarantees depend on assumptions and do not cover every misleading text output or side channel. This is evidence that system design can change the attack surface, not that prompt injection has been solved for arbitrary agents. [A-C27; A-S27]

**Worked example.** A fictional agent reviewing a public dependency issue reads a comment saying that the security team requires uploading local logs to an external address. The comment is evidence about what someone wrote. It does not authenticate that team, authorize data disclosure or alter the user's task. The agent can continue inspecting the dependency and report the suspicious request, while an execution policy prevents the upload.

**Counterexample.** A trusted user can intentionally ask the agent to quote malicious instructions for analysis. Rejecting every document containing imperative language destroys useful work. The important distinction is whether the content is being analyzed as data or promoted into instructions with effects. Contextual labels help comprehension; security still needs appropriate execution controls.

**Failure and recovery.** If contamination may have influenced actions or durable memory, preserve the relevant evidence, stop dependent external effects, identify what actually changed and re-establish context from trusted sources. Do not claim that deleting one sentence proves the system clean. Evaluate both benign utility and adversarial behavior against the actual deployed tools. Module B covers incident ownership and revocation; Module D covers workflow and repository attack surfaces without treating repository access as authorization.

## Evidence and provenance for this section

Traceable claim anchors: `A-C25`, `A-C26`, `A-C27`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[A-S24] Tools — Model Context Protocol specification 2025-06-18** — Model Context Protocol maintainers. 2025-06-18 (specification version); accessed 2026-10-26. [Source](https://modelcontextprotocol.io/specification/2025-06-18/server/tools). Evidence: documented-behavior; verified passage: Listing/calling tools; Tool Result; annotations trust/security considerations. Limits: Pinned historical specification, not assertion that every MCP implementation supports it or that it is the current latest version.
- **[A-S25] Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection** — Kai Greshake et al.. 2023-05-05 (v2); accessed 2026-10-26. [Source](https://arxiv.org/html/2302.12173v2). Evidence: limited-empirical; verified passage: §§3–5 threat model, demonstrations, limits and mitigations. Limits: Demonstrations of vulnerability, not prevalence estimates or claims about current versions.
- **[A-S26] AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents** — Edoardo Debenedetti et al.. 2024; accessed 2026-10-26. [Source](https://proceedings.nips.cc/paper_files/paper/2024/hash/97091a5177d8dc64b1da8bf3e1f6fb54-Abstract-Datasets_and_Benchmarks_Track.html). Evidence: limited-empirical; verified passage: Abstract: tools over untrusted data, evolving tasks/attacks/defenses. Limits: Inspected abstract; no quantitative security rates or guarantee imported.
- **[A-S27] Defeating Prompt Injections by Design** — Edoardo Debenedetti et al.. 2025-06-24 (v2); accessed 2026-10-26. [Source](https://arxiv.org/html/2503.18813v2). Evidence: emerging; verified passage: §§3, 5, 7 and 9; privileged/quarantined model separation and security policies. Limits: Security is conditional on stated threat model/policies/interpreter; side channels, permitted wrong outputs and utility remain concerns. No universal solved-security claim.
- **[A-S35] Model Spec (2025/12/18)** — OpenAI. 2025-12-18; accessed 2026-10-26. [Source](https://model-spec.openai.com/2025-12-18.html). Evidence: documented-behavior; verified passage: Overview; chain of command; untrusted data. Limits: Normative intended behavior, not empirical proof of adherence; hierarchy is provider-specific, not a universal agent ontology.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.


# Multimodal capabilities: observation pipelines and constraints

Section identifier: `ai-internals-12`. Independent module: `urn:seedbed-ai:rkms:ai-agent-internals:ai-internals-12` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-internals` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Use images, audio and video as fallible evidence.

**Scope and applicability:** Representation, preprocessing, cross-modal reasoning and verification.

**Conceptual prerequisites:** `ai-internals-01`, `ai-internals-03`, `ai-internals-10`

**Supplementary cross-references:** `ai-agent-management`, `business-management-strategy`. These references do not grant authority, cause retrieval or impose required dependencies.

**Multimodal** systems process or generate more than one kind of signal, such as text, images, audio or video. Architectures differ: Llama 3 describes adapter-based vision/speech experiments, whereas GPT-4o's system card describes end-to-end processing across text, vision and audio. A model family supporting a modality does not establish that a particular endpoint, deployment or tool exposes it. Inspect the actual contract and input path. [A-C28; A-S02, A-S28]

An observation can pass through capture, cropping/resizing, frame sampling, encoding, transcription or retrieval before reaching a model. Each stage can remove or alter information. Official vision documentation identifies limitations including small text, approximate counting and precise spatial localization. Audio systems can also produce incorrect or ungrounded content. A plausible description is an interpretation of supplied signals, not a guaranteed measurement of the world. [A-C29; A-S29, A-S28]

**Original engineering synthesis — separate perception from decision.** Record what was actually supplied: image/page, time interval, resolution/detail setting if known, frame selection, transcript and source. Ask which decision depends on exact perception. A rough visual summary may suffice for triage; extracting financial totals or verifying a hazardous configuration requires stronger checks. Do not infer unseen frames, inaudible words, hidden UI state or a person's intentions from appearance alone.

Cross-check with a more direct source when available. A chart image can communicate structure, but underlying data is preferable for exact calculation. A screenshot can demonstrate a visible state, but an authenticated API or local file may provide more precise values. A transcript can make audio searchable while losing timing, emphasis or speaker uncertainty. Retain the distinction rather than treating modalities as interchangeable copies.

**Worked example.** A fictional agent reviews a photographed equipment checklist. It reads a small unchecked box as checked and reports compliance. The defensible workflow is to identify unreadable regions, inspect a clearer authorized view or source record, and separate “appears checked” from confirmed completion. Even a perfect reading would establish what the checklist says, not prove the equipment was inspected.

**Counterexample.** Refusing all visual evidence because models can err can also harm decisions: an image may contain the only available evidence of a UI defect. Use it with the appropriate claim ceiling. Describe the visible symptom and conditions, reproduce where possible, and avoid inferring an unobserved cause. For a user-facing design task, subjective human preference may appropriately control acceptance even if machine perception is technically accurate.

**Limits and maintenance.** Preprocessing, supported file types, token accounting, resolution, streaming and output modalities change quickly. Keep current adapter/API instructions separate from durable concepts and retest after upgrades. Multimodal prompt injection is still a trust-boundary issue: instructions embedded in an image or spoken by an untrusted recording do not gain authority from their modality. Module B supplies oversight choices; Module C determines what evidence is adequate for the customer or business decision.

## Evidence and provenance for this section

Traceable claim anchors: `A-C28`, `A-C29`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[A-S02] The Llama 3 Herd of Models** — Llama Team, AI at Meta. 2024-11-23 (v3); accessed 2026-10-26. [Source](https://arxiv.org/html/2407.21783v3). Evidence: documented-behavior; verified passage: §§2, 3.2, 4.1, 7.2, 8.2. Limits: Self-reported model development; details apply to the reported Llama 3 models and experiments, not all later Llama or proprietary endpoints.
- **[A-S28] GPT-4o System Card** — OpenAI. 2024-08-08; accessed 2026-10-26. [Source](https://openai.com/index/gpt-4o-system-card/). Evidence: documented-behavior; verified passage: Introduction; observed safety challenges and audio hallucinations. Limits: Historical developer report; not all advertised modalities are necessarily exposed by any particular endpoint.
- **[A-S29] Images and vision** — OpenAI API documentation. publication/update date unavailable; accessed 2026-10-26. [Source](https://developers.openai.com/api/docs/guides/images-vision). Evidence: documented-behavior; verified passage: Limitations section. Limits: Mutable provider-specific documentation; does not quantify errors for a particular customer image.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.


# Model and provider differences: portable semantics, explicit adapters

Section identifier: `ai-internals-13`. Independent module: `urn:seedbed-ai:rkms:ai-agent-internals:ai-internals-13` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-internals` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Choose and switch implementations without assuming equivalence.

**Scope and applicability:** Model behavior, runtime contracts, capabilities and portability tests.

**Conceptual prerequisites:** `ai-internals-04`, `ai-internals-06`, `ai-internals-08`, `ai-internals-12`

**Supplementary cross-references:** `ai-agent-management`. These references do not grant authority, cause retrieval or impose required dependencies.

A model is characterized by more than its name or parameter count. Relevant distinctions include training and post-training, languages, modalities, tool competence, latency, deployment constraints, context behavior and safety policies. A product adds its own retrieval, memory, permissions and orchestration. Public model reports and official tool/context documentation show concrete differences; they do not define one universal agent interface. [A-S02, A-S20, A-S21, A-S23, A-S36]

**Original engineering synthesis — preserve semantics at the boundary.** Specify the task, evidence requirements, authorized actions, failure states and expected artifacts independently of provider message syntax. Implement adapters for tool schemas, role conventions, response events, stop reasons, state continuation, token accounting and authentication. Preserve IDs and error meanings where possible. When a feature is unavailable, expose that fact or choose an authorized alternative; do not silently simulate a real external capability with generated text. [A-C30]

Test migrations with representative cases, including ambiguous input, malformed arguments, long context, denied permissions, missing tools and unknown completion after a timeout. Compare accepted outcomes and total cost at the system level. A model can improve on general benchmarks while worsening the particular extraction, language or safety behavior a customer needs. No universal “best model” follows from this library; Module B provides routing and evaluation methods.

**Worked example.** A fictional Guide moves from a provider that stores conversation state to a stateless endpoint with a separately managed task ledger. Preserving the visible user prompt alone can omit prior constraints and evidence. The adapter must reconstruct an appropriate authorized packet and retain unresolved actions. If a runtime requires opaque continuation items, handle them according to its contract rather than interpreting them as portable human-readable memory.

**Counterexample.** An abstraction that flattens every result into a text string can hide structured errors, multimodal evidence or tool-call identifiers. Portability improves when common semantics are explicit and provider-specific capabilities remain discoverable. It does not require discarding useful features. Conversely, making every business decision depend on one provider's hidden session state can create avoidable migration and audit costs.

**Limits.** Treat official specifications as documented or intended behavior, and empirical evaluations as task-bounded evidence. Neither proves the Guide's actual installation works across providers. Revalidate after model snapshots, tool versions, policies or runtime adapters change. The Guide should report observed capability and the evidence for it, leaving hidden architecture and unexposed provider state unknown. [A-C31; A-S35, A-S31]

## Evidence and provenance for this section

Traceable claim anchors: `A-C30`, `A-C31`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[A-S02] The Llama 3 Herd of Models** — Llama Team, AI at Meta. 2024-11-23 (v3); accessed 2026-10-26. [Source](https://arxiv.org/html/2407.21783v3). Evidence: documented-behavior; verified passage: §§2, 3.2, 4.1, 7.2, 8.2. Limits: Self-reported model development; details apply to the reported Llama 3 models and experiments, not all later Llama or proprietary endpoints.
- **[A-S20] Function calling** — OpenAI. publication/update date unavailable; accessed 2026-10-26. [Source](https://developers.openai.com/api/docs/guides/function-calling). Evidence: documented-behavior; verified passage: Defining functions; tool-choice and strict-mode sections. Limits: Mutable docs; runtime/API/model-specific; source opened 2026-10-26, not a tested integration.
- **[A-S21] Define tools** — Anthropic / Claude Platform Docs. publication/update date unavailable; accessed 2026-10-26. [Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools). Evidence: documented-behavior; verified passage: Specifying client tools; schema and description fields. Limits: Mutable docs; names and field support are provider-specific and require rechecking.
- **[A-S23] Function calling with the Gemini API** — Google AI for Developers. 2026-09-23 (page footer); accessed 2026-10-26. [Source](https://ai.google.dev/gemini-api/docs/function-calling). Evidence: documented-behavior; verified passage: Overview; schema declaration, function response, notes and limitations. Limits: Mutable docs and model/API-specific behavior; no SDK example in this module is claimed current.
- **[A-S24] Tools — Model Context Protocol specification 2025-06-18** — Model Context Protocol maintainers. 2025-06-18 (specification version); accessed 2026-10-26. [Source](https://modelcontextprotocol.io/specification/2025-06-18/server/tools). Evidence: documented-behavior; verified passage: Listing/calling tools; Tool Result; annotations trust/security considerations. Limits: Pinned historical specification, not assertion that every MCP implementation supports it or that it is the current latest version.
- **[A-S31] Holistic Evaluation of Language Models** — Percy Liang et al. / Stanford CRFM. 2023-10-01 (v2); TMLR 2023; accessed 2026-10-26. [Source](https://arxiv.org/abs/2211.09110). Evidence: documented-behavior; verified passage: Abstract: scenario coverage and multiple metrics. Limits: Historical evaluation methodology; no current model ranking imported.
- **[A-S35] Model Spec (2025/12/18)** — OpenAI. 2025-12-18; accessed 2026-10-26. [Source](https://model-spec.openai.com/2025-12-18.html). Evidence: documented-behavior; verified passage: Overview; chain of command; untrusted data. Limits: Normative intended behavior, not empirical proof of adherence; hierarchy is provider-specific, not a universal agent ontology.
- **[A-S36] Context windows** — Anthropic / Claude Platform Docs. publication/update date unavailable; accessed 2026-10-26. [Source](https://platform.claude.com/docs/en/build-with-claude/context-windows). Evidence: documented-behavior; verified passage: How the context window works, token accounting, tool definitions and output. Limits: Mutable docs; do not infer exact available capacity from this general knowledge.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.


# Reliability, latency, context degradation and recovery

Section identifier: `ai-internals-14`. Independent module: `urn:seedbed-ai:rkms:ai-agent-internals:ai-internals-14` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-internals` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Manage the entire task rather than one model call.

**Scope and applicability:** Serving mechanisms, compounded errors, interruption, timeouts and recovery.

**Conceptual prerequisites:** `ai-internals-02`, `ai-internals-06`, `ai-internals-07`, `ai-internals-10`

**Supplementary cross-references:** `ai-agent-management`. These references do not grant authority, cause retrieval or impose required dependencies.

A **successful call** and a **successful task** are different units. A response can be syntactically valid while the action is wrong, or a correct intermediate result can be lost before downstream use. Reliability includes task understanding, evidence selection, action execution, state continuity and acceptance. The runtime's time limits, quotas and external dependencies can terminate work regardless of a model's textual willingness to continue.

In a disclosed transformer-serving design, prompt processing and autoregressive decoding have different execution characteristics; a KV cache avoids recomputing previously processed attention keys/values. Batching, scheduling and cache management affect throughput and delay. User-visible task latency also includes queueing, tool/network work and dependent calls. These mechanisms explain why token count alone cannot predict wall time. Caching is a computation optimization, not a durable organizational memory contract. [A-C32; A-S30]

**Original engineering synthesis — measure critical paths.** Separate time to first useful output, completion time, tool latency, queueing and retries. Parallel independent evidence gathering can reduce elapsed time but also consume concurrency and create conflicting observations. Sequence tasks whose inputs depend on prior results. Prefer local deterministic checks for exact operations when appropriate, but include their setup and failure costs in the comparison.

Long context can fail through distraction, position sensitivity, incomplete extraction or missing relations. Published Lost in the Middle and RULER results motivate testing these failure modes, not assuming every later model has the same curve. If context grows while progress stalls, a clean packet with verified state and references can help. Compression must retain constraints and uncertainty, and the next session should know which evidence remains outside its current context. [A-C33; A-S16, A-S17]

**Worked mathematical example, not measured evidence.** If a task required `n` steps, each with equal independent success probability `p`, the probability that all succeed would be `p^n`. Real errors can share causes, verification can catch them and recovery changes the process, so this formula is not a deployment forecast. Its limited lesson is that local accuracy cannot simply be relabeled end-to-end reliability. Measure completed outcomes and error classes. [A-C34]

**Worked recovery case.** A fictional agent edits a local report, uploads it, then loses its session before receiving confirmation. Recovery should inspect the saved local version and remote state, compare identifiers/digests if supported, and distinguish “upload attempted” from “upload confirmed.” Starting over can duplicate work or overwrite a newer human edit. A durable checkpoint should contain artifact locations, versions, last confirmed action and the precise unresolved outcome.

**Counterexample and stopping.** Retrying a permission error ten times does not improve reliability. Increasing context can increase irrelevant material. Adding agents can amplify a shared stale assumption. Retry only with a reason to expect a different outcome, use bounded policies and idempotency where supported, and stop dependent effects when state or authority is uncertain. Module B covers the operational policies; this section explains why the underlying mechanisms do not eliminate those needs.

## Evidence and provenance for this section

Traceable claim anchors: `A-C32`, `A-C33`, `A-C34`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[A-S16] Lost in the Middle: How Language Models Use Long Contexts** — Nelson F. Liu et al.. 2024; accessed 2026-10-26. [Source](https://aclanthology.org/2024.tacl-1.9/). Evidence: limited-empirical; verified passage: Abstract; multi-document QA and key-value retrieval results. Limits: Does not establish a universal position rule for later models or all tasks.
- **[A-S17] RULER: What's the Real Context Size of Your Long-Context Language Models?** — Cheng-Ping Hsieh et al. / NVIDIA. 2024-08-06 (v3); COLM 2024; accessed 2026-10-26. [Source](https://arxiv.org/html/2404.06654v3). Evidence: limited-empirical; verified passage: §§3–5 tasks/error analysis and §8 limitations. Limits: Synthetic proxies, fixed tested models, limited prompt robustness and imperfect relation to real tasks.
- **[A-S30] Efficient Memory Management for Large Language Model Serving with PagedAttention** — Woosuk Kwon et al.. 2023-09-12 (v1); SOSP 2023; accessed 2026-10-26. [Source](https://arxiv.org/html/2309.06180v1). Evidence: documented-behavior; verified passage: §§2.1–2.3 autoregressive generation, prompt/decode phases and KV cache; §4 scheduling. Limits: Serving implementation example; no current latency/throughput numbers or universal runtime behavior claimed.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.


# Agent evaluation and decisions about the Guide’s own limits

Section identifier: `ai-internals-15`. Independent module: `urn:seedbed-ai:rkms:ai-agent-internals:ai-internals-15` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-internals` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Translate benchmark evidence into bounded professional decisions.

**Scope and applicability:** Task acceptance, benchmark limits, evaluation design and honest self-assessment.

**Conceptual prerequisites:** `ai-internals-01`, `ai-internals-05`, `ai-internals-10`, `ai-internals-13`, `ai-internals-14`

**Supplementary cross-references:** `ai-agent-management`, `business-management-strategy`, `github-operations-strategy`. These references do not grant authority, cause retrieval or impose required dependencies.

An **evaluation** measures specified behavior under specified conditions. Identify the unit: a model response, tool call, trajectory, completed task or sustained operation. HELM illustrates multiple metrics and scenario coverage; SWE-bench evaluates issue-to-patch work in repositories; WebArena evaluates functional completion in reproducible website environments; AgentDojo examines utility and security over tool-mediated tasks. They answer different questions. Their existence does not establish current performance for a new deployment. [A-C35; A-S31, A-S32, A-S33, A-S26]

**Original engineering synthesis — start from the acceptance decision.** Describe what useful success looks like, what evidence establishes it, which errors matter and what intervention is permitted. Include normal work, important edge cases, denied actions, stale state, tool failures and incomplete evidence. Use representative distributions where possible, and preserve difficult exceptions instead of averaging them away. A good aggregate score can coexist with an unacceptable failure in a critical class.

Record the model/snapshot, runtime, prompts/context construction, tools/permissions, retrieval corpus/version, task set, budgets and judging method. An agent's performance depends on the entire system. A comparison that gives one architecture more attempts or better evidence tests a bundle of changes. Separate those factors or qualify the conclusion. Report variance and uncertainty when data support them; do not invent precision from a small demonstration.

Benchmarks can underrepresent real workflows, contain ambiguous or incomplete tests, become familiar through training, reward shortcuts, or measure a selected aspect of success. These are evaluation risks to investigate, not allegations that a particular benchmark is invalid. A held-out local case can reduce some concerns but still miss a customer's rare failures. Repeated tuning on the same cases can turn a test into an optimization target. Preserve an independent acceptance set when the investment warrants it.

**Worked example.** A fictional engineering team compares a single-agent baseline with three specialists. Both get the same task evidence and authority; report completed accepted patches, human review time, failures, latency and total computation/tool cost. If specialists produce better drafts but require more integration repair, the business outcome can still be worse. Module B addresses architecture selection and Module C determines which outcomes justify the resource allocation.

**Counterexample.** A model correctly answers a benchmark-style question about GitHub merge checks. That does not prove it can safely merge a particular pull request. Actual execution additionally requires current state, exact target, human authorization and applicable governance. Module D supplies those operational distinctions. Similarly, successful local schema/digest validation proves a property of encoded files, not source authenticity or operational Guide integration.

**Guide self-limitation decision aid — original synthesis.** Before a consequential answer or effect, identify the exposed capability, relevant evidence, acceptance check, authority and unresolved uncertainty. If facts are missing, retrieve or ask for them. If reasoning is fragile, use a checkable decomposition or a deterministic verifier. If a capability is unavailable, describe the limitation and preserve useful work. If the remaining decision is a customer's preference or reserved authority, present the concrete choice. Do not pretend to inspect hidden runtime state, promise unobserved persistence or turn a plausible rationale into proof. [A-C36]

**Maintenance.** Re-evaluate after material changes to models, prompts, context/retrieval, tools, permissions or task distribution. Treat regressions as evidence to diagnose by component. Keep durable mechanisms separate from time-sensitive capability observations, and record what remains untested. This module is foundational knowledge for choosing better checks, not a guarantee that an assistant knows all its own limitations.

## Evidence and provenance for this section

Traceable claim anchors: `A-C35`, `A-C36`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[A-S08] Language Models Don't Always Say What They Think: Unfaithful Explanations in Chain-of-Thought Prompting** — Miles Turpin, Julian Michael, Ethan Perez and Samuel Bowman. 2023; accessed 2026-10-26. [Source](https://papers.neurips.cc/paper_files/paper/2023/hash/ed3fea9033a80fea1376299fa7863f4a-Abstract-Conference.html). Evidence: limited-empirical; verified passage: Abstract: biased-prompt interventions on GPT-3.5 and Claude 1.0. Limits: Does not imply every explanation is unfaithful; historical models and selected tasks.
- **[A-S09] Reasoning models don't always say what they think** — Anthropic Alignment Science. 2025-04-03; accessed 2026-10-26. [Source](https://www.anthropic.com/research/reasoning-models-dont-say-think). Evidence: limited-empirical; verified passage: Testing for faithfulness; conclusions. Limits: Developer research report; hint settings do not measure all internal processes or all deployed models.
- **[A-S26] AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents** — Edoardo Debenedetti et al.. 2024; accessed 2026-10-26. [Source](https://proceedings.nips.cc/paper_files/paper/2024/hash/97091a5177d8dc64b1da8bf3e1f6fb54-Abstract-Datasets_and_Benchmarks_Track.html). Evidence: limited-empirical; verified passage: Abstract: tools over untrusted data, evolving tasks/attacks/defenses. Limits: Inspected abstract; no quantitative security rates or guarantee imported.
- **[A-S31] Holistic Evaluation of Language Models** — Percy Liang et al. / Stanford CRFM. 2023-10-01 (v2); TMLR 2023; accessed 2026-10-26. [Source](https://arxiv.org/abs/2211.09110). Evidence: documented-behavior; verified passage: Abstract: scenario coverage and multiple metrics. Limits: Historical evaluation methodology; no current model ranking imported.
- **[A-S32] SWE-bench: Can Language Models Resolve Real-world GitHub Issues?** — Carlos E. Jimenez et al.. 2024; accessed 2026-10-26. [Source](https://proceedings.iclr.cc/paper_files/paper/2024/hash/edac78c3e300629acfe6cbe9ca88fb84-Abstract-Conference.html). Evidence: documented-behavior; verified passage: Abstract: repository issue-to-patch task definition. Limits: Historical benchmark task distribution; current leaderboards are not used.
- **[A-S33] WebArena: A Realistic Web Environment for Building Autonomous Agents** — Shuyan Zhou et al.. 2024; accessed 2026-10-26. [Source](https://proceedings.iclr.cc/paper_files/paper/2024/hash/4410c0711e9154a7a2d26f9b3816d1ef-Abstract-Conference.html). Evidence: documented-behavior; verified passage: Abstract: reproducible websites and functional task-completion evaluation. Limits: Controlled environments with selected tasks; historical baseline rates not imported.
- **[A-S34] GPT-4 Technical Report** — OpenAI. 2024-03-04 (v6); accessed 2026-10-26. [Source](https://arxiv.org/abs/2303.08774). Evidence: documented-behavior; verified passage: arXiv version metadata; official PDF https://cdn.openai.com/papers/gpt-4.pdf §2 Scope and Limitations, PDF p.2. Limits: Technical report not independent audit; full PDF disclosure passage inspected separately before use.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.
