# Wax — Code Review

**Scope:** Full repository (`/home/user/Wax`, branch `claude/superpowers-enabled-HkADG`, HEAD `62213b8`)
**Size:** 217 source files (~49.5k LOC) + 167 test files (~41.5k LOC) across 12 Swift targets
**Reviewer:** Automated multi-agent review (`claude-opus-4-7[1m]`)
**Date:** 2026-05-22

---

## 1. Executive Summary

Wax is a **well-architected Swift package** delivering an on-device, single-file memory engine for AI agents. It combines a custom frame-based container with WAL + dual headers, SQLite FTS5 text search, a Metal-accelerated HNSW vector index, structured EAV memory, and an MCP server surface. The codebase is mature — clear actor-based isolation, comprehensive crash-injection testing for the core, and an active "F-tier" remediation effort visible in recent commits.

**Overall rating:** Good / production-trending, with a handful of **critical** correctness and security issues that need immediate attention before broad deployment.

### Top issues to fix first

| # | Area | Severity | Issue |
|---|------|----------|-------|
| 1 | Concurrency | CRITICAL | `AsyncReadWriteLock.readLock()` does not increment `readers` after the awaited continuation resumes (`Sources/WaxCore/Concurrency/ReadWriteLock.swift:87-95`). Readers race with writers under contention. |
| 2 | Lifecycle | CRITICAL | `WaxSession.deinit` releases the writer lease via fire-and-forget `Task { … }` (`Sources/Wax/WaxSession.swift:118-122`). On process exit the lease can be permanently orphaned. |
| 3 | Security | CRITICAL | `LicenseValidator` validates only the *format* of license keys; there is no signature, no backend verification, and the trial state lives in `UserDefaults` (`Sources/WaxMCPServer/LicenseValidator.swift:52-86`). License enforcement is effectively cosmetic. |
| 4 | Reliability | HIGH | `WALRingWriter.append()` recovery sets `isFaulted = true` *before* the restore write, and silences any failure with `try?` (`Sources/WaxCore/WAL/WALRingWriter.swift:499-507`). A transient I/O blip can leave the writer permanently faulted. |
| 5 | Correctness | HIGH | `EmbeddingMemoizer` LRU mutations operate on a *copy* of the entry struct, so the dictionary's linked-list pointers go stale (`Sources/Wax/Embeddings/EmbeddingMemoizer.swift:30-60`). Eviction breaks under load. |
| 6 | Security | HIGH | HTTP session IDs are `UUID().uuidString` (`Sources/WaxMCPServer/HTTPApp.swift:189-190`). Use a CSPRNG-derived token for any non-loopback bind. |
| 7 | DoS | HIGH | `DaemonCommand` reads stdin into an unbounded `Data` buffer (`Sources/WaxCLI/DaemonCommand.swift:78-116`). A slow-send client can OOM the daemon. |

---

## 2. Architecture Overview

```
┌────────────────────────────────────────────────────────────────────────┐
│                                                                        │
│   Public API:   Memory (actor)  ─┬─►  WaxSession (actor)               │
│                                  │                                     │
│                                  └─►  Wax (actor, WaxCore)             │
│                                       │                                │
│  Search:   UnifiedSearch  ←──────────┤  FrameStore                     │
│            ├─ TextSearch (FTS5)      │                                 │
│            ├─ VectorSearch (HNSW/Metal)                                │
│            └─ StructuredMemory (EAV) │                                 │
│                                      │                                 │
│  Storage:  ┌──── Dual Header (A/B) ──┴── WAL Ring ── Frames ── TOC ──┐ │
│            │  Generation • Checksums • LZ4 • Crash-injection probes  │ │
│            └──────────────────────────────────────────────────────────┘│
│                                                                        │
│  Orchestration:   MemoryOrchestrator (2k LOC) – ingest, recall, RAG    │
│                   Broker (AgentBrokerService) – MCP/CLI facade         │
│                   PhotoRAG / VideoRAG – multimodal pipelines           │
│                                                                        │
│  Surfaces:  wax-cli   wax-mcp (stdio + HTTP)   WaxRepo (TUI, macOS)    │
│                                                                        │
└────────────────────────────────────────────────────────────────────────┘
```

