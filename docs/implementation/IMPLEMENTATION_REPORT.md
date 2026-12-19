# Hindcast London — Smarter Energy Campaigns
## Implementation Report (`IMPLEMENTATION_REPORT.md`)

**Date:** December 19, 2026  
**Authoritative Specification:** `Hindcast_London_Technical_Execution.md` (v1.0)  
**Verified Release:** `a4-final-v2` (Protocol `2.0`, 43 SHA-256-verified consumer artifacts, `synthetic: false`)

---

## 1. Summary of Implemented Functionality

Standard Mode of Hindcast London has been evolved from the legacy three-tab Peak Replay interface into the approved two-page **Smarter Energy Campaigns** decision-support application while keeping Advanced Mode and all existing scientific artifacts and `/api/*` contracts intact:

1. **Two-Page Standard Mode Architecture & Navigation**:
   - **Campaign Planner (`/`)** and **Performance (`/performance`)**, plus an accessible **How it works** modal dialog returning focus to its trigger on close and an **Advanced Mode** switch (`/advanced`).
   - Legacy URLs `/patterns` and `/log` redirect seamlessly to `/?day=...&week=1` (auto-expanding the integrated past-week view) and `/performance?day=...`.
   - `PlannerSessionProvider` mounted above `<Routes>` preserves the active simulation date, draft choices, and active reveal state across navigation to `/performance`, `/xai`, and `/methods`, while fresh reloads, date changes, and **Replay** actions from `My Decisions` always start blind.
2. **Campaign Planner (`/`)**:
   - Compact **Smarter Energy Campaigns** header (preserving subtle London River visual identity without pushing controls below the desktop fold) and permanent simulation badge (`Historical simulation · London smart meter trial`) with date navigation and random-day selector.
   - **Three essential summary indicators only**: **Expected peak**, **Suggested hours** (switches coherently to **Campaign status: No campaign** when skipping), and **Compared with recent days** (30-day pre-origin complete-day historical percentile with on-demand calculation details).
   - **Interactive 24-hour demand chart (`DemandChart.tsx`)**: clear blue forecast line (solid pre-reveal, dashed post-reveal), deep navy solid actual demand line post-reveal, peak markers, calm teal selected-window shading, distinct dashed blue suggested-window outline on manual override, click and roving-tabindex keyboard arrow/Enter selection, and an accessible 24-hour values table (strictly 2 columns pre-reveal, 3 columns post-reveal).
   - **Human-owned campaign controls**: explicit choice among **Awareness Campaign**, **Incentive Campaign**, and **No Campaign** with **zero implicit pre-selection or campaign-type recommendation**; 1–4h duration selector auto-filling the highest-sum forecast window; manual override with pre-reveal forecast share comparison and **Use suggested hours** restore button; preserved manual timing when switching between Awareness and Incentive; complete hiding of timing, chart window shading, and window XAI when **No Campaign** is selected; optional decision notes; snapshot-on-click blind reveal with duplicate-submission protection.
   - **Post-reveal historical evaluation**: replaces planning controls in place with selected hours, actual peak hour and value, best actual same-duration window, peak coverage status, demand coverage `%`, constructive timing feedback, and **Try another day** / **Review performance** actions. For **No Campaign**, records actual peak and its 30-day historical percentile with zero pass/fail judgment.
   - **Option C Explainable AI (`Why these hours?`)**: visible plain-English timing + driver summary tied to the suggested window, separate manual-selection comparison when overridden, expandable **See what’s influencing this forecast** panel showing up to three non-negligible signed drivers (`Raised the forecast` / `Lowered the forecast`) with model-faithful plain-English wording, honest fallback when unavailable/mismatched, and **Explore the technical explanation** deep link to Advanced Mode `/xai`.
   - **Integrated Previous-Week Insights (`What happened last week?`)**: visible concise summary (most common peak hour, average peak demand, and—for timed campaigns—recent peaks inside selected hours) plus expandable **Explore the past week** 7×24 interactive heatmap and table strictly from the 7 calendar days prior to the simulation date.
   - **Compact Social Impact section (`Small changes. Collective impact.`)**: concise, non-quantitative framing for **Households**, **Energy providers**, and **Communities**.
