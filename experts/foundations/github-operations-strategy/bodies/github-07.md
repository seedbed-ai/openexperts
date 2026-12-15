# Actions, CI/CD and evidence artifacts

Section identifier: `github-07`. Independent module: `urn:seedbed-ai:rkms:github-operations-strategy:github-07` version `0.1.0`. Part of `urn:seedbed-ai:rkms:github-operations-strategy` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Design automation whose results can be interpreted and reproduced.

**Scope and applicability:** Provider-neutral engineering guidance with explicitly marked GitHub.com implementation behavior; conditional advice, not delegated authority.

**Conceptual prerequisites:** `github-01`, `github-05`

**Supplementary cross-references:** `ai-agent-management`. These references do not grant authority, cause retrieval or impose required dependencies.

**Documented behavior.** GitHub Actions workflows are versioned YAML automation triggered by configured events, manual invocation or schedules. Jobs run steps on runners; dependencies can sequence jobs, and matrices can cover several environments. Workflow artifacts store outputs for later use or transfer between jobs, with configurable retention subject to repository, organization or enterprise limits. [D-S09, D-S13]

**Original synthesis: CI is an evidence-producing program.** State what a successful run establishes. A parser test might cover supported inputs and error behavior; it does not validate customer value or production data migration. Connect every consequential gate to an acceptance condition and identify omissions. Keep job names stable enough for controls to refer to them, but version the test implementation so a result can be interpreted later. Run the minimum relevant checks for a change, broadening where dependency or integration risks justify it. Repeatedly rerunning an unchanged flaky suite until it turns green can erase the distinction between a fixed defect and a lucky sample.

Separate building, testing and releasing conceptually even when they share a workflow. A deployment job requires the appropriate authorization and environment protections; a successful test job does not supply them. Build once and promote an identified artifact where appropriate, rather than independently rebuilding after approval and assuming identical bytes. Pin inputs and record the compiler, runtime, dependency state and configuration necessary to interpret the result. A reproducible source checkout is only one part of a reproducible build.

**Worked example.** A fictional application builds a package for a draft release. The artifact record includes source commit, workflow revision, run and attempt identifiers, output digest, toolchain and test results. A later authorized release uses that identified output and verifies its digest. If deployment requires a rebuild, the record makes that explicit and validates the new artifact. The team retains the evidence needed for its support horizon, rather than assuming default workflow retention will preserve it indefinitely.

**Failure modes.** Caches accelerate a computation; they are not inherently trustworthy evidence or a permanent artifact store. Missing or expired logs limit reconstruction. A canceled job, a skipped job and a passing job have different meanings even if the interface compresses them into a convenient summary. A result for a synthetic merge commit may be useful for integration, while a result for the head alone answers a different question. Retrieve github-05 before joining those identities in a decision. The documented `pull_request` event normally uses the merge result; head-only testing requires an appropriate explicit checkout. [D-S12]

**Conditional alternatives.** Small documentation libraries may use local validators and a reviewable report without hosted CI. Regulated or network-isolated projects may use another runner system. Actions is one implementation of an evidence pipeline, not a prerequisite for engineering discipline. Where Actions executes third-party code, retrieve github-08 before granting credentials. For evaluation acceptance and the cost of false assurance, consult ai-agent-management.

## Evidence and provenance for this section

Traceable claim anchors: `D-C18`, `D-C19`, `D-C20`, `D-C53`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[D-S09] Understanding GitHub Actions** — GitHub. publication/update date unavailable; accessed 2026-10-26. [Source](https://docs.github.com/en/actions/get-started/understand-github-actions). Evidence: documented-behavior; verified passage: Overview; Workflows; Events; Jobs; Runners, lines 30–84. Limits: Describes documented GitHub.com behavior or recommendations as accessed; availability, defaults and interfaces may differ by plan, repository, policy, host or Enterprise Server release. No live configuration or endpoint behavior independently tested.
- **[D-S12] Events that trigger workflows** — GitHub. publication/update date unavailable; accessed 2026-10-26. [Source](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows). Evidence: documented-behavior; verified passage: How the pull_request merge branch affects workflow, lines 539–550; pull_request_target warning, lines 741–773. Limits: Describes documented GitHub.com behavior or recommendations as accessed; availability, defaults and interfaces may differ by plan, repository, policy, host or Enterprise Server release. No live configuration or endpoint behavior independently tested.
- **[D-S13] Store and share data with workflow artifacts** — GitHub. publication/update date unavailable; accessed 2026-10-26. [Source](https://docs.github.com/en/actions/tutorials/store-and-share-data). Evidence: documented-behavior; verified passage: Uploading artifacts; Configuring custom retention, lines 39–42 and 121–149. Limits: Describes documented GitHub.com behavior or recommendations as accessed; availability, defaults and interfaces may differ by plan, repository, policy, host or Enterprise Server release. No live configuration or endpoint behavior independently tested.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.
