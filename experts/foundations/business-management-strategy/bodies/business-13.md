# Decision-making under uncertainty, experimentation and learning

Section identifier: `business-13`. Independent module: `urn:seedbed-ai:rkms:business-management-strategy:business-13` version `0.1.0`. Part of `urn:seedbed-ai:rkms:business-management-strategy` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Choose evidence and reversible tests that can change a consequential decision.

**Scope and applicability:** Forecasts, causal inference, hypotheses, experiments, null results, decision records and learning loops.

**Conceptual prerequisites:** `business-03`, `business-08`

**Supplementary cross-references:** `ai-agent-internals`, `ai-agent-management`. These references do not grant authority, cause retrieval or impose required dependencies.

### Decide what uncertainty matters
A decision can be uncertain because facts are missing, outcomes vary, the causal model is weak or stakeholders disagree about values. More data helps only some of these problems. A survey cannot resolve a value conflict about acceptable harm; a larger sample cannot correct an instrument that measures the wrong outcome. This distinction is original synthesis for practical use.

Represent a consequential choice as alternatives, plausible outcomes, assumptions and constraints. Where probabilities are defensible, expected-value reasoning can make trade-offs explicit. Where they are weakly grounded, show ranges or scenarios instead of invented confidence. Include the option to wait or gather information when delay is acceptable. The value of information comes from its ability to improve a decision, not from producing an interesting report. A perfect forecast that arrives after an irreversible commitment may have little decision value.

### Experiments and causal claims
**Original synthesis:** a useful test specifies a hypothesis, what observation would count for or against it, a unit of analysis, an intervention or comparison, relevant outcomes, a stopping/analysis rule and protections proportionate to risk. Random assignment helps separate the intervention from systematic differences between groups. It does not by itself fix missing outcomes, spillovers, biased instrumentation, selective exclusions or an outcome disconnected from value. [C-S29]

Operational experience from online experiments highlights mistakes in statistical assumptions, bot traffic and aggregation during treatment ramp-up. These are examples of why apparently precise experimental results can mislead. [C-S28] A before/after observation without a credible counterfactual is weaker causal evidence because seasonality, learning, selection or concurrent changes may explain the outcome. Case evidence can still guide action when a large experiment is impossible; label what it establishes and what it leaves open.

Camuffo and colleagues' 2024 replication illustrates both usefulness and limits. Across 759 firms in four trials, scientific-approach training increased termination probability by 9.8 percentage points in a pooled specification and yielded more focused pivot patterns. A simple linear effect on number of pivots did not replicate across later trials. These are findings in entrepreneurial-training contexts, not a guarantee that every “scientific” management method improves any business. [C-S06]

### Interpret results before storytelling
**Original synthesis:** distinguish the estimated effect from its uncertainty, practical importance and generalizability. A statistically detectable trivial change may not justify implementation. An imprecise null result does not establish zero effect. Look at the range of effects compatible with the design and data. Repeatedly inspecting ordinary significance tests and stopping at the first favorable result changes error properties; use an analysis approach suited to the actual monitoring plan and obtain statistical expertise when needed. [C-S30]

Separate exploratory findings from a predeclared confirmatory question. Learning from unexpected segments can be valuable without pretending those segments were predicted. Preserve negative results and changes in method. McKenzie's reassessment of business-training evidence notes that small samples, short follow-up, attrition and measurement problems limited earlier conclusions; absence of significant effects had been overinterpreted as proof that training did not work. [C-S24]

### Worked example
Fictional “Birch Desk” tests an agent that drafts support replies. The hypothesis is that it lowers human effort per correctly resolved case. A design compares similar authorized cases, measures editing and checking time as well as generation time, samples correctness and tracks reopened cases. It preserves the model configuration, prompts, task mix and analysis definitions. A result on common questions may justify use there while leaving unusual cases outside scope. **ai-agent-management** supplies task evaluation and economic design; **ai-agent-internals** explains why model behavior can vary with context.

The counterexample is comparing an agent's generation seconds with a human's complete service time, ignoring human verification and rework. Another is presenting a model's self-critique as independent validation. Independent evidence requires an appropriately separate observation or method, not merely a second confident paragraph.

### Learning and maintenance
A decision record can preserve the choice, evidence, uncertainty, expected consequences and review triggers. Compare later observations with those expectations. Update the causal model rather than simply celebrating success or blaming failure. Some lessons are local; promote them to general knowledge only with an explicit scope and evidence basis. Record which previous claims were superseded so retrieval does not silently combine incompatible versions.

## Evidence and provenance for this section

Traceable claim anchors: `C-C09`, `C-C35`, `C-C60`, `C-C61`, `C-C62`, `C-C63`, `C-C64`, `C-C65`, `C-C66`, `C-C67`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[C-S06] A scientific approach to entrepreneurial decision-making: Large-scale replication and extension** — Arnaldo Camuffo, Alfonso Gambardella, Danilo Messinese, Elena Novelli, Emilio Paolucci and Chiara Spina. 2024-03-25; accessed 2026-10-26. [Source](https://doi.org/10.1002/smj.3580). Evidence: limited-empirical; verified passage: Strategic Management Journal 45(6), pp. 1209–1237; sections 5–7 and Tables 2, 4, 5. Limits: 759 firms in four entrepreneurial-training RCTs. Termination and pivot results context-bound; theoretical mechanism interpretation is not separately experimentally identified.
- **[C-S24] Reassessing the evidence for business training doesn’t work** — David McKenzie / World Bank. 2020-09-21; accessed 2026-10-26. [Source](https://blogs.worldbank.org/en/impactevaluations/reassessing-evidence-business-training-doesnt-work). Evidence: limited-empirical; verified passage: Earlier evidence limitations and later meta-analysis comparison. Limits: Researcher synthesis focused on small businesses in developing countries. Average training estimates and low-power nulls do not predict individual returns or validate arbitrary consulting.
- **[C-S28] Seven Pitfalls to Avoid when Running Controlled Experiments on the Web** — Thomas Crook, Brian Frasca, Ron Kohavi and Roger Longbotham. 2009-06-28; accessed 2026-10-26. [Source](https://doi.org/10.1145/1557019.1557139). Evidence: heuristic; verified passage: Author ExP Platform abstract: statistical assumptions, robots and Simpson’s paradox during ramp-up. Limits: Operational lessons from Microsoft online experiments; not every statistical prescription assessed. Supports need for design/instrumentation checks, not any universal experiment sample size.
- **[C-S29] Cochrane Handbook, Chapter 8: Assessing risk of bias in a randomized trial** — Julian P. T. Higgins, Jelena Savović, Matthew J. Page, Roy G. Elbers and Jonathan A. C. Sterne / Cochrane. 2019-10 (chapter update; cited in handbook version 6.5, 2024); accessed 2026-10-26. [Source](https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current/chapter-08). Evidence: established; verified passage: §8.2.2, §8.2.3, §8.3 and §§8.5–8.7. Limits: Healthcare review context; general causal-design mechanisms transfer, but this module does not mandate clinical-trial RoB 2 procedures for business experiments.
- **[C-S30] Always Valid Inference: Bringing Sequential Analysis to A/B Testing** — Ramesh Johari, Leo Pekelis and David J. Walsh. 2019-07-16 (v3; first submitted 2015-12-15); accessed 2026-10-26. [Source](https://arxiv.org/abs/1512.04922v3). Evidence: established; verified passage: Abstract, monitoring-dependent sample size and sequential inference. Limits: Supports high-level caution about ordinary fixed-sample inference under continuous outcome-dependent monitoring; not a complete statistical procedure or claim that every sequential method has the same guarantees.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.
