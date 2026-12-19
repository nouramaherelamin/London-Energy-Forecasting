# London Energy Forecasting — Project Structure Audit & Reorganization Report

**Date:** December 19, 2026  
**Project:** Hindcast London (`London-Energy-Forecasting`)  
**Scope:** Complete recursive structural audit, dependency verification, safe reorganization, and validation.

---

## A. Original Structure

Before reorganization, the project root mixed core runtime directories, multi-phase deliverables, six standalone Markdown reports/specifications, an external portfolio prompt file, and a 39-image `rebranding/` folder:

```text
London-Energy-Forecasting/
├── gold/
│   ├── eda_hourly_history/
│   └── eda_hourly_history.parquet
├── notebooks/
│   ├── 01_historical_time_series_eda.ipynb
│   └── Feature Engineering and Data Spliting.ipynb
├── rebranding/                              # 39 PNG UI screenshots at project root
├── scripts/
│   └── 01_raw_data_audit.py .. 16_gold_forecasting_readiness_audit.py
├── Task 1/
│   ├── Notebook and  hourly history parquet file/
│   └── output from notebook/
├── Task 2/
│   ├── data/ml/task2/
│   ├── eda_hourly_history.parquet
│   ├── eda_hourly_history_features.parquet
│   └── Feature Engineering and Data Spliting.ipynb
├── v2/
│   ├── analytics/
│   ├── comparison/
│   ├── config/
│   ├── data/
│   ├── data_prep/
│   ├── docs/
│   ├── features/
│   ├── legacy/
│   ├── ml/
│   ├── models/
│   ├── out/
│   ├── statistical/
│   └── web/
├── .gitattributes
├── .gitignore
├── Hindcast_London_Technical_Execution.md   # Scattered in root
├── IMPLEMENTATION_REPORT.md                 # Scattered in root
├── QA_REPORT.md                             # Scattered in root
├── README.md
├── REBRANDING_REPORT.md                     # Scattered in root
├── requirements.txt
├── TECHNICAL_IMPLEMENTATION_PLAN.md         # Scattered in root
├── Unified_Master_Prompt_41_Repositories.txt # Unrelated portfolio prompt in root
└── WEBSITE_PAGES_OVERVIEW.md                # Scattered in root
```

---

## B. Problems Identified

1. **Root Directory Clutter:** Seven supporting documentation, QA, rebranding, implementation, and prompt files sat directly in the repository root alongside `README.md`, obscuring essential project entry points in VS Code and GitHub.
2. **Unorganized Visual Assets:** The `rebranding/` folder (39 PNG browser review screenshots) sat at the root level rather than grouped with `REBRANDING_REPORT.md` inside a structured `docs/` hierarchy.
3. **`.gitignore` Allowlist Gaps:** `.gitignore` uses a strict root allowlist (`/*` followed by explicit `!` inclusions), which omitted `docs/` and `.gitattributes` (and previously omitted `rebranding/` and root reports).
4. **Cross-Phase File Duplication (Audited, Safely Preserved):** SHA-256 verification confirmed byte-identical copies across historical phases:
   - `eda_hourly_history.parquet` (`904,658` bytes, SHA-256 prefix `A7A334693B8F9253`) exists in `gold/`, `Task 1/output from notebook/`, and `Task 2/`.
   - `01_historical_time_series_eda.ipynb` (`1,750,377` bytes, SHA-256 prefix `EFB4376CE03AF755`) exists in `notebooks/` and `Task 1/Notebook and  hourly history parquet file/`.
   - `Feature Engineering and Data Spliting.ipynb` (`67,697` bytes, SHA-256 prefix `0F8CF411AD069F5B`) exists in `notebooks/` and `Task 2/`.
5. **Cryptographic & Hard-Path Coupling:** `v2/docs/consumer_artifact_manifest.json` cryptographically verifies **43 exact repository-relative file paths and SHA-256 digests** at Express backend startup (`release` mode), including `Task 2/eda_hourly_history.parquet` (`BASE`) and 42 files inside `v2/`. Additionally, `Task 2/` is referenced by 15 code/config files, `scripts/` is cited by `v2/web/backend/src/releaseLoader.ts` and internal scripts, and `gold/` is referenced by `scripts/12_build_hourly_gold_fixed.py` and `scripts/16_gold_forecasting_readiness_audit.py`.

---

## C. Proposed & Implemented Final Structure

