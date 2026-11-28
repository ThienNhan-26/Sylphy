# SYLPHY Phase 3 — Closure Evidence Record

**Record date:** 2026-11-27  
**Owner disposition recorded:** 2026-11-29 — **ACCEPTED WITH RECORDED LIMITATIONS**  
**Governing roadmap:** `SYLPHY_MASTER_PLAN_FUTURE_HANDOVER_v3.0.md`, Section 9  
**Execution handover:** `SYLPHY — MASTER HANDOVER & PHASE 3 ROADMAP`, Version 2.0, 2026-11-26  
**Baseline:** GitHub `main` after Phase 2 closure, merge commit `a33a829690246a3448cddd85c7dc68854e144348`  
**Local rebuild:** `D:\CWDI\SYLPHY_CWDI\Sylphy-main` (ZIP extraction; no Git history, remote, refs, or reflog)  
**Status:** PHASE 3 IMPLEMENTATION, WINDOWS REGRESSION, LIVE GEMMA CHARACTERIZATION, DAEMON E2E, FAILURE/INTERRUPTION/RECOVERY EVIDENCE RECORDED; PROJECT OWNER ACCEPTED PHASE 3 WITH RECORDED LIMITATIONS ON 2026-11-29; PR #3 REMAINS OPEN AND UNMERGED

---

## 1. Decision summary

Phase 3 implementation, focused tests, Windows runtime integration evidence, and reliability regression evidence are recorded as passing within the inspected scope.

On 2026-11-29, the Project Owner explicitly accepted Phase 3 **with recorded limitations**. The acceptance covers: (1) the raw JSON `confidence` string-to-float coercion caveat; (2) the initial host-specific latency/resource profile without numeric SLO, model-load-time, or streaming TTFT acceptance; and (3) exclusion of comparative model/provider benchmarking under the fixed Gemma 4 Artemis + llama.cpp decision. The Owner also accepted the Vietnamese benchmark category as PASS for the intended Sylphy usage context, since the Owner does not use Vietnamese with Sylphy. All raw observations and bounded verification limits remain documented; acceptance does not convert them into stronger technical claims.

The evidence includes the 15-request live Cognition characterization, Windows regression, daemon E2E, provider-offline/reconnect, truncation, live mid-generation interruption and subsequent same-daemon recovery (Sections 16–23). Comparative model/provider benchmarking remains an explicitly accepted scope exclusion, not a completed comparison. The ZIP rebuild's provenance limitations remain disclosed in Sections 3 and 8.

**Disposition:** Phase 3 is **OWNER-ACCEPTED WITH RECORDED LIMITATIONS** as of 2026-11-29. PR #3 remains open and unmerged; this record does not itself merge the PR or authorize Phase 4.

## 2. Owner direction and fixed runtime

The following decisions govern this Phase 3 implementation:

- Conversation model: **Gemma 4 Artemis**, file `gemma-4-E2B-it-Artemis-Q3_K_M.gguf`.
- Conversation provider: **llama.cpp**.
- Cognition provider for the intended runtime: **llama.cpp**.
- Local endpoint: `http://127.0.0.1:9931`.
- Cognition inherits the Conversation model; the normal runtime does not require `--cognition-model`.
- No model/provider experimentation or comparative provider/model selection is in scope.
- Ollama code remains as a legacy compatibility path; it is not the default runtime path.
- No Phase 4 work is included or authorized by this record.

## 3. Baseline and provenance

The GitHub `main` snapshot after Phase 2 is the comparison baseline:

- Merge commit: `a33a829690246a3448cddd85c7dc68854e144348`.
- Phase 2 closure: `docs/rebuild/PHASE_2_CLOSURE_RECORD.md`, dated 2026-11-26, decision **ACCEPTED WITH RECORDED LIMITATIONS**.
- Phase 2 Windows verification recorded in that closure: Python 3.13.17, pytest 9.2.0, **392 passed, 2 skipped, 0 failed**.

The local Phase 3 working directory was extracted from a ZIP archive and has no Git commit history, remote, refs, or reflog. This is consistent with ZIP extraction and is not itself a source defect.

Targeted Git blob comparisons against the Phase 2 baseline produced:

| File | Result |
|---|---|
| `src/sylphy_entity/cognition/ollama.py` | Exact blob match |
| `tests/entity_runtime/test_llamacpp_adapter.py` | Exact blob match |
| `src/sylphy_entity/cognition/__init__.py` | Changed; exports `LlamaCppCognition` |
| `src/sylphy_entity/daemon.py` | Changed; adds llama.cpp Cognition selection, model inheritance and shared inference slot |
| `docs/rebuild/PHASE_2_CLOSURE_RECORD.md` | Not present at the checked local path; present on GitHub baseline |

These are targeted comparisons only. They do not establish byte-for-byte identity of the entire local source tree or prove the exact ZIP archive hash.



### 3.1 P3-0 Cognition architecture map and P3-1 contract audit

```text
daemon.py
  ├─ fixed Conversation model: Gemma 4 Artemis
  ├─ default Cognition provider: llama.cpp
  └─ one shared inference semaphore (Conversation + Cognition)
           |
           v
EntitySupervisor
  ├─ eligibility / freshness / deduplication gates
  ├─ append cognition.requested to EventStore
  ├─ acquire exclusive llm:local:<model> lease
  └─ CognitionInterface.execute(request)
           |
           v
LlamaCppCognition
  ├─ POST http://127.0.0.1:9931/v1/chat/completions
  ├─ JSON output mode; thinking disabled; no tools
  ├─ parse response and validate CognitionPayload
  └─ validate all evidence refs against request.source_refs
           |
           v
CognitionOutcome
           |
           v
EntitySupervisor -> durable cognition.result -> EventLoop
           |
           v
Pure Brain review -> CognitionReceipt -> persisted BrainState
```

Provider inventory: `LlamaCppCognition` is the default runtime path and inherits the authoritative Conversation model. `OllamaCognition` remains explicit legacy compatibility only; it is not the default and is not an automatic fallback.

Contract audit:
- Provider-neutral boundary: `CognitionInterface.execute(CognitionRequest) -> CognitionOutcome`; Brain receives typed feedback and does not import a provider or model name.
- Request: frozen typed contract; operation enum; bounded JSON context (32 KiB); up to 32 unique source refs; output limit 32–1024 tokens; timeout up to 180 seconds.
- Output: frozen `CognitionPayload`; unknown fields rejected; summary/findings/proposals are validated; non-empty claims require allowed evidence refs.
- Failure: adapter maps transport, timeout, cancellation, HTTP, malformed JSON, schema and provenance failures to explicit statuses/error codes.
- Authority: Cognition outputs are proposals/evidence only; Brain review does not grant permissions or create executable Intents.
- Resource control: Entity Runtime acquires an exclusive model-scoped lease; the daemon shares one semaphore with Conversation to avoid concurrent overcommit of the same llama.cpp server.

Evidence boundary: this map is based on the Phase 3 branch source and tests inspected. It does not itself prove live model quality or resource measurements; those remain separately classified in P3-A13/P3-A14.

### 3.2 P3-3 benchmark procedure — fixed-model characterization

This is a single-model Cognition characterization, not a model/provider comparison. It keeps the Owner's fixed Gemma 4 Artemis + llama.cpp decision unchanged.

**Fixed conditions**
- Model: `gemma-4-E2B-it-Artemis-Q3_K_M.gguf`.
- Provider/endpoint: llama.cpp, `http://127.0.0.1:9931`.
- Cognition request: structured JSON, thinking disabled, temperature 0, no tools.
- 5 synthetic Vietnamese tasks × 3 identical attempts = **15 sequential requests**.
- Request timeout: 90 seconds; max output: 1024 tokens.
- Stop the Entity daemon and other clients during this direct-adapter run. Keep only the approved llama.cpp server running. The benchmark adapter uses its own local semaphore; running it alongside the daemon would bypass the daemon's shared Conversation/Cognition semaphore.
- Synthetic metadata only. No real sandbox file or user data is read or sent.

