# LinkedIn Project Entry — Hindcast London (London Energy Forecasting)

> **Usage Note:** Copy-ready fields for the LinkedIn **Projects** section. Items marked `[Confirm]` require owner verification before publishing.

---

## Project Name

**Hindcast London — Household Electricity Forecasting & Explainable Analytics Platform**

---

## Project Description (Copy-Ready for LinkedIn)

Hindcast London is an end-to-end time-series forecasting, historical analytics, and explainable AI platform built on the Low Carbon London smart-meter trial dataset (~168 million half-hourly readings across 5,561 participating households).

The project addresses a common failure mode in energy forecasting evaluations: data leakage from future weather, inconsistent forecast horizons, and opaque black-box predictions that cannot be translated into operational peak-shifting decisions. Under a locked scientific protocol (`v2/config/protocol.json`), the platform evaluates seven forecasting methods—four trained statistical and machine learning models (`XGBoost`, `SARIMAX`, `Ridge Regression`, `ARIMA`) and three deterministic benchmarks (`Weekly`, `Yesterday`, `Four-Week Mean`)—on 392 eligible midnight origins across 5-fold expanding-window cross-validation, validation, and a 180-day final historical test (`4,320` hourly observations).

On the final historical test window, the validation-selected `XGBoost` model achieved `0.016501` kWh/home-hour MAE (`+30.02%` skill vs. `Weekly` naive, outperforming `Weekly` on `125/180` days), while `SARIMAX` led at the earliest post-origin leads (`h=1..2`, `+20.16%` overall skill) via state-space Kalman filtering. All predictions, scores, and 37,632 blind-safe local explainability keys are verified via SHA-256 manifest checks and served with zero runtime retraining through an Express + TypeScript REST API to a dual-mode React web application featuring an interactive **Campaign Planner** and eight **Advanced Mode** analytical workspaces.

*(Scope note: Results replay historical trial observations for participating households and do not estimate live or London-wide grid demand.)*

---

## Technologies Used

- **Languages:** Python 3, TypeScript, JavaScript (ESM)
- **Statistical & ML Modeling:** `statsmodels` (ARIMA, SARIMAX), `scikit-learn` (Ridge Regression), `xgboost`, SciPy, Joblib
- **Data Engineering & Analytics:** PySpark, Pandas, NumPy, PyArrow, Parquet
- **Backend & API:** Node.js, Express 5, `hyparquet`, OpenAPI 3, CORS
- **Frontend & Visualization:** React 19, Vite 6, React Router 7, Lucide React, Custom SVG Charts, Matplotlib, Seaborn, Jupyter Notebooks
- **Testing & Containerization:** `pytest`, Node.js Test Runner (`node --test`), Docker, Docker Compose

---

## Key Features (Implemented)

- **Dual-Mode Web Application:** Streamlined **Campaign Planner** for selecting 1–4 hour peak-shifting windows with light/dark themes, plus **Advanced Mode** with eight workspaces (`Overview`, `Energy Analytics`, `Forecast Lab`, `Model Performance`, `Explainable AI`, `Data Engineering`, `Methodology`, `Contributors`).
- **Blind Pre-Reveal 24-Hour Replay:** Replay any of 392 eligible historical midnight origins (`2013-02-01` to `2014-02-27`), compare methods side-by-side, and reveal observed demand on demand.
- **Frozen Multi-Family Forecasting Protocol:** Compares `XGBoost`, `SARIMAX`, `Ridge`, `ARIMA`, `Weekly`, `Yesterday`, and `Four-Week Mean` on identical scoring spines with leakage-free pre-origin features.
- **Blind-Safe Model-Specific Explainable AI:** Decomposes hourly forecasts across 37,632 verified local keys (exact TreeSHAP for XGBoost, linear contributions for Ridge, state/exogenous components for SARIMAX) and deterministic benchmark rules.
- **Fail-Closed Artifact-Serving API:** Express + TypeScript backend verifying 43 SHA-256-locked Parquet/CSV release artifacts at startup across `release`, `analytics`, and `fixture` modes.

