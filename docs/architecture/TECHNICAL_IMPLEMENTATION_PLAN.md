# Hindcast London — Smarter Energy Campaigns
## Technical Implementation Plan (`TECHNICAL_IMPLEMENTATION_PLAN.md`)

**Authoritative Specification:** `Hindcast_London_Technical_Execution.md` (Version 1.0 · December 18, 2026)  
**Serving Release Verified:** `a4-final-v2` (`v2/docs/consumer_artifact_manifest.json`, 43 SHA-256-verified consumer artifacts, `synthetic: false`, Protocol `2.0`)

---

## 1. Current Architecture Summary

Hindcast London is a monorepo-style TypeScript full-stack application located under `v2/web/`:

- **Backend (`v2/web/backend`)**: Node.js (`>=20`) + Express (`^4.21.2`) serving read-only, SHA-256-verified frozen scientific ledgers in `DATA_MODE=release` (`src/server.ts`, `src/app.ts`, `src/releaseLoader.ts`, `src/analyticsLoader.ts`, `src/analyticsQuery.ts`, `src/validators.ts`, `src/types.ts`).
  - Loads 19,864 canonical hourly observations (`baseByTs` from `2011-11-23T09:00:00` to `2014-02-28T00:00:00`), 392 eligible midnight origins (`originCatalog`: 150 CV `2013-02-01`..`2013-06-30`, 62 Validation `2013-07-01`..`2013-08-31`, 180 Test `2013-09-01`..`2014-02-27`), primary prediction series across all 7 methods (`xgboost`, `ridge`, `sarimax`, `arima`, `weekly`, `yesterday`, `four_week`), and 37,632 verified primary local XAI keys (`localXaiByFullKey`).
  - Enforces strict pre-reveal blindness (`X-Reveal-State: pre_reveal`) on `/api/forecast` and `/api/forecast/compare` (`reveal=false`) and `/api/xai`.
- **Frontend (`v2/web/frontend`)**: React `18.3.1` + React Router `6.28.0` + Vite `5.4.11` + `lucide-react`.
  - **Standard Mode** (`src/Studio.tsx`, `src/DemandChart.tsx`, `src/plan.ts`, `src/River.tsx`, `src/studio.css`) currently implements a 3-route "Peak replay" experience (`/`, `/patterns`, `/log`).
  - **Advanced Mode** (`src/Advanced.tsx` lazy-loaded from `src/App.tsx`, `src/components/Layout.tsx`, and 9 pages under `src/pages/*`) provides `/advanced`, `/overview`, `/analytics`, `/forecast`, `/models`, `/xai`, `/engineering`, `/methods`, and `/contributors`.
- **Baseline Audit Verification (Executed Pre-Edit)**:
  - Git status: Workspace is an extracted directory without a `.git` folder; all existing files are preserved in place.
  - `v2/web/backend` `npm test`: **77/77 tests passed** (0 failures).
  - `v2/web/frontend` `npm run build`: **Passed** (`tsc --noEmit && vite build`).
  - `v2/web/frontend` `npm run test:analytics`: **4/4 passed**.
  - `v2/web/frontend` `node --test tests/model-performance-scale.test.mjs`: **3/3 passed**.
  - `v2/web/frontend` `npm run test:e2e`: **11/11 passed** (C01–C10 Advanced Mode + 2 legacy Standard Mode replay/layout tests).

---

## 2. Existing Functionality Assessment

