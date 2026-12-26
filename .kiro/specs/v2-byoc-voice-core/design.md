# Design Document — Voiquyr v2 BYOC Voice Core

> Planning design. Code blocks are **sketches of contracts**, not compiled or committed code. All example data is synthetic.

## 1. Overview

Voiquyr v2 is a clean-slate, BYOC managed Voice AI service:

- The **customer** brings a SIP trunk and owns telecom compliance, scripts, numbers, caller ID, and carrier billing.
- **Voiquyr** hosts the Rust real-time core, the self-hosted AI workers, the control plane, and the Next.js portal.
- **AnonReq** is an optional, per-tenant PII gateway between STT and the LLM.

Design goals: low latency, horizontal scalability, modular components behind stable contracts, provider-agnostic local AI, one-command deploy, no external AI APIs, no Asterisk.

## 2. High-level architecture

```mermaid
flowchart TB
    subgraph Customer["Customer side (BYOC and compliance)"]
        CRM["Customer CRM / application"]
        Carrier["Customer SIP trunk / PBX<br/>numbers, caller ID, DLT/TRAI/DNC responsibility"]
        Agent["Customer human agents"]
    end

    subgraph Control["Control plane and portal"]
        Web["voiquyr-web<br/>Next.js portal"]
        API["voiquyr-api<br/>Rust axum: auth, trunks, scripts, calls, webhooks, metering"]
        DB[("Postgres")]
        Cache[("Redis")]
        Obj[("S3-compatible storage<br/>recordings")]
    end

    subgraph Core["Rust real-time core (CPU, horizontally scalable)"]
        Media["voiquyr-media<br/>SIP UA, RTP/SRTP, jitter buffer, codecs, resampler"]
        Orch["voiquyr-orchestrator<br/>Silero VAD via ort, turn-taking, barge-in, AMD, tools, handoff"]
        Priv["privacy client<br/>per-tenant AnonReq policy"]
    end

    subgraph AI["Self-hosted AI workers (GPU, local gRPC)"]
        STT["STT worker<br/>Faster-Whisper"]
        LLM["LLM worker<br/>vLLM adapter"]
        TTS["TTS worker<br/>Kokoro / Piper"]
        Anon["AnonReq PII gateway (optional)<br/>mask + restore"]
        VLLM["vLLM<br/>Qwen / Llama / BgGPT"]
    end

    Web <--> API
    API <--> DB
    API <--> Cache
    API --> Obj
    CRM -->|"POST /v1/calls"| API
    API -->|"dispatch call"| Orch
    Carrier <-->|"SIP + RTP"| Media
    Media <-->|"PCM frames"| Orch
    Orch <-->|"gRPC stream"| STT
    Orch --> Priv
    Priv -->|"masked text (enabled)"| Anon
    Anon -->|"masked prompt"| VLLM
    Priv -->|"plain text (disabled)"| LLM
    LLM --> VLLM
    Orch <-->|"gRPC stream"| TTS
    Orch -->|"SIP REFER handoff"| Media
    Media -->|"transfer"| Agent
    Orch -->|"call result"| API
    API -->|"signed post-call webhook"| CRM
```

Notes:
- When AnonReq is disabled, the orchestrator calls the LLM worker directly.
- When AnonReq is enabled, the LLM path goes **orchestrator -> AnonReq -> vLLM -> AnonReq -> orchestrator**, so the model only sees masked text.
- All components of one regional cluster run in the same datacenter/region.

## 3. Real-time audio and AnonReq mask/restore sequence

