
##  Table of Contents
- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Features by Phase](#features-by-phase)
- [Installation](#installation)
- [Environment Setup](#environment-setup)
- [Database Setup](#database-setup)
- [Running the App](#running-the-app)
- [API Documentation](#api-documentation)
- [Project Structure](#project-structure)
- [Common Errors](#common-errors)

---

## Overview

ForecastNova is a full-stack AI demand forecasting platform that allows businesses to:
- Upload sales datasets and run ML-based demand forecasts
- Compare multiple models and pick the most accurate
- Detect anomalies in sales patterns
- Automate forecasting with scheduled jobs
- Get AI-driven inventory optimization recommendations
- Integrate with external systems via webhooks and APIs

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | FastAPI (Python 3.12) |
| Database | MySQL 8.0 + SQLAlchemy ORM |
| Auth | JWT (python-jose) + bcrypt |
| ML Models | Scikit-learn, Prophet (optional) |
| Frontend | React 18 + Vite |
| Styling | Tailwind CSS (dark mode) |
| Charts | Recharts |
| HTTP Client | Axios |

---

## Features by Phase

### Phase 4 — Intelligent Automation
- Automated forecast scheduling (hourly/daily/weekly/monthly)
- Configurable threshold-based alerts with email support
- Enterprise integrations: webhooks, ERP, inventory, external APIs
- AI Features: demand recommendations, buying behavior, demand spikes, low-stock prediction, EOQ inventory optimization
- Customizable dashboard widgets
- API rate limiting
- Secure file validation
- SMTP email notifications

---

## Installation

### Prerequisites
- Python 3.12
- Node.js 18+
- MySQL 8.0
- Git

### Step 1 — Clone the Repository
```bash
git clone https://github.com/vimalsajue007/Advance-AI-Demand-Forecasting.git
cd Advance-AI-Demand-Forecasting
```

### Step 2 — Backend Setup
```bash
cd backend
python -m venv venv

# Windows
venv\Scripts\activate

pip install -r requirements.txt
```

### Step 3 — Frontend Setup
```bash
cd frontend
npm install
```

---


## Database Setup

### Step 1 — Create Database
```sql
CREATE DATABASE demand_forecasting;
```

### Step 2 — Run Migrations (in order)
Open MySQL Workbench and run these files one by one:
```
backend/migrate_phase3.sql   -- Adds role, activity_logs, anomaly_detections, cache_entries
backend/migrate_phase4.sql   -- Adds schedules, alerts, integrations, widgets, rate_limits
```

---

## Running the App

### Backend
```bash
cd backend
venv\Scripts\activate        
mkdir uploads                
uvicorn main:app --reload
```
Backend runs at: **http://127.0.0.1:8000**
Swagger docs: **http://127.0.0.1:8000/docs**

### Frontend
```bash
cd frontend
npm run dev
```
Frontend runs at: **http://localhost:5173**

---

## API Documentation

Full Swagger UI available at `http://127.0.0.1:8000/docs`

### Authentication
All protected endpoints require Bearer token in the `Authorization` header.

To get a token:
1. `POST /api/auth/login` — returns `access_token`
2. Click **Authorize** in Swagger → paste token in **BearerAuth**

### API Groups

| Group | Base Path | Description |
|---|---|---|
| Authentication | `/api/auth/` | Register, login, profile |
| Datasets | `/api/datasets/` | Upload, list, preview, delete |
| Forecasts | `/api/forecasts/` | Create, compare, retrain |
| Dashboard | `/api/dashboard/` | Stats, activity, realtime |
| Reports | `/api/reports/` | Excel, PDF, AI insights |
| Notifications | `/api/notifications/` | List, mark read, delete |
| Admin | `/api/admin/` | Users, roles, system stats |
| Analytics | `/api/analytics/` | Region, category, revenue, inventory |
| Monitoring | `/api/monitoring/` | Logs, performance, history |
| Anomaly | `/api/anomalies/` | Detect, list |
| Schedules | `/api/schedules/` | Automated forecasting |
| Alerts | `/api/alerts/` | Threshold alerts |
| Integrations | `/api/integrations/` | Webhooks, ERP |
| AI Features | `/api/ai/` | Recommendations, spikes, EOQ |
| Widgets | `/api/widgets/` | Dashboard customization |

---


## Common Errors & Fixes

| Error | Fix |
|---|---|
| `uploads directory does not exist` | `mkdir backend/uploads` |
| `Access denied for user root@localhost` | Update `DATABASE_URL` in `.env`, encode `@` as `%40` |
| `Unknown column users.role` | Run `migrate_phase3.sql` in MySQL Workbench |
| `bcrypt error reading version` | `pip install bcrypt==4.0.1` |
| `email-validator not installed` | `pip install email-validator` |
| `pydantic-core PyO3 error` | Python 3.14 unsupported — use Python 3.12 |
| `Module type not specified` | Add `"type": "module"` to `frontend/package.json` |
| `Rate limit exceeded` | Wait 60 seconds or set `RATE_LIMIT_ENABLED=false` in `.env` |

---

## License

MIT License — © 2025 ForecastNova. Built for enterprise demand forecasting.