| Capability | Current Status in Repo | Gap vs. Approved Specification |
|---|---|---|
| Standard Mode routing | 3 routes: `/` (Peak replay), `/patterns` (Past week), `/log` (Decision log) | Must become **2 primary pages**: `/` (**Campaign Planner**) and `/performance` (**Performance**), with legacy redirects for `/patterns` and `/log` preserving `?day=`. |
| Product header & identity | Large hero card `"Can you catch the peak?"` with `River` illustration | Must use compact **Smarter Energy Campaigns** header + permanent simulation badge & date bar so decision workspace appears immediately. |
| Summary strip | None (metrics scattered across cards below chart) | Must display **3 essential indicators only**: **Expected peak**, **Suggested hours**, and **Compared with recent days** (30-day pre-origin historical percentile). |
| Campaign types | None (implicitly assumes a timed shift request starting at `17:00`, `2 hr`) | Must require explicit user choice among **Awareness Campaign**, **Incentive Campaign**, or **No Campaign** (never pre-selected or recommended). |
| Timing recommendation | `busiest(forecast, length)` exists in `plan.ts`, but initial start is hardcoded to `17` | Must auto-fill `suggestedStart = argmax_s sumWindow(forecast, s, d)` for `d in 1..4`, show distinct suggested window reference when manually overridden, and provide **Use suggested hours**. |
| `No Campaign` workflow | Not supported | Must hide timing/window/XAI controls, allow blind reveal, log `No Campaign` without pass/fail judgment, show actual peak percentile against same 30-day reference, and exclude from timing metrics. |
| Historical percentile | Not implemented (`/api/forecast` only returns 168h history = 7 days) | Needs 30-calendar-day pre-origin complete-day daily peaks (`[origin - 30d, origin)`) from canonical `baseByTs`, using strict `<` inequality and `< 7` complete-day fallback. |
| Standard Mode XAI | None (only Advanced Mode `/xai` exists) | Must implement **Option C** (`"Why these hours?"`): Level-1 sum explanation + Level-2 top-3 signed grouped local TreeSHAP drivers + expandable details + deep link to `/xai` preserving planner state on return. |
| Past week insights | Separate `/patterns` page | Must be integrated into Campaign Planner (`"What happened last week?"`) with concise summary + expandable `"Explore the past week"` 7×24 heatmap & table. |
| Social impact | None | Must add compact `"Small changes. Collective impact."` section (**Households**, **Energy providers**, **Communities**) with responsible non-quantitative framing. |
| Performance — My Decisions | Basic `/log` list + CSV export + personal fixed-window check | Must live under `/performance` tab **My Decisions** with 4 summary KPIs, type & result filters, backward-compatible legacy record migration, non-zero-padded empty ratios, enhanced CSV export, and personal fixed-schedule check scoped to logged days. |
| Performance — Compare Strategies | None | Must live under `/performance` tab **Compare Strategies** evaluating **5 strategies** × **durations 1–4h** on the **180 aligned historical test days** (`2013-09-01`..`2014-02-27`), with **Best historical fixed hours** frozen strictly on the 62-day Validation period (`2013-07-01`..`2013-08-31`). |

---

## 3. Classification of Repository Components

### 3.1 Reusable Components (Keep Unchanged)
- Scientific artifacts & manifest (`v2/docs/consumer_artifact_manifest.json`, `v2/config/protocol.json`, `v2/comparison/selection.json`, `v2/out/**`, `v2/features/**`).
- Backend core loader, validators, analytics engine, and all existing `/api/*` contracts (`v2/web/backend/src/releaseLoader.ts`, `analyticsLoader.ts`, `analyticsQuery.ts`, `loader.ts`, `validators.ts`, `csv.ts`).
- Advanced Mode shell and pages (`v2/web/frontend/src/Advanced.tsx`, `components/Layout.tsx`, `components/XaiWaterfallChart.tsx`, `components/eda/*`, `pages/LandingPage.tsx`, `OverviewPage.tsx`, `AnalyticsPage.tsx`, `ForecastPage.tsx`, `ModelsPage.tsx`, `EngineeringPage.tsx`, `MethodsPage.tsx`, `ContributorsPage.tsx`).
- River Thames SVG (`v2/web/frontend/src/River.tsx`) — reused subtly in the compact planner header accent without inflating header height.
- Release context (`v2/web/frontend/src/context/ReleaseContext.tsx`).

