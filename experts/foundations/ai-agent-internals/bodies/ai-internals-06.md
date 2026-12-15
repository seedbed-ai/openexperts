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