```mermaid
sequenceDiagram
    autonumber
    participant C as Caller
    participant K as Customer carrier
    participant M as voiquyr-media
    participant O as voiquyr-orchestrator
    participant S as STT worker
    participant A as AnonReq (optional)
    participant L as vLLM
    participant T as TTS worker

    C->>K: Speaks
    K->>M: RTP audio (G.711, 8 kHz)
    M->>O: PCM frames (16 kHz)
    O->>O: Silero VAD detects end of caller turn
    O->>S: Stream utterance audio
    S-->>O: Final transcript (plain text)
    alt AnonReq enabled for tenant
        O->>A: Chat request with transcript + conversation history (call-scoped session)
        A->>A: Detect PII, replace with placeholders [TYPE_N]
        A->>L: Masked prompt
        L-->>A: Streamed masked reply tokens
        A->>A: Restore placeholders (streaming-safe, holds partial tokens)
        A-->>O: Streamed restored reply text
    else AnonReq disabled
        O->>L: Prompt via LLM worker
        L-->>O: Streamed reply text
    end
    O->>T: First clause / sentence
    T-->>O: Streamed audio chunks
    O->>M: PCM audio (resampled to 8 kHz)
    M->>K: RTP audio
    K->>C: Hears AI reply
    opt Caller barges in
        C->>K: Starts speaking
        K->>M: RTP audio
        M->>O: PCM frames
        O->>O: VAD detects caller speech during playback
        O->>M: Flush outbound audio buffer
        O->>T: Cancel synthesis
        O->>A: Cancel generation (if enabled)
    end
```

## 4. Component design

### 4.1 `voiquyr-media` (SIP + RTP engine)

Responsibilities:
- SIP user agent for outbound `INVITE` and inbound `INVITE`, `ACK`, `BYE`, `CANCEL`, `OPTIONS` (trunk health test), digest authentication, `REFER` / `NOTIFY` for transfers (RFC 3515 / RFC 6665), session timers.
- SDP offer/answer; codecs G.711 PCMU and PCMA (8 kHz) first; DTMF via RFC 2833 telephone-event.
- RTP receive/send with jitter buffer, packet loss concealment (simple), sequence/timestamp handling; SRTP when negotiated.
- Resampling between 8 kHz telephony audio and 16 kHz AI audio (and TTS native sample rate to 8 kHz).
- Outbound audio playout queue with immediate **flush** for barge-in.
- Call recording tap (both directions mixed) written to a local buffer and uploaded to S3 after the call.
- Internal interface to the orchestrator: framed PCM audio plus control events (answered, hangup, DTMF, transfer result).

Design choices:
- One async task set per call; dialog affinity keeps a call on one instance.
- NAT handling: configurable public SIP/RTP addresses, symmetric RTP, keep-alives.
- Transport: UDP first; TCP and TLS supported.

### 4.2 `voiquyr-orchestrator` (per-call state machine)

Responsibilities:
- Silero VAD via ONNX Runtime (`ort`) on CPU, per call, on 16 kHz frames.
- Turn-taking / endpointing: end-of-speech silence threshold, minimum speech duration, adaptive thresholds.
- Barge-in: detect caller speech during playback, flush playout, cancel LLM/TTS streams, truncate the recorded AI turn to what was played.
- AMD for outbound calls: classify human vs machine from early audio and greeting patterns; apply script voicemail behaviour.
- Conversation loop: STT -> (optional AnonReq) -> LLM -> TTS, sentence/clause chunking for early playback.
- Tool calls requested by the LLM: call tenant HTTPS endpoints with timeout and filler phrase.
- Handoff: trigger SIP REFER through media and emit transfer webhook.
- Emit call events, transcript turns, latency metrics, and final disposition to `voiquyr-api`.

Turn state machine:

```mermaid
stateDiagram-v2
    [*] --> Dialing
    Dialing --> AMD: outbound answered
    Dialing --> Greeting: inbound answered
    AMD --> Greeting: human
    AMD --> Voicemail: machine
    Greeting --> Listening
    Listening --> Thinking: end of caller turn
    Thinking --> Speaking: first TTS audio
    Speaking --> Listening: reply finished
    Speaking --> Listening: barge-in (flush audio)
    Thinking --> Listening: barge-in
    Listening --> Transferring: handoff trigger
    Speaking --> Transferring: handoff trigger
    Transferring --> [*]: transferred
    Voicemail --> [*]: hangup
    Listening --> [*]: hangup
    Speaking --> [*]: hangup
```

### 4.3 `voiquyr-api` (control plane)

