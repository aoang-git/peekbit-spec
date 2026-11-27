---
status: draft
spec_version: 1.0
applies_to: [peekbit-spec, peekbit-studio, peekbit-daemon]
last_verified: 2026-11-27
---

# 本地桥接接口规范（`peekbit-studio` <-> `peekbit-daemon`）

使 HTTPS Web 端（`peekbit-studio`）能够在不与 `peekbit-daemon` 争抢 Windows COM 口的前提下共享设备串口，并支持在网页端可视化修改后台服务配置。

## 1. 传输与安全基线

- **监听地址**：严格仅绑定 `http://127.0.0.1:17307` 与 `ws://127.0.0.1:17307`（严禁监听 `0.0.0.0`）。
- **CORS 与 Private Network Access（PNA）**：
  - 校验请求头 `Origin` 是否命中明确白名单（官方 Studio 域名 + 本地开发地址 `http://localhost:*` / `http://127.0.0.1:*`）。
  - 对 `OPTIONS` 预检请求必须返回 `Access-Control-Allow-Private-Network: true`。
- **配对令牌**：写操作、UFW1 透传与 `.ufs2` 烧录必须在请求头携带 `X-PeekBit-Token`（首次通过 `POST /api/v1/pair` 由托盘弹窗经用户确认后签发）。

## 2. HTTP 与 WebSocket 端点清单

| 端点 | 方法 | 鉴权 | 用途 |
|---|---|---|---|
| `/api/v1/health` | `GET` | 无 | 快速探活（Studio 端 `300 ms` 超时）；返回后台版本、是否已配对及连接摘要 |
| `/api/v1/pair` | `POST` | Origin | 触发系统托盘确认弹窗并签发会话令牌 |
| `/api/v1/device/info` | `GET` | Token | 返回当前设备三元组 `(uid, boardId, appId, caps, bootLayout, portName)` |
| `/api/v1/device/ufw1` | `WS` | Token | 双向透传 UFW1 帧；后台负责串口互斥并在资源写入（`0x71–0x73`）期间自动暂停 5 s 轮询 |
| `/api/v1/device/flash-ufs2` | `POST` | Token | 接收 `.ufs2` 二进制包，校验 `(boardId, maxAppBytes)` 后全自动执行切 Boot、捕获重枚举串口、烧录提交、重连与 CRC 核对，经 WS 推送进度 |
| `/api/v1/device/release-port` | `POST` | Token | 临时释放 COM 口（用于调试或强制切换浏览器 Web Serial 直连） |
| `/api/v1/daemon/config` | `GET` / `PUT` | Token | 读写后台服务配置，写请求按 `schemas/daemon-config.schema.json` 校验 |
| `/api/v1/daemon/activity` | `WS` | Token | 实时推送当前 Agent 仲裁状态、采集器快照与后台运行日志流 |

## Gotchas（踩坑提示）

1. **Chrome PNA 预检拦截**：虽然 Chromium 将 `127.0.0.1` 视为安全上下文（无需自签本地 HTTPS 证书），但公网 HTTPS 页面请求 `127.0.0.1` 会触发 PNA 预检；服务端若未返回 `Access-Control-Allow-Private-Network: true`，请求会被浏览器静默拦截。
2. **后台轮询争抢**：当 `WS /api/v1/device/ufw1` 处于 `RESOURCE_BEGIN .. RESOURCE_COMMIT` 事务期间，后台必须禁止插播 `SET_TAG` 或 `GET_STATUS` 轮询帧。