### 3.2 Components Requiring Targeted Modification
- `v2/web/backend/src/types.ts`: Add TypeScript interfaces for planner day context (`PlannerDayData`) and precomputed 180-day strategy comparison (`PlannerStrategiesData`), plus optional cache slot on `ReleaseStore`.
- `v2/web/backend/src/app.ts`: Register two read-only release endpoints (`GET /api/planner/day` and `GET /api/planner/strategies`) using `requireReleaseOnly` without altering any existing `/api/forecast` or `/api/xai` response field shapes (preserving all 77 existing backend tests).
- `v2/web/frontend/src/types/api.ts` & `v2/web/frontend/src/api/client.ts`: Add typed client functions `fetchPlannerDay` and `fetchPlannerStrategies`.
- `v2/web/frontend/src/plan.ts`: Expand into (or re-export from) a pure, shared, unit-tested business logic module implementing all Spec §4, §5, and §6 calculations, XAI signed group aggregation, decision log migration/aggregation, CSV formatting, and strategy evaluation helpers.
- `v2/web/frontend/src/DemandChart.tsx`: Upgrade visual encoding (blue forecast curve, forecast peak marker, teal selected-window shading, dashed suggested-window reference outline when overridden, hidden window shading when `No Campaign` is chosen, post-reveal solid observed curve + dashed forecast curve + actual peak marker, accessible keyboard/select/chart interactions, and blind/revealed 24h table).
- `v2/web/frontend/src/App.tsx`: Mount `PlannerSessionProvider` above `<Routes>` so simulation state survives transitions between `/`, `/performance`, and Advanced Mode (`/xai`, `/methods`, `/forecast`); configure `/`, `/performance`, legacy redirects `/patterns` and `/log`, and `*` (`<Advanced/>`).
- `v2/web/frontend/src/Studio.tsx`: Refactor Standard Mode shell, top navigation (`Campaign Planner`, `Performance`, `How it works` accessible dialog returning focus on close, `Advanced Mode`), Campaign Planner workflow, Option C XAI, integrated Past Week disclosure, and Social Impact section.
- `v2/web/frontend/src/studio.css`: Implement the approved light-navy-blue-teal visual design system, compact header, 3-indicator summary strip, 65%/35% workspace grid, XAI & Past Week disclosures, Performance tabs & horizontal strategy bar chart, responsive breakpoints (`1440×900`, `1366×768`, `1024×768`, `390×844`, down to `320px`), visible focus states, and `prefers-reduced-motion: reduce`.
- `v2/web/frontend/src/pages/XaiPage.tsx`: Update the `returnTo` back-link label so returning to Campaign Planner displays `← Back to Campaign Planner` instead of hardcoded `← Back to Forecast Lab` when `returnTo` points to Standard Mode (`/` or `/?day=...`).
- `v2/web/frontend/src/Advanced.tsx`: Update 404 fallback button label from `"Return to Peak Replay"` to `"Return to Campaign Planner"`.

### 3.3 New Source & Test Files Required
- `v2/web/backend/src/plannerService.ts`: Pure backend service building blind-safe `/api/planner/day` payloads (30-day complete pre-origin daily peaks from `baseByTs`, 168h pre-origin history, 24h blind forecast, and 24h verified local XGBoost TreeSHAP components) and precomputing `/api/planner/strategies` across all 180 test days × durations `1..4` with validation-frozen best fixed schedules (`62` validation days).
- `v2/web/frontend/src/context/PlannerSessionContext.tsx`: React context preserving active simulation draft (`origin`, `campaignType`, `duration`, `selectedStart`, `isManualTiming`, `note`, `weekOpen`, and active revealed snapshot when navigating to `/xai` and returning) + browser `localStorage` decision log state with session fallback and legacy migration.
- `v2/web/frontend/src/PerformanceView.tsx`: Dedicated component for the `/performance` page (`My Decisions` and `Compare Strategies` tabs) keeping `Studio.tsx` modular and maintainable.
- `v2/web/frontend/tests/planner-logic.test.mjs`: Comprehensive Node test suite covering all Phase 6 unit test requirements (window math, boundaries `00:00` and `24:00`, ties, peak at exclusive end, manual overrides, forecast share, actual demand coverage, Synthetic Manual Test Example from Spec §6, 30-day percentile strict `<` and `<7` day fallback, zero denominators, past-week calculations, `No Campaign` exclusions, legacy log migration, CSV serialization, signed XAI aggregation/reconciliation/fallback, and strategy comparison math).
- Backend tests added to `v2/web/backend/tests/release.test.ts` (or `v2/web/backend/tests/planner.test.ts`): Integration tests verifying `/api/planner/day` blindness, 30-day pre-origin bounds, 24-hour XAI reconciliation, and `/api/planner/strategies` 180-day alignment & validation-only fixed-schedule freezing.
- Updated Standard Mode E2E tests in `v2/web/frontend/tests/functional-release.test.mjs` alongside untouched C01–C10 Advanced Mode E2E tests.

