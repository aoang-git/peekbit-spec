---
status: active
spec_version: 1.0
applies_to: [peekbit-spec, peekbit-studio, peekbit-daemon, firmware]
last_verified: 2026-12-03
---

# UFW1 与 UFS2 串口通信协议

> **状态说明**：第一层（公共核心层）与第二层 `App 0x01: Clock & Agent` 为 `active`（已在 `bar-279` 上板验证）；第二层 `App 0x02: Hardware Monitor` 为 `draft`（规划草案）。

## 1. 组帧、校验与会话规则

- **字节序**：所有多字节整数统一为小端（LE）。
- **CRC32C**：反射多项式 `0x82F63B78`，初值 `0xFFFFFFFF`，末异或 `0xFFFFFFFF`（`"123456789"` 校验值为 `0xE3069283`）。
- **原始帧格式**：`magic[4]="UFW1"`、`cmd:u8`、`seq:u16`、`length:u16`、`payload[0..260]`、`crc32c:u32`（覆盖 `magic..payload`）。
- **线缆编码**：对原始帧做 COBS 编码后追加 `0x00` 结束符。响应帧回显 `seq`，命令字节置位 `cmd | 0x80`，载荷首字节 `payload[0] = status`。
- **会话生命周期**：按 `HELLO(4B nonce) -> GET_CAPS -> GET_FACE_CATALOG`（按需）握手。序号 `u16` 递增并允许回绕。同一串口同一时刻只允许一个在途请求。半帧 `2 s` 超时丢弃；USB 应用会话无通信 `10 s` 超时失效。
- **外层状态码**：`0` 成功、`1` 参数或序号错误、`2` 忙、`3` 存储错误、`4` 会话无效/已过期、`5` 不支持。
- **业务回执载荷**：成功通常为 `[0, state, 0, 0]`（`state`：`0` 普通、`1` 新建、`2` 续约、`3` 替换、`4` 清除、`5` 日期触发、`6` 日期取消）。业务错误外层返回 `1`，数据 `[1, 1, detail:u16]`（`detail`：`1` 版本、`2` 长度、`5` 命令、`8` 参数、`9` 租约、`10` 状态过期、`11` 状态冲突、`12` RTC、`14` 忙、`15` 存储、`16` 存储格式）。

---

## 2. 第一层 — 公共核心层（所有 PeekBit 固件与 Bootloader）[`status: active`]

### 2.1 Bootloader 与 UFS2 签名升级（`0x01–0x0B`）
| 操作码 | 名称 | 请求载荷 | 成功数据（不含 `status`） |
|---|---|---|---|
| `0x01` | `HELLO` | `4 B` 随机会话 nonce | `50 B` 信息（`role`：`0=Bootloader, 1=App`、`valid`、`12B UID`、`product:u32`、`hardware:u32`、`fwVer:u32`、`appBase:u32`、`appCapacity:u32`、`reservedCrc:u32`、`bootVer:u32`、`layout:u32`、`installedAppVer:u32`） |
| `0x02` | `INFO` | 空 | `50 B` 只读信息 |
| `0x03` | `TAKEOVER` | 空 | 空（仅 Bootloader） |
| `0x04` | `ENTER_BOOT` | 空 | 空（仅应用层；写入保留 RAM `SGL_UFW_TRACE_ENTER_BOOT` 标志并复位进入 Bootloader，触发 30 s 等待窗口） |
| `0x05` | `BEGIN` | `64 B` UFW 头或 `144 B` UFS2 清单（正式商用端仅发 `144 B` UFS2 清单） | 空（须先执行 `TAKEOVER`） |
| `0x06` | `WRITE` | `offset:u32 + 1..256 B`（UFS2 密文+标签分片不得跨 `1024 B + 16 B` 记录边界） | `nextOffset:u32` |
| `0x07` | `COMMIT` | 空 | 空；随后校验 SHA-256 与签名并跳转应用 |
| `0x08` | `ABORT` | 空 | 空 |
| `0x09` | `RUN_APP` | 空 | 空（仅已安装镜像有效时允许） |
| `0x0A` | `STARTUP_DIAG` | 空 | `12 B`：`phase:u32`（`5`=主循环）、`error:u32`（`0`=正常）、`resetFlags:u32` |
| `0x0B` | `UFS2_INFO` | 空 | `12 B`：`magic("UFS2")`、`series:u32`、`keyId:u32` |

