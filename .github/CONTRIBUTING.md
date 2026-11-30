# Municipal AI - Contributing Guide

Welcome! This guide explains how to contribute to the Municipal AI project.

---

## 🏗️ Project Overview

Municipal AI is a Django-based municipal management platform with:
- **4-Layer Test Suite**: Django tests → API smoke → Playwright UI → Knowledge-base gap check
- **Real-time features**: WebSocket chat, live notifications
- **Multi-tenant architecture**: Accounts, businesses, civic services, events, marketplace
- **AI integration**: Groq-powered chatbot, knowledge-base management

---

## 🛠️ Development Setup

```bash
# 1. Create virtual environment
python -m venv venv
source venv/bin/activate

# 2. Install Python dependencies
pip install -r requirements.txt

# 3. Install Node.js dependencies (for Playwright)
npm install
npx playwright install --with-deps chromium

# 4. Set up environment
cp .env.example .env
# Edit .env with your configuration

# 5. Run migrations
python manage.py migrate

# 6. Start development server
python manage.py runserver
```

---

## 🧪 Running Tests

### Full QA Pass (All 4 Layers)
```bash
./run_tests.sh
```

### Individual Layers
```bash
# Layer 1: Django tests
python manage.py test

# Layer 2: API smoke tests
MUNICIPAL_AI_BASE_URL=http://localhost:8000 python -m pytest tests/api/ -v

# Layer 3: Playwright UI flows
MUNICIPAL_AI_BASE_URL=http://localhost:8000 npx playwright test

# Layer 4: Knowledge-base gap check
MUNICIPAL_AI_BASE_URL=http://localhost:8000 python scripts/kb_gap_check.py
```

---

## 🛡️ Code Review

All pull requests require review from `@khyaaanja` before merging.

**CODEOWNERS** requires approval for:
- Django settings & security configuration
- Authentication & payment modules
- Database migrations
- Infrastructure (Docker, gunicorn, deploy scripts)
- CI/CD workflows & Dependabot config

---

## 🔄 Automated Dependency Updates

**Dependabot** (`.github/dependabot.yml`) automatically creates PRs for:
- **pip packages**: Weekly updates, grouped by category (Django/core, security, testing)
- **GitHub Actions**: Weekly action version updates
- **npm packages**: Weekly updates (Playwright, testing tools)

---

## ✅ CI/CD Pipeline

**GitHub Actions** (`.github/workflows/ci.yml`) runs on every push/PR:

| Job | Purpose |
|-----|---------|
| `django-tests` | Layer 1: Django unit/integration tests with PostgreSQL + Redis |
| `api-smoke-tests` | Layer 2: API endpoint validation against running server |
| `playwright-tests` | Layer 3: Full browser UI flow testing with Chromium |
| `kb-gap-check` | Layer 4: AI knowledge-base completeness verification |

All jobs run in parallel with shared PostgreSQL/Redis services.

---

## 📝 How to Contribute

1. **Fork** the repository and create a branch from `main`/`master`
2. **Make your changes** following the project's code style
3. **Run local tests**: At minimum `python manage.py test`
4. **Open a Pull Request** — it will trigger the full 4-layer CI pipeline
5. **Address review feedback** — code owners will be requested for relevant files
6. **Merge** once all 4 CI layers pass and approvals are granted

---

## 🔍 Need Help?

- Check the [GitHub Actions](https://github.com/khyaaanja/municipal_ai/actions) tab for CI status
- Review [Dependabot alerts](https://github.com/khyaaanja/municipal_ai/security/dependabot) for dependency updates
- See [CODEOWNERS](https://github.com/khyaaanja/municipal_ai/blob/main/.github/CODEOWNERS) for review requirements
- Full test report: `log/test_report.md` after running `./run_tests.sh`

---

*Repository: [github.com/khyaaanja/municipal_ai](https://github.com/khyaaanja/municipal_ai)*