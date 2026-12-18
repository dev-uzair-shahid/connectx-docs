# connectx-docs

Engineering documentation for **ConnectX**: Signal-first real-time communication fabric: private and group channels, live presence, delivery receipts, file sharing and context-aware AI copilots.

This repo is the **source of truth** for system architecture, service responsibilities, API contracts, architectural decisions (ADRs), cross-repo task records and incident reports.

| Repository | Stack | Local port |
|---|---|---|
| [`connectx-frontend`](https://github.com/dev-uzair-shahid/connectx-frontend) | React · TypeScript · Vite | 5183 |
| [`connectx-backend`](https://github.com/dev-uzair-shahid/connectx-backend) | NestJS · PostgreSQL · Redis | 3010 |
| [`connectx-service`](https://github.com/dev-uzair-shahid/connectx-service) | FastAPI · Python | 8010 |

## Running locally (3 terminals)

### 1. AI service (`connectx-service`, port `8010`)
```bash
cd ../ai-service
cp .env.example .env
uv run uvicorn app.main:app --reload --port 8010
```
Health: `http://localhost:8010/health` · Docs: `http://localhost:8010/docs`

### 2. Backend (`connectx-backend`, port `3010`)
```bash
cd ../backend
cp .env.example .env
# Optional right now (required once DB/queue modules are wired in):
# docker compose up -d
npm run start:dev
```
Health: `http://localhost:3010/api/v1/health` · Swagger: `http://localhost:3010/api/docs`

### 3. Frontend (`connectx-frontend`, port `5183`)
```bash
cd ../frontend
cp .env.example .env.local
npm run dev
```
App: `http://localhost:5183`

## Contents
| Path | Purpose |
|---|---|
| [architecture/system-overview.md](architecture/system-overview.md) | System architecture, data flow, auth, deployment |
| [contracts/](contracts/) | OpenAPI specs. **Change these first** before any API change |
| [adr/](adr/) | Architecture Decision Records |
| [tasks/](tasks/) | Cross-repo task records (`CX-NNN.md`) |
| [incidents/](incidents/) | Post-incident reports |

## Validating contracts
```bash
npx @redocly/cli lint contracts/*.openapi.yaml
```

## Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md). The same branch model as the code repos: `feature/* → dev → staging → prod`.

## License
[MIT](LICENSE)
