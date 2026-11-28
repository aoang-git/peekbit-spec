# STATUS.md — peekbit-spec

> 本文件保持精简（不超过 80 行）；已完成的历史阶段归档至 `docs/archive/`。

## 当前基线（2026-11-28）

- **规范版本**：`v1.0-rc1`（Step 1 契约瘦身与选型封板完成）
- **仓库状态**：已冻结技术选型（`Daemon: C# / .NET 10`、`Studio: React 19 + Vite 纯静态 SPA + Tailwind v4 + shadcn/ui`），清理所有历史包袱（移除 `.nvtheme`/`.ufw`/Named Pipe），完成 **Agent Group v2** 全量收口（`0x60 STATUS_SET` `22B+TLV` 直通 260 B 落地 `0x01` 标签 / `0x02` 圆点 / `0x03` 胶囊 / `0x04` 提示条 / `0x05` 状态字单与渐变、`0x21 GET_STATUS` v2 含 `wire_id` + 标签 + `style_flags[4:0]`、`0x20 GET_CAPS` 40 B、`features=0x00003FFF`、Domain 0 升至 `schema 13` 并永久移除旧 `0x3D/0x3E`、纯语义 `.pbtheme` v1），`bar-279` 已完成全量上板验收（含 `schema 12→13` 原配置无感迁移、恢复默认重置、以及 TLV `0x01..0x05` 全部视觉控制项）。

## 契约就绪度

| 文档 | 状态 | 说明 |
|---|---|---|
| `contracts/HARDWARE_BOARDS.md` | `active` (`bar-279`) / `draft` (`mini-169`) | 已补全 USB VID/PID、WRP Bootloader 边界与救砖自由刷入规则 |
| `boards/bar-279.json` / `mini-169.json` | `active` / `draft` | 通过 `board-manifest.schema.json` 校验的机器可读板卡清单 |
| `contracts/UFW1_PROTOCOL.md` | `active` (核心层 + `App 0x01`) / `draft` (`App 0x02`) | 覆盖 `0x01–0x0B`、`0x20–0x77`（含 Agent Group v2 TLV `0x01..0x05`、`schema 13`，已移除 `0x3D/0x3E`）、`hw-monitor` 草案 |
| `contracts/RESOURCE_FORMATS.md` | `active` (`SFNT v2`/`SGPK v3`/`.ufs2`) / `draft` (`.pbtheme`/音效) | 纯语义 `.pbtheme` v1（禁裸 Flash 镜像），Agent 样式按 `0x60 TLV` 运行期下发 |
| `contracts/LOCAL_BRIDGE_API.md` | `draft` | `127.0.0.1:17307` HTTP + WS 封装、配对令牌与双模式刷机规范 |
| `contracts/AGENT_INGRESS_SPEC.md` | `draft` | 对接 `Agent_Status_Runtime` v0.3 SSE 与 LHM/AIDA64 外部适配器 |
| `vectors/PROTOCOL_VECTORS.json` | `active` | CRC32C 基准值 + 11 条实测线缆帧（含 v2 TLV `seq=9` 与五 TLV 满载 `seq=10`） |
| `schemas/*.schema.json` | `draft` | `board-manifest` 与 `daemon-config` Schema（已移除旧 `agent-report`） |

## 下一步

1. 完成 `peekbit-studio` 本地端收尾（本地 `.ufs2` 实机烧录验收 + Web Serial 自动重连 + 蜂鸣器/自定义标签测试小工具）。
2. **近期固件优化计划（Bootloader）**：区分「普通通电启动（维持 2 s 快速进 App）」与「App 收到 `0x04 ENTER_BOOT` 软复位进入 Bootloader（将等待窗口延长至 15~30 s 或常驻等待直至收到烧录指令/重新上电）」，解决新电脑首次在 Web Serial 手动授权 `36B7:FF11` 时 2 s 窗口过短的问题。
3. 启动 `peekbit-daemon`（.NET 10）M1 工程落地。
4. **远期协议/固件扩展需求记录**：支持离线持久化自定义显示内容标签（掉电保存于设备 Flash，使离线模式除日期/星期/农历外也能显示用户自定义文字标签）。
