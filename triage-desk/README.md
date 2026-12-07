# Triage Desk

An AI customer-support triage app. A support agent pastes in a customer message, and the app:

- sorts it into **billing**, **shipping**, **technical** or **general**
- rates its **urgency** (low / medium / high)
- drafts a **suggested reply**
- keeps a **history** of every message it has analysed

Built as a pair during Week 2 of the internship: **Oluwatosin Ajayi (Role A: front end)** and **Kenzy (Role B: back end, FastAPI + SQLite + Hugging Face LLM)**.

## How we worked

Before writing any code, we agreed an [API contract](API_CONTRACT.md) covering endpoints, field names, validation rules, status codes and a single error format. Each of us then built our half separately against the contract, and we connected the two once both were ready.

| Endpoint | Purpose |
|---|---|
| `POST /api/analyze` | Analyse a message → category, urgency, reply |
| `GET /api/history` | All analysed messages, newest first |

<!-- TODO: add the front-end source code (e.g. a frontend/ folder), a screenshot or GIF of the app, and setup steps. -->
