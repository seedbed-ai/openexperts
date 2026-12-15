# Prioritization, planning horizons and resource allocation

Section identifier: `business-06`. Independent module: `urn:seedbed-ai:rkms:business-management-strategy:business-06` version `0.1.0`. Part of `urn:seedbed-ai:rkms:business-management-strategy` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Allocate scarce attention, money and capacity to the next most useful authorized work.

**Scope and applicability:** Portfolio choices, opportunity cost, uncertainty, bottlenecks and prioritization methods.

**Conceptual prerequisites:** `business-01`, `business-02`

**Supplementary cross-references:** `ai-agent-management`. These references do not grant authority, cause retrieval or impose required dependencies.

### Why ranking work is difficult
Resources are scarce even when generating proposals is cheap. A project consumes not only its direct budget but review time, integration capacity, customer attention and options foreclosed by delay. Increasing agent concurrency can make human review or a shared system the binding constraint. Allocation therefore depends on a system's constrained resource, not just on the number of nominally available workers. This is original synthesis; agent cost and concurrency evidence should be retrieved from **ai-agent-management**.

Planning horizons serve different decisions. Near-term plans can be specific about next actions and known dependencies. Longer-term plans should express outcomes, capacities, strategic options and assumptions with uncertainty. A forecast is an estimate; a commitment is a promise governed by authority and consequences; a budget is an allocation or limit. Confusing them encourages people to hide uncertainty or defend obsolete forecasts.

### Selection methods and their limits
**Original synthesis:** use simple comparisons first. Is the work required to honor an obligation, prevent imminent material loss or maintain the existing service? Does it test a strategic uncertainty or improve a proven outcome? What happens if it waits? Which scarce resource would it consume? These questions often reveal a dominated option before a scoring model is needed.

Weighted scores can expose assumptions across value, reach, confidence, effort or risk. They can also launder subjective estimates into precise rankings. Avoid treating a score of 81 as meaningfully better than 79 when both depend on guessed inputs. Show ranges and sensitivity; if plausible assumptions reverse the ranking, seek information or make the value judgment explicit. Dividing value by effort can systematically favor small projects while missing a necessary large capability or shared infrastructure. Ranking every task separately can also ignore dependencies and portfolio interactions.

Financial projects may use discounted incremental cash flow; NPV brings cash flows at different times to a common date. Its conclusions depend on forecasts and the discount rate, and nonfinancial constraints still apply. [C-S15] Exploration and exploitation compete for resources with different timing, uncertainty and beneficiaries. March's models warn that rapid learning from current activities can crowd out alternatives; they do not justify a fixed innovation percentage for every organization. [C-S08]

### Worked example
A fictional five-person service firm can fund only one initiative this month: improve an unstable billing process, build a speculative autonomous sales agent, or complete a promised accessibility improvement. The accessibility commitment may be a binding constraint; billing errors may threaten cash and trust; the sales experiment may offer uncertain upside. A common financial score alone cannot decide the ordering until obligations, consequences and the organization's objective are represented. A small, bounded sales test might preserve learning without displacing essential work.

For the sales test, allocate a capped experiment budget and an explicit decision date rather than pretending to know a full-year return. That cap is a local choice, not a library-prescribed number. Existing capacity commitments should remain visible so the same expert is not simultaneously allocated at full capacity to several plans.

### Counterexamples and recovery
An agent may produce dozens of “high priority” tasks because each is locally useful. If starting them all lengthens queues and delays completion, the portfolio is incoherent. Another failure is protecting an initiative because money has already been spent. Sunk expenditure can matter for learning or contractual obligations, but cannot be recovered by choosing a bad next investment. Compare future incremental consequences of continuing, pausing, changing and stopping.

Revisit allocation when evidence changes, while avoiding constant reprioritization that destroys continuity. Record why a choice was made, what was deferred and the assumptions that would reopen it. Preserve customer autonomy: some organizations deliberately carry slack for resilience, learning or quality of life rather than maximizing utilization or near-term output.

## Evidence and provenance for this section

Traceable claim anchors: `C-C07`, `C-C22`, `C-C23`, `C-C24`, `C-C25`, `C-C26`, `C-C27`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[C-S08] Exploration and Exploitation in Organizational Learning** — James G. March. 1991-02; accessed 2026-10-26. [Source](https://doi.org/10.1287/orsc.2.1.71). Evidence: heuristic; verified passage: Organization Science 2(1), pp. 71–87; pp. 71–73 exploration/exploitation mechanisms. Limits: Stylized models and theoretical mechanisms; no universal optimal exploration budget, and organizational/social objectives can differ.
- **[C-S15] Principles of Finance 2e, §16.2 Net Present Value Method** — OpenStax, Rice University. publication/update date unavailable; accessed 2026-10-26. [Source](https://openstax.org/books/principles-finance-2e/pages/16-2-net-present-value-npv-method). Evidence: established; verified passage: Net Present Value Calculation and advantages/disadvantages. Limits: Pedagogical financial model depends on cash-flow forecasts and discount-rate assumptions; monetary NPV does not encode all stakeholder objectives.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.