*(Future / Planned — not yet implemented: archived midnight-issued NWP weather forecasts, probabilistic prediction intervals, and unified full-stack Docker Compose deployment.)*

---

## My Contributions (Noura Maher Elamin)

Verified from the project codebase (`v2/statistical/`, `v2/out/stat/`, `v2/out/benchmarks/`, `v2/web/frontend/`) and scientific findings documentation:

- Designed and implemented the statistical time-series modeling pipeline (`ARIMA` and `SARIMAX` with state-space Kalman filtering and `y_lag168` + weekend-hour exogenous inputs) and all three deterministic forecasting benchmarks (`Weekly`, `Yesterday`, `Four-Week Mean`).
- Built reproducible modeling notebooks (`01_ARIMA.ipynb`, `02_SARIMAX.ipynb`, `03_Benchmarks.ipynb`, `04_Statistical_XAI_and_Verification.ipynb`), evaluation contracts (`stat_contracts.py`), cold-reload model verification (`reload_check.py`), statistical XAI ledgers, and `pytest` foundation tests.
- Contributed to the React + TypeScript frontend interface (`v2/web/frontend/`), supporting interactive forecast visualization and workspace user experience.

---

## Skills (LinkedIn Tags)

- Time Series Forecasting
- Statistical Modeling
- SARIMAX / ARIMA
- Machine Learning
- Explainable AI (XAI)
- Python
- TypeScript
- React.js
- Data Engineering
- Apache PySpark
- Express.js
- Model Evaluation

---

## Project URL & Live Demo

- **Project URL (Verified in Source Code):** `https://github.com/ahmed-mohamed-ref3at/London-Energy-Forecasting`
- **Personal Portfolio Fork / Copy `[Confirm]`:** `https://github.com/nouramaherelamin/London-Energy-Forecasting` *(confirm if published under personal account)*
- **Live Demo:** None verified in repository *(runs locally via Express API on `:4000` and Vite React app on `:5173`)*.

---

## Media Recommendations (Verified Existing Assets)

Attach up to 4 high-resolution visuals already verified in `docs/rebranding/screenshots/`:

1. **`docs/rebranding/screenshots/final-desktop-dark.png`** *(Primary Cover)* — Campaign Planner pre-reveal view showing midnight 24-hour XGBoost forecast and AI-suggested `18:00–20:00` peak window.
2. **`docs/rebranding/screenshots/final-result.png`** — Post-reveal evaluation comparing selected campaign hours against observed electricity demand and actual daily peak.
3. **`docs/rebranding/screenshots/after-compare.png`** — 180-day strategy comparison chart showing `99.4%` peak-hour coverage for XGBoost and Ridge vs. fixed schedules.
4. **`docs/rebranding/screenshots/after-advanced.png`** — Advanced Mode Explainable AI workspace showing blind-safe TreeSHAP decomposition and full 8-workspace navigation.

---

## Project Dates

- **Observed Artifact / Report Dates in Repository:** December 2026 *(e.g., `2026-12-06` protocol approval through `2026-12-19` QA/rebranding reports)*.
- **LinkedIn Start / End Dates `[Confirm]`:** `[Confirm actual project start month/year – completion month/year]`

---

## Contributors & Mentorship (Verified)

- **Ahmed Mohamed Refaat** — Team Leader, Scientific Review & Integration
- **Noura Maher Elamin** — Statistical Modeling, Forecasting Benchmarks & Frontend
- **Bishoy Ashraf** — Machine Learning & Unified Model Comparison
- **Joyce George** — Full-Stack Development
- **Youssef Wael Mahmoud** — Data Preparation, Analytics & Feature Engineering
- **Mohamed Hemdan** — Teaching Assistant & Project Mentor *(AI Engineer at Blitz Armada)*
