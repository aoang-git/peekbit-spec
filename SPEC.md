# SPEC.md — peekbit-spec

## 1. 平台宪章

PeekBit 是一个模块化的桌面智能小屏平台，通过统一的 USB CDC（`UFW1` / `UFS2`）协议栈支持多尺寸硬件形态与多款可一键切换的固件功能。

## 2. 核心设备身份模型：`(boardId, appId, caps)`

- **`boardId`**：描述物理硬件特征，包括屏幕分辨率、屏幕形状（长条/圆角矩形）、窗口偏移、Flash 分区边界、`maxAppBytes` 上限及板载外设（PWM 背光、无源蜂鸣器、TE、RGB 灯）。
- **`appId`**：描述当前刷入的固件功能形态（如 `clock-agent-frames`、`clock-agent-proc`、`hw-monitor`）。
- **`caps`**：描述细粒度运行期能力位（`features:u32` 与能力查询结果）。上位机必须依据 `caps` 开放或禁用功能，禁止通过解析固件版本号字符串做逻辑分支。

## 3. 三轨独立版本体系

1. **软件版本（SemVer）**：`peekbit-studio` 与 `peekbit-daemon` 各自独立发布版本号。
2. **固件构建标识**：嵌入固件镜像与 `.ufs2` 清单中的 32 位构建号。
3. **协议与格式 Schema 版本**：`UFW1`、`SFNT v2`、`SGPK v3`、Domain 0/1 设置 Schema、`Bridge API v1`、`Ingress v1`。

## 4. 明确边界（Non-Goals）

- 不要求 PY32F403 MCU 端引入全屏 framebuffer（保持低 RAM 的 SGL 分块刷新架构）。
- 本地设备配置与离线字库/GIF 制作不强绑定在线服务器。
- 不得绕过 `.ufs2` 签名校验或 `boardId` / `maxAppBytes` 安全烧录门控。
