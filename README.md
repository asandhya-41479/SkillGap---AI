# SkillGap AI

**An AI-powered skill gap analysis and career readiness platform.**

SkillGap AI compares your skills with the requirements of a real job description and tells you exactly what is missing. It then turns the gap into a week-by-week learning roadmap, measures your career readiness as a score out of 100 using evidence from your GitHub repositories, and gives you a career action plan with interview preparation.

🌐 **Live site:** https://skill-gap-ai-umber.vercel.app
📘 **API docs (Swagger):** https://skillgap-ai-api-jsr6.onrender.com/docs

> The backend runs on Render's free plan, so the first request after a while can take up to a minute while the server wakes up.

---

## Screenshots

| Dashboard | Skill Gap Analysis |
|---|---|
| ![Dashboard](docs/screenshots/dashboard.png) | ![Skill Gap Analysis](docs/screenshots/skill-gap.png) |
| **Learning Roadmap** | **Progress & Readiness** |
| ![Learning Roadmap](docs/screenshots/roadmap.png) | ![Progress & Readiness](docs/screenshots/readiness.png) |

---

## Features (7 modules)

| # | Module | What it does |
|---|---|---|
| 1 | **Authentication & Account Security** | Sign-up and login with JWT, bcrypt password hashing, "Remember me", forgot/reset password by email, and a login lock after 5 failed attempts in 15 minutes. |
| 2 | **Skill Profile** | Add, edit and remove skills with a category and level. Connect GitHub (OAuth, read-only) to detect skills from repository languages and topics. |
| 3 | **Job Intelligence** | Paste a job description for your target role. Google Gemini extracts the requirements with category and importance, and the output is validated before it is saved. |
| 4 | **Skill Gap Analysis** | Each requirement is compared with your skills using sentence embeddings (all-MiniLM-L6-v2) and fixed rules, and classified as **strong**, **partial**, **transferable** or **gap**, with a weighted alignment score and a short explanation for every requirement. |
| 5 | **Learning Roadmap** | A week-by-week plan based on your hours per week, in prerequisite order, with topics, practical tasks and a project task. Mark progress as you learn. |
| 6 | **Career Readiness** | A readiness score out of 100 from five weighted parts, with skills verified by GitHub evidence, score history and comparison. |
| 7 | **Career Intelligence** | Career status for the target role, a prioritized action plan, interview preparation based on your gaps and your own project, and an opportunity matcher that scores a job posting without AI. |

---

## Tech stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, Vite, Tailwind CSS 4, React Router, Axios |
| Backend | FastAPI (Python), Uvicorn, SQLAlchemy 2, Pydantic 2 |
| AI | Google Gemini API (gemini-3.6-flash with two fallback models) |
| Semantic matching | fastembed (all-MiniLM-L6-v2), NumPy |
| Database | PostgreSQL (Neon) |
| Auth | JWT (python-jose), passlib + bcrypt, GitHub OAuth 2.0 |
| Email | Brevo |
| Testing | pytest (705 tests) |
| Deployment | Vercel (frontend), Render (backend), Neon (database) |

---

## Project structure

```
skillgap ai/
├── backend/
│   ├── app/
│   │   ├── api/routes/     # API endpoints (11 routers)
│   │   ├── core/           # settings, security, config for each module
│   │   ├── db/             # database connection
│   │   ├── models/         # database tables
│   │   ├── schemas/        # request and response shapes
│   │   ├── services/       # business logic (career/, roadmap/ ...)
│   │   └── main.py         # FastAPI app
│   ├── tests/              # pytest tests
│   └── requirements.txt
└── frontend/
    ├── src/
    │   ├── api/            # API client (Axios)
    │   ├── components/     # UI components
    │   ├── context/        # login state
    │   ├── pages/          # app pages
    │   └── App.jsx         # routes
    └── package.json
```

---

## Run it locally

**You need:** Python 3.12+, Node.js 20+, a PostgreSQL database, and a Google Gemini API key.
For GitHub connection you also need a GitHub OAuth App; for password-reset email, a Brevo account.

### 1. Backend

```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
copy .env.example .env      # macOS/Linux: cp .env.example .env
```

Fill in `backend/.env`: `DATABASE_URL`, `SECRET_KEY`, `GEMINI_API_KEY`, and the GitHub and Brevo values if you use those features. Then start the server:

```bash
uvicorn app.main:app --reload
```

The tables are created automatically on startup. API docs: http://localhost:8000/docs

### 2. Frontend

```bash
cd frontend
npm install
copy .env.example .env      # sets VITE_API_URL=http://localhost:8000
npm run dev
```

Open http://localhost:5173

### 3. Tests

```bash
cd backend
pytest
```

The tests use an in-memory SQLite database, so they do not touch your real data.

> Never commit `.env` files. They hold your database password and API keys.

---

## Authors

**Sukanya B** and **Sandhya A** – BCA Final Year Project
Guide: **Dr. Yogananda Reddy**
