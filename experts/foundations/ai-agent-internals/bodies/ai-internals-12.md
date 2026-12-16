# Multimodal capabilities: observation pipelines and constraints

Section identifier: `ai-internals-12`. Independent module: `urn:seedbed-ai:rkms:ai-agent-internals:ai-internals-12` version `0.1.0`. Part of `urn:seedbed-ai:rkms:ai-agent-internals` version `0.1.0`. **AI-authored reviewed draft; not action authorization.**

**Purpose:** Use images, audio and video as fallible evidence.

**Scope and applicability:** Representation, preprocessing, cross-modal reasoning and verification.

**Conceptual prerequisites:** `ai-internals-01`, `ai-internals-03`, `ai-internals-10`

**Supplementary cross-references:** `ai-agent-management`, `business-management-strategy`. These references do not grant authority, cause retrieval or impose required dependencies.

**Multimodal** systems process or generate more than one kind of signal, such as text, images, audio or video. Architectures differ: Llama 3 describes adapter-based vision/speech experiments, whereas GPT-4o's system card describes end-to-end processing across text, vision and audio. A model family supporting a modality does not establish that a particular endpoint, deployment or tool exposes it. Inspect the actual contract and input path. [A-C28; A-S02, A-S28]

An observation can pass through capture, cropping/resizing, frame sampling, encoding, transcription or retrieval before reaching a model. Each stage can remove or alter information. Official vision documentation identifies limitations including small text, approximate counting and precise spatial localization. Audio systems can also produce incorrect or ungrounded content. A plausible description is an interpretation of supplied signals, not a guaranteed measurement of the world. [A-C29; A-S29, A-S28]

**Original engineering synthesis — separate perception from decision.** Record what was actually supplied: image/page, time interval, resolution/detail setting if known, frame selection, transcript and source. Ask which decision depends on exact perception. A rough visual summary may suffice for triage; extracting financial totals or verifying a hazardous configuration requires stronger checks. Do not infer unseen frames, inaudible words, hidden UI state or a person's intentions from appearance alone.

Cross-check with a more direct source when available. A chart image can communicate structure, but underlying data is preferable for exact calculation. A screenshot can demonstrate a visible state, but an authenticated API or local file may provide more precise values. A transcript can make audio searchable while losing timing, emphasis or speaker uncertainty. Retain the distinction rather than treating modalities as interchangeable copies.

**Worked example.** A fictional agent reviews a photographed equipment checklist. It reads a small unchecked box as checked and reports compliance. The defensible workflow is to identify unreadable regions, inspect a clearer authorized view or source record, and separate “appears checked” from confirmed completion. Even a perfect reading would establish what the checklist says, not prove the equipment was inspected.

**Counterexample.** Refusing all visual evidence because models can err can also harm decisions: an image may contain the only available evidence of a UI defect. Use it with the appropriate claim ceiling. Describe the visible symptom and conditions, reproduce where possible, and avoid inferring an unobserved cause. For a user-facing design task, subjective human preference may appropriately control acceptance even if machine perception is technically accurate.

**Limits and maintenance.** Preprocessing, supported file types, token accounting, resolution, streaming and output modalities change quickly. Keep current adapter/API instructions separate from durable concepts and retest after upgrades. Multimodal prompt injection is still a trust-boundary issue: instructions embedded in an image or spoken by an untrusted recording do not gain authority from their modality. Module B supplies oversight choices; Module C determines what evidence is adequate for the customer or business decision.

## Evidence and provenance for this section

Traceable claim anchors: `A-C28`, `A-C29`. The supplementary claim register maps these anchors to statements, evidence classes, qualifications and sources. Source keys cited in the body are resolved below, so this standalone body does not depend on a hidden source-register fetch.

- **[A-S02] The Llama 3 Herd of Models** — Llama Team, AI at Meta. 2024-11-23 (v3); accessed 2026-10-26. [Source](https://arxiv.org/html/2407.21783v3). Evidence: documented-behavior; verified passage: §§2, 3.2, 4.1, 7.2, 8.2. Limits: Self-reported model development; details apply to the reported Llama 3 models and experiments, not all later Llama or proprietary endpoints.
- **[A-S28] GPT-4o System Card** — OpenAI. 2024-08-08; accessed 2026-10-26. [Source](https://openai.com/index/gpt-4o-system-card/). Evidence: documented-behavior; verified passage: Introduction; observed safety challenges and audio hallucinations. Limits: Historical developer report; not all advertised modalities are necessarily exposed by any particular endpoint.
- **[A-S29] Images and vision** — OpenAI API documentation. publication/update date unavailable; accessed 2026-10-26. [Source](https://developers.openai.com/api/docs/guides/images-vision). Evidence: documented-behavior; verified passage: Limitations section. Limits: Mutable provider-specific documentation; does not quantify errors for a particular customer image.

## Use and maintenance boundary

Preserve the stated evaluation conditions, source limitations and distinctions between description and advice. Check mutable platform/provider details before consequential use. Reading or verifying bytes is not authorization, factual validation, faithful model introspection, model ingestion or evidence of operational Guide integration. License assertion: `NOASSERTION`. Publisher assertion: Seedbed AI LLC; AI-authored research and review perspectives are not independent human approval.