### 2.2 应用基础查询与校时（`0x20–0x26`、`0x30`）
| 操作码 | 名称 | 请求 | 成功数据 |
|---|---|---|---|
| `0x20` | `GET_CAPS` | 空 | `40 B`：`version:u8=1, profile:u8 (1=FRAMES,2=PROC), width:u16, height:u16, max_payload:u16, minute_limit:u8, playlist_limit:u8, catalog_gen:u32, clock_ver:u8, face_ver:u8, agent_ver:u8=2, resource_ver:u8=2, features:u32, face_slot_bytes:u32, font_slot_bytes:u32, lease_min_ms:u16, lease_max_ms:u16, lease_default_ms:u16, renew_default_ms:u16, status_mask:u16` |
| `0x21` | `GET_STATUS` | 空 | `32 + label_len B`（v2）：布局、租约活动、状态、置信度各 u8，`face_wire_id:u32`，epoch/状态/Agent 实例/经过秒数/剩余租约 ms 各 u32，最后错误 u16，`style_flags:u8`（bit0..6=`label`/`dot`/`chip`/`bar`/`text`/`title`/`chips`）、`label_len:u8 (0..16)` 及当前 `label_utf8` |
| `0x22` | `PERSISTENCE_CRC` | `start:u8`（`1` 启动，`0` 轮询） | `ready:u8, crc:u32`（覆盖持久区如 `0x0803F000–0x0805F7FF`） |
| `0x23` | `GET_DIAG` | 空 | `84 B`：应用、USB 与 Agent 诊断计数 |
| `0x25` | `PING` | 空 | `4 B` 普通回执 |
| `0x26` | `GET_DISPLAY_STATS` | 空 | `7×u32`：完成批次、峰值栅格/提交/间隔周期、提交错误、DMA 超时、核频 Hz |
| `0x30` | `SET_TIME` | `8 B`：`year-2000, month, day, weekday(1..7), hour, min, sec, 0` | `4 B` 普通回执 |

*(注：旧 `0x24 GET_STATUS_LIMITS` 已移除并合入 `0x20 GET_CAPS` 偏移 `30..39`。)*

---

## 3. 第二层 — `App 0x01: Clock & Agent`（`bar-279`）[`status: active`]

- **`GET_CAPS.features` 能力位（`0x0000FFFF`）**：
  - `bit 0..4`：时钟、动作、Agent、资源、主题设置
  - `bit 5`：反显数字卡片模式（`0x50/0x51`；开启时 Agent 右侧胶囊左缘自动对齐 `x=153`）
  - `bit 6`：底部自定义 UTF-8/ASCII 标签槽 `9..13`（`0x33` `type=0x10/0x11`）
  - `bit 7`：内置标签持久化配色（`0x52/0x53`）
  - `bit 8`：硬件 PWM 调光与夜间分时亮度（`0x54–0x56`）
  - `bit 9`：无源蜂鸣器音序/扫频执行（`0x57`）
  - `bit 10`：Domain 1 表情外观/启动音持久化与一键恢复默认（`0x58–0x5A`）
  - `bit 11`：SGPK v3 统一媒体槽 + SFNT v2 双槽字库 + 248 B 高速分块 + 分离式 `wire_id`（`0x01/0x02/0x03`，句柄 `0x80–0x9F`）
  - `bit 12`：纯自定义短 UTF-8/ASCII 来源标签与单一 `SRC UNKNOWN` 兜底（无硬编码品牌枚举）
  - `bit 13`：Agent Group v2（`0x60 STATUS_SET` `22B+4*count` + TLV 扩展、`0x21 GET_STATUS` v2 完整 `wire_id`+标签、`0x20 GET_CAPS` 40 B 聚合限额）
  - `bit 14`：2 个离线持久化自定义标签（`0x5C GET_PERSIST_TAGS` / `0x5D SET_PERSIST_TAGS`，Domain 1 schema 2，标签 ID `14/15` + `offline_local_mask` bit 0..2）
  - `bit 15`：扩展内置 UTF-8 字库与对外字库查询（`0x5E GET_FONT_CHARSET`，`g_nv_label18` 205 字 / `g_nv_status32` 154 字）、在线/离线标签放开 BMP UTF-8、Agent `0x60` 支持 `TLV 0x07 STATUS_TITLE` 与 `TLV 0x08 STATUS_CHIPS`
