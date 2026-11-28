# SYLPHY Phase 3 — Failure and Timeout Contract

**Date:** 2026-11-29  
**Evidence basis:** Phase 3 source, focused tests, deterministic lifecycle tests, and Windows Python 3.13.17 regression run `46171991157` (tested source commit `28061a95c0595c55e0d0029706c9c301dfc19cd2`).

## 1. Governing rules

- Provider failure must not be represented as successful cognition.
- Structured model output is parsed and validated against the typed Cognition contract.
- Evidence references must be drawn from the request's supplied source references.
- Cognition output is evidence/proposal material only; it does not grant permissions or execute actions.
- Cancellation and shutdown must preserve durable state and must not falsely mark an unclean shutdown as clean.
- Retry, where present, must remain bounded and must not create duplicate side effects.

## 2. Failure categories and verification evidence

| Failure category | Contract / observed behavior | Test evidence | Verification boundary |
|---|---|---|---|
| Provider unavailable / connection refused | `MODEL_OFFLINE`; transport failure is not success | `test_offline_server_is_model_offline` and HTTP error-class tests; Windows live drill on 2026-11-29 returned `model_offline/llamacpp_offline`, `accepted_as_evidence=false`, 2,046 ms, with no Cognition task inflight afterward | Adapter transport and live offline-classification PASS; not itself an active-inference interruption test |
| Connect/request timeout | Distinct timeout outcome and error code | `test_timeout_is_reported_without_raising`; bounded request timeout is enforced | Adapter transport test; no timed live hardware stress test |
| Explicit cancellation during provider request | `CANCELLED`; transport task is cancelled and no model result is fabricated | `test_cancel_event_cancels_transport_and_reports_cancelled` | Adapter cancellation test |
| Supervisor task cancellation | Terminal `CANCELLED` result is journaled; lease cleanup is attempted; Brain receipt is reviewed | `test_cancellation_creates_terminal_cancelled_result_and_receipt`, `test_inflight_registry_is_empty_after_cancelled_task` | Windows lifecycle tests passed |
| Malformed JSON / empty content / invalid response envelope | `INVALID_OUTPUT`; no accepted result | `test_malformed_json_is_invalid_output`, `test_empty_content_is_rejected`, `test_missing_choices_is_rejected` | Adapter response tests |
| Schema mismatch / unknown evidence reference | `INVALID_OUTPUT`; Pydantic and provenance gates reject payload | `test_schema_mismatch_is_rejected`, `test_unknown_evidence_reference_is_rejected`, `test_non_empty_summary_without_provenance_is_rejected` | Adapter response tests |
| Output truncation | `finish_reason=length` maps to `INVALID_OUTPUT/output_truncated` | `test_truncated_output_is_rejected`; Windows live fixed-Gemma probe with `max_output_tokens=32` returned `invalid_output/output_truncated`, 128 output bytes, 7,343 ms, and `result=null` | **Adapter unit and live-server truncation PASS**; not a daemon/Brain-path truncation test |
| Model server restart / inference process interruption | Pending requests must not be misreported as successful; interruption must produce a terminal non-evidence outcome and release inflight state | Live Windows drill terminated the exact llama-server process after `/slots` showed `is_processing=true` and `n_decoded=1`; Cognition request `cog-316bc8f95626670a470c582a` ended `model_offline/transport_error`, `accepted_as_evidence=false`, with inflight empty. Offline classification, a separate reconnect test, and live truncation are also recorded in closure Sections 19–22. | **Live mid-generation interruption and post-interruption same-daemon restart/recovery PASS**; one new request completed after restarting llama.cpp (closure Section 23) |
| Resource unavailable | `FAILED/cognition_resource_busy`; provider is not invoked while lease is owned | `test_t6_resource_busy_is_classified_without_provider_invocation` | Windows Entity Runtime test passed |
| Unexpected provider exception | `FAILED/runtime_cognition_failure`; failure is logged and reviewed as non-evidence | `test_t5_unexpected_provider_exception_is_classified_runtime_cognition_failure` | Windows Entity Runtime test passed |
| Resource lease release failure | `FAILED/cognition_resource_release_failed`; a provider completion is not represented as accepted completion | `test_resource_release_failure_publishes_failed_terminal_result` | Windows lifecycle test passed |
| Startup failure / cleanup failure | Close Conversation Runtime and attempt Cognition cleanup; secondary cleanup exceptions must not mask startup error | Both tests in `test_startup_failure_cleanup.py` | Windows focused suite passed |
| Cognition provider close failure | Log failure, withhold clean-shutdown marker, transition to `ERROR`, finish terminal cleanup | `test_normal_shutdown_cognition_close_failure_is_observable_and_marks_unclean` | Windows focused suite passed |
| Repeated Cognition close | `LlamaCppCognition.close()` is idempotent | `test_close_is_idempotent` | Adapter test passed |

