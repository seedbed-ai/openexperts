# Repository design, responsibility and lifecycle

Section identifier: `github-02`. Independent module: `urn:seedbed-ai:rkms:github-operations-strategy:github-02` version `0.1.0`. Part of `urn:seedbed-ai:rkms:github-operations-strategy` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Choose boundaries that fit change coupling, access and maintenance capacity.

**Scope and applicability:** Provider-neutral engineering guidance with explicitly marked GitHub.com implementation behavior; conditional advice, not delegated authority.

**Conceptual prerequisites:** `github-01`

**Supplementary cross-references:** `business-management-strategy`, `ai-agent-management`. These references do not grant authority, cause retrieval or impose required dependencies.

**Definitions.** A repository boundary groups versioned material and hosted collaboration. An ownership arrangement identifies who maintains a component, who can decide changes, and who should be consulted. Those are distinct roles even if one person holds all of them. GitHub recommends basic repository documentation and security practices, while CODEOWNERS provides file-pattern review routing and optional required-owner review when appropriate protections are configured. CODEOWNERS is not a general organizational constitution. [D-S04, D-S31]

**Original synthesis: choose boundaries by the costs they create.** A monorepository makes coordinated file changes reviewable together and can simplify discovery; it can also increase build coordination, policy complexity and the set of material visible to every reader. Separate repositories can isolate access and independent release cadence; they move cross-component changes into dependency and compatibility coordination. A repository-per-agent design is rarely justified merely because agents have different names: ephemeral workers do not necessarily define enduring product boundaries.

| Condition | Boundary worth considering | Cost to check |
|---|---|---|
| Components usually change together | One repository or shared integration layer | Build and review scope |
| Different confidentiality or legal access | Separate access boundaries | Cross-boundary integration |
| Independent maintainers and release schedules | Separate repositories with explicit contracts | Version skew and abandoned dependencies |
| Small team with tightly coupled prototype | A simple consolidated repository | Future extraction cost |

These are engineering heuristics, not measured universal rankings. Do not choose a layout from company size alone. A two-person firm may have legally distinct data; a large organization may productively share a codebase.

Give each enduring repository a concise purpose, a way to run or inspect its contents, a maintenance contact or role, contribution expectations, and a lifecycle status chosen by its owners. Record where decisions live and what is out of scope. If a project is paused, make the status discoverable so an assistant does not infer active support from recent automated commits. Lifecycle transitions may include creation, active maintenance, restricted maintenance, archival and retirement; the organization decides the meaning and approval of those states.

**Worked example.** Fictional North Orchard maintains a library and customer-specific configuration. It keeps the reusable library in one repository and customer material in appropriately restricted stores. That split follows access and reuse needs, not a mandate to use GitHub for customer records. A README links the library's release policy; a small ownership table identifies maintainers and escalation routes. CODEOWNERS routes changes to the parser specialists, while a separate policy determines who may publish.

**Failure mode.** A root-level “everyone owns everything” pattern can create attention without accountability; a sole owner can become an unavailable bottleneck. Maintain a fallback appropriate to consequence. Conversely, adding many approval owners can make harmless documentation edits wait behind production-risk review. Measure review delay and escaped defects rather than treating more gates as inherently better. Business-management-strategy explains decision rights and resource constraints; github-15 covers cross-repository contracts. Review the boundary when access needs, change coupling or support obligations change.

## Evidence and provenance for this section

Traceable claim anchors: `D-C04`, `D-C05`, `D-C48`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[D-S04] Best practices for repositories** — GitHub. publication/update date unavailable; accessed 2026-10-26. [Source](https://docs.github.com/en/repositories/creating-and-managing-repositories/best-practices-for-repositories). Evidence: heuristic; verified passage: Create a README file; Secure your repository. Limits: Publisher recommendations, not a controlled study of repository design or documentation productivity.
- **[D-S31] About code owners** — GitHub. publication/update date unavailable; accessed 2026-10-26. [Source](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners). Evidence: documented-behavior; verified passage: Role requirements; automatic review; required-review configuration; base-branch ownership, lines 23–58. Limits: Describes documented GitHub.com behavior or recommendations as accessed; availability, defaults and interfaces may differ by plan, repository, policy, host or Enterprise Server release. No live configuration or endpoint behavior independently tested.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.