---

## 4. Backend & Data Contract Design

### 4.1 Protecting Existing Endpoints
Existing tests in `v2/web/backend/tests/release.test.ts` and `api.test.ts` strictly assert exact object keys on `/api/forecast` (`["h", "target_ts", "y_pred"]` pre-reveal) and `/api/xai`. Therefore, `/api/forecast`, `/api/forecast/compare`, `/api/xai`, `/api/meta`, `/api/methods`, `/api/analytics`, `/api/comparison`, `/api/cases`, `/api/engineering`, `/api/features`, and `/api/experiments` remain **100% unchanged**.

### 4.2 New Endpoint 1: `GET /api/planner/day?origin=YYYY-MM-DDT00:00:00`
- **Guard:** `requireReleaseOnly`, validates `origin` as timezone-naive midnight timestamp in `releaseStore.originByTs`.
- **Headers:** `Cache-Control: public, max-age=300`, `X-Reveal-State: pre_reveal`.
- **Blind-Safe Guarantee:** Never reads or serializes target-day `y_true`, `signed_error`, `daily_mae`, `homes_complete`, or `post_reveal_context`.
- **Response `data` schema:**
  - `origin`, `phase`, `fold_id`, `method_id: "xgboost"`, `config_id`, `fit_id`, `unit`
  - `points`: 24 items `{ h: 1..24, target_ts, y_pred }`
  - `past_week_history`: 168 items `{ target_ts, y }` strictly in `[origin - 7d, origin)`
  - `prior_30d_peaks`:
    - `reference_window_days`: `30`
    - `window_start_date`: `YYYY-MM-DD` (`origin - 30d`)
    - `window_end_exclusive_date`: `YYYY-MM-DD` (`origin` date)
    - `min_complete_days_required`: `7`
    - `complete_days`: count of complete 24-hour days in `[origin - 30d, origin)` where all 24 hourly `avg_kwh_per_complete_home` values in `baseByTs` exist and are finite
    - `incomplete_days_excluded`: `30 - complete_days`
    - `daily_peaks`: `Array<{ date: string; peak_hour: number; peak_kwh: number }>` (strictly `< origin`, verified 30/30 complete days across all 392 origins)
  - `hourly_local_xai`:
    - `status`: `"ok" | "unavailable"`
    - `explanation_method`: `"tree_contrib"`
    - `tolerance`: `1e-5` (from `localXaiScopeStats.xgboost.tolerance`)
    - `component_order`: `Array<{ component: string; group: string }>` (the 15 active features)
    - `hours`: 24 items `{ h, target_ts, base, point, additive_abs_error, prediction_abs_error, contributions: number[] }` verified against `points[h-1].y_pred`

**Reveal Contract:** Clicking **Reveal actual demand** continues to call `GET /api/forecast?origin=...&method_id=xgboost&reveal=true`, which enforces `Cache-Control: private, no-store` and `X-Reveal-State: post_reveal`, returning `y_true` for all 24 hours.

### 4.3 New Endpoint 2: `GET /api/planner/strategies`
- **Guard:** `requireReleaseOnly`; computed deterministically once during release store initialization (or cached on first access in <5 ms) from `releaseStore.originCatalog` and `releaseStore.primarySeriesByOriginMethod`.
- **Alignment Verification:**
  - **Validation selection period (for `Best historical fixed hours` only):** `phase === "validation"` → 62 origins (`2013-07-01T00:00:00` through `2013-08-31T00:00:00`, 1,488 hours). For each `d in {1, 2, 3, 4}`, evaluates every start `s in 0..(24 - d)` on validation `y_true` and freezes `s*_val(d)` maximizing:
    1. Validation `peakCaptureRate`
    2. Validation `meanCoverage`
    3. Earliest start `s`
  - **Historical test evaluation period:** `phase === "test"` → 180 shared origins (`2013-09-01T00:00:00` through `2014-02-27T00:00:00`, 4,320 hours). Verifies all 180 origins have complete, aligned 24-hour series across observed `y_true`, `weekly` (`rule_v1`), `ridge` (`ridge_cal_int_lag_hist_a0p1`), and `xgboost` (`xgb_cal_int_lag_hist_default`). If any alignment check fails, returns `{ status: "unavailable", reason: ... }`.
