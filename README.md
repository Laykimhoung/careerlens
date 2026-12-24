<div align="center">

<img src="frontend/public/favicon.svg" alt="CareerLens Logo" width="120" />

# CareerLens

**Full-stack university recruitment, Applicant Tracking System (ATS), and ML job-matching platform**  
*Angkor University · Python Programming II Assignment · Python · Django 5.2 · React 19 · LightGBM · Telegram Bot*

<p>
  <img src="https://img.shields.io/badge/course-Python%20Programming%20II-3776AB?style=flat-square&labelColor=18191D" alt="Python Programming II Assignment" />
  <img src="https://img.shields.io/badge/backend-Django%205.2%20%7C%20DRF-092E20?style=flat-square" alt="Django 5.2 and DRF" />
  <img src="https://img.shields.io/badge/frontend-React%2019%20%7C%20Vite%208-18191D?style=flat-square&logo=react&logoColor=61DAFB" alt="React 19 and Vite 8" />
  <img src="https://img.shields.io/badge/ML-LightGBM%20%7C%20MiniLM-9C27B0?style=flat-square" alt="LightGBM and MiniLM" />
  <img src="https://img.shields.io/badge/bot-%40careerlens__jobs__bot-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram Bot" />
  <img src="https://img.shields.io/badge/database-PostgreSQL%2016-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL 16" />
</p>

<p>
  <a href="#about-the-project">About</a> •
  <a href="#key-highlights">Key Highlights</a> •
  <a href="#core-modules">Core Modules</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#live-deployments">Live Deployments</a> •
  <a href="#getting-started">Getting Started</a> •
  <a href="#roles--workflows">Roles &amp; Workflows</a> •
  <a href="#developers">Developers</a>
</p>

</div>

---

## About the Project

**CareerLens** is a team full-stack web application built for our **Python Programming II** assignment at **Angkor University**. It connects university students, recent graduates, and employers inside one recruitment platform covering job discovery, an end-to-end **Applicant Tracking System (ATS)**, an in-house **Machine Learning job-matching engine**, **BYOK Google Gemini AI career tools**, and a **Telegram recruitment bot**.

- **End-to-end hiring workflow:** Supports three role-based portals (`CANDIDATE`, `COMPANY`, and `ADMIN`) from vacancy publishing and applications to interviews, formal offers, direct messaging, and audit logs.
- **Built to practice Python at scale:** Combines Django 5.2 REST Framework, SimpleJWT, PostgreSQL/Neon, local `sentence-transformers` + `LightGBM` ML inference, PDF resume parsing, Telegram webhook handling, and automated testing.
- **Bilingual & accessible UX:** Supports English (`en`) and Khmer (`km`) via `i18next`, dark/light theming, responsive layouts, and deep-link redirects between Telegram and the web app.

---

## Key Highlights

