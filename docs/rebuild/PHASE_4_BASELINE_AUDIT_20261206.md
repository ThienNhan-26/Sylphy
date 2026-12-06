# Phase 4 — Baseline Audit (Gate A)

**Date:** 2026-12-06  
**Repository:** `ThienNhan-26/Sylphy`  
**Base:** `main` at `838fcc56d0565d83bcbbd5d054343ad3270d0485`  
**Audit branch:** `phase4/memory-conversation-closure`  
**Mode:** Source inspection only. No application code changed.  
**Evidence boundary:** GitHub source and document inspection. No local checkout of this exact commit was available in this execution environment; no pytest, compileall, or Windows runtime command is claimed as executed.

## 1. Governing Phase 4 scope

The v3.0 master plan defines Phase 4 as **Memory and conversation closure**:

- restore/audit `sylphy_entity.memory`;
- verify capture, candidate approval, confirmed retrieval, provenance, correction, versioning and deletion;
- verify context budgets and untrusted-data boundaries.

Its exit gate is: only confirmed memory may be stated as fact; every memory answer is traceable; corrections and deletion are auditable; memory never bypasses policy.

The approved Phase 4 execution roadmap expands this into sequential audit, memory lifecycle, conversation-turn reliability, memory/context integration, candidate workflow, failure injection, and Windows acceptance. The v3.0 master-plan scope remains authoritative; no vector retrieval, new daemon/event loop, autonomous initiative, sensor expansion, or provider replacement is authorized.

## 2. Source integrity

### 2.1 Memory package

**CODE-VERIFIED against current `main`:** all four files missing from the historical S0 ZIP are present in GitHub `main`:

- `src/sylphy_entity/memory/__init__.py`
- `src/sylphy_entity/memory/repository.py`
- `src/sylphy_entity/memory/recall.py`
- `src/sylphy_entity/memory/legacy_import.py`

The handover's missing-package warning describes the supplied ZIP snapshot, not the current GitHub `main`. The current main source also has the expected imports from `runtime/supervisor.py` and `interaction/conversation_runtime.py`.

**Conclusion:** the historical archive defect is not present in the inspected current GitHub branch. This is source inspection, not a local import/compile execution.

### 2.2 Current source references

| File | Git blob SHA | Finding |
|---|---|---|
| `contracts/memory.py` | `389109216c0479f883d9a861dc3b13a8d1892566` | Typed records, candidates, origins, statuses, revisions |
| `memory/__init__.py` | `1fae3303d73cf7e1b3fde7ac852a93afd1dba4b3` | Exports repository, capture, recall and legacy import |
| `memory/repository.py` | `e7467a2f321c564bb7a01c9f41cb2339484c202e` | SQLite records/candidates/revisions and gated promotion |
| `memory/recall.py` | `bad2d606796e436b9681e203fede031554dfef04` | Bounded lexical retrieval, provenance and untrusted context |
| `memory/legacy_import.py` | `a50dc36cd73aa47df8e404068ba0ce1f56c2826a` | Read-only legacy preview and staged candidate import |
| `interaction/conversation_runtime.py` | `4b06837668155a5dd2a8c9e5f0465e380510d493` | Turn generation, retrieval injection, event-journal recovery |
| `interaction/generator.py` | `5bbe03a86ddc11e5d1e3d669d523275e28eadf37` | Local Ollama/llama.cpp chat adapters |
| `runtime/supervisor.py` | `5696475afcda3c0deb3cb7b26e3fe2b256f53899` | Entity-owned wiring and daemon lifecycle |
| `persistence/database.py` | `<see main source>` | `_SCHEMA_VERSION = 5` |

## 3. Memory architecture findings

**CODE-VERIFIED:**

- `MemoryRecord` requires a declared origin and source references.
- `MemoryCandidate` is a separate pending/confirmed/rejected lifecycle.
- `MemoryCaptureService.capture()` persists pending candidates only.
- Cognition candidates require both Brain-review and user-confirmation references.
- External imports require verification and user-confirmation references.
- Candidate promotion and active-memory insertion occur in one database transaction.
- Recall scans active records only; lexical ranking is bounded by result count, scan window and rendered context size.
- Returned context retains memory ID, origin and source references and is explicitly labelled untrusted.
- Correction, archive and restore preserve immutable revisions with change references.
- Legacy preview uses SQLite read-only mode and staging produces pending candidates only.

**Migration source inspection:** `EntityDatabase` declares schema version 5. The visible migration chain creates the initial memory table at v3, candidates at v4 and revisions at v5. The code is additive in the inspected migration blocks. No migration was executed against a database in this audit.

**Not yet verified:** migration from each supported historical database on a copy of a real user DB; transactional crash behavior; Windows execution; deletion policy beyond archive/revision retention.

## 4. Conversation architecture findings

**CODE-VERIFIED:**

