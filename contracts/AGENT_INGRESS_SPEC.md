---
status: active
spec_version: 1.0
applies_to: [peekbit-spec, peekbit-daemon]
last_verified: 2026-11-27
---

# Agent 状态统一上报协议（Agent Ingress）

> Named Pipe 通道（`SglAgentStatusHost.Ingress.v1`）为 `active`，保持与既有采集插件（如 Codex Hook Relay）完全兼容；本地 HTTP 通道为 `draft`。

## 1. 传输通道

1. **Windows Named Pipe（`active`）**：
   - 管道名：`SglAgentStatusHost.Ingress.v1`（限当前 Windows 用户）
   - 帧格式：`u32` 小端字节长度 + UTF-8 JSON（最大 `16 KiB`），读超时 `1 s`。
   - 客户端遵循短连接即发即退：若后台未运行，静默退出不得阻塞宿主 Agent。
2. **本地 HTTP（`draft`，跨平台通用）**：
   - `POST http://127.0.0.1:17307/api/v1/ingress/report`，使用相同的 JSON 载荷格式。

## 2. 上报报文规范（`schemas/agent-report.schema.json`）

- `schemaVersion`：固定为 `1`
- `kind`：`"state"` 或 `"clear"`
- `sourceId`：非空 ASCII（`<= 64` 字节），仅允许 `[A-Za-z0-9._-]`
- `instanceId`：非空 UTF-8（`<= 128` 字节）
- `state`（当 `kind="state"` 时必填）：`working`、`waiting_confirmation`、`completed`、`failed`、`interrupted`、`tool_closed`、`network_error`、`unknown`、`waiting`。
- **隐私边界**：插件严禁上报用户 Prompt、项目路径、工具输入输出内容或原始思考过程。

## 3. 来源映射与仲裁规则

| `sourceId` | 设备 `AgentId` | 设备显示标签 | 默认开关 |
|---|---:|---|---|
| `codex` | `1` | `Codex` | 关闭（附带示例 Relay） |
| `claude` | `2` | `Claude` | 关闭 |
| `cursor` | `3` | `Cursor` | 关闭 |
| `opencode` | `4` | `OpenCode` | 关闭 |
| *(其他合法 ID)* | `5` | `Agent Tool` | 开启（统一兜底） |

- **仲裁与生命周期**：由 `peekbit-daemon` 执行多实例优先级仲裁；超过 `30 分钟` 未更新的会话标记为过期（stale）；各状态的 `maxDisplaySeconds`（`0` 不限时或 `1..3600 s`）仅在新状态到达时重置，不被设备租约续期延长。
- **待机覆盖（Standby）**：当无活动非过期 Agent 且配置了 `standby` 表情序列时，后台推送 `AgentId=0` 的待机租约；清空待机配置则恢复设备本地时钟与自动表情轮播。