- **Response `data` schema:**
  - `status`: `"ok" | "unavailable"`
  - `test_period`: `{ start_date: "2013-09-01", end_date: "2014-02-27", n_days: 180, n_hours: 4320, v1_exposure_note: string }`
  - `validation_selection`: `{ start_date: "2013-07-01", end_date: "2013-08-31", n_days: 62, n_hours: 1488, objective: string }`
  - `primary_configs`: `{ weekly, ridge, xgboost }`
  - `by_duration`: keyed by `"1" | "2" | "3" | "4"`, each containing:
    - `duration`: `1 | 2 | 3 | 4`
    - `best_historical_fixed`: frozen validation selection metadata (`selected_start`, `window_label`, `validation_captured_peaks`, `validation_peak_capture_rate`, `validation_mean_coverage`) + 180-day test evaluation metrics
    - `strategies`: metrics for `best_fixed`, `same_day_last_week`, `ridge`, `xgboost`
    - `fixed_by_start`: array of `25 - d` entries (`start = 0..24-d`) with 180-day test metrics `{ start, window_label, eligible_days, captured_peaks, missed_peaks, peak_capture_rate, valid_coverage_days, mean_coverage }` so changing the user's fixed-schedule start time updates **Fixed hours** instantaneously with exact server-verified numbers.

---

## 5. Mathematical Calculations & Edge-Case Rules (Spec §6)

All calculations run at full IEEE-754 double precision and round only at display formatting:

1. **Window Sum (`d in {1,2,3,4}`, `s in {0..24-d}`, end-exclusive `[s, s+d)`):**
   $$\text{sumWindow}(x, s, d) = \sum_{h=s}^{s+d-1} x[h]$$
   - Example: `s=18, d=2` (`18:00–20:00`) sums slots `18` and `19`; slot `20` is outside. `s=24-d` ends at `24:00` without crossing midnight.
2. **Suggested Forecast Window & Best Actual Window (Tie-Break: Earliest Start `0..24-d`):**
   $$\text{suggestedStart} = \arg\max_{s \in \{0..24-d\}} \text{sumWindow}(\text{forecast}, s, d)$$
   $$\text{bestActualStart} = \arg\max_{s \in \{0..24-d\}} \text{sumWindow}(\text{observed}, s, d)$$
   - Strict `>` comparison when scanning `s = 0, 1, ..., 24-d` deterministically selects the earliest start on ties (matching existing `busiest()` in `plan.ts`).
3. **Peak Hour (Tie-Break: Earliest Hour `0..23`):**
   $$\text{peakHour}(x) = \arg\max_{h \in \{0..23\}} x[h]$$
4. **Peak Inclusion:**
   $$\text{peakIncluded} = (\text{selectedStart} \le \text{peakHour}(\text{observed}) < \text{selectedStart} + d)$$
5. **Pre-Reveal Forecast Window Share:**
   $$\text{forecastShare} = 100 \times \frac{\text{sumWindow}(\text{forecast}, \text{selectedStart}, d)}{\text{sumWindow}(\text{forecast}, \text{suggestedStart}, d)}$$
   - Returns `null` ("Unavailable") if denominator `<= 0` or any required value is non-finite.
6. **Post-Reveal Actual Demand Coverage:**
   $$\text{demandCoverage} = 100 \times \frac{\text{sumWindow}(\text{observed}, \text{selectedStart}, d)}{\text{sumWindow}(\text{observed}, \text{bestActualStart}, d)}$$
   - Returns `null` ("Unavailable") if any of the 24 observed hours is missing/non-finite or denominator `<= 0` (never substitutes `0`).
