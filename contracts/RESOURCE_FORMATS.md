---
status: active
spec_version: 1.0
applies_to: [peekbit-spec, peekbit-studio, peekbit-daemon, firmware]
last_verified: 2026-11-27
---

# 二进制资源与打包格式规范

> `SFNT v2`、`SGPK v3`、`.ufs2` 与 `.nvtheme` 为 `active`（已上板验证）；`.pbtheme` 扩展字段与蜂鸣器音效 JSON 为 `draft`。

---

## 1. `SFNT v2` — 双槽自定义时钟数字字库 [`status: active`]

- **用途**：存放时钟主数字 `0–9` 的 `52×82` 1bpp 点阵（schema 2 已移除闲置 `40×52` 侧数字）。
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

- **包头清单（`144 B` 小端）**：
  - `0..79`（`80 B`）：`magic("UFS2")`、`series:u32`、`hardware:u32`、`layout:u32`、`securityVer:u32`、`buildVer:u32`、`minBootVer:u32`、`imageLen:u32`、`keyId:u32`、`nonce:8B`、`imageSha256:32B`、`maxAppBytes:u32`（旧包为 `0`，新包填上限如 `225280` / `122880`）。
  - `80..143`（`64 B`）：对前 `80 B` 的 ECDSA P-256 / SHA-256 签名（大端定长 `r || s` P1363）。
- **正文**：每条由 `1024 B` AES-128-GCM 密文 + `16 B` 认证标签组成（`WRITE` 偏移按密文+标签合计计数，单次分片不得跨越 `1040 B` 记录边界）。

---

## 4. `.pbtheme` / `.nvtheme` — 主题包格式 [`active` `.nvtheme` / `draft` `.pbtheme`]

JSON 容器，打包完整显示外观与可选自定义素材：
- **既有 `.nvtheme` 字段（必须保持兼容）**：
  - `schema`（`1`）、`sourceProfile`（`1=FRAMES`、`2=PROC`）、`settings`（Base64 编码的 `228 B` 或 `256 B` Domain 0 记录）、`extSettings`（可选 Base64 `256 B` Domain 1 `SGLX` 记录）、`requiredActions`（`[{id, key, features}]`）、`facePack`（可选 Base64 SGPK v3 正文）、`fontPack`（可选 Base64 `5740 B` 槽 0）、`fontPack2`（可选 Base64 `5740 B` 槽 1）。
- **`.pbtheme` 扩展字段（`draft`）**：可选 `boardId`（缺省按 `"bar-279"`）、`appId`、`title`、`author`、`previewPng`。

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
