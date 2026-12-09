<p align="right">
  <a href="./README.md">English</a> · <strong>简体中文</strong>
</p>

<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="codex-remote：自托管多设备 Codex 控制平面与 Web 工作台">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/monorepo-pnpm_%2B_Turbo-2563EB?style=flat-square" alt="pnpm 与 Turborepo">
  <img src="https://img.shields.io/badge/contract-OpenAPI_%2B_Codex_Protocol-16A34A?style=flat-square" alt="OpenAPI 与 Codex 协议">
  <img src="https://img.shields.io/badge/platform-macOS_%7C_Windows_%7C_Linux-0F172A?style=flat-square" alt="支持 macOS Windows Linux">
</p>

自托管的多设备 Codex 控制平面：在单个浏览器工作台中聚合多台 macOS、Windows 与 Linux 设备的运行状态、远程项目、实时对话流、审批与任务关联，且无需在设备间共享 OpenAI / Codex 密钥。

## 核心能力

| 模块 | 路径 | 职责说明 |
| :--- | :--- | :--- |
| **Web 工作台** | `apps/web` | 浏览器端多设备切换、实时会话流查看、追问指令发送与审批管理界面 |
| **控制平面** | `apps/control-plane` | 公共 API 服务，统一聚合设备状态、远程会话与任务看板关联 |
| **设备 Worker** | `apps/worker` | 唯一直接连接本地 Codex app-server、文件系统、Git 与终端的执行端 |
| **共享包** | `packages/*` | `api-contract`（`openapi.yaml`）、`codex-protocol`、`db` 数据模型与 `ui` 组件库 |

## 快速开始

安装依赖并启动 Monorepo 本地开发栈：

```bash
pnpm install
pnpm dev
```

运行类型检查、单元测试、构建与端到端冒烟验证：

```bash
pnpm typecheck
pnpm test
pnpm build
pnpm web:e2e:smoke
```

## 架构与边界

- **契约优先真相源**：`packages/api-contract/openapi.yaml` 与 `packages/codex-protocol/schema/app-server.schema.json` 优先级最高，其次为 `docs/features/`、`docs/adr/`、测试套件与 [`docs/PRODUCT.md`](./docs/PRODUCT.md)。
- **严格隔离边界**：`apps/web` 仅消费控制平面公共 API；`apps/worker` 独占本地文件、Git 与模型凭证，密钥不跨设备同步。
- 完整仓库结构与协作规范见 [`PROJECT_STRUCTURE.md`](./PROJECT_STRUCTURE.md) 与 [`AGENTS.md`](./AGENTS.md)。

## Star History

<a href="https://www.star-history.com/#VintLin/codex-remote&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=VintLin/codex-remote&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=VintLin/codex-remote&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=VintLin/codex-remote&type=Date" />
 </picture>
</a>

## 开源协议

具体许可条款以仓库设置为准。
