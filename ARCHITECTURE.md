# Architecture

System shape, component contracts, extraction plan. Updated at each phase boundary.

## Latency budget

Target: 700–800ms p95 end-to-end (user stops speaking → first audio byte of response). Human tolerance: 300–500ms; >800ms feels robotic. Streaming is non-negotiable at every layer.

| Component | p50 | p95 | Notes |
|---|---|---|---|
| VAD / end-of-turn | 0–50ms | 100ms | Semantic turn detection adds latency, cuts false interruptions |
| STT TTFB (partial) | 150ms | 300ms | Deepgram Nova-3; partials before user finishes |
| Network + routing | 20–50ms | 100ms | Regional deployment matters at scale |
| LLM TTFT (streaming) | 200–350ms | 500ms | Dominant bottleneck (~40–50% of total) |
| TTS TTFB (streaming) | 45–75ms | 150ms | Streaming TTS provider; chunk playback begins on first frame |
| **Total** | **420–520ms** | **700–800ms** | |

Any non-streaming layer adds 2–3 seconds and breaks the experience.

## Component contracts

### Go gateway

Owns the data plane. Manages concurrent browser WebSocket sessions, routes audio frames, runs VAD per session, emits session events to Python services over gRPC, surfaces Prometheus metrics for per-component latency.

Responsibilities:
- WebSocket accept + per-session goroutine lifecycle
- Binary PCM frame ingestion
- Per-session VAD with utterance start/end events
- gRPC bidi stream to Python STT/LLM/TTS services
- Cancel signals for barge-in (VAD detects user speech mid-TTS → cancel in-flight LLM + TTS)
- Session state in memory (no DB on the hot path)
- Prometheus histograms for STT TTFB, LLM TTFT, TTS TTFB, E2E RTT
- Graceful shutdown with WaitGroup-coordinated handler cleanup
- Health check endpoint reflecting connection liveness

Non-goals:
- LLM reasoning (delegated to Python)
- Tool calling (delegated to Python)
- Persistent storage (Phase 2+ delegates to Python service + Postgres)

### Python AI services

Own the LLM logic. Receive transcript fragments + audio events from Go via gRPC, run streaming LLM calls, manage tool invocations, return token streams + synthesized audio bytes back to Go.

Responsibilities (by service, added incrementally):
- **STT bridge**: forward audio frames from Go to Deepgram WebSocket, return partial + final transcripts
- **LLM orchestrator**: streaming LLM call with rolling transcript window, tool calling, cancel-aware
- **TTS bridge**: stream Cartesia output, chunk-aligned for browser playback
- **RAG service**: pre-load per-meeting context into in-memory cache at session start — no synchronous vector search on the hot path, since cross-network retrieval blows the latency budget
- **Eval harness**: replay-based conversation evaluation (Phase 4)

### Browser

Captures `getUserMedia` audio, processes through `AudioWorklet`, sends binary PCM frames over WebSocket. Receives transcripts, summaries, action events, TTS audio chunks. Queued playback via Web Audio API. Sends interrupt signal on detected speech (VAD client-side is fallback; server-side VAD in Go is authoritative).

## Service interface — Go ↔ Python

gRPC bidirectional streaming. Three reasons:
1. Streaming over HTTP request-per-utterance accumulates latency we can't afford.
2. gRPC bidi fits cross-language streaming pipelines under tight latency budgets — the connection stays open, and binary framing avoids serialization overhead per message.
3. Cancel signals (barge-in) propagate naturally over the open stream — no separate cancellation channel needed.

Proto definitions land in `proto/` once Phase 2 adds the first Python service. Until then, the contract is conceptual.

## Repository extraction plan

Each phase boundary, evaluate extracting a reusable piece into a standalone repository under the user's GitHub. Reusable Go pieces become Go modules; reusable Python pieces become PyPI packages.

| Library | Extract after | Purpose |
|---|---|---|
| `realtime-audio-gateway-go` | Phase 1 | Concurrent WebSocket audio gateway with per-session VAD |
| `vad-go` | Phase 1 | Go Silero VAD wrapper (only if no acceptable one exists by then) |
| `stt-bridge-go` | Phase 2 | Streaming client for Deepgram + AssemblyAI |
| `tts-bridge-go` | Phase 3 | Streaming client for major TTS providers |
| `voice-metrics-prom` | Phase 4 | Prometheus exporter for voice-AI-specific metrics |
| `voice-eval-harness` | Phase 4 | Replay-based conversation eval tool |

## What this architecture is NOT

- **Not telephony-integrated.** No SIP trunking, no PSTN integration in v1. The browser is the only audio source. Telephony is a separate concern that gets added only if a real use case demands it.
- **Not multi-tenant SaaS.** Single-tenant in v1. Multi-tenancy is a product question that gets answered when there's a product to multi-tenant.
- **Not a model training stack.** No fine-tuning, no embeddings training, no GPU clusters. The interesting problems here are integration and orchestration under latency pressure, not training.
- **Not mobile-first.** Web-first. Mobile is a later conversation.

## Decision records

Every non-obvious architectural choice gets an ADR in `docs/decisions/`. Format: numbered, dated, with Context / Decision / Consequences sections.

- [ADR-0001](./docs/decisions/0001-bottom-up-go-first.md) — Build bottom-up, Go first
- [ADR-0002](./docs/decisions/0002-aws-as-target-cloud.md) — AWS as the target cloud