- **Role-Based ATS Pipeline (`CANDIDATE`, `COMPANY`, `ADMIN`):** Stateless JWT authentication (`SimpleJWT`) with silent token refresh, immutable status history (`APPLIED` → `REVIEWING` → `SHORTLISTED` → `INTERVIEW` → `OFFERED` / `REJECTED`), interview scheduling with meeting links, formal offer acceptance/decline flows, and private recruiter notes.
- **In-House ML Best-Fit Job Matching (`apps/ml_engine`):** Zero-external-API relevance engine pairing **`sentence-transformers/all-MiniLM-L6-v2`** (384-dim semantic embeddings with LRU caching) and a regularized **`LightGBM` Regressor** (`v1.0-lightgbm`) over **15 continuous features**. Results decompose into 5 explainable sub-score meters and are cached in PostgreSQL (`CandidateJobMatchCache`).
- **BYOK Google Gemini AI Career Toolkit:** Zero-paywall **Bring-Your-Own-Key** integration supporting `gemini-3.5-flash-lite` (default) with fallbacks (`gemini-3.8-flash`, `gemini-3.1-flash-lite`, `gemini-2.5-flash-lite`) for resume diagnosis, multi-version CV Studio improvements, career roadmaps, and an AI Interview Preparation Coach.
- **Dual-Engine PDF Resume Parsing:** Extracts candidate CV text using `pdfplumber` (primary) with a `pypdf` fallback and maps skills through a canonical technology normalizer (`React.js` → `React`, `drf` → `Django REST Framework`, `k8s` → `Kubernetes`).
- **Live Telegram Recruitment Bot (`@careerlens_jobs_bot`):** Webhook-powered mobile assistant supporting `/start`, `/help`, `/jobs`, `/remote`, `/internships` (`/intern`), `/search`, and `/job` with timing-safe secret token verification, HTML-escaped job cards, and deep links back to `careerlens-2k26.vercel.app`.
- **Production Security & Reliability:** Custom `ProductionSecurityMiddleware` (10 MB payload cap / HTTP 413, IP burst limit / HTTP 429), proxy-safe DRF rate throttles, PostgreSQL advisory-locked auto-migrations on WSGI boot (`startup_migrations.py`), multi-threaded Gunicorn (`gthread`, 2 workers × 4 threads), and `/api/health/` readiness probing.

---

## Core Modules

| Module | Source | Key Features | Technical Details |
| :--- | :--- | :--- | :--- |
| **Accounts & RBAC** | `backend/apps/accounts/` | Custom `User`, candidate & company profiles, skills, password reset emails, audit logs | 5 models, `SimpleJWT`, role escalation guards, `seed_demo_data` & `clear_demo_data` commands |
| **Jobs & Discovery** | `backend/apps/jobs/` | Vacancies, categories, global skill taxonomy, saved jobs, roadmaps, recommendations | 7 models, `CandidateJobMatchCache`, `CandidateRoadmap`, filters & search |
| **ATS & Applications** | `backend/apps/applications/` | Applications, status history, interviews, formal offers, notes, AI interview prep | 6 models, candidate ranking, transition tracking, `interview_prep_service.py` |
| **ML Matching Engine** | `backend/apps/ml_engine/` | Semantic embeddings, 15-feature extraction, LightGBM scoring, explainability | `all-MiniLM-L6-v2` singleton, `matching_model_v1.joblib` (~94 KB), `normalizer.py`, `explainer.py` |
| **Resumes & Gemini AI** | `backend/apps/resumes/` | Resume uploads, versioning, CV Studio diagnosis & improvements, usage quotas | 3 models, `pdfplumber` + `pypdf` extraction, BYOK Gemini multi-model fallback |
| **Messaging & Alerts** | `backend/apps/messaging/` | Direct candidate–recruiter chat and in-app notifications | 2 models, recipient tamper-prevention (read-state only), unread counts |
| **Telegram Bot** | `backend/apps/telegram_bot/` | Mobile job browsing, remote/internship commands, keyword search, deep links | `pyTelegramBotAPI` webhook (`/api/telegram/webhook/`), polling & webhook CLI commands |
| **Platform Core** | `backend/config/` | URL routing, health check, edge security, throttling, startup migrations | `ProductionSecurityMiddleware`, `ProxySafe*RateThrottle`, `pg_advisory_lock` boot migrations |
| **React 19 Web Client** | `frontend/src/` | Public landing, Auth flow, Candidate / Company / Admin portals, EN/KM i18n | React 19, Vite 8 manual vendor chunks, Tailwind CSS v4, `safeLazy` routes, Recharts |
| **Automated Tests** | `backend/`, `tests/e2e/`, `backend-api-test/` | Django unit/security tests, Playwright E2E workflows, standalone API test runner | `tests_security.py`, `tests_health.py`, role-based E2E specs (`admin`, `auth`, `candidate`, `company`) |

---

## Architecture

