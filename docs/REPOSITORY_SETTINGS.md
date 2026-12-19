# GitHub Repository Settings & Configuration Reference

> **Usage Note:** This document provides verified metadata and actionable GitHub configuration recommendations for **Hindcast London (`London-Energy-Forecasting`)**. Apply these settings manually in GitHub Repository Settings; no remote changes have been made automatically.

---

## A. Basic Repository Information

| Setting | Recommended Value | Verification Status |
|---|---|---|
| **Repository Name** | `London-Energy-Forecasting` | Verified (matches workspace folder & footer URL) |
| **Short Description** | `Historical London smart-meter electricity analytics, 24-hour midnight forecasting (XGBoost, SARIMAX, Ridge, ARIMA), and explainable model comparison with a React + Express web platform.` | Ready to paste (183 chars; GitHub limit 350 chars) |
| **Verified Team Repo URL** | `https://github.com/ahmed-mohamed-ref3at/London-Energy-Forecasting` | Verified in `v2/web/frontend/src/components/SiteFooter.tsx` |
| **Personal Repo URL** | `[Confirm: https://github.com/nouramaherelamin/London-Energy-Forecasting]` | Requires owner confirmation (no local `.git` folder present) |
| **Website / Live Demo URL** | *(Leave blank until deployed)* | No live deployment verified in repository |
| **Visibility** | **Public** | Recommended for portfolio showcase; all data is derived from public Low Carbon London & Open-Meteo ERA5 (CC-BY-4.0) archives, and `.gitignore` blocks `.env`, keys, and private artifacts. |

---

## B. GitHub Topics

Copy-ready, lowercase, hyphenated topics grounded strictly in verified project technologies and domain:

```text
time-series-forecasting
energy-forecasting
smart-meter
explainable-ai
xgboost
sarimax
ridge-regression
pyspark
python
typescript
react
express
parquet
data-engineering
```

