# Hindcast London — Complete Website Pages Overview

This document provides a complete, page-by-page functional description of **Hindcast London** from a user's perspective. It covers the global layout, mode switching, every page and dialog in **Standard Mode**, and every page, nested sub-tab, interactive panel, and fallback view in **Advanced Mode**.

---

## 1. Global Structure & Mode Switching

Hindcast London is organized into two distinct user experiences:

- **Standard Mode** (the default experience when opening the website): A streamlined, interactive peak-demand replay studio built around three focused pages (**Peak replay**, **Past week**, and **Decision log**) plus an on-demand help dialog.
- **Advanced Mode**: A full analytical and scientific workspace featuring an introductory landing page (**London at Midnight.**), eight main analytical workspaces (**Overview**, **Energy Analytics**, **Forecast Lab**, **Model Performance**, **Explainable AI**, **Data Engineering**, **Methodology**, and **Contributors**), and a fallback **Page Not Found** screen.

### Standard Mode Global Chrome

- **Accessibility Skip Link:** A hidden-until-focused **Skip to exercise** link at the very top jumps keyboard focus directly to the main exercise content.
- **Top Navigation Bar:**
  - **Brand Logo (left):** Displays the site emblem alongside the **Hindcast London** wordmark; clicking it returns to **Peak replay**.
  - **Main Navigation Links (center):** Three top-level links that preserve the currently selected replay date as the user moves between them:
    1. **Peak replay**
    2. **Past week**
    3. **Decision log**
  - **Utility Actions (right):**
    - **How to play** icon button (question-mark icon) that opens the **How peak replay works** modal dialog.
    - **Advanced Mode** button that switches directly into Advanced Mode.
- **Footer:**
  - Left side displays the scope and release notice: *"London Datastore · Participating trial homes only · Historical data · [current release identifier]"*.
  - Right side displays a **Sources & methods** link that opens the **Methodology** page in Advanced Mode.
- **Global Connection & Data Availability States:**
  - While loading the replay library, the page displays the status message *"Opening the replay library…"*.
  - If historical replays are unavailable (or if the service is offline or running in synthetic testing mode), an alert box displays: *"Historical replays are unavailable. Start the Business Edition release server and try again."* with a **Retry** button.
  - If the user navigates to a date not in the replay library, an alert box displays: *"That day has no replay."* with a **Open the first date** link.
  - If browser storage is unavailable when saving a decision, a session warning banner states: *"Browser storage is unavailable. Export your log before leaving this session."*

### Standard Mode Help Dialog — "How peak replay works"

- **How It Opens:** Triggered by clicking the **How to play** help icon button in the Standard Mode top navigation bar.
- **Header:** Displays the title **How peak replay works** and a **Close** (×) button.
- **Contents:**
  - A numbered three-step walkthrough:
    1. **Read the forecast.** Explains the scenario: running a programme that asks households to shift electricity use away from busy hours, with one request allowed per day.
    2. **Set the hours.** Instructs the user to choose the request duration and start time to cover the busiest hour and as much demand as possible, and notes that **Past week** provides clues.
    3. **Reveal and review.** Explains revealing actual peak usage, comparing the chosen window against the busiest same-length window, and noting that the log keeps the latest decision per date in the current browser.
  - Two explanatory paragraphs covering replay timing (each replay starts at midnight on a past date), the unit definition (kWh = kilowatt-hours), the dynamic complete-home averaging rule, recorded trial clock timing, and the scope disclaimer (historical exercises cannot estimate actual customer response, energy saved, or current London demand).
- **Navigation Link:** Includes an **Explore Advanced Mode** link at the bottom of the dialog.

### Advanced Mode Global Chrome

- **Atmospheric Backdrop:** Full-viewport London imagery with a dark overlay behind all pages (a dedicated midnight scene on the Advanced Mode landing page and an internal backdrop on workspace pages).
- **Accessibility Skip Link:** **Skip to main content** link at the top of the page.
- **Global Alert Banners (Conditional):**
  - If running in synthetic testing mode, a full-width warning banner displays: *"SYNTHETIC FIXTURE MODE ([release]) — Development testing only; never publish as authentic results."*
  - If the release connection fails, an alert banner displays the error code and message alongside a **Retry connection** button.
- **Top Navigation Bar:**
  - **Brand Logo (left):** Displays the **Hindcast London — London Energy Forecasting** logo; clicking it exits Advanced Mode and returns to **Peak replay** in Standard Mode.
  - **Primary Workspace Navigation (center):** Eight workspace links with icons and active highlighting:
    1. **Overview**
    2. **Energy Analytics**
    3. **Forecast Lab**
    4. **Model Performance**
    5. **Explainable AI**
    6. **Data Engineering**
    7. **Methodology**
    8. **Contributors**
  - **Responsive Mobile Toggle (right, on narrow screens):** A **Menu** / **Close** button expands or collapses the workspace navigation list.
- **Exit Strip:** Directly beneath the top navigation bar on every Advanced Mode page sits a dedicated **← Exit Advanced Mode** link that returns the user to Standard Mode (**Peak replay**).
- **Footer:**
  - **Left:** **Hindcast London** logo linking back to Standard Mode (**Peak replay**).
  - **Center:** Scope statement (*"Participating London trial households only (not London-wide city grid demand) · London Datastore & Open-Meteo ERA5 (CC-BY-4.0)"*), followed by the active **Release** identifier and mode, and links to **Methodology & Governance**, **Contributors**, and **GitHub** (opens the external project repository in a new tab).
  - **Right:** Version pill reading **v2.0**.

### How Switching Between Standard Mode and Advanced Mode Works

- **Entering Advanced Mode from Standard Mode:**
  - Clicking **Advanced Mode** in the top navigation bar opens the **Advanced Mode Landing Page** ("London at Midnight.").
  - Clicking **Explore Advanced Mode** inside the **How peak replay works** dialog opens the **Advanced Mode Landing Page**.
  - Clicking **Inspect in Advanced Mode** inside the **About this replay** card on **Peak replay** opens **Forecast Lab** directly pre-loaded to the exact same midnight date and XGBoost forecast.
  - Clicking **Sources & methods** in the Standard Mode footer opens the **Methodology** page directly in Advanced Mode.
  - Navigating directly to any Advanced Mode page displays the brief loading message *"Opening Advanced Mode…"* while the Advanced Mode workspace loads.
- **Returning to Standard Mode from Advanced Mode:**
  - Clicking **← Exit Advanced Mode** in the top bar returns immediately to **Peak replay**.
  - Clicking the **Hindcast London** logo in either the Advanced Mode header or footer returns to **Peak replay**.
  - Clicking **Return to Peak Replay** on the **Page Not Found** screen returns to **Peak replay**.
- **Scroll Behavior:** Changing pages in either mode automatically scrolls the window back to the top (unless jumping to an in-page section anchor).

---

## 2. Standard Mode (Non-Advanced Mode) — Every Page

Standard Mode provides a guided historical electricity peak-shifting exercise across three linked pages. All replay dates come from the historical London smart-meter trial library, and each day's exercise uses the midnight XGBoost forecast with actual observed demand hidden until revealed by the user.

---

### 2.1 Peak Replay (Default Home Page)

#### Page Purpose
Allows the user to replay a historical midnight 24-hour electricity demand forecast, choose a 1-to-4-hour demand-shift window to catch the day's busiest hour, and then reveal actual observed demand to review how well their window performed.

#### Hero / Header Area
- **Illustration:** A stylized London riverside skyline illustration featuring the Thames, Westminster, and the London Eye behind the header copy.
- **Eyebrow:** **Historical replay · London smart meter trial**
- **Title:** **Can you catch the peak?**
- **Subtitle:** *"Choose when to ask homes to shift electricity use. Reveal the day to see if your window caught the busiest hour."*

#### Controls, Filters & Inputs
- **Replay Day Selector Bar** (shared with **Past week**):
  - **Previous replay** chevron button (disabled on the first available date).
  - **Replay date** dropdown displaying the currently formatted date (weekday, day, month, year) and listing every available historical date in the library.
  - **Next replay** chevron button (disabled on the last available date).
  - **Progress Counter:** Displays *"Day X of Y"* showing the current position in the replay library.
  - **Random day** button (shuffle icon): Jumps to a different randomly chosen replay date (disabled if fewer than two dates exist).
- **Interactive Demand Chart Controls:**
  - Hovering, focusing, or tapping any of the 24 hourly columns inspects that hour's values in a floating callout bubble.
  - Before reveal, clicking/tapping any hour on the chart moves the start of the user's shift window to that hour (clamped so the window stays within 00:00–24:00).
- **Your Shift Window Panel (Pre-Reveal Controls):**
  - **Duration** segmented buttons: **1 hr**, **2 hr** (default), **3 hr**, **4 hr**. Selecting a new duration adjusts the window length; if the user's current window was on the busiest forecast stretch, it automatically snaps to the busiest forecast stretch for the new duration, otherwise it keeps the start hour (clamped to fit before midnight).
  - **Time window** dropdown: Lists every valid contiguous time span for the chosen duration (for example, `00:00–02:00` through `22:00–24:00` for a 2-hour window; default start is `17:00`).
  - **Forecast Tip Button (Conditional):** When the user's selected window is not the busiest stretch in the forecast, displays a clickable button reading *"Try the busiest forecast hours · [start–end]"* that snaps the window to the highest-demand forecast stretch. When already on that stretch, displays the static note *"This is the busiest [N]-hour stretch in the forecast."*
  - **Add a decision note** expandable disclosure: Contains a text area (*"Why these hours?"*, up to 360 characters) for recording optional reasoning; automatically opens if a draft note already exists for the current date.
  - **Reveal actual demand** primary action button (changes to *"Revealing…"* while loading): Unlocks observed demand for the day and saves the decision to the browser's decision log.
- **Post-Reveal Action Buttons:**
  - **Try another day** primary button: Advances to the next date in the replay library (wrapping back to the first date after the last).
  - **Review decision log** link: Navigates to **Decision log**.

#### Main Content, Cards & Visuals
- **Electricity Demand Chart Card:**
  - **Title & Status Badge:** **Electricity demand** paired with a status badge reading **Actuals hidden** (lock icon) before reveal, changing to **Actuals revealed** (check icon) after reveal.
  - **Unit Subtitle:** *"Average electricity use per participating home each hour (kWh)"*.
  - **Legend:** Displays **Forecast**, **Your window** (shaded vertical band), and—after reveal—**Observed**.
  - **Plot Area:** A smooth 24-hour curve (00:00 to 23:00, with ticks every 4 hours plus 23:00) over five horizontal gridlines. The shaded selection band highlights the chosen shift window. A marker dot and floating callout bubble highlight either the hovered hour or, by default, the peak hour (*"Peak · HH:00"* pre-reveal; *"Actual peak · HH:00"* post-reveal) showing exact values to 3 decimal places. After reveal, the forecast curve becomes dashed and the solid observed demand curve appears over it.
  - **Footer Guidance & Expandable Table:** Displays *"Tap the chart to move your window"* (pre-reveal) or *"Inspect any hour"* (post-reveal), paired with an expandable **Hourly values** disclosure containing a 24-row table captioned **kWh per home** with columns **Hour**, **Forecast**, and (post-reveal) **Observed**.
