# 架构决策记录（ADR）

## ADR-001：启用 PeekBit 品牌与 2+1 独立仓库架构（2026-11-27）
- **背景**：原单体 WPF 上位机（`tools/agent_status_host`）把重交互的素材/配色编辑与轻量化常驻监控耦合在一起，且缺乏在线固件分发与分享社区能力。
- **决策**：冻结旧版 WPF 上位机特性开发，拆分为 `peekbit-studio`（Web 端）、`peekbit-daemon`（常驻后台）与 `peekbit-spec`（跨仓契约真源）。
- **影响**：前端、后台与固件三端不再因各自复制文档而发生协议漂移；未安装后台的用户也能通过 Web Serial 独立使用 Studio。

## ADR-002：本地桥接（`127.0.0.1:17307`）+ Web Serial 双通道传输（2026-11-27）
- **背景**：Windows 下同一 COM 口只能由单进程独占；`peekbit-daemon` 常驻连接后，浏览器 Web Serial 无法同时打开该串口。
- **决策**：`peekbit-studio` 启动时优先探测 `http://127.0.0.1:17307/api/v1/health`，在线则经由后台 WebSocket/HTTP 代理通信与刷机；未检测到后台时自动降级为 Web Serial 直连。
- **影响**：Windows 常驻用户无缝共享设备且不断开 Agent 监控；macOS/Linux 或纯时钟用户零安装直接可用。

## ADR-003：通过 `ICloudProvider` 抽象延后服务器选型（2026-11-27）
- **背景**：社区后端服务器配置与部署方案将在开发中期决定。
- **决策**：`peekbit-studio` 所有固件清单下载与社区读写均收口至 `ICloudProvider` 接口，初期使用静态清单 / 本地 Mock / GitHub Releases 跑通全流程。
- **影响**：前端与硬件开发零阻塞，中期确定服务器后仅替换 Provider 实现。

## ADR-004：以 `(boardId, appId, caps)` 统一标识多硬件与多固件（2026-11-27）
- **背景**：后续将接入 1.69 寸圆角矩形屏（`mini-169`）与硬件监控固件（`hw-monitor`）等新形态。
- **决策**：禁止在业务模块中硬编码 `428×142`、`NV3007` 或 `225280` 等单一板卡参数，全部由 `BoardRegistry`、`appId` 与能力位驱动渲染和刷机检查。

## ADR-005：`.pbtheme` 向下兼容既有 `.nvtheme`（2026-11-27）
- **背景**：现有 2.79 寸用户已有导出和分享 `.nvtheme` 主题文件。
- **决策**：`.pbtheme` 在保留 `.nvtheme` 全部 JSON 字段的基础上扩展可选的 `boardId`、`appId` 等元信息，导入时同时兼容 `.nvtheme`。

## ADR-006：`peekbit-daemon` 开发语言选型（待拍板）
- **状态**：待定（`.NET 10` 极简后台+托盘 vs `Rust`）。
- **核心权衡**：`.NET 10` 可直接复用既有 `UFW1` / `Ufw.Link` / `StatusIngress` 代码，且通过 `LibreHardwareMonitorLib` 原生支持 Windows 硬件监控温度采集；`Rust` 内存极低（5–15 MB）且跨 macOS/Linux 一致，但需重写协议并另行解决 Windows 传感器采集。
