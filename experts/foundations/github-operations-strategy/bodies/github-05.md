# Pull requests, review and exact-head verification

Section identifier: `github-05`. Independent module: `urn:seedbed-ai:rkms:github-operations-strategy:github-05` version `0.1.0`. Part of `urn:seedbed-ai:rkms:github-operations-strategy` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Keep proposed changes, review evidence and authorized integration aligned as state changes.

**Scope and applicability:** Provider-neutral engineering guidance with explicitly marked GitHub.com implementation behavior; conditional advice, not delegated authority.

**Conceptual prerequisites:** `github-01`, `github-03`

**Supplementary cross-references:** `ai-agent-management`, `ai-agent-internals`. These references do not grant authority, cause retrieval or impose required dependencies.

**Documented behavior.** GitHub reviews support comment, approve and request-changes decisions. Review requirements depend on repository controls and reviewer permissions. The REST merge endpoint accepts a `sha` parameter requiring the pull request head to match; a mismatch returns a conflict. Before merge, `merge_commit_sha` can represent a test merge, and after merge its meaning depends on the merge method. Do not substitute that field blindly for the source head. [D-S06, D-S20]

**Original synthesis: an exact-head review binds evidence to an identified state.** Record the repository, pull request, head commit, intended base, reviewed diff and material assumptions. A head match alone does not freeze the base, current rules, credentials or external services. If the base advanced, assess whether the integration result needs fresh testing or review. Use platform protections, expected-value guards and a suitable integration check to reduce the gap between observation and mutation. If a tool omits a required atomic head guard, do not describe a final read followed by a write as equivalent protection. Use an endpoint that supports the needed guard or return a bounded reviewable proposal.

Review should ask whether the change solves the stated problem; whether interfaces, failures and migration effects are understood; whether meaningful tests exercise the behavior; and whether the changed files create security or operational obligations. A small correction does not need an invented ceremony. A permission change, dependency update or generated executable may deserve review despite a tiny diff. An AI review is assistance, not independent human approval, and several agents sharing the same model or assumptions can share the same blind spot.

**Worked example.** A fictional agent may prepare a patch and draft pull request but is not authorized to merge. It records head `H1`, verifies relevant checks for `H1`, and gives the human the change and remaining risks. Someone pushes `H2` while the review is pending. The agent reports the changed head and reviews the delta; it does not relabel the old evidence as covering `H2`. If the human later authorizes integration of a specific state, the executor checks that the instruction still applies and uses the expected-head parameter where supported. This example describes a pattern, not an authorization to execute it.

**Counterexample.** “All checks passed; therefore merge” confuses quality evidence with authority. “Approve” from an arbitrary read-access reviewer may also differ from a required approval recognized by policy. A tool returning success for creation of a merge request is not proof the change landed; inspect the documented terminal result and resulting base state. [D-S06, D-S20]

**Limitations and recovery.** Evidence expires when relevant state changes. Never retry a rejected stale-head operation by silently substituting the new head. Reconcile the change and authorization scope first. For required checks and bypasses, retrieve github-06; for concurrency and revocation, retrieve ai-agent-management.

## Evidence and provenance for this section

Traceable claim anchors: `D-C10`, `D-C11`, `D-C12`, `D-C51`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[D-S06] Pull request reviews** — GitHub. publication/update date unavailable; accessed 2026-10-26. [Source](https://docs.github.com/en/pull-requests/reference/pull-request-reviews). Evidence: documented-behavior; verified passage: Review decision types; Requesting and requiring reviews, lines 30–56. Limits: Describes documented GitHub.com behavior or recommendations as accessed; availability, defaults and interfaces may differ by plan, repository, policy, host or Enterprise Server release. No live configuration or endpoint behavior independently tested.
- **[D-S08] About protected branches** — GitHub. publication/update date unavailable; accessed 2026-10-26. [Source](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches). Evidence: documented-behavior; verified passage: About rules; Require reviews; Require checks, lines 31–98. Limits: Describes documented GitHub.com behavior or recommendations as accessed; availability, defaults and interfaces may differ by plan, repository, policy, host or Enterprise Server release. No live configuration or endpoint behavior independently tested.
- **[D-S20] REST API endpoints for pull requests** — GitHub. publication/update date unavailable; accessed 2026-10-26. [Source](https://docs.github.com/en/rest/pulls/pulls). Evidence: documented-behavior; verified passage: PR as issue, lines 20–23; merge_commit_sha semantics, lines 180–184; Merge a pull request sha parameter and 409, lines 518–539. Limits: API reference as accessed; examples currently show 2026-03-10 API version. Only documented conventional merge head guard is used in this module; tool wrappers may omit it. No call executed against a repository.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.
