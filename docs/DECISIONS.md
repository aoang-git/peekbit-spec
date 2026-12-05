# 架构决策记录（ADR）

## ADR-001：启用 PeekBit 品牌与 2+1 独立仓库架构（2026-11-27）
- **背景**：原单体 WPF 上位机（`tools/agent_status_host`）把重交互的素材/配色编辑与轻量化常驻监控耦合在一起，且缺乏在线固件分发与分享社区能力。
- **决策**：冻结旧版 WPF 上位机特性开发，拆分为 `peekbit-studio`（Web 端）、`peekbit-daemon`（常驻后台）与 `peekbit-spec`（跨仓契约真源）。
- **影响**：前端、后台与固件三端不再因各自复制文档而发生协议漂移；未安装后台的用户也能通过 Web Serial 独立使用 Studio。

## ADR-002：本地桥接（`127.0.0.1:17307`）+ Web Serial 双通道传输（2026-11-27）
- **背景**：Windows 下同一 COM 口只能由单进程独占；`peekbit-daemon` 常驻连接后，浏览器 Web Serial 无法同时打开该串口。
- **决策**：`peekbit-studio` 启动时优先探测 `http://127.0.0.1:17307/api/v1/health`，在线则经由后台 WebSocket/HTTP 代理通信与刷机；未检测到后台时自动降级为 Web Serial 直连，两者可完全独立运行。
- **影响**：Windows 常驻用户无缝共享设备且不断开数据推送；macOS/Linux 或纯网页用户零安装直接可用。

## ADR-003：通过 `ICloudProvider` 抽象延后服务器选型（2026-11-27）
- **背景**：社区后端服务器配置与部署方案将在开发中期决定，初期预设服务器规格为 2C2G（或按需升至 4G），部署区域待定。
- **决策**：`peekbit-studio` 所有固件清单下载与社区读写均收口至 `ICloudProvider` 接口，初期使用静态清单 / 本地 Mock / 对象存储跑通全流程；前端采用纯静态构建以适配低配服务器直出。
- **影响**：前端与硬件开发零阻塞，中期确定服务器后仅替换 Provider 实现。

## ADR-004：以 `(boardId, appId, caps)` 统一标识多硬件与多固件（2026-11-27）
- **背景**：后续将接入 1.69 寸圆角矩形屏（`mini-169`）与硬件监控固件（`hw-monitor`）等新形态。
- **决策**：禁止在业务模块中硬编码 `428×142`、`NV3007` 或 `225280` 等单一板卡参数，全部由 `BoardRegistry`、`appId` 与能力位驱动渲染和刷机检查。

## ADR-005：零历史包袱：纯净 `.pbtheme` v1 与 `.ufs2` 正式版基线（2026-11-27）
- **背景**：本项目面向全新正式用户发布，无既有存量老用户或旧格式包迁移包袱。
- **决策**：移除旧 `.nvtheme`、228 B 设置记录（schema 9/10/11）历史迁移逻辑、明文 `.ufw` 支持以及旧单体 Named Pipe 协议，统一采用纯语义 JSON `.pbtheme` v1（禁止嵌入 `0x3F`/`0x5B` 256 B 原始 Flash 镜像）、Domain 0 schema 13（已退役 `0x3D/0x3E` 状态色持久化）+ Domain 1 schema 1 设置与签名 `.ufs2` 固件包；必要时可配合固件同步微调协议细节。
- **影响**：大幅精简协议栈、配置校验与测试面，消除历史分支复杂度并保证主题跨板卡可移植。

## ADR-006：`peekbit-daemon` 选型 C# / .NET 10，支持托盘 + 轻量开关设置窗并与 Studio 独立运行（2026-11-27）
- **状态**：已被 ADR-013 取代（原 `C# / .NET 10`）。
- **决策**：`peekbit-daemon` 采用 `C# / .NET 10` 实现，可脱离浏览器单独使用：常驻系统托盘，并提供浅色极简风的轻量原生设置窗口，覆盖常规开关与基础参数（USB 自动连接/RTC 校时、亮度/夜间时段、皮肤/动画/方向/分钟表情/开机音开关、蜂鸣静音时段、`Agent_Status_Runtime` 开关、外部 PC 监控数据源配置、底部标签开关/顺序及本地 `.ufs2` 应急刷入）；深层像素配色/渐变、卡片样式、TTF 字库工坊、32 槽 GIF 工坊、蜂鸣编曲与社区功能保留在 `peekbit-studio`。
- **影响**：可直接复用并重构既有 `UFW1` / `UFS2` 协议与烧录状态机，Windows 托盘/电源休眠/共享内存采集原生支持完善，大幅缩短正式版交付周期。

