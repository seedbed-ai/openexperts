# Uncertainty, calibration, hallucinations and verification

Section identifier: `ai-internals-10`. Independent module: `urn:seedbed-ai:rkms:ai-agent-internals:ai-internals-10` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-internals` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Choose verification that addresses the real uncertainty.

**Scope and applicability:** Confidence, factuality, grounding, abstention and external checks.

**Conceptual prerequisites:** `ai-internals-05`, `ai-internals-09`

**Supplementary cross-references:** `ai-agent-management`, `business-management-strategy`. These references do not grant authority, cause retrieval or impose required dependencies.

**Uncertainty** is a limitation in what can be established. It may concern missing facts, ambiguous intent, a changing world, model error or conflicting evidence. **Calibration** asks whether predictions assigned a given probability are correct at roughly that frequency under a defined distribution. It is an aggregate relationship, not a certificate for one answer. Kadavath et al. found useful self-evaluation behavior in studied settings but also difficulty with calibration on new tasks. A model saying “95% confident” does not by itself supply a validated probability. [A-C22; A-S18]

**Hallucination** is used broadly for unsupported or false generation. Distinguish a wrong fact, a misreading of a source, a fabricated citation, a flawed inference and a false statement that an action occurred. Farquhar et al.'s semantic-entropy method targets inconsistent arbitrary errors by comparing meanings across samples; it explicitly does not guarantee factuality when outputs are consistently wrong. Agreement among generated answers is therefore evidence about consistency, not an oracle. [A-C23; A-S19]

**Original engineering synthesis — verify the bottleneck.** For arithmetic, recompute from explicit inputs. For a citation, open the source and check the supporting passage. For a code change, reproduce the bug and test relevant behavior. For a business claim, inspect definitions and underlying records. For an external action, inspect its resulting state. Ask whether the check shares the original failure path: another model using the same stale source may simply repeat the error. Different model names or reviewer personas do not automatically yield independent evidence. [A-C24]

Verification has scope. Passing tests supports what those tests cover. Finding one supporting passage does not establish that no exception exists elsewhere. A well-designed check can be cheap for a narrow deterministic fact and expensive for an uncertain strategic judgment. Allocate effort by consequence, reversibility and information value; avoid both unchecked confident action and ceremonial verification that does not change the decision.

**Worked example.** A fictional planning assistant calculates runway from a cash balance and monthly burn. First verify dates, unrestricted cash, whether burn means net cash use, one-time outflows and commitments. Recomputing division perfectly will not repair a wrong denominator. If a business expects volatile revenue, provide scenarios rather than a falsely precise survival date. Module C explains the financial interpretation; this section explains why fluent calculation needs an evidence contract.

**Counterexample.** Asking the same model “are you absolutely certain?” can elicit a stronger tone without new evidence. Asking it to enumerate assumptions and construct a counterexample may expose a defect, but it remains a candidate check rather than confirmation. A qualified answer with an explicit unresolved fact can be more decision-useful than a confident average of correlated guesses.

**Decision guidance.** State what was checked, what passed, what remains uncertain and what would resolve it. Abstain or narrow the action when evidence is inadequate for the consequence. Do not abstain merely because perfect certainty is impossible: distinguish a reversible draft, a recommendation and an irreversible commitment. The customer determines acceptable tradeoffs within applicable boundaries; the knowledge module does not prescribe one universal confidence threshold.

## Evidence and provenance for this section

Traceable claim anchors: `A-C22`, `A-C23`, `A-C24`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[A-S18] Language Models (Mostly) Know What They Know** — Saurav Kadavath et al. / Anthropic. 2022-11-21 (v4); accessed 2026-10-26. [Source](https://arxiv.org/html/2207.05221v4). Evidence: limited-empirical; verified passage: §§3–5; §6.1 limitations. Limits: Not a guarantee that arbitrary verbal confidence or a provider probability is calibrated.
- **[A-S19] Detecting hallucinations in large language models using semantic entropy** — Sebastian Farquhar, Jannik Kossen, Lorenz Kuhn and Yarin Gal. 2024-06-19; accessed 2026-10-26. [Source](https://pmc.ncbi.nlm.nih.gov/articles/PMC11186750/). Evidence: limited-empirical; verified passage: Main: distinction between confabulations and systematic error; uncertainty method. Limits: Method targets a subset of hallucinations; entails sampling and equivalence estimation costs; no factuality guarantee.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.
