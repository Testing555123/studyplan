# Studyplan (v3.0)

个人学习计划与内容检索应用。v3.0 是 **Next.js 16.4.0 单应用（`app/`）** + **PostgreSQL 16 / pgvector** 向量语义检索与 RAG 质量闸门（`lib/rag/`、`tests/unit/rag-gate.test.ts`），认证使用 better-auth，AI 供应商不可用时可降级，嵌入/重排默认走本地 ONNX 模型（Qwen3-Embedding / Qwen3-Reranker 0.6B q8）。

> 早期文档里的 NestJS 11、Nuxt 4 与自建关键词检索均为旧架构口径；以本文与 [docs/SPEC.md](docs/SPEC.md)、[docs/DECISIONS.md](docs/DECISIONS.md) 为准。

## 环境与版本

- Node：`^22.23.4 || ^24.22.1 || ^26.12.1`（`.nvmrc` 为 `24.22.1`）
- pnpm：`11.20.0`（由 `package.json` 的 `packageManager` 定义，CI 以此为准）
- PostgreSQL 16 + `pgvector`（本地建议用 `docker compose` 启动）

## 本地安装与验收

```bash
pnpm install --frozen-lockfile
pnpm typecheck      # tsc --noEmit
pnpm test           # Vitest 单元与 RAG 质量闸门
pnpm build          # Next standalone 构建
pnpm test:e2e       # Playwright E2E（CI 使用 Chromium）
pnpm verify:space   # 本地验证 Space 单容器：构建/运行/健康检查/pgvector/嵌入与重排
```

开发模式：`pnpm dev`。数据库与模型脚本见 `package.json`（`db:generate` / `db:migrate` / `db:verify` / `db:reconcile` / `embed:backfill` / `models:download`）；环境变量模板见 [.env.example](.env.example)。

CI（[.github/workflows/ci.yml](.github/workflows/ci.yml)）在 push 到 `v3.0`/`main` 及 PR 时执行依赖安装、`typecheck`、`test`、`build` 与 Playwright E2E，服务依赖 `pgvector/pgvector:pg16`。

## 本地 Docker

```bash
docker compose up -d
```

`docker-compose.yml` 启动 Caddy + `app` + `pgvector/pgvector:pg16`（含 `.env` 与本地模型缓存挂载）；生产域名与 `BETTER_AUTH_*` 等变量按模板配置，勿提交密钥。

## 部署形态与线上状态

- **主部署路径：Hugging Face Spaces 单容器** — [docs/deploy/huggingface-spaces.md](docs/deploy/huggingface-spaces.md)。`.github/workflows/space-image.yml` 在推送 `v*` tag 时以 `RUNTIME_FLAVOR=space`、`MODELS_PRELOAD=1` 构建并推送 GHCR 镜像；Space 仓库仅 `FROM ghcr.io/<owner>/studyplan-space:latest`，容器由 supervisord 托管 PG16+pgvector、Next standalone 与定时备份，模型权重烘焙进镜像支持离线加载。
- **临时演示/预览：GitHub Codespaces** — [docs/deploy/codespaces.md](docs/deploy/codespaces.md)，不作为长期线上托管。
- 账号侧创建 Space、Secrets、备份仓库与上线验收清单见 [issue #6 评论](https://github.com/Testing555123/studyplan/issues/6#issuecomment-8094970344)；不改为 Cloudflare Pages（无同机 pgvector 与本地 ONNX 权重文件系统），也不恢复旧 Vercel。
- **旧域名已失效**：`https://studyplan-teal.vercel.app` 是旧 Vercel 产物（`vercel.json` 等已在 `35d5ba1` 删除），当前实测返回 `404`，请勿作为访问入口；仓库 homepage 待 Space 上线验收后再更新。

## 文档入口

- [docs/SPEC.md](docs/SPEC.md) — 规格与验收口径
- [docs/DECISIONS.md](docs/DECISIONS.md) — 架构与部署决策记录
- [docs/TECH-SELECTION.md](docs/TECH-SELECTION.md) / [docs/TASK-DECOMPOSITION.md](docs/TASK-DECOMPOSITION.md) — 选型与任务分解
- [docs/deploy/huggingface-spaces.md](docs/deploy/huggingface-spaces.md) / [docs/deploy/codespaces.md](docs/deploy/codespaces.md) — 部署手册
