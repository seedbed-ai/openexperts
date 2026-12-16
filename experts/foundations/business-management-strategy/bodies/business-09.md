# Financial literacy, cash flow, unit economics and capital

Section identifier: `business-09`. Independent module: `urn:seedbed-ai:rkms:business-management-strategy:business-09` version `0.1.0`. Part of `urn:seedbed-ai:rkms:business-management-strategy` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Distinguish accounting results, liquidity and incremental economics before recommending resource commitments.

**Scope and applicability:** Financial statements, cost structure, unit economics, cash forecasts, NPV and financing trade-offs.

**Conceptual prerequisites:** `business-01`

**Supplementary cross-references:** `ai-agent-management`. These references do not grant authority, cause retrieval or impose required dependencies.

### Three different pictures
A balance sheet describes assets, liabilities and residual equity at a point in time. An income statement describes revenues and expenses over a period. A cash-flow statement describes cash movements. Profit and available cash differ because recognition and payment occur at different times and because financing, investment and noncash charges affect the pictures differently. These are foundational accounting distinctions; the relevant accounting rules still depend on legal form, standards and facts. [C-S13]

IAS 7's official summary distinguishes operating, investing and financing cash flows. That classification helps interpret where cash comes from; it is not a claim that every organization must use IFRS or that this module covers the full standard. [C-S14] A profitable organization can face a liquidity shortfall when customers pay late, inventory absorbs cash or obligations fall due before receipts. Borrowing can solve timing while adding repayment and covenant risk. Raising equity can provide risk-bearing capital while changing ownership and governance. A grant or membership model brings different restrictions and renewal risks.

### Unit economics and cost structure
**Original synthesis:** define the unit before calculating its economics: an accepted task, a customer-month, a transaction or a complete service engagement. Revenue per unit minus attributable variable cost gives contribution toward fixed costs under the chosen cost model. Gross margin follows the applicable cost-of-sales convention and need not equal contribution margin. Include costs of retries, human review, support, refunds, failed acquisitions and ongoing maintenance where they are causally relevant. Do not hide them merely because token charges are easy to measure.

Cost-volume-profit analysis relates fixed cost, price and variable cost. A simple break-even quantity is fixed cost divided by contribution per unit. It assumes a relevant operating range, stable price and per-unit variable costs, and an appropriate sales mix. Capacity steps or changing quality costs can invalidate a linear extrapolation. [C-S16]

Fictional example: a service charges $50 per accepted report. Variable processing and review cost $30, leaving $20 contribution. With $4,000 monthly fixed costs, the simplified break-even quantity is 200 accepted reports. If demand reaches 250 but a new reviewer is required at 201 reports, the original linear calculation no longer describes the whole cost curve. If invoices are collected next quarter, reaching accounting break-even this month still does not provide the cash needed now. These numbers illustrate arithmetic only; they are not benchmark estimates.

Customer acquisition cost and lifetime value are models with boundaries. Clarify which acquisition expenses and which customer cohort are included. A short observation window with few cancellations cannot establish a long lifetime. Aggregate averages can conceal an unprofitable channel or a high-support segment. Prefer cohort evidence and sensitivity ranges to a single impressive LTV-to-CAC ratio when retention and margins are uncertain.

### Cash forecasting and capital allocation
**Original synthesis:** build a dated forecast from opening unrestricted cash, plausible receipts, committed obligations and discretionary spending. Separate restricted funds from cash available for general use. Model downside cases for delayed receipts, lost customers and cost surprises. SBA guidance emphasizes bookkeeping and tracking receivables, payables and available cash. [C-S23] The simple formula cash divided by average net burn is a rough runway indicator only under approximately stable burn; a calendar forecast is more informative when payments are lumpy or changing.

Capital allocation compares future incremental consequences of available choices. Discounted cash-flow analysis expresses future cash flows in present terms; NPV is the difference between discounted inflows and outflows. It can reveal that a project with attractive accounting profit ties up too much capital, but forecast and discount-rate assumptions strongly influence the answer. [C-S15] Include opportunity cost, working-capital effects, taxes where relevant, residual value and alternatives such as leasing, buying, partnering or doing nothing. A mission objective or legal constraint may rule out a positive-NPV option; the financial model informs that choice without overriding it.

A counterexample is claiming that an agent “saves a salary” because it completes a task quickly. Savings require a credible change in paid capacity or valuable redeployment, and must account for integration, checking, mistakes and transition. The relevant comparison is cost per accepted useful outcome and the opportunity to use released time. Retrieve **ai-agent-management** for agent economic evaluation.

### Limits and boundaries
This knowledge supports financial reasoning and questions for a qualified accountant or finance decision maker. It does not determine current tax treatment, solvency duties, regulated investment suitability or legal authority to spend. Record currency, period, assumptions, source dates and calculation version. For consequential decisions, reconcile inputs to authoritative records and have the appropriate person review the model. A mathematically correct spreadsheet built on fabricated demand is not a reliable investment case.

## Evidence and provenance for this section

Traceable claim anchors: `C-C26`, `C-C38`, `C-C39`, `C-C40`, `C-C41`, `C-C42`, `C-C43`, `C-C44`, `C-C72`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[C-S13] Beginners' Guide to Financial Statement** — U.S. Securities and Exchange Commission. 2007-02-04; accessed 2026-10-26. [Source](https://www.sec.gov/about/reports-publications/investorpubsbegfinstmtguide). Evidence: established; verified passage: The Basics; Balance Sheets; Income Statements; Cash Flow Statements. Limits: Introductory education, not current accounting-standard interpretation or personalized financial advice. Ownership/equity language must be adapted to legal form.
- **[C-S14] IAS 7 Statement of Cash Flows** — IFRS Foundation / International Accounting Standards Board. publication/update date unavailable; accessed 2026-10-26. [Source](https://www.ifrs.org/issued-standards/list-of-standards/ias-7-statement-of-cash-flows/). Evidence: documented-behavior; verified passage: About: operating, investing and financing categories. Limits: Supports classification overview only. Do not infer an organization follows IFRS or that all recognition/classification details are covered; standards can change.
- **[C-S15] Principles of Finance 2e, §16.2 Net Present Value Method** — OpenStax, Rice University. publication/update date unavailable; accessed 2026-10-26. [Source](https://openstax.org/books/principles-finance-2e/pages/16-2-net-present-value-npv-method). Evidence: established; verified passage: Net Present Value Calculation and advantages/disadvantages. Limits: Pedagogical financial model depends on cash-flow forecasts and discount-rate assumptions; monetary NPV does not encode all stakeholder objectives.
- **[C-S16] Principles of Accounting, Volume 2: Managerial Accounting, §3.2 Calculate a Break-Even Point in Units and Dollars** — OpenStax, Rice University. publication/update date unavailable; accessed 2026-10-26. [Source](https://openstax.org/books/principles-managerial-accounting/pages/3-2-calculate-a-break-even-point-in-units-and-dollars). Evidence: established; verified passage: CVP assumptions; contribution margin; break-even formula. Limits: Cost-volume-profit simplification; capacity steps, changing prices/mix and cash timing require richer analysis. No copied source examples or figures.
- **[C-S23] Manage your business** — U.S. Small Business Administration. publication/update date unavailable; accessed 2026-10-26. [Source](https://www.sba.gov/counseling/manage-your-business/). Evidence: heuristic; verified passage: Manage finances; employees; legal compliance; emergency preparation. Limits: U.S. context; requirements depend on legal form, jurisdiction and agreements. Its simplified sample cost-benefit example not used as capital-allocation authority.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.