## ADR-007：`peekbit-studio` 选型 React 19 + TypeScript + Vite 纯静态 SPA + Tailwind CSS v4 + shadcn/ui（2026-11-27）
- **状态**：已定案（`React 19 + Vite`）。
- **决策**：前端采用 `React 19 + TypeScript + Vite` 构建为纯静态 SPA（零服务端 SSR 运行时），UI 层采用 `Tailwind CSS v4 + shadcn/ui (Radix UI) + Lucide Icons`，默认先交付浅色极简风（Light-Minimalist）硬件工作台界面。
- **影响**：静态产物可直接托管在 2C2G 服务器 Nginx/Caddy 或 CDN 上（服务端内存开销 `< 30 MB`）；`packages/peekbit-protocol` 保持纯 TS 与 UI 框架解耦。

## ADR-008：外部化 Agent 与 PC 性能数据源（2026-11-27）
- **状态**：已定案。
- **决策**：
  1. **Agent 状态源**：直接作为只读客户端接入外部专用监控服务 `Agent_Status_Runtime` v0.3（读取 `connection.json`，通过 Bearer Token 订阅 `/v3/info` 与 `/v3/events` SSE），不再自建 `SglAgentStatusHost.Ingress.v1` Named Pipe 或各家 Hook 插件目录。
  2. **PC 性能源**：不自研硬件采样或内核驱动（规避 `WinRing0` 等驱动导致的杀毒软件误报风险），通过可插拔适配器对接成熟外部软件公开接口（首选 `LibreHardwareMonitor` 本地 HTTP Web Server、`AIDA64` 共享内存及通用本地 JSON HTTP），并提供用户图文配置指引。
- **影响**：后台体量极简、零内核驱动风险，且与 `Agent_Status_Runtime` 职责完全解耦。

## ADR-009：出厂写保护 Bootloader 与救砖自由刷入边界（2026-11-27）
- **状态**：已定案。
- **决策**：面向 `bar-279` 与 `mini-169` 的 2 套商用 Bootloader 在销售前由产线写入并开启硬件写保护（WRP），基线冻结且密钥/Bootloader 镜像永不公开传播；服务器仅分发签名后的 `.ufs2` 包，用户软件端不含任何私钥签名、密钥注入或明文 `.ufw` 逻辑。当设备因写入中断或应用损坏仅停留在 Bootloader 模式时，上位机不做强硬拦截，允许用户自由选择 `.ufs2` 发起恢复刷入（仅提示识别到的型号建议），由 Bootloader 硬件端签名、系列、密钥与容量校验兜底安全；Bootloader 本身损坏属于售后返修范围。
- **影响**：既守住加密与防刷坏底线，又避免误判卡死用户的救砖流程。

## ADR-010：Agent Group v2 全动态 TLV 视觉模型与纯语义 `.pbtheme` v1（2026-11-28）
- **状态**：已定案（已在 `bar-279` 上板验收通过）。
- **背景**：固件提交 `62503ab` 彻底移除了硬编码商业品牌枚举（`Codex`/`Claude`/`Cursor` 等）与片上 Flash 持久状态色（`0x3D/0x3E`），升级为 Agent Group v2（`features=0x00003FFF`）。
- **决策**：
  1. **运行期全 TLV 驱动**：Agent 页面 5 项动态视觉元素（`0x01 SOURCE_LABEL` `1..16 B`、省略兜底 `SRC UNKNOWN`；`0x02 SOURCE_DOT_COLOR`；`0x03 CHIP_STYLE`；`0x04 STATUS_BAR`；`0x05 STATUS_TEXT` 单色/32 行上下渐变）全部由 `0x60 STATUS_SET`（`22 B` 核心头 + TLV）随态下发与续约热更新，不再写入设备 Flash（Domain 0 升至 `schema 13`，字节 `72..175` 清零预留）。
  2. **握手聚合与样式归属**：`0x20 GET_CAPS` 扩为 `40 B` 直接携带租约上下限与状态掩码，新客户端无需调用 `0x24 GET_STATUS_LIMITS`；Agent 状态视觉样式归属于 `peekbit-daemon` 配置（`daemon-config`）与纯语义 `.pbtheme` v1（`statusStyle`），并在 `peekbit-studio` 中通过 `0x60` 实时预览。
