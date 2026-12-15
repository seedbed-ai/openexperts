# Licensing, community governance and private-to-public preparation

Section identifier: `github-13`. Independent module: `urn:seedbed-ai:rkms:github-operations-strategy:github-13` version `0.1.0`. Part of `urn:seedbed-ai:rkms:github-operations-strategy` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Prepare reviewable release choices without assuming public access confers reuse rights or publication authority.

**Scope and applicability:** Provider-neutral engineering guidance with explicitly marked GitHub.com implementation behavior; conditional advice, not delegated authority.

**Conceptual prerequisites:** `github-09`, `github-11`

**Supplementary cross-references:** `business-management-strategy`, `ai-agent-management`, `ai-agent-internals`. These references do not grant authority, cause retrieval or impose required dependencies.

**Documented boundaries.** Publicly visible source is not automatically open source. GitHub explains that a repository without a license retains default copyright restrictions, while its terms provide platform-specific viewing and forking rights. License detection is an informational mechanism, not legal clearance. Selecting a license requires rights to license the material and consideration of dependencies and contributions; obtain appropriate legal advice where the choice is consequential. [D-S25]

Changing a private repository to public exposes more than its latest source tree. Current GitHub guidance explicitly includes Actions history and logs among public material, and describes changes to fork relationships and available protections. Making a repository private later cannot recall existing local copies or public forks. This makes visibility a substantive publication decision, not a routine metadata edit. [D-S26, D-S25]

**Original synthesis: prepare the exact public surface before seeking publication approval.** Inventory source history, branches and tags, issue and review discussion, artifacts, logs, release assets, packages, documents and linked services that would become accessible. Check confidential data, secrets, personal information, contractual obligations, rights and notices. Rotate exposed credentials as appropriate; deleting the latest file is not remediation for a credential still usable elsewhere. History rewriting has coordination and evidence costs and cannot erase all external copies. [D-S27]

A clean-room release snapshot can sometimes reduce historical exposure, but it changes provenance and may omit contribution history; its suitability depends on rights, user needs and governance. Preserving full history may support accountability but require more cleanup. The organization chooses the tradeoff. An assistant can prepare the inventory, proposed content and validation report within authority; it must not change visibility merely because it has an admin credential or the code passed tests.

**Worked cross-domain scenario.** A fictional cooperative wants to release an internal scheduling library. Business analysis values community collaboration more than maximum growth. The agent-management policy authorizes preparation of a draft release only. An assistant finds real personal information in old test fixtures and an external asset with unclear rights. It replaces fixtures with fictional data in the candidate, identifies history and log exposure for authorized reviewers, and leaves publication pending the appropriate decision. Agent internals explain why model confidence about a familiar-looking license is not a substitute for checking the actual text and provenance.

**Community practice.** State contribution scope, review expectations, support capacity and behavior norms clearly; choose a governance model that fits contributors. Maintainers can decline work outside scope and disclose limited capacity. A code of conduct needs a credible reporting and response route, not merely a copied file. Open Source Guides provides experience-based guidance rather than proof that a particular governance model is universal. [D-S33]

**Limitations.** This section provides engineering preparation, not jurisdiction-specific legal advice or an attestation of rights. Private-to-public operation details are version-sensitive; review current documentation and actual surfaces before an authorized transition.

## Evidence and provenance for this section

Traceable claim anchors: `D-C41`, `D-C42`, `D-C43`, `D-C46`, `D-C59`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[D-S25] Licensing a repository** — GitHub. publication/update date unavailable; accessed 2026-10-26. [Source](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository). Evidence: documented-behavior; verified passage: Choosing a license; public view/fork rights; license detection/disclaimer, lines 38–51 and 94–107. Limits: General publisher legal-information guidance, not jurisdiction-specific legal advice or proof of rights in any repository.
- **[D-S26] Setting repository visibility** — GitHub. publication/update date unavailable; accessed 2026-10-26. [Source](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/managing-repository-settings/setting-repository-visibility). Evidence: documented-behavior; verified passage: Making public and consequences, lines 39–70. Limits: GitHub.com behavior is version- and plan-sensitive. This module does not inventory a live repository’s entire public exposure surface or authorize a visibility change.
- **[D-S27] Removing sensitive data from a repository** — GitHub. publication/update date unavailable; accessed 2026-10-26. [Source](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository). Evidence: documented-behavior; verified passage: Rotate/revoke first; rewrite side effects; surviving clones and references, lines 37–73. Limits: Describes documented GitHub.com behavior or recommendations as accessed; availability, defaults and interfaces may differ by plan, repository, policy, host or Enterprise Server release. No live configuration or endpoint behavior independently tested.
- **[D-S33] Best Practices for Maintainers** — GitHub Open Source Guides contributors. publication/update date unavailable; accessed 2026-10-26. [Source](https://opensource.guide/best-practices/). Evidence: heuristic; verified passage: Documenting purpose, capacity and expectations; saying no, lines 18–71. Limits: Experience-based advice and examples, not independent controlled evidence. Recommendations about public communication do not override confidentiality or privacy.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.