3. **Performance (`/performance`)**:
   - **My Decisions tab**: exactly four summary KPI cards (**Days reviewed**, **Campaigns planned**, **Peaks covered**, **Average demand coverage**, displaying `—` rather than `0%` when zero evaluable campaigns exist), personal fixed-schedule comparison scoped explicitly to logged decisions of matching duration, campaign type & result filters, backward-compatible legacy decision migration without fabricating campaign types, local-storage fallback session warning, per-day **Replay** links, and enhanced **Export all CSV**.
   - **Compare Strategies tab (`Would the same hours work every day?`)**: evaluates all five approved pre-reveal strategies (**Fixed hours**, **Best historical fixed hours**, **Same day last week**, **Ridge forecast**, **XGBoost forecast**) across durations `1–4 hr` on the **180 aligned historical test days** (`1 Sep 2013 – 27 Feb 2014`, 4,320 hours), with horizontal peak-capture bar chart, full metrics table, dynamic factual summary reporting observed percentage-point differences, and on-demand methodology disclosure.

---

## 2. Exact Files Created, Modified, and Reused

### Created Files
- `TECHNICAL_IMPLEMENTATION_PLAN.md` — Phase 0 repository audit and Phase 1 architectural blueprint.
- `v2/web/backend/src/plannerService.ts` — Blind-safe `/api/planner/day` payload builder (30-day prior complete daily peaks, 168h history, 24h reconciled local XGBoost TreeSHAP) and cached `/api/planner/strategies` 180-day 5-strategy evaluator with 62-day validation-frozen fixed schedule selection.
- `v2/web/backend/tests/planner.test.ts` — Release-mode backend integration tests for `/api/planner/day` blindness, 30-day bounds, XAI reconciliation, and `/api/planner/strategies` 180-day alignment and sample-day verification.
- `v2/web/frontend/src/context/PlannerSessionContext.tsx` — Persistent session draft, in-memory reveal snapshot across navigation, and backward-compatible `localStorage` decision log state.
- `v2/web/frontend/src/PerformanceView.tsx` — Performance page implementing **My Decisions** and **Compare Strategies** tabs.
- `v2/web/frontend/tests/planner-logic.test.mjs` — Pure unit test suite for shared window, percentile, past-week, `No Campaign`, legacy migration, CSV export, and signed Option C XAI logic.
- `IMPLEMENTATION_REPORT.md` & `QA_REPORT.md` — Final technical delivery and QA reports.

