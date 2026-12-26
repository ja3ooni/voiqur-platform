# Requirements Document — Voiquyr v2 BYOC Voice Core

## Introduction

Voiquyr v2 is a clean-slate, managed Voice AI platform built on a **Bring Your Own Carrier (BYOC)** model. The customer connects their own SIP trunk and remains responsible for telecom compliance (for example DLT/TRAI/DNC obligations where applicable), consent, scripts, phone numbers, caller ID, and carrier billing. Voiquyr provides the hosted real-time voice engine, the SIP plug-in, a fully **self-hosted** AI pipeline (speech-to-text, language model, text-to-speech over local gRPC), an outbound call API, live-agent transfer via SIP REFER, CRM webhooks, and per-second usage metering.

The core is written in **Rust** (`voiquyr-media`, `voiquyr-orchestrator`, `voiquyr-api`), the tenant portal in **Next.js**, and AI inference runs in self-hosted workers (Faster-Whisper, vLLM, Kokoro/Piper). No external AI APIs are used. Asterisk is not used. An optional, per-tenant **AnonReq** PII gateway can mask personal data between STT and the LLM and restore it before TTS.

This document is a planning specification. Existing repository code is treated as legacy and ignored for v2.

### Glossary

| Term | Meaning |
|---|---|
| BYOC | Bring Your Own Carrier: the customer supplies their own SIP trunk and numbers |
| SIP | Session Initiation Protocol: call signalling between Voiquyr and the customer's carrier/PBX |
| RTP / SRTP | Real-time Transport Protocol (and its encrypted form): carries call audio |
| SIP REFER | SIP method used to transfer a live call to another destination |
| VAD | Voice Activity Detection: detects when someone is speaking |
| Barge-in | Caller interrupts the AI while it is speaking; the AI stops and listens |
| AMD | Answering Machine Detection: detects voicemail on outbound calls |
| DTMF | Touch-tone key presses |
| STT / LLM / TTS | Speech-to-text / large language model / text-to-speech |
| PII | Personally identifiable information |
| Mouth-to-ear latency | Time from the caller finishing a sentence to the first AI audio played back |
| Tenant | A customer organisation using the platform |

## Personas

- **Tenant Admin** — configures the customer's SIP trunk, scripts, voices, handoff targets, webhooks, and privacy settings in the portal.
- **Customer Developer** — integrates the customer's CRM or application with the REST API and webhooks.
- **End Caller** — the person on the phone talking to the voice agent.
- **Platform Operator** — runs and scales the Voiquyr deployment (Abdullah / operations team).

## Non-Functional Requirements

### NFR-1 Latency
1. WHEN a caller finishes speaking in the deployment region THE SYSTEM SHALL target a median mouth-to-ear latency below 900 ms and a p95 below 1,200 ms, measured by the load-test harness.
2. WHEN TTS playback is in progress AND caller speech is detected THE SYSTEM SHALL stop outbound audio within approximately 150 ms.
3. THE SYSTEM SHALL record per-turn latency breakdowns (endpointing, STT, privacy, LLM, TTS) for every call.

### NFR-2 Concurrency and scalability
1. THE SYSTEM SHALL allow media/orchestrator nodes and GPU AI workers to scale horizontally and independently.
2. WHEN a tenant exceeds its configured concurrency cap THE SYSTEM SHALL queue the call or reject the request with HTTP 429, according to tenant configuration.
3. THE SYSTEM SHALL publish concurrency capacity only from measured load tests.

### NFR-3 Sovereignty and self-hosting
1. THE SYSTEM SHALL perform all STT, LLM, and TTS inference on operator-controlled infrastructure.
2. THE SYSTEM SHALL NOT call external AI APIs at runtime.
3. THE SYSTEM SHALL be deployable in a region chosen by the operator.

### NFR-4 Security and privacy
1. THE SYSTEM SHALL encrypt SIP trunk credentials, webhook secrets, and API keys at rest.
2. THE SYSTEM SHALL isolate all tenant data by tenant identifier in Postgres, Redis, and object storage.
3. THE SYSTEM SHALL sign webhook payloads with HMAC and support secret rotation.
4. THE SYSTEM SHALL support configurable retention and deletion of recordings and transcripts.
5. WHERE the AnonReq toggle is enabled THE SYSTEM SHALL keep the placeholder-to-value mapping only in memory for the duration of the call.

### NFR-5 Operability
1. THE SYSTEM SHALL be deployable with one command (Docker Compose for single node, Helm for Kubernetes).
2. THE SYSTEM SHALL expose health, readiness, and Prometheus metrics on every service.

### NFR-6 Data handling in development
1. THE SYSTEM's tests, fixtures, and examples SHALL use synthetic data only.

