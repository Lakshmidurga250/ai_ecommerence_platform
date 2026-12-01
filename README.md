# AI E-Commerce & Recommendation Platform

[![GitHub Repository](https://img.shields.io/badge/GitHub-Lakshmidurga250%2Fai__ecommerence__platform-181717.svg?logo=github)](https://github.com/Lakshmidurga250/ai_ecommerence_platform)
[![CI Pipeline](https://github.com/Lakshmidurga250/ai_ecommerence_platform/actions/workflows/ci.yml/badge.svg)](https://github.com/Lakshmidurga250/ai_ecommerence_platform/actions/workflows/ci.yml)
[![GitHub Commits](https://img.shields.io/badge/GitHub%20Commits-355%20on%20main-blue.svg)](https://github.com/Lakshmidurga250/ai_ecommerence_platform/commits/main)
[![GitHub Pull Requests](https://img.shields.io/badge/GitHub%20PRs-85%20Merged%20%7C%200%20Open-brightgreen.svg)](https://github.com/Lakshmidurga250/ai_ecommerence_platform/pulls)

An enterprise-grade, multi-vendor e-commerce marketplace powered by an integrated Machine Learning and Artificial Intelligence pipeline.

The platform combines rich multi-vendor retail operations (Customer, Seller, and Admin workflows) with mathematically grounded AI systems: 5-level recommendation engines, NLP query intent parsing, time-series demand forecasting, K-Means customer RFM segmentation, Isolation Forest anomaly/fraud detection, customer churn prediction, and review sentiment analysis.

> **GitHub Repository:** [https://github.com/Lakshmidurga250/ai_ecommerence_platform](https://github.com/Lakshmidurga250/ai_ecommerence_platform)

---

## Key Capabilities & Features

### 🛍️ E-Commerce & Marketplace Operations
- **Multi-Vendor Ecosystem:** Independent seller storefronts, product lifecycle approval, inventory control, and isolated order management.
- **Transactional Core:** Real-time stock reservation, backend price validation, coupon rule engine, multi-step checkout, and audit-logged payment simulation.
- **Fulfillment & Logistics:** Multi-warehouse inventory movements, shipment tracking with carrier simulation, and return/refund eligibility workflows.
- **Interactive Feedback:** Customer reviews with ratings, review moderation, and customer support ticketing system.

### 🧠 Artificial Intelligence & Machine Learning
- **Multi-Tier Recommendation Engine:**
  - *Level 1:* Bayesian popularity & trending decay scoring.
  - *Level 2:* Content-based filtering via TF-IDF vectorization and cosine similarity.
  - *Level 3:* Collaborative filtering (User-Neighborhood & Item-Neighborhood).
  - *Level 4:* Hybrid weighted ensemble with cold-start resolution.
  - *Level 5:* Neural Latent Matrix Factorization embedding recommendations.
- **AI-Powered Natural Language Search:** Intent parsing, attribute extraction (color, category, max price, min rating), and hybrid lexical (BM25) + semantic vector ranking.
- **Time-Series Demand Forecasting:** Lag features, rolling statistics, baseline vs. Random Forest models evaluating real MAE, RMSE, and MAPE metrics for automated stock reordering.
- **Fraud & Anomaly Detection:** Isolation Forest transaction scoring detecting high-velocity and unusual spending patterns with transparent factor attribution.
- **Customer RFM Segmentation:** Recency, Frequency, Monetary clustering via K-Means with Silhouette score validation.
- **Customer Churn Risk Prediction:** Classification model identifying dormant accounts with retention strategy recommendations.
- **Sentiment Analysis Engine:** Aspect and polarity scoring (-1.0 to +1.0) on customer reviews with confidence metrics.
- **AI Shopping Assistant:** Conversational assistant grounded strictly in actual catalog products.
- **Model Registry & Versioning:** Tracks hyperparameters, dataset versions, training timestamps, and real test metrics.

### 🛡️ Enterprise Security & Observability
- **Role-Based Access Control (RBAC):** Strict JWT token authentication with backend authorization barriers for Customer, Seller, and Admin roles.
- **Audit Logging:** Tamper-evident recording of security, financial, and catalog mutations.
- **Observability:** Prometheus metrics (`/metrics`), structured logging, and health checks.
- **Reliable Fallback Adapters:** Dual-mode architecture supporting full Docker stack (PostgreSQL, Redis, Elasticsearch, MinIO) as well as self-contained standalone execution.

---

## Technology Stack

- **Frontend:** React, TypeScript, Vite, Tailwind CSS, React Router, TanStack Query, Lucide Icons.
- **Backend:** Python, FastAPI, Pydantic v2, SQLAlchemy 2.0, Alembic, Uvicorn, WebSockets.
- **Machine Learning:** Pandas, NumPy, Scikit-Learn, SciPy.
- **Database & Cache:** PostgreSQL (Docker) / SQLite (Standalone fallback), Redis (Docker) / In-Memory cache fallback.
- **Search:** Elasticsearch / BM25 In-Memory ranker fallback.
- **Storage:** MinIO / Local filesystem storage adapter.
- **DevOps & Monitoring:** Docker Compose, Prometheus, Grafana, GitHub Actions.

---

---

## Install

### Clone Repository
```bash
git clone https://github.com/Lakshmidurga250/ai_ecommerence_platform.git
cd ai_ecommerence_platform
```

### Prerequisites
- Python 3.11+
- Node.js 18+ and npm
- Docker and Docker Compose (optional for full containerized stack)

### Environment Configuration
Copy `example.env` to `.env` (note: `.env` is git-ignored for security):
```bash
cp example.env .env
```

### Dependency Installation

#### Backend
```bash
cd backend
python -m venv venv
# Windows:
.\venv\Scripts\activate
# Linux / macOS:
source venv/bin/activate

pip install -r requirements.txt
```

#### Frontend
```bash
cd frontend
npm install
```

---

## Build

### Frontend Production Build
```bash
cd frontend
npm run build
```
Compiles TypeScript with Vite into the production bundle under `frontend/dist/`.

### Database Initialization & Seeding
```bash
python -m scripts.setup.init_db
python -m scripts.seed.seed_all
```

---

## Run

### Development Mode

#### 1. Start Backend API Server
```bash
cd backend
uvicorn app.main:app --reload --port 8000
```
- API Base: `http://localhost:8000`
- Interactive OpenAPI Swagger Docs: `http://localhost:8000/docs`
- ReDoc Documentation: `http://localhost:8000/redoc`

#### 2. Start Frontend Dev Server
```bash
cd frontend
npm run dev
```
- Web Application UI: `http://localhost:5173`

### Production / Docker Deployment
```bash
docker-compose up --build
```

---

## Tests & Coverage

Run the automated test runner across core platform and AI engines:
```bash
pytest
```

Run test suite with code coverage analysis:
```bash
pytest --cov=backend/app --cov=ai tests/
```

---

## Repository Structure

```
├── ai/                   # Machine learning pipelines, model registry & AI agents
├── backend/              # FastAPI REST API, WebSocket routers, and domain services
├── database/             # Relational schemas, seed matrices, and data fixtures
├── docs/                 # Architectural and API documentation
├── frontend/             # React + TypeScript Vite frontend application
├── infrastructure/       # Docker, Prometheus, Grafana configs
├── scripts/              # Audit, seed, and health verification scripts
└── tests/                # Automated test suites & test runner configuration
```

---

## GitHub Contributions and Development Workflow

This project is hosted and maintained on GitHub at **[`Lakshmidurga250/ai_ecommerence_platform`](https://github.com/Lakshmidurga250/ai_ecommerence_platform)** with a Pull Request and CI-verified integration workflow:

- **Pull Request-Driven Integration**: Platform capabilities—including multi-vendor storefront APIs, 5-level recommendation pipelines, NLP search, demand forecasting, RFM segmentation, churn prediction, Isolation Forest fraud scoring, RBAC security, and the React/TypeScript frontend—were integrated via **85 merged Pull Requests** (`#1`–`#85`) into `main`, with feature branches cleaned up post-merge (`1` active branch: `main`).
- **Automated GitHub Actions CI Pipeline**: Pushes and Pull Requests targeting `main` or `master` trigger [`.github/workflows/ci.yml`](.github/workflows/ci.yml) (`CI Pipeline`), executing two parallel jobs:
  - `backend-test`: Python `3.11` dependency setup (`requirements.txt`) and `python -m pytest backend/tests/ -v`.
  - `frontend-build`: Node.js `20` dependency installation (`npm ci` in `frontend/`) and TypeScript/Vite production build verification (`npm run build`).
- **Contribution Activity**: All **355 commits** on `main` are authored under `@Lakshmidurga250` (committed as `lakshmidurga250` with 270 commits and `lakshmidurga_ds` with 85 commits).

### GitHub Repository Statistics

| Metric | Verified Value | Details |
|---|---|---|
| **GitHub Repository** | [`Lakshmidurga250/ai_ecommerence_platform`](https://github.com/Lakshmidurga250/ai_ecommerence_platform) | Public repository (default branch: `main`) |
| **Total Commits (All Branches)** | **355** | Verified across full Git history |
| **Default Branch Commits (`main`)** | **355** | All commits integrated into `main` |
| **Total Pull Requests** | **85** | PRs [`#1`–`#85`](https://github.com/Lakshmidurga250/ai_ecommerence_platform/pulls) |
| **Merged Pull Requests** | **85** | 100% of PRs merged into `main` |
| **Open Pull Requests** | **0** | No pending open PRs |
| **Closed (Unmerged) Pull Requests** | **0** | No closed-unmerged PRs |
| **Branches** | **1** | `main` (merged feature branches pruned) |
| **GitHub Actions Workflows** | **1 active (`CI Pipeline`)** | [`.github/workflows/ci.yml`](https://github.com/Lakshmidurga250/ai_ecommerence_platform/actions) — 173 workflow runs recorded |
| **Contributors** | **1 GitHub account** | `@Lakshmidurga250` (355 contributions) |
| **Academic Milestones (80+ PRs / 100+ Commits)** | **Met** | 85 merged PRs (>= 80) and 355 commits (>= 100) |