### Modified Files
- `v2/web/backend/src/app.ts` — Registered `GET /api/planner/day` and `GET /api/planner/strategies` (`requireReleaseOnly`) without altering any existing `/api/*` endpoint.
- `v2/web/frontend/index.html` — Updated page `<title>` to `Hindcast London | Smarter Energy Campaigns` and theme color `#0f766e`.
- `v2/web/frontend/src/types/api.ts` — Added TypeScript contracts for `PlannerDayData` and `PlannerStrategiesData`.
- `v2/web/frontend/src/api/client.ts` — Added `fetchPlannerDay` and `fetchPlannerStrategies`.
- `v2/web/frontend/src/plan.ts` — Expanded into the shared calculation, percentile, past-week, Option C XAI aggregation, decision evaluation, legacy migration, and CSV export engine.
- `v2/web/frontend/src/App.tsx` — Mounted `PlannerSessionProvider`, configured `/` and `/performance`, added `/patterns` and `/log` legacy redirects, and preserved `*` lazy-loaded `<Advanced />`.
- `v2/web/frontend/src/DemandChart.tsx` — Upgraded visual encoding, suggested-window dashed overlay, keyboard roving-tabindex navigation, post-reveal peak snap, and blind/revealed 24h table.
- `v2/web/frontend/src/Studio.tsx` — Refactored Standard Mode shell, 2-page nav, accessible **How it works** dialog, Campaign Planner workflow, Option C XAI, integrated Past Week disclosure, and Social Impact card.
- `v2/web/frontend/src/studio.css` — Implemented the light-navy-blue-teal visual design system, balanced 65%/35% desktop grid, responsive breakpoints (`1440`, `1366`, `1024`, `768`, `390`, `320`), focus indicators, and `prefers-reduced-motion: reduce`.
- `v2/web/frontend/src/pages/XaiPage.tsx` — Made the `returnTo` back-link label context-aware (`← Back to Campaign Planner` when returning from Standard Mode, preserving `← Back to Forecast Lab` for Advanced Mode).
- `v2/web/frontend/src/Advanced.tsx` — Updated 404 fallback CTA text to `Return to Campaign Planner`.
- `v2/web/frontend/package.json` — Added `test:unit` script running all frontend unit tests.
- `v2/web/frontend/tests/functional-release.test.mjs` — Preserved all C01–C10 Advanced Mode E2E tests untouched and replaced legacy Peak Replay tests with 3 comprehensive Standard Mode functional, responsive, and legacy-migration E2E tests.

### Reused Unchanged Components & Artifacts
- All 43 SHA-256-verified artifacts under `v2/docs/consumer_artifact_manifest.json`, `v2/config/protocol.json`, `v2/comparison/selection.json`, `v2/features/dictionary.csv`, and `v2/out/**`.
- Backend `releaseLoader.ts`, `analyticsLoader.ts`, `analyticsQuery.ts`, `loader.ts`, `validators.ts`, `csv.ts`, and all 14 pre-existing `/api/*` endpoints.
- Advanced Mode shell (`components/Layout.tsx`, `pages/LandingPage.tsx`, `OverviewPage.tsx`, `AnalyticsPage.tsx`, `ForecastPage.tsx`, `ModelsPage.tsx`, `EngineeringPage.tsx`, `MethodsPage.tsx`, `ContributorsPage.tsx`, `components/XaiWaterfallChart.tsx`, `components/eda/*`).
- Standard Mode `River.tsx` SVG and `context/ReleaseContext.tsx`.

---

## 3. Architecture Decisions & Backend API Changes

1. **Preserving Existing API Contracts**: Existing backend tests strictly assert `Object.keys` on `/api/forecast` pre-reveal points (`["h", "target_ts", "y_pred"]`) and `/api/xai`. Adding two dedicated read-only release endpoints (`GET /api/planner/day` and `GET /api/planner/strategies`) kept all 77 baseline backend tests passing without modification while enabling 30-day historical peaks, race-free 24h local XAI switching, and precomputed 180-day strategy comparisons.
2. **Pre-Reveal Blindness Boundary**: `GET /api/planner/day` sets `X-Reveal-State: pre_reveal` and never serializes `y_true`, `signed_error`, `daily_mae`, `homes_complete`, or `post_reveal_context`. Revealing actual demand invokes existing `GET /api/forecast?origin=...&method_id=xgboost&reveal=true` (`Cache-Control: private, no-store`, `X-Reveal-State: post_reveal`).
3. **Zero-Retraining Cached Evaluation**: `getPlannerStrategiesPayload(store)` computes the 62-day validation freeze and 180-day test evaluation deterministically in memory (~5 ms) directly from verified primary series and caches the immutable result in a `WeakMap<ReleaseStore, PlannerStrategiesPayload>`.

---

## 4. Mathematical Definitions & Historical Percentile Methodology

