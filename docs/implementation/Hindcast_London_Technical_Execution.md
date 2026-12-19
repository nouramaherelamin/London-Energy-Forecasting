# Hindcast London — Smarter Energy Campaigns

**Product Decisions Reference, Implementation, and Testing Specifications**  
Version 1.0 · December 18, 2026 · UI Language: English · 
> **Scope is approved. The first engineering step is reviewing the actual repository.** This document hands off product decisions to the implementation team. Code review, running the website, computing comparison results, and UI tests are still pending.

## 1. What Are We Building?

A historical simulation tool that helps an energy campaign manager choose the hours during which to ask households to shift flexible electricity consumption, understand the reason behind the suggestion, and then review the decision after actual demand is revealed. A non-technical manager can use it without knowledge of models or statistics.

**The decision we evaluate is the timing of the request directed to households.** For example, choosing 6–8 PM means the hours away from which consumption is requested to be shifted. It does not determine when the notification is sent or an alternative time to run appliances. We do not measure household response or the campaign's impact on consumption.

| Role | Scope and Boundaries |
|---|---|
| Machine Learning | Produces an hourly forecast for the day, along with local model explanations |
| Decision Support | Suggests a window for the selected duration and shows where the expected peak stands among previous peaks |
| Human Decision Maker | Chooses the campaign type or skips it, and approves or modifies the timing |
| Historical Evaluation | Reveals observed consumption and evaluates the timing on the same day and duration |
| Advanced Mode | Provides detailed technical review using the existing system |

### Closed Decisions Log

| Item | Approved Decision |
|---|---|
| Name and Identity | Hindcast London · Smarter Energy Campaigns |
| User Experience | Professional Decision Simulation, hiding results until the decision is confirmed |
| Navigation | Two pages in Standard Mode: Campaign Planner and Performance |
| Recommendation | Timing Only; the system automatically selects the suggested timing with freedom to modify |
| Campaign Type | Awareness, Incentive, or No Campaign, selected by the user only |
| Demand Indicator | Historical Percentile only in plain language, with no risk classification or intervention policy |
| Explainable AI | Option C: visible summary and expandable details for the top three drivers with a technical link |
| Demand Insights | Weekly summary and expandable details inside the planner |
| Performance | Two internal tabs: My Decisions and Compare Strategies |
| Social Impact | A small section inside the planner explaining potential benefits |
| Advanced Mode | Preserve existing pages, behavior, and analytics |
| Out of Scope | Campaign Policy, campaign type recommendation, budget, message preview, sending campaigns, pricing and subscriptions, ROI, emissions calculation, login, new models, LLM, redesigning Advanced Mode |
| Deferred | Pitch and Demo Video until the website is complete |

**How to read this document.** The table decisions and user journey are approved. Rules labeled "Engineering Proposal" fill in details that have not been finalized, such as the percentile reference period and tie-breaking. The team reviews their alignment with the code before locking them in and documents any discrepancy. Example copy and illustrative numbers are not execution results.

## 2. Navigation and User Experience

- You enter directly into Campaign Planner. There is no additional Landing Page.
- The bar displays the project name, followed by Campaign Planner, Performance, a How it works button, and an Advanced Mode button.
- How it works opens a short dialog explaining selection, reveal, evaluation, unit of measurement, simulation limits, and local storage. Closing it returns focus to the trigger button.
- The user retains the simulation date and draft when opening weekly details or returning from Performance. Support for legacy links to Peak Replay, Past Week, and Decision Log is checked and redirected to the corresponding destination with the date when possible.
- Advanced Mode remains separate with its existing routes. The detailed explanation link opens the same day and model, and returning must not corrupt the simulation state.

**Usability goals for testing with a new user** — understand the purpose within 10 seconds, make the first decision within 30 seconds, and see the result within one minute. Measured through observation after implementation.

## 3. Campaign Planner

### 3.1 Screen Layout

