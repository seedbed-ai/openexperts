# Observability, auditability and incident response

Section identifier: `ai-management-09`. Independent module: `urn:seedbed-ai:rkms:ai-agent-management:ai-management-09` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-management` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Capture useful events and connect failures to an authorized response.

**Scope and applicability:** Traces, semantic monitoring, audit evidence and incident containment.

**Conceptual prerequisites:** `ai-management-06`, `ai-management-08`

**Supplementary cross-references:** `ai-agent-internals`, `github-operations-strategy`, `business-management-strategy`, `ai-management-12`. These references do not grant authority, cause retrieval or impose required dependencies.

*Observability* supports understanding what the system did from available signals. *Auditability* supports reconstructing a consequential action's inputs, authority, effects and evidence. Neither requires exposing purported internal reasoning. A model's explanation is an output to inspect, not privileged access to its hidden computation. Keep observable events, evidence and model assertions distinguishable; **ai-agent-internals** explains the limits of introspection.

Google SRE practice separates externally visible symptoms from internal causes and warns that noisy alerts consume human attention. For an agent service, infrastructure signals such as latency, traffic, errors and saturation need semantic companions: accepted task outcomes, invalid-tool attempts, blocked unauthorized effects, stale-state conflicts, human correction and unresolved operation states. A low API error rate can coexist with confidently wrong business actions. [B-C29] [B-S26]

**Original synthesis — record causally useful events.** For material work, correlate the task and operation identifiers; model/tool and prompt or policy versions; input/output artifact references; relevant authorization decision; tool request/result status; resource version; start/end times; retries; cancellations; and the evidence used to declare success. Prefer protected references or hashes where full content is unnecessary. Keep secrets, unnecessary personal data and unrelated confidential material out of logs. A trace that reconstructs every prompt but cannot identify the actual resource changed is a weak audit record.

OpenTelemetry's inspected GenAI agent conventions define agent and tool spans but are explicitly in Development. They can help interoperability, provided an implementation pins or records the adopted snapshot and expects migration. An instrumentation convention does not guarantee that every tool call is captured or that a reported success is truthful. [B-C21] [B-S18]

Define service-level objectives around the user outcome and the acceptable consequence of failure. A support drafting service might care about accepted responses within a time target and correction burden. A financial control may need a distinct objective for zero unauthorized disbursements, with stronger enforcement than statistical sampling. Do not permit a good average to compensate for a forbidden action. Alert thresholds should identify an actionable condition and the person or role able to respond. Dashboards are not a substitute for an owned response path.

**Worked incident.** A fictional document assistant sends a message twice after an ambiguous timeout. Stop new sends for the affected operation class, preserve a protected record of task/operation identities and delivery receipts, identify affected recipients and reconcile what actually occurred. Acknowledge uncertainty where receipt information is incomplete. Corrective communication, deletion or rollback may themselves require authority and may not fully undo harm. Restore only after the cause and remaining exposure are understood enough for the authorized operator's decision. [B-C37]

NIST's voluntary GenAI profile suggests incident review, documented responsibilities, retention and safe deactivation mechanisms. Apply these proportionately to the deployment, rather than converting every routine defect into a large governance process. [B-C18] [B-S16]

**Failure modes and limits.** Log sampling can miss a rare harmful action; comprehensive logging can create a privacy and access-control liability. Attackers can place instruction-like content in logs that later agents read. Treat logs as evidence of varying trust, not as a new command channel. An incident response should distinguish model error, malicious input, credential misuse, stale state, a duplicate operation and a faulty evaluator. “Improve the prompt” is inadequate when the enforcement point or tool contract is wrong. Related knowledge: **github-operations-strategy** for audit evidence and **business-management-strategy** for risk ownership and stakeholder communication.

## Evidence and provenance for this section

Traceable claim anchors: `B-C18`, `B-C21`, `B-C29`, `B-C37`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[B-S16] Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile (NIST AI 600-1)** — Chloe Autio et al. / NIST. 2024-07-26; accessed 2026-10-26. [Source](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf). Evidence: heuristic; verified passage: GOVERN 1.5–1.7 pp.16–17; MEASURE 2.6–2.9 pp.32–35; publication page confirms voluntary profile. Limits: Voluntary suggested actions, not empirical proof of safety or a universally mandatory compliance checklist; legal duties depend on context.
- **[B-S18] Semantic Conventions for GenAI agent and framework spans** — OpenTelemetry project. publication/update date unavailable; accessed 2026-10-26. [Source](https://raw.githubusercontent.com/open-telemetry/semantic-conventions-genai/main/docs/gen-ai/gen-ai-agent-spans.md). Evidence: documented-behavior; verified passage: Status Development; create_agent/invoke_agent/execute_tool spans and attributes. Limits: Unpinned main-branch document, explicitly Development; exact attribute names may change. Use inspected snapshot for interoperability decisions.
- **[B-S26] Site Reliability Engineering, Chapter 6: Monitoring Distributed Systems** — Rob Ewaschuk / Google SRE. 2016; accessed 2026-10-26. [Source](https://sre.google/sre-book/monitoring-distributed-systems/). Evidence: heuristic; verified passage: Why Monitor; symptom/cause distinction; four golden signals; alert noise. Limits: Service engineering experience. Infrastructure health does not establish semantic task correctness or absence of unauthorized effects.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.
