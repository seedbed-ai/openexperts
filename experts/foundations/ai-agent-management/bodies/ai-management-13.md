# Capability development, deployment and lifecycle management

Section identifier: `ai-management-13`. Independent module: `urn:seedbed-ai:rkms:ai-agent-management:ai-management-13` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-management` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Develop, release, maintain and retire capabilities based on evidence.

**Scope and applicability:** Pilot design, versioning, monitoring, change and decommissioning.

**Conceptual prerequisites:** `ai-management-08`, `ai-management-09`, `ai-management-12`

**Supplementary cross-references:** `business-management-strategy`, `github-operations-strategy`, `ai-management-05`. These references do not grant authority, cause retrieval or impose required dependencies.

A reusable agent capability is more than a prompt. It includes its intended task class, model/tool configuration, knowledge dependencies, acceptance evidence, permitted operating scope, monitoring and recovery arrangement. Changing any of these can change behavior. Treat a new prompt, model alias, tool version, retrieval corpus or permission as a candidate release whose significance depends on its consequences, rather than assuming only application code changes matter.

**Original synthesis — develop from a real bottleneck.** Begin with a task whose outcome matters and whose current failure or cost is understood. Collect representative public, synthetic or properly authorized examples. Improve the smallest deficient component: clearer tool affordances, missing knowledge, deterministic validation, better context selection, a different model or revised orchestration. Use error analysis to choose the intervention. Fine-tuning, more agents or a larger memory are options, not default maturity milestones. If the failure is absent authority or a wrong business objective, model training is not the repair.

A practical release record can identify intended use and exclusions; accountable owner or governing role; input/output and tool contracts; model, prompt, knowledge and evaluator versions; representative test results and uncertainty; current permissions; operating limits; incident and rollback paths; and a review trigger. Keep it proportionate. A small internal drafting assistant may need a short record and a regression set; a widely deployed effectful assistant needs stronger evidence and controls. This is a portable pattern, not a mandated hierarchy, certification or project-management methodology.

NIST's voluntary GenAI profile suggests inventorying systems and dependencies, retaining evaluation history and providing deactivation/decommissioning mechanisms. Those actions help make changes reviewable, but completing a framework checklist is not proof of safety or legal compliance. [B-C18] [B-S16]

**Deployment options.** Offline evaluation can precede shadow operation, where the candidate produces recommendations without changing the live outcome. A bounded pilot can restrict task classes, users, tools or resource limits. Compare against the current process with an explicit plan for observing both benefits and failures. Sampling may suit some quality checks, while forbidden effects need enforcement. Expansion should be a decision based on evidence and customer preference, not an automatic reward for a high benchmark score. Re-evaluate when the operating distribution changes.

**Worked lifecycle.** A fictional archive assistant drafts metadata for public documents. The team first evaluates date extraction and language coverage, then samples draft records for curator review. A later request to delete duplicates is a new effect class: deletion errors have different recovery costs, so prior extraction accuracy does not establish readiness. The team can keep deletion human-executed, implement a reversible quarantine or decline the feature. This is a legitimate product choice even if the model can generate deletion commands.

Maintain a capability inventory that supports retirement as well as expansion. Decommissioning may require revoking credentials, cancelling pending tasks, preserving evidence under retention rules, removing stale triggers and documenting what future tasks should use instead. An old agent must not continue acting because its scheduler or token outlived the replacement. Test the shutdown path, including outstanding tool calls and delayed messages, as described in **ai-management-05**.

**Failure modes and open questions.** Benchmark chasing can optimize a capability for visible tests while reducing actual usefulness. Silent provider updates can invalidate previous evidence. A reviewer or router can drift along with the agent it evaluates. Self-improvement loops can amplify evaluator mistakes unless changes remain versioned and checked against held-out outcomes. Reliable autonomous capability development across changing tasks remains an open research and engineering problem; do not promise recursive improvement or durable organizational learning simply because the system writes its own notes. Related knowledge: **business-management-strategy** on experimentation and **github-operations-strategy** on reproducible release artifacts.

## Evidence and provenance for this section

Traceable claim anchors: `B-C18`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[B-S16] Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile (NIST AI 600-1)** — Chloe Autio et al. / NIST. 2024-07-26; accessed 2026-10-26. [Source](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf). Evidence: heuristic; verified passage: GOVERN 1.5–1.7 pp.16–17; MEASURE 2.6–2.9 pp.32–35; publication page confirms voluntary profile. Limits: Voluntary suggested actions, not empirical proof of safety or a universally mandatory compliance checklist; legal duties depend on context.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.
