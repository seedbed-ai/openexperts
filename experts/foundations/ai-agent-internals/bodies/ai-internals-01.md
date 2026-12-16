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