## Requirements

### Epic 1 — Tenant Admin (Next.js portal)

#### Requirement 1.1: Connect a BYOC SIP trunk (US-1.1)

**User Story:** As a tenant admin, I want to enter my SIP carrier credentials (host, port, transport, username/password, caller ID) and run a connection test, so that I can connect my own telecom provider without waiting on support.

##### Acceptance Criteria
1. WHEN a tenant admin saves SIP trunk credentials THE SYSTEM SHALL store them encrypted at rest in Postgres.
2. WHEN a tenant admin clicks "Test SIP" THE SYSTEM SHALL run a live SIP OPTIONS check (and optionally a test INVITE to a tenant-provided synthetic or internal test number) and SHALL display pass/fail with a clear error reason.
3. WHEN a tenant creates its first SIP trunk THE SYSTEM SHALL require explicit acceptance that the tenant owns telecom compliance (including DLT/TRAI/DNC obligations where applicable) and SHALL record who accepted and when.
4. IF the trunk test fails THEN THE SYSTEM SHALL NOT mark the trunk as active.
5. THE SYSTEM SHALL allow credentials to be rotated without deleting the trunk.

#### Requirement 1.2: Create and version call scripts and agent behaviour (US-1.2)

**User Story:** As a tenant admin, I want to write my agent's system prompt, opening line, fallback/handoff rules, and structured outcome fields, so that I fully control what the AI says and captures.

##### Acceptance Criteria
1. WHEN a tenant admin saves a script THE SYSTEM SHALL store it as a new draft version without changing the published version.
2. WHEN a tenant admin publishes a script version THE SYSTEM SHALL use that version for new calls and SHALL keep earlier versions available for rollback.
3. THE SYSTEM SHALL support template variables (for example `{{first_name}}`, `{{order_id}}`) filled from call metadata.
4. THE SYSTEM SHALL allow selecting a self-hosted language and voice preset per script.
5. THE SYSTEM SHALL allow defining structured outcome fields (for example `interested`, `callback_time`, `do_not_call`) that are extracted after the call.
6. THE SYSTEM SHALL allow configuring voicemail behaviour (`hangup` or `leave_voicemail` with a message) and fallback behaviour.

#### Requirement 1.3: Configure live-agent handoff target (US-1.3)

**User Story:** As a tenant admin, I want to set a destination SIP URI or phone number and escalation triggers, so that calls transfer smoothly to my own human team.

##### Acceptance Criteria
1. WHEN a tenant admin configures a handoff target THE SYSTEM SHALL validate that it is a SIP URI or phone number reachable through the tenant's trunk.
2. WHEN an escalation trigger fires during a call (caller asks for a human, script rule matched, repeated failure to understand) THE SYSTEM SHALL transfer the call with SIP REFER through the tenant's SIP trunk.
3. WHEN a transfer is initiated THE SYSTEM SHALL send a webhook containing the live conversation summary and transcript so far.
4. IF the transfer fails THEN THE SYSTEM SHALL return to the AI conversation or play the configured fallback, and SHALL log the failure reason.

#### Requirement 1.4: Review calls, recordings, and transcripts (US-1.4)

**User Story:** As a tenant admin, I want to filter completed calls by date, status, or outcome, play back recordings, and read transcripts, so that I can audit quality and refine my scripts.

##### Acceptance Criteria
1. WHEN a tenant admin opens the calls list THE SYSTEM SHALL show only that tenant's calls and SHALL support filtering by date range, status, direction, and disposition.
2. WHEN a tenant admin opens a call THE SYSTEM SHALL show start/end time, duration in seconds, disposition, latency metrics, full transcript, and a recording player when recording is enabled.
3. THE SYSTEM SHALL store recordings in S3-compatible storage under tenant-scoped paths and SHALL serve them through short-lived signed URLs.
4. WHERE the tenant enabled masked storage THE SYSTEM SHALL show and export the PII-masked transcript.
5. WHEN the retention period of a recording or transcript expires THE SYSTEM SHALL delete it.

#### Requirement 1.5: Track per-second usage and concurrency limits (US-1.5)

**User Story:** As a tenant admin, I want to see active concurrent calls and per-second platform usage by day or month, so that I know my spend and never overload my SIP trunk.

##### Acceptance Criteria
1. THE SYSTEM SHALL meter each call's billable duration in whole seconds.
2. WHEN calls start or end THE SYSTEM SHALL update the active concurrent call count in the portal over a WebSocket (or server-sent events).
3. THE SYSTEM SHALL show usage aggregated per day and per month per tenant.
4. WHEN a tenant reaches its concurrency cap THE SYSTEM SHALL queue or reject new calls according to tenant configuration and SHALL show the event in the portal.

