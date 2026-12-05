---
status: active
spec_version: 1.0
applies_to: [peekbit-spec, peekbit-studio, peekbit-daemon, peekbit-cloud]
last_verified: 2026-12-06
---

# 发布与更新分发手册（CI/CD）

> 本文档是四仓发布链路的当前事实记录与操作手册。**只记录 Secret 名称，不记录任何私钥、Token 或密码。**
> 云服务器巡检与备份边界见 [`CLOUD_INFRA_AND_DEPLOY.md`](./CLOUD_INFRA_AND_DEPLOY.md) 与 [`../../peekbit-cloud/deploy/HERMES_RUNBOOK.md`](../../peekbit-cloud/deploy/HERMES_RUNBOOK.md)。

## 1. 当前交付状态（2026-12-06 验证）

| 交付物 | 当前状态 | 触发方式 | 产物位置 |
|---|---|---|---|
| `peekbit-daemon` | **v0.1.4 已上线**；客户端 0.1.2 → 0.1.4 安装验证通过 | 推 `vMAJOR.MINOR.PATCH` tag | GitHub Release + `/srv/peekbit/dist/updates/daemon/` |
| `Agent_Status_Runtime` | v0.3.0 | 手动同步 | `/srv/peekbit/dist/updates/runtime/` |
| 云端规则仓库 | `manifest.json` `2026.12.05.1` | 手动同步 | `/srv/peekbit/dist/registry/` |
| `peekbit-studio` | 已部署，`npm run check` 通过 | push `main` | `/srv/peekbit/studio/` |
| `peekbit-cloud` API | 已部署，`/v1/health` 正常 | push `main` | GHCR 镜像 + `peekbit-api` 容器 |
| `peekbit-spec` | `v1.0-rc1` 契约 | 仅 push | 无部署 |

daemon 的 v0.1.4 是首个完整跑通“构建 → 签名 → GitHub Release → 服务器 → 客户端验签安装”的版本。v0.1.3 仅创建了 GitHub Release、未部署到更新服务器；v0.1.1/v0.1.2 的早期 CI 未成功，详见第 8 节。

## 2. 仓库与触发矩阵

| 仓库 | 触发 | Runner 行为 | 服务器动作 |
|---|---|---|---|
| `peekbit-daemon` | tag `v*`（`workflow_dispatch` 可重跑） | `windows-latest`：`cargo test` → `npm run tauri build`（NSIS + minisign）→ 生成 `latest.json` → `gh release create` | `scp` exe/sig/latest.json 到 `/srv/peekbit/dist/updates/daemon/` |
| `peekbit-studio` | push `main` | `ubuntu-latest`：`npm ci && npm run check` | `rsync --delete apps/web/dist/` 到 `/srv/peekbit/studio/` |
| `peekbit-cloud` | push `main` | `ubuntu-latest`：`npm run check` → Buildx 构建 `linux/amd64` → 推 GHCR | SSH 执行 `docker compose pull api && up -d` |
| `peekbit-spec` | 无 workflow | — | — |

> daemon **只推 `main` 不会发版**；只有推 `v*` tag 才会触发。带 `-` 的预发布 tag 会创建 GitHub Release，但跳过生产服务器部署。

## 3. daemon 发版步骤

```powershell
cd D:\Github\PeekBit\peekbit-daemon

# 1) 同步三处版本号（Cargo.lock 跑一次 cargo metadata 自动跟随）
#    package.json / src-tauri/tauri.conf.json / src-tauri/Cargo.toml
cargo metadata --manifest-path src-tauri/Cargo.toml --no-deps --format-version 1 > $null

# 2) 本地校验
npm run build
cargo test --manifest-path src-tauri/Cargo.toml

# 3) 提交并推送 main
git add -A
git commit -m "chore: release v0.1.5"
git push origin main

# 4) 打 tag 并推送（真正的发布触发点）
git tag -a v0.1.5 -m "PeekBit Daemon v0.1.5"
git push origin v0.1.5
```

流水线应依次通过：`Check required signing secret` → `Validate tag and sync version` → `Run Rust unit tests` → `Build signed Tauri NSIS installer` → `Publish GitHub Release` → `Deploy update package`。

发布后验证：

```bash
curl -fsS https://peekbit.aoangen.top/updates/daemon/latest.json
curl -fsSI https://peekbit.aoangen.top/updates/daemon/releases/v0.1.5/peekbit-daemon_0.1.5_x64-setup.exe
```

客户端行为：**启动时自动检查一次**；托盘「检查更新」与设置窗按钮可手动触发。`latest.json` 有 60 秒缓存。常驻不重启的客户端不会收到“主动推送”，需要手动检查或重启。

## 4. Secrets 清单（只记名称）

| Secret | 所在仓库 | 说明 |
|---|---|---|
| `TAURI_SIGNING_PRIVATE_KEY` | `peekbit-daemon` | `%USERPROFILE%\.tauri\peekbit-daemon.key` 的全文（348 B base64），**空口令**；不要设置 `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` |
| `DEPLOY_HOST` | 三个仓库 | SSH 目标主机（IP 或直连域名），不能带 `https://`、用户名或端口 |
| `DEPLOY_USER` | 三个仓库 | `ubuntu` |
| `DEPLOY_SSH_KEY` | 三个仓库 | CI 专用 ed25519 **私钥全文**；对应公钥在服务器 `~ubuntu/.ssh/authorized_keys` |

