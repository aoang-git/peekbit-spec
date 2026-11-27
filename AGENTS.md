# AGENTS.md — peekbit-spec

`peekbit-spec` 负责维护 PeekBit 全项目的跨仓契约、板卡清单、Schema 与黄金测试向量。请保持本文件精简（不超过 120 行）。

**本项目暂未正式发布，无老用户，效率/功能易用性的考虑优先于兼容性，注意到的细节可以在任何时候提出修改建议，不需要因为历史包袱而选择补丁方式实现——这个要求只要存在则有效**

## 边界规则

### Always（必做）

- 面向用户的解释性内容（`README.md`、`AGENTS.md`、规格与契约文档、代码注释及报错提示）统一使用中文；代码标识符、协议字段名、JSON 键、YAML frontmatter 键与命令字保持英文。
- `contracts/` 下每份文档顶部必须包含 4 行 YAML frontmatter（`status`、`spec_version`、`applies_to`、`last_verified`）。
- 凡修改二进制偏移、帧格式或 JSON 字段，必须在同一次改动中同步更新 `vectors/PROTOCOL_VECTORS.json` 与对应 `schemas/*.schema.json`。
- 尚未实现的计划性能力必须明确标注 `status: draft`，严禁把规划接口写成 `active`。
- 在对应契约的 `## Gotchas` 小节沉淀真实硬件/协议踩坑与一句话原因。

### Ask First（改动前先确认）

- 对任何已处于 `active` 状态的二进制布局、UFW1 操作码、Flash 分区边界或本地桥接接口做破坏性调整。
- 新增 `boardId` / `appId` 命名空间，或修改 `.ufs2` / `.pbtheme` 安全校验约束。

### Never（严禁）

- 将 `peekbit-spec` 的契约正文复制到 `peekbit-studio` 或 `peekbit-daemon`。
- 在本仓库存放业务源码、构建产物、Bootloader 镜像、签名私钥或敏感凭据。
- 未经标准算法（`CRC32C` 多项式 `0x82F63B78` + COBS）核验而手编或杜撰测试向量。

## 校验命令

- JSON 语法与向量检查（PowerShell）：
  - `Get-ChildItem -Recurse -Include *.json | ForEach-Object { Get-Content $_.FullName -Raw | ConvertFrom-Json | Out-Null }`
- Schema 与测试向量联合校验器：`TBD`（CI 工具链选型确定后接入）。

## 按需阅读索引（仅在触及对应领域时读取）

- 硬件板卡与 Flash 分区 -> `contracts/HARDWARE_BOARDS.md` 与 `boards/*.json`
- USB CDC / UFW1 与 UFS2 协议 -> `contracts/UFW1_PROTOCOL.md`
- 二进制资源包（`SFNT v2`、`SGPK v3`、`.ufs2`、`.pbtheme`、音效 JSON） -> `contracts/RESOURCE_FORMATS.md`
- Studio <-> Daemon 本地桥接接口 -> `contracts/LOCAL_BRIDGE_API.md`
- 外部 Agent Runtime 与 PC 监控接入规范 -> `contracts/AGENT_INGRESS_SPEC.md`
- 跨仓开发与版本演进规范 -> `docs/DEV_STANDARDS.md`
- 架构决策日志（ADR） -> `docs/DECISIONS.md`
