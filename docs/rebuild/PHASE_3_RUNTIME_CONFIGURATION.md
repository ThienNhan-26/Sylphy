# SYLPHY Phase 3 — Runtime Configuration Record

**Date:** 2026-11-27  
**Status:** Recorded from source inspection and Project Owner direction

## 1. Authoritative model and provider

| Setting | Intended value |
|---|---|
| Conversation model | Gemma 4 Artemis |
| Model file | `gemma-4-E2B-it-Artemis-Q3_K_M.gguf` |
| Conversation provider | `llama.cpp` |
| Cognition provider | `llama.cpp` |
| Default endpoint | `http://127.0.0.1:9931` |
| Conversation thinking | Enabled by default |
| Cognition thinking | Disabled by adapter request configuration |
| Cognition model | Inherits Conversation model unless a legacy override is explicitly supplied |

## 2. Runtime composition

The daemon creates one `asyncio.Semaphore(1)` and passes it to both the llama.cpp Conversation generator and `LlamaCppCognition`. This serializes local inference requests through the shared server.

Cognition is instantiated only when:
- an effective cognition model exists;
- autonomy is enabled; and
- an explicit sandbox root is supplied.

The provider instance is injected into `EntitySupervisor`; Entity Runtime remains the lifecycle and authority owner.

## 3. Legacy compatibility

Ollama remains present as a legacy compatibility option by explicit Project Owner decision (2026-11-28): keep the code, but do not use it in the default runtime.

Verified CLI defaults in the reviewed daemon source:
- `--conversation-provider`: `llama.cpp`.
- `--cognition-provider`: `llama.cpp`.

Ollama can only be selected explicitly through the legacy provider option; it is not an automatic fallback. The intended runtime does not require Ollama and does not require a separate `--cognition-model`.

**Phase 3 handling:** preserve the existing Ollama adapters and explicit legacy selection without further provider work. Do not benchmark, reactivate, or expand Ollama support. Revisit removal only through a separate Owner-approved decision.

## 4. Resource and performance evidence

**Fixed runtime:** Gemma 4 Artemis `gemma-4-E2B-it-Artemis-Q3_K_M.gguf`, llama.cpp at `http://127.0.0.1:9931`, Cognition thinking disabled, JSON response mode, temperature 0.

**Owner-run live characterization (15 sequential synthetic requests, 5 cases × 3 repeats; 2026-11-28 UTC):**
- Requests: 15/15 completed; HTTP 200 and finish reason `stop` for all 15.
- Latency: minimum 7.427 s, median 17.010 s, nearest-rank p95 18.510 s, maximum 18.510 s.
- Token usage: 9,258 prompt tokens; 5,478 completion tokens; aggregate 23.898 completion tokens/s across 229.223 s inference time.
- Resource sampling: 202 samples at 500 ms.
- System RAM: 33,939,380,480 bytes total; available RAM minimum 20,468,727,808 bytes (19.06 GiB), compared with 19.45 GiB at idle baseline.
- llama-server process: RSS peak 2,268,258,304 bytes (2.11 GiB); CPU sampled peak 604.6%.
- NVIDIA GPU: utilization peak 96%; VRAM usage peak 1,725 MiB of 4,096 MiB. Idle baseline VRAM was already 1,514 MiB; do not attribute all 1,725 MiB to this Cognition workload.
- These values are sampled peaks/minima for one host/run, not sustained averages or established service-level thresholds.

The historical 10,968 ms single observation is not used as a Gemma 4 performance value because the inspected record did not reliably bind it to this fixed runtime. The 2026-11-26 status snapshot contains `lfm3-uncensored-32k:latest` outcomes and shows Cognition disabled at the instant captured; it is not Gemma 4 acceptance evidence.

**Not measured / not established:**
- model load time;
- streaming time-to-first-token (the adapter uses non-streaming completion);
- sustained tokens/second distribution across runs;
- performance under concurrent non-LLM workload;
- agreed numeric latency/resource SLO thresholds.

The standalone benchmark utility samples system RAM, llama process RSS/CPU and `nvidia-smi` every 500 ms. It must be run with the Entity daemon and other inference clients stopped so that its standalone adapter slot cannot bypass the runtime's shared semaphore. Detailed per-case review and the raw JSON hash are recorded in `PHASE_3_CLOSURE_RECORD.md` Section 17.

## 5. Configuration truthfulness

No claim is made that every Gemma capability, Vietnamese quality target, or hardware utilization threshold has been benchmarked. Initial fixed-Gemma Cognition characterization is recorded; per-response quality issues are documented in the closure record. Model/provider comparison was excluded by Owner direction. The Windows Entity daemon smoke test now verifies one real read-only metadata intent succeeded and one Gemma Cognition request completed and was accepted as evidence by Brain. Exact Owner-supplied `/health` and `/status` values, IDs, and verification boundaries are recorded in `PHASE_3_CLOSURE_RECORD.md` Section 18. Live server-offline classification and reconnect after restarting the same server/model have passed on Windows. A fixed-Gemma live adapter truncation probe (`max_output_tokens=32`) also returned `invalid_output/output_truncated` with no result. A controlled Windows mid-generation interruption then terminated llama-server after `n_decoded=1`; the in-flight Cognition request was reviewed as `model_offline/transport_error`, rejected as evidence, and removed from inflight. After that interruption, the same llama.cpp server was restarted and a new request through the still-running Entity daemon completed as accepted evidence (`cog-b86e4cf176b1346ee1a91a15`, 21,241 ms; counters `8/8/8`, no inflight). This is one post-interruption recovery probe, not a repeated-restart or automatic-retry guarantee. See closure record Sections 19–23.
