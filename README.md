# Municipal AI

Django-based municipal management platform with real-time features, AI integration, and a 4-layer test suite.

---

[![GitHub CI](https://github.com/khyaaanja/municipal_ai/workflows/CI/badge.svg?branch=master)](https://github.com/khyaaanja/municipal_ai/actions?query=workflow%3ACI+branch%3Amaster)
[![Dependabot](https://github.com/khyaaanja/municipal_ai/workflows/Dependabot/badge.svg?branch=master)](https://github.com/khyaaanja/municipal_ai/security/dependabot)
[![CODEOWNERS](https://img.shields.io/badge/CODEOWNERS-%40khyaaanja-blue)](https://github.com/khyaaanja/municipal_ai/blob/main/.github/CODEOWNERS)
[![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-6.0-green?logo=django&logoColor=white)](https://www.djangoproject.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 📋 Project Health

| Metric | Status |
|--------|--------|
| **CI/CD** | ⚡ 4-layer pipeline: Django → API → Playwright → KB Gap Check |
| **Dependabot** | 🤖 Weekly updates (pip grouped, GitHub Actions, npm) |
| **Code Owners** | 🛡️ `@khyaaanja` reviews critical config, auth, payments, migrations |
| **Test Coverage** | 📊 4-layer QA: Unit, API, UI, AI knowledge-base |

---

## 🏗️ Architecture

```
municipal_ai/
├── accounts/           # User management, authentication
├── adminpanel/         # Admin dashboard
├── businesses/         # Business directory & licensing
├── chatbot/            # Groq-powered AI assistant
├── civic/              # Civic services & permits
├── complaints/         # Complaint management
├── core/               # Shared utilities, auth, payments
├── dashboard/          # User dashboards
├── events/             # Event management
├── favorites/          # User favorites/bookmarks
├── itinerary/          # Travel planning
├── marketplace/        # Local marketplace
├── mayor/              # Mayor's office tools
├── municipal_ai/       # Project settings, Celery config
├── news/               # News & announcements
├── reviews/            # Reviews & ratings
├── services/           # Municipal services
├── tourism/            # Tourism module
├── scripts/            # KB gap check, deployment
└── tests/              # API smoke tests
```

---

## 🚀 Quick Start

```bash
# 1. Clone and enter
git clone https://github.com/khyaaanja/municipal_ai.git
cd municipal_ai

# 2. Python environment
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# 3. Node.js (for Playwright)
npm install
npx playwright install --with-deps chromium

# 4. Configuration
cp .env.example .env
# Edit .env with your settings

# 5. Database & server
python manage.py migrate
python manage.py runserver
```

Visit `http://localhost:8000`

---

## 🧪 Testing - 4 Layer QA Suite

```bash
# Full QA pass (all 4 layers)
./run_tests.sh

# Individual layers
python manage.py test                    # Layer 1: Django tests
MUNICIPAL_AI_BASE_URL=http://localhost:8000 python -m pytest tests/api/ -v  # Layer 2: API
MUNICIPAL_AI_BASE_URL=http://localhost:8000 npx playwright test              # Layer 3: UI
MUNICIPAL_AI_BASE_URL=http://localhost:8000 python scripts/kb_gap_check.py   # Layer 4: KB
```

**Layer Details:**
| Layer | Tool | What it Tests |
|-------|------|---------------|
| 1 | Django Test | Models, views, forms, permissions |
| 2 | pytest + httpx | REST API endpoints, auth flows |
| 3 | Playwright | Full user journeys in Chromium |
| 4 | Custom script | AI knowledge-base completeness |

---

## 📝 Contributing

See [.github/CONTRIBUTING.md](.github/CONTRIBUTING.md) for:
- Development setup details
- Code review requirements
- CI/CD pipeline explanation
- Contribution workflow

---

## 🛠️ Key Technologies

| Category | Stack |
|----------|-------|
| **Backend** | Django 6.0, Python 3.12 |
| **Database** | PostgreSQL (production), SQLite (dev) |
| **Async/Queue** | Celery 5.6 + Redis + django-celery-beat |
| **Real-time** | Django Channels, WebSockets |
| **AI/ML** | Groq API, custom KB management |
| **Testing** | pytest, Playwright, custom 4-layer suite |
| **Deploy** | Gunicorn, Docker-ready |
| **Monitoring** | Sentry SDK |

---

## 🔍 Need Help?

- [GitHub Actions](https://github.com/khyaaanja/municipal_ai/actions) — CI status & logs
- [Dependabot](https://github.com/khyaaanja/municipal_ai/security/dependabot) — Dependency updates
- [CODEOWNERS](https://github.com/khyaaanja/municipal_ai/blob/main/.github/CODEOWNERS) — Review requirements
- Test reports: `log/test_report.md` after `./run_tests.sh`

---

*Repository: [github.com/khyaaanja/municipal_ai](https://github.com/khyaaanja/municipal_ai)*