```mermaid
flowchart LR
    Browser["Web Browser\n(Candidate / Company / Admin)"]
    TGUser["Telegram User\n(@careerlens_jobs_bot)"]
    Uptime["UptimeRobot\n(10-min Keep-Alive Ping)"]

    Vercel["Vercel Edge CDN\n(React 19 + Vite 8 SPA)"]
    API["Render Web Service\n(Django 5.2 + Gunicorn gthread)"]

    Apps["7 Django Apps\n(accounts · jobs · applications · resumes\nml_engine · messaging · telegram_bot)"]
    ML["In-House ML Engine\n(all-MiniLM-L6-v2 + LightGBM v1.0)"]
    DB[("Neon PostgreSQL 16\n(23 Models · SSL)")]
    TGCloud["Telegram Bot API Cloud"]
    Gemini["Google Gemini API\n(BYOK Multi-Model)"]

    Browser -->|"HTTPS"| Vercel
    Vercel -->|"REST API / Bearer JWT"| API
    TGUser <-->|"Commands & Cards"| TGCloud
    TGCloud -->|"Webhook POST"| API
    Uptime -->|"GET /api/health/ or webhook"| API
    API --> Apps
    Apps --> ML
    Apps --> DB
    Apps <-->|"Optional CV / Roadmap / Prep"| Gemini
```

### Technical Stack

| Layer | Technology |
| :--- | :--- |
| **Backend & API** | Python 3.12, Django `5.2.17`, Django REST Framework `3.18.1`, SimpleJWT `5.5.1` |
| **ML & Document Parsing** | `lightgbm 4.7.0`, `sentence-transformers 6.3.0` (`all-MiniLM-L6-v2`), `scikit-learn 1.9.1`, `torch 2.15.0`, `transformers 5.23.0`, `numpy 2.5.5`, `scipy 1.18.1`, `joblib 1.6.0`, `pdfplumber 0.11.10`, `pypdf 7.1.1` |
| **AI Assistant (BYOK)** | Google Gemini REST API (`gemini-3.5-flash-lite` default, with fallbacks) |
| **Database** | PostgreSQL 16 (Neon Serverless, SSL), `psycopg 3.3.6`, `dj-database-url 2.3.0` |
| **Frontend** | React `19.2.8`, Vite `8.3.0`, Tailwind CSS `4.3.3`, React Router `7.18.4`, Axios `1.20.0`, `i18next 26.4.4`, Recharts `3.10.1`, `lucide-react`, `lottie-react`, `ogl` |
| **Messaging Bot** | `pyTelegramBotAPI 4.26.0` (webhook + polling mode) |
| **Serving & DevOps** | Gunicorn `23.0.0` (`gthread`), WhiteNoise `6.9.0`, Vercel, Render, UptimeRobot |
| **Testing** | Django `TestCase`, Playwright (`@playwright/test 1.65.1`), `backend-api-test/run_tests.py` |

---

## Repository Structure