7. **Multi-Day Aggregation (`My Decisions` & `Compare Strategies`):**
   - `eligibleCampaigns`: completed timed campaigns (`Awareness`, `Incentive`, or legacy timed records) with complete 24-hour actuals. `No Campaign` records count **only** in `Days reviewed`, never in `Campaigns planned`, `Peaks covered`, or `Average demand coverage`.
   - `peakCaptureRate = 100 * count(peakIncluded) / count(eligibleCampaigns)` (`null` when `count(eligibleCampaigns) === 0` — never displays `0%` on empty denominator).
   - `missedPeaks = count(eligibleCampaigns) - count(peakIncluded)`.
   - `meanCoverage = mean(valid daily demandCoverage values)` (`null` when 0 valid coverage values).
8. **30-Day Pre-Origin Historical Percentile:**
   $$\text{historicalPercentile} = 100 \times \frac{\text{count}(\text{previousDailyPeaks} < \text{targetPeak})}{\text{count}(\text{previousDailyPeaks})}$$
   - Reference set: daily peak (`max_{h=0..23} y[h]`) of each complete 24-hour calendar day in `[origin - 30 days, origin)`.
   - Strict inequality (`<`) matches *"Higher than X% of recent daily peaks"* (or *"Lower than all recent daily peaks (0%)"* when `0%`, or *"Higher than X% of recent daily peaks"* for `0%..100%` — we format cleanly as `"Higher than X% of recent daily peaks"` using `Math.round(pct)` while exposing exact 1-decimal percentage and `N` complete days in the on-demand details).
   - If `count(previousDailyPeaks) < 7`, hides the percentage and displays `"Not enough complete recent days to compare (fewer than 7 days available)."`

---

## 6. Explainable AI (Option C) Integration Strategy (Spec §4)

### 6.1 Exhaustive 15-Feature Business-Language Mapping
Verified against `v2/features/dictionary.csv` and `localXaiComponentTemplates.xgboost` (15 active features; the 3 blocked weather columns are not used by the model):

| Simplified Business Group (`groupId`) | User-Facing Label | Mapped Model Features (`component`) | Tie-Break Priority |
|---|---|---|---|
| `yesterday_use` | Yesterday’s electricity use | `y_lag24` | 1 |
| `last_week_use` | Last week’s electricity use | `y_lag168` | 2 |
| `time_of_day` | Time of day | `hour_sin`, `hour_cos` | 3 |
| `day_of_week` | Day of the week | `dow_sin`, `dow_cos` | 4 |
| `weekend_patterns` | Weekend patterns | `is_weekend`, `weekend_hour_sin`, `weekend_hour_cos` | 5 |
| `seasonal_patterns` | Seasonal patterns | `month_sin`, `month_cos` | 6 |
| `recent_trends` | Recent consumption trends | `y_lag48`, `y_samehour_4w`, `y_prevday_mean`, `y_prevday_max` | 7 |

### 6.2 Window Contribution Aggregation & Mathematical Verification
For the **suggested window** `[s*, s* + d)` (corresponding to horizons `h = s* + 1 .. s* + d`):
1. Verify all `d` hourly XAI records belong to the active `origin`, `method_id = "xgboost"`, `config_id`, `fit_id`, and horizons `h = s* + 1 .. s* + d`, and that every component is in the 15-feature dictionary.
2. Compute:
   - `windowBase = sum_{h} base[h]` (counted once per hour)
   - `groupNet[g] = sum_{h} sum_{c in g} contribution[h, c]`
   - `windowForecast = sum_{h} y_pred[h]`
3. Verify window-level additive reconstruction:
   $$|\text{windowBase} + \sum_{g} \text{groupNet}[g] - \text{windowForecast}| \le d \times 1.5 \times 10^{-5}$$
   If missing or out of tolerance, fall back cleanly to Level-1 arithmetic explanation + `"Detailed forecast drivers are unavailable for this day."`
4. Filter out negligible net drivers (`|groupNet[g]| < 1e-4` kWh across the window), sort remaining groups descending by `|groupNet[g]|` (tie-breaking by fixed group priority order `1..7`), and take up to **3** drivers.
5. Assign direction from `sign(groupNet[g])`:
   - `groupNet[g] > 0` → `"Raised the forecast"`
   - `groupNet[g] < 0` → `"Lowered the forecast"`