- **影响**：固件零品牌硬编码、省去 104 B 持久状态色语义，主题包跨固件与跨板卡完全解耦。

## ADR-011：新增独立 `peekbit-cloud` 仓库与云端技术栈选型（2026-11-29）
- **状态**：已定案（`Node.js 22 LTS + TypeScript + Hono + SQLite`）。
- **背景**：已购置腾讯云海外轻量应用服务器与域名，需为 `peekbit-studio`（`ICloudProvider`）提供社区主题/字库/媒体分享、签名 `.ufs2` 固件分发与 `peekbit-daemon` 版本索引能力，同时遵守多仓库独立管理原则。
- **决策**：
  1. **仓库划分与可见性**：在现有 `2+1` 仓库基础上新增独立 **Public** 仓库 `peekbit-cloud`（后端 API + 服务器部署编排 `deploy/`），与 `peekbit-spec`、`peekbit-studio`、`peekbit-daemon` 保持分仓协作；GHCR 镜像随仓库公开，服务器 `docker compose pull` 零额外凭据。
  2. **后端技术栈**：采用 `Node.js 22 LTS + TypeScript + Hono + Zod`，数据库采用 `SQLite`（`better-sqlite3` WAL 模式 + `Drizzle ORM`）。与前端全栈同构 TS，便于复用 `peekbit-spec` 契约与资源校验逻辑（强拦截含裸 `0x3F`/`0x5B` Flash 镜像的非法包，禁止社区上传 `.ufs2`）；SQLite 单文件零常驻内存开销，适配轻量服务器资源预算。
  3. **极简存储与鉴权**：采用宿主机持久化卷按 `SHA256` 内容寻址存储（`/srv/peekbit/storage`）并由 Caddy 静态直出；不存储冗余预览图（由前端根据语义配置/实体数据参数化实时绘制），主题/字库/媒体彼此解耦可自由组合。社区采用极简「用户名+密码（`scrypt` + JWT）」实现发布署名与防滥用，上传即展示（无评论与举报），管理员拥有版本管理（按 `boardId × firmwareId × panelId` 分级）、作品删隐/精选与用户列表改密/封禁权限。
- **影响**：服务端资源占用极低（预计 `< 250 MB`），协议校验与前端零漂移，硬件×固件×面板关系清晰且安全治理边界简单可控。

## ADR-012：复用宿主机 ACLI Caddy 与 GitHub Actions 推产物自动部署（2026-11-29）
- **状态**：已定案。注：其中的 `peekbit-daemon` 技术栈（.NET 10）已被 ADR-013 取代；daemon 发布链路见 ADR-014。
- **背景**：实机巡检确认目标服务器为 Ubuntu Server 24.04 LTS（2C4G / 60G），宿主机已运行由腾讯云 `acli` 托管的 `caddy.service` 并占用 `80/443` 端口（同时提供 Hermes Agent Web Dashboard 服务）。
- **决策**：
  1. **入口与容器边界**：Docker Compose（插件 `v5.8.1`，统一使用 `docker compose` 命令）仅运行 `peekbit-api` 单容器并绑定回环 `127.0.0.1:3000:3000`；不在 Docker 内另起绑定 `80/443` 的 Caddy，公网入口复用宿主机现有 `caddy.service`，避免端口冲突并保留 `acli` 既有托管能力。
  2. **宿主机目录契约**：所有运行与持久化目录统一收口至 `/srv/peekbit/{studio,storage,db,caddy_data,caddy_config}`（属主 `ubuntu:ubuntu`），无需日常 `sudo` 操作。
  3. **Git Push 自动部署**：所有构建与测试在 GitHub Actions Runner 完成，服务器仅接收产物。`peekbit-studio` 推送 `main` 后执行 `npm ci && npm run check` 并通过 `rsync` 同步静态 `dist/` 至 `/srv/peekbit/studio`；`peekbit-cloud` 推送 `main` 后构建 `linux/amd64` 镜像推送至 GHCR，再经 SSH 拉取并热更新 `api` 容器。
