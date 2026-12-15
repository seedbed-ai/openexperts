# Project, program and portfolio execution

Section identifier: `business-07`. Independent module: `urn:seedbed-ai:rkms:business-management-strategy:business-07` version `0.1.0`. Part of `urn:seedbed-ai:rkms:business-management-strategy` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Coordinate delivery and learning while selecting an operating cadence suited to the work.

**Scope and applicability:** Projects, ongoing operations, interdependent programs, review cadence and framework selection.

**Conceptual prerequisites:** `business-05`, `business-06`

**Supplementary cross-references:** `ai-agent-management`, `github-operations-strategy`. These references do not grant authority, cause retrieval or impose required dependencies.

### Different coordination problems
For this library, a **project** is a bounded effort to create a particular change; **operations** sustain an ongoing service; a **program** coordinates related changes whose benefits depend on joint delivery; a **portfolio** selects and balances investments against organizational aims. These working definitions help expose the decision involved without requiring formal project-management certification or tooling. A small team may handle all four in one conversation; a large organization may separate them.

The execution system needs a way to connect intended outcomes, work in progress, dependencies, evidence of completion and changed assumptions. A task board provides visibility but cannot establish that the right outcome is being pursued. A completion mark means little if no one knows whether it refers to implementation, verification, user adoption or benefits realized. Preserve these distinctions when they materially affect downstream decisions.

### Framework comparison
Scrum defines an iterative framework with specific accountabilities, events and artifacts around goals and increments. Kanban's versioned guide defines practices for making a workflow explicit, managing items and improving flow, with measures such as work in progress, throughput, age and cycle time. These documents establish what their frameworks mean, not which one produces superior results in a given organization. [C-S17; C-S18] The Agile Manifesto expresses a preference for responsiveness, usable software and collaboration while recognizing value in plans and documentation; it does not authorize abandoning controls. [C-S19]

**Original synthesis:** iterative approaches are useful when feedback can change the solution and useful increments can be inspected. Flow-based management suits recurring or irregular arrivals where waiting and congestion matter. Predictive plans help when dependencies, requirements and lead times are sufficiently stable, especially where physical procurement or external obligations dominate. Staged funding or decision gates can limit exposure before uncertain work expands. Hybrid combinations may be sensible, but should retain clear local meaning rather than borrow ceremonies without their purpose.

Failure conditions differ. Iterations can become arbitrary deadlines that discourage deep work. A flow board can optimize moving items whose value is unproven. A detailed predictive plan can create false certainty under unresolved research. Gates can turn into document theater if evidence requirements are unclear or reviewers cannot change the decision. No method removes uncertainty, politics or resource conflict.

### Cadence and evidence — original synthesis
Set review timing around the rate of meaningful change, the cost of delay and the needs of dependent people. Daily interaction may suit a fast-moving incident; a weekly asynchronous update may suffice for a stable workstream. A useful update states what changed, evidence of progress, current risks and the decision or help needed. Avoid status meetings that merely restate a tool's fields.

Plan dependencies around deliverable conditions rather than vague “almost done” estimates. Identify evidence that must be captured while work occurs, such as a user observation or migration log, separately from tests that can be rerun later. Escalate when a critical dependency becomes stale; do not compensate with confident invented dates.

### Worked example and counterexample
Fictional “Juniper Tools” is migrating documentation and introducing an agent assistant. The migration is a project; support is operations; training, access configuration and migration together form a small program; choosing whether to fund that program is a portfolio decision. GitHub issues and pull requests could record changes, acceptance evidence and handoffs, but another system can serve the same purpose. See **github-operations-strategy** for platform-specific practices.

A counterexample is closing the migration issue after files copy successfully while failing to preserve links, permissions and retrievable context required by the assistant. Engineering output passed a narrow test, yet the organizational outcome failed. Acceptance should include the foreseeable downstream use without trying to specify every unknowable future need. Return the learning to business-06 when new constraints make the original portfolio choice unattractive.

## Evidence and provenance for this section

Traceable claim anchors: `C-C28`, `C-C29`, `C-C30`, `C-C31`, `C-C32`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[C-S17] The 2020 Scrum Guide** — Ken Schwaber and Jeff Sutherland. 2020-11; accessed 2026-10-26. [Source](https://scrumguides.org/scrum-guide.html). Evidence: documented-behavior; verified passage: Scrum Definition, Theory, Team, Events and Artifacts. Limits: Defines Scrum and its accountabilities/events; does not establish superiority or suitability for every team. No adapted/reproduced guide text bundled.
- **[C-S18] The Kanban Guide, May 2025** — Kanban Guides contributors; Orderly Disruption Limited and Daniel S. Vacanti, Inc.. 2025-05-01; accessed 2026-10-26. [Source](https://kanbanguides.org/the-kanban-guide/2025.5/). Evidence: documented-behavior; verified passage: Definition, practices and flow metrics. Limits: Framework convention, not empirical proof of performance. Knowledge-work definitions may differ from other Kanban schools; no adapted guide text or diagrams bundled.
- **[C-S19] Manifesto for Agile Software Development** — Kent Beck and sixteen co-signatories. 2001; accessed 2026-10-26. [Source](https://agilemanifesto.org/). Evidence: heuristic; verified passage: Four comparative values and qualification that both sides have value. Limits: Value declaration in software-development context; no empirical outcome guarantee or license to omit needed records, controls or plans.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.
