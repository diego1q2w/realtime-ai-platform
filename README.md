# realtime-ai-platform

Infrastructure layer for real-time AI systems — high-concurrency Go data plane meeting Python LLM orchestration. Built bottom-up from the audio bytes.

## What this is

Most LLM applications batch the LLM call and feel laggy. Voice agents and real-time copilots can't — they live in a sub-800ms p95 latency budget across STT, LLM, and TTS, with streaming at every layer. The interesting engineering happens at the seam between Go-based concurrent session orchestration and Python-based LLM logic.

This repository is the production-shaped reference implementation of that seam. The target use case is a browser-first real-time meeting copilot — live transcription, rolling summary, action extraction, voice Q&A with barge-in — but every component is built to generalize to voice agents, live translation, content moderation, and adjacent real-time AI domains.

## Status

```
Phase 0 — setup and direction (current)
└── Iteration ladder: docs/project-plan.md (private)

Next up: Iteration 1 — mic to disk in Go
```

The full 21-iteration ladder across 5 phases is documented privately in the companion career-strategy workspace; the public-facing milestones land here at each phase boundary.

## Architecture (target)

```mermaid
flowchart LR
    Browser["Browser<br/>mic + system audio"]
    Gateway["Go Gateway<br/>audio + VAD<br/>concurrent sessions"]
    AI["Python AI Services<br/>STT bridge · LLM · TTS · RAG"]
    Deepgram[Deepgram]
    LLM["Claude / GPT"]
    Cartesia[Cartesia]
    Qdrant[(Qdrant)]
    Prom[(Prometheus)]
    LF[(Langfuse)]

    Browser -- WebSocket / PCM frames --> Gateway
    Gateway -- gRPC bidi --> AI
    AI -- tokens · audio · events --> Gateway
    Gateway -- transcripts · summaries · actions --> Browser

    AI -.- Deepgram
    AI -.- LLM
    AI -.- Cartesia
    AI -.- Qdrant

    Gateway -.- Prom
    AI -.- LF
```

Component split:
- **Go gateway** owns the data plane — concurrent WebSocket sessions, audio frame routing, VAD, latency instrumentation, session lifecycle.
- **Python services** own the AI logic — streaming STT/TTS bridges, LLM orchestration with tool calling, RAG over pre-loaded context, evaluation.
- **gRPC bidi streaming** is the language boundary, not request/response HTTP — request-per-utterance HTTP accumulates latency that the budget can't absorb.

See [`ARCHITECTURE.md`](./ARCHITECTURE.md) for the longer breakdown and [`docs/decisions/`](./docs/decisions/) for ADRs.

## Tech (target stack)

| Layer | Choice | Why |
|---|---|---|
| Audio capture | Browser `getUserMedia` + Web Audio API | No telephony in v1; SIP added only if a Phase 5 wedge demands it |
| Transport | WebSocket binary PCM (Phase 1-3) → WebRTC (Phase 4+) | Start simple; upgrade when scale demands |
| Gateway language | Go (goroutines + channels) | Concurrent session orchestration is a Go-shaped problem |
| AI service language | Python (FastAPI + asyncio) | LLM ecosystem is Python-first |
| Service interface | gRPC bidi streaming | Streaming avoids the latency cost of HTTP request-per-utterance |
| STT | Deepgram Nova-3 streaming | Sub-300ms TTFB partial transcripts |
| LLM | Claude / GPT (streaming) | Token-by-token output is the dominant latency optimization |
| TTS | Cartesia Sonic-3 streaming | 45ms TTFB |
| RAG | Qdrant pre-loaded into in-memory cache per session | Synchronous vector search blows the voice latency budget |
| Observability | Prometheus + Grafana + Langfuse | Histograms not averages; conversation-level LLM tracing |
| Deploy | Kubernetes + Helm + ArgoCD on AWS EKS | Standard cloud-native pattern for streaming workloads |

## Repository layout

This is a monorepo. Reusable Go and Python libraries are extracted to standalone repositories at phase boundaries (see [`ARCHITECTURE.md`](./ARCHITECTURE.md) for the planned extractions).

```
realtime-ai-platform/
├── README.md                    you are here
├── ARCHITECTURE.md              system shape, component contracts, extraction plan
├── docs/
│   └── decisions/               ADRs — design decisions with context and tradeoffs
├── cmd/                         Go binaries (added in Iteration 1)
├── internal/                    Go internal packages
├── services/                    Python services (added in Phase 2)
└── .github/workflows/           CI
```

## Contributing

Personal project. Not currently accepting external contributions. If you're building in this space and want to talk shape, [open an issue](../../issues) — happy to compare notes.

## License

TBD — will pick before first code commit (Iteration 1).
