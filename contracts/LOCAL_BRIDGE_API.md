---
status: draft
spec_version: 1.0
applies_to: [peekbit-spec, peekbit-studio, peekbit-daemon]
last_verified: 2026-11-27
---

# 本地桥接接口规范（`peekbit-studio` <-> `peekbit-daemon`）

使 HTTPS Web 端（`peekbit-studio`）能够在不与 `peekbit-daemon` 争抢 Windows COM 口的前提下共享设备串口，并获取 `Agent_Status_Runtime` 摘要与修改后台服务配置。两套程序均可独立运行：Studio 无后台时走 Web Serial 直连，Daemon 无 Studio 时可独立常驻并开放轻量本地设置窗口。

---

## 1. 传输与安全基线

- **监听地址**：严格仅绑定 `http://127.0.0.1:17307` 与 `ws://127.0.0.1:17307`（严禁监听 `0.0.0.0`）。
- **端口冲突处理**：若启动时 `17307` 已被占用，优先探测是否为已运行的 PeekBit Daemon 实例（防止双开），并向托盘/设置窗给出清晰中文冲突提示。
- **CORS 与 Private Network Access（PNA）**：
  - 校验请求头 `Origin` 是否命中明确白名单（官方 Studio 域名 + 本地开发地址 `http://localhost:*` / `http://127.0.0.1:*`）。
  - 对 `OPTIONS` 预检请求必须返回 `Access-Control-Allow-Private-Network: true`。
- **配对令牌（`X-PeekBit-Token`）**：
  - `/api/v1/health` 与 `POST /api/v1/pair` 免令牌；其余读/写/WS 端点必须在 HTTP 请求头（或 WS 首帧握手参数/查询串）校验 `X-PeekBit-Token`。
  - 首次通过 `POST /api/v1/pair` 触发系统托盘确认弹窗，用户同意后签发 `256-bit` 随机令牌并持久化于 `%APPDATA%\PeekBit\daemon\paired-clients.json`（按 `Origin` 记录，支持在 Daemon 托盘/设置窗一键撤销全部已配对网页）。

---

## 2. HTTP 与 WebSocket 端点清单

| 端点 | 方法 | 鉴权 | 用途 |
|---|---|---|---|
| `/api/v1/health` | `GET` | 无 | 快速探活（Studio 端 `300 ms` 超时）；返回 `{ daemonVersion, paired, deviceConnected, boardId, appId, portName }` |
| `/api/v1/pair` | `POST` | Origin | 触发系统托盘确认弹窗并签发 `X-PeekBit-Token` |
| `/api/v1/device/info` | `GET` | Token | 返回当前设备状态 `(mode: "app"\|"boot"\|"disconnected", uid, boardId, recommendedBoardId, appId, caps, bootLayout, appCapacity, ufs2Series, ufs2KeyId, portName)` |
| `/api/v1/device/ufw1` | `WS` | Token | 双向透传 UFW1 帧（JSON 控制封装，详见第 3 节）；资源写入（`0x71–0x73`）期间自动独占互斥并暂停后台轮询 |
| `/api/v1/device/flash-ufs2` | `POST` | Token | 接收 `.ufs2` 二进制包与 `mode: "normal" \| "recovery"`，执行烧录与校验，经 WS 推送进度 |
| `/api/v1/device/release-port` | `POST` | Token | 临时释放 COM 口（用于强制切换浏览器 Web Serial 直连） |
| `/api/v1/daemon/config` | `GET` / `PUT` | Token | 读写后台服务配置，写请求严格按 `schemas/daemon-config.schema.json` 校验 |
| `/api/v1/daemon/activity` | `WS` | Token | 实时推送 `Agent_Status_Runtime` 连接状态与仲裁结果、PC 监控适配器采集快照与后台日志流 |

---

## 3. `/api/v1/device/ufw1` WebSocket 协议封装

为避免原始 COBS 二进制流与桥接控制状态混淆，WS 文本帧采用统一 JSON Envelope（`rawFrameHex` 或 `rawFrameBase64` 携带未 COBS 编码的原始 `UFW1...CRC32C` 帧，或 `cobsBase64` 携带完整线缆帧，由 Daemon 统一完成串口定界、超时与单并发互斥）：

- **请求（Studio → Daemon）**：
  ```json
  { "type": "ufw1.req", "id": "req-001", "frameBase64": "...", "timeoutMs": 2000 }
  ```
- **响应（Daemon → Studio）**：
  ```json
  { "type": "ufw1.res", "id": "req-001", "ok": true, "frameBase64": "..." }
  ```
  失败时返回 `{ "type": "ufw1.res", "id": "req-001", "ok": false, "errorCode": "TIMEOUT|PORT_BUSY|DISCONNECTED|BAD_FRAME", "message": "..." }`。
- **独占事务锁定**：当检测到 `cmd` 为 `0x71 RESOURCE_BEGIN` 时自动加锁并暂停后台 `SET_TAG` / `GET_STATUS` 轮询，直至收到 `0x73 RESOURCE_COMMIT`、`0x74 RESOURCE_ABORT`、事务超时（`30 s` 无后续包）或 WS 断开时释放锁。

---

## 4. `.ufs2` 托管烧录与救砖接口（`POST /api/v1/device/flash-ufs2`）

- **请求体**：`multipart/form-data`，包含 `file`（`.ufs2` 二进制文件）与 `mode`（`"normal"` | `"recovery"`）。
- **双模式行为**：
  - `mode = "normal"`（常规切换/升级）：先按 `boardId`/`maxAppBytes`/`series`/`keyId` 预检，发送 `0x04 ENTER_BOOT`，自动捕获同 `UID` 的 `PID_FF11` Bootloader 串口，`TAKEOVER` → `BEGIN` → `WRITE` → `COMMIT` → 等待应用重连并核对 `0x22 PERSISTENCE_CRC` 与 `0x0A STARTUP_DIAG (phase=5)`。
  - `mode = "recovery"`（仅 Bootloader 救砖模式）：当设备当前处于 `PID_FF11` 或无有效应用时，**仅检查 `.ufs2` 自身结构与头格式合法性，放行自由选包刷入**（仅在 UI 提示推荐型号），由 Bootloader 硬件端执行验签与拒绝保护。
- **进度事件（经 `/api/v1/daemon/activity` WS 推送 `flash.progress`）**：
  ```json
  {
    "type": "flash.progress",
    "jobId": "...",
    "stage": "preflight|entering_boot|waiting_boot_port|erasing_writing|committing|waiting_app|verifying|done|error",
    "bytesSent": 65536,
    "bytesTotal": 199520,
    "message": "正在写入固件分片..."
  }
  ```

---

## Gotchas（踩坑提示）

1. **Chrome PNA 预检拦截**：虽然 Chromium 将 `127.0.0.1` 视为安全上下文（无需自签本地 HTTPS 证书），但公网 HTTPS 页面请求 `127.0.0.1` 会触发 PNA 预检；服务端若未返回 `Access-Control-Allow-Private-Network: true`，请求会被浏览器静默拦截。
2. **后台轮询争抢**：当 `WS /api/v1/device/ufw1` 处于 `RESOURCE_BEGIN .. RESOURCE_COMMIT` 事务期间，后台必须禁止插播 `SET_TAG` 或 `GET_STATUS` 轮询帧。
3. **WS Token 校验**：浏览器原生 `WebSocket` API 不支持自定义 HTTP Header，WS 握手可通过 `?token=<X-PeekBit-Token>` 或连接后首条 `{ "type": "auth", "token": "..." }` 消息完成鉴权（且严禁将该 Token 写入日志文件）。