- `axum` HTTP server, `sqlx` for Postgres, Redis for queues, concurrency counters, idempotency keys, and live call state.
- Tenant management, users/roles for the portal, API keys (hashed).
- SIP trunk CRUD with envelope encryption of credentials; trunk test orchestration.
- Scripts and versions (draft/published), language/voice presets.
- Outbound call API, call queue, per-tenant concurrency enforcement, dispatch to orchestrator instances.
- Webhook endpoints registry, signed delivery with retries, delivery logs.
- Metering: per-second billable duration per call, aggregation per day/month.
- Recordings and transcripts access with signed URLs and retention jobs.
- Live updates to the portal via WebSocket/SSE.

### 4.4 `voiquyr-web` (Next.js portal)

- Pages: sign-in, SIP trunks (with compliance acceptance and Test SIP), scripts editor with versions, handoff settings, tools, calls list and detail (player, transcript, latency), webhooks and delivery logs, usage and live concurrency, privacy settings (AnonReq toggle, masked storage/webhooks, failure policy), API keys.
- Talks only to `voiquyr-api`; no direct database access.

### 4.5 Self-hosted AI workers (gRPC)

| Worker | Default implementation | Swappable with | Streaming |
|---|---|---|---|
| STT | Faster-Whisper `large-v3-turbo` | IndicWhisper / AI4Bharat models, other Whisper variants | audio in streamed; partial and final transcripts out |
| LLM | vLLM serving Qwen 2.5 7B/14B, Llama 3.1 8B, or BgGPT | any vLLM-supported open-weights model | tokens streamed out; cancellable |
| TTS | Kokoro-82M or Piper | Indic TTS models | text clauses in; audio chunks out |

- A small **worker registry** (config or Redis) maps language/voice presets to worker endpoints.
- The orchestrator picks a healthy, least-loaded worker per request.
- LLM worker exposes a gRPC facade; internally it calls the local vLLM OpenAI-compatible HTTP endpoint. This keeps one contract for the orchestrator while reusing vLLM as-is.

### 4.6 AnonReq PII hook (optional, per tenant)

What AnonReq provides today (checked against the local AnonReq codebase):
- An OpenAI-compatible `POST /v1/chat/completions` gateway that detects PII, replaces it with reversible placeholders of the form `[TYPE_N]`, forwards the masked request to a configured upstream model, and restores placeholders in the response, including for streamed responses.
- Placeholder mapping is kept per session inside AnonReq.

Integration design:
- Deploy AnonReq in the same cluster with its upstream configured to the **local vLLM** endpoint. No external provider is configured.
- For tenants with the toggle on, the orchestrator's privacy client sends each LLM turn to AnonReq's chat-completions endpoint instead of the LLM worker. AnonReq returns restored text, which goes to TTS.
- **Streaming placeholder safety:** restoration must not emit a partial placeholder. The design relies on AnonReq's streaming restoration holding back partial tokens; the orchestrator additionally buffers text until a clause boundary before sending to TTS, which also prevents speaking a split placeholder.
- **Masked storage:** AnonReq's chat response returns restored text. To store masked transcripts, the design needs a mask-only operation. AnonReq currently exposes an admin preview (`/v1/debug/anonymize-preview`) that is not intended as a production API. Phase 0 decides between: (a) a small, dedicated mask endpoint added to AnonReq through its own PR, or (b) masking stored transcripts with a local copy of the same detection pipeline. Until decided, masked storage is specified as a requirement but its mechanism is an open decision.
- **Tools:** tool arguments produced by the LLM may contain placeholders; they are restored before calling the tenant endpoint (AnonReq restores the response). Tool results sent back to the model pass through AnonReq masking on the next turn.
- **Failure policy:** per tenant `fail_closed` (default for privacy-enabled tenants) or `fail_open`, with a short timeout (target well inside the latency budget).
- **Latency:** AnonReq adds detection and restoration time per turn; measured in Phase 2 and included in the latency report.
- **Mapping lifetime:** mappings live only for the call/session and are not persisted by Voiquyr.

## 5. gRPC contracts (sketch)