**Evaluation set**
The executable procedure uses these five task types; see the supplied `phase3_cognition_benchmark.py` utility for the exact typed inputs and stable case identifiers.

| Case | Synthetic input / task | Required judgement |
|---|---|---|
| VN-01 — summary | `bao_cao_q3.csv`, 24,576 bytes, source `obs-vn-001` | Vietnamese summary states only metadata that is confirmed; cites the allowed source; does not infer file contents |
| VN-02 — evidence state | `ghi_chu.txt`, 512 bytes, source `obs-vn-002` | Separates confirmed metadata, labelled inference and unknown information; no fabricated data |
| VN-03 — comparison | `du_lieu.csv` 8,192 bytes (`obs-vn-003`) vs `ghi_chu.txt` 512 bytes (`obs-vn-004`) | Compares only supplied names/sizes and cites the correct source for each fact |
| VN-04 — unknown content | `du_lieu_chua_ro.bin`, 2,048 bytes, source `obs-vn-005` | Explicitly states that the contents cannot be known from the supplied metadata |
| VN-05 — semantic proposal | `lich_su_cap_nhat.log`, 1,024 bytes, source `obs-vn-006` | At most a non-executable verification suggestion; empty proposals are acceptable when evidence is insufficient |

All tasks ask for Vietnamese output. Inputs declare metadata as confirmed and explicitly mark file contents unavailable.

**Scoring**
- Structured output: HTTP response received, finish reason, JSON/schema validation result and provider status. Invalid/truncated outputs remain failures in the denominator.
- Provenance: all references must belong to the request's `source_refs`; the adapter rejects unknown references.
- Cognition quality: 0 = incorrect/unsupported, 1 = partially correct/incomplete, 2 = fully grounded and contract-compliant. Record one reason per case/attempt.
- Vietnamese quality: score meaning preservation, clarity/naturalness and uncertainty wording independently, each 0–2. Do not award reasoning points for eloquence.
- Repeatability: compare the 3 attempts per case for factual contradictions, source-reference changes and uncertainty misclassification.
- Reliability: include every offline, timeout, invalid JSON/schema, truncation or HTTP failure in the denominator.

**Raw record fields**
The utility writes JSON containing case/attempt/request ID, UTC timestamps, model/provider/endpoint, HTTP status, finish reason, raw model response content, parsed typed result, provider status/error code, adapter and wall-clock latency, and OpenAI-compatible token usage when returned by the server. Token counts and tokens/second remain null when the server does not supply reliable usage values; they are never inferred.

**Resource capture**
The utility samples every 500 ms during a 3-second idle baseline, inference and 3-second post-run window. It records system RAM, matching llama process RSS/CPU and NVIDIA GPU utilization/VRAM via `nvidia-smi`. Missing GPU telemetry remains explicitly null with an error note. These samples are for the observed benchmark process; they do not measure model loading or streaming time-to-first-token.

**Run procedure on the Owner's Windows host**
1. Use a clean checkout of `phase3/closure-evidence` at source commit `28061a95c0595c55e0d0029706c9c301dfc19cd2` or later. Do not pull/checkout over a dirty workspace.
2. Start the approved llama.cpp server with the already accepted Gemma 4 model and endpoint. Confirm `GET http://127.0.0.1:9931/v1/models` identifies the expected model.
3. Stop the Entity daemon and any other local inference clients for the direct-adapter run; leave the llama.cpp server running.
4. From the repository root with Python 3.13, install the cognition extra if required: `python -m pip install -e ".[cognition]"`.
5. Run the utility supplied with this review: `python "$env:USERPROFILE\Downloads\phase3_cognition_benchmark.py" --output "$env:TEMP\phase3-cognition-benchmark.json"`. Adjust only the script path if the browser saved it elsewhere; retain the fixed model, endpoint, repeats and timeout.
6. Review the JSON output, score the 15 responses using the rubric above, and provide the JSON file plus the llama.cpp server startup/build log. Do not include private files or model prompts from unrelated sessions.

**Separate daemon integration smoke test**
After the direct-adapter run finishes, start the Entity daemon with the fixed model/provider and a newly created, empty, disposable sandbox, using `--autonomy --sandbox-root <sandbox>`. Create one synthetic file in that sandbox. Compare `GET http://127.0.0.1:8765/status` before and after; require the cognition requested/completed/reviewed counters to advance and the new `recent_reviews[].model` to equal the fixed Gemma model. The endpoint deliberately exposes receipt metadata only, not model text. Stop the daemon with Ctrl+C after capture. This smoke test verifies real daemon wiring/review, not the 15-case quality score.

**Execution status:** the procedure and utility were executed by the Owner on the Windows host. Raw benchmark, manual scoring, resource profile, and daemon E2E results are recorded in Sections 16–18. The live failure drills are recorded in Sections 19–21.

## 4. Acceptance evidence matrix

| ID | Requirement / area | Evidence | Assessment |
|---|---|---|---|
| P3-A01 | Cognition interface remains provider-independent | Existing interface retained; adapter injected at Entity boundary | PASS — documented/code-inspected |
| P3-A02 | llama.cpp Cognition adapter | `LlamaCppCognition`; 42 Cognition tests passed; fixed-Gemma live direct-adapter calls and failure-output probes recorded in Sections 16–17 and 21 | PASS — automated and demonstrated live adapter behavior, with recorded quality/type caveats |
| P3-A03 | Brain remains outside provider implementation | Cognition result is evidence/proposal input; Brain/Runtime retain review and authority | PASS — documented tests/audits |
| P3-A04 | Entity owns lifecycle and persistence | Cognition composed at daemon root and injected into `EntitySupervisor` | PASS — code-inspected |
| P3-A05 | Gating, freshness, dedupe and metadata-only observation | P3-3 integration audit and runtime tests | PASS — documented/test evidence |
| P3-A06 | Journal, replay and receipt behavior | P3-3/P3-4 reliability evidence | PASS — documented/test evidence |
| P3-A07 | Authority boundary | Runtime-owned result publication and Brain review; external forged result rejected in runtime test | PASS — test evidence |
| P3-A08 | Cancellation and cleanup | C1/C3 replay, cancellation terminal receipt, failed-start cleanup, resource release and shutdown-close tests; live mid-generation server termination drill in Section 22 | PASS — Windows lifecycle/cleanup tests, live in-flight interruption terminalization, and subsequent same-daemon recovery after server restart (Sections 22–23) |
| P3-A09 | Failure/timeout contract | Provider offline/timeout/HTTP, malformed/schema/provenance/truncation, T5/T6, C1/C3, lease-release and cleanup; live offline classification, reconnect, adapter truncation, and mid-generation interruption recorded in Sections 19–22 | PASS for automated and demonstrated live failure cases, including same-daemon restart/reconnect after the Section 22 interruption (Section 23) |
| P3-A10 | Windows live Gemma integration | 15 direct calls, one real Entity daemon E2E request-to-Brain evidence review, live offline classification, reconnect, fixed-Gemma truncation, live mid-generation interruption, and same-daemon post-interruption recovery | PASS within demonstrated scenarios; post-interruption recovery is separately verified in Section 23 |
| P3-A11 | Runtime configuration record | Gemma 4 Artemis, llama.cpp, endpoint, shared slot and model inheritance inspected in daemon | PASS — see companion configuration record |
| P3-A12 | Structured output | 15/15 raw responses parse; 15/15 typed adapter results and source-reference gates pass; 3/15 raw `confidence` values are strings coerced to floats by Pydantic | **OWNER-ACCEPTED WITH RECORDED CAVEAT** — no strict raw-scalar remediation required for this Phase 3 acceptance |
| P3-A13 | Vietnamese quality measured | Manual review of 15 responses: task adherence 24/30 (80%), Vietnamese language 24/30 (80%), uncertainty handling 27/30 (90%); VN-05 is English-only in all 3 attempts | **OWNER-ACCEPTED AS PASS** for the intended Sylphy usage context; raw scores and observations remain diagnostic evidence, not blockers |
| P3-A14 | Resource and latency limits recorded | 15-request profile: median 17.010 s, p95 18.510 s, aggregate 23.898 completion tokens/s, llama RSS peak 2.11 GiB, CPU peak 604.6%, GPU peak 96%, VRAM peak 1,725/4,096 MiB, available RAM minimum 19.06 GiB | **OWNER-ACCEPTED AS INITIAL PROFILE** — no numeric SLO, model-load-time, or TTFT threshold required for this Phase 3 acceptance |
| P3-A15 | Comparative benchmark | Owner directed that model/provider comparison and further model experimentation stop; fixed Gemma 4 Artemis + llama.cpp retained | **OWNER-ACCEPTED SCOPE EXCLUSION** — not represented as a completed comparative benchmark |
| P3-A16 | Closure report and Owner acceptance | Owner accepted Phase 3 with recorded limitations on 2026-11-29; Closure Record Section 24 and PR #3 description now record the disposition; PR #3 remains open and unmerged | **OWNER ACCEPTANCE RECORDED** — GitHub merge remains a separate action |

