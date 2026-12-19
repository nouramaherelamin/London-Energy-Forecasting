# Hindcast London — Smarter Energy Campaigns
## Quality Assurance Report (`QA_REPORT.md`)

**Date:** December 19, 2026  
**Environment:** Windows (PowerShell), Node.js `v24.22.1`, TypeScript `5.8.2`, Vite `6.4.6`, Headless Microsoft Edge (`msedge.exe`), Verified Release `a4-final-v2` (43 SHA-256-verified artifacts)

---

## 1. Baseline vs. Final Validation Summary

| Check | Working Directory | Command Executed | Baseline Result | Final Result |
|---|---|---|---:|---:|
| Backend build + tests | `v2/web/backend` | `npm test` (`tsc -p tsconfig.json && node --test dist/tests/*.test.js`) | **77 / 77 pass** (9 suites) | **79 / 79 pass** (10 suites) |
| Frontend TypeScript + production bundle | `v2/web/frontend` | `npm run build` (`tsc --noEmit && vite build`) | **Pass** (0 errors) | **Pass** (0 errors) |
| Frontend unit tests | `v2/web/frontend` | `npm run test:unit` (`node --test tests/planner-logic.test.mjs tests/model-performance-scale.test.mjs tests/analytics-filter-state.test.mjs`) | **7 / 7 pass** (analytics + scale) | **15 / 15 pass** (0 failures) |
| Headless browser E2E + Advanced regression | `v2/web/frontend` | `$env:API_BASE_URL="http://127.0.0.1:4120"; npm run test:e2e` | **11 / 11 pass** | **12 / 12 pass** (0 failures) |
| Multi-viewport CDP visual QA | Live servers (`127.0.0.1:4120` & `127.0.0.1:5180`) | `node ...\scratch\visual-qa.mjs` + direct PNG screenshot inspection | N/A | **15 screenshots verified**, 0 console errors, 0 HTTP ≥400, 0 clipped containers |

**Baseline Pre-Existing Failures:** `0` across all baseline backend, build, unit, and E2E suites.

---

## 2. Automated Tests Created & Executed