6. Render deterministic plain-English Level-1 + Level-2 summary without assuming positive sign (e.g., if top drivers raised vs. lowered vs. mixed, state *"had the biggest influence on the forecast for these hours"* or direction-accurate phrasing without claiming behavioral causality, weather, holidays, or why one window beat another).
7. Deep link `"Explore the technical explanation"` navigates to:
   `/xai?scope=local&method_id=xgboost&origin=${encodeURIComponent(origin)}&h=${peakHorizonInSuggestedWindow}&returnTo=${encodeURIComponent("/?day=" + origin.slice(0, 10))}`
   where `peakHorizonInSuggestedWindow` is the 1-based horizon (`1..24`) with the highest forecast inside the suggested window (or `s* + 1`). Visiting `/xai` never reveals actuals in Campaign Planner.

---

## 7. Routing, State Management & Backward Compatibility

### 7.1 Routes (`v2/web/frontend/src/App.tsx`)
- `/` → Standard Mode **Campaign Planner**
- `/performance` → Standard Mode **Performance** (`?tab=decisions` | `?tab=strategies`, preserving `?day=YYYY-MM-DD`)
- `/patterns` → Legacy redirect (`<Navigate replace />`) to `/?day=...&week=1` (auto-expands `"Explore the past week"`)
- `/log` → Legacy redirect (`<Navigate replace />`) to `/performance?day=...`
- `*` → `<Advanced />` (all 9 Advanced Mode routes preserved untouched)

### 7.2 Session State Preservation (`PlannerSessionContext`)
- Holds per-origin active draft `{ origin, campaignType: "awareness" | "incentive" | "none" | null, duration: 1|2|3|4, selectedStart: number, isManualTiming: boolean, note: string, weekExpanded: boolean }` plus an optional in-memory `revealedSnapshot` for the current origin so navigating to `/performance`, `/xai`, or `/methods` and clicking Back returns the user to their exact simulation state without losing work or corrupting state.
- Changing the simulation date, clicking **Try another day**, or clicking **Replay** from `My Decisions` explicitly resets `revealedSnapshot = null` so every replay starts blind (`revealed = false`).
- Rapid date changes cancel stale `AbortController` requests and check `origin` equality before applying responses.

### 7.3 Legacy Browser Storage Migration (`hindcast-decisions-v1-${release}`)
- Existing legacy schema: `{ day, start, length, peak, best, share, note }`.
- Upgraded unified `DecisionRecord` schema stored under the same key `hindcast-decisions-v1-${release}`:
  - Preserves legacy numeric fields (`day`, `start`, `length`, `peak`, `best`, `share`, `note`) when timed so existing readers never break.
  - Adds `campaignType?: "awareness" | "incentive" | "none" | "legacy"`, `suggestedStart?: number | null`, `peakKwh?: number | null`, `actualPercentile?: number | null`, `priorCompleteDays?: number | null`, `evaluationStatus?: "evaluated" | "skipped" | "incomplete"`.
  - When loading legacy objects that lack `campaignType`, sets `campaignType: "legacy"` and `evaluationStatus: "evaluated"`. Legacy records are displayed honestly as `"Legacy replay (unspecified type)"` in the UI and exported with an empty `Campaign type` cell in CSV—never fabricated as Awareness or Incentive.
  - Retains latest completed decision per date (`day`). If `localStorage.setItem` throws (quota/privacy mode), keeps records in session state and displays the required export warning banner.

---

## 8. Testing & Visual QA Strategy

1. **Unit Tests (`v2/web/frontend/tests/planner-logic.test.mjs`)**:
   - Window sums, `00:00` and `24:00` boundaries, equal-sum window ties, equal-peak ties, case where highest single hour is outside highest-sum multi-hour window, peak at exclusive window end (`18:00–20:00` with peak at `20:00` -> `false`), Spec §6 Synthetic Manual Test Example (`7/9 = 77.8%`, `5/9 = 55.6%`), zero/invalid denominators, 30-day strict `<` percentile, `<7` complete-day fallback, past-week stats, `No Campaign` exclusions from timing KPIs, legacy decision migration, CSV export escaping/columns, XAI signed group aggregation, hourly & window additive reconciliation, negligible driver filtering, mismatch fallback, and 5-strategy evaluation math.
