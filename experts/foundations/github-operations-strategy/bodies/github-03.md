# Branches, commits, merges and history choices

Section identifier: `github-03`. Independent module: `urn:seedbed-ai:rkms:github-operations-strategy:github-03` version `0.1.0`. Part of `urn:seedbed-ai:rkms:github-operations-strategy` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Select history operations without erasing collaborators’ work or confusing evidence.

**Scope and applicability:** Provider-neutral engineering guidance with explicitly marked GitHub.com implementation behavior; conditional advice, not delegated authority.

**Conceptual prerequisites:** `github-01`

**Supplementary cross-references:** `ai-agent-management`. These references do not grant authority, cause retrieval or impose required dependencies.

**Mechanism.** A merge combines lines of development, commonly using a common ancestor and both branch endpoints. A rebase replays changes onto another base and produces a different history; equivalent final files do not imply equivalent commit identities. Git refuses many non-fast-forward pushes by default. An explicitly specified `--force-with-lease=<ref>:<expected>` checks the current remote reference against an expected value before an authorized replacement. A bare lease can be undermined by background fetches updating the tracking reference it relies on. A lease prevents a particular stale update; it does not make rewriting permissible or preserve every downstream dependency. [D-S02, D-S03]

**Conditional workflow comparison — original synthesis.** Short-lived branches plus review fit many asynchronous teams because proposed work can be inspected before integration. Trunk-oriented work can reduce long divergence when tests, small changes and deployment controls support it. Release branches can support maintained versions but require decisions about backports and divergence. Forks can separate contributor write access from upstream control, while adding synchronization and CI trust concerns. None of these follows inevitably from using GitHub. Select the smallest workflow that preserves the necessary review, integration and release evidence.

Commit granularity should help a future reader understand why a change exists and reverse it when appropriate. A coherent bug fix with its relevant test is often more useful than one commit per touched file. A large mechanical rename mixed with semantic changes can obscure review. Avoid committing generated output unless it is part of the distribution or review contract; when it is, explain the generator and reproducible inputs.

Before editing, inspect the working tree and existing changes. Before committing, inspect the staged diff, including accidental secrets, unrelated files and deletion scope. During a conflict, read both intents and rerun meaningful checks; selecting “ours” or “theirs” mechanically resolves syntax, not the product disagreement. An assistant should not reset or clean an unfamiliar workspace merely to obtain a tidy status.

**Worked example.** Two authorized agents modify a fictional serialization library in isolated worktrees. One changes the file format; the other updates its documentation. They record starting commits and touched interfaces. The integrator discovers that both changed an example. It reconciles the semantic contract and runs the parser against the revised example. A clean text merge alone would not have shown that the documented field name was wrong.

**Counterexample.** Rebasing a shared branch after another contributor based work on it changes the identity chain they were using. Even if the final diff looks cleaner, ongoing review and downstream branches may become confused. Prefer a new corrective commit where preserving shared references matters; choose an explicitly authorized rewrite only with a reconciliation plan. Use revert for a reviewed forward correction when suitable; remember that reverting code does not automatically undo data changes or external effects.

**Maintenance.** Record the repository's actual merge settings and history expectations locally; do not infer them from branch names. For exact-head review, see github-05. For multi-agent stale state and conflict ownership, see ai-agent-management.

## Evidence and provenance for this section

Traceable claim anchors: `D-C08`, `D-C09`, `D-C49`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[D-S02] Pro Git, second edition: Rebasing** — Git project / Pro Git contributors. publication/update date unavailable; accessed 2026-10-26. [Source](https://git-scm.com/book/en/v2/Git-Branching-Rebasing). Evidence: documented-behavior; verified passage: The Basic Rebase, lines 190–225. Limits: Mechanism and illustrative history; does not empirically establish that linear history is better for every team.
- **[D-S03] git-push documentation** — Git project. 2026-06-29; accessed 2026-10-26. [Source](https://git-scm.com/docs/git-push). Evidence: documented-behavior; verified passage: Options: --force-with-lease and --force, lines 387–427. Limits: Manual reports last update in Git 2.55.0. Specific option behavior depends on installed version, refspec and configuration. A lease is a concurrency check, not authorization.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.
