---
status: active
spec_version: 1.0
applies_to: [peekbit-spec, peekbit-daemon, peekbit-cloud]
last_verified: 2026-12-06
---

# 云端规则仓库与在线脚本清单规范（`registry/v1`）

用于 `peekbit-daemon` 的 Agent 支持清单热更新、标签页在线 JS 脚本库分发以及软件版本检查。默认主源为 `https://peekbit.aoangen.top/registry/v1/manifest.json`，支持配置对象存储备用源（`fallbackUrls`）自动回退。

---

## 1. 服务器静态目录规范

在 `peekbit.aoangen.top` 所在服务器（`peekbit-server`）的 `/srv/peekbit/dist/` 目录按以下结构托管（与现有 `/srv/peekbit/studio/` 同级）：

```text
/srv/peekbit/dist/
├── registry/
│   └── v1/
│       └── manifest.json       # Cache-Control: public, max-age=60（支持 ETag / 304）
└── updates/
    ├── daemon/
    │   ├── latest.json         # 由 daemon release workflow 生成；Tauri Updater 清单
    │   └── releases/           # Cache-Control: public, max-age=31536000, immutable
    ├── runtime/
    │   └── latest.json
    └── firmware/
        └── latest.json
```

对应源码与责任归属：

- **`registry/` 与 `updates/runtime/`**：真源位于仓库 `peekbit-cloud/public-dist/`，通过手动 `scp` 同步到服务器。
- **`updates/daemon/`**：由 `peekbit-daemon` 的 tag 发布 workflow 直接写入服务器；仓库 `public-dist/updates/daemon/` 只是历史镜像，可能滞后，**禁止整目录同步**。
- 宿主机 Caddy 站点配置归档于 `peekbit-cloud/deploy/peekbit.caddy`。

---

## 2. 架构分工与职责边界

- **`Agent_Status_Runtime`（采集层）**：负责本地日志监听与外部 Hook 上报接收（`POST /v3/ingest`），通过 `GET /v3/capabilities` 动态宣告当前支持的本地文件监测来源；不保存 UI 样式、开关或排序。
- **`peekbit-daemon`（消费与管理层）**：连接 Runtime 时动态读取 `/v3/capabilities` 决定本地监测能力；通过本规范的云端仓库（主源 `peekbit.aoangen.top` + 对象存储备用源 `fallbackUrls`）热更新 Agent 清单与在线 JS 标签脚本；支持自动发现未知上报来源、任意增删与排序。
- **服务器静态分发（`peekbit-server`）**：复用 `peekbit.aoangen.top` 的 Caddy 静态托管 `/srv/peekbit/dist/`，零额外后台进程。

---

## 3. 日常维护与发布流程

1. **新增或修改 Agent / 标签 JS 脚本**：
   - 编辑 `peekbit-cloud/public-dist/registry/v1/manifest.json`，递增 `version`（建议日期+序号，如 `2026.12.04.2`）与 `updatedAt`。
   - 提交到 Git 保留历史与回滚能力。
2. **同步到主服务器（`peekbit-server`，无需 `sudo` 与重启 Caddy）**：

   > ⚠️ 只同步 `registry/` 子树。`updates/daemon/` 由 daemon release workflow 独占，仓库副本可能滞后；整目录同步 `public-dist/*` 会用旧 `latest.json` 覆盖线上清单，导致客户端收不到新版本。

   ```powershell
   scp -r d:\Github\PeekBit\peekbit-cloud\public-dist\registry\* peekbit-server:/srv/peekbit/dist/registry/
   ```

   如需发布 runtime 更新，单独同步 `public-dist\updates\runtime\`，不要动 `updates\daemon\`。
3. **验证生效**：
   ```bash
   curl -fsSI https://peekbit.aoangen.top/registry/v1/manifest.json
   curl -fsS https://peekbit.aoangen.top/updates/daemon/latest.json
   ```
   确认 registry 返回 `HTTP/2 200` 且包含 `etag` 响应头；daemon 清单的 `version` 应与线上最新发布一致。在 `peekbit-daemon` 点击「同步云端清单」或「同步云端脚本」即可热更新生效。
4. **若修改 Caddy 站点配置**：
   - 服务器 Caddy 关闭了本地管理端口 `2019`，变更 `/etc/caddy/acli.d/sites/peekbit.caddy` 后请使用 `sudo caddy validate --config /etc/caddy/Caddyfile && sudo systemctl restart caddy`（不要用 `reload`）。
5. **对象存储备用源（可选）**：
   - 将 `peekbit-cloud/public-dist/` 同步到对象存储桶后，在客户端 `config.json` 的 `registry.fallbackUrls` 中填入备用源根地址（如 `https://<bucket-domain>/registry/v1`），主站不可达时自动切换。

