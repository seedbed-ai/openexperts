# Performance measures, incentives and measurement failure

Section identifier: `business-08`. Independent module: `urn:seedbed-ai:rkms:business-management-strategy:business-08` version `0.1.0`. Part of `urn:seedbed-ai:rkms:business-management-strategy` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Use metrics as evidence about outcomes while detecting distortion and hidden trade-offs.

**Scope and applicability:** KPI design, leading/lagging indicators, goal-setting, gaming, attribution and decision quality.

**Conceptual prerequisites:** `business-01`

**Supplementary cross-references:** `ai-agent-management`, `github-operations-strategy`. These references do not grant authority, cause retrieval or impose required dependencies.

### A metric is a model of value
A KPI is an intentionally selected indicator used to assess something that matters. It is rarely identical to the objective. A count of resolved support tickets measures a recorded event; it does not by itself measure whether customers received correct help. A faster delivery rate can coexist with rising defects, unwanted output or deferred costs. Calling a measure “objective” because it is numerical hides decisions about definitions, populations, exclusions and collection.

Goal-setting research supports mechanisms through attention, effort, persistence and strategy, with conditions including commitment, ability, feedback and task complexity. The same narrowing of attention can leave unmeasured work neglected. The Goals Gone Wild critique identifies risks including distorted risk-taking, unethical behavior and inhibited learning. These bodies of work support conditional design, not a rule to abolish targets or assume all targets improve outcomes. [C-S09; C-S10]

### Constructing an interpretable measure — original synthesis
Define the event, unit, denominator, population, source, time window and treatment of missing data. State whether the measure is an outcome, an input, an activity or a proxy. A leading indicator is useful only if its relationship to the desired outcome remains credible. A lagging indicator may be more directly connected to value but arrive too late for a decision. Pair them when doing so clarifies action rather than accumulating a dashboard.

Disaggregate when meaningful differences could change the conclusion. An overall service average can improve because easy customers grew as a share while every existing segment worsened. Check distribution tails as well as means where a small number of severe failures matter. Preserve denominator changes and collection changes so a measurement-system revision is not mistaken for business improvement. Operational experimentation literature documents how aggregation and changing exposure during ramp-up can produce misleading comparisons. [C-S28]

Specify the action a metric will inform. If no plausible value would change a decision, the measure may be for reporting, reassurance or discovery rather than control. That can still be useful, but its cost should be visible. Separate diagnostic information from reward-triggering measures when stakes would encourage manipulation or suppression.

### Incentives and gaming
An incentive changes which consequences people anticipate. It may reward genuine improvement, shift effort to measured work, encourage selection of easier cases, defer damage beyond the measurement period or alter reporting. These are causal hypotheses to investigate locally, not accusations about employees. Ask how a person could improve the score without improving the intended outcome. Ask who bears the costs that the measure omits. A protective constraint can help, but no finite dashboard represents every relevant value.

For agent systems, optimization pressure can appear through task prompts, automated acceptance rules, reward training or selection among outputs. Do not infer human motives from the behavior. Use **ai-agent-internals** and **ai-agent-management** for mechanisms and evaluations. If an assistant is rewarded only for passing a visible test, the business should still ask whether that test reflects the customer's problem.

### Worked example
Fictional “Maple Support” uses tickets closed per hour. A team closes ambiguous cases quickly with generic answers. Throughput rises while customers reopen issues. A better decision picture can include independently sampled answer correctness, customer-confirmed resolution, reopen rate, waiting time and cost per accepted resolution. Which subset is worth collecting depends on stakes and volume; the library does not mandate five KPIs.

A counterexample is adopting an apparently balanced scorecard and assuming balance prevents manipulation. If all indicators share the same biased data source or no one can challenge classifications, the extra columns add little protection. Similarly, GitHub commits, lines changed or pull requests merged are activity records, not reliable measures of engineering value. See **github-operations-strategy** for how those records can supply evidence without becoming performance quotas.

### Limits
Attribution is difficult when markets, staffing, products and measurement all change. A before/after comparison does not isolate the intervention. Report uncertainty and alternative explanations. Keep a decision record of what evidence was available at the time; otherwise hindsight can make sound decisions look foolish and lucky decisions look skilled. Retire or revise metrics when behavior, customer mix or incentives change.

## Evidence and provenance for this section

Traceable claim anchors: `C-C19`, `C-C33`, `C-C34`, `C-C35`, `C-C36`, `C-C37`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[C-S09] Building a Practically Useful Theory of Goal Setting and Task Motivation: A 35-Year Odyssey** — Edwin A. Locke and Gary P. Latham. 2002-09; accessed 2026-10-26. [Source](https://doi.org/10.1037/0003-066X.57.9.705). Evidence: established; verified passage: American Psychologist 57(9), pp. 705–717; goal mechanisms and moderators, pp. 706–708. Limits: Author synthesis includes laboratory and field tasks with ability, commitment, feedback and task-complexity conditions. Does not validate any particular OKR/SMART implementation or agent motivation analogy.
- **[C-S10] Goals Gone Wild: The Systematic Side Effects of Overprescribing Goal Setting** — Lisa D. Ordóñez, Maurice E. Schweitzer, Adam D. Galinsky and Max H. Bazerman. 2009-02-01; accessed 2026-10-26. [Source](https://doi.org/10.5465/amp.2009.37007999). Evidence: heuristic; verified passage: Academy of Management Perspectives 23(1), pp. 6–16; executive overview and side-effect mechanisms. Limits: Critical synthesis, not evidence that all goals cause misconduct or that goal-setting evidence is invalid. Includes examples with limited causal identification.
- **[C-S28] Seven Pitfalls to Avoid when Running Controlled Experiments on the Web** — Thomas Crook, Brian Frasca, Ron Kohavi and Roger Longbotham. 2009-06-28; accessed 2026-10-26. [Source](https://doi.org/10.1145/1557019.1557139). Evidence: heuristic; verified passage: Author ExP Platform abstract: statistical assumptions, robots and Simpson’s paradox during ramp-up. Limits: Operational lessons from Microsoft online experiments; not every statistical prescription assessed. Supports need for design/instrumentation checks, not any universal experiment sample size.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.