1. Compact title **Smarter Energy Campaigns**, and a short description: *Choose when to encourage households to shift electricity use, then discover how your timing performed.*
2. Permanent badge: *Historical simulation · London smart meter trial* with an available date picker and clear date display.
3. Summary with three pieces of information only, followed by the demand chart next to the decision controls.
4. **Why these hours?** explains the suggestion in place.
5. **What happened last week?** with collapsed details.
6. **Small changes. Collective impact.** followed by a footer explaining the sample scope, source, and links to the existing methodology.

| Summary | Meaning for the User | When Does It Change? |
|---|---|---|
| Expected peak | The hour with the highest individual forecast | When the date changes |
| Suggested hours | Highest combined forecast within the selected duration | When the date or duration changes; remains as a reference upon manual modification |
| Compared with recent days | Text example: *Higher than 85% of recent daily peaks* | Based on the expected peak and previous days' reference, with the number of days in details |

We do not duplicate information in additional cards. We display the mathematical explanation of the percentile on demand. We maintain a clear distinction between the suggested timing and the actual selection.

### 3.2 Chart and Decision Controls

On desktop, the chart occupies roughly 65% and the controls 35%. On mobile, elements stack without horizontal page scrolling, keeping duration, timing selection, and the button close to the chart.

- Before reveal, the forecast line, its peak, and shading for the selected window are shown. The suggestion reference appears if the selection differs. The expandable table shows 24 hours with the forecast only.
- The start time can be chosen from the dropdown or by clicking on the chart, with a keyboard alternative. The interface explicitly displays start and end times.
- The user chooses **Awareness**, **Incentive**, or **No Campaign** to skip the day. No implicit campaign type selection and no ordering based on the percentile.
- Awareness and Incentive use the same calculations. The type affects description, logging, and filtering only. We do not assume a higher response for Incentive.
- Duration is from one to four consecutive hours. After choosing the duration, the system fills in the best timing. It can be modified and restored using the **Use suggested hours** button. The suggestion is recalculated when duration changes, and switching an active campaign type does not erase user-modified timing.
- Manual selection displays a forecast comparison against the suggested window before reveal. The user's selection is never re-presented as the system's recommendation.
- **No Campaign** hides duration, timing, window comparison, and its explanation controls. The day's forecast and percentile remain available. No old hours are saved for the decision.
- The **Reveal actual demand** button requires a valid decision. A snapshot of the selection is saved upon clicking, preventing duplicate submissions. On failure, the draft remains and retrying is possible without logging an incomplete result.

### 3.3 After Reveal

The same side panel transforms into the result. Actual consumption appears as a solid line and the forecast as a dashed line, highlighting the actual peak and decision hours. The table expands to include observed values. The original explanation does not change based on the result.

| State | Displayed Result |
|---|---|
| Timed campaign | Your hours, Actual peak, best actual window of the same duration, Demand coverage, and whether the window included the peak hour |
| No Campaign | Actual peak hour, its value, and its percentile against the same prior reference, plus Decision recorded status. No pass/fail judgment |
| Incomplete actual data | Clarification of inability to evaluate or the missing metric without substituting zero or a false success |

After the result, **Try another day** and **Review performance** appear. Re-running a day starts with the result hidden. The log retains the latest completed decision for each date. An old result is not automatically displayed in the day's planner.

### 3.4 Past Week and Social Impact

A summary shows the most frequent peak hours, average peak, and the number of days the selected window included the peak out of available complete days. **Explore the past week** opens the existing charts and heatmap. Use the preceding seven calendar days only, and state the actual denominator when incomplete. Hide the window statistic when the campaign is skipped.

The social impact section is small, with no new charts or quantitative results. Suggested copy: *When households shift flexible electricity use away from busy hours, small everyday decisions can help balance demand.*

- **Households** — voluntary participation and opportunity for rewards in eligible programs.
- **Energy providers** — planning awareness and incentive campaign hours using data.
- **Communities** — potential to ease coinciding demand and raise awareness.

## 4. Explainable AI in Standard Mode — Option C

