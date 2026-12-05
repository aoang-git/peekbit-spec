# peekbit-spec

PeekBit 跨仓库契约的唯一真源，集中维护硬件板卡清单、二进制资源格式、协议规范、JSON Schema 与黄金测试向量。

## 目录结构

- `boards/` — 机器可读硬件板卡清单（`bar-279.json`、`mini-169.json`）
- `contracts/` — 硬件板卡、UFW1/UFS2 协议、资源格式、本地桥接与外部数据源接入规范
- `schemas/` — 供运行时与 CI 自动校验的 JSON Schema（Draft 2020-12）
- `vectors/` — 跨语言黄金测试向量（`PROTOCOL_VECTORS.json`）
- `docs/` — 架构决策记录（`DECISIONS.md`）、发布与更新分发手册（`RELEASE_AND_UPDATE.md`）、跨仓开发规范（`DEV_STANDARDS.md`）与历史归档（`archive/`）

## 跨仓引用方式

- `peekbit-studio`、`peekbit-daemon` 与嵌入式固件仓均以 `peekbit-spec` 的契约版本号为准，禁止在各代码仓复制协议正文。
- 发生破坏性或字段级变更时，须同步更新契约文档、Schema 与 `PROTOCOL_VECTORS.json`。
- 上游嵌入式固件参考仓库本地路径：`C:\Users\renxi\OneDrive\文档\GitHub\PY32F403TFT225`（协议与屏幕渲染真源参考）。