### Module boundaries

| Target | Role |
|--------|------|
| `WaxCore` | File format, WAL, BinaryCodec, IO/locks, compression, checksum, async R/W lock |
| `WaxBertTokenizer` | BERT vocab + tokenizer for the embedding pipelines |
| `WaxTextSearch` | GRDB/SQLite FTS5 wrapper |
| `WaxVectorSearch` | HNSW (via `MetalANNS`) + serialization |
| `WaxVectorSearchMiniLM` / `WaxVectorSearchArctic` | CoreML model bundles + provider |
| `Wax` (umbrella) | `Memory`, `WaxSession`, orchestrator, broker, ingest, RAG, PhotoRAG, VideoRAG |
| `wax-cli` | ArgumentParser CLI + daemon |
| `wax-mcp` | MCP server (stdio + HTTP transports) |
| `WaxCrashHarness` | Crash-injection driver used in tests |
| `WaxRepo` | Semantic git-history TUI (macOS only) |

Public products are scoped through Swift **package traits** (`MiniLMEmbeddings`, `ArcticEmbeddings`, `MCPServer`, `WaxRepo`) — clean way to gate optional heavy resources.

---

## 3. Strengths

1. **Durability engineering is genuinely strong.** Dual headers + WAL with explicit generation tracking, replay snapshots to skip full WAL scans, fault-injection checkpoints driven by env vars, recent F-tier remediation commits (validate payload checksums, rollback actor state on failed commit, fsync after repair truncation). Crash recovery is treated as a first-class concern.
2. **Strict-concurrency throughout.** Every target enables `enableExperimentalFeature("StrictConcurrency")` and the public API is largely `Sendable`-clean and actor-isolated. Modern Swift idioms (`async let`, `Task`, structured concurrency) are used correctly in most places.
3. **Hybrid retrieval is thoughtfully designed.** RRF rank fusion with deterministic tie-breaking, adaptive fusion weights per query class (exploratory / temporal / structured / hybrid), and a memory-semantics layer that adjusts ranking by memory type, durability, recency, scope, and access frequency.
4. **Pragmatic distribution surface.** Single-file container, optional traits for heavy CoreML models, a trait-gated MCP server, an npm launcher for `npx`-style install, locales, DocC catalogs per module, multi-locale README.
5. **Linux portability is taken seriously.** A dedicated `WaxCoreCompressionC` shim wraps system `lz4`/`zlib`, a `waxcore-linux.yml` CI lane builds and tests `WaxCore` on Ubuntu, and `Package.swift` explicitly excludes platform-specific tests on Linux.
6. **Schema discipline at the MCP boundary.** Every tool has an explicit JSON schema with bounded ints, enum strings, and unknown-tool rejection — much safer than the typical "stringly-typed" MCP server.

---

## 4. Findings — `WaxCore` (file format, WAL, concurrency)

### Critical