### 4.1 What the User Sees

**Why these hours?** displays the reason the period was chosen, followed by the factors that influenced the model's forecast for it. The summary remains visible and the user does not need to open a new page.

> These two hours have the highest combined forecast demand today. Yesterday’s usage and the time of day had the biggest influence on the forecast for these hours.

The first sentence is derived from the sum of the hours, and the second is an example conditional on the local explanation result. Wording changes with duration, factors, and actual direction. It is not assumed that the largest factor raised the forecast.

**See what’s influencing this forecast** opens up to three factors. Each factor has an understandable name and a written direction such as *Raised the forecast* or *Lowered the forecast* compared to the model's baseline value. The **Explore the technical explanation** link opens the matching local explanation in Advanced Mode. No SHAP terminology, column names, or formulas in the standard view.

If the user chooses a different period, the heading remains tied to the suggested hours by name. A separate line is shown for their selection, such as *Your hours cover 98% of the forecast demand in the suggested window.* This does not describe probability of success or expected savings.

### 4.2 How to Build the Explanation

1. Use the same data version, date, model, configuration, training, and target hours used in the forecast. Verify value alignment before summarizing.
2. Fetch local explanation contributions for the suggested hours only. Do not use global feature importance ranking as an explanation for a single day.
3. Map each feature to exactly one understandable group. Review the dictionary against the actual feature list, especially interactions and cyclical features.
4. Sum signed contributions across the window hours and each group's features. The baseline value is counted once per hour. Verify that the sum of baselines and contributions reconstructs the forecast sum within system precision.
5. Rank groups by the absolute value of their **net** contribution. Use the sign of the net value for direction. Display up to three non-negligible factors, without padding with neutral factors. Negligibility threshold and tie-breaking order are implementation details to be tested.
6. Generate sentences using local templates with fixed and variable content. Factors' influence on the forecast level does not prove they are why the window beat a specific alternative.
7. When the explanation is missing or mismatched, keep the arithmetic reason for the selection and display *Detailed forecast drivers are unavailable for this day.* Do not block planning or fabricate drivers. When changing date or duration, ignore any late response belonging to a previous selection.

| Example Features to Review in Repository | Simplified Label |
|---|---|
| y_lag24 | Yesterday’s electricity use |
| y_lag168 | Last week’s electricity use |
| hour_sin and hour_cos | Time of day |
| Day and weekend features | Day of the week or Weekend pattern depending on representation |
| Month features | Seasonal patterns |
| Rolling historical averages if present | Recent consumption trends |

**Language boundaries** — do not automatically attribute forecasts to cooking, returning from work, weather, or public holidays. No uncalibrated confidence percentages and no causal explanations of household behavior. Linking to the technical explanation does not automatically reveal the day's actual values before reveal.

## 5. Performance

### My Decisions

- Four summary metrics only: **Days reviewed** (number of unique logged dates), **Campaigns planned** (number of Awareness and Incentive campaigns), **Peaks covered** (count and percentage of evaluable campaigns that included the peak), and **Average demand coverage** (mean of valid coverage percentages).
- The log displays date, type, hours, actual peak, and result. Filters by type and result. Re-simulation, CSV export, and existing user notes are available.
- The app retains local storage. It clarifies that the log is specific to this browser. If persistent storage fails, it is saved temporarily in the session and an export warning is shown. Do not fabricate a type for legacy campaigns that predate this field.
- Maintain the personal comparison against a fixed schedule on the **same logged days and same duration**, stating the number of days explicitly. It remains separate from the 180-day experiment.
- Empty state displays **Start a simulation**. Do not show 0% when there are no eligible campaigns. **No Campaign** counts toward days only and does not enter timing averages.
- **Engineering Proposal for export** — keep legacy fields and add type, duration, suggested hours, selected hours, and evaluation status. Use empty fields when not applicable, unambiguous dates, and clarify that **Export all CSV** exports the entire log.

### Compare Strategies