- **时钟、标签、亮度、蜂鸣器与 Domain 0/1 设置**：
  - `0x32 SET_HOME`、`0x33 SET_TAG`（支持合法 BMP UTF-8）、`0x34 GET_UI_CAPS`（15 项，含持久自定义标签 `14/15` `type=0x12`）、`0x35 GET_CLOCK_ANIM_CAPS`、`0x36 SET_CLOCK_ANIM`
  - `0x37/0x38 GET/SET_DEVICE_SETTINGS`、`0x39/0x3A GET/SET_MINUTE_FACE_PLAN`、`0x3B/0x3C GET/SET_CLOCK_COLOR_PROFILE`（旧 `0x31 DATE_CAROUSEL`、`0x3D/0x3E`、`0x3F THEME_SETTINGS` 与 `0x5B EXT_SETTINGS` 已全部移除）
  - `0x50/0x51 GET/SET_CLOCK_STYLE`、`0x52/0x53 GET/SET_TAG_COLOR_PROFILE`、`0x54/0x55 GET/SET_BRIGHTNESS`、`0x56 SET_BRIGHTNESS_PREVIEW`（仅改 RAM，15 s 自动过期）
  - `0x57 BUZZER_PLAY`（`repeat:u8 1..5, count:u8 0..16`，每步 `8 B` `(start_hz, end_hz, duty_permille, duration_ms)`；`count=0` 立即静音；累计上限 15 s）
  - `0x58/0x59 GET/SET_FACE_EXT`（Domain 1 `SGLX` schema 2）、`0x5A FACTORY_RESET`（原子重置 Domain 0+1，保留 SFNT/SGPK）
  - `0x5C GET_PERSIST_TAGS`（`102 B`：`schema:u8=1, storage_status:u8, generation:u32, offline_local_mask:u8, slot_count:u8=2` + 2×47 B `(enabled:u8, bg_rgb565:u16, fg_rgb565:u16, text_len:u8, text_utf8[40], reserved:u8)`）、`0x5D SET_PERSIST_TAGS`（`9 + text_len` B：支持合法 BMP UTF-8，按单槽或 `slot_index=0xFF` 仅改 mask 保存，写入 Domain 1 并立即刷新页脚）
  - `0x5E GET_FONT_CHARSET`（请求 `3 B`：`font_id:u8 (0=g_nv_label18, 1=g_nv_status32), start_index:u16 LE`；响应 `8 + 2*returned B`：`font_id:u8, height:u8, flags:u8 (bit0=完整ASCII, bit1=仅列>=0x80码点), returned:u8, list_total:u16 LE, next_index:u16 LE (0xFFFF=结束), codepoints[returned]:u16 LE`）
