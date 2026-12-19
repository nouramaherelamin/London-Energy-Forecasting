<p align="center">
  <img
    src="docs/rebranding/screenshots/hindcast-london-logo-dark.svg"
    alt="Hindcast London Logo"
    width="260"
  />
</p>

<p align="center">
  <strong>
    Historical London smart-meter electricity analytics,
    24-hour midnight forecasting, and explainable model comparison.
  </strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Project-Time_Series_Forecasting-0A192F?style=flat-square" alt="Project Category" />
  <img src="https://img.shields.io/badge/Status-A4.final_Verified_%7C_A6_Pending-0EA5E9?style=flat-square" alt="Project Status: A4.final Verified, A6 Final Acceptance Pending" />
  <img src="https://img.shields.io/badge/Platform-Web_%26_Python-2563EB?style=flat-square" alt="Platform" />
</p>

<details>
<summary><strong>Table of Contents</strong></summary>

- [Project Overview](#project-overview)
- [Problem Statement & Objectives](#problem-statement--objectives)
- [Key Features](#key-features)
- [Application Screenshots](#application-screenshots)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Application Lifecycle & Workflow](#application-lifecycle--workflow)
- [Core Technical Implementation](#core-technical-implementation)
- [My Role & Contributions](#my-role--contributions)
- [Project Structure](#project-structure)
- [Installation & Usage](#installation--usage)
- [Results & Evaluation](#results--evaluation)
- [Limitations & Future Improvements](#limitations--future-improvements)
- [Author & Contact](#author--contact)

</details>

---

## Project Overview

**Hindcast London** is an end-to-end energy forecasting, analytics, and explainability platform built on the Low Carbon London smart-meter trial dataset. It reconstructs what seven forecasting methods—four trained statistical and machine learning models (`XGBoost`, `SARIMAX`, `Ridge Regression`, `ARIMA`) and three deterministic benchmarks (`Weekly`, `Yesterday`, `Four-Week Mean`)—would have predicted at midnight for the next 24 hours across participating London households.

Designed for energy analysts, demand-response campaign planners, data scientists, and technical reviewers, the platform pairs a reproducible PySpark and Python modeling pipeline with a dual-mode React + Express web application. Users can test peak-shifting campaign decisions in a guided **Campaign Planner** or inspect historical trends, forecast replays, model leaderboards, and model-specific explainability in **Advanced Mode**, all served from validated historical artifacts without runtime retraining.

> **Scope & Status Note:** The target variable is `avg_kwh_per_complete_home` (average electricity consumed per complete home-hour within the participating trial panel). All replays cover historical observations (`2011–2014`) and do not represent live or London-wide city grid demand. Implementation, functional QA, and local scientific evaluation (`A4.final`) are complete; formal final release acceptance (`A6`) remains pending in [`v2/docs/acceptance.md`](v2/docs/acceptance.md).

## Problem Statement & Objectives

Evaluating short-term electricity demand forecasts often suffers from data leakage (such as using realized future weather as a predictor), inconsistent evaluation horizons, and opaque black-box model outputs that are difficult to translate into operational peak-shifting decisions. Hindcast London addresses these challenges by enforcing a locked, blind-safe forecasting protocol and surfacing every forecast, error metric, and feature attribution in an interactive web platform.

**Core Objectives:**

- **Leakage-Free Data & Feature Pipeline:** Ingest, audit, deduplicate, and aggregate raw smart-meter readings into a canonical hourly table (`19,864` hourly rows), constructing strictly admissible issue-time features while isolating realized ERA5 weather data to retrospective analytics.
- **Rigorous Multi-Family Model Comparison:** Benchmark four trained model families against three deterministic baselines on identical eligible midnight origins across 5-fold expanding-window cross-validation (`150` origins), validation (`62` origins), and final historical test (`180` origins) phases.
- **Model-Specific Explainability:** Provide blind-safe local and global attribution decompositions (including exact TreeSHAP for XGBoost, linear contributions for Ridge, and state/exogenous terms for SARIMAX) reconciled against issued forecasts.
- **Decision-Oriented Interactive Platform:** Deliver both a streamlined **Campaign Planner** for peak-demand window selection and an **Advanced Mode** with eight scientific workspaces backed by a typed REST API.

## Key Features

- **Dual-Mode Web Application:** Starts in a streamlined **Campaign Planner** (`Studio.tsx`) with light/dark theme support for selecting 1–4 hour peak-shifting windows, with one-click access to **Advanced Mode** (`Overview`, `Energy Analytics`, `Forecast Lab`, `Model Performance`, `Explainable AI`, `Data Engineering`, `Methodology`, and `Contributors`).
- **Blind Pre-Reveal 24-Hour Forecast Replay:** Replay any of the `392` eligible historical midnight origins (`2013-02-01` through `2014-02-27`), compare methods side-by-side, and reveal observed hourly consumption on demand.
- **Strategy Comparison & Decision Logging:** Evaluate user campaign decisions in browser storage with CSV export, and compare peak-hour coverage across `180` shared test days against fixed-hour schedules, `Same day last week`, `Ridge`, and `XGBoost`.
- **Unified Model Performance & Slice Explorer:** Inspect MAE, RMSE, MSE, R², signed bias, skill vs. `Weekly`, representative test cases, and 160-fit experiment records with full-precision CSV export.
- **Blind-Safe Explainable AI (XAI):** Decompose individual hourly forecasts across `37,632` verified local XAI keys using issue-time inputs only, alongside deterministic benchmark rule verification and global feature behavior summaries.
- **Artifact-Serving REST API with Three Modes:** Express + TypeScript backend (`v2/web/backend/`) reading Parquet and CSV release artifacts directly via `hyparquet` in `release`, `analytics`, or synthetic `fixture` mode.

---

## Application Screenshots

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/rebranding/screenshots/Campaign%20Planner%20Page.png" width="100%" alt="Campaign Planner in Dark Mode showing 24-hour XGBoost forecast and AI-suggested 18:00 to 20:00 peak window" />
      <br />
      <strong>Campaign Planner — Dark Mode</strong>
      <br />
      <sub>Blind pre-reveal midnight XGBoost forecast, AI-suggested peak window, and 1–4 hour campaign controls.</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/rebranding/screenshots/Campaign%20Planner%20Page%20-light.png" width="100%" alt="Campaign Planner in Light Mode showing 24-hour electricity demand curve and campaign selection controls" />
      <br />
      <strong>Campaign Planner — Light Mode</strong>
      <br />
      <sub>Theme-aware light interface preserving chart contrast, manual hour override, and reveal workflow.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/rebranding/screenshots/Performance%20%E2%80%93%20Compare%20Strategies%20Page.png" width="100%" alt="Performance Compare Strategies in Dark Mode comparing peak-hour coverage across 180 historical test days" />
      <br />
      <strong>Performance: Compare Strategies — Dark Mode</strong>
      <br />
      <sub>180-day peak-hour coverage comparing XGBoost, Ridge, Weekly naive, and fixed-hour schedules.</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/rebranding/screenshots/Performance%20%E2%80%93%20Compare%20Strategies%20Page%20-light.png" width="100%" alt="Performance Compare Strategies in Light Mode showing 99.4 percent peak coverage for XGBoost and Ridge" />
      <br />
      <strong>Performance: Compare Strategies — Light Mode</strong>
      <br />
      <sub>Interactive duration selector (1–4 hr) and custom fixed-hour baseline comparison across 180 shared days.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/rebranding/screenshots/Forecast%20Lab%20Page.png" width="100%" alt="Advanced Mode Forecast Lab showing 392 midnight forecast origins and hourly inspection controls" />
      <br />
      <strong>Advanced Mode: Forecast Lab</strong>
      <br />
      <sub>Inspect any of 392 eligible midnight origins, compare seven methods, and reveal observed usage on demand.</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/rebranding/screenshots/Model%20Performance%20Page.png" width="100%" alt="Advanced Mode Model Performance leaderboard comparing all seven forecasting methods on shared MAE scale" />
      <br />
      <strong>Advanced Mode: Model Performance</strong>
      <br />
      <sub>Multi-metric comparison (MAE, RMSE, MSE, R², Bias), slice explorer, representative cases, and CSV export.</sub>
    </td>
  </tr>
</table>

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Languages | Python 3, TypeScript 5.8, JavaScript (ESM) |
| Frontend Framework | React 19, Vite 6, React Router 7, Lucide React |
| Backend & API | Node.js (≥20), Express 5, `hyparquet`, CORS, OpenAPI 3 |
| Data Engineering | PySpark, Pandas, NumPy, PyArrow, Parquet |
| Statistical & ML Modeling | `statsmodels` (ARIMA, SARIMAX), `scikit-learn` (Ridge), `xgboost`, SciPy, Joblib |
| Visualization & Notebooks | Custom SVG React Charts, Matplotlib, Seaborn, Jupyter Notebooks |
| Testing & Containerization | `pytest`, Node.js Test Runner (`node --test`), Docker, Docker Compose |

---

## System Architecture

The following diagram illustrates the end-to-end data pipeline, offline modeling and artifact generation layer, and runtime web serving architecture.

```mermaid
flowchart TB
    LCL["Low Carbon London Smart-Meter Data"]
    ERA5["Open-Meteo ERA5 Weather Archive"]

    subgraph DATA_ENG["Data Engineering & Analytics (PySpark / Python)"]
        MED["Medallion Pipeline<br/>scripts/01..16 (Bronze -> Silver -> Gold)"]
        PREP["Feature & Origin Builder<br/>v2/data_prep/build_features_and_origins.py"]
        EDA["Historical EDA & Weather Enrichment<br/>v2/data_prep/run_y1_y2_y3.py & v2/analytics/"]
    end

    subgraph MODELING["Offline Modeling & Evaluation (Python)"]
        STAT["Statistical & Benchmark Pipeline<br/>v2/statistical/ (ARIMA, SARIMAX, 3 Benchmarks)"]
        ML["ML & Comparison Pipeline<br/>v2/ml/ (Ridge, XGBoost, Unified Scoring)"]
        ART["Validated Release Artifacts<br/>v2/out/, v2/comparison/, v2/models/"]
    end

    subgraph WEB["Web Application (Node.js & React)"]
        API["Express Artifact-Serving API<br/>v2/web/backend/ (releaseLoader, analyticsQuery, plannerService)"]
        UI_STD["Standard Mode: Campaign Planner & Performance<br/>v2/web/frontend/src/Studio.tsx"]
        UI_ADV["Advanced Mode: 8 Analytical Workspaces<br/>v2/web/frontend/src/Advanced.tsx"]
    end

    LCL --> MED
    MED --> PREP
    MED --> EDA
    ERA5 --> EDA
    PREP --> STAT
    PREP --> ML
    STAT --> ART
    ML --> ART
    EDA --> API
    ART --> API
    API --> UI_STD
    API --> UI_ADV
```

For the complete technical architecture, data lineage, and runtime sequence diagrams, see [Architecture Documentation](docs/ARCHITECTURE.md) and [Operations Guide](v2/docs/operation_guide.md).

## Application Lifecycle & Workflow

This workflow illustrates how the web application initializes, validates persisted release artifacts, and serves blind-safe historical replays.

```mermaid
flowchart TD
    START(["Start Backend & Frontend"])
    MODE{"Select API DATA_MODE"}
    LOAD_REL["Load & Validate Release Artifacts<br/>Parquet/CSV via consumer_artifact_manifest.json"]
    LOAD_ALT["Load Analytics Tables or Synthetic Fixtures"]
    READY{"Manifest & Health Check Valid?"}
    SERVE["Expose Express REST Endpoints (/api/*)"]
    ERR["Return Degraded Health / Error Banner"]
    CLIENT["React App Loads /api/meta & /api/methods"]
    WORKSPACE{"User Workspace Mode"}
    PLANNER["Campaign Planner: Pick Origin, Duration & Window"]
    ADVANCED["Advanced Mode: EDA, Forecast Lab, Models, XAI"]
    REVEAL["Reveal Observed Demand / Inspect Attributions / Export CSV"]
    END(["Session Saved Locally or Completed"])

    START --> MODE
    MODE -->|release| LOAD_REL
    MODE -->|analytics / fixture| LOAD_ALT
    LOAD_REL --> READY
    LOAD_ALT --> READY
    READY -->|Yes| SERVE
    READY -->|No| ERR
    SERVE --> CLIENT
    CLIENT --> WORKSPACE
    WORKSPACE -->|Standard Mode| PLANNER
    WORKSPACE -->|Advanced Mode| ADVANCED
    PLANNER --> REVEAL
    ADVANCED --> REVEAL
    REVEAL --> END
    ERR --> END
```

## Core Technical Implementation

### 1. Medallion Data Engineering & Leakage-Free Feature Pipeline

Raw Low Carbon London half-hourly smart-meter readings are processed through a 16-script PySpark pipeline (`scripts/01_raw_data_audit.py` through `scripts/16_gold_forecasting_readiness_audit.py`) covering raw ingestion, duplicate bucket auditing, clock/DST checks, household cohort profiling, and hourly Gold aggregation (`19,864` hourly rows). The target variable is defined as `avg_kwh_per_complete_home = energy_kwh_complete_homes / homes_complete`, with timezone-naive timestamps labeled `assumed_gmt`.

In `v2/data_prep/build_features_and_origins.py`, eligible midnight forecast origins (`origins.csv`) and model inputs (`model_rows.parquet`) are generated using strictly admissible pre-origin data: cyclical calendar harmonics, weekend-hour interactions, target lags (`y_lag24`, `y_lag48`, `y_lag168`), and prior-day/4-week history summaries (`y_samehour_4w`, `y_prevday_mean`, `y_prevday_max`). Realized ERA5 weather observations (`v2/data_prep/run_y1_y2_y3.py`) are excluded from predictive inputs and reserved strictly for retrospective analytics (`v2/docs/weather.md`).

### 2. Statistical, Machine Learning & Benchmark Modeling

All seven methods follow a locked protocol (`v2/config/protocol.json`) issuing 24-hour forecasts daily at midnight (`h = 1..24`):

- **Statistical & Benchmark Suite (`v2/statistical/`):** Implements `ARIMA`, `SARIMAX` (with state-space Kalman filtering and `y_lag168` + weekend-hour exogenous terms), and three deterministic baselines (`Weekly`, `Yesterday`, `Four-Week Mean`) alongside statistical XAI and cold-reload checks (`reload_check.py`).
- **Machine Learning & Unified Comparison (`v2/ml/`):** Implements `Ridge Regression` (with train-prefix `StandardScaler`) and `XGBoost`, exact TreeSHAP (`pred_contribs`) local explanations, and unified scoring (`v2/comparison/scores.csv`, `67,639` rows).
- **Frozen Pretest Selection (`v2/comparison/selection.json`):** Configurations were selected via 5-fold expanding-window CV (`2013-02-01` to `2013-07-01`, `150` origins / `3,600`h) and frozen on validation (`2013-07-01` to `2013-09-01`, `62` origins / `1,488`h) using a 1% MAE tolerance and mean-CV tie-breaker before final refitting on `10,248` hours (`Jul 2012–Aug 2013`).

### 3. Artifact-Serving Express API

The TypeScript backend (`v2/web/backend/src/`) serves persisted Parquet and CSV artifacts directly in memory via `hyparquet` with zero runtime model retraining. Key modules include `releaseLoader.ts`, `analyticsLoader.ts`, `analyticsQuery.ts`, `plannerService.ts`, and `app.ts`, exposing documented endpoints (`v2/web/backend/openapi.yaml`):

- **Health & Provenance:** `/api/live`, `/api/health`, `/api/meta`, `/api/methods`
- **Campaign Planner:** `/api/planner/day`, `/api/planner/strategies`
- **Historical Analytics & Forecasts:** `/api/analytics`, `/api/forecast`, `/api/forecast/compare`, `/api/xai`
- **Evaluation & Governance:** `/api/comparison`, `/api/comparison/export`, `/api/cases`, `/api/engineering`, `/api/features`, `/api/experiments`

### 4. Dual-Mode React & TypeScript Frontend

The frontend (`v2/web/frontend/src/`) routes `/` and `/performance` to `Studio.tsx` (Campaign Planner and Performance/Strategy Comparison with browser-persisted decision logs) and lazy-loads `Advanced.tsx` for the eight analytical workspaces (`OverviewPage`, `AnalyticsPage`, `ForecastPage`, `ModelsPage`, `XaiPage`, `EngineeringPage`, `MethodsPage`, and `ContributorsPage`). API requests proxy through Vite (`vite.config.ts`) to `http://localhost:4000`.

## My Role & Contributions

This project was developed as a collaborative team effort. Below is the breakdown of my individual responsibilities and team contributions:

**Individual Contributions (Noura Maher Elamin):**

- Designed and implemented the statistical time-series modeling pipeline (`ARIMA` and `SARIMAX`) and all three deterministic forecasting benchmarks (`Weekly`, `Yesterday`, `Four-Week Mean`) in [`v2/statistical/`](v2/statistical/).
- Built reproducible evaluation notebooks, statistical contracts, cold-reload verification (`reload_check.py`), and statistical XAI/verification ledgers (`v2/out/stat/` and `v2/out/benchmarks/`), validated with unit tests in `v2/statistical/tests/`.
- Contributed to the React + TypeScript frontend interface (`v2/web/frontend/`), supporting interactive forecast visualization, workspace views, and user experience polish.

**Team Contributions:**

- **Ahmed Mohamed Refaat:** Team leadership, scientific review, protocol governance, and integration.
- **Bishoy Ashraf:** Machine learning modeling (`Ridge`, `XGBoost`), ML explainability, and unified model comparison.
- **Joyce George:** Full-stack web development (Express backend API and React integration).
- **Youssef Wael Mahmoud:** Data preparation, PySpark medallion pipeline, historical analytics, and feature engineering.
- **Mohamed Hemdan:** Teaching Assistant & Project Mentor.

---

<details>
<summary><strong>Project Structure</strong></summary>

```text
London-Energy-Forecasting/
├── docs/
│   ├── ARCHITECTURE.md               # System architecture, module map & sequence diagrams
│   ├── LINKEDIN_PROJECT.md           # Copy-ready LinkedIn project portfolio entry
│   ├── PROJECT_STRUCTURE_AUDIT.md    # Structural audit & reorganization log
│   ├── REPOSITORY_SETTINGS.md        # GitHub repository metadata & configuration guide
│   ├── TESTING.md                    # Testing strategy, commands & verification results
│   ├── architecture/                 # Technical implementation plan & website pages overview
│   ├── implementation/               # Product execution specs & implementation report
│   ├── quality-assurance/            # QA & browser verification report
│   ├── rebranding/                   # Rebranding report & verified UI screenshots/
│   └── reference/                    # Archived reference documentation
├── scripts/                          # 16 PySpark Bronze/Silver/Gold ingestion & audit scripts
├── notebooks/                        # Historical EDA & feature engineering notebooks
├── gold/                             # Hourly Gold Parquet output
├── Task 1/                           # Phase 1 deliverable archive
├── Task 2/                           # Phase 2 canonical hourly history Parquet & notebooks
├── v2/
│   ├── analytics/                    # EDA builders & precomputed CSV/Parquet analytics tables
│   ├── comparison/                   # Frozen selection.json, scores.csv, representative cases.csv
│   ├── config/                       # Approved scientific protocol (protocol.json)
│   ├── data/                         # Derived modeling tables, origins.csv & ERA5 weather extract
│   ├── data_prep/                    # Feature/origin builders & weather enrichment scripts
│   ├── docs/                         # Findings, weather report, acceptance, operations guide
│   ├── features/                     # Feature dictionary & availability rules
│   ├── ml/                           # Ridge & XGBoost notebooks, pipelines, reload checks, tests
│   ├── models/                       # Persisted pretest model bundles
│   ├── out/                          # Prediction ledgers, metrics, fits, and local/global XAI
│   ├── statistical/                  # ARIMA, SARIMAX & benchmark notebooks, pipelines, tests
│   └── web/
│       ├── backend/                  # Express 5 + TypeScript artifact-serving API & OpenAPI spec
│       ├── frontend/                 # React 19 + Vite 6 dual-mode web application
│       ├── fixtures/                 # Synthetic fixture payload for dev/test mode
│       ├── UI_Assets/                # Brand logos, icons, and atmospheric backgrounds
│       └── start-local.js            # Local helper to launch analytics API + Vite frontend
├── .gitattributes                    # LF line-ending lock for frozen selection.json
├── .gitignore                        # Repository tracking allowlist & ignore rules
├── requirements.txt                  # Root Python data engineering & notebook dependencies
└── README.md
```

</details>

## Installation & Usage

### Prerequisites

- **Node.js** `>= 20.0.0` and **npm** (required for the Express backend and React frontend; enforced in `v2/web/backend/package.json`).
- **Python 3** (optional; required only for running statistical/ML pipelines and `pytest` suites—modeling dependencies were tested on Python `3.14.6`).

### 1. Clone & Install Web Dependencies

```bash
git clone https://github.com/nouramaherelamin/London-Energy-Forecasting.git
cd London-Energy-Forecasting
```

Install and compile the Express backend, then install the React frontend:

```bash
# From the repository root
cd v2/web/backend
npm ci
npm run build

cd ../frontend
npm ci
```

*(Optional — Python Modeling & Tests)* From the repository root, install pinned Python dependencies inside a virtual environment:

```bash
pip install -r v2/statistical/requirements.txt
pip install -r v2/ml/requirements.txt
```

### 2. Run the Application (Release Mode — Recommended)

Keep the original repository-relative paths intact so the backend can verify all 43 artifacts registered in [`v2/docs/consumer_artifact_manifest.json`](v2/docs/consumer_artifact_manifest.json).

**Terminal 1 — Start the Release API (`v2/web/backend`):**

```bash
cd v2/web/backend
npm run start:release
```

**Terminal 2 — Start the React Frontend (`v2/web/frontend`, from the repository root):**

```bash
cd v2/web/frontend
npm run dev
```

- **Web Application:** [http://localhost:5173](http://localhost:5173)
- **API Readiness Check:** [http://localhost:4000/api/health](http://localhost:4000/api/health)

### 3. API Serving Modes

| Mode | Command (from `v2/web/backend`) | Data Served |
|---|---|---|
| **Release** *(Recommended)* | `npm run start:release` (`DATA_MODE=release`) | All 43 SHA-256-verified historical artifacts for Campaign Planner, Forecast Lab, Analytics, Model Performance, and XAI. |
| **Analytics** | `npm run start:analytics` (`DATA_MODE=analytics`) | Precomputed historical EDA tables only (`v2/web/start-local.js` launches this mode together with Vite). |
| **Fixture** | `npm start` (`DATA_MODE` unset) | Synthetic development fixture (`v2/web/fixtures/product.json`) for UI/API development; displays a synthetic-mode warning banner. |

### 4. Verification & Tests

- **Backend build & test suite (79 tests):** `cd v2/web/backend && npm test`
- **Frontend type-check & production build:** `cd v2/web/frontend && npm run build`
- **Frontend unit tests:** `cd v2/web/frontend && npm run test:unit`
- **Frontend E2E tests** *(requires built backend, release artifacts, and Chromium/Edge)*: `cd v2/web/frontend && npm run test:e2e`
- **Python statistical & ML tests:** `python -m pytest -v v2/statistical/tests v2/ml/tests`

### 5. Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `DATA_MODE` | *(unset → `fixture`)* | Selects backend serving mode: `release`, `analytics`, or `fixture`. |
| `PORT` | `4000` | Port used by the Express backend server. |
| `VITE_API_PROXY` | `http://localhost:4000` | Backend base URL proxied by Vite for `/api` requests. |
| `CHROME_BIN` / `API_BASE_URL` | *(auto)* | Optional browser binary and API base URL overrides for `npm run test:e2e`. |

## Results & Evaluation

All seven methods were evaluated on the identical final historical test window (**`2013-09-01` to `2014-02-28`**, **`180` midnight origins**, **`4,320` hourly observations**) from [`v2/comparison/scores.csv`](v2/comparison/scores.csv) and [`v2/docs/findings.md`](v2/docs/findings.md).

> **Historical Exposure Disclosure:** This final test window was previously examined in V1 and serves as historical replay evidence rather than a genuinely unseen prospective holdout.

### Final Historical Test Leaderboard (`4,320` hours)

| Rank | Method | Type | Configuration | MAE (kWh) | RMSE (kWh) | Bias (kWh) | R² | Skill vs. Weekly |
|---:|---|---|---|---:|---:|---:|---:|---:|
| **1** | **XGBoost** *(frozen leader)* | Trained Model | `xgb_cal_int_lag_hist_default` | **0.016501** | **0.024626** | +0.001926 | **0.974217** | **+30.02%** |
| **2** | **SARIMAX** | Trained Model | `sarimax_lag168` | 0.018827 | 0.028612 | +0.000538 | 0.965196 | +20.16% |
| **3** | **Ridge Regression** | Trained Model | `ridge_cal_int_lag_hist_a0p1` | 0.019305 | 0.027804 | −0.004816 | 0.967133 | +18.13% |
| **4** | **Weekly Naive** *(benchmark leader)* | Benchmark | `rule_v1` | 0.023580 | 0.035091 | −0.004334 | 0.947650 | 0.00% |
| **5** | **Yesterday Naive** | Benchmark | `rule_v1` | 0.024478 | 0.039530 | −0.000562 | 0.933568 | −3.81% |
| **6** | **Four-Week Mean** | Benchmark | `rule_v1` | 0.027476 | 0.039463 | −0.012724 | 0.933792 | −16.52% |
| **7** | **ARIMA** | Trained Model | `arima_101` | 0.116570 | 0.149529 | −0.043197 | 0.049437 | −394.35% |

**Metric Interpretation:**
- **MAE & RMSE (`kWh per complete home-hour`, lower is better):** Average absolute error and root-mean-squared error (penalizing larger peak misses).
- **Bias (`kWh`, closer to `0` is better):** Mean signed error (`prediction − actual`); positive values indicate slight over-prediction.
- **R² (higher is better):** Continuous regression variance explained (`1 − SSE / SST`), not classification accuracy.
- **Skill vs. Weekly (`1 − MAE_method / MAE_weekly`):** Relative MAE reduction over the strongest deterministic baseline (`Weekly Naive`).

**Key Verified Takeaways:**

- **Leading Trained Model (`XGBoost`):** Reduced MAE by **`30.02%`** and RMSE by **`29.82%`** relative to `Weekly Naive`, winning `125` of `180` test days (`69.4%`) and ranking #1 in all six test months.
- **Horizon Complementarity:** `SARIMAX` ranked #1 at the earliest leads (`h=1` `00:00`: `0.006170`, `h=2` `01:00`: `0.008664`) by conditioning directly on the prior `23:00` observation via Kalman filtering, while `XGBoost` led at `17` of `24` horizons.
- **Feature Engineering Dominance:** Adding admissible pre-origin lags and history summaries reduced final test MAE by `−76.87%` for Ridge, `−52.95%` for XGBoost, and `−21.53%` for SARIMAX compared to calendar-only baselines.
- **Peak-Campaign Coverage:** Across `180` test days with a 2-hour campaign window, `XGBoost` and `Ridge` covered the daily peak hour on `179/180` days (`99.4%`), compared to `176/180` (`97.8%`) for `Same day last week` and `175/180` (`97.2%`) for fixed `18:00–20:00` hours.

## Limitations & Future Improvements

**Current Limitations**

- **Historical Exposure:** The final test window (`2013-09-01` to `2014-02-28`) was previously examined in V1; results represent historical replay evidence rather than a genuinely unseen holdout.
- **Panel Scope & Clock Convention:** Metrics reflect average demand per complete participating trial household (not city-wide London grid demand), and meter timestamps are timezone-naive (`assumed_gmt`).
- **No Weather Predictors:** Realized ERA5 weather is restricted to retrospective analytics to avoid leakage; historical numerical weather prediction (NWP) forecasts issued at midnight were not available.
- **Subgroup & Pipeline Dependencies:** On Mondays (`624`h), `SARIMAX` (`0.019646`) and `Weekly` (`0.020356`) outperformed `XGBoost` (`0.021374`). Final-stage training runners also depend on existing CV and validation ledgers.

**Potential Improvements**

- Integrate archived midnight-issued weather forecasts (NWP) to test whether leakage-free temperature forecasts further reduce winter and transition-day errors.
- Add probabilistic forecasting (quantile regression or conformal prediction intervals) to quantify peak-hour uncertainty in the Campaign Planner.
- Investigate Monday-transition lag carryover through controlled feature ablations and holiday/day-type indicators.
- Provide a unified root `docker-compose.yml` to launch both the release-mode Express API and built React frontend in a single command.

---

## Author & Contact

<div align="center">

<strong>Noura Maher Elamin</strong>
&nbsp; | &nbsp;
<a href="https://www.linkedin.com/in/nouramaherelamin/" style="text-decoration:none;">
<img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
</a>
&nbsp;
<a href="https://github.com/nouramaherelamin" style="text-decoration:none;">
<img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" />
</a>

</div>