- **Units**: Average electricity demand in **kWh per participating household with complete readings in that hour** on the recorded trial clock (`00:00`..`23:00`, no local device timezone shifting).
- **End-Exclusive Windows (`d in {1, 2, 3, 4}`, `s in {0 .. 24 - d}`)**:
  - `sumWindow(x, s, d) = sum(x[s .. s + d - 1])`; e.g., `18:00–20:00` covers hours `18` and `19`, while a peak at `20:00` is outside. Windows ending at `24:00` are valid without crossing midnight.
  - `suggestedStart = argmax_s sumWindow(forecast, s, d)` and `bestActualStart = argmax_s sumWindow(observed, s, d)`, breaking ties deterministically to the **earliest start hour**.
  - `peakHour(x) = argmax_h x[h]`, breaking ties deterministically to the **earliest hour**.
  - `peakIncluded = (selectedStart <= peakHour(observed) < selectedStart + d)`.
  - `forecastShare = 100 * sumWindow(forecast, selectedStart, d) / sumWindow(forecast, suggestedStart, d)` (`null` / `"Unavailable"` when denominator `<= 0` or invalid).
  - `demandCoverage = 100 * sumWindow(observed, selectedStart, d) / sumWindow(observed, bestActualStart, d)` (`null` / `"Unavailable"` when any hour is missing or denominator `<= 0`; never substitutes `0`).
  - Full IEEE-754 floating-point precision is used throughout; values are rounded only on display.
- **Historical Percentile (`[origin - 30 days, origin)`)**:
  - Uses complete 24-hour days strictly preceding `origin` from canonical `baseByTs` (verified `30/30` complete prior days across all 392 eligible origins).
  - Strict inequality `historicalPercentile = 100 * count(previousDailyPeaks < targetPeak) / count(previousDailyPeaks)` matches `"Higher than X% of recent daily peaks"`.
  - Excludes target-day actuals and future observations. If fewer than 7 complete prior days are available, hides the percentage with an honest explanation. Never mapped to Low/Medium/High/Grid Risk tiers.

---

## 5. Human-Centered Explainable AI Implementation (Option C)

- Verified against `v2/features/dictionary.csv` and `localXaiComponentTemplates.xgboost`: all **15 active XGBoost features** (the 3 blocked weather features are excluded by protocol) map exhaustively and disjointly to **7 approved plain-English business groups**:
  - `y_lag24` → **Yesterday’s electricity use**
  - `y_lag168` → **Last week’s electricity use**
  - `hour_sin`, `hour_cos` → **Time of day**
  - `dow_sin`, `dow_cos` → **Day of the week**
  - `is_weekend`, `weekend_hour_sin`, `weekend_hour_cos` → **Weekend patterns**
  - `month_sin`, `month_cos` → **Seasonal patterns**
  - `y_lag48`, `y_samehour_4w`, `y_prevday_mean`, `y_prevday_max` → **Recent consumption trends**
- For the suggested window `[s*, s* + d)`, `buildSuggestedWindowExplanation()` sums `base` once per hour and signed feature contributions across all `d` hours, verifies `|windowBase + sum(groupNets) - sum(forecast)| <= d * tol * 1.5` (`tol = 1e-5`), drops negligible groups (`|net| < 1e-4` kWh), ranks by `|net|` (fixed priority tie-break), selects up to 3 drivers, labels direction strictly from sign (`Raised the forecast` vs. `Lowered the forecast`), and generates deterministic plain-English sentences without raw SHAP values, column names, or fabricated behavioral/weather causality.
- Missing, unaligned, or unknown-feature XAI payloads preserve the Level-1 arithmetic explanation and show `"Detailed forecast drivers are unavailable for this day."`
- **Explore the technical explanation** deep-links to `/xai?scope=local&method_id=xgboost&origin=...&h=<peakHorizonInSuggestedWindow>&returnTo=...` without revealing actuals and returns cleanly to Campaign Planner with the active state preserved.

---

## 6. Actual Computed 180-Day Strategy Comparison Results