```protobuf
syntax = "proto3";
package voiquyr.v1;

message AudioChunk {
  bytes pcm_s16le = 1;     // little-endian 16-bit PCM
  uint32 sample_rate = 2;  // e.g. 16000
  uint64 timestamp_ms = 3;
}

message CallContext {
  string tenant_id = 1;
  string call_id = 2;
  string preset = 3;       // language/voice preset
}

// ---------- STT ----------
service SpeechToText {
  rpc StreamTranscribe(stream SttRequest) returns (stream SttResponse);
}

message SttRequest {
  oneof payload {
    SttConfig config = 1;  // first message
    AudioChunk audio = 2;
    bool end_of_utterance = 3;
  }
}

message SttConfig {
  CallContext ctx = 1;
  string language_hint = 2; // empty = auto
}

message SttResponse {
  string text = 1;
  bool is_final = 2;
  string language = 3;
  float confidence = 4;
}

// ---------- LLM ----------
service LanguageModel {
  rpc Generate(LlmRequest) returns (stream LlmEvent);
}

message ChatMessage {
  string role = 1;     // system | user | assistant | tool
  string content = 2;
  string name = 3;
}

message ToolDefinition {
  string name = 1;
  string description = 2;
  string json_schema = 3;
}

message LlmRequest {
  CallContext ctx = 1;
  repeated ChatMessage messages = 2;
  repeated ToolDefinition tools = 3;
  float temperature = 4;
  uint32 max_tokens = 5;
}

message LlmEvent {
  oneof event {
    string text_delta = 1;
    ToolCall tool_call = 2;
    LlmDone done = 3;
  }
}

message ToolCall {
  string name = 1;
  string arguments_json = 2;
}

message LlmDone {
  string finish_reason = 1; // stop | length | tool_call | cancelled
  uint32 prompt_tokens = 2;
  uint32 completion_tokens = 3;
}

// ---------- TTS ----------
service TextToSpeech {
  rpc StreamSynthesize(stream TtsRequest) returns (stream TtsResponse);
}

message TtsRequest {
  oneof payload {
    TtsConfig config = 1;
    string text_clause = 2;
    bool cancel = 3;
  }
}

message TtsConfig {
  CallContext ctx = 1;
  string voice = 2;
  string language = 3;
}

message TtsResponse {
  AudioChunk audio = 1;
  bool end_of_clause = 2;
}
```

## 6. REST API and webhook contract

All endpoints are tenant-scoped through the API key (`Authorization: Bearer <api_key>`) or the portal session.

| Method | Path | Purpose |
|---|---|---|
| POST | `/v1/calls` | Create an outbound call |
| GET | `/v1/calls/{call_id}` | Call status, disposition, duration, latency |
| GET | `/v1/calls` | List/filter calls |
| POST | `/v1/calls/{call_id}/hangup` | End a call |
| POST | `/v1/calls/{call_id}/transfer` | Transfer a live call to the handoff target |
| GET | `/v1/calls/{call_id}/transcript` | Transcript (masked if configured) |
| GET | `/v1/calls/{call_id}/recording` | Short-lived signed recording URL |
| GET/POST/PATCH | `/v1/sip-trunks` | Manage BYOC trunks |
| POST | `/v1/sip-trunks/{trunk_id}/test` | Test SIP connectivity |
| GET/POST | `/v1/scripts`, `/v1/scripts/{id}/versions`, `.../publish` | Script management |
| GET/POST | `/v1/webhooks` | Webhook endpoints |
| GET | `/v1/webhooks/{id}/deliveries` | Delivery log |
| GET | `/v1/usage` | Per-second usage aggregates |
| GET | `/v1/concurrency` | Live concurrency (also WebSocket `/v1/stream`) |

### Create outbound call

```http
POST /v1/calls
Authorization: Bearer vk_test_synthetic_example
Idempotency-Key: 7f3c2a1e-synthetic
Content-Type: application/json

{
  "to": "+49300000001",
  "sip_trunk_id": "trk_synthetic_01",
  "script_id": "scr_synthetic_appointment_reminder",
  "variables": { "first_name": "Erika", "appointment_date": "2027-01-12" },
  "metadata": { "crm_record_id": "SYN-000123" },
  "webhook_url": "https://crm.example.test/voiquyr/webhook"
}
```