Heading **Would the same hours work every day?** followed by duration selection from 1 to 4 hours and fixed schedule start time. Displays a horizontal bar chart for the percentage of days the window included the peak, and a table showing count, denominator, average demand coverage, and missed days. Calculation method details appear on demand.

| Strategy | Pre-Reveal Selection Rule |
|---|---|
| Fixed hours | The same start time chosen by the user across all comparison days |
| Best historical fixed hours | A fixed timing per duration chosen from a prior period and frozen before testing |
| Same day last week | Highest window according to consumption on the corresponding day seven days earlier |
| Ridge | Highest window in the approved Ridge forecasts |
| XGBoost | Highest window in the approved XGBoost forecasts |

**Engineering Proposal** — to choose the best fixed timing, use the validation period prior to testing only, maximizing peak capture rate, then average coverage, then earliest start. Document the objective, period, and settings and save them with the result. Do not optimize the schedule on the test days themselves.

- The comparison runs on 180 shared historical days, i.e., 4,320 hours per complete series, from September 1, 2013 through February 27, 2014 inclusive. It is neither the entire simulation library nor the browser log. The period was previously inspected in an older version, so it must not be described as a completely independent out-of-sample future test.
- Align days, hours, and versions before computing results. When data is missing, indicate that the full comparison is unavailable and specify the gap. Do not display results on different denominators as a complete comparison.
- Use the best **actual** window as a post-reveal evaluation benchmark only. Do not display it as a pre-available strategy.
- Precompute the comparison if possible and reuse it across all sessions. Do not retrain models when switching duration. Do not display empty numbers as a successful experiment or synthetic results as historical data.
- The summary describes observed differences even if the fixed schedule wins. Distinguish between percentage points and relative improvement. Do not infer financial return or realized benefit for households.

## 6. Shared Calculations Reference

Use a single definition across the planner, log, comparison, and export. The hourly demand unit is **kWh per participating household with complete readings in the hour**. The number of households may vary from hour to hour. The sum of hours sums hourly averages and does not represent total London grid consumption.

### Time Windows

A day represents 24 slots according to the recorded trial hour from 00 to 23. Window length `d` is an integer between 1 and 4. Start `s` is between 0 and `24 - d`. End is exclusive. The period 18–20 includes 18 and 19, and a peak at 20 is outside it. End at 24:00 is allowed without extending into the next day. Avoid automatic conversion to the user's device timezone.

```text
sumWindow(x,s,d) = sum(x[s:s+d])
suggestedStart   = argmax_s sumWindow(forecast,s,d)
bestActualStart  = argmax_s sumWindow(observed,s,d)
peakHour(x)      = argmax_h x[h]
peakIncluded     = selectedStart <= peakHour(observed) < selectedStart + d
forecastShare    = 100 × sumWindow(forecast,selectedStart,d) / sumWindow(forecast,suggestedStart,d)
demandCoverage   = 100 × sumWindow(observed,selectedStart,d) / sumWindow(observed,bestActualStart,d)
peakCaptureRate  = 100 × count(peakIncluded) / count(eligibleCampaigns)
missedPeaks      = count(eligibleCampaigns) - count(peakIncluded)
meanCoverage     = mean(valid daily demandCoverage percentages)
```

- Window suggestion maximizes the **sum of forecast demand**. The highest-sum window may differ from the window containing the highest single hour. Do not force the two metrics to match.
- **Engineering Proposal** — review the existing tie-breaking rule first. If none exists, choose the earliest start when sums tie and the earliest hour when peaks tie, using the same rule across all paths.
- Use full precision in selection and evaluation and round on display only. With a zero or invalid denominator, display "Unavailable" and exclude only the affected ratio. Do not replace missing values with zeros.
- Do not confuse peak capture rate across days with demand coverage within a day. The first counts days and the second compares consumption of two windows of the same length.

### Historical Percentile