### Epic 2 — Customer Developer (API and CRM integration)

#### Requirement 2.1: Trigger an outbound call via REST API (US-2.1)

**User Story:** As a developer, I want to call `POST /v1/calls` with a destination number, SIP trunk ID, script ID, and custom JSON metadata, so that my CRM can automate outbound calls.

##### Acceptance Criteria
1. WHEN a valid `POST /v1/calls` request is received THE SYSTEM SHALL create the call, return a `call_id` immediately, and place the call through the specified tenant trunk.
2. IF the API key is missing, invalid, or belongs to another tenant THEN THE SYSTEM SHALL reject the request with HTTP 401 or 404 without revealing other tenants' resources.
3. WHEN the tenant is at its concurrency cap THE SYSTEM SHALL queue the call or return HTTP 429 according to tenant configuration.
4. WHEN a request repeats an `Idempotency-Key` already used by the same tenant THE SYSTEM SHALL return the original `call_id` and SHALL NOT dial again.
5. IF the referenced trunk is not active or the script has no published version THEN THE SYSTEM SHALL reject the request with HTTP 422 and a clear error code.

#### Requirement 2.2: Receive signed post-call webhooks (US-2.2)

**User Story:** As a developer, I want to receive an HMAC-signed webhook when a call ends or transfers, with recording URL, transcript, duration, and extracted JSON fields, so that I can update any CRM without custom connectors.

##### Acceptance Criteria
1. WHEN a call ends or is transferred THE SYSTEM SHALL send a webhook with event type, `call_id`, timestamps, duration in seconds, disposition, transcript, extracted outcome fields, and a recording reference when enabled.
2. THE SYSTEM SHALL sign each webhook with HMAC-SHA256 over the timestamp and body and SHALL include the signature and timestamp headers.
3. IF delivery fails with a timeout, HTTP 429, or 5xx THEN THE SYSTEM SHALL retry with exponential backoff up to a configured limit.
4. THE SYSTEM SHALL show delivery attempts, status codes, and next retry time in the portal.
5. WHERE the tenant enabled masked webhooks THE SYSTEM SHALL send the PII-masked transcript and masked extracted fields.

#### Requirement 2.3: Trigger mid-call tools (webhook actions) (US-2.3)

**User Story:** As a developer, I want the voice agent to call my custom HTTP endpoints mid-call, so that the AI can answer live questions using my data.

##### Acceptance Criteria
1. WHEN the LLM requests a configured tool THE SYSTEM SHALL call the tenant's HTTPS endpoint with the tool arguments and call context.
2. THE SYSTEM SHALL enforce a configurable tool timeout (default 2 seconds).
3. IF the tool times out or fails THEN THE SYSTEM SHALL continue the conversation with the configured spoken fallback.
4. WHILE a tool call is pending AND the configured wait exceeds a short threshold THE SYSTEM SHALL play a short filler phrase to avoid silence.
5. WHERE AnonReq is enabled THE SYSTEM SHALL restore placeholders in tool arguments before calling the tenant endpoint, and SHALL mask tool results before they reach the LLM.

### Epic 3 — End Caller (live voice experience)

#### Requirement 3.1: Natural, low-latency conversation (US-3.1)

**User Story:** As a caller, I want the AI to respond within a second of me finishing a sentence, so that the call feels natural instead of awkward.

##### Acceptance Criteria
1. WHEN the caller stops speaking THE SYSTEM SHALL detect end of turn, transcribe, generate a reply, and start playback within the NFR-1 latency target.
2. THE SYSTEM SHALL stream LLM output to TTS by clause or sentence so playback starts before the full reply is generated.
3. THE SYSTEM SHALL use only local gRPC calls to self-hosted STT, LLM, and TTS workers.

#### Requirement 3.2: Interrupt the AI mid-sentence (barge-in) (US-3.2)

**User Story:** As a caller, I want the AI to stop speaking immediately when I talk over it, so that I don't have to wait for a long monologue to finish.

##### Acceptance Criteria
1. WHEN caller speech is detected during TTS playback THE SYSTEM SHALL flush the outbound RTP audio buffer within approximately 150 ms.
2. WHEN a barge-in occurs THE SYSTEM SHALL cancel in-flight LLM and TTS generation for that turn.
3. WHEN a barge-in occurs THE SYSTEM SHALL record in the transcript only the portion of the AI reply that was actually played.

#### Requirement 3.3: Voicemail / answering machine handling (US-3.3)

**User Story:** As a tenant, I want the system to detect voicemails on outbound calls and either hang up or leave a short configured message, so that minutes aren't wasted talking to a recording.

