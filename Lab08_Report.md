# Lab 08 Report — The Twelve-Factor Service

## Section 9: Twelve-Factor Audit

| # | Factor | Status | Observation in 27-FYP-226 |
| :--- | :--- | :--- | :--- |
| I | Codebase | Pass | Single Git repository (`hadia-anjum/27-FYP-226`) across branches (`main`, `twelve-factor`) with CI |
| II | Dependencies | Pass | Declared in `package.json` and locked in `package-lock.json` (`npm ci` / `make deps`) |
| III | Config | Pass | Environment variables (`PORT`, `SITE_DIR`, `APP_ENV`) read and validated in `tools/config.js` with fail-fast exit |
| IV | Backing services | Partial / N/A | Static Markdown-to-HTML site & HTTP server; uses local filesystem (`src/`, `out/`), no external DB/queue |
| V | Build, release, run | Partial | `make build` / `make package` build outputs and tarball; immutable versioned release flow is basic |
| VI | Processes | Pass | Server is stateless; no in-memory request/session state kept across requests or restarts |
| VII | Port binding | Pass | `tools/server.js` binds directly to `config.port` via `server.listen(config.port)` |
| VIII | Concurrency | Partial | Multiple instances can run on separate ports (`3001`, `3002`), scaled manually |
| IX | Disposability | Pass | Fast startup (`startup_ms` ~43–97 ms) and `SIGTERM`/`SIGINT` handlers call `shutdown()` |
| X | Dev/prod parity | Partial | Node 24 in CI and local `make` targets keep parity high, without a dedicated prod/staging target |
| XI | Logs | Pass | One JSON line per event written to `stdout` (`console.log(JSON.stringify(...))`) |
| XII | Admin processes | Partial | Build, lint, test, and coverage run via `Makefile` / `node --test`; separate admin tasks are minimal |

### Three Short Paragraphs
1. **What improved most:** Putting configuration validation in `tools/config.js` and port binding in `tools/server.js` made the service predictable across local runs, tests, and CI, while single-line JSON logs on `stdout` made status codes (`200` vs `404`) and latency (`ms`) easy to inspect.
2. **Biggest remaining gap:** The app still relies on local filesystem directories (`src/` and `out/`) and lacks a full production deployment target with automated process supervision or shared backing storage if dynamic state were added.
3. **Next factor to fix:** Factor V (Build, release, run) and Factor X (Dev/prod parity)—producing version-tagged immutable artifacts in CI and checking against a closer staging/production-like setup beyond a health check.

## Section 10: Report

### 10.1 Evidence
1. **Invalid `PORT` fail-fast:** `PORT=eighty node tools/server.js` printed `PORT must be a whole number from 0 to 65535, got "eighty"` with `exit code: 1`.
2. **`startup_ms`:** Observed `"startup_ms":43` (and earlier `"startup_ms":51` / `"startup_ms":97`).
3. **200 and 404 JSON logs:**
   - 200: `{"time":"2026-12-07T09:10:20.832Z","method":"GET","path":"/notes.html","status":200,"ms":24}`
   - 404: `{"time":"2026-12-07T09:10:32.320Z","method":"GET","path":"/nope.html","status":404,"ms":1}`
4. **Exit codes:** `0` (clean stop), `1` (bad config), `143` (`SIGTERM` without handler, `128 + 15`), `137` (`SIGKILL`, `128 + 9`).
5. **Coverage:** `config.js` 100.00% line/branch/funcs; `server.js` 85.15% line, 81.36% branch, 86.67% funcs; overall 93.51% line, 94.83% branch, 94.12% funcs.
6. **Pull Request URL:** https://github.com/hadia-anjum/27-FYP-226/pull/16
7. **CI Workflow Run URL:** https://github.com/hadia-anjum/27-FYP-226/actions/runs/47557331508
8. **Twelve-factor audit:** Included in Section 9 above.

### 10.2 Short Answers
- **`config.js` vs `.env` files:** `tools/config.js` reads and validates environment variables at startup and fails fast on invalid values, whereas `.env` files are local file-based convenience files that can drift or risk accidental commits; direct environment variables keep the same code portable across environments (Factor III).
- **`SIGTERM` (15) vs `SIGKILL` (9):** `SIGTERM` is a catchable termination signal that allows graceful cleanup/logging (or exits with `128 + 15 = 143` if unhandled), while `SIGKILL` kills the process immediately at the kernel level without allowing handlers or logging, giving exit code `128 + 9 = 137`.
- **Why `let visits = 0` broke across copies and restarts:** It lived in each process's own in-memory heap, so separate processes (`3001` vs `3002`) did not share state and restarting a process wiped memory back to `1` (violating Factor VI).
- **What the CI smoke test (`PORT=8080 APP_ENV=ci`) proves:** It proves the actual `node tools/server.js` process starts in CI on Node 24, binds to port `8080`, uses `APP_ENV=ci`, and answers a live `/health` HTTP request.