**Approved** — compare the day's highest hourly forecast against peaks of complete preceding days only. When skipping a campaign, the actual peak's percentile is calculated after reveal against the same reference. No thresholds or colors are used to indicate grid risk.

**Reviewable Engineering Proposal** — the last 30 calendar days before the date, excluding incomplete days and showing the number of days used. If fewer than 7 complete days are available, hide the percentage with a short explanation. Ensure this history is available, as the past-week log window alone does not cover a month. Compute the metric from historical records on the server or precompute as needed.

```text
historicalPercentile = 100 × count(previousDailyPeaks < targetPeak) / count(previousDailyPeaks)
```

Use strict inequality to match the phrase *Higher than*. Do not include the target day's value in the reference. Do not convert the percentile into a peak probability or confidence percentage.

### Synthetic Manual Test Example

Suppose all other hours of the day are zero, and observed values at 17, 18, 19, and 20 are 2, 5, 4, and 1 respectively. Decision duration is 2 hours. Best period is 18–20 with a sum of 9. Someone who chose 17–19 included the peak at 18 and achieved coverage of 7÷9, i.e., 77.8%. Someone who chose 19–21 missed the peak and achieved 5÷9, i.e., 55.6%. Example for calculation testing only.

## 7. Data and Integration with the Existing Project

References used are **Hindcast_London_Complete_Technical_Knowledge_Base.md** for data and methodology, and **WEBSITE_PAGES_OVERVIEW.md** for existing behavior. Decisions in this document supersede previous brainstorming options. The following paths appear in documentation and require verification against the implementation version.

| Documented Source | What Must Be Verified |
|---|---|
| v2/out/ml/predictions.parquet | Selecting approved baseline forecasts for Ridge and XGBoost without duplicating experimental configurations |
| v2/out/benchmarks/predictions.parquet | Weekly benchmark and alignment keys |
| v2/out/ml/local_xai.parquet | Local features, baselines, contributions, and mapping each hour to its forecast |
| gold/eda_hourly_history.parquet or approved equivalent | Observed values, hour completeness, prior history for percentile and week |
| /api/forecast and /api/forecast/compare | Forecast fields, date keys, hiding observed values, and weekly benchmark |
| /api/xai?scope=local | Ability of the existing API to fetch a matching explanation without revealing the day's result |

**Useful facts to calibrate claims** — the original dataset includes 5,561 distinct households across the trial. The current planner uses the midnight XGBoost forecast. The 30.02% MAE improvement of the forecast over Weekly in historical evaluation does not measure a win over a fixed schedule or a savings percentage. New comparison results are computed from actual files only.

### Required Logical Contracts (Not Mandatory API Names)

| Stage | Minimum Content |
|---|---|
| Preparation | Simulation date, version, model, 24 forecasts, pre-date context, percentile and its denominator |
| Suggestion Explanation | Forecast identity, duration, hours, influential groups and their directions, availability status |
| User Decision | Type, date, duration and start when applicable, original suggestion, and notes |
| Reveal | Matching observed series and evaluation result or reason for unavailability |
| Comparison | Test period, duration, strategy, denominator, peak capture, coverage, and missed peaks |

Reuse existing contracts wherever sufficient. Choosing between local computation, precomputed artifact, or Backend modification follows the code review. The planning route must not load the day's actual values or include them in tooltips, tables, or screen reader text before reveal. Hiding applies to the planner experience, as the data is historical and reviewable elsewhere.

## 8. Ordered Implementation Plan