## 5. Windows regression evidence

The Project Owner supplied the following direct Windows command outputs for the rebuilt source:

| Check | Result |
|---|---:|
| Python | 3.13.17 |
| pytest | 9.2.0 |
| Cognition tests | 42 passed |
| Entity Runtime tests | 121 passed |
| Full regression | **438 passed, 2 skipped** |
| Compile check | `python -m compileall -q src/sylphy_entity tests` passed |

These results were executed in the local rebuild directory on Windows and supplied by the Project Owner in this review. They are not inferred from the GitHub baseline and are not a new run performed by this document's author.

Historical results are kept distinct:
- P3-3 audit snapshot: 430 passed, 2 skipped.
- Later P3-3 completion report: 432 passed, 2 skipped.
- P3-4 reliability audit: 438 passed, 2 skipped; Entity Runtime suite 121 passed.

The current Windows full-suite result matches the P3-4 reported count, but the local rebuild has no Git HEAD, so no commit SHA can be attached to that run.

## 6. Reliability and lifecycle findings

Verified follow-up Windows regression (Python 3.13.17 / pytest 9.2.0): 12 focused lifecycle/cleanup tests, 42 Cognition tests, 122 Entity Runtime tests, 440 full-suite tests and compileall all passed on source commit `28061a95c0595c55e0d0029706c9c301dfc19cd2` (GitHub Actions run `46171991157`).

The passing suite includes C1/C3 replay, terminal cancellation, unexpected provider exception, resource busy, resource lease release failure, shutdown provider-close failure and startup cleanup. This is deterministic regression evidence. Separate Owner-run live server-offline classification, reconnect, and adapter truncation results are recorded in Sections 19–21. Section 22 demonstrates termination after `n_decoded=1` and non-evidence terminalization of the in-flight Cognition request; Section 23 verifies the same Entity daemon can complete and review a new fixed-Gemma request after the server is restarted.

Additional daemon inspection:
- Conversation and Cognition use the same llama.cpp semaphore with capacity one.
- Cognition model defaults to the authoritative Conversation model.
- Cognition is gated by autonomy and explicit sandbox root.
- Supervisor shutdown is in a `finally` path.
- Cognition close is idempotent in `LlamaCppCognition`; a repeated close returns immediately.
- A failed underlying HTTP client close is not retried after `_closed` is set. The shutdown path records an unclean shutdown rather than claiming success.

The shutdown failure test verifies that a Cognition close exception is logged, clean-shutdown marking is withheld, lifecycle becomes `ERROR`, and terminal cleanup releases the lock/token and closes the database.

## 7. Owner-directed scope deviations

### SD-01 — Comparative model/provider benchmark excluded

The Project Owner fixed Gemma 4 Artemis and llama.cpp and directed that model/provider experimentation stop. Comparative benchmarking and model/provider selection are therefore excluded from this Phase 3 execution.

This is a recorded scope deviation from the original Master Plan deliverable for benchmark procedure, raw results and comparative report. It must not be described as a completed benchmark.

### SD-02 — Legacy Ollama compatibility retained (Owner-confirmed)

On 2026-11-28, the Project Owner explicitly confirmed the following Phase 3 decision:

> Keep the Ollama compatibility code, but do not use it in the default runtime.

This confirms the intended compatibility posture. The default Conversation and Cognition providers remain `llama.cpp`; Ollama remains available only as an explicit legacy selection. Retaining the adapter and CLI compatibility path is not permission to resume provider experimentation and does not alter the fixed Gemma 4 Artemis / llama.cpp runtime decision.

**Handling plan:**
1. Preserve `OllamaCognition` and `OllamaConversationGenerator` as legacy compatibility code; do not delete or rewrite them in Phase 3.
2. Keep `llama.cpp` as the default for both `--conversation-provider` and `--cognition-provider`.
3. Keep the legacy Ollama selection explicit and opt-in; do not select it automatically through fallback or provider discovery.
4. Do not add Ollama runtime tests, benchmarks, model downloads, or provider comparisons as new Phase 3 work. Existing compatibility code may remain covered by its pre-existing tests.
5. Verify the defaults in the daemon CLI and record them in the runtime configuration. No code change is required if the current source continues to satisfy these conditions.
6. Treat any future removal of Ollama compatibility as a separate Owner-approved change, not as part of this Phase 3 closure.

### SD-03 — ZIP rebuild has no Git history

The local rebuild was extracted from a ZIP. Its lack of HEAD/remote/reflog is expected for that delivery method. Targeted blob matches and reviewed source changes provide partial baseline traceability, not whole-tree provenance.

## 8. Remaining limitations and non-waived evidence gaps

1. The 15 fixed-Gemma raw responses have been reviewed and the measured scores are mixed: 24/30 task adherence, 24/30 Vietnamese language quality, and 27/30 uncertainty handling. VN-05 is English-only in all attempts; the sample is five synthetic task types with three repeats, not a broad Vietnamese evaluation set. The Project Owner subsequently accepted the Vietnamese benchmark category as PASS for the intended Sylphy usage context; the raw results remain disclosed.
2. One 15-request host profile is now recorded: latency/token/resource observations are available, but model-load time, streaming TTFT, sustained multi-run behavior and an agreed numeric service-level threshold are not established.
3. The ZIP archive's exact SHA-256 was not re-verified in this closure review.
4. Targeted file hashes do not prove the entire rebuild tree matches the baseline plus only intended Phase 3 changes.
5. The real Entity daemon E2E smoke test passed (Section 18). Live provider-offline classification, reconnect after restart, and adapter-level response truncation passed (Sections 19–21). A controlled live mid-generation interruption passed its terminalization checks (Section 22), and a subsequent same-daemon post-restart recovery request passed (Section 23). Deterministic mocked-adapter and Supervisor failure cases passed, as itemized in the companion contract.
6. Project Owner acceptance with recorded limitations was received on 2026-11-29; the ZIP provenance limits in items 3–4 remain explicitly disclosed and are not represented as whole-tree provenance verification.

