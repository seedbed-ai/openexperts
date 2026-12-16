# Documentation, organizational knowledge and discoverability

Section identifier: `github-12`. Independent module: `urn:seedbed-ai:rkms:github-operations-strategy:github-12` version `0.1.0`. Part of `urn:seedbed-ai:rkms:github-operations-strategy` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Use repositories to preserve reusable context while keeping discussion and policy intelligible.

**Scope and applicability:** Provider-neutral engineering guidance with explicitly marked GitHub.com implementation behavior; conditional advice, not delegated authority.

**Conceptual prerequisites:** `github-04`

**Supplementary cross-references:** `ai-agent-internals`, `ai-agent-management`, `business-management-strategy`. These references do not grant authority, cause retrieval or impose required dependencies.

**Documented affordances.** GitHub recommends repository documentation such as a README and supports work views linked to issues and pull requests. Open Source Guides advises maintainers to document project purpose, contribution expectations and capacity, and to mark outdated guidance. These are operational recommendations, not controlled evidence that one documentation layout maximizes productivity. [D-S04, D-S05, D-S33]

**Original synthesis: assign information a role.** A README answers “what is this and where do I start?” Reference material describes stable interfaces. A runbook supports a known operational situation. A decision record preserves the choice, alternatives, evidence and assumptions. An issue coordinates a current problem. A knowledge module explains reusable mechanisms and conditional guidance. Mixing these roles creates either a huge unreadable file or scattered fragments that require the reader to reconstruct causality from history.

Use stable identifiers and precise headings for durable material, with a small index linking the authoritative version. Put enough context in a retrieved section to prevent a narrow answer from omitting a critical boundary. For example, a token-creation page should link directly to authority and revocation guidance, not require reading an entire operations manual first. Cross-references should point to specific concepts and versions when compatibility matters. Generated indexes and link validation can reduce maintenance work, but an index cannot determine that a technically correct page remains the right policy.

**Decision guidance — heuristic.** Store material where its users can access, review and maintain it. GitHub can be useful when changes benefit from diff review and version history. A collaborative document may suit live coauthoring; a database may suit structured records; a confidential case system may suit regulated personal data. Do not put customer secrets or employee records in Git merely to make an agent's context convenient. Retrieval convenience does not override access and retention requirements.

**Worked example.** A fictional distributed team keeps a concise integration decision in `decisions/`, a setup reference in `docs/`, and the open migration task in an issue. The issue links the decision and test evidence. An assistant retrieving the decision can see the chosen interface and its assumptions without reading every comment. When the assumptions change, a superseding decision preserves the old rationale and explains the new one. A customer may use a different storage system with equivalent identifiers and provenance.

**Failure modes.** Old comments can look authoritative because they are detailed. An attractive diagram can survive after the implementation changes. An agent can produce a plausible summary that drops dissent or expiration conditions. Preserve provenance, distinguish proposals from adopted policy, and make replacement or uncertainty visible. Do not place instructions in retrieved knowledge that claim authority over the assistant's higher-priority task or customer authorization. For memory and retrieval limitations, consult ai-agent-internals; for organizational learning and handoff consumption, consult ai-agent-management.

## Evidence and provenance for this section

Traceable claim anchors: `D-C04`, `D-C06`, `D-C46`, `D-C58`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[D-S04] Best practices for repositories** — GitHub. publication/update date unavailable; accessed 2026-10-26. [Source](https://docs.github.com/en/repositories/creating-and-managing-repositories/best-practices-for-repositories). Evidence: heuristic; verified passage: Create a README file; Secure your repository. Limits: Publisher recommendations, not a controlled study of repository design or documentation productivity.
- **[D-S05] About Projects** — GitHub. publication/update date unavailable; accessed 2026-10-26. [Source](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects). Evidence: documented-behavior; verified passage: About Projects; Staying up-to-date; Adding metadata; Automating projects, lines 29–65. Limits: Describes documented GitHub.com behavior or recommendations as accessed; availability, defaults and interfaces may differ by plan, repository, policy, host or Enterprise Server release. No live configuration or endpoint behavior independently tested.
- **[D-S33] Best Practices for Maintainers** — GitHub Open Source Guides contributors. publication/update date unavailable; accessed 2026-10-26. [Source](https://opensource.guide/best-practices/). Evidence: heuristic; verified passage: Documenting purpose, capacity and expectations; saying no, lines 18–71. Limits: Experience-based advice and examples, not independent controlled evidence. Recommendations about public communication do not override confidentiality or privacy.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.