##### Acceptance Criteria
1. WHEN an outbound call is answered THE SYSTEM SHALL classify the answer as human or machine within a configured window.
2. IF a machine is detected AND the script voicemail behaviour is `hangup` THEN THE SYSTEM SHALL hang up and SHALL set disposition `voicemail`.
3. IF a machine is detected AND the script voicemail behaviour is `leave_voicemail` THEN THE SYSTEM SHALL wait for the greeting to end, play the configured message, hang up, and SHALL set disposition `voicemail`.

### Epic 4 — Platform Operator

#### Requirement 4.1: One-command deployment (US-4.1)

**User Story:** As the platform operator, I want to spin up the Rust core, Next.js portal, Postgres/Redis, object storage, and local AI workers with one command, so that I can deploy a fresh regional cluster rapidly.

##### Acceptance Criteria
1. WHEN the operator runs the documented Compose command on a prepared GPU host THE SYSTEM SHALL start all services and report healthy.
2. WHEN the operator runs the documented Helm install on a prepared Kubernetes cluster THE SYSTEM SHALL deploy all services with separate CPU and GPU scheduling.
3. THE SYSTEM SHALL require zero external AI API keys.
4. THE SYSTEM SHALL optionally include AnonReq in the same deployment.

#### Requirement 4.2: Swap self-hosted AI models per language or tenant (US-4.2)

**User Story:** As the platform operator, I want STT, LLM, and TTS workers behind fixed gRPC contracts, so that I can swap Whisper for IndicWhisper, Qwen for BgGPT, or Kokoro for another TTS without touching the Rust core.

##### Acceptance Criteria
1. WHEN a new model implementation is added THE SYSTEM SHALL require only a worker that implements the existing gRPC contract and a preset registered in configuration.
2. WHEN a tenant or script selects a language/voice preset THE SYSTEM SHALL route that call's inference to the workers mapped to that preset.
3. THE SYSTEM SHALL NOT require changes to `voiquyr-media` or `voiquyr-orchestrator` logic to add a model.

#### Requirement 4.3: Horizontal scaling and verified concurrency (US-4.3)

**User Story:** As the platform operator, I want to scale stateless Rust media nodes and GPU AI workers independently and run a built-in synthetic load test, so that I know the exact maximum concurrent calls per GPU before quoting a customer.

##### Acceptance Criteria
1. THE SYSTEM SHALL provide a load-test harness that simulates N simultaneous synthetic SIP/RTP calls.
2. WHEN a load test finishes THE SYSTEM SHALL report p50/p95 mouth-to-ear latency, dropped or late audio frames, error rate, and resource usage per node and GPU.
3. THE SYSTEM SHALL allow adding media nodes and GPU workers without downtime for new calls.

#### Requirement 4.4: Optional PII redaction hook with AnonReq (US-4.4)

**User Story:** As the platform operator, I want an optional per-tenant toggle to route conversation text through AnonReq before the LLM and before storage, so that regulated EU clients get PII protection.

##### Acceptance Criteria
1. THE SYSTEM SHALL keep the AnonReq integration disabled by default for every tenant.
2. WHERE AnonReq is enabled for a tenant WHEN a caller turn is transcribed THE SYSTEM SHALL mask PII in the text sent to the LLM using reversible placeholders.
3. WHERE AnonReq is enabled WHEN the LLM produces a reply THE SYSTEM SHALL restore placeholders before the text is sent to TTS, without speaking placeholder tokens aloud.
4. WHERE AnonReq is enabled AND masked storage is selected THE SYSTEM SHALL persist and export masked transcripts.
5. WHERE AnonReq is enabled THE SYSTEM SHALL log the added latency per turn.
6. IF AnonReq is unavailable or exceeds its timeout AND the tenant policy is `fail_closed` THEN THE SYSTEM SHALL NOT send unmasked text to the LLM and SHALL play a fallback or transfer the call.
7. IF AnonReq is unavailable or exceeds its timeout AND the tenant policy is `fail_open` THEN THE SYSTEM SHALL continue without masking and SHALL record a privacy-bypass event visible to the operator.
8. THE SYSTEM SHALL keep AnonReq and all AI workers within the same deployment region.

## Explicit Out of Scope

- Providing or reselling phone numbers, caller IDs, SIP trunks, or telecom minutes.
- DLT Principal Entity registration, TRAI header/template approval, or DNC/NCPR scrubbing (customer and carrier responsibility).
- Local Indian GST invoicing.
- External (hosted) AI APIs in the runtime path.
- Asterisk or FreeSWITCH media servers.
- Migration of, or compatibility with, the legacy codebase.
- Voice cloning of real individuals.
- A native mobile app or endpoint agent.