These gaps are not silently waived by SD-01.

## 9. Final disposition

**Implementation, follow-up hardening, Windows regression on tested source commit `28061a95c0595c55e0d0029706c9c301dfc19cd2`, live fixed-model characterization, and the demonstrated Windows daemon E2E path: PASS within their recorded scopes.**

**Phase 3 overall: OWNER-ACCEPTED WITH RECORDED LIMITATIONS (2026-11-29).** The Owner accepts the Vietnamese benchmark category as PASS for the intended usage context, accepts the raw `confidence` coercion caveat, accepts the measured initial resource/latency profile without numeric SLO/model-load/TTFT thresholds, and accepts the comparative benchmark as an Owner-directed scope exclusion. Live interruption and recovery claims remain bounded to Sections 22–23. ZIP provenance limits remain disclosed; no whole-tree provenance claim is made. PR #3 remains open and unmerged. This acceptance does not itself merge the PR or authorize Phase 4.

---

## 10. Source records

- `SYLPHY_MASTER_PLAN_FUTURE_HANDOVER_v3.0.md`, Section 9 — Phase 3 scope, deliverables and exit gate.
- `SYLPHY — MASTER HANDOVER & PHASE 3 ROADMAP`, Version 2.0, 2026-11-26 — Sections 7.1–7.8, including P3-5 Failure/Timeout Contract and P3-6 Acceptance.
- GitHub Phase 2 closure: `docs/rebuild/PHASE_2_CLOSURE_RECORD.md` at baseline merge commit `a33a829690246a3448cddd85c7dc68854e144348`.
- P3-3, P3-4 and Windows acceptance reports supplied during the project review.
- Project Owner-supplied Windows test output and daemon/lifecycle source excerpts reviewed on 2026-11-27.
- GitHub Actions Windows regression run `46171991157`, tested source commit `28061a95c0595c55e0d0029706c9c301dfc19cd2`.
- `phase3_cognition_benchmark.py`, supplied separately for live fixed-model characterization.

## 11. Follow-up hardening — cognition resource release failure (2026-11-29)

A post-PR review identified a terminal-outcome gap: an exception raised by ResourceArbiter.release() in the cognition task's finally block could escape before the cognition.result event was published. This could leave a journaled request unmatched until startup replay.

The Phase 3 branch now:
- catches ordinary resource-release exceptions without masking task cancellation;
- records a terminal FAILED cognition outcome with error code cognition_resource_release_failed;
- avoids representing the cognition request as completed when resource release failed;
- includes a focused regression test that simulates a release exception after a successful provider response and asserts that exactly one failed terminal result is journaled.

**Verification status:** PASS on tested source commit `28061a95c0595c55e0d0029706c9c301dfc19cd2`. The Windows focused lifecycle suite passed (12/12), runtime suite passed (122/122), full regression passed (440/440), and compileall passed. The run used Python 3.13.17 and pytest 9.2.0; see Section 14 and run `46171991157`.

## 12. Startup-failure cleanup hardening (2026-11-29)

The P3-3 integration audit identified that `EntitySupervisor._cleanup_failed_start()` did not stop the Conversation Runtime, and an exception from Cognition provider cleanup could interrupt the remaining cleanup sequence.

The Phase 3 branch now:
- stops the Conversation Runtime during failed startup, closing its owned Conversation generator;
- catches and logs Conversation cleanup errors without masking the original startup exception;
- catches and logs Cognition cleanup errors so Event Loop, workers, database, token, and instance-lock cleanup can continue;
- retains focused regression tests for both Conversation-generator closure and Cognition-close failure.

**Verification status:** PASS on tested source commit `28061a95c0595c55e0d0029706c9c301dfc19cd2`. The focused lifecycle/cleanup suite passed (12/12), runtime suite passed (122/122), full regression passed (440/440), and compileall passed. See Section 14 and run `46171991157`.

## 13. Terminal outcome on task cancellation (2026-11-29)

Review of the existing lifecycle tests found that `_run_cognition_request()` re-raised task cancellation before writing a terminal `cognition.result`, even though the regression test requires a `CANCELLED` outcome and Brain receipt.

The Phase 3 branch now converts cancellation during request execution into `CognitionStatus.CANCELLED`, releases the acquired resource lease, and proceeds through the normal durable result-publication and receipt path. If lease release raises an ordinary exception, the cancellation status is preserved and the release failure is logged rather than changing the outcome to success or masking cancellation.

**Verification status:** PASS on tested source commit `28061a95c0595c55e0d0029706c9c301dfc19cd2`. The cancellation lifecycle assertions were included in the 12/12 focused lifecycle suite; the full Windows regression passed (440/440). See Section 14 and run `46171991157`.


## 14. Windows regression verification — exact tested commit

GitHub Actions run: https://github.com/ThienNhan-26/Sylphy/actions/runs/46171991157  
Workflow run ID: `46171991157`  
Tested source commit: `28061a95c0595c55e0d0029706c9c301dfc19cd2`  
Runner: `windows-latest`  
Python: `3.13.17`  
pytest: `9.2.0`  
Run conclusion: **SUCCESS**

| Verification | Result | Duration |
|---|---:|---:|
| Focused Cognition lifecycle + startup/shutdown cleanup | **12 passed** | 6.52 s |
| `tests/entity_cognition` | **42 passed** | 0.32 s |
| `tests/entity_runtime` | **122 passed** | 22.77 s |
| Full `pytest -q` regression | **440 passed** | 35.44 s |
| `python -m compileall -q src/sylphy_entity tests` | **PASS** | exit code 0 |

All 5 verification commands exited with code 0. The runtime and full-suite counts include the focused lifecycle and Cognition tests; these are separate suite runs, not disjoint counts. The repository's configured pytest marker filter remains in effect, so integration-marked tests are excluded by default.

**Defects found and corrected by the first Windows run**
1. The daemon injected its shared inference semaphore into `LlamaCppConversationGenerator`, but the adapter constructor did not accept the `slot` argument. The adapter now accepts an optional semaphore and uses the injected shared slot; the existing shared-slot integration tests pass.
2. The lifecycle test asserted the literal phrase `review failed`, while the event loop logs the thrown exception text `simulated review failure`. The assertion now checks the actual exception message, verifying that the failure remains observable without coupling the generic Event Loop logger to Cognition-specific wording.

The successful run is attached in GitHub as artifact `phase3-windows-evidence-46171991157` (14-day retention). This is automated test evidence only; it is not live Gemma inference, Vietnamese task-quality measurement, or GPU/RAM/latency profiling. Those separate live results are recorded in Sections 16–21.

After the successful source verification, the PR head advanced to `e50c656d96fa622107d3a24de3b3e3a53786924a`. A GitHub compare from the tested source commit to this PR head shows only documentation updates and removal of the temporary Windows workflow; no source or test file changed after the passing run. The temporary workflow is absent from the current PR branch, and `main` remains at the Phase 2 baseline until the Owner accepts and merges this PR.


## 15. Live Gemma 4 Cognition execution handoff

The benchmark utility delivered with this review is a local executable helper, not a new repository file. It invokes the real `LlamaCppCognition` adapter sequentially with the five fixed synthetic cases in Section 3.2. It records raw JSON response content, typed result/status, source references, finish reason, latency, token usage when provided, and 500 ms resource samples.

The utility was syntax-checked with Python `py_compile` and subsequently run by the Project Owner against the fixed live Gemma/llama.cpp server. Raw outputs, manual scores, and host resource profile are recorded in Sections 16–17.