- **Right-Hand Action / Review Sidebar:**
  - **Pre-Reveal State ("Your shift window"):** Presents the prompt *"When would you ask households to use less electricity?"*, all shift-window controls, the **Reveal actual demand** button, and the helper caption *"Saves your latest choice for this date in this browser."*
  - **Post-Reveal State ("Replay result"):** Replaces the form with a scored summary showing:
    - Verdict heading: **You caught the peak** (if the observed peak hour falls inside the chosen window) or **The peak fell outside**.
    - Peak summary: Observed peak hour and kWh per home, compared against the hour the forecast had pointed to.
    - Comparison pair: **Your window** (`HH:00–HH:00`) vs. **Busiest [N]h** (`HH:00–HH:00`).
    - Coverage score & coaching feedback: Percentage of the busiest same-length window's observed usage covered by the user's hours, plus timing advice (*"Try starting [X]h earlier/later in a replay of this day."* or *"Your timing matched the busiest window."*).
- **Bottom Three-Card Insights Strip:**
  1. **Previous seven days:** Reports how many of the prior seven complete days had their observed peak inside the user's currently selected window (or *"No complete days available."*), with a **See hourly patterns** link.
  2. **Forecast usage in your window** (changes to **Observed usage in your window** after reveal): Shows the summed kWh across the hourly home averages inside the chosen window, with the note *"Actual savings depend on household response and aren't measured here."*
  3. **About this replay:** Summarizes that this is a midnight forecast for the London trial counting only homes with complete readings each hour, with an **Inspect in Advanced Mode** link.

#### Interactive States & User Flow
- **Loading & Error States:** Displays *"Loading the midnight forecast…"* while fetching; on failure displays *"Couldn't load this forecast."* with a **Retry** button. If revealing fails, shows an inline alert *"The reveal failed. Try again."*
- **Draft Preservation:** While unrevealed, the user's chosen start hour, duration, and note are retained if they visit **Past week** and return to the same date. Changing to a different replay date resets the view to its blind unrevealed state so observed values are never carried across dates.
- **Saving to Browser:** Clicking **Reveal actual demand** automatically records (or overwrites) the latest decision for that specific date in the browser's decision log.

#### Navigation & Links
- **See hourly patterns** → Opens **Past week** for the same replay date.
- **Inspect in Advanced Mode** → Opens **Forecast Lab** in Advanced Mode for the same midnight date and XGBoost method.
- **Review decision log** (post-reveal) → Opens **Decision log**.
- Top bar and footer links navigate to **Past week**, **Decision log**, **Advanced Mode**, and **Methodology**.

---

### 2.2 Past Week

#### Page Purpose
Displays observed hourly electricity consumption across the seven days immediately preceding the selected replay date so the user can spot recurring peak hours before choosing a shift window.

#### Hero / Header Area
- **Illustration:** Same riverside London skyline illustration as **Peak replay**.
- **Eyebrow:** **Historical replay · London smart meter trial**
- **Title:** **The past week**
- **Subtitle:** *"Look for recurring peaks before you choose when to ask households to shift their electricity use."*

#### Controls, Filters & Inputs
- **Replay Day Selector Bar:** Identical to **Peak replay** (**Previous replay**, **Replay date** dropdown, **Next replay**, *"Day X of Y"* indicator, and **Random day** button).
- **Interactive Hour Selection (Three Synchronized Ways):**
  - Clicking any of the 24 hourly column header buttons (`00` through `23`) at the top of the heatmap.
  - Clicking any cell inside the 7-day × 24-hour heatmap grid.
  - Selecting an hour (`00:00` through `23:00`) from the **Inspect hour** dropdown (defaults to `19:00`).

