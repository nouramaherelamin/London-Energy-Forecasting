# Hindcast London — Testing & Verification Documentation

This document records the project's testing strategy, test frameworks, verification commands, actual execution results, and environment limitations.

---

## 1. Testing Strategy & Frameworks

| Layer | Framework / Tool | Scope |
|---|---|---|
| **Backend API (`v2/web/backend`)** | TypeScript (`tsc`) + Node.js Test Runner (`node --test`) | Type safety, 43-artifact SHA-256 manifest verification, fail-closed tamper checks, blind vs. post-reveal isolation, analytics filter matrix, pagination/CSV export, planner endpoints, and security headers. |
| **Frontend Build (`v2/web/frontend`)** | TypeScript (`tsc --noEmit`) + Vite 6 (`vite build`) | Static type checking, asset resolution (`@ui-assets`), and production bundle generation. |
| **Frontend Unit Tests (`v2/web/frontend`)** | Node.js Test Runner (`node --test`) | Campaign planner window optimization, tie-breaking, historical percentile logic, CSV export, XAI reconciliation, and model performance chart scaling. |
| **Frontend Browser / E2E Tests (`v2/web/frontend`)** | Node.js Test Runner + Headless Chromium/Edge | Analytics filter state recovery (`analytics-filter-state.test.mjs`) and release end-to-end UI checks (`functional-release.test.mjs`). |
| **Python Modeling Suites (`v2/statistical`, `v2/ml`)** | `pytest` + `reload_check.py` | Protocol compliance, feature availability, contract validation, and cold-reload verification of persisted model bundles. |
| **Documentation & Links** | Automated link/path verification | Relative Markdown and image path verification across `README.md` and `docs/`. |

---

## 2. Verification Commands

```bash
# Backend build + full test suite (79 tests)
cd v2/web/backend && npm test

# Frontend TypeScript check + Vite production build
cd v2/web/frontend && npm run build

# Frontend pure-logic unit tests (11 tests)
cd v2/web/frontend && node --test tests/planner-logic.test.mjs tests/model-performance-scale.test.mjs

# Frontend analytics filter test (requires non-sandboxed browser/server runtime)
cd v2/web/frontend && npm run test:analytics

# Frontend release E2E tests (requires running release API + Chromium/Edge)
cd v2/web/frontend && npm run test:e2e

# Python statistical & ML tests (requires virtual env with v2/*/requirements.txt)
python -m pytest -v v2/statistical/tests v2/ml/tests
```

---

## 3. Actual Verification Results (Post-Reorganization, December 19, 2026)

| Check | Status | Verified Output |
|---|---|---|
| `v2/web/backend` (`npm test`) | **Passed** | TypeScript compiled cleanly; **79 / 79 tests passed** across 10 suites (`0` failed), including 43-artifact SHA-256 verification and negative tamper tests. |
| `v2/web/frontend` (`npm run build`) | **Passed** | `tsc --noEmit` succeeded; Vite transformed `197` modules and built `dist/` in `2.52s`. |
| `v2/web/frontend` (`planner-logic.test.mjs`, `model-performance-scale.test.mjs`) | **Passed** | **11 / 11 tests passed** (`0` failed) in `515ms`. |
| Live Release API Startup & HTTP Probe | **Passed** | `DATA_MODE=release` loaded all **43/43 SHA-256-verified artifacts** (`392` origins, `65,856` primary predictions, `37,632` local XAI keys, `67,639` score rows) in `6,996ms` and returned `HTTP 200` on `GET /api/health` (`0.3–1.6ms`). |
| Python Syntax & Canonical Dataset SHA-256 Check | **Passed** | `python -m py_compile` passed on all **26 / 26** Python modules across `scripts/`, `v2/data_prep/`, `v2/analytics/`, `v2/statistical/`, and `v2/ml/`; `Task 2/eda_hourly_history.parquet` matched manifest SHA-256 `a7a334693b8f92534b0367e4be83b0248a514d5fced7c6e78b64a84ac05a7dfe`. |
| Markdown & Screenshot Link Verification | **Passed** | **0 broken links** in `README.md` and `docs/rebranding/REBRANDING_REPORT.md`. |
| `v2/web/frontend` (`analytics-filter-state.test.mjs`) | **Not Passed (Sandbox Timeout)** | Timed out (`45s` per test) in the managed sandbox; requires running in a standard local shell outside sandbox restrictions. |
| `v2/statistical/tests` & `v2/ml/tests` (`pytest`) | **Not Executed** | `pytest` is not installed in the active system Python 3.12 interpreter (`No module named pytest`). |

---

## 4. Known Testing Limitations

- **Managed Sandbox Browser/Process Limits:** Browser-driven tests (`analytics-filter-state.test.mjs`, `functional-release.test.mjs`) require spawning a local server and headless browser outside sandbox constraints.
- **Python Dependency Isolation:** The modeling test suites require installing `v2/statistical/requirements.txt` and `v2/ml/requirements.txt` into a dedicated Python virtual environment.
- **Prior Full Browser QA Record:** See [docs/quality-assurance/QA_REPORT.md](quality-assurance/QA_REPORT.md) and [docs/rebranding/REBRANDING_REPORT.md](rebranding/REBRANDING_REPORT.md) for the historical full browser QA matrix across desktop, laptop, tablet, and mobile viewports.
