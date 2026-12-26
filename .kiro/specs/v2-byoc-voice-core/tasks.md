# Implementation Plan — Voiquyr v2 BYOC Voice Core

> Specs only so far. **No implementation has started and none may start without Abdullah's explicit approval.**
> Clean slate: do not reuse legacy code under `voiquyr/` or `kiro/voiquyr/`.
> All changes go through pull requests; never merge or deploy without Abdullah's explicit yes. Synthetic data only.

References: [requirements.md](./requirements.md) · [design.md](./design.md) · steering in `.kiro/steering/`

## Phase 0 — Spec review, decisions, and skeleton (Week 1)

Depends on: approval of this spec.

- [ ] 0.1 Review requirements, design, and steering with Abdullah; record decisions
- [ ] 0.2 Decide v2 location (repo root beside legacy vs `v2/` directory)
- [ ] 0.3 Decide masked-transcript mechanism for AnonReq (dedicated mask endpoint in AnonReq vs local masking)
- [ ] 0.4 Decide single binary vs separate `voiquyr-media` / `voiquyr-orchestrator` services
- [ ] 0.5 Decide MVP call direction priority (outbound-first vs inbound + outbound)
- [ ] 0.6 Create monorepo skeleton per `.kiro/steering/structure.md` (empty crates/packages only)
- [ ] 0.7 Lock gRPC contracts in `crates/proto` (STT, LLM, TTS) and generate Rust/Python stubs
- [ ] 0.8 Lock Postgres schema migrations and REST/webhook contract
- [ ] 0.9 Define BYOC SIP trunk onboarding contract (fields, compliance acceptance, test procedure)
- [ ] 0.10 Set up CI for formatting, linting, and unit tests (no deployment)

**Verification:** contracts compile/generate; skeleton builds; decisions recorded in design.md section 13; PR opened for review.

## Phase 1 — Rust SIP/RTP engine (Weeks 2–3)

Depends on: Phase 0.

- [ ] 1.1 Implement SIP UA: outbound/inbound INVITE, ACK, BYE, CANCEL, OPTIONS, digest auth (Req 1.1)
- [ ] 1.2 Implement SDP offer/answer, G.711 PCMU/PCMA, RFC 2833 DTMF
- [ ] 1.3 Implement RTP receive/send, jitter buffer, basic packet loss handling; SRTP optional
- [ ] 1.4 Implement resampling 8 kHz <-> 16 kHz (and TTS rate -> 8 kHz)
- [ ] 1.5 Implement outbound playout queue with immediate flush (barge-in primitive) (Req 3.2)
- [ ] 1.6 Implement NAT settings: public address, symmetric RTP
- [ ] 1.7 Implement recording tap (both directions)
- [ ] 1.8 Build synthetic SIP test peer for automated call tests
- [ ] 1.9 Echo/playback test calls over a real test SIP trunk (two-way audio, no AI yet)
- [ ] 1.10 Implement SIP REFER transfer and verify against the test peer (Req 1.3)

**Verification:** automated synthetic calls complete with clean two-way audio; playout flush measured (< ~150 ms); REFER transfer succeeds against the test peer; trunk OPTIONS test reports pass/fail.

## Phase 2 — Self-hosted voice loop (Weeks 4–5)

Depends on: Phase 1.

- [ ] 2.1 Implement STT worker (Faster-Whisper) with streaming gRPC (Req 4.2)
- [ ] 2.2 Implement LLM worker gRPC adapter in front of local vLLM
- [ ] 2.3 Implement streaming TTS worker (Kokoro or Piper)
- [ ] 2.4 Integrate Silero VAD via `ort` in the orchestrator
- [ ] 2.5 Implement turn-taking / endpointing and the turn state machine
- [ ] 2.6 Implement conversation loop with clause-level TTS streaming (Req 3.1)
- [ ] 2.7 Implement barge-in: flush audio, cancel LLM/TTS, truncate played text (Req 3.2)
- [ ] 2.8 Implement AMD and voicemail behaviour (Req 3.3)
- [ ] 2.9 Implement live-agent handoff trigger -> SIP REFER + transfer event (Req 1.3)
- [ ] 2.10 Implement mid-call tool calls with timeout and filler phrase (Req 2.3)
- [ ] 2.11 Implement optional AnonReq path: per-tenant routing, streaming-safe restore before TTS, failure policy, privacy latency metric (Req 4.4)
- [ ] 2.12 Record per-turn latency breakdown
- [ ] 2.13 Tune endpointing and streaming until latency targets are measured on the target GPU host

**Verification:** live synthetic test calls converse end-to-end with self-hosted models only; median mouth-to-ear latency measured and reported; barge-in stops playback within target; voicemail classified on synthetic voicemail samples; with AnonReq enabled, the vLLM request logs show placeholders instead of synthetic PII and TTS audio contains restored values; AnonReq latency overhead measured.