```text
CareerLens/
├── backend/                          # Django 5.2 REST API & ML engine
│   ├── apps/
│   │   ├── accounts/                 # Auth, RBAC, profiles, audit logs & seed commands
│   │   ├── applications/             # ATS pipeline, interviews, offers, notes, AI prep
│   │   ├── jobs/                     # Jobs, categories, skills, saved jobs & roadmaps
│   │   ├── messaging/                # Direct messages & notifications
│   │   ├── ml_engine/                # MiniLM embedder, normalizer, features, LightGBM artifact & trainer
│   │   ├── resumes/                  # PDF parsing, CV versions & BYOK Gemini service
│   │   └── telegram_bot/             # Webhook endpoint, bot handlers & CLI commands
│   ├── config/                       # settings, urls, wsgi, startup_migrations, middleware, throttles, tests
│   ├── templates/                    # Admin & HTML email templates
│   ├── manage.py                     # Django CLI entry point
│   ├── Procfile                      # Render start command (migrate + Gunicorn gthread)
│   ├── requirements.txt              # Pinned Python dependencies
│   └── .env.example                  # Backend environment template
├── frontend/                         # React 19 + Vite 8 SPA
│   ├── public/                       # favicon.svg & icons.svg
│   ├── src/
│   │   ├── components/               # admin, candidate, company, common & landing components
│   │   ├── context/                  # Auth, Theme, Language & UI providers
│   │   ├── layouts/                  # Main, Candidate, Company & Admin layouts
│   │   ├── locales/                  # en.js & km.js translations
│   │   ├── pages/                    # landing, auth, candidate, company, admin & common/NotFound
│   │   ├── routes/                   # AppRoutes.jsx with safeLazy code splitting
│   │   └── services/                 # Axios API client & service modules
│   ├── vercel.json                   # Vercel SPA rewrites & security headers
│   ├── vite.config.js                # Rollup vendor chunking config
│   ├── package.json                  # Frontend dependencies & scripts
│   └── .env.example                  # Frontend environment template
├── data/                             # synthetic_matching_data.json & human_reviewed_benchmark.json
├── scripts/                          # dev.bat, build.sh, generate_training_data.py, experiment_embeddings.py
├── tests/e2e/                        # Playwright E2E specs (admin, auth, candidate, company, public, shared)
├── backend-api-test/                 # Standalone Python API test runner (run_tests.py)
├── docs/                             # Architecture, API, DB, ML, deployment, workflow & QA docs
├── Procfile                          # Root Gunicorn Procfile
├── vercel.json                       # Root Vercel headers & SPA rewrites
├── playwright.config.js              # Playwright configuration
└── README.md
```

---

## Live Deployments