- **Historical Test Period**: **180 shared daily midnight origins** (**4,320 hours**), `2013-09-01` through `2014-02-27` inclusive. All series (`weekly` = `rule_v1`, `ridge` = `ridge_cal_int_lag_hist_a0p1`, `xgboost` = `xgb_cal_int_lag_hist_default`, and observed `y_true`) verified 100% aligned (`4,320/4,320` finite hours, `|y_true_A - y_true_B| <= 1e-10`, and `weekly` reconciled against `baseByTs[t - 168h]`). *Disclosure: this test period was previously exposed in V1 and is not an unseen holdout.*
- **Validation-Frozen Fixed Schedule Selection**: Selected strictly on the **62 validation days** (`2013-07-01` through `2013-08-31`, 1,488 hours) prior to test evaluation by maximizing (1) validation peak capture rate, (2) validation average demand coverage, (3) earliest start hour:
  - **1 hr**: Frozen at `20:00–21:00` (Val: 30/62 = `48.4%`, `98.4%` avg coverage)
  - **2 hr**: Frozen at `20:00–22:00` (Val: 58/62 = `93.5%`, `99.4%` avg coverage)
  - **3 hr**: Frozen at `19:00–22:00` (Val: 61/62 = `98.4%`, `99.9%` avg coverage)
  - **4 hr**: Frozen at `18:00–22:00` (Val: 62/62 = `100.0%`, `100.0%` avg coverage)

### Observed 180-Day Historical Test Performance (`1 Sep 2013 – 27 Feb 2014`)

| Duration | Strategy | Window / Rule | Captured Peaks | Missed Peaks | Peak Capture Rate | Avg. Demand Coverage |
|---|---|---|---:|---:|---:|---:|
| **1 hour** | Fixed hours (example `18:00`) | Fixed `18:00–19:00` | 57 / 180 | 123 | 31.7% | 97.2% |
| **1 hour** | Fixed hours (example `19:00`) | Fixed `19:00–20:00` | 118 / 180 | 62 | 65.6% | 99.2% |
| **1 hour** | Best historical fixed hours | Validation-frozen `20:00–21:00` | 4 / 180 | 176 | 2.2% | 94.0% |
| **1 hour** | Same day last week | Highest 1h `t - 168h` | 144 / 180 | 36 | 80.0% | 99.4% |
| **1 hour** | **Ridge forecast** | Highest 1h Ridge forecast | **148 / 180** | **32** | **82.2%** | **99.7%** |
| **1 hour** | XGBoost forecast | Highest 1h XGBoost forecast | 145 / 180 | 35 | 80.6% | 99.6% |
| **2 hours** | Fixed hours (default `18:00`) | Fixed `18:00–20:00` | 175 / 180 | 5 | 97.2% | 99.6% |
| **2 hours** | Fixed hours (example `17:00`) | Fixed `17:00–19:00` | 57 / 180 | 123 | 31.7% | 93.0% |
| **2 hours** | Best historical fixed hours | Validation-frozen `20:00–22:00` | 4 / 180 | 176 | 2.2% | 91.4% |
| **2 hours** | Same day last week | Highest 2h `t - 168h` | 176 / 180 | 4 | 97.8% | 99.6% |
| **2 hours** | **Ridge forecast** | Highest 2h Ridge forecast | **179 / 180** | **1** | **99.4%** | **99.8%** |
| **2 hours** | **XGBoost forecast** | Highest 2h XGBoost forecast | **179 / 180** | **1** | **99.4%** | **99.8%** |
| **3 hours** | Fixed hours (default `18:00`) | Fixed `18:00–21:00` | **179 / 180** | **1** | **99.4%** | 99.8% |
| **3 hours** | Best historical fixed hours | Validation-frozen `19:00–22:00` | 122 / 180 | 58 | 67.8% | 96.1% |
| **3 hours** | Same day last week | Highest 3h `t - 168h` | 178 / 180 | 2 | 98.9% | 99.6% |
| **3 hours** | **Ridge forecast** | Highest 3h Ridge forecast | **179 / 180** | **1** | **99.4%** | **99.9%** |
| **3 hours** | **XGBoost forecast** | Highest 3h XGBoost forecast | **179 / 180** | **1** | **99.4%** | 99.8% |
| **4 hours** | Fixed hours (default `18:00`) | Fixed `18:00–22:00` | **179 / 180** | **1** | **99.4%** | 99.2% |
| **4 hours** | **Best historical fixed hours** | Validation-frozen `18:00–22:00` | **179 / 180** | **1** | **99.4%** | 99.2% |
| **4 hours** | Same day last week | Highest 4h `t - 168h` | 178 / 180 | 2 | 98.9% | 99.6% |
| **4 hours** | **Ridge forecast** | Highest 4h Ridge forecast | **179 / 180** | **1** | **99.4%** | 99.8% |
| **4 hours** | **XGBoost forecast** | Highest 4h XGBoost forecast | **179 / 180** | **1** | **99.4%** | **99.8%** |