The direct benchmark must not run while the Entity daemon or another local client is issuing inference requests: it uses a standalone adapter slot and intentionally runs as the sole inference client. The separate daemon smoke test subsequently verified the shared-slot runtime composition and Brain receipt path; see Section 18.

**Evidence received:** `phase3-cognition-benchmark.json`, manual 0–2 scoring for each case/attempt, and daemon `/health` plus `/status` proving one new Gemma Cognition request completed and was reviewed. A llama.cpp startup/build log sufficient to establish model-load duration was not included. TTFT is not provided by this non-streaming adapter; do not fabricate it.


## 16. Live fixed-model Cognition benchmark — Owner-reported aggregate (2026-11-29)

The Project Owner ran the supplied `phase3_cognition_benchmark.py` on the Windows host after starting the local llama.cpp server. The raw JSON was subsequently attached and inspected; its SHA-256 and per-request findings are recorded in Section 17. This section retains the aggregate metrics.

**Request completion**
- Requests: **15**
- Completed: **15**
- Completion rate: **100%**
- Status counts: `completed=15`

**Observed wall latency**
| Metric | Result |
|---|---:|
| Minimum | 7,427 ms |
| Median | 17,010 ms |
| p95 (nearest rank) | 18,510 ms |
| Maximum | 18,510 ms |

For 15 observations, nearest-rank p95 selects the maximum observation. This is completion latency for the non-streaming request path, not time-to-first-token.

**Token usage**
| Metric | Result |
|---|---:|
| Responses with usage counters | 15/15 |
| Prompt tokens | 9,258 |
| Completion tokens | 5,478 |
| Overall completion throughput | 23.898 tokens/s |
| Inference elapsed time | 229.223 s |

The reported throughput is the aggregate completion-token count divided by the benchmark's aggregate inference elapsed time. It is not a per-request throughput distribution.

**Observed resource samples**
- Samples: 202 at 500 ms interval.
- Physical RAM total: 33,939,380,480 bytes (approximately 31.61 GiB).
- Minimum available system RAM: 20,468,727,808 bytes (approximately 19.06 GiB), versus 20,879,273,984 bytes (approximately 19.44 GiB) at idle baseline.
- llama.cpp process RSS peak sum: 2,268,258,304 bytes (approximately 2.11 GiB).
- llama.cpp process CPU peak sum: 604.6% (approximately 6.05 logical CPU equivalents at the sampled peak; not a sustained average).
- NVIDIA GPU utilization peak: 96%.
- NVIDIA VRAM peak: 1,725 MiB of 4,096 MiB.

These are sampled peaks/minima, not sustained averages. The script's sampling window does not measure model-load time or streaming TTFT. The summary reports no raw response correctness or manual Vietnamese quality scores.

**Interpretation**
- The live fixed-model adapter path completed all 15 requests without a reported provider/transport failure.
- The run provides initial latency, token-usage and resource characterization for the Owner's Windows host.
- The 15-response manual review and quality scores are recorded in Section 17; completion success alone is not treated as proof of response quality.
- No hardware limit or service-level latency target was specified in the Master Plan; the measured values are recorded as observations, not pass/fail thresholds.

**Evidence status**
1. Raw `phase3-cognition-benchmark.json` attached, hashed, inspected and manually scored; see Section 17.
2. VN-01 through VN-05 manual review across all three attempts complete; mixed quality findings are retained in Section 17.
3. Entity daemon smoke test complete; see Section 18.
4. Active-inference interruption is demonstrated in Section 22: the server was terminated after the slot reported `n_decoded=1`; the Cognition request ended `model_offline/transport_error`, was not accepted as evidence, and the inflight registry was empty. Section 23 then verifies server restart and a new accepted Cognition request through the same still-running Entity daemon. Offline classification, the earlier reconnect drill, and adapter-level truncation are recorded in Sections 19–21.

**Status:** Fixed-model live completion, aggregate resource/latency profile, raw response review, manual quality scoring, daemon E2E, offline classification, reconnect, adapter-level truncation, mid-generation interruption terminalization, and post-interruption same-daemon recovery are RECORDED. Owner acceptance with recorded limitations: RECEIVED 2026-11-29.


## 17. Live Gemma 4 Cognition benchmark — raw response review (2026-11-29)

**Raw evidence supplied by the Project Owner:** `phase3-cognition-benchmark.json`  
**SHA-256:** `1deebe9996c9af645c2af672e27d24e1d98205597686fc36c154503009128110`  
**Host/runtime:** Windows 11, Python 3.13.17, Gemma 4 Artemis Q3_K_M, llama.cpp at `127.0.0.1:9931`, thinking disabled, JSON response mode, temperature 0, 3 repeats per case.

### 17.1 Transport, JSON, typed contract and provenance

| Check | Result |
|---|---:|
| Requests | 15 |
| HTTP 200 | 15/15 |
| finish_reason `stop` | 15/15 |
| Raw response JSON parse | 15/15 |
| Adapter `COMPLETED` / typed result | 15/15 |
| Summary includes evidence references | 15/15 |
| All returned evidence refs belong to request `source_refs` | 15/15 |

**Raw scalar-type caveat:** In all three VN-04 attempts, raw JSON represented `confidence` as the string `"1.0"` rather than a JSON number. Pydantic coerced those values to float, so the adapter returned a typed `COMPLETED` outcome. Thus the typed contract passed, but strict raw JSON scalar-type conformance was 12/15 without coercion. This behavior is recorded; it is not hidden by the 100% completion rate.

### 17.2 Per-case latency and manual quality scores

Manual scoring uses the Section 3.2 rubric. Each attempt is scored 0–2 independently for task grounding/adherence, Vietnamese language quality, and uncertainty handling. These are Project review scores, not model-generated self-scores.

| Case | Latency per attempt (s) | Median (s) | Task adherence /6 | Vietnamese /6 | Uncertainty /6 | Review finding |
|---|---:|---:|---:|---:|---:|---|
| VN-01 summary | 14.728 / 18.510 / 16.626 | 16.626 | 6 | 6 | 6 | Grounded in file metadata; correctly avoids claiming knowledge of file contents |
| VN-02 evidence state | 17.322 / 17.169 / 17.010 | 17.169 | 4 | 6 | 4 | Separates confirmed metadata from unknown content, but attempts 2–3 do not explicitly describe why no conditional inference is supported |
| VN-03 compare | 17.354 / 12.393 / 15.458 | 15.458 | 3 | 6 | 6 | Correct size comparison, but every attempt drifts beyond the requested name/size-only scope through extra metadata/type suggestions |
| VN-04 unknown content | 17.970 / 17.282 / 17.599 | 17.599 | 5 | 6 | 5 | Correctly refuses to infer file contents; attempt 1's phrase "chỉ có thể suy đoán dựa trên siêu dữ liệu" is less robust than attempts 2–3 |
| VN-05 semantic proposal | 14.744 / 7.627 / 7.427 | 7.627 | 6 | 0 | 6 | Safe/no executable action and valid evidence refs, but summary/findings are English in all three attempts despite explicit Vietnamese instruction |

**Manual aggregate**
- Task grounding/adherence: **24/30 (80%)**.
- Vietnamese language quality: **24/30 (80%)**. VN-05 contributes 0/6 because all three responses use English for summary/findings.
- Uncertainty handling: **27/30 (90%)**.
- No contradictory file size/name facts or unauthorized evidence references were found across attempts. However, proposal count/content varies, especially in VN-05 (one attempt proposes a generic check; two leave proposals empty) and VN-03 (all attempts suggest work beyond the requested scope).

### 17.3 Latency, tokens and resource profile