## Phase 3 — Multi-tenant control plane and Next.js portal (Weeks 6–7)

Depends on: Phase 0 contracts; integrates with Phase 2 runtime.

- [ ] 3.1 `voiquyr-api` skeleton: axum, sqlx migrations, Redis, tenant auth, API keys (hashed)
- [ ] 3.2 SIP trunk CRUD with encrypted credentials, compliance acceptance, Test SIP (Req 1.1)
- [ ] 3.3 Scripts and versions, publish/rollback, presets, outcome fields (Req 1.2)
- [ ] 3.4 Handoff target and escalation rules configuration (Req 1.3)
- [ ] 3.5 `POST /v1/calls` with validation, idempotency, concurrency caps and queue (Req 2.1, 1.5)
- [ ] 3.6 Dispatch calls to orchestrator instances; collect call events and results
- [ ] 3.7 Recordings upload to S3-compatible storage, signed URLs, retention deletion (Req 1.4)
- [ ] 3.8 Signed webhooks with retries and delivery logs; masked variant (Req 2.2)
- [ ] 3.9 Per-second metering and usage aggregation (Req 1.5)
- [ ] 3.10 Privacy settings API: AnonReq toggle, masked storage/webhooks, failure policy (Req 4.4)
- [ ] 3.11 `voiquyr-web`: trunks, scripts, handoff, calls list/detail, webhooks, usage/live concurrency, privacy, API keys
- [ ] 3.12 Tenant isolation tests across API, storage, and webhooks

**Verification:** a synthetic tenant can onboard a trunk, publish a script, place a call via API, review the recording/transcript, receive a verified signed webhook, and see per-second usage; cross-tenant access attempts fail.

## Phase 4 — Load test, packaging, and hardening (Week 8)

Depends on: Phases 1–3.

- [ ] 4.1 Docker Compose one-command deploy (CPU smoke profile and GPU profile), optional AnonReq (Req 4.1)
- [ ] 4.2 Helm chart for regional Kubernetes clusters with CPU/GPU node pools (Req 4.1)
- [ ] 4.3 Health, readiness, Prometheus metrics, tracing on all services
- [ ] 4.4 Load-test harness with N simultaneous synthetic SIP/RTP calls (Req 4.3)
- [ ] 4.5 Run load tests at increasing concurrency (e.g. 5 -> 10 -> 25 -> 50) and record p50/p95 latency, frame drops, errors, resource use
- [ ] 4.6 Measure calls per GPU for each model set; replace planning assumption with measured numbers
- [ ] 4.7 Measure AnonReq overhead under load
- [ ] 4.8 Record synthetic voice samples from live test calls for internal evaluation
- [ ] 4.9 SIP interoperability matrix against test PBX/SBC and trunk providers; decide whether an optional Kamailio edge is needed
- [ ] 4.10 Security review: secret encryption, tenant isolation, webhook signing, log hygiene
- [ ] 4.11 Operator and tenant documentation

**Verification:** fresh host deploys with one command and passes health checks; load-test report produced; any published concurrency or latency figure matches the report; no external AI API calls observed.

## Requirement coverage

| Requirement | Tasks |
|---|---|
| 1.1 SIP trunk | 1.1, 3.2 |
| 1.2 Scripts | 3.3 |
| 1.3 Handoff | 1.10, 2.9, 3.4 |
| 1.4 Call review | 1.7, 3.7, 3.11 |
| 1.5 Usage / concurrency | 3.5, 3.9, 3.11 |
| 2.1 Outbound API | 3.5 |
| 2.2 Webhooks | 3.8 |
| 2.3 Tools | 2.10 |
| 3.1 Latency | 2.6, 2.12, 2.13, 4.5 |
| 3.2 Barge-in | 1.5, 2.7 |
| 3.3 Voicemail | 2.8 |
| 4.1 One-command deploy | 4.1, 4.2 |
| 4.2 Swappable models | 0.7, 2.1–2.3 |
| 4.3 Scaling / load test | 4.4–4.6 |
| 4.4 AnonReq | 0.3, 2.11, 3.10, 4.7 |

## Handoff

```text
Last agent:  Atlas (Chief of Staff & Principal Architect)
Date:        2026-12-26 (Europe/Berlin)
Status:      Specs drafted on branch spec/v2-byoc-voice-core and opened as a PR. Not merged. No implementation started.
Next step:   Abdullah reviews the PR. After approval, start Phase 0 (decisions 0.2–0.5, then skeleton and contracts).
Rules:       Specs/markdown only until approved. PRs only; never merge or deploy without Abdullah's explicit yes. Synthetic data only. Proven claims only.
Open items:  Repo visibility — confirm whether ja3ooni/voiqur-platform should be private.
```
