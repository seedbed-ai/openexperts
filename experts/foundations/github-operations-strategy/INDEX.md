# GitHub Operations & Strategy

**Status:** Proposed navigation draft. All linked destinations below are proposed and await staging.

Use this specialty to reason about authorized engineering, coordination, governance and durable knowledge using Git and GitHub.

Choose the question closest to the task and read the linked reference, including its prerequisites, evidence qualifications and limits. Cite the actual reference path and immutable OpenExperts revision read. These topic descriptions are routing aids, not evidence for a professional claim.

| Question | Reference section | What it covers |
| --- | --- | --- |
| Does this observation concern Git history or a GitHub service? | [github-01: Git and GitHub: separate the version graph from the collaboration service](bodies/github-01.md) | Separates versioned bytes, hosted collaboration, controls and authorization. |
| What repository boundaries and maintenance responsibilities fit? | [github-02: Repository design, responsibility and lifecycle](bodies/github-02.md) | Compares change coupling, access, ownership and lifecycle choices. |
| Which history operation preserves the intended work and evidence? | [github-03: Branches, commits, merges and history choices](bodies/github-03.md) | Covers branches, commits, merges, rebases and stale-update risks. |
| How should work be tracked without confusing status with completion? | [github-04: Issues, labels, milestones and Projects as coordination tools](bodies/github-04.md) | Covers issues, labels, milestones, Projects and outcome evidence. |
| Which change and revision did the review actually cover? | [github-05: Pull requests, review and exact-head verification](bodies/github-05.md) | Connects proposed changes, current head and base, tests and authorized integration. |
| What do repository gates actually enforce? | [github-06: Rulesets, branch protection and required checks](bodies/github-06.md) | Explains targeting, bypasses, required-check semantics and protection limits. |
| What does a successful automation run establish? | [github-07: Actions, CI/CD and evidence artifacts](bodies/github-07.md) | Covers CI/CD inputs, test scope, artifacts and reproducible evidence. |
| Where could untrusted content gain execution privileges? | [github-08: Workflow security and untrusted execution](bodies/github-08.md) | Covers workflow trust boundaries, contributor code and privileged automation. |
| Which identity and access scope fit the authorized operation? | [github-09: Identities, permissions, tokens and secrets](bodies/github-09.md) | Distinguishes authentication, platform permission, accountability and credential lifecycle. |
| How should an integration handle events and changing state? | [github-10: Apps, APIs and webhooks: reliable automation interfaces](bodies/github-10.md) | Covers Apps, APIs, pagination, webhook validation, retries and reconciliation. |
| Which distributable bytes and compatibility promise are being released? | [github-11: Releases, tags, packages and dependency integrity](bodies/github-11.md) | Connects tags, releases, packages, dependencies and provenance evidence. |
| Where should reusable knowledge and current discussion live? | [github-12: Documentation, organizational knowledge and discoverability](bodies/github-12.md) | Distinguishes documentation roles, durable decisions and discoverable references. |
| What must be reviewed before a possible public release? | [github-13: Licensing, community governance and private-to-public preparation](bodies/github-13.md) | Covers rights, exposure, community expectations and publication authority. |
| What evidence and recovery capability have actually been retained? | [github-14: Auditability, reproducibility, maintenance and incident recovery](bodies/github-14.md) | Distinguishes identity, completeness, reproducibility, backups and incident recovery. |
| How can work move across repositories or hosts? | [github-15: Multi-repository coordination, portability and agent handoffs](bodies/github-15.md) | Covers interfaces, compatible versions, staged coordination and recoverable handoffs. |

For broader context, read the [existing domain overview](overview.md) or the [complete compiled domain view](../compiled/github-operations-strategy.md). The compiled view is an alternative reading view; each original section remains individually linked above. Select the smallest relevant reference rather than preloading the full domain.

The [shared scenarios, S01–S08](../SCENARIOS.md) retain all eight fictional cross-domain exercises: changed review head, conflicting support instructions, research costs, cash forecasts, incident recovery, misleading metrics, possible public release, and provider outage with conflicting knowledge.

No separate procedure file is proposed for this specialty. When a recommendation requires a method, inspect the applicable guidance and required inputs in the selected reference; this index alone is insufficient for action.

## Limits and freshness

The underlying version 0.1.0 material is an AI-authored reviewed draft, with a recorded research access date of 2026-10-26. That date does not establish currentness or independent human approval. Read the selected section’s evidence classes, scope, conceptual prerequisites and maintenance caveats before applying it. GitHub behavior varies by date, plan, host and configuration. Check current official documentation and actual repository settings before consequential application; GitHub is one optional coordination environment.

Recommendations depend on the caller’s objectives, context, permissions and jurisdiction. No organization structure, provider, storage service or workflow is mandatory. Reading these documents grants no authority to use tools, change customer state or take external action. The original source version records `NOASSERTION` as historical rights metadata. Any proposed public distribution requires separately approved, file-specific OpenExperts licensing and notice decisions; this index does not grant rights or establish clearance.