**Key Empirical Takeaway**: Because the 62-day validation window covers late-summer daylight (July–August 2013, evening peaks at `20:00–21:00`) while the 180-day test period covers autumn/winter (September 2013–February 2014, evening peaks shifting earlier to `18:00–19:00`), narrow summer-frozen fixed windows (`20:00–21:00` and `20:00–22:00`) degrade severely (`2.2%`) across seasons, whereas adaptive forecasts (**Ridge** and **XGBoost**) and **Same day last week** track the seasonal shift automatically. At **1 hour**, **Ridge forecast (`82.2%`) outperforms XGBoost (`80.6%`)** by `+1.7` percentage points; at **3–4 hours**, a winter-aligned fixed window (`18:00–21:00` / `18:00–22:00`) ties Ridge and XGBoost at `99.4%` (`179/180`), with forecast strategies retaining a slight demand-coverage edge (`99.8–99.9%` vs. `99.2%` at 4h). All results are displayed faithfully in the UI without biasing toward XGBoost.

---

## 7. Scientific Integrity, Backward Compatibility & Known Limitations

- **Scientific & Data Integrity Verified**:
  - Pre-reveal `/api/planner/day` payload contains zero `y_true`, `signed_error`, `daily_mae`, weather, or post-reveal household count fields.
  - Historical 30-day percentile and 7-day insights strictly exclude `date >= origin`.
  - `No Campaign` decisions count only toward `Days reviewed`, never toward `Campaigns planned`, `Peaks covered`, or `Average demand coverage`.
  - Copy consistently avoids conflating peak capture with load reduction, demand coverage with energy saved, or feature contributions with household causality; zero financial ROI or carbon-savings claims exist anywhere in the app.
- **Backward Compatibility**:
  - Legacy `localStorage` entries under `hindcast-decisions-v1-${release}` without `campaignType` are preserved as `campaignType: "legacy"`, displayed as `"Legacy replay (type not recorded)"`, and exported with an empty `Campaign type` CSV column (never fabricated).
  - Storage failures fall back cleanly to in-memory session state with an explicit CSV-export alert banner.
- **Known Limitations & Engineering Notes**:
  - **V1 Test Period Exposure**: The 180-day historical comparison window (`1 Sep 2013 – 27 Feb 2014`) was previously exposed in V1 and is explicitly disclosed as not an unseen future holdout.
  - **Seasonal Shift in Validation-Frozen Fixed Hours**: Per the specification's engineering proposal, `Best historical fixed hours` is selected solely on the 62-day July–August 2013 validation period; users can also test any winter-aligned fixed schedule interactively via the `Fixed hours` dropdown.
  - **Moderated Usability Timings**: The 10s / 30s / 60s usability targets are human-participant testing goals and require live observation with real first-time non-technical planners outside automated browser testing.
  - **Specification Deviations**: None. All engineering proposals (30-day complete-day percentile with `<7` fallback, earliest-start / earliest-hour tie-breaking, validation-frozen fixed schedule objective, enhanced CSV schema preserving legacy fields) aligned cleanly with the repository and were adopted verbatim.