## 3. Cancellation and journal recovery

The deterministic cancellation-edge tests exercise two distinct windows:

- **C1 — cancellation before coroutine starts:** the request event is durable, no provider call occurs, and no immediate terminal result/receipt exists. On the next Supervisor start, recovery classifies the stale request as `stale_source_after_restart`, writes one receipt, and does not re-invoke the provider.
- **C3 — cancellation during result publication:** the result is already durable, while the immediate receipt is absent. Replay creates exactly one receipt; a subsequent restart restores that receipt without re-invoking the provider.

Both C1 and C3 are covered by `tests/entity_runtime/test_cancellation_edges.py` and were included in the passing Windows Entity Runtime suite.

## 4. Shutdown behavior

The Cognition close-failure test verifies:
- provider close failure is logged and not silently treated as success;
- clean-shutdown marking is withheld;
- lifecycle becomes `ERROR`;
- shutdown completion is signaled;
- instance lock and runtime token are released;
- database connection is closed;
- repeated Supervisor shutdown is a no-op.

The daemon also invokes Cognition close after Supervisor shutdown. `LlamaCppCognition.close()` is idempotent. If its underlying client close fails after `_closed` is set, a subsequent close does not retry; the system records an unclean shutdown rather than claiming successful cleanup.

## 5. Windows verification

Verified on `windows-latest`, Python `3.13.17`, pytest `9.2.0`:

- focused lifecycle/startup/shutdown cleanup: **12 passed**;
- `tests/entity_cognition`: **42 passed**;
- `tests/entity_runtime`: **122 passed**;
- full `pytest -q`: **440 passed**;
- `python -m compileall -q src/sylphy_entity tests`: **PASS**.

GitHub Actions run: https://github.com/ThienNhan-26/Sylphy/actions/runs/46171991157

The run used mocked HTTP transports for adapter unit tests and deterministic fake providers for Supervisor tests. It verifies the contract paths in code; it is not a live llama.cpp outage/restart/truncation drill.

## 6. Verification boundary and remaining live cases

This contract is implemented and its focused automated cases passed. The following remain outside the demonstrated Windows regression run:

1. A live mid-generation interruption is verified: llama-server was terminated after one token had been decoded; the in-flight Cognition request ended `model_offline/transport_error`, was rejected as evidence, and inflight returned empty (closure Section 22). The same Entity daemon then completed and reviewed a new fixed-Gemma request after llama.cpp restarted (closure Section 23). This is one successful recovery probe, not a repeated-restart or automatic-retry guarantee. Earlier completed requests are not interruption evidence.
2. Live response truncation is verified at the adapter boundary: fixed-Gemma request with `max_output_tokens=32` returned `INVALID_OUTPUT/output_truncated`, with no typed result; see closure Section 21.
3. Live offline classification and reconnect after restarting the same llama.cpp server both passed; see closure Sections 19–20. This reconnect is separate from the later mid-generation termination in Section 22.
4. Vietnamese quality remains mixed; live characterization and daemon E2E evidence are recorded in the closure record.

These are live acceptance gaps, not reasons to claim the unit-tested failure mapping failed. No new retry mechanism, fallback provider, or recovery machinery is added by this contract.
