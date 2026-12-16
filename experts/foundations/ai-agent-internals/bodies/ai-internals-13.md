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