| Component | Platform | URL / Handle |
| :--- | :--- | :--- |
| **Frontend Web App** | Vercel (Edge CDN) | [https://careerlens-2k26.vercel.app](https://careerlens-2k26.vercel.app) |
| **Backend REST API** | Render (Web Service) | https://careerlens-api-fh3x.onrender.com |
| **Telegram Bot** | Telegram Cloud | [@careerlens_jobs_bot](https://t.me/careerlens_jobs_bot) |
| **Database** | Neon Serverless | Hosted PostgreSQL 16 (`sslmode=require`) |

---

## Getting Started

### Prerequisites

Before running CareerLens locally, make sure you have installed:

1. **Git**: [Download Git](https://git-scm.com/)
2. **Python** (`3.10`–`3.12+`, with `pip` and `venv`): [Download Python](https://www.python.org/downloads/)
3. **Node.js** (`18+` or `20+`) & **npm**: [Download Node.js](https://nodejs.org/)
4. **PostgreSQL** (`14+`): [Download PostgreSQL](https://www.postgresql.org/download/) or use [Neon Serverless](https://neon.tech/)
5. *(Optional)* A **Telegram Bot Token** from `@BotFather` for local bot polling, and a free **Google Gemini API Key** for BYOK AI features

### Terminal Navigation Guide (Backend vs. Frontend)

> [!IMPORTANT]
> CareerLens consists of **two independent applications** that communicate over HTTP and must run at the same time. Open **two separate terminal windows** side-by-side:
>
> | Task / Command | Directory | Terminal | Example Commands |
> | :--- | :--- | :--- | :--- |
> | **Python / Django / Database** | `cd backend` | **Terminal 1** (Backend) | `python manage.py migrate`<br>`python manage.py seed_demo_data`<br>`python manage.py runserver` |
> | **Node / React / Vite UI** | `cd frontend` | **Terminal 2** (Frontend) | `npm install`<br>`npm run dev` |

---

### Step 1: Clone the Repository

```bash
git clone https://github.com/Laykimhoung/careerlens.git
cd CareerLens
```

### Step 2: Database Setup (PostgreSQL)

Ensure your PostgreSQL service is running and create a dedicated database:

```sql
CREATE DATABASE careerlens_db;
```

*(If you use Neon Serverless PostgreSQL, skip this step and use your `DATABASE_URL` connection string in `backend/.env`.)*

### Step 3: Backend Setup (Terminal 1 — `cd backend`)

1. **Navigate to the backend directory:**
   ```bash
   cd backend
   ```

2. **Create and activate a virtual environment:**
   - **Windows (PowerShell):**
     ```powershell
     python -m venv .venv
     .venv\Scripts\activate
     ```
   - **macOS / Linux:**
     ```bash
     python3 -m venv .venv
     source .venv/bin/activate
     ```

3. **Install Python dependencies:**
   ```bash
   pip install --upgrade pip
   pip install -r requirements.txt
   ```

4. **Configure environment variables:**
   Copy the example file:
   - **Windows (PowerShell):** `Copy-Item .env.example .env`
   - **macOS / Linux:** `cp .env.example .env`

   Edit `backend/.env` with your secret key and PostgreSQL credentials:
   ```env
   SECRET_KEY=your-secure-random-secret-key
   DEBUG=True
   ALLOWED_HOSTS=localhost,127.0.0.1

   DB_NAME=careerlens_db
   DB_USER=postgres
   DB_PASSWORD=your_postgres_password
   DB_HOST=127.0.0.1
   DB_PORT=5432

   # Optional: Telegram bot token (for local bot polling)
   # TELEGRAM_BOT_TOKEN=your_bot_token_from_botfather
   ```

5. **Apply database migrations:**
   ```bash
   python manage.py migrate
   ```

6. **Seed realistic demo data:**
   Populate the database with 24 IT jobs across 9 companies, 5 candidates, 1 admin, applications, interviews, offers, and messages:
   ```bash
   python manage.py seed_demo_data
   ```

7. **Start the Django development server:**
   ```bash
   python manage.py runserver
   ```
   The backend API is now running at **`http://127.0.0.1:8000/`**.

### Step 4: Frontend Setup (Terminal 2 — `cd frontend`)

1. **Open a new terminal window and navigate to `frontend/`:**
   ```bash
   cd frontend
   ```

2. **Install Node dependencies:**
   ```bash
   npm install
   ```

3. **Configure frontend environment:**
   Copy the example file:
   - **Windows (PowerShell):** `Copy-Item .env.example .env`
   - **macOS / Linux:** `cp .env.example .env`

   Verify `frontend/.env` contains:
   ```env
   VITE_API_URL=http://127.0.0.1:8000/api
   ```

4. **Start the Vite development server:**
   ```bash
   npm run dev
   ```
   The frontend is now running at **`http://localhost:5173/`**.

> [!TIP]
> **Windows shortcut:** Once `backend/.venv` and both `.env` files are configured, launch both servers together with `scripts\dev.bat` (or `scripts\dev.bat --bot` to also start Telegram polling).

---

## Demo Accounts & Ready-to-Test Dataset

When you run `python manage.py seed_demo_data`, the platform seeds predefined demo accounts:

- **Universal Demo Password:** `CareerLens2026!Demo`

### 1. Candidate Accounts

| Username | Candidate Name | Education / Major | Pre-loaded Features |
| :--- | :--- | :--- | :--- |
| `demo_cand_sreymom` | **Sreymom Meas** | RUPP — Computer Science | Scheduled interview & accepted job offer from Mekong Digital Labs |
| `demo_cand_vireak` | **Vireak Chan** | CADT — Software Engineering | Scheduled interview with Wing Bank |
| `demo_cand_dara` | **Dara Sok** | ITC — Data Science & AI | Active offer ($1,400 USD) from Angkor AI Technologies |
| `demo_cand_bopha` | **Bopha Keo** | Paragon — Cybersecurity | Interview scheduled with Cellcard; 1 under review |
| `demo_cand_piseth` | **Piseth Lim** | NUM — Information Technology | Active applications for IT Intern and Software Tester |

### 2. Company Recruiter Accounts

| Username | Company | Category | Roles Posted |
| :--- | :--- | :--- | :--- |
| `demo_comp_mekong` | **Mekong Digital Labs** | Tech Studio | Frontend Dev, Full-Stack Dev, Junior Web Dev, UI/UX Designer |
| `demo_comp_smart` | **Smart Axiata** | Telecom | Network Engineer, System Administrator |
| `demo_comp_cellcard` | **Cellcard** | Telecom | Cybersecurity Analyst, IT Support Engineer |
| `demo_comp_aba` | **ABA Bank** | FinTech | Mobile App Developer, Security Engineer |
| `demo_comp_wing` | **Wing Bank** | FinTech | Backend Developer, DevOps Engineer |
| `demo_comp_1byte` | **1Byte** | Cloud Provider | Cloud Engineer, Database Administrator |
| `demo_comp_khmercloud` | **KhmerCloud Solutions** | Cloud Firm | Software Engineer, QA Engineer, Software Tester |
| `demo_comp_angkor` | **Angkor AI Technologies** | AI Lab | Data Analyst, Data Engineer, ML Engineer, AI Engineer |
| `demo_comp_ppcyber` | **Phnom Penh CyberSec** | Cyber Security | BI Analyst, Technical Support Specialist, IT Intern |

### 3. Administrator Account

| Username | Role | Permissions | Default Password |
| :--- | :--- | :--- | :--- |
| `demo_admin` | `ADMIN` (`is_staff=True`) | Superuser/Staff access for Django Admin and audit verification | `CareerLens2026!Demo` |

---

## Telegram Bot Quick Start

The CareerLens Telegram Bot (`@careerlens_jobs_bot`) allows mobile users to search and discover IT jobs instantly.

1. Open Telegram and search for **`@careerlens_jobs_bot`** or visit: [t.me/careerlens_jobs_bot](https://t.me/careerlens_jobs_bot)
2. Press **Start** or send `/start` to view the welcome guide and persistent keyboard.
3. Available commands:
   - `/jobs` — Browse latest 5 published IT vacancies.
   - `/search <keyword>` — Search jobs by title, skill, or tech stack (e.g., `/search Python` or `/search React`).
   - `/help` — View available commands and tips.
4. Tap **Apply on CareerLens 🌐** on any job card to jump directly to the job application on the web app!

---

## Django Management Commands

All commands below must be executed from the **`backend/`** directory:

```bash
# Seed complete 24-job demo dataset (safe and idempotent)
python manage.py seed_demo_data

# Inspect tracked demo records without modifying data
python manage.py clear_demo_data --dry-run

# Safely delete demo records in reverse dependency order
python manage.py clear_demo_data --no-input

# Reset demo data to pristine initial state in one line
python manage.py clear_demo_data --no-input && python manage.py seed_demo_data

# Run Telegram bot in long-polling mode (for local testing without webhook)
python manage.py run_telegram_bot
```

---

## Running Automated Tests

Run the full Django test suite covering accounts, authentication, jobs, applications, messaging, and the Telegram bot:

```bash
cd backend
python manage.py test apps
```

Frontend build, lint, and Playwright E2E tests:

```bash
# Frontend (run inside frontend/)
npm run build
npm run lint

# Playwright E2E tests (run from repo root with app running)
npx playwright test
```

---

## Roles & Workflows

| Role / Surface | Key Workflows & Commands | Access & Outcome |
| :--- | :--- | :--- |
| **Candidate** | Profile & skills, browse/save jobs, **Best-Fit Jobs** (ML-ranked), apply, **CV Studio & Versions**, **Career Roadmap**, **Interview Prep**, direct messaging | Role-gated `/candidate/*`; track applications from `APPLIED` to `OFFERED` |
| **Company** | Manage profile, post/edit jobs (`min_experience_years`, skills), review applicants, **Candidate Ranking**, internal notes, schedule interviews, issue offers | Role-gated `/company/*`; advance candidates through ATS pipeline stages |
| **Admin** | Platform KPIs & reports, user/candidate/company directory, verification queue, categories & skills, notifications, settings, immutable audit logs | Role-gated `/admin/*` + Django Admin (`/admin/`); platform governance |
| **Telegram Bot** | `/start`, `/help`, `/jobs`, `/remote`, `/internships` (`/intern`), `/search <keyword>`, `/job <id>` | Public mobile discovery with deep links straight to web job details |

---

## Documentation

In-depth engineering docs live in [`docs/`](docs/):

| Document | Description |
| :--- | :--- |
| [`PROJECT_OVERVIEW.md`](docs/PROJECT_OVERVIEW.md) | System scope, personas, features, and stack overview |
| [`MATCHING_ML_ARCHITECTURE.md`](docs/MATCHING_ML_ARCHITECTURE.md) | ML pipeline, feature engineering, and scoring architecture |
| [`MODEL_EVALUATION_REPORT.md`](docs/MODEL_EVALUATION_REPORT.md) | Detailed ML model evaluation report |
| [`EMBEDDING_EXPERIMENTS.md`](docs/EMBEDDING_EXPERIMENTS.md) | Embedding comparison experiments |
| [`API.md`](docs/API.md) | REST endpoints and Telegram webhook contract |
| [`DATABASE.md`](docs/DATABASE.md) | Database schema, ERD, and cascade policies |
| [`DOMAIN_MODEL.md`](docs/DOMAIN_MODEL.md) | Domain entities and business rules |
| [`FRONTEND_ARCHITECTURE.md`](docs/FRONTEND_ARCHITECTURE.md) | Routing, code splitting, and component structure |
| [`THEME_AND_I18N.md`](docs/THEME_AND_I18N.md) | Dark/light theme and EN/KM localization |
| [`DEPLOYMENT.md`](docs/DEPLOYMENT.md) | Vercel, Render, Neon, and UptimeRobot setup |
| [`TEAM_WORKFLOW.md`](docs/TEAM_WORKFLOW.md) | Branching, ownership, and team workflow |
| [`docs/qa/`](docs/qa/) | QA reports and verification notes |

---

## Developers

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                    Lay Kimhoung (Team Leader)                           │
│  Backend REST API • PostgreSQL Database • Telegram Bot • DevOps/Deploy  │
│         ML Matching Engine • Supporting Frontend Architecture           │
└───────────────────┬─────────────────────────────────┬───────────────────┘
                    │                                 │
                    ▼                                 ▼
       ┌─────────────────────────┐       ┌─────────────────────────┐
       │        Eiv Youe         │       │        Sokun En         │
       │   Frontend Engineer     │       │   Frontend Engineer     │
       │  All Dashboards & ATS   │       │ Landing Page & Auth Flow│
       │(Candidate/Company/Admin)│       │  (Home, Login, Register)│
       └────────────┬────────────┘       └────────────┬────────────┘
                    │                                 │
                    └────────────────┬────────────────┘
                                     ▼
                       ┌─────────────────────────┐
                       │    Chhoung Chandana     │
                       │     Project Tester      │
                       └─────────────────────────┘
```

## Academic Context

Developed as a university **Python Programming II** project demonstrating full-stack web architecture, REST API design, applied machine learning, chatbot integration, and cloud deployment. Real company names in the seeded demo dataset (Smart Axiata, Cellcard, ABA Bank, Wing Bank, 1Byte) are used solely for educational demonstration; all associated job listings are simulated academic data.

---

<div align="center">

**CareerLens** — Python Programming II Assignment · **Angkor University**  
Built by **Lay Kimhoung**, **Eiv Youe**, **Sokun En** & **Chhoung Chandana**

</div>
