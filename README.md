<p align="right">
  <strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="codex-remote: Self-hosted multi-device Codex control plane and Web workbench">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/monorepo-pnpm_%2B_Turbo-2563EB?style=flat-square" alt="pnpm and Turborepo">
  <img src="https://img.shields.io/badge/contract-OpenAPI_%2B_Codex_Protocol-16A34A?style=flat-square" alt="OpenAPI and Codex Protocol">
  <img src="https://img.shields.io/badge/platform-macOS_%7C_Windows_%7C_Linux-0F172A?style=flat-square" alt="macOS Windows Linux">
</p>

A self-hosted multi-device Codex control plane that aggregates device status, remote projects, conversations, live streams, approvals, and task links into one browser workbench—without sharing provider secrets across machines.

## Overview

| Workspace | Path | Responsibility |
| :--- | :--- | :--- |
| **Web Workbench** | `apps/web` | Browser UI for switching devices, inspecting live Codex turns, sending follow-ups, and managing approvals |
| **Control Plane** | `apps/control-plane` | Public API server aggregating device status, conversations, and task board links |
| **Device Worker** | `apps/worker` | The only process that directly accesses local Codex app-server, filesystem, Git, and shell |
| **Shared Packages** | `packages/*` | `api-contract` (`openapi.yaml`), `codex-protocol`, `db` persistence schema, and `ui` components |

## Quick Start

Install dependencies and launch the monorepo in development mode:

```bash
pnpm install
pnpm dev
```

Run checks, unit tests, and Playwright smoke tests:

```bash
pnpm typecheck
pnpm test
pnpm build
pnpm web:e2e:smoke
```

## Architecture & Boundaries

- **Contract-first priority**: `packages/api-contract/openapi.yaml` and `packages/codex-protocol/schema/app-server.schema.json` are the top sources of truth, followed by `docs/features/`, `docs/adr/`, tests, and [`docs/PRODUCT.md`](./docs/PRODUCT.md).
- **Strict isolation**: `apps/web` consumes only Control Plane public APIs; `apps/worker` owns all local filesystem, Git, and Codex credentials so secrets never leave their host machine.
- See [`PROJECT_STRUCTURE.md`](./PROJECT_STRUCTURE.md) and [`AGENTS.md`](./AGENTS.md) for full workspace rules.

## Star History

<a href="https://www.star-history.com/#VintLin/codex-remote&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=VintLin/codex-remote&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=VintLin/codex-remote&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=VintLin/codex-remote&type=Date" />
 </picture>
</a>

## License

See repository settings for license terms.