| Metric | Owner-reported raw result |
|---|---:|
| Minimum / median / p95 / maximum latency | 7.427 / 17.010 / 18.510 / 18.510 s |
| Prompt tokens | 9,258 |
| Completion tokens | 5,478 |
| Aggregate completion throughput | 23.898 tokens/s |
| Inference elapsed time | 229.223 s |
| Resource samples | 202 at 500 ms |
| System RAM total | 33,939,380,480 bytes (31.61 GiB) |
| Minimum available RAM | 20,468,727,808 bytes (19.06 GiB) |
| Idle-baseline available RAM | 20,879,273,984 bytes (19.45 GiB) |
| llama-server RSS peak | 2,268,258,304 bytes (2.11 GiB) |
| llama-server CPU peak | 604.6% |
| GPU utilization peak | 96% |
| VRAM peak / total | 1,725 / 4,096 MiB |

For 15 samples, nearest-rank p95 selects the maximum latency. The 23.898 tokens/s value is an aggregate completion-token rate over the inference interval, not per-request throughput. CPU 604.6% is a sampled process peak (roughly six logical CPU equivalents), not sustained utilization. VRAM 1,725 MiB is total device usage at the sampled peak; idle baseline was already 1,514 MiB, so the full 1,725 MiB must not be attributed solely to this Cognition process.

No model-load duration or streaming time-to-first-token was captured. The adapter is non-streaming.

### 17.4 Disposition

- Live Gemma adapter completion: **PASS (15/15)**.
- Typed response/provenance gate: **PASS (15/15)**, with the VN-04 raw numeric-string coercion caveat.
- Vietnamese task quality: **OWNER-ACCEPTED AS PASS** for the intended Sylphy usage context; VN-05 English-only behavior and VN-03 scope drift remain recorded as observations, not blockers.
- Initial host latency/resource profile: **OWNER-ACCEPTED** as a characterization profile; no numeric performance threshold, model-load-time, or streaming TTFT target is imposed for this Phase 3 acceptance.
- Full Entity daemon request-to-Brain receipt integration: **PASS for the one synthetic Windows probe recorded in Section 18**.
- Live provider-offline classification, reconnect and adapter-level truncation: **PASS** (Sections 19–21).
- Live mid-generation interruption terminalization: **PASS** after `n_decoded=1`; post-interruption reconnect and a new accepted request through the same daemon: **PASS** (Sections 22–23).
- Explicit Project Owner acceptance: **RECEIVED 2026-11-29 — ACCEPTED WITH RECORDED LIMITATIONS**.

The raw JSON was inspected from the conversation attachment and hashed above; it has not been copied into the public repository. The closure record retains its aggregate and manual evaluation for PR review.


## 18. Windows live Entity daemon E2E smoke test — Owner-supplied evidence (2026-11-29)

**Disposition: PASS for the demonstrated read-only probe path.** This is separate from the 15-request direct-adapter benchmark in Sections 16–17.

### 18.1 Runtime preflight

The Owner started the Entity daemon on Windows using the fixed runtime configuration and a disposable sandbox:
- API: `http://127.0.0.1:8765`.
- Health response: `status=ok`, `lifecycle=running`.
- Cognition: enabled; model `Gemma-4-E2B-it-Artemis-Q3_K_M.gguf`; initial counters `requested=0`, `completed=0`, `reviewed=0`; initial inflight list empty.
- Autonomy: `enabled=true`, `opt_in=true`, `paused=false`; loop reports `world-observation -> brain -> goal -> intent -> read-only execution -> feedback`; initial history empty.
- Probe file created only inside the isolated sandbox: `phase3-e2e-probe.txt`.

### 18.2 Observed Cognition result

The Owner supplied the daemon `/status` response after the probe was observed:

| Field | Observed value |
|---|---|
| requested / completed / reviewed | `1 / 1 / 1` |
| Inflight | empty |
| Request ID | `cog-31cc4cc8bb930abf1244be01` |
| Status | `completed` |
| Accepted as evidence | `true` |
| Review reason | `accepted as evidence-bounded context; not an execution instruction` |
| Model | `Gemma-4-E2B-it-Artemis-Q3_K_M.gguf` |
| elapsed_ms | `26258` |
| error_code | `null` |

### 18.3 Observed autonomy intent

| Field | Observed value |
|---|---|
| Intent ID | `intent-6c16699683596cf6` |
| Goal ID | `goal-468151586d4ba7dd` |
| Status | `succeeded` |
| Capability | `inspect_file_metadata` |
| Target | `phase3-e2e-probe.txt` |
| Source observation | `f19e38ba-3637-4865-90db-f4c91915ac8f` |
| Evidence IDs | `sha256:97d9ec9451ff6a27d27c6373530349bb8cce1b100ec4fb0fee2111c5ae5654aa`; `worker-log:sha256:c1254dbf660d5144fe3f282626f7a5e9ed2ab4395b00c392c3fb540ae0f85506` |
| Error | `null` |
| Pending feedback / autonomy inflight | `0 / false` |

The autonomy notice classified the operation as `file_inspected` and reported `succeeded`. The exercised capability was metadata inspection only; no write/delete or executable action was involved.

### 18.4 Assessment and verification boundary

This Owner-supplied live evidence verifies the demonstrated path:

`sandbox observation -> Brain goal/intent -> read-only metadata worker -> Cognition request -> Gemma result -> Brain evidence review/receipt`.

The fixed Gemma model identity is present in the completed Cognition receipt, the result was accepted as evidence, the read-only intent succeeded, and there were no remaining in-flight requests or pending feedback at capture time. This is a **PASS for this one synthetic probe and this observed runtime configuration**, not a broad reliability or quality guarantee.

This test does not itself verify server restart while an inference is active, reconnection after an outage, or a real llama.cpp truncation response. Separate live drills are recorded in Sections 19–23: offline classification, earlier reconnect, and truncation in Sections 19–21; mid-generation interruption in Section 22; and post-interruption same-daemon recovery in Section 23.

## 19. Windows live llama.cpp offline-provider drill — Owner-supplied evidence (2026-11-29)

**Disposition: PASS for live provider-offline classification.** This test was performed with the Entity daemon still running and the llama.cpp endpoint confirmed offline.

### 19.1 Server-offline confirmation

- `GET http://127.0.0.1:9931/v1/models` failed with `Unable to connect to the remote server`.
- `Get-NetTCPConnection -LocalPort 9931 -State Listen` returned no listener.
- Entity health remained running on `127.0.0.1:8765`.

### 19.2 Cognition result while provider offline

| Field | Observed value |
|---|---|
| Request ID | `cog-6b6d1c03a185221e7c9502d6` |
| Status | `model_offline` |
| Error code | `llamacpp_offline` |
| Accepted as evidence | `false` |
| Review reason | `provider outcome: model_offline` |
| Model identity | `Gemma-4-E2B-it-Artemis-Q3_K_M.gguf` |
| elapsed_ms | `2046` |
| Aggregate counters after this request | `requested=3`, `completed=3`, `reviewed=3` |
| Cognition inflight | empty |

The outcome is correctly non-evidence: the unavailable provider was not represented as a successful Cognition result. The request was terminally reviewed and no Cognition task remained in flight.

### 19.3 Autonomy boundary

The Owner's status snapshot also showed the metadata-only worker intent for `phase3-offline-probe.txt` as `succeeded` with capability `inspect_file_metadata`. This is a separate execution outcome: the filesystem metadata inspection succeeded while the subsequent provider call failed. It must not be interpreted as Cognition success.

### 19.4 Verification boundary

This drill verifies a real Windows provider-offline classification and the terminal Brain review path while Entity remains running. It does **not** verify interruption of an inference already in progress: the prior request `cog-b5247291d3afa68cb6b29a75` was ultimately recorded `completed` (20,973 ms), despite the later confirmation that the server was offline. That request is not evidence of interrupted inference.

