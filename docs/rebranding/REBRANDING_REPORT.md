# Hindcast London rebranding report

**Smarter Energy Campaigns** now leads with a single decision. Pick a historical day, consider the busiest forecast hours, choose a campaign or skip it, then reveal how demand unfolded.

## Design

The original planner gave equal weight to three summary cards, repeated the timing recommendation in several places and separated the explanation from the hours. Its reveal action ended at y = 959 on a 1366 × 768 laptop. The phone view barely reached the chart. Strategy rules and repeated numeric summaries made small differences between methods hard to spot.

The new H mark incorporates a bolt. An original vector view of Westminster at dusk frames the suggested hours. Cobalt marks the forecast and actions, lavender shades the selected hours, and green shows observed demand after reveal. Text, line styles and outlines reinforce those distinctions. Advanced Mode keeps its dark analytical workspace and shares the new wordmark.

- **Planner** puts the forecast and recommendation beside unselected campaign choices. The expected peak and historical comparison sit with the chart. On phones the forecast comes first, followed by the controls. Notes, hourly data, the previous week and calculation details expand on demand.
- **Explanation** shows the leading model influence with the suggested hours. “Why these hours?” opens up to three signed influences and links to the corresponding local explanation in Advanced Mode. Manual timing has a separate forecast comparison and restore action.
- **Performance** keeps My Decisions and Compare Strategies. Peak counts and percentages use the same 180 days. At a fixed 18:00 start, one hour covered 57 peaks against 145 for XGBoost. With four hours, both covered 179. Detailed rules, coverage metrics and definitions remain available.
- **Evidence and scope** stay close to their use. The footer credits nearly 168 million readings across 5,561 trial households. Help explains hourly participation and storage. The community example describes a possible benefit. The replay measures timing only and makes no claim about behaviour, savings or emissions.

No models, release data, API contracts, calculations or dependencies changed. The historical comparison still uses strictly lower peaks from complete days in the preceding 30 days. Skipped days remain outside timing averages.

## Browser review

Edge ran the local React application against the non-synthetic `a4-final-v2` release. Screens below are viewport captures.

| View | Original | Redesign |
| --- | --- | --- |
| Desktop · 1440 × 960 | [Planner](screenshots/before-desktop.png) | [Planner](screenshots/after-desktop.png) |
| Laptop · 1366 × 768 | [Planner](screenshots/before-laptop.png) | [Planner](screenshots/after-laptop.png) |
| Tablet · 820 × 1180 | [Planner](screenshots/before-tablet.png) | [Planner](screenshots/after-tablet.png) · [Controls](screenshots/after-tabcontrols.png) |
| Phone · 390 × 844 | [Planner](screenshots/before-mobile.png) | [Planner](screenshots/after-mobile.png) · [Controls](screenshots/after-controls.png) · [Result](screenshots/after-phone-result.png) |
| Manual timing | [Explanation](screenshots/before-manual.png) | [Explanation](screenshots/after-manual.png) · [Advanced](screenshots/after-advanced.png) |
| Historical result | [Evaluation](screenshots/before-result.png) | [Evaluation](screenshots/after-result.png) · [Skip](screenshots/after-skip.png) |
| Performance | [History](screenshots/before-performance.png) · [Strategies](screenshots/before-compare.png) | [History](screenshots/after-performance.png) · [Strategies](screenshots/after-compare.png) · [Phone](screenshots/after-strategies-phone.png) |

After the first pass, I adjusted spacing in the time range, improved the contrast behind phone copy, reduced phone tick density and arranged tablet choices side by side. The laptop reveal action now ends at y = 698. On the 390 px phone, the action moved from y = 1,816 to y = 1,427 and still needs scrolling.

I checked arrow-key inspection, Enter to adjust the start, restore, all three campaign choices, reveal, [previous demand](screenshots/after-week.png), explanation handoff, Performance keyboard navigation and all four comparison durations. I also reviewed [help](screenshots/after-help.png), [empty history](screenshots/after-empty.png), [unavailable date recovery](screenshots/after-date-error.png), [1024 px](screenshots/after-compact.png) and [320 px](screenshots/after-narrow.png).

## Verification and limits

| Check | Result |
| --- | --- |
| Backend build and tests | 79 passed |
| Frontend TypeScript and Vite production build | Passed, 2,290 modules transformed |
| Frontend unit, analytics and release browser tests | 27 passed, including new one-hour and four-hour comparison assertions, CSV, storage migration, blind replay, Advanced Mode and responsive checks at seven widths |

The standard frontend commands initially failed in the managed Windows environment. The successful run used temporary test copies with the same assertions. esbuild read the two TypeScript modules from source strings because parent directory access failed. Vite used native configuration loading with `import.meta.dirname` in place of `__dirname`. Edge used disposable headless profiles with `--no-sandbox` for local checks after graphics process crashes. These workarounds are outside the product code.

These are browser and automated checks. The five-second comprehension and 30/60-second decision targets still need timed sessions with first-time users. Physical devices and screen readers were not tested.

## Final refinements and theme support

The planner now explains why households might move electricity use away from peak hours. One line beneath it gives the scale of the trial, nearly 168 million readings from 5,561 participating London households. The illustration and desktop layout stay in place.

On a 390 × 844 viewport, the bottom of **Reveal actual demand** moved from y = 1,427 to y = 817 on the initial day. The controls follow the recommendation, with the full 133 px plot below them. Smaller screens and longer explanations can still require scrolling. The time menu retains the suggested label in its options.

The sun/moon button follows the system until a visitor chooses a theme. The choice is saved locally and shared across Standard and Advanced Mode. Some scientific plots and photographic headers keep their navy background in both themes to preserve contrast with existing annotations. Forecast and observed lines use different strokes as well as different colours.

| Rendered Edge viewport | Light | Dark |
| --- | --- | --- |
| Desktop 1440 × 960 | [Planner](screenshots/final-desktop-light.png) | [Planner](screenshots/final-desktop-dark.png) |
| Tablet 820 × 1180 | [Planner](screenshots/final-tablet-light.png) | [Planner](screenshots/final-tablet-dark.png) |
| Phone 390 × 844 | [Controls](screenshots/final-mobile-light.png) · [Chart](screenshots/final-plot-light.png) | [Controls](screenshots/final-mobile-dark.png) · [Chart](screenshots/final-plot-dark.png) |

I checked system changes, Tab focus and Enter activation, persistence across a fresh document and reload, an [adjusted draft with expanded AI details](screenshots/final-manual.png), the [historical reveal](screenshots/final-result.png), Performance and Advanced views. I also inspected 320 px and 1366 px layouts. Browser checks included chart tooltips, text contrast spot checks and a visual review of the time selector after correcting a clipped phone label.

TypeScript and the Vite production build passed (2,292 modules). All 28 frontend tests passed, including the new theme, blind replay and mobile layout assertions. The same temporary Windows workarounds described above were used. The backend and models were unchanged and their suite was not rerun for this refinement. These results cover emulated Edge viewports. Physical devices, other browser engines, screen readers and a full accessibility audit remain unverified.

On phones and tablets, dense Advanced Mode charts scroll inside their panels to keep axis labels readable. I checked both ends of the plots in Forecast Lab, Energy Analytics and Explainable AI at 390 and 820 px. The planner plot still fits the available width.

The managed shell temporarily refused new processes with Windows error 1909 after browser testing. The completed test runs returned successfully. Future runs on this machine may need to wait for the account lock to clear.
