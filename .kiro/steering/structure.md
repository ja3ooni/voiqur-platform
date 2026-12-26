# Structure Steering — Voiquyr v2 Monorepo Layout

> Proposed clean-slate layout. The legacy trees (`voiquyr/`, `kiro/voiquyr/`, `.planning/`) stay as they are on `main` and are not referenced by v2. Phase 0 decides whether v2 lives at the repository root beside the legacy trees or in a dedicated top-level directory (for example `v2/`); the relative layout below stays the same either way.

```text
.
├── .kiro/
│   ├── steering/
│   │   ├── product.md
│   │   ├── tech.md
│   │   └── structure.md
│   └── specs/
│       └── v2-byoc-voice-core/
│           ├── requirements.md
│           ├── design.md
│           └── tasks.md
│
├── Cargo.toml                  # Rust workspace
├── crates/
│   ├── proto/                  # .proto contracts + generated Rust code (STT, LLM, TTS, control)
│   ├── media/                  # voiquyr-media: SIP UA, RTP/SRTP, jitter buffer, codecs, resampler, REFER, DTMF
│   ├── orchestrator/           # voiquyr-orchestrator: VAD (ort/Silero), turn-taking, barge-in, AMD, tools, handoff
│   ├── api/                    # voiquyr-api: axum control plane, auth, tenants, calls, webhooks, metering
│   ├── privacy/                # AnonReq client + per-tenant privacy policy (optional path)
│   ├── storage/                # Postgres (sqlx) repositories, Redis helpers, S3 client
│   └── common/                 # shared types, config, telemetry, errors
│
├── workers/
│   ├── stt/                    # Faster-Whisper gRPC server (+ IndicWhisper adapter later)
│   ├── llm/                    # gRPC adapter in front of local vLLM
│   ├── tts/                    # Kokoro / Piper streaming gRPC server (+ Indic TTS later)
│   └── proto_gen/              # generated Python stubs from crates/proto
│
├── apps/
│   └── web/                    # voiquyr-web: Next.js tenant portal
│
├── integrations/
│   └── anonreq/                # AnonReq deployment config for the optional PII gateway (upstream config to local vLLM)
│
├── deploy/
│   ├── compose/                # docker-compose files (single node, CPU smoke profile, GPU profile)
│   ├── helm/                   # Helm chart for regional Kubernetes clusters
│   └── models/                 # model manifest (names, versions, checksums) — no weights committed
│
├── loadtest/                   # synthetic SIP/RTP call generator + latency/concurrency reports
├── docs/                       # operator and tenant documentation, ADRs
└── examples/                   # synthetic example scripts, webhook payloads, API requests
```

## Conventions

- **Crate names:** directory `crates/<name>` maps to package `voiquyr-<name>`.
- **Contracts first:** any change to a gRPC or REST contract updates `crates/proto` or the API contract in `design.md` in the same PR.
- **Specs are the source of truth:** implementation tasks are tracked as checkboxes in `.kiro/specs/v2-byoc-voice-core/tasks.md`; mark `- [x]` when done.
- **Tests:** unit tests next to code; integration tests per crate; end-to-end call tests in `loadtest/` using synthetic SIP endpoints and synthetic audio.
- **Branches and PRs:** all changes go through pull requests; nothing is merged or deployed without Abdullah's explicit approval.
- **Examples:** synthetic data only.
