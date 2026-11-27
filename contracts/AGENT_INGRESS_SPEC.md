---
status: draft
spec_version: 1.0
applies_to: [peekbit-spec, peekbit-daemon]
last_verified: 2026-11-28
---

# 外部状态与性能数据源接入规范（Agent Runtime 与 PC 监控）

> **设计边界**：`peekbit-daemon` 不自建 Agent Hook/Named Pipe 服务端，也不自研内核驱动级硬件采集器；所有 Agent 事实均由外部 `Agent_Status_Runtime` v0.3 提供，所有 PC 性能指标通过成熟外部软件接口接入。

---

## 1. Agent 状态源：`Agent_Status_Runtime` v0.3

### 1.1 连接发现与鉴权
- **默认发现目录**：`%APPDATA%\AgentStatusRuntime\private\connection.json`（允许用户在 `daemon-config` 中覆盖 `runtimeDir`）。
- **发现文件结构**：`{ "url": "http://127.0.0.1:...", "token": "...", "pid": 1234, "epoch": "..." }`（单文件上限 `16 KiB`）。
- **安全约束**：
  - 只接受本机回环 `http://127.0.0.1` / `http://[::1]` 地址。
  - 所有请求必须携带请求头 `Authorization: Bearer <token>`，严禁将 `token` 写入日志、URL 或 UI。
  - `Agent_Status_Runtime` 拒绝非空 `Origin` 请求，因此浏览器端 `peekbit-studio` 不直接连入 Runtime，统一由 `peekbit-daemon` 消费并经 Local Bridge 向 Studio 暴露状态摘要。

### 1.2 订阅与断线恢复流程
1. 调用 `GET /v3/info` 校验 `schema == 3` 并记录当前 `epoch`。
2. 建立 `GET /v3/events` SSE 长连接：
   - 首帧 `event: ready` 建立原子边界（只订阅边界之后的新活动，不回放历史）。
   - 正常帧 `event: fact` 推送标准事实（`session.observed`、`input.observed`、`message.observed`、`tool.observed`、`approval.observed`、`lifecycle.observed`、`state.reported`、`source.health`）。
   - 每 15 s 接收注释心跳；若缓冲溢出收到 `event: gap`，清空本地活动轮次并等待后续新活动。
   - 若收到 `HTTP 401` 或 SSE 断开，重新读取 `connection.json`、比对 `epoch` 后重连退避重试。
- **隐私红线**：`Agent_Status_Runtime` 与 `peekbit-daemon` 均不得向设备 MCU 发送用户 Prompt、项目路径、工具入参或思考过程正文。

### 1.3 状态解释、设备映射与仲裁
- **状态解释**：`peekbit-daemon` 参考 `Agent_Status_Runtime` 标准解释策略（最新优先、同轮连续计时、文件消息静默推断、无进展保护超时与结束通知短暂保留后自动退出）将事实流解释为 PeekBit 展示状态（`working`、`waiting_confirmation`、`completed`、`failed`、`interrupted`、`unknown`、`waiting`）。
- **来源与视觉风格到设备 `STATUS_SET` v2 TLV 映射**（对齐 `UFW1` `0x60 STATUS_SET` v2，固件不内置商业品牌表亦不持久化状态配色，所有来源标签与视觉样式均按状态经 TLV `0x01..0x05` 实时下发：`0x01` 来源名、`0x02` 圆点色、`0x03` 胶囊底字色、`0x04` 提示条色、`0x05` 状态主字单/渐变色）：

| Runtime `agent` / `sourceId` | TLV `0x01 SOURCE_LABEL` | 推荐 TLV `0x02 DOT` | 设备显示标签 | 默认开关 |
|---|---|---|---|---|
| `codex` | `"Codex"` | 可选品牌色或省略 | `Codex` | 开启 |
| `claude` | `"Claude"` | 可选品牌色或省略 | `Claude` | 开启 |
| `cursor` | `"Cursor"` | 可选品牌色或省略 | `Cursor` | 开启 |
| `opencode` | `"OpenCode"` | 可选品牌色或省略 | `OpenCode` | 开启 |
| `deepseek` | `"DeepSeek"` | 可选品牌色或省略 | `DeepSeek` | 开启 |
| `pi` | `"Pi"` | 可选品牌色或省略 | `Pi` | 开启 |
| *(其他合法可打印 ASCII `sourceId`)* | 截断至 `1..16 B` 可打印 ASCII | 可选或省略 | 传入原文 | 开启 |
| *(无法转 ASCII / 明确匿名兜底)* | *(省略 TLV `0x01`)* | 可选或省略 | `SRC UNKNOWN` | 开启 |

- **仲裁与待机**：多会话并存时由 `peekbit-daemon` 执行优先级仲裁（`waiting_confirmation` > `working` > 最近终态），按 `0x20 GET_CAPS`（偏移 `30..39`）返回的限额与间隔续期设备租约；各状态 `maxDisplaySeconds`（`0` 不限时或 `1..3600 s`）仅在新状态到达时重置，不被租约续期延长。无活动会话且配置了 `standby` 序列时发送 `state=9 STANDBY`（不携带任何 TLV、`agent_instance_id=0`）。

---

## 2. PC 性能数据源：外部成熟监控软件适配器

`peekbit-daemon` 不自带内核驱动（零 `WinRing0` / 零杀软拦截风险），通过 `IHardwareMetricsAdapter` 按配置周期采集指标（默认 `2000 ms` 面向标签推送，未来 `hw-monitor` 固件支持 `500–1000 ms`）：

1. **`librehardwaremonitor-http`（首选免费开源方案）**：
   - 用户安装运行 LibreHardwareMonitor 并开启 `Options → Remote Web Server → Run`。
   - Daemon 默认拉取 `http://127.0.0.1:8085/data.json`（可自定义地址与端口），按传感器节点路径/名称提取 CPU 占用、CPU 温度、GPU 占用、GPU 温度与内存占用。
2. **`aida64-shm`（AIDA64 共享内存）**：
   - 用户在 AIDA64 开启「设置 → 外部程序 → 启用共享内存」。
   - Daemon 只读打开 Windows 全局共享内存 `AIDA64_SensorValues` 解析 XML 传感器项。
3. **`custom-json-http`（通用本地 JSON 接口）**：
   - 面向 HWiNFO / Afterburner 桥接工具或用户自建本地脚本，配置 `endpointUrl` 与 JSONPath 字段映射。
4. **`none`（关闭）**：不采集 PC 硬件传感器，仅保留系统内置网卡 IP / 上下行网速与用户启用标签。

- **优雅降级**：外部监测软件未启动、共享内存不存在或 HTTP 超时（单次请求上限 `1000 ms`）时，Daemon 仅记录轻量状态并保持设备其余标签与连接正常工作，严禁弹出阻塞错误或影响启动。
- **用户引导边界**：`peekbit-studio`「联动」页与 `peekbit-daemon` 设置页提供一键检测按钮与图文设置步骤。

---

## Gotchas（踩坑记录）

1. **浏览器不可直连 `Agent_Status_Runtime`**：Runtime 主动拒绝所有非空 `Origin` 的浏览器请求；`peekbit-studio` 必须经由 `peekbit-daemon`（Local Bridge）获取 Agent 状态，不可尝试在前端 `fetch` Runtime 端口。
2. **Epoch 变更与进程残留**：Runtime 每次重启都会生成新 `epoch` 并原子覆写 `connection.json`；发现文件存在不代表旧进程存活，重连前须同时核对连接可达性与 `/v3/info` 的 `epoch`。