2. **Backend Integration Tests (`v2/web/backend/tests/release.test.ts`)**:
   - All 77 baseline tests + new planner contract tests verifying `/api/planner/day` strict pre-reveal blindness (no `y_true` / `signed_error` / weather), 30-day pre-origin window boundaries (`date < origin`), 24-hour XAI reconciliation against `points`, and `/api/planner/strategies` 180-day alignment & validation-only (`62`-day) fixed-schedule selection.
3. **End-to-End & Headless Browser QA (`v2/web/frontend/tests/functional-release.test.mjs` + Visual Inspection)**:
   - Full user journeys across Campaign Planner (`Awareness`, `Incentive`, `No Campaign`, manual override, restore suggested hours, reveal, past week heatmap, XAI expansion, `/xai` deep-link & return), Performance (`My Decisions` filters/export/replay/personal schedule check, `Compare Strategies` across `1..4h`), legacy URL redirects, error/loading states, and C01–C10 Advanced Mode regression tests.
   - Live screenshot capture and visual inspection at `1440×900`, `1366×768`, `1024×768`, and `390×844`.

---

## 9. Risks & Mitigations

| Risk | Mitigation |
|---|---|
| Breaking existing backend tests that assert `Object.keys` on `/api/forecast` | Keep `/api/forecast` and `/api/xai` untouched; serve planner context and 180-day strategy comparison from `/api/planner/day` and `/api/planner/strategies`. |
| Leakage of target-day actuals before reveal | `/api/planner/day` excludes `y_true` and post-reveal context; `prior_30d_peaks` and `past_week_history` filter strictly `ts < origin`; `/xai` link uses blind local TreeSHAP only. |
| Test-set data leakage in `Best historical fixed hours` | Optimize fixed start per duration strictly on the 62-day Validation period (`2013-07-01`..`2013-08-31`) and freeze before evaluating on the 180 test days (`2013-09-01`..`2014-02-27`). |
| Stale async responses on rapid date/duration changes | Bundle all 24 hours of local XAI with `/api/planner/day` (making duration changes synchronous and race-free) and abort in-flight date fetches via `AbortController` + origin guard. |
| Loss of legacy user decision logs | Non-destructive parser accepts existing `v1` entries under the same `localStorage` key without fabricating campaign types. |

---

## 10. Implementation Order & Specification Mapping

| Step | Tasks & Files | Acceptance Criteria Covered |
|---|---|---|
| 1 | Implement `v2/web/backend/src/plannerService.ts`, wire `/api/planner/day` and `/api/planner/strategies` in `app.ts` & `types.ts` | `BLIND`, `HISTORY`, `XAI`, `COMPARE`, `REGRESSION` |
| 2 | Implement shared pure logic in `v2/web/frontend/src/plan.ts` + unit tests in `tests/planner-logic.test.mjs` | `TIME`, `HISTORY`, `XAI`, `SKIP`, `LOG`, `COMPARE` |
| 3 | Implement `PlannerSessionContext.tsx`, update `api/client.ts`, `types/api.ts`, `App.tsx`, `XaiPage.tsx`, `Advanced.tsx` | `NAV`, `XAI LINK`, `LOG` |
| 4 | Implement upgraded `DemandChart.tsx`, `Studio.tsx` (Campaign Planner, Option C XAI, Past Week, Social Impact, How it works dialog) | `PLAN`, `TIME`, `BLIND`, `XAI`, `REVEAL`, `SKIP`, `COPY` |
| 5 | Implement `PerformanceView.tsx` (`My Decisions` + `Compare Strategies`) and complete `studio.css` design & responsive polish | `LOG`, `COMPARE`, `COPY`, `UI` |
| 6 | Run unit, backend API, build, and E2E suites; conduct live browser visual QA at `1440×900`, `1366×768`, `1024×768`, `390×844`; fix any defects | `UI`, `REGRESSION` |
| 7 | Produce `IMPLEMENTATION_REPORT.md` and `QA_REPORT.md` with real computed 180-day results and full 15-item acceptance review | `HANDOFF` |