#### Main Content, Cards & Visuals
- **Main Pattern Card ("Which hours were busiest?"):**
  - **Header Row:** Heading **Which hours were busiest?** and a **Plan [short replay date]** link on the right.
  - **Explanation:** *"Observed usage before the replay date. Darker squares mean higher average use per home. A dot marks the peak on each complete day."*
  - **7-Day × 24-Hour Heatmap Grid:** Rows represent each of the seven prior dates (short date format), and columns represent hours `00` through `23`. Cells are shaded in deeper green for higher average kWh per home and grey for unavailable/missing readings. A solid dot (`●`) marks the single peak hour on each complete 24-hour day.
  - **Dynamic Live Summary Heading:** Announces *"[HH:00] was the peak on [X] of [Y] complete days."* and updates immediately whenever the inspected hour changes.
  - **Hour Breakdown Table:** Displays three columns—**Date**, **At [selected HH:00]** (value in kWh to 3 decimal places, or `—` if unavailable), and **Peak hour** (the day's peak time, or *"Incomplete"* if any hour on that day was missing).
  - **Footer Note:** *"Times follow the recorded clock. A home counts only if it has complete readings for that hour. Missing readings are shown in grey."*

#### Interactive States & User Flow
- **Default State:** Loads the 7-day pre-origin history for the selected replay date and highlights hour `19:00` by default.
- **Reactive Updates:** Switching dates via the day selector bar reloads the preceding seven days for the new date. Selecting a different hour highlights that column across the heatmap and updates both the live peak-count summary and the middle column of the table.
- **Loading & Error States:** Shows *"Loading the midnight forecast…"* while loading and *"Couldn't load this forecast."* with a **Retry** button on failure.

#### Navigation & Links
- **Plan [short replay date]** → Returns to **Peak replay** for that same date (preserving any unrevealed draft window and note).
- Top bar and footer links navigate to **Peak replay**, **Decision log**, **Advanced Mode**, and **Methodology**.

---

### 2.3 Decision Log

#### Page Purpose
Tracks every revealed replay decision saved in the current browser, summarizes hit-rate performance, tests how a fixed daily schedule would have compared, and lets the user export all logged decisions to a CSV spreadsheet.

#### Hero / Header Area
- **Illustration:** Same riverside London skyline illustration.
- **Eyebrow:** **Historical replay · London smart meter trial**
- **Title:** **Your decision log**
- **Subtitle:** *"Review past choices, compare timing and take the results to your next team discussion."*

#### Controls, Filters & Inputs
- **Export all CSV** button (populated state): Downloads a CSV file containing all saved decisions with columns: **Replay date**, **Start**, **End**, **Observed peak**, **Busiest start**, **Peak included**, **Usage vs busiest window (%)**, and **Note**.
- **Fixed-Schedule Comparison Controls** (inside the *"Would the same hours work every day?"* card):
  - **Duration** dropdown: **1 hr**, **2 hr**, **3 hr**, **4 hr** (defaults to the duration of the most recent logged decision).
  - **Fixed hours** dropdown: Lists all valid contiguous time windows for the selected duration (defaults to `17:00`).
- **Filter decisions** dropdown: Filters the displayed decision cards by **All decisions** (default), **Peak included**, or **Peak missed**.

#### Main Content, Cards & Visuals
- **Empty State (Before Any Reveals):**
  - Heading: **No decisions yet**
  - Description: *"Choose a time window and reveal a day. Your latest choice for each date will appear here, saved in this browser."*
  - Action link: **Start a replay**.
- **Populated State:**
  - **Headline Summary:** Displays **Peak included on [X] of [Y] days** alongside the **Export all CSV** button.
  - **Helper Note:** *"Latest decision per day on this browser. Percentages compare observed usage in your hours with the busiest same-length window. Replaying starts with actuals hidden."*
  - **Fixed-Schedule Comparison Panel ("Would the same hours work every day?"):**
    - Subtitle: *"Test a recurring schedule against your logged decisions of the same duration."*
    - Live comparison readout: Compares how many observed peaks fell within the selected fixed window versus how many were caught by the user's own choices across all logged days of that same duration (*"[X] of [N] peaks fell in the fixed window. Your own choices included [Y] of [N]. This comparison covers only the days you played."*). If no logged decisions match the chosen duration, displays *"No decisions of this length yet. Choose another duration or play a new date."*
  - **Logged Decision Cards:** One card per saved date (newest first), each showing:
    - Header: Full formatted date paired with status (**Peak included** or **Peak missed**) and a **Replay** link.
    - Metrics line: **Your window**, **Peak**, **Busiest**, and **Usage ratio** (percentage).
    - Optional quoted block displaying the user's saved decision note (if one was entered).
  - **Empty Filter State:** If the active filter matches zero cards, displays *"No matching decisions."*

#### Interactive States & User Flow
- **One Entry Per Date:** Replaying and revealing a date that is already in the log replaces its previous entry with the latest decision and moves it to the top.
- **Browser Persistence:** Decisions persist across refreshes in the current browser for the active data release.

#### Navigation & Links
- **Start a replay** (empty state) → Opens **Peak replay** for the current date.
- **Replay** (on each logged decision card) → Opens **Peak replay** for that specific historical date (with actuals hidden again).
- Top bar and footer links navigate to **Peak replay**, **Past week**, **Advanced Mode**, and **Methodology**.

---

## 3. Advanced Mode — Every Page & Sub-Tab

Advanced Mode opens the complete analytical, forecasting, explainability, data-lineage, and governance platform across nine main pages plus a fallback Page Not Found view.

---

### 3.1 Advanced Mode Landing Page ("London at Midnight.")

#### Page Purpose
Serves as the entry hub for Advanced Mode, presenting the historical study scale, a live blind 24-hour midnight forecast preview, direct links to all eight workspaces, a pipeline transformation overview, interactive capability previews, and headline evaluation results.

#### Hero / Header Area
- **Visual Stage:** Full-width Westminster midnight artwork with a subtle animated wave overlay and an art attribution caption (*"Conceptual Westminster architectural artwork · Scientific observations from participating London smart-meter trial households (Nov 2011–Feb 2014)."*).
- **Eyebrow:** **London Energy Forecasting Platform**
- **Title:** **London at Midnight.**
- **Tagline:** **A day predicted before it began.**
- **Lead Copy:** Explains standing at midnight on a historical London trial date with seven days of measured electricity behind and 24 hours ahead, inspecting a blind forecast, revealing actuals by choice, and tracing every hour to feature attributions and the data pipeline.
- **Documented Trial Scale Pill:** Displays animated counters for audited raw half-hour readings, participating London trial households, and hourly panel labels.
- **Primary Action Buttons:**
  1. **Begin the Replay →** (launches **Forecast Lab** for the default origin and XGBoost)
  2. **Explore Data Pipeline** (opens **Data Engineering**)
  3. **Explore Workspaces** (scrolls down to the eight-workspace grid)
  4. **Read Methodology** (opens **Methodology**)

#### Controls, Filters & Inputs
- **Inside the Platform Preview Tabs:** Three interactive tabs switching descriptive summaries and direct launch links:
  1. **Forecast Replay** (default)
  2. **Energy Analytics**
  3. **Explainable AI**
- **Error Retry Buttons (Conditional):** Appears if loading release metadata or the default replay preview fails.

#### Main Content, Cards & Visuals
- **Live Synchronized Blind Replay Preview Box:**
  - Header showing **Historical Midnight Replay · [Default Date]**, a gold badge **Blind · Actuals Hidden**, and metadata summary (origin, XGBoost method, recorded meter clock).
  - **Dual-Scale Replay Chart:** Shows the compressed 7-day (168-hour) observed history on the left, a vertical dashed gold **Midnight 00:00** divider, and the 24-hour blind XGBoost forecast curve on the right (`00:00–23:00`). Actuals are strictly hidden.
  - Footer note explaining that the default origin was chosen strictly by data completeness (independent of error), stating the measurement unit, and noting trial-panel scope.
- **Explore the Platform (Eight Analytical Workspaces) Card:**
  - Eyebrow **Eight Analytical Workspaces**, heading **Explore the Platform**, and a status badge summarizing available origins and seven primary methods.
  - Numbered (`01`–`08`) grid of clickable workspace cards for **Overview**, **Energy Analytics**, **Forecast Lab**, **Model Performance**, **Explainable AI**, **Data Engineering**, **Methodology**, and **Contributors**, each with an icon and one-line summary.
- **From Half-Hour Meter Readings to Hourly Panel Demand Card:**
  - Badge indicating the complete-home hourly average target.
  - Two side-by-side explanation boxes:
    - **Illustrative Teaching Example:** Demonstrates how a home with two valid half-hour readings (`0.20 + 0.30 = 0.50 kWh`) is included while a home with only one reading (`0.25 kWh`) is excluded from both numerator and denominator.
    - **Verified Pipeline Lineage:** Summarizes the progression from 168 raw blocks → Bronze → Silver (115,453 exact intra-file duplicates removed; 0 conflicting keys) → Gold BASE (19,864 contiguous hours; 1 terminal null preserved) → Retrospective ERA5 weather ENRICH (blocked from predictive models), with an inline link **Inspect all 6 pipeline stages & feature dictionary →**.
- **Inside the Platform Card:** Tabbed capability overview for **Forecast Replay**, **Energy Analytics**, and **Explainable AI**, each paired with its launch button.
- **Scoped Historical Evaluation Evidence (A4.final) Card:**
  - Warning badge **V1-Exposed Historical Test Window** and a **Mandatory Scope Disclosure** banner noting that the 4,320-hour final test window (`2013-09-01` to `2014-02-28`) was previously exposed in V1 and does not automatically generalize to future years or citywide demand.
  - Three KPI cards:
    1. **Validation-Selected Trained Model:** XGBoost final test MAE, configuration identifier, and 4,320 test hours.
    2. **Validation-Selected Benchmark:** Weekly benchmark MAE and XGBoost's percentage MAE reduction vs. Weekly.
    3. **Paired Daily MAE Delta (7d Block Bootstrap):** 95% moving-block bootstrap confidence interval for XGBoost minus Weekly across 180 paired days (2,000 replicates), with clarification that it is not an hourly forecast band.
  - Bottom action links: **Inspect Model Performance & Export CSV →**, **Read Methodology & Governance**, and **View GitHub Repository ↗**.

#### Interactive States & User Flow
- Loads the default blind replay preview automatically on entry; shows skeleton placeholders while loading and retryable error banners if unavailable.
- Clicking any of the three **Inside the Platform** tabs immediately switches the panel copy and CTA button.

#### Navigation & Links
- Direct links to all eight workspaces, **Forecast Lab** (pre-loaded to default origin + XGBoost), **Explainable AI** (pre-loaded to local XGBoost explanation at default origin, hour 20), **Data Engineering**, **Model Performance**, **Methodology**, and the external **GitHub** repository.

---

### 3.2 Overview ("Platform Overview")

#### Page Purpose
Provides an executive summary of the entire platform: trial dataset scale, end-to-end data pipeline overview, scoped final-test evaluation table across all seven methods, the 24-hour panel demand profile, quick links to core workspaces, and primary data sources.

#### Hero / Header Area
- **Eyebrow:** **Executive Summary · Verified Trial Panel**
- **Title:** **Platform Overview**
- **Subtitle:** *"Verified study scale, historical trial-panel demand profile, scoped A4.final evaluation summary, and primary data sources across Hindcast London."*
- **Header Pills:** **Nov 2011 – Feb 2014** and **827d / 4,320h test**.

#### Controls, Filters & Inputs
- **Seasonal Deep-Link Pills:** Four clickable season pills (**DJF · Winter**, **MAM · Spring**, **JJA · Summer**, **SON · Autumn**) above the 24-hour demand chart that jump directly to that season's profile inside **Energy Analytics**.
- **Expandable Table Toggle:** **View tabular data (24 hours)** disclosure beneath the 24-hour chart.
- **Retry Controls (Conditional):** Error banners with **Retry** buttons appear if release metadata or diurnal profile data fails to load.

#### Main Content, Cards & Visuals
- **Panel vs. City Scope Notice Banner:** Explains the complete-home hourly average measurement unit, states that results represent participating trial households rather than citywide demand, and includes a **Read Methodology & Clock Policy →** button.
- **Four Top KPI Cards (Animated Counters):**
  1. **Audited Raw Readings (Half-Hour):** Total raw rows plus valid Silver reading count across 168 raw files.
  2. **Valid Participating Households:** Total valid households in diagnostics, noting the dynamic hourly count.
  3. **Canonical Hourly Labels (BASE):** Defined hourly labels out of total grid hours (noting 1 terminal null) and complete 24-hour days out of total calendar days.
  4. **Verified Forecast & XAI Coverage:** Eligible origins count, total primary prediction points, and local XAI keys count.
- **Project at a Glance Card:** Five bulleted pillars covering raw reading audits, blind-safe midnight feature engineering, seven-method evaluation, Explainable AI reconciliation, and blind-reveal/governance enforcement.
- **The End-to-End Pipeline Card:** Four clickable medallion stage tiles (**Raw Data**, **Bronze**, **Silver**, **Gold**) showing row/target counts and linking directly to the corresponding stage in **Data Engineering**, plus an **Inspect Pipeline →** button.
- **Final Test Evaluation Summary (A4.final · 4,320 Hours) Card:**
  - **Historical Exposure** warning banner.
  - Comparison table with columns: **Method**, **Frozen Config**, **Role** (badge), **Test MAE**, **Test RMSE**, **Skill vs. Weekly** (color-coded positive/negative percentage or `ref`), and **Support** (days / hours).
  - Footer caption reporting the paired 7-day moving-block bootstrap delta and confidence interval.
  - Header link **Full Performance Explorer →**.
- **24-Hour Trial Panel Demand Profile (All Periods) Card:**
  - Badge showing complete days and valid hours.
  - Note pointing out the evening peak (19:00) and overnight trough (04:00), followed by the four seasonal deep-link pills.
  - **24-Hour Panel Demand Profile Line Chart:** Displays the hourly median line (`00:00` to `23:00`) surrounded by a shaded IQR (`Q25–Q75`) band, with hover tooltips showing median, IQR, and hour support.
  - **Expandable Tabular Data Disclosure:** 24-row table with columns **Hour**, **Median**, **Q25**, **Q75**, **IQR**, **Hours**, and **Days**.
  - Action buttons: **Open Forecast Lab →**, **Explore Energy Analytics →**, **Inspect Data Engineering →**, and **Explainable AI →**.
- **Three Workspace Showcase Cards:** Clickable summary cards for **Energy Analytics**, **Explainable AI**, and **Data Engineering**.
- **Primary Sources & Project Info Cards:**
  - **Primary Sources:** External links (opening in new tabs) to the dataset and weather sources (London Datastore SmartMeter dataset, Open-Meteo Historical Weather, etc.).
  - **Project Info & Governance:** Three-column summary of **Scope**, **Datasets**, and **Protocol** (linking to **Methodology & Governance →**).

#### Interactive States & User Flow
- Shows loading skeletons independently for metadata and the 24-hour profile chart.
- Expanding **View tabular data** reveals the exact 24-hour quantile table inline.

#### Navigation & Links
- Medallion pipeline tiles → **Data Engineering** pre-selected to Raw, Bronze, Silver, or Gold.
- Seasonal pills → **Energy Analytics** (**Consumption Patterns** tab pre-filtered to that season).
- **Open Forecast Lab →** → **Forecast Lab** (default origin + XGBoost).
- **Full Performance Explorer →** → **Model Performance**.
- **Read Methodology & Clock Policy →** / **Methodology & Governance →** → **Methodology**.
- External links in **Primary Sources** open in new browser tabs.

---

### 3.3 Energy Analytics

#### Page Purpose
Provides a five-tab historical exploratory data analysis (EDA) suite examining monthly/daily demand trends, intraday/weekly/seasonal consumption patterns, observational ERA5 weather relationships, household panel coverage and data quality, and time-series autocorrelation diagnostics.

#### Hero / Header Area
- **Eyebrow:** **London Energy Forecasting Platform · Y4 Analytical Suite**
- **Title:** **Energy Analytics**
- **Subtitle:** Describes empirical exploration of participating London smart-meter households (Nov 2011–Feb 2014) traced to verified records in **kWh per complete home-hour**.
- **Header Action Buttons:** **Open Forecast Lab**, **View Data Dictionary** (opens **Data Engineering**), and **Read Methodology**.
- **Metadata Pills:** **19,864 grid hrs · 19,863 valid y**, **827 complete 24h days**, and **ERA5 weather: observational only · Methods →**.
- **Five-Tab Navigation Bar** (supports mouse clicks and Left/Right/Home/End keyboard navigation; preserves compatible filter selections like period, season, and day type across tabs):
  1. **Historical Trends** (*"Monthly evolution, daily series & YoY"*)
  2. **Consumption Patterns** (*"Intraday, weekday/weekend, 7×24 & seasons"*)
  3. **Weather & Energy** (*"5 ERA5 fields, bins & Spearman ρ"*)
  4. **Data Quality & Coverage** (*"Cohort scaling, span coverage & F1 bands"*)
  5. **Time Series Diagnostics** (*"Raw & Δ24h ACF (0–336h) & recurrence"*)

---

##### Sub-Tab 3.3.1: Historical Trends

- **Controls, Filters & Inputs:**
  - **Evaluation / Calendar Window** dropdown: Full Trial History (Nov 2011–Feb 2014), Train Window (Jul 2012–Jun 2013), CV Folds F1–F5 (Feb 2013–Jun 2013), Validation Window (Jul 2013–Aug 2013), Exposed Final Test (Sep 2013–Feb 2014), 2011 (Partial), 2012 (Full Leap Year: 366d), 2013 (Full Year: 365d), 2014 (Partial).
  - **Day-Type Scope (Monthly & YoY)** segmented buttons: **All Days**, **Weekdays**, **Weekends**.
  - **Reset Filters** button (appears when any non-default filter is active).
  - **Chart-Specific Controls:**
    - Monthly chart: **Show Mean Overlay** / **Mean Overlay: On** toggle button.
    - Daily trajectory chart: Metric selector (**24h Panel Sum**, **Daily Peak**, **Evening − Off-Peak**), **Split Windows: On** / **Show Split Windows** toggle button, **From** and **To** date-range zoom sliders (minimum 14-day window), and **Reset Zoom** button when zoomed.
    - Daily records table: Date search box (*"Filter date (e.g. 2012-02 or 2014-02-28)…"*), plus **← Prev** and **Next →** pagination (25 rows per page).
    - Year-over-year chart: **Show IQR Bands** / **IQR Bands: Visible** toggle and **Relative Δ (%)** vs. **Absolute Δ (kWh)** segmented toggle.
- **Main Content, Cards & Visuals:**
  - **4-Card KPI Strip:** **Pooled Window Median**, **Highest Monthly Median**, **Lowest Monthly Median**, and **Daily Panel Support & Record Peak** (updates dynamically with zoom window).
  - **Section 1A — Historical Electricity Consumption per Complete Home (Notebook Analysis A1):**
    - Dynamic evidence insight box with seasonal swing multiplier and a **Denomination & Cohort Guardrail** explaining onboarding growth from 41 to 5,526 complete homes.
    - **Dual-Panel Monthly Evolution Chart:** Upper panel plots monthly median line, shaded IQR (`Q25–Q75`), optional dashed mean overlay, and annotated peak/trough dots; lower panel plots zero-anchored monthly median complete-home bars color-coded by rollout phase. Includes an interactive top inspector readout bar updated on hover/focus.
    - Expandable **Underlying Monthly Evolution Table** (Year-Month, Median kWh, Q25, Q75, IQR, Mean kWh, Median Complete Homes, Span Coverage %, valid hours, calendar days).
  - **Section 1B — Daily Panel Trajectory & Peak-Hour Stability (Y4):**
    - **Zoomable Daily Series Chart:** Plots the chosen daily metric across days with optional translucent Train / Val / Exposed Test window shading, dashed markers for incomplete boundary days, and hover inspection bar.
    - **Daily Peak-Hour Concentration Bar Chart:** Synchronized to the active zoom range; shows the percentage and day count for each hour of the day that was the daily peak, plus a badge reporting the percentage falling in `18:00–21:00`.
    - **Boundary Completeness Rule** insight box explaining why incomplete boundary days retain explicit null sums rather than zeroes.
    - Expandable **Searchable Daily Panel Records** table (Date, Daily Panel Sum, Peak Hour, Peak Level, Evening Mean 17–21, Off-Peak Mean 00–05, hour count, Complete/Incomplete status badge).
  - **Section 1C — Year-over-Year Monthly Comparison (2012 vs. 2013) (Notebook Analysis A2):**
    - Dynamic narrative highlighting the largest upward and downward monthly shifts plus a **Comparability & Partial-Year Guardrail** (leap year 2012, cohort size differences, and partial years 2011/2014).
    - **Dual-Panel YoY Chart:** Upper panel overlays 2012 vs. 2013 monthly medians (with optional IQR bands); lower panel shows diverging monthly change bars (`2013 minus 2012`) in `%` or `kWh`, with a live hover inspector.
    - Expandable **2012 vs. 2013 Matched Month-by-Month Evidence Table & Partial Boundary Years**, containing the 12-month comparison table plus a separate table for the 4 partial boundary-year months (`2011-11`, `2011-12`, `2014-01`, `2014-02`).

---

##### Sub-Tab 3.3.2: Consumption Patterns

- **Controls, Filters & Inputs:**
  - **Protocol Window** dropdown: Full Trial History, Train, CV Folds F1–F5, Validation, Exposed Final Test.
  - **Meteorological Season (A3, A4 & A5)** pill group: **All Seasons**, **DJF · Winter**, **MAM · Spring**, **JJA · Summer**, **SON · Autumn**.
  - **Day Type (A3 & A6)** segmented buttons: **All**, **Weekday**, **Weekend**.
  - **Reset Filters** button (conditional).
  - **Chart-Specific Controls:**
    - Intraday profile: **Show Mean Overlay** / **Mean Overlay: On** toggle.
    - Weekday vs. Weekend: **Show IQR Ribbons** / **IQR Ribbons: On** toggle, **Contrast (%)** vs. **Contrast (kWh)** toggle, and **Show All 24 Hours** / **Show 6 Key Hours (A4)** toggle inside the contrast table.
    - 7 × 24 Heatmap: Statistic selector (**Median kWh**, **IQR Dispersion**, **Mean kWh**), **Cell Numbers: Shown** / **Show Cell Numbers** toggle, click/hover/arrow-key cell selection across all 168 cells, and a **Jump to Peak** button inside the side Peak Summary card.
    - Seasonal profiles: Four individual season visibility toggle pills (**DJF**, **MAM**, **JJA**, **SON** — at least one stays enabled) and an **IQR Ribbon** dropdown (**Off**, **DJF Winter**, **MAM Spring**, **JJA Summer**, **SON Autumn**).
- **Main Content, Cards & Visuals:**
  - **4-Card KPI Strip:** **Intraday Peak Hour**, **Overnight Trough Hour**, **Peak-to-Trough Ratio** (with amplitude), and **Evening − Overnight Spread**.
  - **Section 2A — 24-Hour Electricity Consumption Profile (Notebook Analysis A3):**
    - Conditional **Sparse Cell Warning** banner when any hour has fewer than 30 hours of support.
    - Dynamic shape insight box and **Clock Semantics Guardrail**.
    - **Intraday Profile Chart:** 24-hour curve with shaded diurnal regime backdrops (**Overnight**, **Morning**, **Afternoon**, **Evening Peak**, **Late**), IQR band, optional mean overlay, annotated peak and trough callouts, and hover inspector.
    - Expandable **24-Hour Quantile Table** (Recorded Hour, Median, Q25, Q75, IQR, Mean, hour count, day count, Supported/Sparse badge).
  - **Section 2B — Weekday vs. Weekend Diurnal Comparison (Notebook Analysis A4):**
    - Dynamic timing contrast box (highlighting 07:00 morning ramp lag, 11:00–15:00 midday weekend elevation, and evening peak convergence).
    - **Dual-Panel Weekday vs. Weekend Chart:** Upper panel overlays Weekday (solid) and Weekend (dashed) 24-hour curves with optional IQR ribbons; lower panel displays diverging hourly `Weekend − Weekday` bars (`%` or `kWh`) with hover inspection.
    - Expandable **Weekday vs. Weekend Hourly Contrasts** table (defaults to 6 benchmark hours: 07:00, 09:00, 12:00, 15:00, 19:00, 22:00, expandable to all 24 hours).
  - **Section 2C — Weekday × Recorded-Hour Consumption Heatmap (Notebook Analysis A5):**
    - Conditional **Sparse Cell Warning** banner counting cells with fewer than 30 hours.
    - **7 × 24 Heatmap + Dedicated Side Inspector Workspace:**
      - Left: Color-scaled 7-day (Monday–Sunday) × 24-hour (`00`–`23`) matrix with sequential color legend, hatched pattern for missing/null cells, amber corner dots for sparse cells (`< 30h`), and optional numeric values inside each cell.
      - Right (top card): **Selected Cell** / **Hover Preview** inspector showing full day and hour, status badge (**Supported**, **Sparse (<30h)**, or **Missing / Null**), large active statistic readout, difference vs. the 168-cell mean, and a 6-stat grid (**Median**, **Mean**, **IQR (Q25–Q75)**, **Q25 – Q75 Range**, **Sample Support**, **Clock / Day Type**). Defaults to `Monday · 19:00` so the distinction between selected cell and peak cell is visible immediately.
      - Right (bottom card): **Overall Slice Peak** card (never conflated with the selected cell) showing a badge (**Matches Selected Cell** or **Distinct from Selection**), the peak day/hour and value, how far the currently selected cell sits from the peak, and a **Jump to Peak** button.
    - **Top 5 Highest** and **Top 5 Lowest** median consumption ranked lists.
    - Expandable **Accessible 7 × 24 Matrix Table**.
  - **Section 2D — Meteorological Seasonal Consumption Profiles (Notebook Analysis A6):**
    - Insight box highlighting winter peak amplitude and daylight-linked peak-hour shifts (Autumn 18:00, Winter/Spring 19:00, Summer 20:00).
    - **Four-Season Overlay Chart:** Plots DJF, MAM, JJA, and SON 24-hour curves on a shared scale with peak markers, toggleable season lines, optional single-season IQR ribbon, and hover comparison bar (defaults to 19:00).
    - **Seasonal Summary Table:** Meteorological Season, Valid Hours, Peak Hour, Peak Median, Trough Hour, Trough Median, Daily Amplitude, and Peak / Trough Ratio.
- **Interactive States:** Selecting a protocol window that does not include a chosen season (for example, Validation + Winter) displays a **Valid Empty Slice** notice rather than synthetic numbers.

---

##### Sub-Tab 3.3.3: Weather & Energy

- **Controls, Filters & Inputs:**
  - **Named Window** dropdown: Full Trial History, Train, CV Folds F1–F5, Validation, Exposed Final Test.
  - **Realized ERA5 Weather Variable** dropdown: **Air Temperature (2m) (°C)**, **Apparent Temperature (°C)**, **Relative Humidity (2m) (%)**, **Wind Speed (10m) (m/s)**, **Hourly Precipitation (mm)**.
  - **Energy Adjustment** segmented toggle: **Calendar Residual** (default) vs. **Raw Observed**.
  - **Diurnal Time Band** dropdown: All 24 Hours, Overnight (00:00–05:59), Morning (06:00–11:59), Afternoon (12:00–16:59), Evening Peak (17:00–21:59), Late Night (22:00–23:59).
  - **Single Hour (all/train)** dropdown (visible only when window is Full History or Train): **All Hours (use Time Band)** or any single hour `00:00`–`23:00`. Selecting a single hour automatically resets Season and Time Band to All.
  - **Season Slice** pills (**All**, **DJF**, **MAM**, **JJA**, **SON**): Automatically sets Day Type and Single Hour to All so mutually exclusive slices stay valid.
  - **Day-Type Slice** segmented toggle (**All Days**, **Weekdays**, **Weekends**): Automatically sets Season to All.
  - **Reset Filters** button (conditional).
  - Clicking any row in the **Spearman Rank Associations** chart switches the active weather variable in the binned chart above.
- **Main Content, Cards & Visuals:**
  - **4-Card KPI Strip:** Active variable's **Spearman ρ** (with the alternate adjustment shown for comparison), **Strongest Residual Covariate**, **Eligible Sample Support** (hours, calendar days, null targets), and **Weather Bin Support Audit** (count of well-supported vs. sparse tail bins).
  - **Section 3A — Binned Weather Response (Y4):**
    - Conditional **Sparse Cell Warning** banner for tail bins with fewer than 30 hours.
    - Interpretation box detailing the variable's binning rule, the **Calendar Residual** baseline subtraction (frozen F1 training prefix) vs. **Raw Observed** meaning, and an **Observational & Non-Predictive Status** disclaimer confirming weather is blocked from forecasting models.
    - **Weather Bins Box/Quantile Chart:** Displays per-bin IQR boxes (`Q25–Q75`) and median bars (with a dashed zero line in Calendar Residual mode, dashed amber borders for sparse bins, sample counts beneath each bin, and a live hover inspector bar).
    - Expandable **Underlying Bin Quantiles Table** (Weather Bin, Median, Q25, Q75, IQR, hour count, day count, missing count, Supported/Sparse badge).
  - **Section 3B — Spearman Rank Associations Across All Five ERA5 Variables:**
    - **Interactive Diverging Bar Chart:** Lists all five variables side by side with center zero axis, comparing Calendar Residual Spearman ρ (top bar) against Raw Observed Spearman ρ (bottom bar) from −1 to +1. Clicking any row selects that variable.
    - **5-Variable Summary Table:** Weather Variable, Calendar Residual Spearman ρ, Raw Observed Spearman ρ, hour count, day count, missing count, Support badge.
  - **Section 3C — ERA5 Alignment Rules, Clock Uncertainty & BST Sensitivity:**
    - Three provenance cards: **Central London ERA5 Proxy** (coordinates, elevation, zero missing weather cells), **Instantaneous vs. Precipitation Join** (timestamp alignment difference), and **Recorded Clock (assumed GMT) & BST Check** (sensitivity test showing summer correlation stability under a −1h shift).
    - **Full Weather Documentation →** link to **Methodology**.

---

##### Sub-Tab 3.3.4: Data Quality & Coverage

- **Controls, Filters & Inputs:**
  - **Summary Window (KPIs & Participation Strata)** dropdown: Full Trial History, Train, CV Folds F1–F5, Validation, Exposed Final Test, 2011, 2012, 2013, 2014.
  - **Monthly Participation Band Filter (Y4 COVER)** dropdown: All Participation Levels, **Q1 (≤ 4,758 complete homes)**, **Q2 (4,759 – 5,262 homes)**, **Q3 (5,263 – 5,512 homes)**, **Q4 (> 5,512 complete homes)**, and **Missing Target (0 complete homes)**.
  - **Reset Filters** button (conditional).
- **Main Content, Cards & Visuals:**
  - **4-Card KPI Strip:** **Grid Continuity & Valid Labels**, **Median Complete vs. Reporting** (with min–max range), **Recomputed Pooled Span Coverage** (with missing vs. expected half-hours), and **Trial Rollout Extremes (28m)**.
  - **Section 4A/4B — Active Household Participation & Recomputed Observed-Span Coverage (Notebook Analysis A7):**
    - Insight box detailing the three rollout phases (**Pilot Onboarding**, **Rapid Scaling**, **Mature Stable Cohort**), the `2012-06` onboarding surge dip (`97.71%`), and the **Aggregation Contract** explaining why multi-hour coverage is recomputed from summed numerators and denominators rather than averaging percentages.
    - **Dual-Panel Coverage Audit Chart:** Upper panel plots monthly median Reporting Homes and Complete Homes over shaded rollout phase regions with the peak cohort callout; lower panel plots recomputed span coverage (%) against a dashed **99.0% Benchmark** line with the lowest-month callout (`2012-06`). Includes a live hover inspector bar.
    - Expandable **Complete 28-Month Participation & Span-Coverage Audit Table** (Year-Month, Grid Hours, Valid Target Hours, Median Reporting Homes, Median Complete Homes, Hours w/ Partial Homes, Missing Readings in Span, Recomputed Coverage %, Median consumption).
  - **Section 4C — Disambiguating Reporting Homes, Complete Homes, Missing Readings & Target Energy:** Four explanatory cards defining **1. Homes Reporting**, **2. Homes Complete**, **3. Missing Readings in Span**, and **4. Terminal Cut-off (2014-02-28 00:00)** (where 4,987 homes reported only a single midnight reading, resulting in 0 complete homes and a preserved null target).
  - **Section 4D — Frozen F1 Participation Band Diagnostics:**
    - Summary table stratifying the active window across all participation bands (Participation Band, Grid Hours, Valid Target Hours, Calendar Days, Median Reporting Homes, Median Complete Homes, Pooled Span Coverage %, Median consumption — displaying a **null (0 complete homes)** badge where applicable).
    - Expandable **Monthly Breakdown for Band** table (or a **Valid Empty Band Slice** notice if no months match the selected band).

---

##### Sub-Tab 3.3.5: Time Series Diagnostics

- **Controls, Filters & Inputs:**
  - **Contiguous Hourly Window (A8 ACF & Y4 Recurrence)** dropdown: Full Trial History, Train, CV Folds F1–F5, Validation, Exposed Final Test.
  - **Recurrence Season Filter (Matched 24h/168h Pairs Only)** pill group: **All**, **DJF · Winter**, **MAM · Spring**, **JJA · Summer**, **SON · Autumn**.
  - **Recurrence Day Type** segmented toggle: **All**, **Weekday**, **Weekend**.
  - **Reset Filters** button (conditional).
  - **Correlogram Controls:** Lag horizon zoom segmented toggle (**0–72h (3d)**, **0–192h (8d)**, **0–336h (2w)**), lag search input (*"Filter by lag hour (e.g. 24, 168, 336)…"*), and **Show All 337 Lags (0–336h)** / **Show 15 Key Lags Only** toggle button.
- **Main Content, Cards & Visuals:**
  - **4-Card KPI Strip:** **Raw ACF at Lag 24h (1 Day)** (plus 1h & 12h), **Raw ACF at Lag 168h (1 Week)** (plus 336h), **Δ24h-Differenced Weekly ACF (168h)** (plus lag-24 trough & 336h), and **Verified Contiguous Grid** (hours and zero internal gaps).
  - **Section 5A/5B — Autocorrelation & Seasonal Differencing Diagnostics (Lags 0–336h) (Notebook Analysis A8):**
    - Insight box explaining how 24-hour seasonal differencing removes the diurnal wave and isolates weekly (168h) and biweekly (336h) spikes, plus a **Methodological Guardrail** explaining why season/day-type filters are not applied to full correlograms.
    - **Paired Correlogram Chart:** Panel A plots Raw Hourly Level ACF; Panel B plots 24-Hour Seasonally Differenced ACF (Δ24h). Both show the shaded ±95% white-noise reference band and vertical callout guides at 24h (1d), 168h (1w), and 336h (2w), with mouseover lag inspection across the entire axis.
    - **Key Diagnostic Lags Table** (open by default): Shows 15 benchmark lags (toggleable to all 337 lags 0–336h, filterable by lag search) with columns **Lag (Hours)**, **Temporal Offset**, **Raw Series ACF**, **24h-Differenced ACF (Δ24)**, **±95% White-Noise Bound**, **Raw Hours**, and **Δ24 Hours**.
  - **Section 5C — Exact Timestamp-Matched Daily (24h) vs. Weekly (168h) Recurrence (Y4):**
    - Insight box explaining the distinction between global ACF and matched common-support pairwise Pearson correlation (enabling valid stratification by season and day type).
    - **Two-Card Recurrence Comparison Visual:**
      - Left: Horizontal persistence bars comparing **Lag 24h (Yesterday Same Hour)** vs. **Lag 168h (Prior Week Same Hour)** Pearson r values.
      - Right: Centered range bars showing median signed lag differences and interquartile spreads (`Q25` to `Q75`) for Lag 24h and Lag 168h.
    - **Recurrence Data Table:** Lag (Hours), Measure, Statistic, Value, Unit, Matched Hours, Matched Days, Support badge (or a **Valid Empty Slice** notice when a season/window combination has no observations).

#### Interactive States & User Flow (Energy Analytics Overall)
- Switching between the five tabs preserves compatible filter context (such as evaluation window, season, and day type) while dropping tab-specific parameters that do not apply to the destination tab.
- Every tab renders a loading skeleton while fetching updated slices, displays a retryable error alert on request failure, and renders explicit **Valid Empty Slice** or **Sparse Cell Warning** notices when data support is empty or below 30 hours.

#### Navigation & Links (Energy Analytics Overall)
- Header buttons lead to **Forecast Lab**, **Data Engineering** (**View Data Dictionary**), and **Methodology** (**Read Methodology**).
- The weather metadata pill (**Methods →**) and the Weather & Energy provenance card (**Full Weather Documentation →**) both link to **Methodology**.

---

### 3.4 Forecast Lab ("Forecast Lab · London at Midnight")

#### Page Purpose
Allows the user to replay any of the 392 historical midnight forecast origins across all seven primary methods (four trained models and three deterministic benchmarks), optionally overlay multiple models on the same 24-hour chart, inspect individual hours, voluntarily reveal observed demand and post-reveal context, and jump directly to hour-level explanations or data-engineering lineage.

#### Hero / Header Area
- **Eyebrow:** **Forecasting Workspace · 392 Midnight Origins**
- **Title:** **Forecast Lab · London at Midnight**
- **Subtitle:** Explains replaying any of the 392 eligible midnight origins across seven primary methods, always opening blind with zero forecast-day actuals or realized weather until revealed.
- **State Pill (right):** Dynamically displays **State: Blind Pre-Reveal** (gold) or **State: Observed Usage Revealed** (green).
- **Metadata Pills:** **392 forecast origins**, **827 complete days**, **7 primary methods**, and **ERA5 weather (obs. only)**.

#### Controls, Filters & Inputs
- **Primary Replay Controls Card:**
  - **Evaluation Phase Filter** dropdown: **All phases (392 origins)**, **Cross-Validation F1–F5 (150)**, **Validation (62)**, **Exposed Final Test (180)**.
  - **Midnight Origin (Recorded Clock)** dropdown: Lists all origins matching the phase filter (`YYYY-MM-DD · phase (fold)`).
  - **Primary Trained Method** dropdown: **XGBoost**, **SARIMAX**, **Ridge**, **ARIMA** (each displaying its primary finalist configuration name; when a standalone benchmark is active, shows *"Standalone benchmark active ([name])"*).
  - **Day Navigation & Reference** buttons: **← Prev day**, **Next day →**, and **Ref: 2013-02-04** (jumps to the pinned scientific reference date in CV F1).
- **Expandable Disclosure — "Optional: Compare Multiple Methods, Standalone Benchmarks, or Experimental Controls"** (automatically opens if overlays, a standalone benchmark, or a non-primary control configuration is active):
  - **Overlay Aligned Methods** toggle chips: Lets the user toggle any of the other six methods onto the same 24-hour chart simultaneously, plus a **Clear overlays** button when overlays are active (disabled while inspecting an experimental control configuration).
  - **Deliberate Standalone Benchmark Inspection** toggle chips: **Weekly (t−168h)**, **Yesterday (t−24h)**, **Four-Week Mean** — switches the primary method to a standalone benchmark.
  - **Configuration / Experimental Control** dropdown (shown when multiple configurations exist for the selected method): Switches between the primary finalist configuration and experimental control configurations.
- **Chart Reveal & Hour Selection Controls:**
  - **Reveal Observed Usage** primary button (pre-reveal) / **Hide Actuals (Return Blind)** button (post-reveal).
  - **Select Forecast Hour** controls: Clicking any hour marker on the chart, clicking **← Prev hr** / **Next hr →**, or clicking any of the 24 hourly buttons (`00:00` through `23:00`) in the horizontal hour strip (defaults to `19:00`, horizon `h=20`).

#### Main Content, Cards & Visuals
- **Conditional Notice Banners:**
  - **Retrospective Case Navigation** warning banner when arriving from a representative case on **Model Performance** (notes the selection reason and confirms replay still starts blind).
  - **V1 Exposure Notice** warning banner whenever the selected origin belongs to the Exposed Final Test phase.
- **Full-Width 24-Hour Forecast Chart Card:**
  - Header showing the recorded date, primary method (plus overlay count if comparing multiple methods), and phase/fold/configuration/fit identifiers.
  - **24-Hour Forecast Chart (`00:00–23:00`):** Plots the primary forecast curve (with subtle area shading) and any overlaid comparison curves, vertical selection highlight on the active hour, and hover tooltips. After reveal, overlays a dashed green **Revealed observed actual** curve with interactive markers and a subtle residual ribbon between predicted and actual demand.
  - **Revealed Daily MAE KPI Cards (Post-Reveal Only):** Displays the 24-hour Daily MAE for the primary method (or one color-coded KPI card per method when comparing multiple methods).
- **Selected Hour Strip** (directly beneath the chart):
  - **Selected Hour:** Formatted time (`HH:00`), horizon index (`h=1..24`), and date.
  - **Issued Forecast:** Exact predicted value (6 decimals) and unit.
  - **Observed Usage:** Displays *"Hidden (Blind) — Reveal to inspect actuals"* before reveal; displays the observed value after reveal.
  - **Signed Error:** Displays `—` (*"Available after reveal"*) before reveal; displays signed `pred − actual` (color-coded) after reveal.
  - **Active Model:** Method name and configuration identifier.
  - **Quick Action Links:**
    - **Explain this Hour →** (for trained models) or **How this method works →** (for benchmarks) — opens **Explainable AI** pre-loaded to this exact origin, method, and hour.
    - **Trace in Data Engineering →** — opens **Data Engineering** (issue-time features while blind; the specific Gold hourly record after reveal).
- **Expandable Disclosure — "Technical Details & Scientific Identity":**
  - Two-column breakdown showing **Forecast Record Metadata** (midnight origin, target recorded hour, method & configuration, fit identifier, evaluation slice) and either **Aligned Model Comparison at Selected Hour** (all compared methods' predictions at the chosen hour) or **Blind-Safe Provenance & Context** (including complete/reporting home counts and realized ERA5 temperature & precipitation for the selected hour once revealed).
- **Post-Reveal Context · Realized Weather & Panel Coverage Card (Strictly Post-Reveal Only):**
  - Warning badge (*"Retrospective Only"*) and reminder that weather and home counts were never predictive inputs.
  - Three daily summary KPI cards: **Daily Temperature Range** (min–max and mean °C), **Total Precipitation** (total mm, mean relative humidity %, mean wind m/s), and **Complete Participating Homes** (daily min–max range and peak-hour count).
- **Expandable Disclosure — "View 24-hour forecast table":**
  - Displays all 24 horizons (`h=1..24`) with columns **h**, **Recorded Hour**, primary forecast column, one column per overlaid comparison method (if active), and—after reveal—**Observed** and **Signed Error**. The currently selected hour row is highlighted.

#### Interactive States & User Flow
- **Strict Blind Reset:** Every newly opened origin starts blind (`Actuals Hidden`). Switching to any other origin automatically resets the reveal state back to blind.
- **Unavailable State:** If forecast artifacts are unavailable (for example, when running in analytics-only mode or offline), displays a **Forecast Replay Artifacts Unavailable** card with a **Retry Release Connection** button, links to **Energy Analytics** and **Protocol v2.0** (**Methodology**), and a three-item checklist summarizing the blind-safe policy, 392-origin coverage, and 7 primary methods.

#### Navigation & Links
- **Explain this Hour →** / **How this method works →** → Opens **Explainable AI** (Local XAI for trained models, Benchmark Rule for benchmarks) with a return link back to the exact **Forecast Lab** state.
- **Trace in Data Engineering →** → Opens **Data Engineering** (Modeling Features stage when blind; Gold stage with the selected hour looked up when revealed) with a return link back to **Forecast Lab**.

---

### 3.5 Model Performance

#### Page Purpose
Enables side-by-side multi-metric comparison of all seven primary forecasting methods on a shared numerical scale, slice-level score exploration with full CSV export, inspection of five outcome-selected representative test cases, and auditing of the frozen pretest selection rationale and 160-fit experiment ledger.

#### Hero / Header Area
- **Eyebrow:** **Model Evaluation · Scoped Benchmarks & Selection**
- **Title:** **Model Performance**
- **Subtitle:** *"Compare all seven primary forecasting methods on a shared, truthful scale across MAE, RMSE, MSE, R², and signed Bias, audit representative test cases, and inspect the frozen 160-fit experiment ledger."*
- **Right Status Pill:** **7 Primary Methods · [Active Phase]**.
- **Inline Disclosure Strip:** Displays the **Previously Exposed Final Test (V1)** disclosure alongside a **Protocol & selection rules →** link to **Methodology**.
- **Three-Tab Navigation Bar:**
  1. **Multi-Metric Comparison & Scores** (default)
  2. **Representative Cases (5)**
  3. **Experiments & Selection (160 Fits)**

---

##### Sub-Tab 3.5.1: Multi-Metric Comparison & Scores

- **Controls, Filters & Inputs:**
  - **Multi-Metric Chart Phase** segmented buttons: **Exposed Test** (default), **Validation**, **Pooled CV** (also synchronizes the detailed score table phase/fold).
  - **Comparison Metric** selector pills: **MAE** (default), **RMSE**, **MSE**, **R²**, **Bias** (also synchronizes the detailed score table metric when applicable).
  - **Clickable Model Rows:** Clicking any of the seven ranked model bar rows updates the **Selected Model Summary** strip below and highlights that model's rows in the detailed score table.
  - **Detailed Score Table Filters:**
    - **Phase** dropdown: All phases, Exposed Final Test (180d / 4,320h), Validation (62d / 1,488h), Cross-Validation (F1–F5).
    - **Fold ID** dropdown: All folds, `none` (val / test), `all` (pooled CV), F1, F2, F3, F4, F5.
    - **Metric** dropdown: All metrics, MAE, RMSE, Bias, R², Skill vs. Ref, Peak Hour Abs Error, Paired MAE Delta (selecting Skill or Paired MAE Delta automatically sets Reference to `weekly`).
    - **Slice** dropdown: All slices, overall (`all`), horizon, weekday, month, season, evening, demand band, coverage band, weekday × horizon.
    - **Role (Primary vs. Controls)** dropdown: All roles, finalist, benchmark, candidate, default, reference.
    - **Reference** dropdown: Any reference, `none` (standalone metrics), `weekly`, `yesterday`, `four_week`.
    - **Filter Methods** multi-select toggle chips for all 7 methods (XGBoost, SARIMAX, Ridge, ARIMA, Weekly Naïve, Yesterday Naïve, Four-Week Mean).
    - **Reset defaults** button.
  - **Export Filtered CSV (All Pages) ↓** button: Downloads all matching filtered score rows across all pages with full unrounded precision.
  - **Pagination Controls:** **← Previous page** and **Next page →** (50 rows per page).
- **Main Content, Cards & Visuals:**
  - **Scientific Evaluation Highlights Band (3 Scoped KPI Cards):**
    1. **XGBoost Final-Test MAE** (tagged *Exposed Final Test · Fixed Ref*): Shows finalist MAE, configuration identifier, and 180d / 4,320h support.
    2. **Gain vs. Weekly Naïve** (tagged *Exposed Final Test · Fixed Ref*): Shows percentage MAE reduction, XGBoost vs. Weekly MAE comparison, and 7-day bootstrap confidence interval.
    3. **Active Chart Leader** (updates dynamically with active phase and metric): Shows the #1 ranked value, winning method name, and metric direction note.
  - **Primary Method Comparison Bar Stage:**
    - Displays all seven primary methods ranked best-to-worst on one shared linear scale (with zero truncation so ARIMA remains at true scale). For **R²** (when negative values exist) and **Bias**, switches to a diverging zero-anchored scale with a vertical `0.000` axis and guide note (*"Left (−) under-predicts · Right (+) over-predicts · Closest to 0 ranks #1"* for Bias; *"Left (−) below constant mean baseline · Right (+) explained variance"* for R²).
    - Each row shows rank `#1–#7`, color dot, model name, **Best [Metric]** badge on `#1`, **Benchmark** tag on naive rules, configuration identifier, proportional bar, and exact 6-decimal value with unit.
  - **Integrated Selected Model Summary Strip:** Displays the selected model's name, configuration, a **Replay in Forecast Lab →** button, and all five metric cards (**MAE**, **RMSE**, **MSE**, **R²**, **Bias**) with the active chart metric highlighted.
  - **Score Table:** Displays matching count, page number, and columns **Phase / Fold**, **Method**, **Config**, **Role**, **Ref**, **Slice**, **Metric**, **Value**, **95% Bootstrap CI**, **Support** (days / hours), and **Unit**. Empty filter matches show a resettable empty-state card.

---

##### Sub-Tab 3.5.2: Representative Cases (5)

- **Controls, Filters & Inputs:**
  - **Filter by Selection Reason** dropdown: **All 5 categories**, **typical (P50 MAE)**, **high error (P90 MAE)**, **low error (P10 MAE)**, **trained win (largest XGB gain)**, **benchmark win (largest Weekly win)**.
- **Main Content, Cards & Visuals:**
  - **Retrospective Case Selection** warning notice clarifying that these dates are outcome-selected diagnostic examples rather than a random sample.
  - **Representative Test Cases Table:** Columns **Date**, **Category (reason)** (badge), **Trained Model**, **Day MAE**, **Reference (weekly) MAE**, **Delta (Model − Ref)** (color-coded), **Hours**, and **Action** (**Replay (Retrospective) →** link).
- **Navigation:** Clicking **Replay (Retrospective) →** opens **Forecast Lab** for that date with XGBoost and Weekly pre-overlaid (still opening blind until revealed) and displays the retrospective case notice banner.

---

##### Sub-Tab 3.5.3: Experiments & Selection (160 Fits)

- **Controls, Filters & Inputs:**
  - **Method** dropdown: All trained methods, XGBOOST, SARIMAX, RIDGE, ARIMA.
  - **Phase** dropdown: All phases, cv, validation, test.
  - **Eligibility** dropdown: All fits (eligible & ineligible), Eligible only, Ineligible / Failed / Blocked only.
  - **Pagination Controls:** **← Previous page** and **Next page →** (50 fits per page).
- **Main Content, Cards & Visuals:**
  - **Frozen Pretest Selection Rationale (A4.freeze) Card:**
    - Displays approval status, decision date, verification digest, validation winners (**best trained** and **best benchmark**), and a summary table by model family: **Family**, **CV Winner (1% Rule)**, **Min CV Mean MAE**, **Within 1% Candidates**, and **Excluded / Failed Configs**.
  - **Complete Fit & Metric Ledger Card:**
    - Subtitle noting *"Non-convergent & blocked fits are preserved honestly"*.
    - Paginated ledger table with columns: **Phase / Fold**, **Method**, **Config**, **Role** (color-coded eligible vs. blocked badge), **Converged**, **Eligible**, **Training Rows**, **MAE**, and **Reason / Notes**.

#### Interactive States & User Flow (Model Performance Overall)
- Switching the top phase or metric in **Multi-Metric Comparison & Scores** re-ranks the seven horizontal bars, recalculates the shared numerical axis (switching between non-negative and diverging zero-centered scales as needed), updates the **Active Chart Leader** highlight card, and synchronizes the detailed score table filters.
- Clicking any ranked bar row pins that model into the **Selected Model Summary** strip and highlights its rows in the score table.
- Changing any filter in the score table or experiment ledger resets pagination to Page 1; empty filter results display an empty state with a reset button, and request errors display a retryable banner.

#### Navigation & Links (Model Performance Overall)
- **Protocol & selection rules →** (in the disclosure strip) → Opens **Methodology**.
- **Replay in Forecast Lab →** (in the Selected Model Summary strip) → Opens **Forecast Lab** pre-selected to that method.
- **Export Filtered CSV (All Pages) ↓** → Downloads all filtered score rows as a CSV spreadsheet.
- **Replay (Retrospective) →** (on each row of **Representative Cases**) → Opens **Forecast Lab** for that date with XGBoost and Weekly pre-overlaid and the retrospective case notice displayed.

---

### 3.6 Explainable AI

#### Page Purpose
Decomposes why a specific trained model forecast moved up or down at any selected hour using blind-safe additive attributions, verifies deterministic benchmark formulas against pre-origin observations, and summarizes single-model global behavior across evaluation phases.

#### Hero / Header Area
- **Conditional Back Button:** When navigated from **Forecast Lab**, displays a **← Back to Forecast Lab** button at the top.
- **Eyebrow:** **Model-Specific Attribution · Blind-Safe Decomposition**
- **Title:** **Explainable AI**
- **Subtitle:** *"Inspect why a model forecast moved up or down for a specific hour, verify deterministic benchmark rules, or explore model-specific global behavior across phases."*
- **Right Status Pill:** **37,632 Verified Local XAI Keys**.
- **Three-Tab Scope Navigation Bar:**
  1. **This Hour (Local XAI)** (default for trained models)
  2. **Benchmark Rule** (default when arriving from a benchmark method)
  3. **Overall Behavior (Global XAI)**

---

##### Sub-Tab 3.6.1: This Hour (Local XAI)

- **Controls, Filters & Inputs:**
  - **Trained Model** dropdown: **XGBoost**, **SARIMAX**, **Ridge**, **ARIMA**.
  - **Phase Filter** dropdown: **All 392 origins**, **CV folds (150)**, **Validation (62)**, **Exposed final test (180)**.
  - **Midnight Origin** dropdown: Lists matching origins with phase and fold labels.
  - **Forecast Hour (h = 1..24)** dropdown: Lists `h=1 (00:00 recorded)` through `h=24 (23:00 recorded)` (default `h=20`).
  - **Quick Action Row:** **← Prev hour**, **Next hour →**, **Pinned Reference: 2013-02-04 h=20**, conditional **Reset to Primary Finalist Config** button (if viewing a control configuration), and **Open Origin in Forecast Lab →** link.
  - **Waterfall View Toggle:** **All Components ([N])** vs. **Grouped by Family**.
  - **Interactive Driver Selection:** Clicking any bar row in the waterfall chart or any row in the **Full Component Breakdown** table highlights that driver and updates the **Selected Driver Explanation** panel.
- **Main Content, Cards & Visuals:**
  - **Model-Specific & Blind-Safe Attribution Notice:** Explains that attributions use only issue-time inputs (zero actuals), describe model arithmetic rather than causal claims, and cannot be compared numerically across different model families.
  - **Plain-Language Method Framing & 4 KPI Cards:**
    - Badge naming the model's exact attribution technique (**Exact TreeSHAP**, **Exact Centered Linear Attribution**, **Exogenous Reference + ARIMA State Decomposition**, or **Last Pre-Origin Innovation Revision**), target timestamp heading, and plain-language explanation summary.
    - Four KPI cards: **Baseline (base)**, **Net Shift (point − base)** (color-coded positive/negative), **Model Forecast (point)** (with phase/fold/date), and **Additive Reconciliation** (exact reconciliation error and family tolerance).
  - **Interactive Additive Attribution Waterfall Chart:** Orders contributors from largest absolute magnitude to smallest, starting at **Baseline (base)**, stepping through green positive (+) and coral negative (−) contribution bars with dashed connectors, and landing at **Model Forecast (point)**, paired with a four-item legend.
  - **Selected Driver Explanation Panel:** Plain-language sentence stating how much the selected driver (or grouped family) moved the prediction up or down relative to the baseline reference; when an individual driver has a pre-origin source timestamp, displays both recorded and UTC timestamps plus a **Trace source value in Data Engineering →** link.
  - **Full Component Breakdown Table:** Sorted by absolute impact with columns **Component**, **Family Group**, **Contribution**, **Source Recorded Time**, **Source UTC**, and **Lineage** (**Inspect Gold** link for lagged observations).
  - **Expandable Disclosure — "Scientific Verification & Artifact Provenance":** Displays the **Exact 8-Field Forecast Key** (method, configuration, fit, phase, fold, origin, target timestamp, horizon) and **Reconciliation & Digest** (explanation method, reference, additive sum, additive error, prediction error, family tolerance, overall and phase maximum errors, source provenance, verification digest, and plain-language note).
- **Unavailable State:** When requesting a non-finalist control configuration without precomputed local explanations, displays an **Unavailable** notice explaining why and providing an **Inspect Primary Finalist for [Model]** button.

---

##### Sub-Tab 3.6.2: Benchmark Rule

- **Controls, Filters & Inputs:**
  - **Benchmark Rule** dropdown: **Weekly (t−168h)**, **Yesterday (t−24h)**, **Four-Week Mean**.
  - **Midnight Origin** dropdown: All 392 origins.
  - **Forecast Hour (h = 1..24)** dropdown: `h=1 (00:00 recorded)` through `h=24 (23:00 recorded)`.
- **Main Content, Cards & Visuals:**
  - **Deterministic Benchmark Rule Notice:** Clarifies that seasonal naive benchmarks have no fitted weights or attribution models and are computed directly from exact pre-origin observed hours.
  - **Rule Explanation Card:** Displays the rule badge, method and target timestamp heading, mathematical **Formula**, explanatory note, and three parity KPI cards:
    1. **Saved Benchmark Forecast**
    2. **Reconstructed From Inputs** (*"Computed directly from Gold history"*)
    3. **Reconstruction Abs Error** (*"Exact parity check"*)
  - **Pre-Origin Input Observations Table:** Lists every historical lag hour used by the formula with columns **Lag (hours)** (e.g., `-168h`), **Source Recorded Timestamp**, **Observed Usage**, and **Data Lineage** (**Inspect Gold Record →** link to **Data Engineering**).

---

##### Sub-Tab 3.6.3: Overall Behavior (Global XAI)

- **Controls, Filters & Inputs:**
  - **Single Trained Model** dropdown: **XGBoost**, **SARIMAX**, **Ridge**, **ARIMA**.
  - **Evaluation Phase** dropdown: **Exposed final test** (default), **Validation**, **CV folds**.
  - **CV Fold** dropdown (shown only when Evaluation Phase is **CV folds**): All folds, F1, F2, F3, F4, F5.
  - **Statistic** dropdown (tailored to the selected model):
    - *XGBoost:* Mean |contribution|, Mean signed contribution.
    - *Ridge:* Mean |contribution|, Mean signed contribution, Fitted coefficients (mixed units).
    - *SARIMAX:* Mean |contribution|, Mean signed contribution, Exogenous coefficients, Unit impulse response, Model parameters.
    - *ARIMA:* Mean |innovation revision|, Mean signed contribution, Unit impulse response, Model parameters.
  - **Day Type** dropdown: **All days**, **Weekdays**, **Weekends**.
  - **Pagination Controls:** **← Previous page** and **Next page →** (50 rows per page).
- **Main Content, Cards & Visuals:**
  - **Scale & Interpretability Guard Notice:** Lists the units in view and, whenever mixed units or heterogeneous statistics are detected, explicitly warns that chart plotting is intentionally disabled so incompatible scales are never placed on one axis.
  - **Single-Model Horizontal Bar Chart** (shown only when all displayed rows share a homogeneous scale): Plots the top 20 entries by magnitude (blue for positive, coral for negative) with exact values.
  - **Global Attribution Records Table:** Shows returned/total count and columns **Group / Parameter**, **Stat**, **Value**, **Unit**, **Horizon**, **Day Type**, **Fold**, **n** (forecast count), and **Interpretation**.
  - **Empty State:** When no rows match (for instance, selecting Weekdays for coefficients that are reported only under All days), displays a clear empty state with a **Reset Day Type to All** button.

#### Interactive States & User Flow (Explainable AI Overall)
- Opening **Explainable AI** from a trained model in **Forecast Lab** lands directly on **This Hour (Local XAI)** for that exact origin, model, and hour; opening from a benchmark lands directly on **Benchmark Rule**.
- Within **This Hour (Local XAI)**, toggling between **All Components** and **Grouped by Family** aggregates or expands the waterfall steps while preserving exact additive reconciliation (`base + sum = point`), and defaults the selected driver highlight to the strongest contributor until the user clicks another row.
- Within **Overall Behavior (Global XAI)**, switching trained models automatically updates the available statistic choices to those defined for that model family and resets pagination to Page 1.

#### Navigation & Links (Explainable AI Overall)
- **← Back to Forecast Lab** (when arriving from Forecast Lab) → Returns to the exact prior **Forecast Lab** state.
- **Open Origin in Forecast Lab →** → Opens **Forecast Lab** for the active origin and trained model.
- **Trace source value in Data Engineering →**, **Inspect Gold**, and **Inspect Gold Record →** → Open **Data Engineering** at the **Gold Canonical Panel** stage with the exact pre-origin source timestamp looked up and a return link back to **Explainable AI**.

---

### 3.7 Data Engineering

#### Page Purpose
Traces the complete data lineage from 168 raw smart-meter source blocks through validation, deduplication, hourly complete-home aggregation, retrospective weather enrichment, and leakage-safe feature serving, with interactive stage visualizers, a live verified hourly record lookup, and a searchable 18-feature dictionary.

#### Hero / Header Area
- **Conditional Return Bar:** When arriving from **Forecast Lab** or **Explainable AI**, displays a **← Return to Forecast Lab** link at the top.
- **Visual Stage:** Meridian artwork banner with subtle animated wave overlay.
- **Eyebrow:** **DATA ENGINEERING AT SCALE**
- **Title:** **Data Engineering**
- **Subtitle & Description:** *"167.9M Smart-Meter Readings. Engineered for Prediction."* followed by a brief summary of reproducible, leakage-safe pipeline design and a strip of six pipeline tool badges.
- **Four Animated Scale Metric Cards:**
  1. **167,932,474** — Audited raw readings
  2. **168** — Source files
  3. **5,561** — Participating households
  4. **99.928%** — Valid readings retained

#### Controls, Filters & Inputs
- **Interactive Pipeline Architecture Diagram (7 Clickable Stage Nodes):** Clicking any node updates the right-hand **Live Stage Inspector** and synchronizes the page address:
  1. **Raw Data** (Stage 1)
  2. **Bronze** (Stage 2)
  3. **Silver Valid** (Stage 3)
  4. **Excluded Records** (Audit Branch)
  5. **Gold Canonical Panel** (Stage 4)
  6. **Weather Enrichment** (Stage 5 · Analytics Only)
  7. **Modeling Features** (Stage 6 · Predictive)
- **Stage-Specific Interactive Controls (Inside the Stage Inspector):**
  - **Data Transformation Explorer** (expandable on Raw, Bronze, Silver, Excluded, and Gold): Four layer buttons (**Raw (5)**, **Bronze (5 + flags)**, **Silver (2 valid / 3 excluded)**, **Gold (1 complete home)**) stepping an illustrative 5-row sample through each stage.
  - **Household Hash Bucketing Widget** (inline on Silver): **Apply Hash Partitioning** / **Show Source Files** toggle button demonstrating how records for the same household from different source blocks are grouped together for duplicate-key auditing.
  - **Gold Target Builder** (expandable on Gold): Three interactive household rows (`H001`, `H002`, `H003`) with buttons to remove or restore each household's `10:30` reading (**Included (2/2) · Remove 10:30** / **Excluded (1/2) · Restore 10:30**), recalculating the numerator, complete-home count, and hourly target live (yielding `NULL` if all three become incomplete).
  - **Real Hourly Aggregate Inspector** (expandable on Gold; auto-opens when deep-linked to a timestamp): Timestamp text input (`YYYY-MM-DDTHH:MM:SS`), **Look up hour** submit button, and three preset buttons: **Ref: 2013-02-04 19:00**, **2013-02-01 00:00**, and **Terminal Null: 2014-02-28 00:00**.
  - **Feature Dictionary & 5-Fold Screening** (expandable on Modeling Features; auto-opens when deep-linked to feature serving):
    - **Group** dropdown (All groups + each feature group with its availability status).
    - **Disposition** dropdown (**All (15 selected + 3 blocked)**, **Selected (15)**, **Blocked (3 weather)**).
    - **Search** text input filtering by feature name, group, or formula.
    - Per-row **Inspect** / **Hide** button expanding fold-by-fold screening details and model dispositions.
    - **Reset Feature Filters** button when no features match.
  - **Expandable Technical Details** disclosure (available on every node).

#### Main Content, Cards & Visuals
- **Interactive Data Architecture Workspace (Left: Topology Diagram · Right: Live Stage Inspector):**
  - **Topology Diagram:** Displays the vertical and branching flow: **Raw Data** → (*Typed Ingestion*) → **Bronze** → (*Validation & Deduplication*, branching into **Silver Valid** and **Excluded Records**) → (*Hourly Aggregation* from Silver Valid) → **Gold Canonical Panel** → (branching into **Weather Enrichment** and **Modeling Features**). Each node shows its stage tag, key metric, and subtitle.
  - **Live Stage Inspector:** Shows the selected node's tag, title, availability badge (**Private upstream data**, **Verified repository artifact**, or **Documented source audit**), headline metric bar, summary paragraph, bulleted **Key Engineering Transformations**, and stage method chips, followed by stage-specific widgets and disclosures:
    - *Bronze:* Displays the inline **Checkpointed Processing Flow** strip (**Processing → Staging → Read-back Validation → Checkpoint → Published Output**).
    - *Silver:* Displays the inline **Household Hash Bucketing** interactive widget.
    - *Gold:* Displays the expandable **Gold Target Builder** and **Real Hourly Aggregate Inspector**, which returns a live verified record card showing timestamp, day name, season, target badge (or **Null Label (0 complete homes)**), complete/reporting homes and coverage %, complete-home vs. total observed kWh, descriptive weather status, and an aggregate note.
    - *Modeling Features:* Displays the inline **Midnight Issue-Time Eligibility** split bar (**15 Selected · 3 Blocked**) and the expandable **Feature Dictionary & 5-Fold Screening (18 Candidates)** containing group availability badges (across 607 origins) and the filterable feature table (**Feature**, **Group**, **Stage**, **Formula**, **Unit**, **Finalists**, **Screening**). Expanding any row reveals the latest allowed input time, missing-value rule, sample evidence, per-fold screening badges (`F1–F5`), and per-model disposition notes.
    - *Expandable Technical Details (all nodes):* Displays data grain, inputs, outputs, scripts, evidence, availability badge, **Transformation & Governance Rules**, and documented count badges. On **Silver** and **Excluded Records**, also displays a **Non-Disjoint Flag Overlap Warning** and the quarantine reason table (**Code**, **Flag Column**, **Rule**). On **Raw**, **Bronze**, and **Excluded Records**, also displays **Documented Pipeline Counts** and **Private Upstream Source Disclosures**.
- **Engineering Challenges & Solutions Section:** Four structured cards pairing **Challenge** and **Solution** across **Processing at Scale**, **Global Deduplication**, **Pipeline Reliability**, and **Data Quality & Integrity**.
- **Closing Banner ("Engineered for Prediction."):** Summarizes key verified milestones (**19,863** valid hourly targets, **15** selected candidate features, **392** eligible forecast origins) alongside an **Explore Forecast Lab →** button.

#### Interactive States & User Flow
- Clicking any stage node updates the inspector immediately and reveals only the widgets relevant to that stage.
- Submitting a timestamp or clicking a preset in the **Real Hourly Aggregate Inspector** fetches and displays that exact hour's verified panel metrics (including preserving the null label at `2014-02-28 00:00`).

#### Navigation & Links
- **← Return to Forecast Lab** (when deep-linked from Forecast Lab or Explainable AI) → Returns to the previous page with exact selections intact.
- **Explore Forecast Lab →** → Opens **Forecast Lab**.

---

### 3.8 Methodology ("Scientific Methodology & Governance")

#### Page Purpose
Documents the complete scientific protocol, target formula, meter-clock alignment, predictive weather exclusion rules, frozen binning cutpoints, evaluation windows, selection rules, governance approval gates, accepted limitations, saved model bundle provenance, and source attributions governing Hindcast London.

#### Hero / Header Area
- **Eyebrow:** **Scientific Monograph · Protocol v2.0 & Governance**
- **Title:** **Scientific Methodology & Governance**
- **Subtitle:** *"Full scientific provenance, clock alignment, weather eligibility, frozen F1 cutpoints, governance gates, selection rules, accepted limitations, and saved model bundle integrity governing Hindcast London V2."*
- **Right Status Pill:** **Protocol v2.0 · a4-final**.

#### Controls, Filters & Inputs
- **Protocol Contents Table of Contents (Sidebar Navigation):** Six clickable in-page anchor links scrolling directly to major sections:
  1. **1. Target & Panel Scope**
  2. **2. Clock & Weather Alignment**
  3. **3. Weather & Exclusions**
  4. **4. Frozen F1 Cutpoints**
  5. **5. Windows & Selection**
  6. **6. Governance & Limits**
- **Retry Button (Conditional):** Shown if methodology data fails to load.

#### Main Content, Cards & Visuals
Nine numbered reference sections:
1. **1. Target Definition & Panel Scope:** States the target definition, mathematical formula, household population scope note, **Exposure Disclosure** warning box, and the blind **Reveal Policy**.
2. **2. Meter Clock & Weather Alignment:** Documents the recorded meter clock policy (assumed GMT), physical UTC verification note, instantaneous weather alignment rule, precipitation preceding-hour alignment rule, and Summer (JJA) BST sensitivity check.
3. **3. Predictive Weather Eligibility & Feature Exclusions:** Names the weather provider and attribution, displays the blocked **Predictive Weather Verdict** badge and explanation, and presents a **Feature Exclusions Table** (**Feature Group**, **Excluded Columns**, **Scientific Reason**).
4. **4. Frozen F1-Train Cutpoints & Binning Rules:** States the initial F1 training fit window, sample hour count, sparse-cell warning threshold (`< 30` hours), and a table of frozen quartile/binning rules across complete homes, relative humidity, wind speed, air/apparent temperature (5 °C bins), and hourly precipitation (dry/wet/missing).
5. **5. Evaluation Windows, Selection Rules & XAI Tolerances:**
   - **Evaluation Windows Table:** Lists exact end-exclusive date windows for **Train**, **CV (5 Folds, 30 days each)**, **Validation**, and **Exposed Final Test**.
   - **Frozen Selection & Tie-Breaking Rules:** Key-value list detailing the selection rule, best trained finalist, best benchmark reference, tie-handling parameters, and verification digest.
   - **Paired Moving-Block Bootstrap:** Structured summary of the paired bootstrap specification and results.
   - **XAI Absolute Reconciliation Tolerances:** Exact per-family additive reconciliation tolerances.
6. **6. Governance Approval Gates:** Live milestone checkpoint table (**Checkpoint**, **Status** badge — approved vs. pending — and **Responsibility**), noting that website sign-off checkpoints remain pending until explicit owner approval.
7. **7. Accepted Scientific & Operational Limitations:** Structured table listing **ID**, **Severity** badge, **Status** badge, and **Summary** for each accepted limitation.
8. **8. Reproducibility & Saved Model Bundles:**
   - Key-value metadata showing **Operational Mode**, count of verified artifacts, consumer manifest reference, and manifest verification digest.
   - **Saved Model Bundles Table:** Lists all four trained model families (**XGBoost**, **SARIMAX**, **Ridge**, **ARIMA**) with columns **Model Family**, **Config ID**, **Fit ID**, **Train Rows**, **Bundle Members**, and **Phase** badge.
9. **9. Sources, Artifact Traceability & Platform Navigation:**
   - External source links (opening in new tabs), repository documentation reference list, and navigation buttons to all other workspaces.

#### Interactive States & User Flow
- Displays a loading panel while fetching live methodology and governance records, or a retryable error banner if unavailable.
- Clicking any link in the **Protocol Contents** sidebar jumps smoothly to that section.

#### Navigation & Links
- Bottom navigation buttons lead to **Overview**, **Energy Analytics**, **Forecast Lab**, **Model Performance**, **Explainable AI**, **Data Engineering**, and **Contributors**.
- External source links open in new browser tabs.

---

### 3.9 Contributors

#### Page Purpose
Introduces the academic mentor, project leader, and team contributors behind Hindcast London, with links to each member's LinkedIn profile.

#### Hero / Header Area
- **Eyebrow:** **Mentorship, Leadership & Team**
- **Title:** **Contributors**
- **Subtitle:** **The People Behind Hindcast London**

#### Controls, Filters & Inputs
- Each profile card contains an external **LinkedIn** button opening that individual's LinkedIn profile in a new browser tab.

#### Main Content, Cards & Visuals
Organized into three sections:
1. **Academic Mentorship** (featured card):
   - **Mohamed Hemdan** — *Teaching Assistant & Project Mentor*, *AI Engineer at Blitz Armada*, portrait photo (or `MH` initials fallback), and **LinkedIn** link.
2. **Project Leadership** (featured card):
   - **Ahmed Mohamed Refaat** — *Team Leader*, portrait photo (or `AR` initials fallback), and **LinkedIn** link.
3. **Project Contributors** (four-card team grid):
   - **Joyce George** — portrait photo (or `JG` initials fallback) and **LinkedIn** link.
   - **Bishoy Ashraf** — portrait photo (or `BA` initials fallback) and **LinkedIn** link.
   - **Noura Maher Elamin** — profile logo emblem (or `NE` initials fallback) and **LinkedIn** link.
   - **Youssef Wael Mahmoud** — portrait photo (or `YM` initials fallback) and **LinkedIn** link.

#### Interactive States & User Flow
- Static informational page; if any member's portrait image fails to load, the avatar automatically falls back to displaying their two-letter initials.

#### Navigation & Links
- Six external **LinkedIn** links (opening in new tabs).
- Standard Advanced Mode header, **← Exit Advanced Mode** strip, and footer navigation.

---

### 3.10 Page Not Found (Fallback View in Advanced Mode)

#### Page Purpose
Handles unrecognized page addresses within Advanced Mode by informing the user the requested section does not exist and offering direct buttons to every valid area of the website.

#### Hero / Header Area
- **Title:** **Page Not Found**
- **Subtitle:** *"That route does not exist in Hindcast London. Choose any section below to continue."*

#### Controls, Filters & Inputs
- None beyond the nine recovery navigation buttons.

#### Main Content, Cards & Visuals
- A single card displaying the title, explanation, and a row of nine navigation buttons.

#### Interactive States & User Flow
- Shown automatically whenever a user visits an unrecognized address outside the three Standard Mode pages and nine Advanced Mode pages.

#### Navigation & Links
- Primary button: **Return to Peak Replay** (Standard Mode).
- Secondary buttons: **Overview**, **Energy Analytics**, **Forecast Lab**, **Model Performance**, **Explainable AI**, **Data Engineering**, **Methodology**, and **Contributors**.
