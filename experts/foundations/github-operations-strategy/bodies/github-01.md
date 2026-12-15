# Git and GitHub: separate the version graph from the collaboration service

Section identifier: `github-01`. Independent module: `urn:seedbed-ai:rkms:github-operations-strategy:github-01` version `0.1.0`. Part of `urn:seedbed-ai:rkms:github-operations-strategy` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Diagnose what a repository observation proves and select the correct layer for a task.

**Scope and applicability:** Provider-neutral engineering guidance with explicitly marked GitHub.com implementation behavior; conditional advice, not delegated authority.

**Conceptual prerequisites:** No prior library section required; domain terms are explained locally.

**Supplementary cross-references:** `ai-agent-internals`, `ai-agent-management`. These references do not grant authority, cause retrieval or impose required dependencies.

**Mechanism — established Git behavior.** Git represents a project through snapshots linked by commits. A commit identifies a tree and parents; a branch is a movable reference into that graph. The working tree is editable material, the index stages the next snapshot, and the commit records a selected state. Most history inspection is local. GitHub adds a hosted remote and collaboration, identity, policy, automation and distribution services around Git. An issue, review, Actions run or package permission is therefore a different kind of object from a Git commit. A clone does not imply that every hosted object was copied. [D-S01, D-S38, D-S28]

**Original synthesis: use a four-layer mental model.** Ask separately: (1) what bytes and history exist; (2) what collaborators say those bytes mean; (3) what automated controls were actually applied; (4) who authorized the proposed action. A valid commit identifier answers an identity question about an object, within Git's integrity model. It does not establish truthful authorship, license rights, security, successful deployment or business approval. Likewise, a repository API response can establish what the service returned to one caller at one time; it does not create an instruction for an agent.

A remote-tracking reference is a local observation of a remote reference, refreshed by fetching. Fetching obtains objects and updates tracking information; integrating that work into an editable branch is a separate decision. A human saying “look at main” usually intends a branch, whose target can advance during the task. For reproducible analysis, resolve the intended repository and branch to a commit and record the observation time. For a change decision, also check whether the current target still matches the state the decision evaluated. [D-S39]

**Decision guidance — heuristic.** Use Git for change identity, diffing, local history, transport and reversible development. Use GitHub objects for review discussion, work tracking and configured hosting controls. Use an explicit authorization source for permission to act. These layers can be connected by identifiers without being collapsed into a single source of truth. A small cooperative, a volunteer project and an enterprise can choose different decision rights while sharing the same version graph.

**Worked example.** A fictional documentation agent is asked to inspect a parser regression. It records `owner/repository`, the observed commit, the affected file path and test evidence. It can explain the bug without posting a public issue. If later authorized to propose a fix, it creates a reviewable change scoped to that task. The ability to push, and the existence of a green badge, do not expand that scope to deployment.

**Counterexample and limitation.** “The hash matched, so the document must be safe to execute” confuses identity with trust. A malicious instruction can have a perfectly valid hash. Before executing repository code, identify the execution boundary and credentials it would receive; see github-08. For how an AI can mistake retrieved text for instructions, consult ai-agent-internals. For authority and revocation, consult ai-agent-management.

## Evidence and provenance for this section

Traceable claim anchors: `D-C01`, `D-C02`, `D-C03`, `D-C45`, `D-C47`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[D-S01] Pro Git, second edition: What is Git?** — Git project / Pro Git contributors. publication/update date unavailable; accessed 2026-10-26. [Source](https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F). Evidence: documented-behavior; verified passage: Snapshots, Not Differences; Nearly Every Operation Is Local (lines 186–208 in accessed browser representation). Limits: Conceptual model; implementation details and object formats can differ by Git version. The book’s legacy SHA-1 discussion is not treated as proof that all Git repositories use that object format.
- **[D-S28] Backing up a repository** — GitHub. publication/update date unavailable; accessed 2026-10-26. [Source](https://docs.github.com/en/repositories/archiving-a-github-repository/backing-up-a-repository). Evidence: documented-behavior; verified passage: Mirror clone; LFS; separate wiki; migration-archive omissions and restore warning, lines 32–71. Limits: Describes documented GitHub.com behavior or recommendations as accessed; availability, defaults and interfaces may differ by plan, repository, policy, host or Enterprise Server release. No live configuration or endpoint behavior independently tested.
- **[D-S38] gitglossary documentation** — Git project. 2026-09-28; accessed 2026-10-26. [Source](https://git-scm.com/docs/gitglossary). Evidence: documented-behavior; verified passage: Branch; commit; commit object definitions, lines 255–294. Limits: Manual reports Git 2.56.0 update. Concepts apply broadly; concrete commands and object formats depend on installed Git and repository configuration.
- **[D-S39] git-fetch documentation** — Git project. 2026-09-28; accessed 2026-10-26. [Source](https://git-scm.com/docs/git-fetch). Evidence: documented-behavior; verified passage: Description: refs, objects, remote-tracking updates and FETCH_HEAD, lines 266–283. Limits: Manual reports Git 2.56.0 update. Fetch coverage depends on refspecs, shallow history and configured options; a fetched tracking ref is an observation, not an immutable remote branch.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.