*(14 focused topics — within GitHub's 20-topic limit; excludes any unused frameworks.)*

---

## C. Repository Presentation

- **README Presentation:** Root `README.md` is structured with centered header badges, collapsible Table of Contents, two-column verified screenshot grid (`docs/rebranding/screenshots/`), visible `## System Architecture` and `## Application Lifecycle & Workflow` Mermaid diagrams, verified 7-method evaluation table, collapsible Project Structure, and Author & Contact block.
- **Social Preview Image (1280 × 640 recommended):** Crop or frame `docs/rebranding/screenshots/final-desktop-dark.png` (Campaign Planner dark mode with Westminster dusk skyline and 24-hour demand chart) in **Settings → General → Social preview**.
- **GitHub "About" Section:**
  - Enable **Description** and **Topics** from Sections A and B.
  - Uncheck **Packages** (no published npm/PyPI package).
  - Enable **Releases** once an initial version tag is published.
- **Documentation Navigation:** Supporting docs are cleanly organized under `docs/` (`ARCHITECTURE.md`, `TESTING.md`, `PROJECT_STRUCTURE_AUDIT.md`, `architecture/`, `implementation/`, `quality-assurance/`, `rebranding/`).

---

## D. GitHub Features

| Feature | Recommendation | Justification |
|---|---|---|
| **Issues** | **Enable** | Useful for tracking reproducibility questions, bug reports, or future NWP weather/probabilistic forecast enhancements. |
| **Releases** | **Enable** | Matches the project's versioned release artifact model (`a4-final-v2`, Protocol `2.0`). |
| **GitHub Actions** | **Enable** | Ideal for automated CI running `v2/web/backend` (`npm test`), `v2/web/frontend` (`npm run build` + unit tests), and Python `pytest` suites. |
| **Security (Dependabot & Secret Scanning)** | **Enable** | Recommended for maintaining Node.js (`express`, `react`, `vite`) and Python (`xgboost`, `statsmodels`, `pyspark`) dependencies safely. |
| **Discussions** | **Disable** | Unnecessary overhead for a completed portfolio/capstone project without an active user community. |
| **Projects** | **Disable** | Project delivery is complete; avoids exposing empty Kanban boards. |
| **Wiki** | **Disable** | Documentation is version-controlled directly in `README.md`, `docs/`, and `v2/docs/`. |
| **Sponsorships** | **Disable** | Not applicable to a portfolio/academic research project. |

---

## E. Releases and Versioning

*No GitHub release is currently verified (no `.git` metadata in local workspace).*

- **Versioning Approach:** Semantic Versioning (`vMAJOR.MINOR.PATCH`), aligned with the verified V2 scientific checkpoint (`a4-final-v2`).
- **Suggested Initial Release Tag:** `v2.0.0` (reflecting the completed V2 forecasting pipeline, `a4-final-v2` release manifest, and rebranded dual-mode web application).
- **Release Naming Convention:** `v2.0.0 — Hindcast London (a4-final-v2 Release)`
- **Recommended Release Notes Structure:**
  1. Scientific scope & dataset provenance (Low Carbon London + Open-Meteo ERA5)
  2. Verified 7-method final historical test summary (`XGBoost` `+30.02%` skill vs. `Weekly`)
  3. Web platform highlights (Campaign Planner + 8 Advanced Mode workspaces)
  4. Verification summary (`79` backend tests, `11` frontend unit tests, 43 SHA-256-locked artifacts)
  5. Mandatory historical exposure disclosure
- **Pre-Release Conditions:**
  - Initialize/verify Git remote and clean commit history.
  - Add a `LICENSE` file.
  - Confirm `v2/web/backend` (`npm test`), `v2/web/frontend` (`npm run build` + `test:unit`), and Python `pytest` pass on CI.
  - Remove or confirm exclusion of `v2/web/frontend/business-tests.log`.

---

## F. Deployment and External Links

### Existing Infrastructure (Verified in Repository)
- **Backend Containerization:** `v2/web/backend/Dockerfile`, `v2/web/backend/docker-compose.yml`, and `v2/web/backend/Dockerfile.dockerignore` exist for containerizing the Express API.
- **Local Development Stack:** Express API (`:4000`) + Vite React dev server (`:5173`) with `/api` proxy (`VITE_API_PROXY`).
- **No Live Deployment Verified:** No production URL, Vercel/Netlify/Render config, or `.github/workflows/` CI files exist in the repository.

### Recommended Future Infrastructure (Proposed)
- **CI/CD (`.github/workflows/ci.yml`):** Run backend `npm ci && npm test`, frontend `npm ci && npm run build && npm run test:unit`, and Python `pytest` on every push/PR to `main`.
- **Deployment Option (If Live Demo Desired):**
  - Host the read-only Express release API (`DATA_MODE=release`) on **Render**, **Railway**, or **Fly.io** (using the existing `v2/web/backend/Dockerfile` with repo root context so the 43 release artifacts are mounted).
  - Host the static React build (`v2/web/frontend/dist`) on **Vercel** or **Cloudflare Pages**, pointing `VITE_API_PROXY` / API base URL to the hosted backend.
- **Required External Attributions:**
  - Low Carbon London Smart Meter Dataset: `https://data.london.gov.uk/dataset/smartmeter-energy-consumption-data-in-london-households-vqm0d`
  - Open-Meteo ERA5 Weather Archive (CC-BY-4.0): `https://open-meteo.com/`

---

## G. Repository Maintenance

- **Branch Strategy:** Protect `main` (require PR + passing CI checks before merge); use feature branches (`feat/...`, `fix/...`, `docs/...`) for future updates.
- **`.gitignore`:** Updated to allowlist `!/docs/`, `!/docs/**`, and `!/.gitattributes` alongside existing project folders while blocking `node_modules/`, `dist/`, `.env*`, `*.log`, `*.sqlite`, and private data directories.
- **License Selection:** **No `LICENSE` file currently exists in the repository.** Recommended: add an **MIT License** (for source code) with a clear notice that underlying datasets remain governed by their upstream licenses (London Datastore Open Government Licence & Open-Meteo ERA5 CC-BY-4.0). *Confirm with all team contributors before adding a license.*
- **Contribution Guidelines & Templates:** Optional for a completed portfolio repo; if opened for external collaboration, add a concise `CONTRIBUTING.md` explaining the SHA-256 manifest constraint (`v2/docs/consumer_artifact_manifest.json`) so contributors do not accidentally break `release` mode.
- **Security Policy:** Not strictly required for a static/historical read-only replay app, though enabling GitHub Dependabot alerts is recommended.
