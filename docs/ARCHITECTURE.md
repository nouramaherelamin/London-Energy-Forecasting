# Hindcast London — System Architecture Documentation

This document details the technical architecture, module responsibilities, data lineage, serving contracts, and design decisions of **Hindcast London** (`London-Energy-Forecasting`).

---

## 1. System Overview

Hindcast London is a two-tier offline-modeling and online-serving energy forecasting platform built on the Low Carbon London smart-meter trial (`2011–2014`):

1. **Offline Data Engineering, Analytics & Modeling Tier (PySpark / Python):** Audits raw half-hourly smart-meter readings into Bronze, Silver, and Gold tables, enriches hourly history with realized ERA5 weather for retrospective EDA, constructs strictly pre-origin modeling features, trains and evaluates seven forecasting methods under a locked protocol, and emits cryptographically verifiable Parquet/CSV release artifacts.
2. **Online Artifact-Serving Web Platform (Node.js / Express + React / Vite):** Loads and SHA-256-verifies all 43 release artifacts at startup with zero runtime model retraining, exposes typed REST endpoints, and renders a dual-mode web application (**Campaign Planner** and **Advanced Mode**).

---

## 2. High-Level Component Architecture

```mermaid
flowchart TB
    subgraph SOURCES["External Historical Data Sources"]
        LCL["Low Carbon London Smart-Meter CSVs<br/>(5,561 households · ~168M readings)"]
        ERA5["Open-Meteo ERA5 Weather Archive<br/>(v2/data/raw_weather/source_extract.zip)"]
    end

    subgraph PIPELINE["Phase 1–2: Medallion & Feature Pipeline"]
        S1["scripts/01..16<br/>PySpark Bronze -> Silver -> Gold"]
        BASE["Task 2/eda_hourly_history.parquet<br/>(Canonical 19,864h target table · BASE)"]
        PREP["v2/data_prep/<br/>run_y1_y2_y3.py & build_features_and_origins.py"]
        ANA["v2/analytics/<br/>build_analytics.py & build_eda_diagnostics.py"]
    end

    subgraph MODELING["V2 Modeling & Evaluation Tier"]
        STAT["v2/statistical/<br/>ARIMA, SARIMAX, Weekly, Yesterday, Four-Week"]
        ML["v2/ml/<br/>Ridge Regression, XGBoost, Unified Comparison"]
        MANIFEST["v2/docs/consumer_artifact_manifest.json<br/>(43 SHA-256-locked release artifacts)"]
    end

    subgraph BACKEND["Express 5 + TypeScript Serving API (Port 4000)"]
        RL["releaseLoader.ts<br/>Manifest & SHA-256 Verification"]
        AL["analyticsLoader.ts & analyticsQuery.ts<br/>EDA Filter Matrix Engine"]
        PS["plannerService.ts<br/>Blind Day Replay & 180-Day Strategies"]
        APP["app.ts<br/>16 Typed REST Endpoints + CORS/Validation"]
    end

    subgraph FRONTEND["React 19 + Vite 6 Frontend (Port 5173)"]
        STUDIO["Standard Mode: Studio.tsx<br/>Campaign Planner & PerformanceView"]
        ADV["Advanced Mode: Advanced.tsx (Lazy)<br/>8 Scientific Workspaces"]
        CTX["Contexts: ReleaseContext, PlannerSessionContext, ThemeContext"]
    end

    LCL --> S1 --> BASE
    BASE --> PREP
    ERA5 --> PREP
    PREP --> ANA
    PREP --> STAT
    PREP --> ML
    ANA --> MANIFEST
    STAT --> MANIFEST
    ML --> MANIFEST
    BASE --> MANIFEST

    MANIFEST --> RL
    RL --> APP
    AL --> APP
    PS --> APP
    APP <-->|Vite /api Proxy| CTX
    CTX --> STUDIO
    CTX --> ADV
```

---

## 3. Module Responsibilities

### 3.1 Medallion Data Pipeline (`scripts/`, `gold/`, `Task 1/`, `Task 2/`)
- **`scripts/01_raw_data_audit.py` – `16_gold_forecasting_readiness_audit.py`:** PySpark ingestion, duplicate bucket auditing, DST/clock checks, household coverage profiling, cohort freezing, and hourly Gold aggregation.
- **Canonical Target (`Task 2/eda_hourly_history.parquet`):** Defines `avg_kwh_per_complete_home = energy_kwh_complete_homes / homes_complete` across `19,864` hourly rows (`827` complete 24-hour days). Timestamps remain timezone-naive (`assumed_gmt`).

### 3.2 V2 Data Prep & Retrospective Analytics (`v2/data_prep/`, `v2/analytics/`, `v2/features/`)
- **`v2/data_prep/run_y1_y2_y3.py`:** Joins canonical hourly energy with Open-Meteo ERA5 weather (`v2/data/derived/energy_weather_hourly.parquet`) strictly for retrospective analytics.
- **`v2/data_prep/build_features_and_origins.py`:** Produces `origins.csv` (`392` eligible midnight origins) and `model_rows.parquet` (`14,568` rows) using strictly admissible pre-origin lags (`y_lag24`, `y_lag48`, `y_lag168`), history summaries (`y_samehour_4w`, `y_prevday_mean`, `y_prevday_max`), and calendar/weekend-hour interactions.
- **`v2/analytics/`:** Precomputes `profiles.csv`, `days.parquet`, `coverage.csv`, `coverage_details.csv`, `weather_bins.csv`, `weather_assoc.csv`, `recurrence.csv`, `acf.csv`, and `weekday_heatmap.csv`.

