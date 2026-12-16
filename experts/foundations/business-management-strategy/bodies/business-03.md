# Customer discovery, product strategy and market validation

Section identifier: `business-03`. Independent module: `urn:seedbed-ai:rkms:business-management-strategy:business-03` version `0.1.0`. Part of `urn:seedbed-ai:rkms:business-management-strategy` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Separate evidence about a problem, a solution and a sustainable exchange.

**Scope and applicability:** Discovery research, segmentation, adoption, business-model testing and product sequencing.

**Conceptual prerequisites:** `business-01`, `business-02`

**Supplementary cross-references:** `ai-agent-internals`, `ai-agent-management`. These references do not grant authority, cause retrieval or impose required dependencies.

### What is being validated
A product hypothesis usually bundles several claims: someone has a meaningful problem; a proposed intervention helps; the person can adopt it; a buyer or sponsor will support it; and delivery can remain viable. Evidence for one does not automatically support the others. A prototype demonstration may establish technical feasibility while leaving willingness to pay, switching costs, distribution and support economics unresolved.

NSF I-Corps documents customer and industry discovery as experiential investigation intended to inform business-model decisions and gather first-hand evidence for or against product-market fit. This verifies a recognized method, not the proposition that interviews ensure a successful venture. [C-S07] Camuffo and colleagues' four-trial replication involving 759 firms found that teaching a scientific approach increased idea termination and produced more focused pivot patterns; the original trial's simple linear increase in pivot counts did not replicate across later trials. Learning can rationally lead to stopping. [C-S06]

### Research design — original synthesis
Start with a specific segment and situation rather than a generic persona. Ask about recent behavior, existing alternatives, consequences and constraints. Distinguish the user's description from the researcher's interpretation. Avoid questions that embed the preferred answer. “Would an intelligent assistant help?” invites agreeable speculation. “Show the last time this task failed, what you did and what it cost” can expose the actual mechanism and available evidence.

Interviews reveal language, context and plausible hypotheses. They are vulnerable to selection, courtesy, recall and interviewer effects. Observations, paid pilots, repeat use, retention and independently recorded outcomes can test different parts of the argument. Payment is meaningful but can also reflect procurement experimentation, relationships or subsidies. A landing-page conversion shows response to a message and channel under those conditions, not durable retention or value.

Rank uncertainties by the combination of how decision-relevant they are, how weak current evidence is, and how expensive it would be to discover the truth later. Test the assumption most likely to invalidate a costly commitment before optimizing secondary features. If legal permission to use data is the bottleneck, a more polished model demonstration may not reduce the main uncertainty.

Product strategy translates the learning into a choice of users, outcomes, capabilities and sequence. A roadmap can communicate intent and dependencies without pretending to guarantee dates for unresolved research. Distinguish an outcome commitment from a tentative solution and from an experiment. An MVP should be the smallest intervention that can test an important hypothesis acceptably; “minimum” is no excuse to omit necessary safety, accessibility or authorization.

### Worked example
Fictional “Harbor Forms” proposes an agent that prepares grant applications. Ten enthusiastic interviews suggest that writing is painful. Observation shows that the real delay is collecting authorized budget and evidence. A bounded pilot instead prepares an evidence checklist and drafts from supplied records, with applicants approving submissions. Adoption and completion time improve only if source collection improves; fluent generated prose alone would not validate the initial causal story. Consult **ai-agent-internals** for hallucination and provenance limits, and **ai-agent-management** for pilot evaluation and human approval.

A counterexample is generating synthetic customer interviews and counting them as market evidence. Model simulations can help prepare questions or explore hypotheses, but they do not substitute for observations of real customers. Likewise, summarizing five interviews into a precise market-wide demand percentage creates unsupported quantitative certainty.

### Limits and selection criteria
Small samples can reveal serious usability failures without estimating population prevalence. Randomized experiments can estimate a defined effect but require sufficient traffic, sound assignment and measurement; low-volume enterprise sales may need staged case evidence and careful comparison instead. Avoid treating absence of statistical significance as proof of no meaningful effect. See business-13 for experiment interpretation. Preserve disconfirming cases, segment differences and abandoned ideas so later agents do not mistake the surviving narrative for the entire evidence base.

## Evidence and provenance for this section

Traceable claim anchors: `C-C02`, `C-C09`, `C-C10`, `C-C11`, `C-C12`, `C-C63`, `C-C65`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[C-S06] A scientific approach to entrepreneurial decision-making: Large-scale replication and extension** — Arnaldo Camuffo, Alfonso Gambardella, Danilo Messinese, Elena Novelli, Emilio Paolucci and Chiara Spina. 2024-03-25; accessed 2026-10-26. [Source](https://doi.org/10.1002/smj.3580). Evidence: limited-empirical; verified passage: Strategic Management Journal 45(6), pp. 1209–1237; sections 5–7 and Tables 2, 4, 5. Limits: 759 firms in four entrepreneurial-training RCTs. Termination and pivot results context-bound; theoretical mechanism interpretation is not separately experimentally identified.
- **[C-S07] NSF National Innovation Corps Teams program** — U.S. National Science Foundation. publication/update date unavailable; accessed 2026-10-26. [Source](https://www.nsf.gov/funding/opportunities/nsf-national-innovation-corps-teams-nsf-national-i-corps-tm). Evidence: documented-behavior; verified passage: Synopsis and program outcomes: customer/industry discovery, first-hand evidence, business-model decision. Limits: Program description documents a method and intended outcomes; does not prove commercial success. Funding rules and eligibility excluded from reusable guidance.
- **[C-S24] Reassessing the evidence for business training doesn’t work** — David McKenzie / World Bank. 2020-09-21; accessed 2026-10-26. [Source](https://blogs.worldbank.org/en/impactevaluations/reassessing-evidence-business-training-doesnt-work). Evidence: limited-empirical; verified passage: Earlier evidence limitations and later meta-analysis comparison. Limits: Researcher synthesis focused on small businesses in developing countries. Average training estimates and low-power nulls do not predict individual returns or validate arbitrary consulting.
- **[C-S27] Oslo Manual 2018, Chapter 3: Concepts and definitions for measuring business innovation** — OECD / Eurostat. 2018; accessed 2026-10-26. [Source](https://www.oecd.org/en/publications/oslo-manual-2018_9789264304604-en/full-report/component-9.html). Evidence: documented-behavior; verified passage: §3.2.1 paragraphs 3.9–3.18, §3.51–3.55, §3.69 and §3.77. Limits: Statistical measurement convention; not a product-success framework or proof that innovation is socially beneficial. No single agreed business-model-innovation definition asserted.
- **[C-S29] Cochrane Handbook, Chapter 8: Assessing risk of bias in a randomized trial** — Julian P. T. Higgins, Jelena Savović, Matthew J. Page, Roy G. Elbers and Jonathan A. C. Sterne / Cochrane. 2019-10 (chapter update; cited in handbook version 6.5, 2024); accessed 2026-10-26. [Source](https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current/chapter-08). Evidence: established; verified passage: §8.2.2, §8.2.3, §8.3 and §§8.5–8.7. Limits: Healthcare review context; general causal-design mechanisms transfer, but this module does not mandate clinical-trial RoB 2 procedures for business experiments.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.
