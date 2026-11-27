---
status: active
spec_version: 1.0
applies_to: [peekbit-spec, peekbit-studio, peekbit-daemon, firmware]
last_verified: 2026-11-28
---

# 二进制资源与打包格式规范

> `SFNT v2`、`SGPK v3` 与 `.ufs2` 为 `active`（已上板验证）；`.pbtheme` v1 与音效 JSON 为 `draft`。本项目无历史包袱，不支持旧 `.nvtheme` 或明文 `.ufw`。

---

## 1. `SFNT v2` — 双槽自定义时钟数字字库 [`status: active`]

- **用途**：存放时钟主数字 `0–9` 的 `52×82` 1bpp 点阵（schema 2）。
- **单包固定长度**：**`5,740 B`**。
- **Flash 存储（`bar-279`）**：2 个独立 `8 KiB` A/B 防掉电槽位（`0x08057000/9000` 对应皮肤 2 / 槽 0；`0x0805B000/D000` 对应皮肤 3 / 槽 1）。
- **传输协议**：`UFW1` `kind=2`（`0x70–0x77`），分块上限 `248 B`，按长度 `5740` + `CRC32C` 校验。

---

## 2. `SGPK v3` — 32 槽统一媒体资源包 [`status: active`]

- **Flash 分区（`bar-279`）**：`96 KiB`（`0x0803F000–0x08056FFF`）；Page 0（`256 B`）为 Flash 头，正文上限 **`98,048 B`**。
- **容量与画幅**：
  - 槽位：最多 `32` 槽（`slot_index 0..31`），固定映射至 `wire_id` `0x03000001..0x03000020` 与目录句柄 `0x80..0x9F`。
  - 尺寸：`125×91`（4bpp 紧凑打包每行 `63 B`，单帧裸数据 `5,733 B`）。
  - 限制：单槽 `1..64` 帧，整包总帧数上限 `255`；静态图即 1 帧 GIF（`fps=0`），动态 GIF 支持每槽独立 `1..20 fps`。
- **正文二进制布局（小端 LE）**：
  1. **目录头（`8 B`）**
  2. **槽目录项（`12 B × slot_count`）**：`slot_index (0..31)`、`frame_count (1..64)`、`fps (0 或 1..20)`、调色板偏移、首帧索引。
  3. **帧描述符（`8 B × total_frames`）**：数据偏移、编码字节数、编码方式（`0 = RAW_4BPP`，`1 = ROW_RLE_4BPP`）。
  4. **调色板区**：每槽独立 `32 B`（`16 × u16` RGB565）。
  5. **帧载荷区**：
     - `ROW_RLE_4BPP`：`182 B` 行偏移表（`uint16_t[91]`）+ 单字节游程指令 `(color_idx << 4) | (run_len - 1)`，每行累加像素恰为 `125 px`。
     - 自动回退：若压缩后体积 >= `5,733 B`，自动回退存储 `RAW_4BPP`。

---

## 3. `.ufs2` — 签名加密固件升级包 [`status: active`]

> **正式用户端边界**：`peekbit-studio` 与 `peekbit-daemon` 仅作为 `.ufs2` 消费端（校验格式与执行刷入），不包含私钥签名、AES 加密打包、Bootloader 密钥注入或明文 `.ufw` 支持。

- **包头清单（`144 B` 小端）**：
  - `0..79`（`80 B`）：`magic("UFS2")`、`series:u32`、`hardware:u32`、`layout:u32`、`securityVer:u32`、`buildVer:u32`、`minBootVer:u32`、`imageLen:u32`、`keyId:u32`、`nonce:8B`、`imageSha256:32B`、`declaredImageLimit:u32`（`bar-279` 允许 `0` 或 `225280`；`mini-169` 为 `122880`）。
  - `80..143`（`64 B`）：对前 `80 B` 的 ECDSA P-256 / SHA-256 签名（大端定长 `r || s` P1363）。
- **正文**：每条由 `1024 B` AES-128-GCM 密文 + `16 B` 认证标签组成（`WRITE` 偏移按密文+标签合计计数，单次分片不得跨越 `1040 B` 记录边界）。
- **软件预检 vs Bootloader 兜底**：
  - 应用模式或可确定型号时，上位机按 `(boardId, maxAppBytes, series, keyId)` 预检并匹配固件。
  - 设备处于纯 Bootloader 恢复模式时，允许用户自由选择 `.ufs2` 发起恢复（提示推荐型号），由 Bootloader 硬件侧验签、`series`/`keyId`/`layout` 与容量门控提供最终安全兜底。

---

## 4. `.pbtheme` v1 — PeekBit 纯语义主题包格式 [`status: draft`]

统一纯语义 JSON 容器（`camelCase`），**禁止包含 `0x3F`/`0x5B` 256 B 原始 Flash 二进制镜像**，确保主题包跨固件版本与跨硬件板卡（如 `bar-279` / `mini-169`）可移植；也不兼容旧 `.nvtheme` 或 `228 B` 设置记录。应用主题时由 `peekbit-studio` / `peekbit-daemon` 解析语义字段并映射为目标板卡对应 UFW1 命令（`0x38`、`0x3A`、`0x3C`、`0x51`、`0x53`、`0x55`、`0x59` 等写配置，Agent 状态配色改由 `0x60 STATUS_SET` TLV 随态下发）：
- **必填字段**：
  - `schemaVersion`：固定为 `1`
  - `targetBoards`：适用的目标硬件型号列表（如 `["bar-279"]`）
  - `title`：主题名称（非空字符串）
  - `clock`：语义化时钟配置对象（数字皮肤 `quantico`/`clean`/`custom1`/`custom2`、数字动画、默认色与逐元素颜色/渐变、卡片开关与背景色、`minuteFacePlan` 触发秒/时长/语义动作键列表）
  - `tags`：内置标签配色映射与默认启用标签组合
  - `statusStyle`：13 种 Agent 状态的运行期视觉主题描述（主标题纯色/渐变、提示条色、来源圆点与胶囊配色预设，由 `peekbit-daemon` 在 `0x60 STATUS_SET` TLV `0x02..0x05` 下发，不写片上 Flash）
  - `faceAppearance`：表情前景/眼/角标色与角标开关/位置（可选含各状态与各来源动作覆盖清单 `statusActions`）
  - `requiredActions`：`[{ key, requiredFeatures }]`（按语义动作键校验能力，自定义媒体槽额外校验 `resourceCrc`）
- **可选字段**：
  - `author`、`description`、`previewPng`（Base64 PNG 缩略图）
  - `brightness`（默认亮度/夜间分时亮度策略）、`audio`（开机提示音开关与关联音效预设引用）
  - `facePack`（Base64 `SGPK v3` 正文）、`fontPack`（Base64 `5740 B` 槽 0）、`fontPack2`（Base64 `5740 B` 槽 1）

---

## 5. 蜂鸣器音效预设 JSON [`status: draft`]

```json
{
  "schemaVersion": 1,
  "id": "px4_boot",
  "name": "飞控开机和弦",
  "source": "PX4 tone_alarm",
  "repeat": 1,
  "steps": [
    { "startHz": 523, "endHz": 0, "dutyPermille": 200, "durationMs": 85 }
  ]
}
```

校验约束：`1..16` 步、`repeat 1..5`、`startHz/endHz` 为 `0` 或 `20..20000`、`dutyPermille 0..500`、`durationMs 10..5000`、总时长 `<= 15000 ms`。
