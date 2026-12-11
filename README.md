# ApnoMart

**Business Intelligence & Sales Analytics Dashboard**

## 🚀 Live Demo

<div align="center">

### **[Open the Live Dashboard →](https://apnomart-dashboard.onrender.com)**

[**Backend API**](https://apnomart-api.onrender.com) · [**API Documentation**](https://apnomart-api.onrender.com/docs)

</div>

ApnoMart is a full-stack analytics platform that transforms a validated sales dataset into interactive executive insights. It combines a responsive React dashboard with a FastAPI analytics service, secure session handling, and evidence-backed business intelligence.

<p>
  <img alt="React" src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white">
  <img alt="Vite" src="https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white">
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind_CSS-3-38B2AC?logo=tailwindcss&logoColor=white">
  <img alt="Plotly" src="https://img.shields.io/badge/Plotly-4-3F4F75?logo=plotly&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-0.110+-009688?logo=fastapi&logoColor=white">
  <img alt="Pandas" src="https://img.shields.io/badge/Pandas-2.2+-150458?logo=pandas&logoColor=white">
  <img alt="Pytest" src="https://img.shields.io/badge/Pytest-8+-0A9EDC?logo=pytest&logoColor=white">
  <img alt="MIT License" src="https://img.shields.io/badge/License-MIT-yellow.svg">
</p>

## Table of Contents

- [Overview](#overview)
- [Dashboard Modules](#dashboard-modules)
- [Interactive Filtering](#interactive-filtering)
- [Dashboard Screenshot](#dashboard-screenshot)
- [Architecture](#architecture)
- [Render Deployment](#render-deployment)
- [Data Flow](#data-flow)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Backend API](#backend-api)
- [Dataset Handling](#dataset-handling)
- [Testing](#testing)
- [Development Commands](#development-commands)

## Overview

ApnoMart provides a focused, read-only analytical workspace for exploring sales, profitability, customer behavior, regional performance, and AI-style business insights.

Implemented capabilities include:

- Six navigable dashboard modules with responsive desktop and mobile layouts.
- Shared filters that update every module consistently.
- Interactive Plotly charts with cross-filtering and drill-down views.
- KPI summaries, weighted margins, rankings, and detailed transaction analysis.
- Secure, server-issued session tokens for authenticated API requests.
- Strict validation of the official dataset before analytics become available.
- Light and dark theme support with persisted preferences.
- Explicit handling for empty results, unavailable dimensions, and backend errors.

The dashboard is intentionally built around a single official dataset. Dataset uploads and deletion are disabled; the application loads the approved CSV from local storage and exposes it as a shared read-only analytical source.

## Dashboard Modules

| Module | Implemented analysis |
| --- | --- |
| **Executive Overview** | Total sales, profit, order count, profit margin, average order value, monthly trends, category sales, regional profit, and segment performance. |
| **Revenue Intelligence** | Monthly and weekly trends, top products, category contribution, payment-method performance, quantity-versus-revenue analysis, and product drill-downs. |
| **Profitability Deep Dive** | Category margins, product profit, profitable and loss-making products, negative-profit transaction rows, loss-making orders, discount buckets, and regional profitability. |
| **Customer Intelligence** | Segment performance, segment-category preferences, payment preferences, weekday purchasing patterns, and top products by segment. |
| **Regional Performance** | Region-level sales and margins, city-level sales/profit comparisons, region-category heatmaps, and city rankings. |
| **AI Business Insights** | Evidence-linked executive summaries, leaders and discoveries, monthly trends, risks, anomaly candidates, discount associations, and prioritized recommendations. |

The AI Business Insights module uses deterministic, rule-based analysis of the selected data. It does not call an external AI service, project profit uplift, or claim that observed associations are causal.

## Interactive Filtering

All modules use a common filter model:

- Start and end date
- Region
- Category
- Customer segment
- Payment method
- Product

Filter controls support multi-select choices, active filter chips, individual chip removal, and a reset-all action. Analytics requests are debounced to reduce unnecessary backend calls.

Several charts also act as cross-filter controls:

- Executive category, region, and segment bars
- Revenue product, category, and payment-method bars
- Profitability product, category, region, and loss analyses
- Customer segment, category, payment, weekday, and product charts
- Regional performance, region-category matrix, and city views

The current filter state remains shared while navigating between modules.

## Dashboard Screenshot

Explore the ApnoMart experience across its welcome screen and core analytical modules.

<table>
  <tr>
    <td align="center">
      <h3>Welcome Screen</h3>
      <img src="screenshots/welcome-screen.png" alt="ApnoMart welcome screen with dashboard introduction">
    </td>
    <td align="center">
      <h3>Executive Overview — Light Theme</h3>
      <img src="screenshots/dashboard-light.png" alt="ApnoMart executive overview in the light theme">
    </td>
  </tr>
  <tr>
    <td align="center">
      <h3>Executive Overview — Dark Theme</h3>
      <img src="screenshots/dashboard-dark.png" alt="ApnoMart executive overview in the dark theme">
    </td>
    <td align="center">
      <h3>Revenue Intelligence</h3>
      <img src="screenshots/revenue-intelligence.png" alt="ApnoMart revenue intelligence analytics dashboard">
    </td>
  </tr>
  <tr>
    <td align="center">
      <h3>Profitability Deep Dive</h3>
      <img src="screenshots/profitability-deep-dive.png" alt="ApnoMart profitability deep dive analytics dashboard">
    </td>
    <td align="center">
      <h3>Regional Performance</h3>
      <img src="screenshots/regional-performance.png" alt="ApnoMart regional performance analytics dashboard">
    </td>
  </tr>
</table>

## Architecture

```text
Browser
  |
  | Local: relative /api, /health, /ready requests
  | Production: requests to VITE_API_BASE_URL
  v
React + Vite Frontend
  |-- Session lifecycle
  |-- Shared filter state
  |-- Dashboard modules
  |-- Plotly visualizations
  |
  | Local: Vite proxy forwards requests to 127.0.0.1:8010
  | Production: direct HTTPS REST / JSON requests
  v
FastAPI Backend
  |-- Authentication and session validation
  |-- Dataset readiness and profiling
  |-- Analytics endpoints
  |-- Rule-based insight generation
  |
  v
Pandas / NumPy Analytics
  |
  v
Validated Local CSV Dataset
```

The frontend is responsible for navigation, state management, request orchestration, chart rendering, and responsive presentation. The backend owns dataset validation, analytics calculations, session authentication, and response contracts.

## Render Deployment

The application is deployed entirely on Render:

| Render service | Service type | Purpose | Live URL |
| --- | --- | --- | --- |
| **ApnoMart Dashboard** | Static Site | Builds and serves the React + Vite frontend from `frontend/dist` | [https://apnomart-dashboard.onrender.com](https://apnomart-dashboard.onrender.com) |
| **ApnoMart API** | Web Service | Runs the FastAPI backend with Uvicorn | [https://apnomart-api.onrender.com](https://apnomart-api.onrender.com) |

The interactive API documentation is available at [https://apnomart-api.onrender.com/docs](https://apnomart-api.onrender.com/docs).

### Frontend configuration

The frontend reads `VITE_API_BASE_URL` at build time. Set it to the deployed backend origin:

```text
VITE_API_BASE_URL=https://apnomart-api.onrender.com
```

When this variable is unset, the frontend uses relative paths such as `/api` and `/ready`. This is the local development behavior supported by the Vite proxy; it is not a cross-origin production configuration.

For the Render Static Site, use the `frontend` directory as the root, run `npm ci && npm run build`, and publish the generated `dist` directory.

### Backend configuration

For the Render Web Service, install `backend/requirements.txt` and start the application with Uvicorn. The backend must be configured with the deployed frontend origin in `ALLOWED_ORIGINS` so that browser requests are accepted by CORS.

The official dataset is not stored in the repository. On Render, upload it as a Secret File and set `OFFICIAL_DATASET_PATH` to the mounted file path. For example, if the Secret File is mounted at `/etc/secrets/apnomart-sales-data.csv`, configure:

```text
OFFICIAL_DATASET_PATH=/etc/secrets/apnomart-sales-data.csv
```

The backend validates the configured file at startup before analytics become available. The Secret File should contain only the approved dataset and must not be committed to source control.

## Data Flow

1. The browser requests backend health and readiness.
2. The backend creates a cryptographically generated session token.
3. The frontend validates the official dataset profile with the session token.
4. The active dataset is loaded once at backend startup and held in memory.
5. Each module sends the shared filters and session token to its analytics endpoint.
6. FastAPI validates the session and computes filtered aggregations with Pandas.
7. The frontend renders KPIs, tables, and interactive Plotly charts.
8. Chart selections update the shared filter state and trigger refreshed analytics.

The official dataset is never mutated by callers. Analytics retrieve deep copies from the service, and the application does not persist a separate session Parquet file for the official source.

## Technology Stack

### Frontend

- React 18
- Vite 6
- Tailwind CSS 3
- Plotly.js and `react-plotly.js`
- Lucide React icons
- Native Fetch API

### Backend

- FastAPI
- Uvicorn
- Pydantic
- Pandas and NumPy
- PyArrow
- OpenPyXL
- Python Multipart

### Quality and Tooling

- Pytest
- HTTPX
- PostCSS
- Autoprefixer

## Project Structure

```text
ApnoMart_AI_Dashboard/
|-- README.md
|-- .gitignore
|-- backend/
|   |-- app/
|   |   |-- api/endpoints/
|   |   |   |-- analytics.py
|   |   |   `-- data.py
|   |   |-- analytics_service.py
|   |   |-- config.py
|   |   |-- data_service.py
|   |   |-- main.py
|   |   |-- schema_detector.py
|   |   `-- session_manager.py
|   |-- data/
|   |   |-- sessions/
|   |   `-- uploads/
|   |-- tests/
|   `-- requirements.txt
`-- frontend/
    |-- src/
    |   |-- components/
    |   |   |-- charts/
    |   |   |-- common/
    |   |   |-- dashboard/
    |   |   |-- landing/
    |   |   `-- upload/
    |   |-- hooks/
    |   |-- styles/
    |   |-- theme/
    |   |-- utils/
    |   |-- App.jsx
    |   `-- main.jsx
    |-- index.html
    |-- package.json
    |-- vite.config.js
    `-- tailwind.config.js
```

## Getting Started

### Prerequisites

- Python 3.10 or newer
- Node.js and npm
- A local copy of the required ApnoMart CSV dataset

### 1. Open the project root

```powershell
Set-Location <path-to>\ApnoMart_AI_Dashboard
```

### 2. Prepare the required dataset

The required dataset is excluded from GitHub and is not included in this repository. Supply it locally at:

```text
backend\data\uploads\apnomart-sales-data.csv
```

The file must satisfy the backend's required schema, data-quality checks, and expected record count. Do not commit the dataset or any dataset-derived files.

### 3. Set up and start the backend

```powershell
Set-Location .\backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r .\requirements.txt
python -m uvicorn app.main:app --host 127.0.0.1 --port 8010 --reload
```

Keep this terminal running. The backend is available at `http://127.0.0.1:8010`.

### 4. Set up and start the frontend

Open a second PowerShell terminal:

```powershell
Set-Location .\frontend
npm install
npm run dev
```

Open `http://127.0.0.1:5173`. Vite proxies `/api`, `/health`, and `/ready` to the backend on port `8010`.

## Backend API

The FastAPI application exposes interactive documentation at `/docs` and `/redoc` when the backend is running.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/health` | Returns service health and version metadata. |
| `GET` | `/ready` | Reports whether the official dataset has loaded successfully. |
| `POST` | `/api/session/create` | Creates a cryptographically secure session token. |
| `GET` | `/api/session/validate` | Validates the `X-Session-ID` header. |
| `GET` | `/api/data/profile` | Returns the dataset schema and quality profile. |
| `GET` | `/api/data/preview` | Returns a limited, JSON-safe dataset preview. |
| `POST` | `/api/analytics/executive` | Returns executive KPIs and overview aggregations. |
| `POST` | `/api/analytics/revenue` | Returns revenue intelligence data. |
| `POST` | `/api/analytics/profitability` | Returns profitability and loss analysis. |
| `POST` | `/api/analytics/customer-intelligence` | Returns customer segment intelligence. |
| `POST` | `/api/analytics/regional-performance` | Returns regional and city performance. |
| `POST` | `/api/analytics/ai-insights` | Returns evidence-backed business insights. |
| `POST` | `/api/analytics/product-drilldown` | Returns details for a selected product. |

Analytics and dataset routes require a valid `X-Session-ID` header. Dataset upload and deletion routes exist but intentionally reject requests because the official dataset is read-only.

## Dataset Handling

The required dataset is intentionally excluded from GitHub. Local development uses `backend\data\uploads\apnomart-sales-data.csv` by default.

The backend reads the dataset path from `OFFICIAL_DATASET_PATH`. If the variable is unset, it defaults to `backend\data\uploads\apnomart-sales-data.csv`; when set, it loads the CSV from the configured absolute path. This override supports deployment without adding the dataset to the repository.

On Render, add the approved CSV as a Secret File and set `OFFICIAL_DATASET_PATH` to the Secret File's mounted path. Render mounts Secret Files as files rather than environment-variable contents, so the configured path must point to the mounted file.

At startup, the backend:

- Loads the CSV from `OFFICIAL_DATASET_PATH`.
- Validates required columns and record count.
- Checks required values, numeric fields, dates, and date-derived labels.
- Rejects duplicate columns, blank required values, invalid numeric values, and inconsistent date fields.
- Builds a schema profile with inferred types, canonical mappings, quality metrics, and analytical capabilities.
- Makes the validated dataset available to all authenticated sessions as a shared read-only source.

The application does not expose dataset records in this README or in repository documentation. The source dataset, generated session files, Parquet caches, spreadsheet files, and CSV files are excluded by `.gitignore`.

## Testing

The backend test suite covers health checks, secure sessions, dataset validation, read-only dataset behavior, schema profiling, executive analytics, revenue and profitability calculations, customer and regional intelligence, and evidence-backed AI insights.

Run the suite from the backend directory:

```powershell
Set-Location .\backend
.\.venv\Scripts\Activate.ps1
python -m pytest
```

To run a focused test file:

```powershell
python -m pytest .\tests\test_phase6_insights.py
```

The frontend currently has no automated test script in `package.json`. Validate its production build with:

```powershell
Set-Location .\frontend
npm run build
```

## Development Commands

| Task | Command |
| --- | --- |
| Start backend with reload | `python -m uvicorn app.main:app --host 127.0.0.1 --port 8010 --reload` |
| Run backend tests | `python -m pytest` |
| Start frontend dev server | `npm run dev` |
| Build frontend | `npm run build` |
| Preview frontend build | `npm run preview` |

## License

This project is licensed under the [MIT License](LICENSE).
