# SPEC.md — peekbit-spec

## 1. 平台宪章

PeekBit 是一个面向正式用户的模块化桌面智能小屏平台，通过统一的 USB CDC（`UFW1` / `UFS2`）协议栈支持多尺寸硬件形态与多款可自由切换的签名固件功能。

## 2. 核心设备身份模型：`(boardId, appId, caps)`

- **`boardId`**：描述物理硬件特征，包括 USB VID/PID、屏幕分辨率、屏幕形状（长条/圆角矩形）、窗口偏移、Flash 分区边界、`maxAppBytes` 上限及板载外设（PWM 背光、无源蜂鸣器、TE、RGB 灯）。
- **`appId`**：描述当前刷入的固件功能形态（如 `clock-agent-frames`、`clock-agent-proc`、`hw-monitor`）。
- **`caps`**：描述细粒度运行期能力位（`features:u32` 与能力查询结果）。上位机必须依据 `caps` 开放或禁用功能，禁止通过解析固件版本号字符串做逻辑分支。
- **纯 Bootloader 恢复态**：设备因应用损坏停在 Bootloader 时无 `GET_CAPS`，由 `HELLO.appCapacity` 与 `UFS2_INFO` 提示推荐型号，并放行用户自由选择 `.ufs2` 发起恢复，由 Bootloader 硬件验签与容量边界提供安全兜底。

## 3. 三轨独立版本体系

1. **软件版本（SemVer）**：`peekbit-studio` 与 `peekbit-daemon` 各自独立发布版本号并可相互独立运行。
2. **固件构建标识**：嵌入固件镜像与 `.ufs2` 清单中的 32 位构建号。
3. **协议与格式 Schema 版本**：`UFW1`、`SFNT v2`、`SGPK v3`、`.pbtheme` v1、Domain 0/1 设置 Schema、`Bridge API v1`。

## 4. 明确边界（Non-Goals）

- 面向全新正式用户，**不承担旧版内部工具（`.nvtheme`、明文 `.ufw`、`228 B` 设置记录、旧 Named Pipe）的历史兼容包袱**。
- 商用 Bootloader 在出厂前写入并开启 WRP 写保护，不公开分发也不在软件侧包含私钥签名或密钥注入工具。
- 不自研内核驱动采集 PC 硬件传感器，也不自建 Agent Hook 生态（Agent 状态由 `Agent_Status_Runtime` v0.3 提供，PC 性能通过成熟外部软件接口接入）。
- 不要求 PY32F403 MCU 端引入全屏 framebuffer（保持低 RAM 的 SGL 分块刷新架构）。
