# Risk management, controls, governance and ethical boundaries

Section identifier: `business-10`. Independent module: `urn:seedbed-ai:rkms:business-management-strategy:business-10` version `0.1.0`. Part of `urn:seedbed-ai:rkms:business-management-strategy` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Treat uncertainty and potential harm proportionately while preserving legitimate decision authority.

**Scope and applicability:** Risk identification, controls, assurance, conflicts of interest, compliance and AI accountability.

**Conceptual prerequisites:** `business-04`

**Supplementary cross-references:** `ai-agent-internals`, `ai-agent-management`, `github-operations-strategy`. These references do not grant authority, cause retrieval or impose required dependencies.

### Risk concerns objectives and affected people
Risk management asks how uncertain events and system behavior can affect objectives, obligations and people. It includes opportunities foregone as well as potential loss, while some rights and constraints cannot be traded away through an expected-value calculation. A compact risk description connects a cause or condition to an event, a consequence, exposure, current controls and a decision. A list of frightening nouns without these relationships is difficult to act on.

NIST AI RMF 1.0 organizes voluntary AI risk management around govern, map, measure and manage, with flexible, iterative application rather than an ordered checklist. It is not a legal certification and is under revision. [C-S20] OECD's corporate-governance principles describe a public-policy framework for sound governance; they do not replace a small organization's legal constitution or local law. [C-S21] COSO's overview frames internal control as useful beyond external financial reporting, while this library does not claim implementation of its full framework. [C-S22]

### Controls and assurance — original synthesis
A control is a measure intended to prevent, detect or reduce a particular failure. Examples include access restrictions, separation of initiation from approval, bounded transaction limits, independent reconciliation, tested backups and exception review. Select controls according to the concrete failure mechanism. Two people approving the same ambiguous evidence may be weaker than one qualified reviewer plus a technically enforced limit. A detective control that notices damage only after an irreversible event has a different role from a preventive control.

Distinguish a policy, its technical enforcement, evidence that it operated, and assurance about its effectiveness. A written prohibition is useful but not proof of enforcement. A successful test is bounded evidence, not proof that every bypass is impossible. Controls also create costs and new dependencies, so choose the smallest combination adequate to the consequence and exposure. Small teams unable to fully separate duties can consider compensating measures such as independent periodic reconciliation, transaction caps or external review, where legally appropriate.

Governance determines who can make and challenge decisions, how competing interests are handled and how rules change. Management executes within that system. An audit trail supports accountability but does not authorize the recorded action. A permission bit, an API response and a passed test likewise establish technical facts, not business consent. **github-operations-strategy** provides concrete repository examples; **ai-agent-management** addresses runtime enforcement and revocation.

### Ethics, compliance and conflicts
**Original synthesis:** ask who benefits, who bears risk, whose data or labor is used, who can refuse, and who can seek correction. Ethical judgment is broader than checking whether conduct is prohibited. Legal obligations vary with location, activity, sector, contracts and organizational form. A general module should identify the need for current jurisdiction-specific review, not issue blanket legal clearance.

Official U.S. DOJ guidance illustrates one consequential boundary: choosing AI-based hiring technology does not remove the employer's obligation to avoid unlawful disability discrimination. This is a U.S. ADA example, not a complete account of global employment law. [C-S26] Accountability should not disappear into a vendor contract or an automated score.

A conflict of interest exists when a secondary interest could improperly influence judgment about a primary duty. The existence of a conflict does not prove misconduct. Disclosure, recusal, independent evaluation or restrictions may be appropriate depending on the decision. An assistant should surface a relevant known conflict and its uncertainty, not secretly decide that a favored vendor's claim deserves more weight.

### Worked example and counterexample
Fictional “River Aid” wants an agent to rank grant applicants. Speed is attractive, but errors could exclude vulnerable people. A bounded pilot might use fictional or appropriately authorized cases, compare error patterns, preserve human appeal and limit the agent to recommendations until legitimate authorities approve a use. The business choice is whether the benefits justify the residual risk and affected people's burden; model accuracy alone does not settle it.

A counterexample is treating “human in the loop” as sufficient control while giving a reviewer seconds to approve a complex result without sources or meaningful power to intervene. Design oversight for comprehension, time and actual authority. Incident learning should update the causal risk model and affected people should receive the remedies required by policy and law, rather than merely adding another approval checkbox.

## Evidence and provenance for this section

Traceable claim anchors: `C-C15`, `C-C16`, `C-C45`, `C-C46`, `C-C47`, `C-C48`, `C-C49`, `C-C50`, `C-C51`, `C-C72`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[C-S20] Artificial Intelligence Risk Management Framework (AI RMF 1.0)** — Elham Tabassi / U.S. National Institute of Standards and Technology. 2023-01-26; accessed 2026-10-26. [Source](https://doi.org/10.6028/NIST.AI.100-1). Evidence: documented-behavior; verified passage: Official publication abstract and AIRC Core §5, functions and flexible use. Limits: Voluntary guidance, not legal compliance or certification. 1.0 is being updated; verify before current implementation claims.
- **[C-S21] G20/OECD Principles of Corporate Governance 2023** — OECD. 2023-09-11; accessed 2026-10-26. [Source](https://doi.org/10.1787/ed750b30-en). Evidence: documented-behavior; verified passage: Official publication abstract and table of contents. Limits: Primarily public corporate governance/policy framework; not binding local law and not an LLC, cooperative or startup constitution. Full detailed provisions not relied on.
- **[C-S22] Internal Control — Integrated Framework overview** — Committee of Sponsoring Organizations of the Treadway Commission (COSO). publication/update date unavailable; accessed 2026-10-26. [Source](https://www.coso.org/internal-control). Evidence: documented-behavior; verified passage: Guidance introduction and 2013 refresh description. Limits: Promotional/normative overview; not proof of control effectiveness or an assertion of COSO conformance. Five-component details intentionally not asserted from this summary.
- **[C-S26] Algorithms, Artificial Intelligence, and Disability Discrimination in Hiring** — U.S. Department of Justice, Civil Rights Division. 2022-05-12; accessed 2026-10-26. [Source](https://www.ada.gov/resources/ai-guidance/). Evidence: documented-behavior; verified passage: How ADA protects hiring; employers choosing hiring technology must avoid unlawful discrimination. Limits: Jurisdiction-specific and incomplete legal coverage. Thresholds, current enforcement, local laws and particular facts require current qualified review; no legal clearance inferred.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.
