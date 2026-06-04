
# ForecastNova — Enterprise AI Demand Forecasting Platform

<div align="center">

### Advanced Full-Stack AI-Powered Demand Forecasting System

Built with FastAPI, React, Machine Learning, and MySQL

![Python](https://img.shields.io/badge/Python-3.12-blue?style=for-the-badge\&logo=python)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-green?style=for-the-badge\&logo=fastapi)
![React](https://img.shields.io/badge/React-18-blue?style=for-the-badge\&logo=react)
![MySQL](https://img.shields.io/badge/MySQL-8.0-orange?style=for-the-badge\&logo=mysql)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-Styled-38B2AC?style=for-the-badge\&logo=tailwind-css)

</div>

# Overview

ForecastNova is an enterprise-grade AI demand forecasting platform designed to help businesses analyze sales trends, automate forecasting pipelines, monitor anomalies, and optimize inventory management using machine learning.

The platform provides:

* AI-powered demand forecasting
* Real-time analytics dashboards
* Automated scheduling and monitoring
* Intelligent anomaly detection
* Inventory optimization recommendations
* Enterprise API and webhook integrations
* Alert and notification systems
* Multi-model forecasting comparison

---

# System Architecture

```text
Frontend (React + Tailwind)
        ↓
FastAPI Backend (REST APIs)
        ↓
Machine Learning Services
        ↓
MySQL Database
```

---

# Tech Stack

| Layer              | Technology      |
| ------------------ | --------------- |
| Frontend           | React 18 + Vite |
| Backend            | FastAPI         |
| Database           | MySQL 8.0       |
| ORM                | SQLAlchemy      |
| Authentication     | JWT + bcrypt    |
| Machine Learning   | Scikit-learn    |
| Data Processing    | Pandas + NumPy  |
| Charts & Analytics | Recharts        |
| Styling            | Tailwind CSS    |
| API Client         | Axios           |
| Scheduling         | APScheduler     |
| Notifications      | SMTP Email      |
| Deployment Ready   | Docker          |

---

# Core Features

## Dataset Management

* CSV dataset upload
* Secure file validation
* Data preview support
* Dataset history management
* Large dataset handling (10k+ rows)

---

## AI Forecasting Engine

* Linear Regression
* Random Forest
* Gradient Boosting
* Ridge Regression
* Multi-model comparison
* Accuracy evaluation metrics
* Forecast retraining support

---

## Analytics Dashboard

* Revenue analytics
* Category-wise analysis
* Regional insights
* Inventory monitoring
* Real-time statistics
* Interactive charts

---

## Anomaly Detection

* Sales spike detection
* Sudden drop identification
* Threshold-based monitoring
* Real-time anomaly alerts

---

## Intelligent Automation

* Daily, weekly, and monthly forecast scheduling
* Automated forecasting jobs
* Job execution logging
* Forecast history tracking

---

## Inventory Optimization

* EOQ (Economic Order Quantity)
* Low stock prediction
* Demand spike recommendations
* Inventory balancing suggestions

---

## Alerts & Notifications

* Email notifications
* Forecast alerts
* Threshold monitoring
* Real-time alert center

---

## Enterprise Integrations

* Webhook integrations
* External ERP connectivity
* Third-party API support
* Custom integration support

---

# Project Structure

```bash
ForecastNova/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── services/
│   │   ├── workers/
│   │   └── core/
│   │
│   ├── uploads/
│   ├── exports/
│   ├── tests/
│   ├── main.py
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   ├── components/
│   │   ├── hooks/
│   │   └── services/
│   │
│   ├── public/
│   └── package.json
│
└── README.md
```

---

# Installation Guide

## Prerequisites

Before running the project, install:

* Python 3.12
* Node.js 18+
* MySQL 8.0
* Git

---

# Backend Setup

```bash
cd backend

python -m venv venv
```

### Activate Virtual Environment

#### Windows

```bash
venv\Scripts\activate
```

#### Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Frontend Setup

```bash
cd frontend

npm install
```

---

# Database Setup

## Step 1 — Create Database

```sql
CREATE DATABASE demand_forecasting;
```

---

## Step 2 — Configure Environment Variables

Create `.env` inside backend folder:

```env
DATABASE_URL=mysql+pymysql://root:password@localhost/demand_forecasting

SECRET_KEY=forecastnova_secret
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=60
```

---

## Step 3 — Run SQL Migrations

Run these files in MySQL Workbench:

```text
backend/migrate_phase3.sql
backend/migrate_phase4.sql
```

---

# Running the Application

## Start Backend

```bash
cd backend

venv\Scripts\activate

mkdir uploads

uvicorn main:app --reload
```

Backend URL:

```text
http://127.0.0.1:8000
```

Swagger Documentation:

```text
http://127.0.0.1:8000/docs
```

---

## Start Frontend

```bash
cd frontend

npm run dev
```

Frontend URL:

```text
http://localhost:5173
```

---

# Authentication

The application uses JWT-based authentication.

### Login Endpoint

```http
POST /api/auth/login
```

After login:

1. Copy `access_token`
2. Open Swagger UI
3. Click `Authorize`
4. Paste token:

```text
Bearer YOUR_TOKEN
```

---

# API Modules

| Module         | Endpoint             |
| -------------- | -------------------- |
| Authentication | `/api/auth`          |
| Datasets       | `/api/datasets`      |
| Forecasting    | `/api/forecasts`     |
| Dashboard      | `/api/dashboard`     |
| Reports        | `/api/reports`       |
| Analytics      | `/api/analytics`     |
| Notifications  | `/api/notifications` |
| Monitoring     | `/api/monitoring`    |
| Anomalies      | `/api/anomalies`     |
| Alerts         | `/api/alerts`        |
| Integrations   | `/api/integrations`  |
| AI Features    | `/api/ai`            |
| Widgets        | `/api/widgets`       |

---

# Machine Learning Features

* Forecast accuracy analysis
* RMSE / MAE evaluation
* Multi-model comparison
* Trend forecasting
* Seasonal demand prediction
* Historical sales learning

---

# Sample Use Cases

* Retail demand forecasting
* Inventory optimization
* Sales trend prediction
* Supply chain planning
* Warehouse management
* Seasonal demand analysis

---

# Security Features

* JWT Authentication
* Password hashing with bcrypt
* Rate limiting
* Secure uploads
* Role-based access
* Protected APIs

---

# Common Errors & Fixes

| Error                     | Solution                         |
| ------------------------- | -------------------------------- |
| uploads directory missing | `mkdir backend/uploads`          |
| CORS blocked              | Enable CORSMiddleware in FastAPI |
| bcrypt version issue      | `pip install bcrypt==4.0.1`      |
| email-validator missing   | `pip install email-validator`    |
| Python 3.14 errors        | Use Python 3.12                  |
| Access denied MySQL       | Update `.env` DATABASE_URL       |
| Dataset not loading       | Verify backend is running        |
| Forecast API failing      | Check dataset_id and columns     |

---

# Future Enhancements

* Deep Learning Forecast Models
* LSTM Forecasting
* Cloud Deployment
* Kubernetes Scaling
* Live Streaming Analytics
* AI Chat Assistant
* Multi-tenant Architecture

---