- **表情与 Agent 控制（`0x40–0x4A`、`0x60–0x61`）**：
  - `0x40 GET_FACE_CAPS`、`0x41 GET_FACE_CATALOG`、`0x42 GET_PLAYBACK`、`0x43 FACE_PLAY(id:u32)`
  - `0x44–0x49 PLAYLIST_*`、`0x4A SET_APPEARANCE`
  - `0x60 STATUS_SET`（v2，直通 260 B 路径：`22 B` 核心头 + `4*count B` `u32` 动作 ID + TLV 扩展区：`0x01 SOURCE_LABEL 1..16 B UTF-8` 缺省兜底 `SRC UNKNOWN`、`0x02 SOURCE_DOT u16 RGB565`、`0x03 CHIP_STYLE bg+fg 4 B RGB565`、`0x04 STATUS_BAR bar:u16+effect:u8(0)+param:u8(0)`、`0x05 STATUS_TEXT top+bottom 4 B RGB565`、预留 `0x06`、`0x07 STATUS_TITLE 1..24 B UTF-8` 自定义主状态标题、`0x08 STATUS_CHIPS` `count:u8(1..3) + count × (icon_kind:u8(0无/1圆点/2时钟), bg:u16, fg:u16, accent:u16, text_len:u8(1..28), text_utf8[])`、`0x80..0xFF` 可选跳过；未传 `0x07/0x08` 时兼容回退既有默认文案与本地计时）、`0x61 STATUS_CLEAR`
- **资源包读写（`0x70–0x77`，`kind=1` SGPK v3 / `kind=2` SFNT v2，分块上限 `248 B`）**：
  - `0x70 RESOURCE_INFO`、`0x71 RESOURCE_BEGIN`、`0x72 RESOURCE_WRITE`、`0x73 RESOURCE_COMMIT`、`0x74 RESOURCE_ABORT`、`0x75 RESOURCE_READ`、`0x76 RESOURCE_CLEAR`、`0x77 RESOURCE_PENDING`

---

## 4. 第二层 — `App 0x02: Hardware Monitor` [`status: draft`]

规划中的专用硬件监控固件（`appId: "hw-monitor"`）：
- 复用第一层公共核心（`0x01–0x0B`、`0x20–0x26`、`0x30`）以及亮度控制（`0x54–0x56`）、蜂鸣器（`0x57`）与恢复默认（`0x5A`）。
- 预留操作码区间 `0x80–0x8F`（尚未实现）：
  - `0x80 HWMON_PUSH`：高频（`1–2 Hz`）紧凑二进制遥测快照（CPU%、CPU°C、GPU%、GPU°C、RAM%、VRAM%、上下行网速、TTL ms）。
  - `0x81/0x82 GET/SET_HWMON_LAYOUT`：持久化仪表盘布局预设、指标槽绑定、阈值告警色与蜂鸣告警规则。

---

## Gotchas（实机踩坑记录）

1. **请求前加 `0x00` 定界并清陈旧 RX**：发送 UFW1 请求前（或重连后）须清理串口残留 RX 字节并在请求前补 `0x00` COBS 定界符，防止上一次残帧污染下一帧。
2. **资源上传期间暂停轮询**：执行 `0x71–0x73`（SGPK v3 / SFNT v2）写入期间，后台必须暂停 5 s 在线标签轮询与 `GET_STATUS` 周期查询；固件端在写 Flash 期间也会排空在途 DMA 并暂停新刷屏。
3. **248 B 分块重试**：`0x72 RESOURCE_WRITE` 建议按 `248 B` 分块、配置 `3 × 1.5 s` 超时重试，并在报错时带出阶段与字节偏移。
4. **进 Bootloader 后的 COM 口重枚举与 30 秒授权窗口**：`0x04 ENTER_BOOT` 会断开应用串口（`36B7:FF10`）并重新枚举为 Bootloader（`36B7:FF11`，`USB Update <UID8>`）。普通通电冷启动保持 2 s（USB 已枚举）/ 5 s（未枚举）自动跳转应用；经 `0x04 ENTER_BOOT` 进入时 Bootloader 读后即清保留 RAM 标志并将等待窗延长至 **30 s**（屏显 `USB UPDATE 30S..01S`），收到有效 `0x01 HELLO` 或 `0x03 TAKEOVER` 即锁定会话取消自动跳转（写许可仍须 `TAKEOVER`），烧录写入期屏显 `000%..100%`。Web Serial 首次刷机可在 30 s 内从容完成 `36B7:FF11` 授权，授权后支持 `getPorts()`/`connect` 事件自动重连；`0x07 COMMIT` 或 `0x09 RUN_APP` 照常跳转回应用。