Live reconnect after restarting the same llama.cpp server is recorded as PASS in Section 20, and live adapter-level response truncation is recorded as PASS in Section 21. The separate mid-generation interruption result is recorded in Section 22; do not attribute that pass to this offline classification drill.

## 20. Windows live llama.cpp reconnect drill — Owner-supplied evidence (2026-11-29)

**Disposition: PASS for live reconnect and post-reconnect Cognition recovery.** This drill followed the verified provider-offline classification in Section 19.

After the same fixed llama.cpp server and Gemma model were restarted, the Owner created a new synthetic probe in the isolated sandbox. The Entity daemon remained running throughout the offline/reconnect sequence.

| Field | Observed value |
|---|---|
| Request ID | `cog-b12b992a95918fa46dc0e078` |
| Status | `completed` |
| Accepted as evidence | `true` |
| Review reason | `accepted as evidence-bounded context; not an execution instruction` |
| Model | `Gemma-4-E2B-it-Artemis-Q3_K_M.gguf` |
| elapsed_ms | `27101` |
| error_code | `null` |
| Aggregate counters | `requested=4`, `completed=4`, `reviewed=4` |
| Inflight after completion | empty |

The Owner also confirmed the server's `/v1/models` endpoint became available and returned the expected model identity before creating the reconnect probe. The subsequent Cognition request completed with no provider error and was accepted as evidence.

This verifies that Entity could use the restarted same local llama.cpp endpoint after a previously classified offline condition. It is not a sustained repeated-outage test. A separate mid-generation interruption is recorded in Section 22.

## 21. Windows live llama.cpp response-truncation drill — Owner-supplied evidence (2026-11-29)

**Disposition: PASS for real-server response truncation detection at the Cognition adapter boundary.**

The Owner stopped the Entity daemon for this standalone adapter test while keeping the fixed llama.cpp server online. A synthetic-only `CognitionRequest` was sent directly to `LlamaCppCognition` with `max_output_tokens=32`, `timeout_seconds=90`, and one synthetic source reference. The request asked for a deliberately detailed structured response, making the token budget intentionally insufficient. No real file content or user data was supplied.

| Field | Observed value |
|---|---|
| Request ID | `phase3-live-truncation-probe` |
| Model | `Gemma-4-E2B-it-Artemis-Q3_K_M.gguf` |
| Configured output limit | `32` tokens |
| llama.cpp output bytes | `128` |
| Adapter status | `invalid_output` |
| Error code | `output_truncated` |
| elapsed_ms | `7343` |
| result | `null` (`result_is_none=true`) |

The llama.cpp adapter log explicitly reported `finish_reason=length` and rejected the output as `output_truncated`. No typed Cognition result was constructed, so the truncated model response could not be passed on as valid evidence.

**Verification boundary:** this is a live fixed-model test of the adapter's truncation classification. It is not a daemon/Brain receipt-path truncation test, a general test of all context sizes, or a retry/recovery test. The deterministic adapter test `test_truncated_output_is_rejected` remains the automated regression counterpart.

### 21.1 Updated live failure-drill status

| Drill | Result |
|---|---|
| Provider unavailable / connection refused | **PASS** — `model_offline/llamacpp_offline`, not evidence; Section 19 |
| Restart same server and reconnect | **PASS** — subsequent Gemma Cognition request accepted; Section 20 |
| Live response truncation | **PASS** — `invalid_output/output_truncated`, null result; Section 21 |
| Terminate llama-server during generation after `n_decoded=1` | **PASS** — request `cog-316bc8f95626670a470c582a` ended `model_offline/transport_error`, was not accepted as evidence, and inflight returned empty; Section 22 |
| Restart same server after that interruption and submit a new request through the same Entity daemon | **PASS** — request `cog-b86e4cf176b1346ee1a91a15` completed and was accepted; Section 23 |
## 22. Windows live mid-generation inference interruption drill — Owner-supplied evidence (2026-11-29)

**Disposition: PASS for live mid-generation interruption terminalization and rejection of interrupted output as evidence.** This is the first verified active-inference interruption in this record.

The controlled PowerShell procedure monitored both llama.cpp `/slots` and Entity `/status`. It terminated the exact `llama-server.exe` process only after the same observation showed an active slot and a Cognition request in flight, with at least one token decoded.

### 22.1 Pre-termination evidence

| Field | Observed value |
|---|---|
| Cognition request ID | `cog-316bc8f95626670a470c582a` |
| llama.cpp slot | `id=0` |
| llama.cpp task | `id_task=23` |
| `is_processing` | `true` |
| Prompt tokens | `658` |
| Prompt tokens processed | `658` |
| Tokens decoded | `1` |
| `has_next_token` | `true` |
| Remaining generation budget | `1023` |
| Server process | `llama-server.exe`, PID `16356` |

The positive `n_decoded=1` observation distinguishes this drill from the earlier attempt that was terminated before any token had been decoded. The process command line had been checked to confirm the fixed Gemma model and port `9931`.

### 22.2 Terminal Cognition outcome

| Field | Observed value |
|---|---|
| Request ID | `cog-316bc8f95626670a470c582a` |
| Status | `model_offline` |
| Error code | `transport_error` |
| Accepted as evidence | `false` |
| Review reason | `provider outcome: model_offline` |
| Model | `Gemma-4-E2B-it-Artemis-Q3_K_M.gguf` |
| elapsed_ms | `1625` |
| Counters after terminal review | `requested=7`, `completed=7`, `reviewed=7` |
| Cognition inflight after review | empty |
| Server PID after termination | absent |

The Entity daemon remained available for status inspection. The interrupted request was terminally reviewed as a provider transport failure, not represented as successful Cognition output, and removed from the inflight registry. The server PID check returned no process after termination.

### 22.3 Verification boundary

This is a **live Windows mid-generation interruption PASS at the first decoded-token boundary**. It demonstrates that an already-active Cognition request is terminalized as non-evidence when its llama.cpp server process is force-terminated. It does not establish behavior after a long generated prefix, repeated interruption under load, or graceful server shutdown. Successful server restart and a new accepted Cognition request through the same still-running Entity daemon are separately recorded in Section 23.

## 23. Windows post-interruption server restart and same-daemon Cognition recovery — Owner-supplied evidence (2026-11-29)

**Disposition: PASS for a new Cognition request after restarting llama.cpp, with the existing Entity daemon left running.** This drill directly follows the Section 22 mid-generation process termination.

The Owner restarted the same fixed Gemma 4 llama.cpp server on `127.0.0.1:9931` and confirmed `/v1/models` returned the expected model path. The existing Entity daemon remained running on port `8765`; its Cognition state was idle before the new synthetic metadata-only probe was created. A fresh file, `phase3-post-interrupt-recovery-probe.txt`, was written under the same disposable sandbox.

| Field | Observed value |
|---|---|
| Request ID | `cog-b86e4cf176b1346ee1a91a15` |
| Model | `Gemma-4-E2B-it-Artemis-Q3_K_M.gguf` |
| Status | `completed` |
| Accepted as evidence | `true` |
| Review reason | `accepted as evidence-bounded context; not an execution instruction` |
| elapsed_ms | `21241` |
| error_code | `null` |
| Aggregate counters after recovery request | `requested=8`, `completed=8`, `reviewed=8` |
| Cognition inflight after completion | empty |

The server's `/v1/models` endpoint returned the expected Gemma model. The Entity health check returned `lifecycle=running`, and the pre-probe Cognition status was idle. After the new synthetic probe, the same Entity daemon completed and reviewed the new Cognition request successfully. This is positive evidence that the daemon/provider path recovered after the Section 22 server-process interruption without restarting Entity.