### 2.1 Frontend Unit Tests (`v2/web/frontend/tests/planner-logic.test.mjs` — 8 new tests, 15/15 total pass)
1. **Suggested window maximization & boundaries**: Verifies multi-hour sum maximization even when the single highest hour (`12:00`) sits outside the highest 2-hour window (`18:00–20:00`), plus `00:00` start, `24:00` end (`20:00–24:00`), and rejection of windows crossing midnight (`start=21, d=4` → `NaN`).
2. **Deterministic tie-breaking**: Earliest start hour on equal-demand windows (`08:00` over `17:00`) and earliest hour on equal peaks (`08:00`).
3. **End-exclusive semantics & Spec §6 Synthetic Manual Test Example**: Confirms `18:00–20:00` excludes peak at `20:00`; confirms `[17..20] = [2, 5, 4, 1]` with `d=2` yields best window `18:00–20:00` (sum `9`), `17:00–19:00` peak covered + `7/9 = 77.8%`, and `19:00–21:00` peak missed + `5/9 = 55.6%`.
4. **Manual override share, zero denominators & missing actuals**: Verifies `forecastSharePct`, `null` return (never `0%`) on all-zero denominators, and `evaluationStatus: "incomplete"` on missing observed hours.
5. **30-day historical percentile**: Verifies strict `<` inequality (tied prior peak not counted as strictly lower), exclusion of target-day and future peaks, and `< 7` complete-day fallback hiding the percentage.
6. **Past-week calculations**: Verifies target-day exclusion, incomplete-day handling, most frequent peak hour, average peak demand, and `windowPeakHits: null` when `No Campaign` is active.
7. **`No Campaign` exclusions, legacy migration & CSV export**: Verifies `No Campaign` counts only in `daysReviewed` (empty timed campaigns return `null`, never `0%`), legacy `v1` records load as `campaignType: "legacy"` without fabricating Awareness/Incentive, CSV exports blank `Campaign type` for legacy records, and leading formula characters (`=`) are prefixed with `'`.
8. **Option C XAI signed aggregation & fallback**: Verifies per-hour and window-level additive reconstruction (`|base + sum(contribs) - sum(y_pred)| <= tol`), proper negative/lowering driver ranking (`weekend_patterns` net `-0.36` ranked #1 as `"Lowered the forecast"`), negligible driver filtering (`< 1e-4`), and honest fallback on prediction mismatch without fabricating drivers.

### 2.2 Backend Release API Tests (`v2/web/backend/tests/planner.test.ts` — 2 new suites, 79/79 total pass)
1. **`GET /api/planner/day`**: Verifies `X-Reveal-State: pre_reveal`, exact 24-hour blind point keys (`["h", "target_ts", "y_pred"]`), complete absence of `y_true`, `signed_error`, `daily_mae`, `post_reveal_context`, `homes_complete`, and `wx_temp_c`, strict `< origin` bounds on all 30 prior daily peaks and 168 past-week history hours, exact 24-hour TreeSHAP reconciliation (`<= 1e-5`), and `422` / `404` error handling.
2. **`GET /api/planner/strategies`**: Verifies 180 aligned historical test days (`2013-09-01`..`2014-02-27`, `4,320` hours), 62 validation days (`2013-07-01`..`2013-08-31`), validation-frozen fixed schedule matching its test-set `fixed_by_start` slice across durations `1–4 hr`, `captured_peaks + missed_peaks === 180`, and manual cross-verification of 5 `sample_days` per duration directly against raw `primarySeriesByOriginMethod` predictions and actuals.

### 2.3 Full E2E & Advanced Mode Regression Suite (`v2/web/frontend/tests/functional-release.test.mjs` — 12/12 pass)
- **Advanced Mode Regression (C01–C10, all 9 tests passed with 0 regressions)**:
  - `C01` Advanced landing (`/advanced`), 168h preview, 8 ordered directory cards
  - `C02/C03` Forecast Lab 24h blind forecast, exact actuals reveal, origin reset
  - `C04` Explainable AI local TreeSHAP & deterministic weekly rule reconciliation
  - `C05` Data Engineering stages, terminal null `2014-02-28T00:00:00`, private disclosures, 18 features
  - `C06` Model Performance Hybrid A+C bars, model selection, signed Bias
  - `C10` Energy Analytics 7×24 Heatmap Side Inspector & Peak Summary
  - `C07` Overview & Methodology governance gates
  - `C08` Error handling, mobile `375px`/`320px` zero-overflow & dark header contrast
  - `C09` Contributors page 6 profiles, avatars, mobile zero-overflow
- **Standard Mode Functional, Responsive & Legacy Migration (3 comprehensive tests passed)**:
  - Blind planning, 2-page nav, 3 summary indicators, no pre-selected campaign type, duration updates, chart click override, manual preservation across Awareness/Incentive switch, Option C XAI expansion + `/xai` round-trip preserving draft, timed reveal, `No Campaign` hiding & exclusion, Performance `My Decisions` KPIs & CSV export, `Compare Strategies` 5 strategies × 180 days, `How it works` dialog.
  - Zero horizontal overflow across widths `[320, 375, 390, 768, 1024, 1366, 1440]` across Campaign Planner (initial, expanded XAI + Past Week, revealed) and Performance (`My Decisions` + `Compare Strategies`).
  - Legacy URL redirects (`/patterns?day=2013-02-04` → `/?day=2013-02-04&week=1` expanded; `/log?day=2013-02-04` → `/performance`), legacy `v1` `localStorage` migration without fabricating types, and `Replay` resetting actuals to hidden.

---

## 3. Browser Visual QA & Responsive Findings

Live visual inspection was conducted against the running release application (`http://127.0.0.1:5180/` proxying to `http://127.0.0.1:4120`, release `a4-final-v2`) using headless Microsoft Edge via CDP (`scratch/visual-qa.mjs`), capturing and visually reviewing **15 PNG screenshots** across all four required viewports (`C:\Users\NOUR SOFT\.gemini\antigravity\brain\b3826f5f-ad44-4674-9309-7f20cf435f46\scratch\qa_screenshots\`):

| Viewport | Screenshots Inspected | Document Overflow (`scrollWidth - innerWidth`) | Clipped Containers | Visual Findings |
|---|---|---:|---:|---|
| **`1440 × 900`** (Desktop) | `01_planner_initial`, `02_how_it_works_dialog`, `03_planner_override_expanded`, `04_planner_revealed`, `05_advanced_xai_deeplink`, `08_performance_decisions`, `09_performance_strategies`, `14_advanced_mode` | `0px` (1425 ≤ 1440) | `0` | Clean light-navy-blue-teal visual hierarchy; balanced 65%/35% chart & control cards; clear dashed vs. solid post-reveal lines; crisp XAI drivers, Past Week heatmap, and 180-day strategy bars. |
| **`1366 × 768`** (Laptop) | `06_planner_laptop`, `07_nocampaign_revealed` | `0px` (1351 ≤ 1366) | `0` | Header, simulation date bar, 3 summary indicators, 24h chart, and campaign choice cards visible cleanly on first screen; `No Campaign` hides timing/window/XAI cleanly. |
| **`1024 × 768`** (Tablet) | `10_tablet_strategies`, `11_tablet_planner` | `0px` (1009 ≤ 1024) | `0` | Two-column workspace scales smoothly without cramped controls or wrapped button overlaps; strategy bars and table remain clear. |
| **`390 × 844`** (Mobile) | `12a_mobile_planner_viewport`, `12b_mobile_planner_full`, `13_mobile_strategies` | `0px` (390 === 390) | `0` | Single-column stacking with zero page overflow; compact header & nav bar; readable chart ticks; past-week heatmap and 180-day comparison table scroll smoothly inside bounded containers with mobile scroll hint. |

### Visual & Non-Technical UX Defects Discovered and Fixed During QA
1. **Legacy browser tab title**: `index.html` still read `Hindcast London | Peak replay`. Updated to `Hindcast London | Smarter Energy Campaigns` (`theme-color: #0f766e`).
2. **Post-reveal chart tooltip lingering on previously clicked hour**: Clicking an hour pre-reveal left the cursor pinned on that hour after clicking **Reveal actual demand**. Added a reveal-state effect in `DemandChart.tsx` so the tooltip immediately snaps to `Actual peak`.
3. **Desktop chart card whitespace & vertical rhythm**: Empty whitespace appeared beneath `.chartFoot` on tall desktop views while `.revealBtn` sat slightly below `900px`. Converted `.plotCard` to a full-height flex column with `.chartFoot` pinned cleanly at the bottom and tightened vertical padding on hero, summary strip, and campaign radio cards.
4. **Subtle `.compactHero` internal scroll width overflow (+12px)**: `.compactHero .river` used `right: -1%`; updated to `right: 0`, reducing clipped containers to `0` across all viewports.
5. **Inconsistent middle summary card under `No Campaign`**: Switched the middle summary card to `Campaign status: No campaign` (`"Timing window hidden while skipping this day"`) whenever `No Campaign` is active.
6. **Repetitive XAI driver copy & technical config IDs in Standard Mode**: Replaced generic XAI driver blurbs in `plan.ts` with feature-group-specific model-faithful plain-English wording; removed raw config IDs (`xgb_cal_int_lag_hist_default`, `ridge_cal_int_lag_hist_a0p1`, `rule_v1`) and duplicate phrasing from Standard Mode's `Compare Strategies` disclosure in `PerformanceView.tsx`; added natural `"and"` formatting for tied leaders.
7. **Mobile strategy table caption clipping (`390×844`)**: Moved the table heading outside the horizontally scrollable wrapper (retaining a screen-reader `.srOnly` `<caption>`) and added a mobile-only `"Scroll table horizontally →"` hint.

---

## 4. Accessibility Verification

- Full keyboard operation verified across top nav, **How it works** dialog (returns focus to trigger button on close — verified `dialogFocusReturned: true`), radio campaign choices, duration segmented buttons, time-window select, chart roving-tabindex Left/Right/Home/End/Enter hour inspection, expandable `<details>` panels, and Performance `role="tablist"` tabs.
- Post-reveal heading receives programmatic focus (`tabIndex={-1}`, `focus({ preventScroll: true })`) inside an `aria-live="polite"` `role="status"` region.
- High-contrast visible `:focus-visible` indicator (`3px solid #c2590a`), accessible 24-hour values table alternative to the SVG chart, and `@media (prefers-reduced-motion: reduce)` honored throughout `studio.css`.

---

## 5. Remaining Issues, Environment Notes & Blockers

- **Host Port 4000 Pre-Existing Listener**: An external pre-existing backend process was already listening on IPv6 `localhost:4000` on the host machine prior to this session. Live visual QA and preview verification were therefore run on isolated local ports (`http://127.0.0.1:4120` backend + `http://127.0.0.1:5180` Vite preview with `--strictPort` and `VITE_API_PROXY=http://127.0.0.1:4120`). Restarting the host's default port `4000` backend from `v2/web/backend` (`npm run start:release`) will serve the new `/api/planner/*` routes on the default port as well.
- **Human-Moderated Usability Timings**: The 10s / 30s / 60s first-time user timing targets in Spec §2 are observational usability goals requiring live testing with non-technical human participants and cannot be certified solely via automated browser scripts.

---

## 6. Final 15-Item Acceptance Checklist (`Hindcast_London_Technical_Execution.md` §10)

| Code | Requirement | Status | Verification Evidence |
|---|---|---|---|
| **NAV** | Two pages only, with help, legacy links, and returning from Advanced Mode working without losing the draft | **PASS** | E2E + Visual QA: 2 nav items (`Campaign Planner`, `Performance`), `How it works` dialog returns focus, `/patterns` & `/log` redirect preserving `?day=`, `/xai` round-trip preserves draft & reveal state. |
| **PLAN** | No campaign type recommendation; duration 1–4h updates suggestion automatically; editing and restoring work from chart and keyboard | **PASS** | E2E + Visual QA: 0 radios checked on load, `Reveal` disabled until choice selected, `1–4 hr` updates suggested start, chart click + roving-tabindex keyboard + select override, `Use suggested hours` restores, switching Awareness ↔ Incentive preserves manual hours. |
| **TIME** | Start `00`, end `24`, tie-breaking, peak at window end, and highest-hour ≠ highest-sum cases consistent | **PASS** | `planner-logic.test.mjs` (15/15 unit tests) + `plannerService.ts` shared rules + Spec §6 Synthetic Manual Test Example (`77.8%`, `55.6%`). |
| **BLIND** | Planning, explanation, table, and tooltip responses blind before reveal; late responses ignored on day change | **PASS** | `planner.test.ts` confirms 0 forbidden keys on `/api/planner/day` (`X-Reveal-State: pre_reveal`); E2E confirms 2-column table pre-reveal; `AbortController` + origin guard cancels stale fetches. |
| **XAI** | Baselines & contributions match per hour and window; aggregation, signs, ranking & explanation accurate when duration changes; honest fallback | **PASS** | `planner.test.ts` reconciles all 24h TreeSHAP (`<= 1e-5`); `planner-logic.test.mjs` verifies signed net aggregation, negative drivers, negligible filtering & mismatch fallback; Visual QA verified live 3-driver rendering. |
| **XAI LINK** | Opens matching technical explanation and preserves date, model, and reveal state upon return | **PASS** | E2E + `05_advanced_xai_deeplink_1440x900.png`: opens `/xai` on `XGBoost`, `4 Feb 2013`, `h=20 (19:00)` with `← Back to Campaign Planner`; `xaiReturnPreservedReveal: true`. |
| **HISTORY** | Past week and percentile exclude decision day and future; missing history, ties & zero denominators pass | **PASS** | `planner.test.ts` verifies strict `< origin` for 30-day peaks and 168h history; `planner-logic.test.mjs` verifies strict `<`, `<7` day fallback, incomplete past-week days, and `null` zero denominators. |
| **REVEAL** | Saved decision matches pre-reveal selection; result updates on same page without duplication upon retry | **PASS** | Snapshot-on-click + `revealPending` lock in `Studio.tsx`; E2E verified exact saved hours & non-duplicated per-day log. |
| **SKIP** | No duration, start time, pass/fail judgment, or impact on peak capture/coverage when skipping | **PASS** | E2E + `07_nocampaign_revealed_1366x768.png` + `08_performance_decisions_1440x900.png` + `planner-logic.test.mjs`: hides timing/window/XAI, shows actual peak + percentile with no pass/fail, excluded from timing KPIs. |
| **LOG** | Latest decision per date, legacy log recovery, operation when storage fails, filtering, and export without data loss | **PASS** | `planner-logic.test.mjs` + E2E legacy migration test + `PlannerSessionContext.tsx` session fallback banner + CSV export verified. |
| **COMPARE** | Five strategies & four durations on 180 shared days, pre-frozen schedule, sample verified, no denominator errors or mixing with personal log | **PASS** | `planner.test.ts` verified 180 aligned test days, 62-day validation-frozen fixed schedules, and 5 sample days per duration; `09_performance_strategies_1440x900.png` verified UI & clear separation from Personal schedule check. |
| **COPY** | No promises of savings, actual load reduction, or automatic incentive selection; sample units and historical period clear | **PASS** | Full copy audit across `Studio.tsx`, `PerformanceView.tsx`, `DemandChart.tsx`, `plan.ts`, and `How it works` dialog. |
| **UI** | Mobile, desktop, keyboard, screen reader, contrast, loading/failure states, and first-decision clarity tested | **PASS** (automated + visual QA; moderated human 10s/30s/60s timing test pending human participants) | Verified across `1440×900`, `1366×768`, `1024×768`, `390×844`, and `320px`; 0 overflows, 0 clipped containers, accessible focus/dialog/ARIA checks passed. |
| **REGRESSION** | Project build and tests pass; existing Advanced Mode works with data sources and explanations | **PASS** | `npm run build` (0 errors), Backend `79/79`, Frontend Unit `15/15`, E2E `12/12` (including C01–C10 Advanced Mode), and `14_advanced_mode_1440x900.png` verified. |
| **HANDOFF** | Document what changed, what was actually run, and remaining limitations | **PASS** | Completed in `TECHNICAL_IMPLEMENTATION_PLAN.md`, `IMPLEMENTATION_REPORT.md`, and `QA_REPORT.md`. |