| Phase | Work | Review Output |
|---|---|---|
| 0. Repository Review | Read project instructions, file tree, dependencies, run/build configs, and trace both UIs, data, tests, storage state, and links | Actual file map classified as keep / modify / add, documented run commands, and baseline results |
| 1. Lock Data Contracts | Verify version, table keys, explanation mapping, time coverage, and hiding state | 180-day completeness report and decisions on tie-breaking, percentile, and missing data handling |
| 2. Shared Logic | Separate calculation of windows, peaks, ratios, percentile, comparison, and explanation aggregation from presentation | Unit tests and reproducible comparison results |
| 3. Planner | Adapt Peak Replay, automatic timing, modification, skipping, reveal, integrating Past Week, explanation, and impact | Complete testable journey, including loading and failure states |
| 4. Performance | Integrate log, preserve legacy records, filters, export, and strategy comparison | Two separate tabs with clear denominators and results matching calculations |
| 5. Integration & UI | Links and back navigation, no result leakage, responsiveness, language, clarity, and accessibility | User tests, visual review, and Advanced Mode non-regression review |
| 6. Closure | Run repository test and build commands and document remaining defects | List of changed files, test results, comparison evidence, and readiness status |

**We initially keep** the data pipeline, models, saved forecasts, reveal mechanism, charts, advanced explanation, storage, and export wherever possible. **We modify** navigation, Peak Replay, Past Week, Decision Log, and help content. **We add or reuse** timing calculations, percentile, driver summary, and the comparison experiment. There is no final code file list before reviewing the repository.

## 9. Interface and Accessibility

Light background, navy for text and primary elements, blue for forecast, and a calm teal shade for selection. Distinguish observed and forecast by line style and label as well. Preserve London identity without a hero image pushing decision controls off the first screen. Use short animations on edit and reveal and respect reduced motion preference.

- Full keyboard navigation, visible focus, clear control labels, and alternative text for the chart via the values table.
- Tabs and collapsible sections announce their state to screen readers. After reveal, focus moves to the result heading or the result is clearly announced.
- Do not display synthetic demo data as an original simulation. When the service is unavailable, show a brief reason and a Retry button. For an unavailable date, offer navigation to a valid date.
- Test mobile and desktop with long copy, empty log, and large log, and test the first journey without external explanation.

## 10. Acceptance Checklist Before Closure

All items below are pending until actually implemented.

- [ ] **NAV** Two pages only, with help, legacy links, and returning from Advanced Mode working without losing the draft.
- [ ] **PLAN** No campaign type recommendation. Duration 1–4 hours updates the suggestion automatically. Editing and restoring work from the chart and keyboard.
- [ ] **TIME** Start 00, end 24, tie-breaking, peak at window end, and cases where highest hour differs from highest sum produce consistent results.
- [ ] **BLIND** Inspect planning, explanation, table, and tooltip responses before reveal, and ignore late results when changing the day.
- [ ] **XAI** Baselines and contributions match per hour and per window; aggregation, signs, ranking, and explanation are accurate when duration changes; no fabricated text when data is missing.
- [ ] **XAI LINK** Opens the matching technical explanation and preserves date, model, and reveal state upon return.
- [ ] **HISTORY** Past week and percentile do not include the decision day or the future. Tests for missing history, tied values, and zero denominators pass.
- [ ] **REVEAL** Saved decision matches pre-reveal selection, and the result updates on the same page without duplication upon retry.
- [ ] **SKIP** No duration, start time, pass/fail judgment, or impact on peak capture and coverage rates when skipping a campaign.
- [ ] **LOG** Latest decision per date, legacy log recovery, operation when storage fails, filtering, and export work without data loss.
- [ ] **COMPARE** Five strategies and four durations on the 180 shared days, with the optimized schedule pre-frozen and a sample manually verified. No denominator errors or mixing with the personal log.
- [ ] **COPY** No promises of savings, actual load reduction, or automatic incentive selection. Sample units and historical period are clear.
- [ ] **UI** Mobile, desktop, keyboard, screen reader, contrast, loading/failure states, and first-decision clarity tested.
- [ ] **REGRESSION** Project build and tests pass, and existing Advanced Mode areas work with their data sources and explanations.
- [ ] **HANDOFF** Document what changed, what was actually run, and remaining limitations, then close the website phase before moving to presentation materials.

**Developer starting point** — open the repository, identify the version, run the baseline, then trace a single day from date selection to forecast, explanation, reveal, and log. Use this journey to identify the files and data contracts that need to change before writing the UI.