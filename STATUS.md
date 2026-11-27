# STATUS.md — peekbit-spec

> 本文件保持精简（不超过 80 行）；已完成的历史阶段归档至 `docs/archive/`。

## 当前基线（2026-11-27）

- **规范版本**：`v1.0-draft`
- **仓库状态**：已完成目录骨架、治理文档、核心契约、JSON Schema 及黄金测试向量的初始化迁移（基于 `PY32F403TFT225` 已上板验证的 NV3007/UFS2 基线）。

## 契约就绪度

| 文档 | 状态 | 说明 |
|---|---|---|
| `contracts/HARDWARE_BOARDS.md` | `active` (`bar-279`) / `draft` (`mini-169`) | `bar-279` 分区与引脚已验证；`mini-169` 沿用 `Pixel_KeyNode` 硬件边界 |
| `contracts/UFW1_PROTOCOL.md` | `active` (核心层 + `App 0x01`) / `draft` (`App 0x02`) | 覆盖 `0x01–0x0B`、`0x20–0x26`、`0x30–0x77` 及 `hw-monitor` 草案 |
| `contracts/RESOURCE_FORMATS.md` | `active` (`SFNT v2`/`SGPK v3`/`.ufs2`/`.nvtheme`) / `draft` (`.pbtheme`/音效 JSON) | 二进制格式与已验证固件头文件一致 |
| `contracts/LOCAL_BRIDGE_API.md` | `draft` | `127.0.0.1:17307` HTTP + WS 本地桥接契约 |
| `contracts/AGENT_INGRESS_SPEC.md` | `active` (Named Pipe) / `draft` (HTTP) | 兼容既有 `SglAgentStatusHost.Ingress.v1` |
| `vectors/PROTOCOL_VECTORS.json` | `active` | CRC32C 基准值 + 9 条实测线缆帧 |
| `schemas/*.schema.json` | `draft` | 板卡清单、后台配置、Agent 上报 Schema |

## 下一步

1. 复核 `LOCAL_BRIDGE_API.md` 与 `HARDWARE_BOARDS.md`（确认 `mini-169` 外设细节）。
2. 拍板 `peekbit-daemon` 开发语言（`.NET 10` vs `Rust`）与 `peekbit-studio` 前端框架（`Vue 3` vs `React`）。
3. 接入 CI 自动校验 Schema 与测试向量。
