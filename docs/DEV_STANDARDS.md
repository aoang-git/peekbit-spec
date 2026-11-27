---
status: active
spec_version: 1.0
applies_to: [peekbit-spec, peekbit-studio, peekbit-daemon]
last_verified: 2026-11-27
---

# 跨仓库开发规范

## 1. 语言使用规范
- **面向用户的解释性内容统一使用中文**：包括 `README.md`、`AGENTS.md`、`SPEC.md`、`STATUS.md`、契约与设计文档、代码注释、UI 文案及面向用户的错误提示。
- **保持英文的要素**：代码标识符（类、函数、变量名）、协议字段名、JSON 键名、YAML frontmatter 键（`status`/`spec_version` 等）、命令字与标准枚举值。

## 2. 多硬件与多固件抽象规范
- 禁止在功能页、预览或数据管线代码中硬编码屏幕分辨率（`428`、`142`、`280`、`240`）、芯片名（`NV3007`、`ST7789`）或 Flash 上限（`225280`、`122880`）。
- 必须通过 `boardId` 从 `BoardRegistry` 获取物理参数，并通过 `caps` 能力位门控功能（禁止解析固件版本号字符串做条件判断）。

## 3. 二进制与配置 Schema 演进规范
- `UFW1`、`UFS2`、`SFNT`、`SGPK` 及 Flash 设置记录中的所有多字节整数统一使用**小端字节序（LE）**。
- 校验统一使用 **CRC32C**（反射多项式 `0x82F63B78`，初值与末异或 `0xFFFFFFFF`，`"123456789"` 校验值为 `0xE3069283`）。
- JSON 配置文件统一使用 `camelCase` 并携带 `schemaVersion`；旧字段不改变语义，新增字段只追加或升 Schema 并提供无损迁移。

## 4. 护栏工程与可执行契约（Harness Engineering）
- **黄金测试向量**：任何语言的 COBS、CRC32C、UFW1 组帧、Domain 0/1、SFNT v2 与 SGPK v3 实现，必须通过 `vectors/PROTOCOL_VECTORS.json` 自动化测试。
- **Schema 校验**：配置与清单读写必须通过 `schemas/*.schema.json` 校验。
- **工具替代口头规范**：缩进、代码风格、未使用变量、类型严格性等交给 Linter / Formatter / 编译器检查（`strict` TS、`.editorconfig`、`clippy -D warnings`），不堆入 `AGENTS.md`。
- **架构守卫**：通过脚本/CI 自动拦截 `boards/` 之外的硬编码硬件常量。

## 5. 提交与文档卫生
- 提交信息统一使用 Conventional Commits（`feat:`、`fix:`、`spec:`、`docs:`、`test:`、`chore:`）。
- 根目录 `STATUS.md` 严控在 80 行以内，已完成里程碑定期归档至 `docs/archive/`。
- 遇到真实硬件或浏览器兼容性陷阱时，及时写入对应文档的 `## Gotchas`。
