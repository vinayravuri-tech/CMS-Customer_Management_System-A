> [!NOTE]
> This is the **earlier version** of the project, kept for its Docker / Gunicorn packaging.
> The maintained version, with search, workload balancing and the real-time notification system, is
> **[CMS-Intelligent_Complaint_Management_Service-](https://github.com/vinayravuri-tech/CMS-Intelligent_Complaint_Management_Service-)**.

<div align="center">

# IntelliSupport: Complaint Management System (v1)

**A Flask complaint portal with a Gemini-powered assistant that classifies, answers or escalates customer issues, packaged to run under Gunicorn in Docker.**

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-2.3-000000?logo=flask&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-2.0%20Flash-8E75B2?logo=googlegemini&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3-F7931E?logo=scikitlearn&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-3-003B57?logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Gunicorn](https://img.shields.io/badge/Gunicorn-21.2-499848?logo=gunicorn&logoColor=white)

</div>

---

## Overview

Customers chat with an AI assistant about a problem. Each message is categorised by a TF-IDF + Naive Bayes classifier, scored for sentiment and urgency with keyword rules, and then answered from a canned resolution, escalated, or sent to Google Gemini with recent conversation context. Unresolved issues become tickets that are auto-assigned to a specialist agent; admins manage them from a dashboard.

The assistant module (`gemini_chat.py`) is identical to the maintained version. What this repo adds is deployment packaging: a Dockerfile, docker-compose with a health check and a persistent data volume, a Gunicorn config and a deploy script.

## Features

- Gemini assistant with category classification, keyword sentiment/urgency scoring, per-session memory, canned quick fixes and escalation rules
- AI-generated ticket summaries and category/workload-based auto-assignment to five seeded agents
- Customer dashboard and ticket timeline with agent responses
- Admin dashboard (Chart.js), agent pages, manual and bulk auto-assignment, ticket status updates
- Analytics API and ticket export as JSON or CSV
- Basic in-app notifications (list, unread count, mark read, delete)
- `/health` endpoint used by the Docker health check

Not in this version (added in the maintained repo): ticket search, workload balancing, agent-count sync, notification polling/seen tracking and stats.

## Architecture

```mermaid
flowchart LR
    B[Browser] --> G[Gunicorn<br/>4 sync workers]
    G --> F[Flask app<br/>app.py]
    F --> AI[gemini_chat.py<br/>classifier + rules]
    AI --> GM[Google Gemini API]
    F --> AG[agent_manager.py<br/>routing]
    F --> N[notifications.py]
    F --> DB[(SQLite)]
    N --> DB
    AG --> DB
    subgraph Docker container
        G
        F
        AI
        AG
        N
    end
```

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Python 3.11, Flask, Gunicorn |
| LLM | Google Gemini via `google-generativeai` |
| Classical ML | scikit-learn (TfidfVectorizer, MultinomialNB) |
| Storage | SQLite |
| Frontend | Jinja2, vanilla JS, CSS, Chart.js |
| Packaging | Dockerfile, docker-compose, `render.yaml` |

## Getting started

You need a [Gemini API key](https://aistudio.google.com/app/apikey).

```bash
git clone https://github.com/vinayravuri-tech/CMS-Customer_Management_System-A.git
cd CMS-Customer_Management_System-A
cp .env.example .env        # set GEMINI_API_KEY and SECRET_KEY
```

**Docker (recommended)**

```bash
docker compose up --build   # http://localhost:5000
# or: ./deploy.sh           # builds, starts detached, then checks /health
```

**Local Python**

```bash
python -m venv venv
source venv/bin/activate    # Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py               # Flask dev server on :5000 (debug mode)
# production-style:
gunicorn -c gunicorn.conf.py app:app
```

The database, tables, sample agents and seeded admin accounts are created on first start (see `database.py`). Change the seeded credentials before exposing the app.

## Configuration

See [.env.example](.env.example).

| Variable | Required | Purpose |
|---|---|---|
| `GEMINI_API_KEY` | yes | Google Gemini API key |
| `SECRET_KEY` | yes | Flask session signing key |
| `PORT` | no | Bind port for `gunicorn.conf.py` / `start.sh`, default `5000` |
| `WEB_CONCURRENCY` | no | Gunicorn worker count in `gunicorn.conf.py`, default `4` |
| `DATABASE_URL` | no | Passed by docker-compose and `render.yaml`, not read by the code yet |

## API

See [API_DOCUMENTATION.md](API_DOCUMENTATION.md). Main routes:

| Area | Endpoints |
|---|---|
| Auth & pages | `/register`, `/login`, `/logout`, `/profile`, `/dashboard`, `/chat`, `/ticket/<id>` |
| Assistant | `POST /ask`, `POST /create_ticket` |
| Admin | `/admin`, `/admin/agents`, `/admin/agent/<id>`, `POST /admin/assign_ticket`, `POST /admin/agent_response`, `POST /admin/update_ticket` |
| Data APIs | `/api/stats`, `/api/unassigned_tickets`, `/api/export`, `/api/analytics/detailed`, `/api/agents/workload`, `POST /api/tickets/reassign`, `POST /api/tickets/auto-assign` |
| Notifications | `GET /api/notifications`, `GET /api/notifications/unread-count`, `PUT /api/notifications/<id>/read`, `PUT /api/notifications/mark-all-read`, `DELETE /api/notifications/<id>` |
| Ops | `GET /health` |

## Project structure

```
.
├── app.py               # Flask routes
├── gemini_chat.py       # AI assistant (classifier, sentiment, rules, Gemini)
├── database.py          # SQLite schema, seeding, queries
├── agent_manager.py     # Agent definitions and assignment
├── notifications.py     # Basic notifications
├── db_viewer.py, check_db.py
├── templates/, static/  # UI
├── Dockerfile, docker-compose.yml, .dockerignore
├── gunicorn.conf.py, start.sh, deploy.sh
├── render.yaml
├── test_complaint.py, test_ticket_endpoint.py   # manual smoke scripts
└── requirements.txt
```

## Roadmap / limitations

- Superseded by the [maintained version](https://github.com/vinayravuri-tech/CMS-Intelligent_Complaint_Management_Service-); fixes land there first.
- The app always opens `./complaints.db`, so the docker-compose volume at `/app/data` and `DATABASE_URL` are not actually used for storage yet.
- The compose health check calls `curl`, which is not installed in the `python:3.11-slim` image.
- Passwords use unsalted SHA-256, admin accounts are seeded with hard-coded passwords, and `python app.py` runs Flask in debug mode.
- Classifier is trained on a small built-in seed set; sentiment is keyword-based.
- Several packages in `requirements.txt` are not used (Flask-Limiter, Flask-CORS, Flask-Mail, PyJWT, bcrypt, NLTK).