```text
London-Energy-Forecasting/
├── docs/
│   ├── ARCHITECTURE.md
│   ├── LINKEDIN_PROJECT.md
│   ├── PROJECT_STRUCTURE_AUDIT.md
│   ├── REPOSITORY_SETTINGS.md
│   ├── TESTING.md
│   ├── architecture/
│   │   ├── TECHNICAL_IMPLEMENTATION_PLAN.md
│   │   └── WEBSITE_PAGES_OVERVIEW.md
│   ├── implementation/
│   │   ├── Hindcast_London_Technical_Execution.md
│   │   └── IMPLEMENTATION_REPORT.md
│   ├── quality-assurance/
│   │   └── QA_REPORT.md
│   ├── rebranding/
│   │   ├── REBRANDING_REPORT.md
│   │   └── screenshots/                     # 39 verified UI screenshots
│   └── reference/
│       └── Unified_Master_Prompt_41_Repositories.txt
├── gold/                                    # Hourly Gold Parquet output
├── notebooks/                               # Consolidated EDA & Feature Engineering notebooks
├── scripts/                                 # 16 PySpark Bronze/Silver/Gold pipeline scripts
├── Task 1/                                  # Preserved Phase 1 deliverable archive
├── Task 2/                                  # Preserved Phase 2 deliverable & manifest-locked BASE parquet
├── v2/                                      # V2 forecasting, analytics, models, artifacts & web app
├── .gitattributes
├── .gitignore
├── README.md
└── requirements.txt
```

---

## D. Changes Implemented

| Original Path | New Path | Reason | Status |
|---|---|---|---|
| `TECHNICAL_IMPLEMENTATION_PLAN.md` | `docs/architecture/TECHNICAL_IMPLEMENTATION_PLAN.md` | Group architecture & technical design documentation under `docs/architecture/` | Verified |
| `WEBSITE_PAGES_OVERVIEW.md` | `docs/architecture/WEBSITE_PAGES_OVERVIEW.md` | Group application page architecture & functional specification under `docs/architecture/` | Verified |
| `Hindcast_London_Technical_Execution.md` | `docs/implementation/Hindcast_London_Technical_Execution.md` | Group product execution specs with implementation records | Verified |
| `IMPLEMENTATION_REPORT.md` | `docs/implementation/IMPLEMENTATION_REPORT.md` | Group implementation delivery report under `docs/implementation/` | Verified |
| `QA_REPORT.md` | `docs/quality-assurance/QA_REPORT.md` | Isolate QA verification report under `docs/quality-assurance/` | Verified |
| `REBRANDING_REPORT.md` | `docs/rebranding/REBRANDING_REPORT.md` | Co-locate rebranding design report with its screenshots | Verified |
| `rebranding/` | `docs/rebranding/screenshots/` | Move 39 UI screenshots out of root and co-locate with `REBRANDING_REPORT.md` | Verified |
| `Unified_Master_Prompt_41_Repositories.txt` | `docs/reference/Unified_Master_Prompt_41_Repositories.txt` | Remove external prompt clutter from root without deleting user files | Verified |
| `.gitignore` *(updated)* | `.gitignore` | Whitelisted `!/docs/`, `!/docs/**`, and `!/.gitattributes` in the root allowlist | Verified |
| `README.md` *(updated)* | `README.md` | Updated screenshot paths, architecture link (`docs/ARCHITECTURE.md`), and Project Structure tree | Verified |
| *(created)* | `docs/ARCHITECTURE.md` | Dedicated system architecture, module responsibilities, and runtime sequence documentation | Verified |
| *(created)* | `docs/LINKEDIN_PROJECT.md` | Ready-to-use LinkedIn Project portfolio entry grounded in verified repository facts | Verified |
| *(created)* | `docs/REPOSITORY_SETTINGS.md` | Complete GitHub repository metadata, topics, features, release & maintenance configuration | Verified |
| *(created)* | `docs/TESTING.md` | Dedicated testing strategy, commands, actual verification results, and limitations | Verified |

---

## E. Files Intentionally Left Unchanged

- **`v2/` (entire directory):** Contains 42 of the 43 SHA-256-verified release artifacts in `v2/docs/consumer_artifact_manifest.json`, plus the Express backend, React frontend, and Python statistical/ML pipelines. Restructuring `v2/` would break cryptographic manifest validation and relative imports/contracts.
- **`Task 2/`:** `Task 2/eda_hourly_history.parquet` is the SHA-256-locked `BASE` artifact in `v2/docs/consumer_artifact_manifest.json` and is hard-referenced by 15 code and configuration files (`protocol.json`, `releaseLoader.ts`, `run_y1_y2_y3.py`, `stat_contracts.py`, `ml_contracts.py`, model metadata files, and tests).
- **`Task 1/`:** Preserved intact as the Phase 1 historical deliverable archive to respect phase boundaries and avoid deleting original datasets or notebooks.
- **`scripts/`:** Contains the 16 numbered PySpark Bronze/Silver/Gold scripts referenced by `v2/web/backend/src/releaseLoader.ts` and internal script paths.
- **`gold/`:** Referenced directly by `scripts/12_build_hourly_gold_fixed.py` and `scripts/16_gold_forecasting_readiness_audit.py`.
- **`notebooks/`:** Already cleanly grouped at the root as the consolidated notebook entry point.
- **`.gitattributes`, `.gitignore`, `requirements.txt`, `README.md`:** Essential root-level configuration and entry files.

