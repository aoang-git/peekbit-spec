# STATUS.md — peekbit-spec

> 本文件保持精简（不超过 80 行）；已完成的历史阶段归档至 `docs/archive/`。

## 当前基线（2026-12-06）

- **规范版本**：`v1.0-rc1`（Step 1 契约瘦身与选型封板完成）
- **仓库状态**：已冻结技术选型（`Daemon: Rust + Tauri v2（ADR-013；v0.1.4 已发布）`、`Studio: React 19 + Vite 纯静态 SPA + Tailwind v4 + shadcn/ui`、`Cloud: Node.js 22 + Hono + SQLite`），清理所有历史包袱（移除 `.nvtheme`/`.ufw`/Named Pipe），完成 **Agent Group v2** 全量收口（`0x60 STATUS_SET` `22B+TLV` 直通 260 B 落地 `0x01` 标签 / `0x02` 圆点 / `0x03` 胶囊 / `0x04` 提示条 / `0x05` 状态字单与渐变、`0x21 GET_STATUS` v2 含 `wire_id` + 标签 + `style_flags[4:0]`、`0x20 GET_CAPS` 40 B、`features=0x00003FFF`、Domain 0 升至 `schema 13` 并永久移除旧 `0x3D/0x3E`、纯语义 `.pbtheme` v1），`bar-279` 已完成全量上板验收（含 `schema 12→13` 原配置无感迁移、恢复默认重置、以及 TLV `0x01..0x05` 全部视觉控制项）。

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

## 当前收口

1. `peekbit-studio` 本地端收尾已完成：自定义标签（`0x5C/0x5D`）与蜂鸣器调音台（`0x57 BUZZER_PLAY` + Web Audio 试听）已实机验收；Bootloader 30 s `ENTER_BOOT` 等待窗、`HELLO` 会话锁定与屏显倒计时/进度条已在固件端完成（`PY32F403TFT225@2d07833`）。
2. `peekbit-daemon` 已完成 `Rust + Tauri v2` 工程落地（ADR-013），并于 2026-12-06 发布 v0.1.4；发布链路见 `docs/RELEASE_AND_UPDATE.md`。
3. 收口 CI/CD 待办：`peekbit-cloud` 换钥后首次 `workflow_dispatch` 验证、`public-dist` 静态资源同步自动化、服务器旧版本保留策略。
