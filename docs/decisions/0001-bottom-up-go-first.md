# ADR-0001: Build bottom-up, Go first

**Status:** Accepted
**Date:** 2026-05-27

## Context

The real-time AI infrastructure niche sits between two stacks: a high-concurrency Go data plane (audio, sessions, gRPC bidi) and a Python LLM orchestration layer (streaming STT/LLM/TTS, tool calling, RAG). A credible portfolio project in this niche must demonstrate competence in both.

Three viable starting points existed:

1. **Top-down**: bootstrap a working voice loop with a high-level framework that hides the streaming details, then replace pieces with custom infrastructure over time.
2. **Vertical slice**: thinnest possible end-to-end working slice (browser mic → STT → LLM → TTS → browser) in week 1, then iterate each layer.
3. **Bottom-up**: start at the Go audio layer (mic capture, WebSocket, VAD, concurrent sessions), add STT in Phase 2, AI logic in Phase 3.

## Decision

Bottom-up. Start with Go audio infrastructure, no AI code until Phase 2.

## Rationale

- **Plays to the existing strength.** Twelve years of Go and distributed systems experience. The first iterations should produce talkable artifacts that reflect that depth.
- **Differentiation.** Every LLM developer can wire `getUserMedia` to OpenAI Realtime in an afternoon. The differentiator is "I started by capturing raw audio bytes in Go and handled 100 concurrent sessions before I touched an LLM."
- **Avoids the LLM-glue caricature.** "Built a wrapper around Claude" is what every AI engineer can claim. "Built the streaming audio data plane underneath it" is rare.
- **The hard parts come early.** Realtime audio (sampling, buffering, frame alignment, jitter, codec issues) is harder than wiring an LLM API. Doing it first means the later phases inherit a solid foundation; doing it last means refactoring through the LLM layer.

## Consequences

**Positive:**
- Each Phase 1 iteration produces a Go-shaped resume bullet.
- Concurrency, lifecycle, and observability are correct from day 1.
- The Go gateway becomes extractable (`realtime-audio-gateway-go`) at the end of Phase 1.

**Negative:**
- The first visible "AI feature" is 6+ weeks away (Iteration 8). Patience required.
- Risk of yak-shaving on audio infrastructure that's not yet validated by downstream needs.
- Demo-ability lags — no working voice loop until Phase 3.

**Mitigations:**
- Strict acceptance criteria per iteration. If an iteration takes >2x its estimate, escalate to "skip ahead and revisit."
- End-of-Phase-2 decision point: if bottom-up has become tedious, jump to Phase 3 and come back to optimize Go layers later.

## Alternatives considered

**Top-down** was rejected because high-level frameworks can produce a working demo in 30 lines of Python. That's a fast demo, but it's a tutorial with my name on it — the framework did the hard part. The whole reason for building this is to do the hard part.

**Vertical slice** was tempting but rejected because the thinnest slice that actually works (a high-level framework wired to a hosted realtime API) is again a tutorial. A meaningful vertical slice — custom gateway + custom service layer — is approximately Phase 1 + Phase 2 + Phase 3, i.e., bottom-up with the layers swapped to "do a little of each per week" instead of "finish each layer before moving on." We chose the latter because layer-at-a-time produces extractable libraries, and extractable libraries are independently useful.