---

## 4. `manifest.json` 示例（可直接部署使用）

```json
{
  "schemaVersion": 1,
  "version": "2026.12.04.1",
  "updatedAt": "2026-12-04T15:30:00Z",
  "agents": [
    {
      "id": "codex",
      "label": "Codex",
      "dotColor": "#FF5B1C",
      "chipBgColor": "#2A1B14",
      "chipFgColor": "#FFD7C7",
      "supportsFileMonitor": true,
      "description": "OpenAI Codex CLI / Desktop 本地会话监听"
    },
    {
      "id": "claude",
      "label": "Claude",
      "dotColor": "#D97706",
      "chipBgColor": "#2B2114",
      "chipFgColor": "#FDE68A",
      "supportsFileMonitor": true,
      "description": "Anthropic Claude Code 本地会话监听"
    },
    {
      "id": "deepseek",
      "label": "DeepSeek",
      "dotColor": "#6366F1",
      "chipBgColor": "#1B1D36",
      "chipFgColor": "#C7D2FE",
      "supportsFileMonitor": true,
      "description": "DeepSeek DSH 本地会话监听"
    },
    {
      "id": "pi",
      "label": "Pi Agent",
      "dotColor": "#EC4899",
      "chipBgColor": "#2E1726",
      "chipFgColor": "#FBCFE8",
      "supportsFileMonitor": true,
      "description": "Pi Coding Agent 本地会话监听"
    },
    {
      "id": "antigravity",
      "label": "AGY",
      "dotColor": "#8B5CF6",
      "chipBgColor": "#22183A",
      "chipFgColor": "#EDE9FE",
      "supportsFileMonitor": true,
      "description": "Antigravity 本地会话监听"
    },
    {
      "id": "cursor",
      "label": "Cursor",
      "dotColor": "#3B82F6",
      "chipBgColor": "#162133",
      "chipFgColor": "#BFDBFE",
      "supportsFileMonitor": false,
      "description": "通过原生 Hook 插件上报状态"
    },
    {
      "id": "opencode",
      "label": "OpenCode",
      "dotColor": "#10B981",
      "chipBgColor": "#132923",
      "chipFgColor": "#A7F3D0",
      "supportsFileMonitor": false,
      "description": "通过原生 Hook 插件上报状态"
    },
    {
      "id": "cline",
      "label": "Cline",
      "dotColor": "#0EA5E9",
      "chipBgColor": "#132533",
      "chipFgColor": "#BAE6FD",
      "supportsFileMonitor": false,
      "description": "VS Code Cline 插件上报来源"
    },
    {
      "id": "windsurf",
      "label": "Windsurf",
      "dotColor": "#14B8A6",
      "chipBgColor": "#112928",
      "chipFgColor": "#99F6E4",
      "supportsFileMonitor": false,
      "description": "Windsurf Cascade Hook 上报来源"
    }
  ],
  "tagScripts": [
    {
      "id": "usd-cny-rate",
      "name": "美元兑人民币汇率",
      "description": "通过公开免密汇率接口获取实时 USD/CNY 汇率",
      "version": "1.0.0",
      "intervalSec": 1800,
      "bgColor": "#0F766E",
      "fgColor": "#FFFFFF",
      "minDaemonVersion": "0.1.0",
      "scriptCode": "function main() {\n  const resp = httpGet(\"https://open.er-api.com/v6/latest/USD\", { Accept: \"application/json\" });\n  const data = JSON.parse(resp);\n  const cny = data && data.rates && data.rates.CNY;\n  if (typeof cny !== \"number\") throw new Error(\"汇率数据异常\");\n  return \"USD \" + cny.toFixed(2);\n}"
    }
  ],
  "updates": {
    "daemonVersion": "0.1.4",
    "daemonUrl": "https://peekbit.aoangen.top/updates/daemon/latest.json",
    "runtimeVersion": "0.3.0",
    "runtimeUrl": "https://peekbit.aoangen.top/updates/runtime/latest.json",
    "notes": ""
  }
}
```