- **影响**：避免在轻量服务器上运行前端构建导致内存抖动，明确区分 CI 自动发布与 Hermes Agent 运维巡检职责。

## ADR-013：`peekbit-daemon` 技术栈切换为 Rust + Tauri v2（2026-12-01）
- **状态**：已定案（`Rust + Tauri v2 + React/TypeScript`，取代 ADR-006）。
- **背景**：Agent 监测已由外部 `Agent_Status_Runtime` 承担，PC 性能指标由外部 LibreHardwareMonitor / AIDA64 / 自定义 JSON 提供，`peekbit-daemon` 自身聚焦于轻量常驻守护（USB 串口 UFW1、SSE 消费与多 Agent 仲裁、Local Bridge 与托盘）与 Windows 11 Mica 毛玻璃风格轻量设置窗。
- **决策**：
  1. **后台核心（纯 Rust）**：采用 Rust + Tokio 实现串口守护、UFW1/UFS2 协议与烧录、Agent SSE 消费与多会话仲裁、外部指标采集、蜂鸣器联动与 `127.0.0.1:17307` Local Bridge，并驻留系统托盘。
  2. **按需销毁式 Tauri v2 设置窗**：使用 Tauri v2 + `window-vibrancy`（Windows 11 Mica/Acrylic）+ React/Tailwind 精准还原 Win11 云母浅色极简控制面板；窗口仅在用户打开设置时创建，关闭窗口时**销毁 WebView2 实例**（而非隐藏常驻），确保后台纯 Rust 常驻内存控制在 `15–20 MB` 以内、安装包体积 `5–10 MB` 级，并保留未来跨平台能力。
- **影响**：安装包体积、长期常驻资源占用与现代毛玻璃 UI 视觉还原度全面提升；保持所有外部协议契约（`UFW1`、`LOCAL_BRIDGE_API`、`AGENT_INGRESS_SPEC`、`daemon-config.schema.json`）不变。

## ADR-014：`peekbit-daemon` 标签驱动的签名发布与静态更新分发（2026-12-06）
- **状态**：已定案并落地（v0.1.4 全链路验证通过）。
- **背景**：daemon 已切换 `Rust + Tauri v2`（ADR-013），需要一条与 Studio/Cloud 的 `push main` 不同的、可审计的桌面安装包发布链路，并保证老客户端能通过内置公钥验证新包。
- **决策**：
  1. **tag 触发**：推送 `vMAJOR.MINOR.PATCH` tag 触发 `.github/workflows/release.yml`；`windows-latest` 执行 Rust 测试、`npm run tauri build` 生成 NSIS 安装包与 minisign `.sig`，随后创建 GitHub Release。
  2. **静态更新分发**：workflow 将 exe、`.sig` 与 `latest.json` 用 `scp` 上传到 `/srv/peekbit/dist/updates/daemon/`；客户端通过 `https://peekbit.aoangen.top/updates/daemon/latest.json` 检查更新。`/updates/daemon/` 由 daemon CI 独占，禁止手动或整目录 `public-dist/*` 覆盖。
  3. **密钥与重试**：`TAURI_SIGNING_PRIVATE_KEY` 仅存于 GitHub Secrets 与离线备份（空口令）；`tauri.conf.json` 公钥固化在客户端，永不轮换。Windows Runner 的 `ssh-keyscan` KEX bug 改用 `ssh -o StrictHostKeyChecking=accept-new`；Secret 首尾空白在 workflow 内 `.Trim()`；已存在的 Release 用 `gh release upload --clobber` 支持重跑。
- **影响**：daemon 发版只需“改版本 + push main + push tag”；构建、签名、GitHub Release、服务器分发与客户端验签安装全自动。代价是版本目录不可覆盖（`releases/*` 1 年 immutable 缓存），必须递增版本号。