### 3.3 Statistical, ML & Benchmark Modeling (`v2/statistical/`, `v2/ml/`, `v2/models/`, `v2/out/`, `v2/comparison/`)
- **`v2/config/protocol.json`:** Locks the 5-fold expanding-window CV (`2013-02-01` to `2013-07-01`), validation (`2013-07-01` to `2013-09-01`), and final historical test (`2013-09-01` to `2014-02-28`) windows.
- **`v2/statistical/`:** Runs `ARIMA`, `SARIMAX`, `Weekly`, `Yesterday`, and `Four-Week Mean`, generating `v2/out/stat/*`, `v2/out/benchmarks/*`, and model bundles under `v2/models/{arima,sarimax}/`.
- **`v2/ml/`:** Runs `Ridge Regression` and `XGBoost`, generating `v2/out/ml/*`, exact TreeSHAP attributions, model bundles under `v2/models/{ridge,xgboost}/`, and unified scoring (`v2/comparison/scores.csv`, `selection.json`, `cases.csv`).

### 3.4 Express Artifact-Serving API (`v2/web/backend/src/`)
- **`releaseLoader.ts`:** Loads `v2/docs/consumer_artifact_manifest.json`, verifies SHA-256 digests (supporting LF-locked binary/JSON files and registered LF/CRLF CSV/Markdown files), reads Parquet via `hyparquet`, and fails closed on any tamper or missing file.
- **`analyticsQuery.ts`:** Enforces the analytics filter matrix and serves precomputed EDA views.
- **`plannerService.ts`:** Computes blind pre-reveal midnight forecasts, 30-day prior peak percentiles, local XAI summaries, and 180-day strategy comparisons.
- **`app.ts`:** Exposes 16 REST endpoints documented in `v2/web/backend/openapi.yaml` across three runtime modes: `release`, `analytics`, and synthetic `fixture`.

### 3.5 Dual-Mode React Frontend (`v2/web/frontend/src/`)
- **Standard Mode (`Studio.tsx`, `DemandChart.tsx`, `PerformanceView.tsx`):** Default route (`/`, `/performance`) for peak-demand campaign planning, blind forecast reveal, browser-local decision logging, and 180-day strategy comparison.
- **Advanced Mode (`Advanced.tsx`, lazy-loaded):** Houses eight analytical workspaces (`OverviewPage`, `AnalyticsPage`, `ForecastPage`, `ModelsPage`, `XaiPage`, `EngineeringPage`, `MethodsPage`, `ContributorsPage`).

---

## 4. Runtime Request & Blind-Reveal Flow

```mermaid
sequenceDiagram
    participant U as User (Browser)
    participant FE as React Frontend (Vite :5173)
    participant API as Express API (:4000)
    participant RL as ReleaseStore (In-Memory Parquet/CSV)

    U->>FE: Open http://localhost:5173
    FE->>API: GET /api/meta & GET /api/methods
    API->>RL: Read verified release metadata
    API-->>FE: Release a4-final-v2, 392 origins, 7 methods
    U->>FE: Select historical date (e.g. 2013-02-01)
    FE->>API: GET /api/planner/day?origin=2013-02-01T00:00:00
    API->>RL: Fetch blind XGBoost 24h forecast + issue-time XAI
    API-->>FE: 24h forecast (observed demand strictly omitted)
    U->>FE: Choose campaign window & click "Reveal actual demand"
    FE->>API: GET /api/forecast?origin=...&method=xgboost&reveal=true
    API->>RL: Fetch observed hourly demand & errors
    API-->>FE: Observed 24h demand + peak evaluation
    FE->>U: Render actual vs. forecast chart & save decision locally
```

---

## 5. Key Architectural Design Decisions

1. **Zero-Retraining Artifact Serving:** All predictions, scores, and XAI attributions are precomputed offline and served from memory after SHA-256 verification. This guarantees reproducibility, sub-millisecond API responses, and exact consistency between scientific reports and the UI.
2. **Fail-Closed Manifest Integrity:** `releaseLoader.ts` refuses to serve release endpoints (`503`) if any of the 43 artifacts in `v2/docs/consumer_artifact_manifest.json` is missing, tampered, or fails schema/origin invariants.
3. **Strict Blind-Safe Isolation:** Pre-reveal endpoints (`/api/planner/day`, `/api/forecast` without `reveal=true`, `/api/xai`) never leak forecast-day actuals or realized future weather.
4. **Preserved Phase Boundaries:** `Task 1/`, `Task 2/`, `scripts/`, `gold/`, and `v2/` remain distinct top-level workstreams so historical deliverables and cryptographic artifact paths remain intact.
