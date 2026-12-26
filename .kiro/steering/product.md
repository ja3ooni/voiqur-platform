# Product Steering — Voiquyr v2 (BYOC Managed Voice AI)

> Status: planning spec only. No v2 application code exists yet.
> Scope of this spec: a **clean-slate v2 core**. The existing code in this repository (`voiquyr/`, `kiro/voiquyr/`) is treated as legacy and is **not** a dependency or starting point for v2.

## 1. Product vision

Voiquyr v2 is a **managed, self-hosted Voice AI platform** that customers plug their own telephony into. The customer connects their own SIP trunk (Bring Your Own Carrier, BYOC); Voiquyr runs the real-time conversation: it answers or places the call, understands speech, decides what to say, speaks back naturally, transfers to a human agent when needed, and reports results back to the customer's systems.

All AI inference is **self-hosted** (speech-to-text, language model, text-to-speech). No external AI APIs are required or called. This makes the platform deployable in a single region or datacenter chosen by the operator (for example Frankfurt for EU customers), which is the sovereignty story.

For regulated tenants, an optional **AnonReq PII gateway** can sit between speech-to-text and the language model so personal data is masked before model inference and restored before speech playback.

## 2. BYOC responsibility boundary

| Area | Customer (and their carrier) | Voiquyr platform |
|---|---|---|
| Telecom contract, SIP trunk, phone numbers, caller ID | Owns | Connects to the trunk the customer configures |
| Telecom compliance (e.g. India's DLT registration, TRAI rules, DNC/NCPR scrubbing, consent, calling hours) | Owns — customer is the calling party of record | Does not perform or certify; records the customer's acceptance of responsibility |
| Carrier billing / telecom minutes | Pays carrier directly | Not billed by Voiquyr |
| Call scripts, prompts, opening lines, outcome fields, escalation rules | Owns and authors | Stores, versions, and executes them |
| Real-time voice engine (SIP/RTP, VAD, turn-taking, barge-in, AMD) | — | Owns and operates |
| Self-hosted AI pipeline (STT, LLM, TTS) | — | Owns and operates |
| Outbound call API, live-agent transfer (SIP REFER), CRM webhooks | Consumes | Owns |
| Per-second platform usage metering | Views | Owns |
| Optional PII masking (AnonReq) | Chooses to enable | Provides as a per-tenant toggle |
| Platform billing (platform fee) | Pays | Issues from the operator's own entity |

The Terms of Service and the trunk onboarding flow must state that the customer is responsible for telecom compliance, consent, and lawful use of outbound calling.

## 3. Target buyers

- **Primary (near term):** EU organisations that want private, self-hosted voice AI connected to their existing PBX or SIP provider — for example insurers, logistics firms, and service businesses with inbound or outbound call workflows. Buyers: CTO, Head of IT/Infrastructure, Head of Digital/AI, contact-centre operations leads.
- **Secondary:** Software companies and BPOs that want to embed a voice agent behind their own carrier and CRM.
- **Later:** Customers in other regions (including India) **only** on a BYOC basis, where the customer brings a locally compliant carrier. Regional expansion does not change the responsibility boundary.

Sequencing note: Voiquyr follows the current company strategy (BgGPT-first private Bulgarian AI for first cash flow, then Bulgarian PII redaction and sovereign voice). This spec does not commit to a build start date.

## 4. Explicit out-of-scope guardrails

Voiquyr v2 does **not**:

1. Provide, resell, or lease phone numbers, caller IDs, SIP trunks, or telecom minutes.
2. Register customers as a DLT Principal Entity, register headers/templates, or perform TRAI compliance.
3. Scrub numbers against Do-Not-Call / NCPR registries or manage consent on the customer's behalf.
4. Operate or invoice through a local Indian GST entity.
5. Offer an "all-inclusive per-minute" price that bundles telephony.
6. Call external AI APIs (hosted STT, LLM, or TTS services) in the runtime path.
7. Depend on Asterisk or FreeSWITCH for media handling.
8. Reuse or migrate the legacy codebase as part of v2 (legacy remains untouched on `main`).

## 5. Data and claims rules

- **Synthetic data only.** All examples, fixtures, test calls, demo recordings, screenshots, and documentation use synthetic people, numbers, and companies (for example `+49 30 0000000`, "Example GmbH", "Erika Mustermann"). No real customer or caller data is used in development or tests.
- **Proven claims only.** Latency, concurrency, language coverage, and accuracy figures may be published only after they are measured by the load-test and evaluation harness on the target deployment. Until then they are labelled as targets.
- **No unverified marketing.** Public pages must not advertise capabilities (regions, carriers, compliance certifications, concurrency) that the platform has not demonstrated.
- **Privacy by default.** Recordings and transcripts are tenant-scoped, encrypted at rest, and subject to configurable retention.

## 6. Product principles

1. **One-command deploy** for a regional cluster.
2. **Horizontally scalable**: stateless media/orchestrator nodes and stateless GPU AI workers.
3. **Modular**: each component replaceable behind a stable interface.
4. **Provider-agnostic local AI layer**: models swappable per language or tenant without changing the Rust core.
5. **Customer owns compliance; platform owns conversation quality.**
