---
status: active
spec_version: 1.0
applies_to: [peekbit-spec, peekbit-studio, peekbit-daemon, firmware]
last_verified: 2026-11-27
---

# 硬件板卡清单（Board Manifests）

`peekbit-studio` 与 `peekbit-daemon` 中的所有业务功能必须通过 `boardId` 从 `BoardRegistry` 查询屏幕尺寸、Flash 上限与外设能力，严禁在 `boards/` 之外硬编码任何板卡参数。

---

## 1. `bar-279` — PeekBit Bar（2.79 寸 NV3007）[`status: active`]

- **MCU**：`PY32F403xD`（Cortex-M4F @ 144 MHz，64 KiB SRAM，384 KiB Flash）
- **显示面板**：NV3007，原生 `142×428` -> 旋转横屏 `428×142`，矩形，RGB565，窗口偏移 `(0, 14)`
- **SPI 与 TE**：SPI1（`/4` 约 36 MHz，DMA1 Channel 1，SGL 四行双缓冲 `6,848 B`，无全屏帧缓冲），TE 引脚 `PB1`（EXTI1 上升沿），绘制计时测量引脚 `PB9`
- **Flash 分区（UFS2 布局 2）**：
  - Bootloader + 注入配置页：`0x08000000–0x08007FFF`（`32 KiB`）
  - 应用程序区：`0x08008000–0x0803EFFF`（`220 KiB` / `225,280 B`）
  - SGPK v3 媒体包分区：`0x0803F000–0x08056FFF`（`96 KiB`，正文上限 `98,048 B`）
  - SFNT v2 双槽 A/B 字库区：`0x08057000–0x0805EFFF`（`32 KiB` = 2 槽 × 2 × 8 KiB bank）
  - 设置分区 Domain 0–3：`0x0805F000–0x0805F7FF`（`2 KiB`；Domain 0 `F000/F100`，Domain 1 `F200/F300`，Domain 2/3 `F400–F7FF` 预留）
  - Boot 元数据：`0x0805F800–0x0805FFFF`（`2 KiB`）
  - Boot `PERSISTENCE_CRC`（`0x22`）校验范围：`0x0803F000–0x0805F7FF`（`130 KiB`）
- **板载外设**：
  - 背光：`PB7 / TIM4_CH2`（`GPIO_AF6_TIM4`），20 kHz PWM（`ARR=7199`，视觉伽马映射，`0%` 强制低电平、`100%` 强制高电平）
  - 蜂鸣器：`PB10 / TIM2_CH3`（`GPIO_AF6_TIM2`），无源蜂鸣器高电平驱动，`20–20000 Hz`，占空比 `0–500‰`
- **兼容固件形态（`appId`）**：
  - `clock-agent-frames`（构建标识 `0x00030001`，末位奇数，`profile=1`）
  - `clock-agent-proc`（构建标识 `0x00030002`，末位偶数，`profile=2`）
  - `hw-monitor`（规划中）

---

## 2. `mini-169` — PeekBit Mini（1.69 寸 ST7789V2）[`status: draft`]

> 面板硬件驱动、初始化序列及 UFS2 布局 2 商用 Boot 模板（`UFS2-PROVISION-2-PKN169-120`）已在 `PY32F403TFT225/apps/Pixel_KeyNode` 验证；PeekBit Mini 统一 `UFW1` 固件形态仍在规划中（`draft`）。

- **MCU**：`PY32F403xD`
- **显示面板**：ST7789V2，原生 `240×280` -> 横屏 `280×240` 圆角矩形，RGB565
- **Flash 分区（UFS2 布局 2，`120 KiB` 预设）**：
  - Bootloader + 注入配置页：`0x08000000–0x08007FFF`（`32 KiB`）
  - 应用程序区：`0x08008000–0x08025FFF`（`120 KiB` / 上限 `122,880 B`）
  - 持久存储 / 资源保留区：`0x08026000–0x0805F7FF`（`230 KiB`，PeekBit Mini 内部子分区待定案）
  - Boot 元数据：`0x0805F800–0x0805FFFF`（`2 KiB`）
- **板载外设（源自 `Pixel_KeyNode` 基线，PeekBit Mini 最终分配待确认）**：
  - 无源蜂鸣器（`PB10 / TIM2_CH3`）
  - 6 颗 WS2812 RGB 灯珠（`PA8 / TIM1_CH1 + DMA2_CH1`）及背光控制（待确定是否保留 PWM 调光）

---

## 3. 新增板卡接入清单

向 `schemas/board-manifest.schema.json` 与 `peekbit-studio` 注册新 `boardId` 前必须完成：
1. 确认面板物理宽高、屏幕形状（`rect` / `rounded-rect`）及像素格式。
2. 冻结 UFS2 布局 2 的 `maxAppBytes` 与持久区 CRC 地址边界。
3. 明确板载外设能力（PWM 背光、无源蜂鸣器、TE 引脚、RGB 灯）。
4. 新增板卡清单 JSON 并通过 `schemas/board-manifest.schema.json` 校验。
