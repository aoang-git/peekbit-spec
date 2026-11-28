---
status: draft
spec_version: 1.0
applies_to: [peekbit-spec, peekbit-studio, peekbit-cloud]
last_verified: 2026-11-29
---

# 云端基础设施现状与部署设计（peekbit-cloud）

> 本文档记录 2026-11-29 实机巡检确认的服务器客观事实、已定案的云端与 CI/CD 架构，以及下一阶段待办清单。严禁在本文档写入私钥、Token、密码或内网/管理端隐蔽路径。

## 1. 服务器实机巡检事实（2026-11-29 已验证）

- **域名与注册商**：`aoangen.top`（腾讯云购买，待配置 DNS 解析与子域名规划）。
- **主机规格与系统**：腾讯云海外轻量应用服务器，Ubuntu Server 24.04 LTS 64bit；实测内存 `3.6 GiB`（可用约 `2.0 GiB`）+ `1.9 GiB` Swap；系统盘 `/dev/vda2` 总量 `59G`（已用 `14G`，可用 `44G`）。
- **运维身份与 Docker 权限**：
  - 运维用户为 `ubuntu`（uid `1000`），已加入 `docker` 组（gid `987`）及 `sudo` 组。
  - 运行环境为 `docker-ce 29.10.1`、`containerd 2.4.2`、`Docker Compose v5.8.1`（Compose 插件，统一使用 `docker compose` 命令，不可用 `docker-compose`）。
  - 本机已配置 SSH 别名 `peekbit-server`，可免密执行 `docker ps` 与目录巡检。
- **宿主机既有服务与端口约束**：
  - 宿主机 `caddy.service` 处于 `active (running)` 状态并已占用 `:80` 与 `:443` 端口。
  - `/etc/caddy/Caddyfile` 当前由腾讯云 `/usr/local/bin/acli` 的 `caddy-manager` 托管，通过 `import "/etc/caddy/acli.d/sites/*.caddy"` 加载独立站点配置。
  - `hermes-dashboard.service`（ACLI 管理，回环监听 `127.0.0.1:9119`）经宿主机 Caddy 在独立高端口 `:16146` 对外提供访问；`hermes` 另在本机回环端口运行后台服务。
- **持久化目录现状**：
  - 已在宿主机创建 `/srv/peekbit/{studio,storage,db,caddy_data,caddy_config}`，全部归属 `ubuntu:ubuntu`。
  - `~/.ssh/authorized_keys` 当前仅有管理员本机公钥，尚未添加 GitHub Actions 专用部署公钥。

## 2. 架构与部署拓扑定案（对照 ADR-011 / ADR-012）

```text
公网 HTTP/HTTPS (80 / 443)
        │
        ▼
宿主机 caddy.service（复用现有 ACLI 托管实例，不另起容器占用 80/443）
  ├── Studio 域名  ──► 静态托管 /srv/peekbit/studio（try_files 回退 index.html）
  ├── 文件下载路由 ──► 静态直出 /srv/peekbit/storage（SHA256 内容寻址，强缓存）
  └── API 域名/前缀 ──► reverse_proxy 127.0.0.1:3000
                              │
                              ▼
                    Docker: peekbit-api（Node 22 + Hono + Zod + SQLite WAL）
                      ├── 挂载 /srv/peekbit/db      -> SQLite 数据文件持久化
                      └── 挂载 /srv/peekbit/storage -> 上传与固件包落盘
```

## 3. 自动部署与协同职责边界

1. **仓库分工（3+1 分仓）**：
   - `peekbit-spec`：跨仓契约、Schema 与 ADR 唯一真源。
   - `peekbit-studio`：React 19 + Vite 纯静态 SPA，通过 `ICloudProvider` 对接后端。
   - `peekbit-daemon`：.NET 10 桌面伴侣，走 GitHub Releases 分发安装包。
   - `peekbit-cloud`：后端 API、`Dockerfile`、`deploy/compose.yaml`、站点片段模板及 `HERMES_RUNBOOK.md`。
2. **GitHub Actions 推产物流水线**：
   - **前端（`peekbit-studio`）**：`push main` -> Runner 跑 `npm ci && npm run check`（含 `arch-guard`、`spec-sync-check`、`typecheck`、`vitest`、`vite build`）-> `rsync --delete` 增量同步 `apps/web/dist/` 至 `/srv/peekbit/studio/`。
   - **后端（`peekbit-cloud`）**：`push main` -> Runner 跑单测与类型检查 -> Buildx 构建 `linux/amd64` 镜像推至 GHCR -> SSH 执行 `docker compose -f /srv/peekbit/compose.yaml pull api && docker compose -f /srv/peekbit/compose.yaml up -d --remove-orphans && docker image prune -f`。
3. **Hermes Agent 与 CI 协同边界**：
   - 代码与容器版本由 GitHub Actions 单向交付，不在服务器直接改代码；Hermes Agent 依据 `HERMES_RUNBOOK.md` 负责服务健康巡检、容器日志排查与 `/srv/peekbit/db` 定时备份。

## 4. 下一步待办（续接清单）

1. **确认 `aoangen.top` 子域名规划与 DNS 解析**：明确是否独占主域名（如 `aoangen.top` + `api.aoangen.top`）或使用项目二级域名（如 `peekbit.aoangen.top` + `api.peekbit.aoangen.top`），并在腾讯云 DNSPod 添加 A 记录指向轻量服务器公网 IP。
2. **确认宿主机 Caddy 安全接入方案**：核实 `acli` 是否有安全新增站点片段的方式或使用独立引入文件，确保 `aoangen.top` 路由不被 `acli` 更新覆盖且不影响 Hermes Web Dashboard。
3. **生成 CI 部署密钥**：在服务器生成 GitHub Actions 专用 `ed25519` 部署密钥并写入对应仓库 Secrets。
4. **初始化 `peekbit-cloud` 仓库**：落地 Hono + Drizzle(SQLite) 骨架（健康检查、`GET /v1/firmwares`、`GET/POST /v1/community/items`）、`Dockerfile`、`deploy/compose.yaml`、`HERMES_RUNBOOK.md` 与 GitHub Actions Workflow。
5. **对接 `peekbit-studio`**：新增 `httpProvider.ts` 实现 `ICloudProvider`，配置 `VITE_CLOUD_MODE` 与 `VITE_API_BASE` 并完成首轮 `git push` 自动部署闭环。