- `ConversationMessage` is bounded and maps to one `conversation.message.received` EntityEvent.
- `ConversationRuntime` journals `response.started`, `response.completed`, `response.failed` and `response.interrupted` events.
- Session history is held in process memory and reconstructed from the EventStore during `recover_interrupted()`.
- History sent to the generator is bounded to the latest 10 turns; the in-memory session history is trimmed to 20 entries.
- Memory recall is invoked using the current user message as the query, with a result limit of 4 and a 3,000-character context budget.
- Recalled memory is placed in a separate untrusted reference section of the system context.
- The generator is a separate local chat adapter; it is not the Phase 3 structured Cognition provider.
- The World projection records event IDs and does not copy conversation text into World facts.

### 4.1 Defect candidate — history mutation before durable completion

In `ConversationRuntime._respond()`, the in-memory session history is extended with the user message and generated assistant reply **before** publishing `conversation.response.completed`. If completion-event publication fails, the exception path attempts to publish a failed event, but the already-mutated in-memory history is not rolled back.

Potential consequence: a response that was not durably marked completed may still enter the next prompt in the current process. This violates the roadmap's distinction between generated, persisted and completed turns.

**Status:** CODE-VERIFIED ordering; failure consequence is ENGINEERING-INFERENCE until a deterministic regression test demonstrates it.  
**Required test:** make the completion-event publisher fail after generation; assert the failed response is absent from session history and the next generation context.  
**Candidate fix:** update session history only after completion-event persistence succeeds, or rebuild the projection from the durable journal after failure. Do not patch before baseline test execution.

### 4.2 Other conversation verification gaps

- The existing runtime tests cover normal generation, restart reconstruction/interruption, duplicate sequential submission and voice task shutdown. They do not, in the inspected test file, demonstrate concurrent duplicate-submit races or completion-event write failure.
- `response.started` publication occurs before the generation try/except block. Failure at that boundary needs a test and explicit outcome handling.
- The runtime's failure event stores a bounded exception message. Review that diagnostics cannot include private message/context content or secrets.
- The event-replay recovery path reads a bounded 100,000-event window. Validate behavior when the journal exceeds that bound and when an old pending user event has no terminal event.

These are verification targets, not accepted defects until tests establish the behavior.

## 5. Cognition-to-memory handoff

**CODE-VERIFIED:** candidate capture and the gated confirmation API exist in `memory/repository.py`.

**Not established by the inspected call graph:** an automatic post-turn Cognition analysis path that creates memory candidates from completed Conversation turns. The current conversation runtime calls the chat generator and Memory recall; no call to `MemoryCaptureService` is visible in the inspected runtime path.

This may be an intentional deferred workflow. Verify the owner-facing review path (CLI/API/UI) and exact scope before adding automatic candidate extraction. The model must never directly promote a candidate.

## 6. Test evidence and CI

The current repository contains focused Windows acceptance scripts for Memory 2B, 2C, 2D and Conversation 3A/3B. The 2A report references the earlier `verify_entity_stage7_memory_windows.ps1` script.

Historical reports record:
- Memory 2A Windows acceptance: 33 Memory/Persistence tests passed.
- Memory 2B, 2C, 2D: Windows acceptance was marked pending in their respective reports.
- Conversation 3A and 3B: Windows acceptance was marked pending in their reports.

These are historical document claims, not current-main test results.

For commit `838fcc56d0565d83bcbbd5d054343ad3270d0485`:
- GitHub Actions push workflow runs returned an empty list.
- Combined commit statuses returned an empty list.

**No current CI result is available from those endpoints.** No tests were run by this audit. Windows acceptance remains BLOCKED pending execution on the target Windows environment.

## 7. Gate A result

| Requirement | Result | Evidence |
|---|---|---|
| Current baseline commit identified | PASS | GitHub latest commit |
| Memory package present on current main | PASS | Current source files fetched |
| Legacy package isolation | PARTIAL | Memory imports inspected; full AST dependency scan not executed |
| Schema version/migration path identified | PASS | Database migration source |
| Conversation runtime call path inspected | PARTIAL | Runtime, generator, supervisor and tests inspected |
| Test collection/compile on exact main | BLOCKED | No exact local checkout/runtime in this execution environment |
| Windows Memory/Conversation acceptance | BLOCKED | Requires target Windows execution |
| CI status for baseline commit | UNVERIFIED | No workflow runs/status entries returned |

**Gate A: PARTIAL / BLOCKED.** Source-level architecture is sufficiently mapped to identify targeted verification work. Feature implementation must not begin until the exact `main` source is tested locally and on Windows, or the owner provides the resulting logs.

## 8. Next smallest work package

1. Obtain a clean checkout of commit `838fcc56d0565d83bcbbd5d054343ad3270d0485` on Windows.
2. Install the repository's declared dev/world/cognition extras using the existing project procedure.
3. Run compileall and focused suites:
   - `tests/entity_memory`
   - `tests/entity_persistence`
   - `tests/entity_conversation`
   - `tests/entity_runtime` (focused supervisor/conversation cases)
4. Run all existing Windows acceptance scripts for Memory 2A–2D and Conversation 3A–3B.
5. Add the deterministic completion-event failure test before changing runtime code.
6. Record exact commands, environment, counts and logs. Only then close Gate A and proceed to verified defects.

**No code changes were made in this audit.**
