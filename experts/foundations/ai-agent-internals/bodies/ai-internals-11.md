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
