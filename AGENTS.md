# AGENTS.md: connectx-docs

Engineering docs for **ConnectX** (task prefix `CX`). Follow the global skills `multi-repo-orchestrator` and `git-guardian`.

- Contracts in `contracts/` are the source of truth. Update them first and lint with `npx @redocly/cli lint contracts/*.openapi.yaml`.
- New decisions go in `adr/NNNN-*.md`; cross-repo tasks go in `tasks/CX-NNN.md`.