注意：

- GitHub Secret 保存后不可回读；更换前先离线备份。
- Tauri 签名私钥是唯一“丢失后老用户无法自动更新”的资产，必须放入密码管理器或离线加密介质；**禁止入库、禁止重新生成**。
- CI 部署私钥同样只用于部署；建议离线备份后删除服务器上的明文副本，只保留 `authorized_keys` 中的公钥。

## 5. 静态分发目录归属

`/srv/peekbit/dist/` 下三个子树的责任不同：

| 路径 | 责任方 | 同步方式 |
|---|---|---|
| `/updates/daemon/` | `peekbit-daemon` release workflow | **自动**；不要手动覆盖 |
| `/updates/runtime/` | `peekbit-cloud/public-dist/updates/runtime/` | 手动 `scp` |
| `/registry/` | `peekbit-cloud/public-dist/registry/` | 手动 `scp` |

**禁止**把整个 `peekbit-cloud/public-dist/` 同步到 `/srv/peekbit/dist/`。仓库里的 `public-dist/updates/daemon/latest.json` 只是历史镜像，天然滞后于服务器；整目录同步会把线上 daemon 清单回退到旧版本，导致客户端收不到更新。

registry / runtime 的安全同步方式：

```powershell
# registry 只同步 registry 子树
scp -r d:\Github\PeekBit\peekbit-cloud\public-dist\registry\* peekbit-server:/srv/peekbit/dist/registry/

# runtime 只同步 runtime 子树
scp -r d:\Github\PeekBit\peekbit-cloud\public-dist\updates\runtime\* peekbit-server:/srv/peekbit/dist/updates/runtime/
```

Caddy 缓存策略：`releases/*` 为 1 年 `immutable`，`latest.json` / `manifest.json` 为 60 秒。因此**同一版本目录绝不能覆盖**，必须递增版本号。

## 6. 已知坑与修复记录

1. **Windows runner `ssh-keyscan` KEX 失败**（[actions/runner-images#13072](https://github.com/actions/runner-images/issues/13072)）：`ssh-keyscan` 会选择 `sntrup761x25519-sha512@openssh.com` 但该算法未编入 Win32-OpenSSH，导致 `known_hosts` 为空、部署报 `Host key verification failed`。`release.yml` 已改为用 `ssh -o StrictHostKeyChecking=accept-new` 首次连接写入 `known_hosts`，**不要改回 `ssh-keyscan`**。
2. **Secret 尾随换行**：`TAURI_SIGNING_PRIVATE_KEY` 末尾若带换行，Tauri 会报 `Invalid symbol 10, offset 348`。workflow 已在 fail-fast 与 build 两处执行 `.Trim()`。
3. **Release 重跑**：`release.yml` 已支持“Release 存在则 `gh release upload --clobber`”。但 GitHub Actions 的 re-run 使用原始 run 的 workflow；修复 workflow 后请用新 tag，或从 `main` 走 `workflow_dispatch`。
4. **客户端不是推送模型**：daemon 只在启动/托盘/按钮时检查更新，没有周期轮询；需要“立即生效”时引导用户重启或点「检查更新」。
5. **`peekbit-cloud` workflow 不同步 `public-dist`**：push `main` 只更新 API 镜像，registry/runtime 仍需按第 5 节手动同步。
6. **Tauri 密钥不可轮换**：`tauri.conf.json` 的 `pubkey` 已固化在客户端；换钥会让所有老客户端验签失败。只能换公钥并让用户手动重装，故必须备份私钥。

## 7. 当前待办（2026-12-06）

- [ ] 截至 2026-12-06，`peekbit-cloud` 换用新 CI 部署钥后尚未跑过 workflow；首次 push 前建议手动 `workflow_dispatch` 验证一次（会短暂重启 API 容器）。
- [ ] 确认 Tauri 签名私钥已离线备份。
- [ ] 确认 CI 部署私钥已离线备份；删除服务器 `~/.ssh/gh_actions` 明文副本与旧钥文件 `github_actions_peekbit*`。
- [ ] `public-dist` registry/runtime 同步自动化（或明确保留手动流程并加校验）。
- [ ] 服务器 `releases/` 旧版本保留策略（当前会持续累积，每个约 6.6 MiB）。
- [ ] 可选：删除未上线的 v0.1.3 GitHub Release/tag，减少版本历史歧义。

## 8. 版本历史备注

| 版本 | GitHub Release | 更新服务器 | 说明 |
|---|---|---|---|
| v0.1.0 | ✅ | 历史版本 | 早期版本，未纳入本次验证 |
| v0.1.1 | ❌ | ❌ | CI 在构建步骤失败 |
| v0.1.2 | ❌ | ✅ | 本地脚本发布 |
| v0.1.3 | ✅ | ❌ | 仅 GitHub Release；部署因 `ssh-keyscan` 失败 |
| v0.1.4 | ✅ | ✅ | 首个完整 CI 链路成功版本 |

后续发版以本手册为准；历史失败记录仅用于解释版本缺口，不代表当前链路状态。
