# Issues, labels, milestones and Projects as coordination tools

Section identifier: `github-04`. Independent module: `urn:seedbed-ai:rkms:github-operations-strategy:github-04` version `0.1.0`. Part of `urn:seedbed-ai:rkms:github-operations-strategy` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Make work discoverable and actionable without mistaking tracker state for completed outcomes.

**Scope and applicability:** Provider-neutral engineering guidance with explicitly marked GitHub.com implementation behavior; conditional advice, not delegated authority.

**Conceptual prerequisites:** `github-01`

**Supplementary cross-references:** `business-management-strategy`, `ai-agent-management`. These references do not grant authority, cause retrieval or impose required dependencies.

**Documented behavior.** GitHub Projects can present issues and pull requests through customizable table, board and roadmap views, including custom fields and automation. Project views reflect linked work objects rather than establishing a required methodology. Pull requests are also a type of issue in the REST API; labels, assignees and milestones for pull requests use relevant issue endpoints. [D-S05, D-S20]

**Original synthesis: separate intent, state and evidence.** A useful issue describes the problem or desired outcome, relevant context, acceptance evidence, constraints, current owner or decision route, and how to tell whether it is complete. It need not be a universal template. A one-line typo report can be sufficient; a migration needs more. Avoid encoding a hidden prerequisite in a comment that nobody is expected to read. When a long thread changes direction, update a concise current-state summary and link the supporting decisions rather than rewriting history as though the original assumptions never existed.

Choose a small label vocabulary that supports real queries. Labels can distinguish kind, component, risk or disposition, but mixing several dimensions into one ambiguous label makes automation brittle. A milestone can group work toward a meaningful checkpoint; a date on a milestone is not evidence that every item can fit. Projects can show portfolio or team views without duplicating every task into another tracker. If another system is authoritative, define synchronization ownership and conflict handling before automating two-way updates.

**Decision pattern — heuristic.** Keep one durable work object for a coherent outcome, split when ownership, acceptance or sequencing genuinely differs, and link dependencies explicitly. Use comments for discussion and decision receipts, documentation for reusable knowledge, and a chosen status field for present state. A chat agreement can be summarized into a tracker when authorized, but the tracker should not become a mandatory tax on every reversible action.

**Worked example.** A fictional small nonprofit needs accessible donation receipts. An issue states the affected users, the observed accessibility problem and acceptance examples. A design discussion links evidence; a pull request links the issue. The team closes the issue only after the agreed verification, which might include a user check beyond CI. Their board shows “awaiting user validation” so a merged change is not mistaken for a validated outcome.

**Counterexample and failure modes.** An automation closes an issue whenever a linked pull request merges, while the agreed outcome included migrating existing records. The service state is internally consistent but the organizational task is unfinished. Other common defects are assignment without acknowledgment, priority labels without resource allocation, stale blockers, and metrics that reward issue closure over useful work. Notifications are a transport aid, not a guarantee of comprehension or acceptance. A handoff needs a receipt or another observable consumption convention when missed work is consequential.

See business-management-strategy for goals, prioritization and measurement failures, ai-agent-management for handoffs, and github-12 for separating enduring knowledge from discussion.

## Evidence and provenance for this section

Traceable claim anchors: `D-C06`, `D-C07`, `D-C50`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[D-S05] About Projects** — GitHub. publication/update date unavailable; accessed 2026-10-26. [Source](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects). Evidence: documented-behavior; verified passage: About Projects; Staying up-to-date; Adding metadata; Automating projects, lines 29–65. Limits: Describes documented GitHub.com behavior or recommendations as accessed; availability, defaults and interfaces may differ by plan, repository, policy, host or Enterprise Server release. No live configuration or endpoint behavior independently tested.
- **[D-S20] REST API endpoints for pull requests** — GitHub. publication/update date unavailable; accessed 2026-10-26. [Source](https://docs.github.com/en/rest/pulls/pulls). Evidence: documented-behavior; verified passage: PR as issue, lines 20–23; merge_commit_sha semantics, lines 180–184; Merge a pull request sha parameter and 409, lines 518–539. Limits: API reference as accessed; examples currently show 2026-03-10 API version. Only documented conventional merge head guard is used in this module; tool wrappers may omit it. No call executed against a repository.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.