**C1. AsyncReadWriteLock — reader count corrupted across continuation resume**
`Sources/WaxCore/Concurrency/ReadWriteLock.swift:87-95`
A waiting reader awaits a continuation; when the writer's `writeUnlock()` resumes it, the resumed reader returns from `await` without ever doing `readers += 1`. Subsequent unlocks/lock-grants reason on stale state. Under contention this allows a writer to acquire while one or more readers are still "live."
*Fix:* increment `readers` either before resuming the continuation (so it's effectively transferred from `writeUnlock`) or immediately after the `await` in `readLock`. Add a test that interleaves N concurrent readers and a writer mid-flight.

**C2. WALRingWriter — fault-restore can wedge the writer permanently**
`Sources/WaxCore/WAL/WALRingWriter.swift:499-507`
On `append()` failure, `faultAndRestore()` is invoked. It sets `isFaulted = true` *before* attempting the restore write, and that restore write is swallowed with `try?`. If the restore succeeds the flag is never cleared; if it fails nobody knows. Either way the next `append()` immediately throws and there is no API to clear the flag.
*Fix:* only set `isFaulted` if restore actually fails; surface the restore error; expose a `reset()` path tied to a fresh open or repair.

### High

**H1. Close-path errors masked during create**
`Sources/WaxCore/Wax.swift:486-491`
If `truncate()` fails after `FDFile.open()` succeeded, the lock release uses `try?` and the truncate error is rethrown. A failed lock release leaves the lock file inconsistent and goes unnoticed.

**H2. Silent decode failures in pending WAL replay**
`Sources/WaxCore/Wax.swift:1393-1398`
`pendingFrameMeta()` calls `frameMetasIncludingPendingUnlocked()`, which skips frames whose `PutFrame` payload fails to decode. Callers see a shorter list with no signal that data was lost.
*Fix:* surface a "partial" sentinel or throw; log at error level.

### Medium / Low

- `FileLock` deinit `close(fd)` ignores result after a failed unlock; combined errors are invisible (`Sources/WaxCore/IO/FileLock.swift:28-35`). Medium.
- `pthread_rwlock_*` calls crash via `fatalError` in the sync RW lock; OK in hot paths, but consider degrading to precondition with diagnostics (`Sources/WaxCore/Concurrency/ReadWriteLock.swift:37,53`). Low.
- `WAL appendBatch` padding-record checksum implicitly relies on `WALRecord.padding()` factory behavior; assert post-condition (`Sources/WaxCore/WAL/WALRingWriter.swift:252`). Medium.
- `FooterScanner` scan window has no documented bound; document the limit so callers understand recovery boundaries. Low.
- `walAutoCommitCount &+=` mixes wrapping and non-wrapping arithmetic; document the invariant or unify (`Sources/WaxCore/Wax.swift:322`). Low.

### Test gaps (WaxCore)

- Concurrent reader/writer interleaving with the bug above.
- `appendBatch` wrapping exactly at ring boundary with sentinels.
- Pending embeddings present + stale vec index detected at open (validation at `Wax.swift:1693-1699` exists but isn't exercised).
- Fault-injection inside `appendBatch` (mid-batch write failure → rollback assertion).
- Writer-lease timeout under contention (no fairness test).

---

## 5. Findings — `Wax` umbrella + search / RAG

### Critical

**C3. `WaxSession.deinit` leaks the writer lease**
`Sources/Wax/WaxSession.swift:118-122`
`deinit` launches `Task { await wax.releaseWriterLease(leaseId) }`. The task may never complete if the process exits or the runtime tears down before scheduling. The README and many examples encourage relying on `try await memory.close()`, but the failure mode of forgotten `close()` is silent lease leakage that blocks future writers.
*Fix options:* document very loudly that `close()` is mandatory; promote `Memory`/`WaxSession` to a `AsyncSequence`-style scoped API (`Memory.with { … }`); add a process-exit hook that performs synchronous lease release on file lock.

**C4. `@unchecked Sendable` types without visible synchronization**
- `Sources/Wax/RAG/NativeBpeTokenizer.swift:3` — `LockedCache` is `@unchecked Sendable` and the comment promises "safe for concurrent reads" but the visible mutation paths do not appear to lock.
- `Sources/Wax/Orchestrator/MemoryOrchestrator.swift:1718` — `DebugCounterState` is `@unchecked Sendable` with no atomic primitive.
Audit each `@unchecked Sendable` in the package and convert to `actor`, `OSAllocatedUnfairLock`, or `ManagedAtomic` as appropriate.

### High

**H3. `EmbeddingMemoizer` LRU pointers go stale**
`Sources/Wax/Embeddings/EmbeddingMemoizer.swift:30-60`
LRU mutations like `moveToFront(&entry)` operate on a local copy of the struct (Swift dictionaries return *values*). The mutated entry is not re-assigned to `entries[key]`. LRU eviction therefore eventually trips over stale prev/next links.
*Fix:* re-store the entry after mutation, or store entries by reference (a class wrapper) — the latter is simpler.

**H4. Hybrid-search `RRF k` constant is unbounded and hidden**
`Sources/Wax/UnifiedSearch/HybridSearch.swift:11-22`
`k = 60` is fine for small top-K but caller-opaque. Expose through `AdaptiveFusionConfig`.

**H5. Vector-search and embedding policy errors are sometimes swallowed**
`MemoryOrchestrator.recall` and `UnifiedSearch.search` (primary/match fallback at `UnifiedSearch.swift:139-143`) catch broad `Error` and substitute text-only results. A user requesting `policy = .always` may receive degraded results without any signal.
*Fix:* return the underlying error in `SearchResponse.diagnostics`; respect `.always` strictly.

**H6. PhotoRAG / VideoRAG orchestrators expose no `close()`**
Vision OCR providers, embedders, and asset-iterators have no explicit teardown analogue to `Memory.close()`. Long-running hosts will hold CoreML model memory and asset cursors indefinitely.

### Medium

- `Memory.save()` does not validate metadata keys; user metadata can collide with reserved `wax.*` keys (`Sources/Wax/Memory.swift:150`).
- `WaxSession.mergeOptions` overwrites embedding identity on every `put`; mixed dimensions silently corrupt the index (`Sources/Wax/WaxSession.swift:543-562`).
- `SearchRequest` does not cap `topK`; very large values cascade into huge candidate retrieval.
- `RAGContext.sources` returns `[.unknown]` instead of `[]` when empty — surprising behavior (`Sources/Wax/RAG/RAGContext.swift:83-86`).
- `BuiltInEmbeddings.make` discards the underlying provider error and returns `.unavailable` — debugging transient failures becomes guesswork (`Sources/Wax/BuiltInEmbeddings.swift:96-105`).

### Low

- `MemorySemantics` ranking adjustments (+0.45 for decisions, +0.50 for preferences, etc.) are magic numbers in code with no doc justification (`Sources/Wax/MemorySemantics.swift:236-324`).
- Multimodal embedding provider's `normalize: Bool` semantics are ambiguous; document who normalizes (`Sources/Wax/MultimodalEmbeddingProvider.swift:14`).

### Test gaps

- RRF tie-breaking determinism with synthetic inputs.
- `MemorySemantics` adjustments end-to-end.
- Hybrid mode degradation when vector search times out (claimed behavior in README — confirm test exists).
- PhotoRAG / VideoRAG `close()` (once added).
- `MemoryOrchestrator` re-entrancy / cancellation paths under load.

---

## 6. Findings — MCP server, CLI, distribution

### Critical

**C5. `LicenseValidator` is bypassable**
`Sources/WaxMCPServer/LicenseValidator.swift:52-86, 121-145`
`isValidFormat()` only matches the regex `[A-Z0-9]{4}-…`. `pingActivation()` is an async no-op. Trial state lives in `UserDefaults` so resetting prefs renews the trial; license keys are stored unencrypted in Keychain. Combined with `WAX_MCP_FEATURE_LICENSE=1` being opt-in (`main.swift:233-235`), the licensing system is decorative.
*Fix:* if licensing must hold, ship signed keys (EdDSA-signed JWT-like payload), validate signature locally with a public key bundled in the binary, and require enforcement by default.

### High

**H7. Argument forwarding in npm launcher**
`Resources/npm/waxmcp/bin/waxmcp.js:65,117`
Uses `spawnSync(command, args, { stdio: "inherit" })` with `process.env` inherited. If `$WAX_MCP_BIN` / `$WAX_CLI_BIN` are attacker-controlled the launcher will happily exec arbitrary binaries.
*Fix:* require the binary path to live under the npm package's own `node_modules` install; ignore the env override unless an explicit `--allow-bin-override` flag is passed.

**H8. HTTP session IDs use plain `UUID()`**
`Sources/WaxMCPServer/HTTPApp.swift:189-190`
Swift's `UUID()` is not guaranteed cryptographically random on all platforms. For any non-loopback bind this is exploitable.
*Fix:* generate session IDs from `SystemRandomNumberGenerator` (CSPRNG) or `Crypto.SymmetricKey(size: .bits128).withUnsafeBytes(...).base64URL`.

**H9. Daemon stdin buffer is unbounded**
`Sources/WaxCLI/DaemonCommand.swift:78-116`
Reads into `Data` with no max-frame size or line-length guard. A slowloris-style client exhausts memory.
*Fix:* enforce a per-line cap (e.g., 1 MiB) and total accumulation cap; close the connection on overflow.

**H10. `memory_id` has no format validation in `memory_get`**
`Sources/WaxMCPServer/ToolSchemas.swift:298-306`
Any string is accepted upstream; rejection happens deep in the broker.

### Medium

- HTTP session timeout fixed at 1 h; no max session count and no max payload across the lifetime of a session (`HTTPApp.swift:24`). Combined with H9, this is a soft DoS surface.
- License key path is opt-in via env var (`main.swift:233-235`), inverting the secure default.
- Implicit fallback from `--http-auth-token` to `WAX_MCP_HTTP_AUTH_TOKEN` with no startup log line — an operator can mis-configure and not realize the bearer is coming from a different place.
- No CORS headers in HTTP responses (`HTTPApp.swift`) — fine if the server is loopback-only, surprising otherwise.
- `Resources/scripts/release-waxmcp.sh:20` calls `sync-waxmcp-version.sh` without existence check.

### Low

- `GracefulStdioTransport` uses a 250 ms post-EOF grace window — best-effort, may drop in-flight responses (`Sources/WaxMCPServer/GracefulStdioTransport.swift:28,37`).
- `CLI.StoreSession.resolveURL` expands `~` and calls `standardizedFileURL` but does not constrain path traversal explicitly (`Sources/WaxCLI/StoreSession.swift:65-71`). Mitigated by CLI being user-facing.
- `quality-gates.yml` shells into `production_readiness_gates.sh` without explicit `set -euo pipefail` at the workflow level — rely on the script alone.

### Distribution concerns

1. **macOS-only npm package.** `package.json` restricts to `darwin` × `arm64|x64`. Linux users hitting the README's `npx -y waxmcp@latest mcp install --scope user` get a hard install failure. Either document loudly or ship Linux binaries.
2. **No build provenance / no SLSA attestation.** Pre-built binaries are checked in or attached as release artifacts; SHA256s are listed but not verified at install time.
3. **macOS code signing.** Not visible in `release-waxmcp.yml`. Unsigned `wax-mcp` will trip Gatekeeper.
4. **Submodule pin.** `Resources/npm/waxmcp/homebrew-wax` is a submodule with no commit pin shown here; verify it tracks a specific revision.

---

## 7. Findings — tests, documentation, repo hygiene

### Tests

- **Style:** swift-testing 0.12.0 (`@Test`, `#expect`) used exclusively — no XCTest residue.
- **Volume:** ~1,250 test functions across 167 files in 6 targets.
- **Targets** (`Tests/`):
  - `WaxCoreTests` — file-format, WAL, BinaryCodec, lock primitives. Notably `CrashRecoveryTests.swift`, `ProductionReadinessRecoveryTests.swift`, `CrashSafetyHarnessTests.swift` explicitly cover dual-header fallback (corrupt A → recover from B), WAL replay after partial writes, supersede rollback on commit failure. Recent F-tier regression tests (failed-commit rollback, wal-decode resilience, fsync-after-repair, validate-payload-checksums) live here.
  - `WaxIntegrationTests` — heaviest target; RAG, MiniLM, PhotoRAG, VideoRAG, surrogate index, FastRAG, plus benchmark harnesses (`*Benchmarks.swift`).
  - `WaxArcticTests` — Arctic-Embed provider variant.
  - `WaxMCPServerTests`, `WaxCLITests`, `WaxTests` — public-surface and docs-parity tests (the `*DocsTests.swift` files enforce DocC symbol parity).
- **Fixtures:** `Tests/WaxCoreTests/Fixtures/migration-n-{1,2}.wax.gz` (forward-migration), `Tests/WaxIntegrationTests/Fixtures/{pdf_fixture_*.pdf, minilm_baseline_embeddings.json, long_memory_fixture*.json}`. Small, well-targeted set.

**Concerns:**
- **Linux excludes** in `Package.swift:7-49` skip ~40 integration files. Apple-framework files (PhotoKit, CoreML, Metal) must be excluded, but `RAGConfigClampingTests`, `BertTokenizerReuseTests`, `MemoryOrchestratorTests`, `UnifiedSearchTests`, `RAGBenchmarks` are excluded on Linux even though most of that logic is platform-agnostic. The Linux CI lane (`waxcore-linux.yml`) only runs `WaxCoreTests`, leaving the orchestrator/search/unified-search lanes platform-untested on Ubuntu. Consider feature-gating the Apple-only setup and re-enabling the portable orchestrator tests on Linux with mocked embedders.
- Benchmark files live alongside tests (`*Benchmark*.swift`). Consider moving to a separate target so `swift test` doesn't run them in interactive workflows; conditional `@Test(.disabled(...))` markers don't document re-enable criteria.
- No visible **fuzz / property tests** for the WAL/header decoders. Given they're the durability critical path, a small swift-testing fuzzer over corrupt frames would harden the file format meaningfully.
- Photo/Video RAG ingest paths lack media fixtures — only PDFs and JSON baselines are checked in. Adds friction to reproducing rendering or embedding-shape bugs.
- Flakiness risk is low: tests use `TempFiles.withTempFile { … }` cleanup and explicit seeds; spot-check that all integration tests use unique tmp paths and not `URL.documentsDirectory`.

### Documentation

- **README.md** is excellent for a first-time user: three personas (Swift / CLI / Agent), copy-paste snippets, architecture detail behind `<details>` tags, FAQ. The localizations under `Resources/locales/` are a nice touch.
- **README claims verified** against `Resources/docs/benchmarks/2026-03-06-performance-results.md`: ~6 ms p95 hybrid (6.1 ms warm), 9.2 ms cold-open p95, 85.9 docs/s batched ingest — all present in the benchmark report. Good.
- **But the benchmark report is dated.** Stamped 2026-03-06 and pinned to specific commits (`bf938a4`, `3ff3246`, `bd65cae`). No CI step regenerates it. As the codebase keeps evolving, the README's numbers will drift away from reality. Either automate regeneration on release, or stamp the report as a "snapshot — re-measure before quoting."
- **README:210 is subtly misleading.** The note says hybrid/vector commands "fail loudly instead of silently falling back to text-only mode," but the codebase has multiple fall-through paths in `UnifiedSearch.search` and `MemoryOrchestrator.recall` that quietly degrade. Either tighten the code to match the README, or soften the note.
- **DocC catalogs** exist per module (`Sources/*/*.docc`) and `*DocsTests.swift` enforce parity — strong signal of doc maintenance discipline.
- **AGENTS.md** explicitly forbids committing planning scratchpads, lesson notes, screenshots; backed by a `git ls-files | rg …` self-check. Good hygiene policy.

### Repo hygiene

- `.gitignore` is thorough and shows the project's "public repo" discipline (excludes `CLAUDE.md`, `tasks/`, `marketing/`, `docs/plans/`, screenshots, etc.).
- One submodule (`Resources/npm/waxmcp/homebrew-wax`) — small and tap-shaped, fine.
- No `Package.resolved` (gitignored by design — debatable for a library, but the lockfile is generated reliably from a constrained dependency set).
- No `SECURITY.md` or `CONTRIBUTING.md` visible. Given the licensing/security surface above, add a `SECURITY.md` with a disclosure email.
- `LICENSE` is Apache-2.0 — good.

**Large binary blobs committed to the repo.** `Sources/WaxVectorSearchMiniLM/Resources/all-MiniLM-L6-v2.mlmodelc/weights/weight.bin` (~44 MB) and `Sources/WaxVectorSearchArctic/Resources/snowflake-arctic-embed-s.mlmodelc/weights/weight.bin` (~33 MB) — roughly 77 MB of model weights live in git history. This is intentional (they need to be present as Swift package resources), but consider:
- Migrating them to **Git LFS** so a fresh clone is fast and history rewrites stay sane.
- Or fetching at build time from a CDN with checksum pinning, similar to the tokenizer scripts under `scripts/`.
Either path materially reduces clone time, CI cache pressure, and the cost of any future history rewrite.

---

## 8. CI / release pipeline

| Workflow | Purpose | Notes |
|----------|---------|-------|
| `quality-gates.yml` | Production readiness on macOS (full / soak-smoke / burn-smoke matrix) | Calls a shell script — workflow itself does not set `set -euo pipefail`; rely on script discipline. |
| `waxcore-linux.yml` | Builds `WaxCore`, `Wax`, `wax-cli`, `wax-mcp` on Ubuntu and runs `WaxCoreTests` | Only WaxCore tests run on Linux — see test coverage gap above. |
| `release-waxmcp.yml` | Cross-arch macOS build + npm package | Computes SHA256 but no signing / attestation / SLSA. |
| `claude-code-review.yml` / `claude.yml` | Agent-driven review / autofix triggers | OK to ignore for product correctness. |
| `deploy-website.yml` | Docusaurus deploy under `Resources/website/` | Out of scope. |

**Suggestions:**
1. Add a `linux-integration` lane that runs whatever subset of `WaxIntegrationTests` is portable — at minimum the orchestrator/unified-search logic.
2. Add `shellcheck` step over `scripts/` and `Resources/scripts/`.
3. Add codesign + notarize step to `release-waxmcp.yml`; publish provenance via `actions/attest-build-provenance`.

---

## 9. Prioritized remediation plan

**Now (before next release):**
1. Fix `AsyncReadWriteLock` reader-count bug (C1) and add a contention regression test.
2. Fix `EmbeddingMemoizer` LRU pointer staleness (H3).
3. Replace HTTP session IDs with CSPRNG-derived tokens (H8).
4. Cap daemon stdin buffer and per-line size (H9).
5. Document `WaxSession.close()` as mandatory in the README + `Memory` docstring; consider an explicit scoped helper (C3).
6. Fix `WALRingWriter.faultAndRestore` flag ordering and surface errors (C2).

**Next:**
7. Replace `LicenseValidator` regex with signed-key verification, or remove the feature flag and ship an honest "no-license" build (C5).
8. Audit all `@unchecked Sendable` types; convert to safe primitives (C4).
9. Expose `RRF k` via `AdaptiveFusionConfig` (H4) and stop swallowing embedder errors in `recall` (H5).
10. Add `close()` to PhotoRAG / VideoRAG orchestrators (H6).
11. Sanitize npm launcher `$WAX_*_BIN` overrides (H7).
12. Add input format validation to MCP tool schemas, starting with `memory_id` (H10).

**Backlog:**
13. Property-test / fuzz the WAL + header decoders.
14. Add `SECURITY.md`, codesigning, SLSA provenance.
15. Extend Linux CI lane to portable integration tests (orchestrator/unified-search with mocked embedders).
16. Document magic ranking constants in `MemorySemantics`.
17. Move ML model weights (~77 MB) to Git LFS or fetch-at-build with checksum pinning.
18. Either tighten code to match the README's "fail loudly" embedder claim, or soften the README.

---

## 10. Closing notes

Wax is unusual among "memory for agents" projects in that it takes the **storage substrate** seriously — frame format, WAL, dual headers, crash injection, generation tracking. The recent F-tier remediation commit train (validate WAL payload checksums, roll back actor state on failed commit, lock before truncating, fsync after repair) shows active hardening. The findings above are concentrated where most projects of this kind fail: **concurrency primitives, deinit lifecycles, license/auth surface, and the silent-degradation paths around retrieval**.

The good news: none of the criticals require architectural change. They are local fixes plus targeted regression tests. With those landed and a tightened MCP/HTTP surface, the codebase is solidly production-grade for its stated use case.
