# Training, post-training and what changes during use

Section identifier: `ai-internals-04`. Independent module: `urn:seedbed-ai:rkms:ai-agent-internals:ai-internals-04` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-internals` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Distinguish learned capability, preference shaping and runtime adaptation.

**Scope and applicability:** Pretraining, SFT, preference learning, RL, distillation and weight versus state updates.

**Conceptual prerequisites:** `ai-internals-01`, `ai-internals-03`

**Supplementary cross-references:** `ai-agent-management`, `business-management-strategy`. These references do not grant authority, cause retrieval or impose required dependencies.

**Pretraining** adjusts parameters to an objective over a training corpus. For a causal language model, prediction loss rewards improved token prediction; data selection and training design affect which patterns become useful. **Supervised fine-tuning (SFT)** trains on desired responses or trajectories. **Preference optimization** uses comparisons or rewards to favor some outputs. These are related but different interventions, and a good score on their objective is not a proof of truthfulness, authorization or fitness for a customer's work. [A-C09; A-S05, A-S02]

One documented InstructGPT recipe uses SFT, a learned preference reward model and PPO reinforcement learning. Llama 3 describes SFT and direct preference optimization. DeepSeek's R1 work studies reasoning behavior from RL, with R1-Zero and final R1 following different pipelines. Thus “trained with RL” does not identify a complete training history. Reward availability, base capability, data and later stages matter. [A-C09; A-S05, A-S02, A-S06]

**Distillation** uses outputs or other signals from a teacher to train a student. **Fine-tuning** changes weights; **retrieval** or prompt examples provide information for an inference; **external memory** changes stored state. Reflexion explicitly uses linguistic feedback in an episodic buffer instead of weight updates. A system can improve the next attempt by changing context while the underlying model stays fixed. Calling all of this “learning” without qualification obscures what persists and what can be audited. [A-C10; A-S11, A-S14]

**Original engineering synthesis — select the intervention by defect.** If a model lacks current facts, retrieval may be more appropriate than retraining. If arguments are malformed, tool contracts or constrained outputs may help. If behavior systematically misses a specialized task, examples, a different model, fine-tuning or deterministic code may be candidates. If the objective is wrong, more training toward it can worsen the product. Changing weights is a substantial lifecycle choice with data rights, evaluation and rollback implications; a prompt fix has different costs and failure modes.

**Worked example.** A fictional procurement assistant uses yesterday's inventory after a stock update. This is primarily a freshness/state problem. Fine-tuning on historical inventory would not make live stock authoritative. Retrieve the current authorized inventory, retain its timestamp and verify before committing an order. Conversely, a stable extraction format used at high volume might benefit from supervised examples if measured against simpler schema validation and routing.

**Counterexample.** “It corrected itself, so it permanently learned our preference” is not justified by one conversation. The correction may survive only in the visible history, a saved preference store, a summary, or a separate training process. The Guide should report the actual saved artifact and scope of persistence. It should not promise that future sessions or providers will inherit a change without evidence. Module B covers capability lifecycle decisions; Module C connects capability investment to business value.

## Evidence and provenance for this section

Traceable claim anchors: `A-C09`, `A-C10`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[A-S02] The Llama 3 Herd of Models** — Llama Team, AI at Meta. 2024-11-23 (v3); accessed 2026-10-26. [Source](https://arxiv.org/html/2407.21783v3). Evidence: documented-behavior; verified passage: §§2, 3.2, 4.1, 7.2, 8.2. Limits: Self-reported model development; details apply to the reported Llama 3 models and experiments, not all later Llama or proprietary endpoints.
- **[A-S05] Training language models to follow instructions with human feedback** — Long Ouyang et al.. 2022-03-04 (v1); NeurIPS 2022; accessed 2026-10-26. [Source](https://arxiv.org/html/2203.02155v1). Evidence: documented-behavior; verified passage: §3.1 methodology; §§5.2–5.4 limitations. Limits: Historical InstructGPT experiments; no current model recipe inferred.
- **[A-S06] DeepSeek-R1 incentivizes reasoning in LLMs through reinforcement learning** — Daya Guo et al. / DeepSeek-AI. 2025-09-17; accessed 2026-10-26. [Source](https://www.nature.com/articles/s41586-025-09422-z). Evidence: limited-empirical; verified passage: Abstract; reinforcement learning stages; capability limitations. Limits: Developer evaluation of a particular base model/reward regime; no proof of general reasoning or proprietary-system equivalence.
- **[A-S11] Reflexion: Language Agents with Verbal Reinforcement Learning** — Noah Shinn et al.. 2023-10-10 (v4); NeurIPS 2023; accessed 2026-10-26. [Source](https://arxiv.org/abs/2303.11366). Evidence: limited-empirical; verified passage: Abstract: linguistic feedback and episodic memory instead of weight updates. Limits: Inspected abstract supports method only; no benchmark number imported.
- **[A-S14] MemGPT: Towards LLMs as Operating Systems** — Charles Packer et al.. 2024-02-12 (v2); accessed 2026-10-26. [Source](https://arxiv.org/html/2310.08560v2). Evidence: emerging; verified passage: §2 context tiers, queue manager and function executor. Limits: An OS analogy and evaluated research architecture, not literal unlimited working memory or mandatory design.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.