---

## F. Dependency and Reference Updates

- **`README.md`:** Updated all four embedded screenshot paths from `rebranding/*.png` to `docs/rebranding/screenshots/*.png`, updated the architecture link to `docs/architecture/TECHNICAL_IMPLEMENTATION_PLAN.md`, and updated the **Project Structure** directory tree.
- **`docs/rebranding/REBRANDING_REPORT.md`:** Updated all 38 relative image links from `(rebranding/*.png)` to `(screenshots/*.png)`.
- **`.gitignore`:** Added `!/docs/`, `!/docs/**`, and `!/.gitattributes` to ensure reorganized documentation and screenshots are tracked under the repository's allowlist rules.
- **No Python, TypeScript, JSON manifest, or model path changes were required**, because all code-referenced and SHA-256-locked directories (`v2/`, `Task 2/`, `scripts/`, `gold/`) were intentionally kept in place.

---

## G. Validation Results

| Check | Command / Method | Result |
|---|---|---|
| **Backend Build & Test Suite** | `cd v2/web/backend && npm test` | **Passed** — TypeScript build succeeded; **79 / 79 tests passed** (including all 43 SHA-256 manifest checks and tamper tests). |
| **Frontend TypeScript & Vite Build** | `cd v2/web/frontend && npm run build` | **Passed** — `tsc --noEmit` and Vite production build succeeded (`197` modules transformed in `2.52s`). |
| **Frontend Logic Unit Tests** | `cd v2/web/frontend && node --test tests/planner-logic.test.mjs tests/model-performance-scale.test.mjs` | **Passed** — **11 / 11 tests passed**. |
| **Live Release API Startup & Probe** | `DATA_MODE=release node v2/web/backend/dist/src/server.js` + `GET /api/health` | **Passed** — Loaded **43 / 43 SHA-256-verified artifacts** in `6,996ms`; `GET /api/health` returned `HTTP 200`. |
| **Python Syntax & BASE SHA-256 Check** | `python -m py_compile` (26 `.py` files) + SHA-256 hash check on `Task 2/eda_hourly_history.parquet` | **Passed** — **26 / 26** Python modules compiled cleanly; `BASE` SHA-256 matched manifest exactly. |
| **Frontend Analytics Browser/Filter Test** | `cd v2/web/frontend && node --test tests/analytics-filter-state.test.mjs` | **Timed out in sandbox** — Cancelled after 45s timeouts per test; requires running outside sandboxed headless browser constraints. |
| **Python Statistical & ML Tests** | `python -m pytest -v v2/statistical/tests v2/ml/tests` | **Not run** — `pytest` is not installed in the active system Python 3.12 environment (`No module named pytest`). |
| **Markdown & Image Link Audit** | Automated regex check on `README.md` and `docs/rebranding/REBRANDING_REPORT.md` | **Passed** — **0 broken links** across all internal file and image references. |
| **Git Status** | `git status --short` | **N/A** — Workspace directory `D:\Downloads\London-Energy-Forecasting` does not contain a `.git` folder. |

---

## H. Remaining Issues & Recommendations

1. **Cross-Phase Duplicate Files:** `eda_hourly_history.parquet` (~905 KB) and the two Task 1 / Task 2 notebooks remain duplicated across `gold/`, `notebooks/`, `Task 1/`, and `Task 2/` to preserve historical phase archives and manifest integrity. If deduplication is desired in a future release, `Task 1/` and `Task 2/` notebooks can be consolidated after team sign-off, while keeping `Task 2/eda_hourly_history.parquet` in place (or updating `consumer_artifact_manifest.json` and all 15 references together).
2. **Untracked Log File:** `v2/web/frontend/business-tests.log` (`3,534` bytes) remains on disk; it is already ignored by `*.log` in `.gitignore` and can be safely removed by the owner if no longer needed.
3. **Spaces & Typo in Legacy Directory/File Names:** `Task 1/Notebook and  hourly history parquet file/` (double space) and `Feature Engineering and Data Spliting.ipynb` (spelling) were left unchanged to avoid breaking external references or altering historical deliverables.
4. **Python Test Environment:** To execute `v2/statistical/tests` and `v2/ml/tests` locally, create a virtual environment and install `v2/statistical/requirements.txt` and `v2/ml/requirements.txt`.
