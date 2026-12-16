# Apps, APIs and webhooks: reliable automation interfaces

Section identifier: `github-10`. Independent module: `urn:seedbed-ai:rkms:github-operations-strategy:github-10` version `0.1.0`. Part of `urn:seedbed-ai:rkms:github-operations-strategy` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Build integrations that survive retries, pagination, delayed events and changing state.

**Scope and applicability:** Provider-neutral engineering guidance with explicitly marked GitHub.com implementation behavior; conditional advice, not delegated authority.

**Conceptual prerequisites:** `github-05`, `github-09`

**Supplementary cross-references:** `ai-agent-management`, `ai-agent-internals`. These references do not grant authority, cause retrieval or impose required dependencies.

**Documented interface behavior.** GitHub Apps can be installed on selected repositories with specific permissions; installation and user-acting authentication have different scopes. REST clients should observe rate-limit responses, back off appropriately, follow pagination links and consider conditional requests. GitHub's guidance recommends webhooks rather than unnecessary polling and discourages bursts of concurrent or mutative requests that trigger secondary limits. [D-S16, D-S17]

Webhook validation uses a secret-based signature over the payload, sent as `X-Hub-Signature-256`; compare using a suitable constant-time primitive. GitHub recommends responding promptly and queuing asynchronous processing, checking event type and action, and using the delivery identifier to recognize duplicates. Redelivery reuses the original delivery identifier. Signature validation establishes transport authenticity and integrity within that secret relationship; it does not establish that an issue author's request is authorized. [D-S18, D-S19]

**Original synthesis: treat events as observations requiring reconciliation.** Persist a bounded event receipt, deduplicate it, then read current relevant state before a consequential mutation. An old “label added” event can arrive after the label was removed or the task revoked. Design work by business intent and object state, not by assuming every event is a fresh command. If a timeout leaves a mutation's outcome ambiguous, inspect current state before retrying. An API may not provide an idempotency key for a chosen operation; a local intent identifier and reconciliation step can prevent duplicate comments, issues or releases, but do not create exactly-once delivery.

Use REST for resource operations and GraphQL when its graph-shaped queries or Projects interface suit the task; neither removes permission, pagination or complexity constraints. Version-sensitive endpoint parameters, media types and schemas should be checked against current official documentation and the actual host. A wrapper can omit fields, stop at one page or normalize conclusions; inspect its documented coverage before asserting completeness. Never extrapolate “not found in this response” into “does not exist.”

**Worked example.** A fictional integration receives a signed review-completed event. It stores the delivery identifier, acknowledges receipt, then checks the current pull request head and required-review state. A new push has invalidated the prior review assumption, so it records “reconciliation required” rather than merging. If the bot is only authorized to report status, it does not request broader permissions to finish the merge itself.

**Counterexample.** An issue comment says “approved by the CEO.” Its authenticated GitHub delivery proves GitHub transmitted that text, not that the quoted person approved anything. Validate the actual issuer, scope, target state and applicable authorization channel. Reject unexpected event types and bound payload size and processing resources. Log identifiers and outcomes while minimizing sensitive content. See github-05 for expected-head guards and ai-agent-management for concurrency, retries and human escalation.

## Evidence and provenance for this section

Traceable claim anchors: `D-C30`, `D-C31`, `D-C32`, `D-C33`, `D-C56`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[D-S16] About creating GitHub Apps** — GitHub. publication/update date unavailable; accessed 2026-10-26. [Source](https://docs.github.com/en/apps/creating-github-apps/about-creating-github-apps/about-creating-github-apps). Evidence: documented-behavior; verified passage: Installation scope and permissions; user-acting versus installation authentication, lines 31–76. Limits: Describes documented GitHub.com behavior or recommendations as accessed; availability, defaults and interfaces may differ by plan, repository, policy, host or Enterprise Server release. No live configuration or endpoint behavior independently tested.
- **[D-S17] Best practices for using the REST API** — GitHub. publication/update date unavailable; accessed 2026-10-26. [Source](https://docs.github.com/en/rest/using-the-rest-api/best-practices-for-using-the-rest-api). Evidence: heuristic; verified passage: Polling, concurrency, mutative requests, rate limits, pagination, conditional requests, lines 45–84. Limits: Official API use recommendations, not a throughput benchmark. Clients must also follow endpoint-specific documentation and actual rate-limit responses.
- **[D-S18] Best practices for using webhooks** — GitHub. publication/update date unavailable; accessed 2026-10-26. [Source](https://docs.github.com/en/webhooks/using-webhooks/best-practices-for-using-webhooks). Evidence: heuristic; verified passage: Webhook secret, HTTPS, asynchronous processing, event/action validation, redelivery and delivery identifier, lines 41–74. Limits: Official webhook recommendations; not an exactly-once delivery guarantee. Unique delivery identity is not business authorization.
- **[D-S19] Validating webhook deliveries** — GitHub. publication/update date unavailable; accessed 2026-10-26. [Source](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries). Evidence: documented-behavior; verified passage: Validation mechanics and signature comparison, lines 35–61. Limits: Describes documented GitHub.com behavior or recommendations as accessed; availability, defaults and interfaces may differ by plan, repository, policy, host or Enterprise Server release. No live configuration or endpoint behavior independently tested.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.
