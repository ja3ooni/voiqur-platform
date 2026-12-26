# Tech Steering — Voiquyr v2 (Clean-Slate Stack)

> Planning spec only. Versions below are starting choices to confirm in Phase 0.

## 1. Stack overview

| Layer | Component | Technology | Notes |
|---|---|---|---|
| Real-time media | `voiquyr-media` | Rust, `tokio` | SIP user agent + RTP/SRTP, jitter buffer, G.711 PCMU/PCMA codec, DTMF (RFC 2833), SIP REFER, resampling 8 kHz <-> 16 kHz |
| Conversation runtime | `voiquyr-orchestrator` | Rust, `tokio`, `ort` (ONNX Runtime) | Silero VAD on CPU, turn-taking / endpointing, barge-in, answering-machine detection (AMD), tool calls, handoff triggers |
| Control plane | `voiquyr-api` | Rust, `axum`, `sqlx` | Multi-tenant REST API, auth, SIP trunk config, scripts, outbound call queue, webhooks, metering |
| Contracts | `voiquyr-proto` | Protocol Buffers + `tonic` | gRPC contracts for STT, LLM, TTS, and internal control messages |
| Tenant portal | `voiquyr-web` | Next.js (TypeScript, App Router) | SIP trunk setup, script editor, call review, webhooks, usage |
| STT worker | `workers/stt` | Python, Faster-Whisper (CTranslate2) | Default `large-v3-turbo`; swappable with IndicWhisper / AI4Bharat models |
| LLM worker | `workers/llm` | vLLM (OpenAI-compatible server) + thin gRPC adapter | Small open-weights models: Qwen 2.5 7B/14B, Llama 3.1 8B, BgGPT for Bulgarian |
| TTS worker | `workers/tts` | Python, Kokoro-82M / Piper; Indic TTS later | Must stream audio chunk-by-chunk |
| PII gateway (optional) | AnonReq | FastAPI, self-hosted | Per-tenant toggle; masks PII before LLM, restores before TTS |
| Data | Postgres, Redis, S3-compatible object storage | — | Postgres = system of record; Redis = queues, live state, rate limits; S3 = recordings |
| Deploy | Docker Compose (single node), Helm on Kubernetes (multi node) | — | One-command deploy; GPU nodes for AI workers |

**No Asterisk / FreeSWITCH.** SIP and RTP are implemented directly in Rust. An optional stateless SIP edge proxy (for example Kamailio) may be added later **only** if a specific carrier's SIP/NAT quirks require it.

**No external AI APIs.** All model inference runs on operator-controlled infrastructure. Model weights are downloaded at build/provision time and served locally.

## 2. Language and runtime rules

- Rust: stable toolchain, `cargo` workspace, `clippy` and `rustfmt` enforced, no `unsafe` without review, structured logging via `tracing`.
- Audio path must avoid allocations and locks in the per-packet loop where practical; no blocking I/O on async tasks.
- Python workers: pinned dependencies, typed interfaces generated from `crates/proto`.
- Next.js: TypeScript strict mode; the portal talks only to `voiquyr-api`.
- Secrets (SIP credentials, webhook secrets, API keys) are encrypted at rest and never logged.

## 3. Latency budget (target, to be proven)

Mouth-to-ear = time from the caller finishing speaking to the first AI audio played back. **Target: median < 900 ms, p95 < 1,200 ms** in the deployment region.

| Stage | Target budget |
|---|---|
| Carrier RTP + jitter buffer + VAD end-of-speech detection | ~250 ms |
| Streaming STT finalisation (Faster-Whisper on GPU) | ~150–250 ms |
| Optional AnonReq masking | measure in Phase 2; budget to be set from measurement |
| LLM time-to-first-clause (small model on vLLM) | ~100–200 ms |
| Streaming TTS first audio chunk | ~100–200 ms |
| Playback scheduling + RTP egress | ~20–40 ms |

Rules:
- Media node, orchestrator, AI workers, and AnonReq (when enabled) run in the **same datacenter/region**.
- TTS starts on the first clause/sentence boundary, not after the full LLM reply.
- Barge-in: outbound audio buffer flushed within ~150 ms of detected caller speech.

## 4. GPU sizing reality (planning assumption)

- One 48 GB GPU (e.g. L40S class) co-hosting Whisper, a 7B/8B LLM, and a fast TTS model is **assumed** to sustain roughly **15–30 simultaneous live calls** before queueing pushes latency over 1 s.
- This is an assumption, not a measured figure. Phase 4 load tests replace it with measured numbers per GPU type and model set.
- Scale-out: add GPU worker nodes; the orchestrator routes to workers through a registry with health checks and least-loaded selection.

## 5. Scalability and resilience

- `voiquyr-media` and `voiquyr-orchestrator` are stateless across calls; per-call state lives in memory for the call's lifetime and durable results go to Postgres/S3.
- A call is pinned to one media/orchestrator instance for its duration (SIP dialog affinity). New calls are distributed across instances.
- Per-tenant concurrency caps and queues enforced in `voiquyr-api` (Redis counters).
- AI worker failures: retry on another healthy worker within the latency budget, otherwise play a configured fallback prompt and end or transfer the call.

## 6. One-command deploy principles

- Single node / pilot: `docker compose up` brings up media, orchestrator, API, web, Postgres, Redis, object storage, STT, LLM, TTS, and optionally AnonReq.
- Production: one Helm install (or upgrade) per regional cluster, with separate node pools for CPU (Rust services) and GPU (AI workers).
- Configuration through environment variables and a single values file; no manual post-install steps.
- Health and readiness endpoints on every service; Prometheus metrics and OpenTelemetry traces.
- CPU-only "smoke" profile with tiny models allowed for development, clearly marked as not representative of production latency.

## 7. Security baseline

- TLS for all external HTTP; SIP over TLS and SRTP where the customer's carrier supports it.
- Tenant isolation on every query (tenant_id scoping) and on object storage paths.
- API keys hashed; webhook payloads HMAC-signed.
- Audit log for configuration changes (trunks, scripts, privacy toggles).
