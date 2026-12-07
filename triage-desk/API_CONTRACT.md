# Triage Desk: API Contract

*Front end (Role A) • Back end (Role B)*

Written by Kenzy and Oluwatosin, 20/08/2026.

This document defines the exact shape of every request and response between the Triage Desk front end and back end. Both roles build against this contract independently and integrate once both sides are ready. Any change to a field name, type or status code must be agreed by both roles and updated here.

## 1. Endpoints

| Endpoint | Description |
|---|---|
| `POST /api/analyze` | Analyse a new customer message and return category, urgency and a suggested reply. |
| `GET /api/history` | Return all previously analysed messages, newest first. |

## 2. Request: `POST /api/analyze`

```json
{
  "message": "The customer says their order never arrived and they want a refund."
}
```

Field rules:

- `message` is a required string.
- Maximum length: 2000 characters.
- The front end validates this locally before sending; the back end validates it again.

## 3. Success response (200)

`POST /api/analyze` returns:

```json
{
  "id": 1,
  "message": "The customer says their order never arrived and they want a refund.",
  "category": "shipping",
  "urgency": "high",
  "reply": "I'm sorry to hear your order hasn't arrived...",
  "createdAt": "2026-08-18T10:30:00Z"
}
```

`GET /api/history` returns an array of the same shape, newest first:

```json
[
  { "id": 2, "message": "...", "category": "...", "urgency": "...", "reply": "...", "createdAt": "..." },
  { "id": 1, "message": "...", "category": "...", "urgency": "...", "reply": "...", "createdAt": "..." }
]
```

| Field | Type | Description |
|---|---|---|
| `id` | number | Unique identifier for this analysis. Used as the React list key. |
| `message` | string | The original message that was analysed, echoed back. |
| `category` | string | One of `"billing"`, `"shipping"`, `"technical"`, `"general"`. |
| `urgency` | string | One of `"low"`, `"medium"`, `"high"`. |
| `reply` | string | A suggested reply the agent can send to the customer. |
| `createdAt` | string | ISO 8601 timestamp of when the analysis was created. |

## 4. Status codes

| Code | Meaning | When it happens |
|---|---|---|
| 200 | OK | Request succeeded; body contains the result or list. |
| 400 | Bad Request | The front end sent invalid input (e.g. empty or oversized message). |
| 500 | Server Error | The back end failed internally (e.g. AI service or database error). |

## 5. Failure responses

Every error, whatever its status code, uses the same shape:

```json
{ "error": "A short, human-readable message." }
```

| Code | Cause | Error message |
|---|---|---|
| 400 | Missing or empty `message` | "Message is required." |
| 400 | `message` over 2000 characters | "Message is too long." |
| 500 | AI service fails or times out | "Something went wrong analyzing this message. Please try again." |
| 500 | Database unreachable | "Something went wrong. Please try again." |

## 6. Conventions

- All field names use camelCase (e.g. `createdAt`, not `created_at`).
- All request and response bodies are JSON with the header `Content-Type: application/json`.
- History is always returned newest first.
- Any change to this contract is agreed by both roles before either side implements it.