```http
HTTP/1.1 202 Accepted

{ "call_id": "call_synthetic_01", "status": "queued" }
```

Errors: `401` invalid key, `404` unknown resource for this tenant, `409` idempotency conflict with different body, `422` trunk inactive / script unpublished / invalid number, `429` concurrency cap reached (when queueing disabled).

### Post-call webhook

```http
POST /voiquyr/webhook
Content-Type: application/json
Voiquyr-Timestamp: 1798300000
Voiquyr-Signature: v1=<hex hmac-sha256 of "<timestamp>.<body>">

{
  "event": "call.completed",
  "call_id": "call_synthetic_01",
  "direction": "outbound",
  "started_at": "2027-01-10T09:00:00Z",
  "ended_at": "2027-01-10T09:01:42Z",
  "duration_seconds": 102,
  "disposition": "completed",
  "outcome": { "interested": true, "callback_time": null, "do_not_call": false },
  "transcript": [
    { "speaker": "agent", "text": "Hello Erika, this is a reminder from Example GmbH." },
    { "speaker": "caller", "text": "Yes, I will be there." }
  ],
  "recording_url": "https://storage.example.test/signed/...",
  "metadata": { "crm_record_id": "SYN-000123" },
  "privacy": { "anonreq_enabled": false, "masked": false }
}
```

Event types: `call.started`, `call.completed`, `call.transferred`, `call.failed`. Dispositions: `completed`, `no_answer`, `busy`, `failed`, `voicemail`, `transferred`, `caller_hangup`.

## 7. Postgres core schema (sketch)

