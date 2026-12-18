# System Overview: ConnectX

> Signal-first real-time communication fabric: private and group channels, live presence, delivery receipts, file sharing and context-aware AI copilots.

## Architecture
```mermaid
flowchart LR
  U["User (browser)"] --> FE["connectx-frontend<br/>React SPA + Socket.IO Client"]
  FE -->|"HTTPS /api/v1 (JWT)"| BE["connectx-backend<br/>NestJS API + Socket.IO Gateway"]
  FE <-->|"WSS /ws (Socket.IO)"| BE
  BE --> PG[("PostgreSQL")]
  BE --> RD[("Redis / PubSub & BullMQ")]
  BE -->|"HTTP /api/v1 (X-Internal-Api-Key)"| AI["connectx-service<br/>FastAPI AI Chat"]
  AI --> LLM["LLM provider(s)"]
```

## Service responsibilities
| Service | Owns | Never does |
|---|---|---|
| Frontend | Chat UI, presence indicators, optimistic message timeline, file drops, AI copilot pane | Business rules, direct AI calls, secrets |
| Backend | Auth (JWT + refresh), private & group messaging, Socket.IO `/ws` gateway, presence, delivery/read receipts, notifications, file sharing, AI orchestration | LLM prompting / ML logic |
| AI service | AI chat copilot, thread summarization, smart replies, prompt versioning, structured AI outputs, evals | User auth, persistence of chat history |

## Data flow (typical AI feature)
1. Frontend uploads data or sends a request to the backend (JWT).
2. The backend validates it, persists a record (`PENDING`) and enqueues a BullMQ job.
3. The worker calls the AI service with the internal key, then stores the structured result (`COMPLETED`/`FAILED`).
4. Frontend polls or subscribes for status and renders the result.

## Authentication
- **User → backend:** short-lived JWT access token (Bearer) plus a rotating refresh token.
- **Backend → AI service:** shared secret in `X-Internal-Api-Key`; the AI service isn't publicly exposed.

## Error envelope (all services)
```json
{ "error": { "code": "NOT_FOUND", "message": "Human readable", "details": {}, "requestId": "uuid" } }
```
`X-Request-Id` is propagated frontend → backend → AI service for tracing.

## Environments & deployment
| Branch | Environment | Deploy |
|---|---|---|
| `dev` | development | automatic after CI (once configured) |
| `staging` | staging | automatic after CI (once configured) |
| `prod` | production | manual approval only |

Hosting isn't configured yet. Candidates: Vercel (frontend), Render/Railway/Fly.io (backend, AI), Neon/Supabase (Postgres), Upstash (Redis).

## Local development ports
| Service | Port |
|---|---|
| Frontend | 5183 |
| Backend | 3010 |
| AI service | 8010 |
| PostgreSQL | 5442 |
| Redis | 6389 |
