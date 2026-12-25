# Orca cloud

Part of [Orca](../AGENTS.md). The relay that connects [phones](../mobile/AGENTS.md) to desktop hosts, the push gateway, and their wire contracts.

- Independent pnpm workspace. From `cloud/`: `pnpm install`, `pnpm build`, `pnpm test`. Lint from the repository root.
- PostgreSQL tests run only when `ORCA_RELAY_TEST_POSTGRES_URL` names a disposable database.
- `packages/*-contract` are wire formats shared with shipped desktop and phone builds; keep them compatible.
- Never log tokens, notification text or full host fingerprints.
- Production deployment lives in upstream's private repository, not here.

Details: [README](README.md).