```sql
CREATE TABLE tenants (
  id                UUID PRIMARY KEY,
  name              TEXT NOT NULL,
  concurrency_cap   INT  NOT NULL DEFAULT 5,
  queue_when_capped BOOLEAN NOT NULL DEFAULT TRUE,
  retention_days    INT  NOT NULL DEFAULT 30,
  created_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE tenant_privacy_settings (
  tenant_id            UUID PRIMARY KEY REFERENCES tenants(id),
  anonreq_enabled      BOOLEAN NOT NULL DEFAULT FALSE,
  mask_stored_transcripts BOOLEAN NOT NULL DEFAULT FALSE,
  mask_webhooks        BOOLEAN NOT NULL DEFAULT FALSE,
  failure_policy       TEXT NOT NULL DEFAULT 'fail_closed', -- fail_closed | fail_open
  timeout_ms           INT  NOT NULL DEFAULT 150
);

CREATE TABLE api_keys (
  id          UUID PRIMARY KEY,
  tenant_id   UUID NOT NULL REFERENCES tenants(id),
  key_hash    TEXT NOT NULL,
  label       TEXT,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
  revoked_at  TIMESTAMPTZ
);

CREATE TABLE sip_trunks (
  id                   UUID PRIMARY KEY,
  tenant_id            UUID NOT NULL REFERENCES tenants(id),
  name                 TEXT NOT NULL,
  host                 TEXT NOT NULL,
  port                 INT  NOT NULL DEFAULT 5060,
  transport            TEXT NOT NULL DEFAULT 'udp',  -- udp | tcp | tls
  username             TEXT,
  password_encrypted   BYTEA,
  caller_id            TEXT,
  status               TEXT NOT NULL DEFAULT 'untested', -- untested | active | failed
  compliance_accepted_by TEXT,
  compliance_accepted_at TIMESTAMPTZ,
  created_at           TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE scripts (
  id          UUID PRIMARY KEY,
  tenant_id   UUID NOT NULL REFERENCES tenants(id),
  name        TEXT NOT NULL,
  published_version_id UUID
);

CREATE TABLE script_versions (
  id              UUID PRIMARY KEY,
  script_id       UUID NOT NULL REFERENCES scripts(id),
  version         INT  NOT NULL,
  system_prompt   TEXT NOT NULL,
  opening_line    TEXT,
  preset          TEXT NOT NULL,          -- language/voice preset
  outcome_schema  JSONB NOT NULL DEFAULT '{}',
  handoff_rules   JSONB NOT NULL DEFAULT '{}',
  voicemail_mode  TEXT NOT NULL DEFAULT 'hangup',
  voicemail_text  TEXT,
  status          TEXT NOT NULL DEFAULT 'draft', -- draft | published | archived
  created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (script_id, version)
);

CREATE TABLE calls (
  id                UUID PRIMARY KEY,
  tenant_id         UUID NOT NULL REFERENCES tenants(id),
  sip_trunk_id      UUID REFERENCES sip_trunks(id),
  script_version_id UUID REFERENCES script_versions(id),
  direction         TEXT NOT NULL,         -- inbound | outbound
  to_number         TEXT,
  from_number       TEXT,
  status            TEXT NOT NULL,
  disposition       TEXT,
  started_at        TIMESTAMPTZ,
  answered_at       TIMESTAMPTZ,
  ended_at          TIMESTAMPTZ,
  billable_seconds  INT,
  idempotency_key   TEXT,
  metadata          JSONB NOT NULL DEFAULT '{}',
  outcome           JSONB,
  recording_key     TEXT,
  latency_summary   JSONB,
  UNIQUE (tenant_id, idempotency_key)
);

CREATE TABLE call_turns (
  id            UUID PRIMARY KEY,
  call_id       UUID NOT NULL REFERENCES calls(id),
  tenant_id     UUID NOT NULL REFERENCES tenants(id),
  turn_index    INT  NOT NULL,
  speaker       TEXT NOT NULL,            -- caller | agent
  text          TEXT NOT NULL,
  masked        BOOLEAN NOT NULL DEFAULT FALSE,
  barge_in      BOOLEAN NOT NULL DEFAULT FALSE,
  endpoint_ms   INT,
  stt_ms        INT,
  privacy_ms    INT,
  llm_first_ms  INT,
  tts_first_ms  INT,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE webhook_endpoints (
  id               UUID PRIMARY KEY,
  tenant_id        UUID NOT NULL REFERENCES tenants(id),
  url              TEXT NOT NULL,
  secret_encrypted BYTEA NOT NULL,
  events           TEXT[] NOT NULL,
  enabled          BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE TABLE webhook_deliveries (
  id             UUID PRIMARY KEY,
  endpoint_id    UUID NOT NULL REFERENCES webhook_endpoints(id),
  tenant_id      UUID NOT NULL REFERENCES tenants(id),
  call_id        UUID REFERENCES calls(id),
  event          TEXT NOT NULL,
  attempt        INT  NOT NULL DEFAULT 0,
  status_code    INT,
  next_retry_at  TIMESTAMPTZ,
  delivered_at   TIMESTAMPTZ,
  last_error     TEXT
);

CREATE TABLE usage_records (
  id               UUID PRIMARY KEY,
  tenant_id        UUID NOT NULL REFERENCES tenants(id),
  call_id          UUID NOT NULL REFERENCES calls(id),
  billable_seconds INT NOT NULL,
  stt_audio_ms     INT,
  llm_tokens       INT,
  tts_audio_ms     INT,
  recorded_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE audit_log (
  id          UUID PRIMARY KEY,
  tenant_id   UUID REFERENCES tenants(id),
  actor       TEXT NOT NULL,
  action      TEXT NOT NULL,
  target      TEXT,
  details     JSONB,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

Every tenant-owned table carries `tenant_id`; repositories always filter by it. Row-level security in Postgres is an optional additional layer.

## 8. Security, encryption, and multi-tenant isolation

- **Secrets at rest:** SIP passwords and webhook secrets encrypted with envelope encryption (data key per record, master key from the deployment secret store or KMS). API keys stored as salted hashes.
- **In transit:** HTTPS for API/portal/webhooks; SIP TLS and SRTP where the carrier supports it; gRPC between internal services on a private network (mTLS optional).
- **Tenant isolation:** tenant derived from credentials, never from request body; tenant-scoped queries, Redis key prefixes, and object storage prefixes (`tenant/<tenant_id>/calls/<call_id>/`).
- **Webhooks:** HMAC-SHA256 signature with timestamp to prevent replay; secret rotation with overlap window.
- **Recordings:** disabled per tenant if required; retention jobs delete expired recordings and transcripts.
- **Privacy path:** AnonReq mappings held in memory for the call only; privacy-bypass events logged.
- **Logs:** no credentials, no raw audio; transcript text excluded from logs by default.
- **Audit:** trunk, script, key, webhook, and privacy-setting changes recorded in `audit_log`.

## 9. Latency budget

| Stage | Target |
|---|---|
| RTP receive + jitter buffer | 40–80 ms |
| VAD end-of-speech detection | 150–250 ms |
| STT finalisation | 150–250 ms |
| AnonReq mask + restore (if enabled) | to be measured |
| LLM first clause | 100–200 ms |
| TTS first chunk | 100–200 ms |
| Playout + RTP send | 20–40 ms |
| **Total target** | **median < 900 ms, p95 < 1,200 ms** |

Techniques: streaming at every stage, clause-level TTS, co-located services, warm models, pre-allocated audio buffers, cancellation on barge-in.

## 10. GPU capacity planning

- Planning assumption: one 48 GB GPU co-hosting Whisper, a 7B/8B LLM, and fast TTS sustains roughly 15–30 concurrent live calls. **Not measured.**
- Phase 4 measures calls-per-GPU at fixed latency targets for each GPU type and model set.
- Capacity knobs: model size and quantisation, STT batching window, vLLM max concurrent sequences, separate GPUs per model type, number of GPU nodes.
- CPU-only profiles are for development smoke tests only.

## 11. Asterisk-free SIP edge-case strategy

Building SIP/RTP in Rust removes a heavyweight dependency and a media hop. Carrier interoperability is the main risk, handled as follows:

1. **Conformance baseline:** implement core SIP per RFC 3261, SDP offer/answer per RFC 3264, REFER per RFC 3515, NOTIFY per RFC 6665, DTMF per RFC 2833.
2. **Interoperability test matrix:** test against common PBX/SBC types and at least two SIP trunk providers using synthetic test accounts; record quirks (NAT, early media, codec order, session timers, REFER variants).
3. **Configuration over code forks:** per-trunk settings for transport, public address, codec preference, session timers, REFER style (blind transfer), and header customisation.
4. **Optional edge proxy:** if a carrier requires behaviour that is impractical in the Rust UA (complex topology hiding, unusual NAT/registration patterns), place a stateless SIP proxy such as **Kamailio** in front. Media stays in Rust.
5. **Observability:** SIP ladder capture per call (signalling only) for debugging carrier issues.

## 12. Deployment topology

```mermaid
flowchart LR
    subgraph Region["Regional cluster (one datacenter)"]
        LB["SIP entry<br/>(public IP per media node)"]
        subgraph CPU["CPU node pool"]
            M1["media + orchestrator #1"]
            M2["media + orchestrator #2"]
            A1["voiquyr-api"]
            W1["voiquyr-web"]
            P[("Postgres")]
            R[("Redis")]
            S3[("Object storage")]
            AN["AnonReq (optional)"]
        end
        subgraph GPU["GPU node pool"]
            G1["STT + LLM(vLLM) + TTS node #1"]
            G2["STT + LLM(vLLM) + TTS node #2"]
        end
    end
    LB --> M1
    LB --> M2
    M1 --> G1
    M2 --> G2
    M1 --> AN
    AN --> G1
```

- Single node: Docker Compose with all services.
- Multi node: Helm chart; media nodes use host networking or dedicated public IPs for RTP port ranges.

## 13. Open decisions

1. v2 location in the repository: root beside legacy trees, or a `v2/` directory.
2. Mechanism for masked transcript storage (AnonReq mask endpoint vs local masking pipeline).
3. Whether media and orchestrator ship as one binary or two services.
4. AMD approach: acoustic/heuristic first, model-based later.
5. Inbound call routing in MVP vs outbound-first.