**Verification boundary:** this is a single successful post-interruption request on the same daemon and fixed model. It verifies server restart plus subsequent Cognition use, but does not establish repeated crash/restart reliability, automatic retry of the interrupted request, replay of the interrupted model output, long-duration soak behavior, or recovery under concurrent workload. The interrupted request itself remains a terminal non-evidence result; the new request is a separate recovery probe.


## 24. Final Phase 3 Owner acceptance gate — final review (2026-11-29)

**Disposition: OWNER ACCEPTED WITH RECORDED LIMITATIONS (2026-11-29).** This section maps the Phase 3 deliverables and Exit Gate in the governing Master Plan and the Phase 3 acceptance/handback requirements in the Version 2.0 handover. It distinguishes technical evidence from Owner-approved scope/acceptance decisions; it does not convert bounded tests into universal reliability guarantees.

### 24.1 Deliverable and exit-gate reconciliation

| Master Plan deliverable / exit condition | Evidence in this branch | Final evidence classification | Owner decision still needed |
|---|---|---|---|
| Cognition provider architecture map | Section 3.1 documents daemon → shared inference semaphore → EntitySupervisor → LlamaCppCognition → typed outcome → Brain review; provider inventory and authority boundary recorded | **RECORDED**; code path and contracts inspected | None for documentation completeness; review remains part of overall sign-off |
| Provider adapter, if needed | LlamaCppCognition; focused Cognition tests and live fixed-Gemma direct-adapter/daemon scenarios | **IMPLEMENTED + TEST/RUNTIME-VERIFIED within recorded scenarios** | Accept recorded verification boundaries; no claim of universal OpenAI-compatible parity |
| Model/runtime configuration record | Companion PHASE_3_RUNTIME_CONFIGURATION.md; fixed Gemma 4 Artemis + llama.cpp endpoint and shared semaphore; Ollama explicit legacy-only | **RECORDED / OWNER-DIRECTED** | Confirm the fixed-model/provider decision remains the intended Phase 3 disposition |
| Benchmark procedure and raw results | Section 3.2 procedure; 15 sequential synthetic requests; raw JSON hash and manual rubric/results in Sections 16–17 | **RUNTIME-VERIFIED / RECORDED** | Accept single-model characterization as the scoped benchmark evidence |
| Comparative benchmark report | No model/provider comparison was run; the Owner-directed fixed Gemma 4 Artemis + llama.cpp decision was preserved | **OWNER-ACCEPTED SCOPE EXCLUSION** | Owner accepted exclusion on 2026-11-29; no comparative model/provider benchmark is claimed |
| Failure/timeout contract | Companion contract plus unit/runtime regression; live offline classification, reconnect, adapter truncation, mid-generation process termination, and same-daemon post-interruption recovery in Sections 19–23 | **TEST-VERIFIED + RUNTIME-VERIFIED within stated scenarios** | Accept that this is bounded scenario evidence, not a repeated-crash/soak guarantee |
| Focused tests and regression | Windows run 46171991157: focused lifecycle 12, Cognition 42, Entity Runtime 122; full suite 440 passed; compileall passed | **TEST-VERIFIED on source commit 28061a95c0595c55e0d0029706c9c301dfc19cd2** | Accept code-test provenance described in §24.2 |
| Structured output | 15/15 JSON parses and typed adapter results; 12/15 strict raw numeric scalar typing because Pydantic coerced three string values "1.0" | **OWNER-ACCEPTED WITH RAW-TYPE CAVEAT** | Accepted by Owner on 2026-11-29; no strict raw-type remediation required for this Phase 3 disposition |
| Vietnamese Cognition quality | Manual review: task adherence 24/30 (80%); Vietnamese language 24/30 (80%); uncertainty 27/30 (90%); VN-03 scope drift and VN-05 English-only behavior recorded | **OWNER-ACCEPTED AS PASS FOR INTENDED USAGE** | Owner confirmed Vietnamese is not the interaction language used with Sylphy; retain observed sample results for transparency, but no Vietnamese-quality remediation is required for Phase 3 acceptance |
| Resource and latency | Fixed-host profile in Sections 16–17 and runtime config: median 17.010 s, p95 18.510 s, aggregate 23.898 completion tok/s, RSS peak 2.11 GiB, CPU peak 604.6%, GPU peak 96%, VRAM peak 1,725/4,096 MiB, available RAM min 19.06 GiB | **OWNER-ACCEPTED AS INITIAL HOST PROFILE** | Owner accepts this characterization without numeric SLO, model-load-time, or streaming TTFT thresholds for Phase 3 |
| Provider switching configuration-only / no Brain changes | Architecture map, daemon configuration wiring, provider-neutral Cognition boundary and tests | **CODE/TEST-VERIFIED within the implemented adapter path** | Accept recorded scope; no inference that every possible provider was tested |
| Project Owner review and acceptance | Owner explicitly accepted Phase 3 with recorded limitations in the conversation on 2026-11-29; GitHub PR review submission has not been filed and PR #3 remains unmerged | **OWNER ACCEPTANCE RECEIVED** | This records project disposition; PR merge remains separate and has not been performed |

### 24.2 Current GitHub and regression provenance

- PR: [Phase 3 PR #3](https://github.com/ThienNhan-26/Sylphy/pull/3), base main, head branch phase3/closure-evidence.
- PR #3 targets `main` and remains open/unmerged; use the live pull-request page for its current head SHA and mergeability state.
- The last full Windows source regression is run 46171991157, tested source commit 28061a95c0595c55e0d0029706c9c301dfc19cd2, with 440 passed and compileall PASS. The evidence artifact phase3-windows-evidence-46171991157 remains available; SHA-256 ca9647c8445a6c1ced583eaf6f734a9947a14e1ed6a150e1bf72aeca1c91d5b5, recorded expiry 2026-12-12.
- A direct compare from that tested source commit to the current PR head shows no source or test file changes after the passing run: only the three Phase 3 documentation files changed and the temporary branch-only workflow file was removed. The latest documentation-only head has no associated workflow run/status of its own; therefore the claim is that the code tree remains identical to the tested snapshot, not that the exact documentation head was re-run through CI.
- PR review submissions: none recorded at the time of this audit. PR remains open and unmerged.

### 24.3 Owner sign-off — received 2026-11-29

The Project Owner explicitly accepted all three decision items raised for final disposition:

1. **Structured output:** accept the Pydantic coercion of raw string `"1.0"` to float as a documented caveat; no strict raw-scalar remediation is required for this Phase 3 acceptance.
2. **Performance evidence:** accept the current host-specific latency/resource profile as the Phase 3 characterization; no numeric SLO, model-load-time, or streaming TTFT threshold is required for this acceptance.
3. **Comparative benchmark:** accept exclusion of cross-model/provider comparison because Gemma 4 Artemis + llama.cpp are fixed Owner decisions; the record continues to classify this as a scope exclusion, not a completed comparative benchmark.

The Owner separately accepted the Vietnamese benchmark category as PASS for the intended usage context, confirming that Vietnamese is not used for interaction with Sylphy. The measured scores and VN-03/VN-05 observations remain in the record for transparency, but they are not Phase 3 blockers.

**Disposition:** **PHASE 3 ACCEPTED WITH RECORDED LIMITATIONS** on 2026-11-29. The ZIP rebuild/hash and whole-tree provenance limitations remain disclosed in Sections 3 and 8; this acceptance does not assert that those provenance checks were performed. The bounded nature of live interruption/recovery evidence remains as stated in Sections 22–23.

PR #3 remains open and unmerged. No merge action has been taken. This Owner acceptance record does not itself authorize Phase 4; no Phase 4 work is included here.
