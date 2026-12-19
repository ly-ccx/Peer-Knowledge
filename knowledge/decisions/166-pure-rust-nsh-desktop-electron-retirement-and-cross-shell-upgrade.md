# ADR 166 · 基于 `longbridge/nsh v0.10.1` 的纯 Rust 原生桌面架构、Electron 彻底退役与三端跨壳升级桥接

创建时间：2026-12-20
最后更新：2026-12-20
决策日期：2026-12-20（Item #593，`e10438`）
状态：Accepted（A 级，Item #593 `e10438`，2026-12-20 经主人正式拍板 `v0.2.0-rc.1` 彻底移除 Electron 的全部顶层架构决策：① 采用纯 Rust 原生模式并关闭 QuickJS / `js` 特性，进程内直调 `LocalCoreClient`；② `v0.2.0-rc.1` 一次实现 macOS `arm64` + Windows `x64`/`arm64` + Linux `x64` 三端同步齐发，配双清单跨壳升级桥接；③ 内嵌浏览器聚焦减法，移除 1,800+ LOC 多标签内嵌浏览器与独立浏览器窗复杂状态机，Agent 网页操控全走 Rust CDP，离线 HTML/SVG Canvas / Mermaid / OpenUI / 渠道账单校准按需启隔离无桥受控 `WebView`；④ 严守 `v10/schema.sql` 零字节改动、Frost v2 1:1 视觉品牌零妥协、三端无缝跨壳升级与 Wave 0–6 基线对照 / Wave 7 彻底清除 Electron 四项硬不变量。代码实施、三端门禁验证与发布验收另记）
级别：A-level
发布列车：`v0.2.0-rc.1`（列车分支 `PeerAgent/v0.2.0-rc1-train`，基于 `origin/PeerAgent/dev/0.1.0 @ d0681a90260465d7ea9a3ceea32afff0be881aee`）
关联与演进（Related / Supersedes / Amends）：
- [ADR 文档图谱](./00-adr-map.md)
- [ADR 165：桌面薄壳化、`peer-native` 100% 业务收口、纯 Rust `LocalCoreClient` 与旧组件彻底退役](./165-thin-desktop-shell-rust-core-convergence-and-legacy-retirement.md)
- [ADR 164：7 层第一性原理闭环架构：通用任务域、单一投影真相源与主聊自然序](./164-general-purpose-task-domain-single-presentation-and-chronological-timeline.md)
- [ADR 163：单逻辑主会话、单一 SQLite 任务真值与轻量 Worker 邮箱](./163-single-logical-conversation-unified-sqlite-kernel-and-worker-mailbox.md)
- [ADR 158：会话区渲染 2.0：四层异构渲染与百倍流式引擎](./158-conversation-rendering-2-0-inline-sandbox-html-and-100x-streaming.md)
- [ADR 154：全平权多 Runtime、异构 Worker 与五道零泄漏发版防线](./154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md)
- [ADR 149：Browser Use 2.0：统一 Rust CDP 引擎、精简 AXTree 与多模态验收](./149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md)
- [ADR 133：全端统一 Rust Core 与双宿主融合终局架构](./133-unified-rust-core-and-dual-host-architecture.md)
- 衔接参考：[ADR 0001](./0001-cross-platform-credential-vault.md)、[ADR 61](./61-beta-to-stable-channel-graduation.md)、[ADR 74](./74-deployment-surfaces-and-local-storage.md)、[ADR 118](./118-openui-interactive-results-and-runtime-boundaries.md)、[ADR 135](./135-editorial-cat-avatars-inline-worker-stream-and-pluggable-cli-executors.md)、[ADR 136](./136-retire-qoder-cli-provider-and-gemini-oauth.md)、[ADR 142](./142-channel-local-monthly-spend-budget-and-isolated-sync.md)、[ADR 148](./148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md)、[ADR 155](./155-native-mobile-apps-shared-rust-client-core-and-zero-trust-multi-host-remote.md)、[ADR 157](./157-computer-use-hybrid-cua-driver-and-peer-control-plane.md)、[ADR 162](./162-quiet-orchestration-rail-silent-turns-and-inline-entity-links.md)、[Coding Agent 工程总纲](../architecture/00-engineering-philosophy.md)、[架构治理基线](../architecture/20-architecture-governance.md)、[Peer 产品体验规范](../specifications/peer-product-experience-standard.md)、[人机交互契约](../specifications/peer-human-agent-interaction-contract.md)、[动效系统规范](../specifications/motion-system.md)、[转场连续性规范](../specifications/transition-system.md)、[发版流程](../../playbook/release-process.md)

**只读法医审计与上游核验基线**：
- 主代码仓 `Peer-Agent`：`origin/PeerAgent/dev/0.1.0 @ d0681a90260465d7ea9a3ceea32afff0be881aee`（Tree `121a55c53fde9382c4425cabd423b41678645f2b`）；
- 既有原生实验分支：`origin/PeerAgent/exp-nsh-native-app @ 1737e045de44dc1cabd2d3c62082d09386ba1e05`（Tree `525c40fe1753ebb9cf5a984af51c427114cd42c6`，与 `dev/0.1.0` 的 merge-base `40fd67088f5835e33ba9e27a8c7e0d2d8baf3ace`，共 21 commits / 90 files / +39,827 LOC，锁定 `nsh = "=0.9.0"`）；
- 上游 UI 框架：`https://github.com/longbridge/nsh` Tag **`v0.10.1`**（发布于 `2026-12-18T11:15:40Z`，含 `v0.10.0` 发布于 `2026-12-16T11:03:03Z`；33 crates，`resolver = "3"`，`edition = "2024"`，`rust-version = "1.97"`，`license = "Apache-2.0"`；本仓 `.github/workflows/ci-platform.yml:41` 已锁定 Rust **`1.100.1`**，零工具链升级阻力）；
- 知识仓 `Peer-Knowledge`：`origin/main @ 8f9df10165166817ee2380976dc503aa033ce96d`（Tree `d67122476acf05e3adab25e35e92355ac63e9c74`，截至 ADR 165）。

---

## §1 · 背景与问题陈述（Context & Problem Statement）

### 1.1 ADR 165 完成薄壳与 `LocalCoreClient` 后的终局一步

[ADR 165](./165-thin-desktop-shell-rust-core-convergence-and-legacy-retirement.md)（Wave 1–3）已在 `v0.1.0-rc.55` 将 Peer Desktop 推进到换壳前夜：
- Electron 主进程生产代码从 `507 文件 / 85,486 LOC` 缩减 **79.0%** 至 `99 文件 / 17,918 LOC`（巨石入口 `apps/desktop/electron/main/main.mjs` 收敛至 **781 LOC**）；
- 全部 **416 条 JSON-RPC 2.0 业务方法**（横跨 `project.*` 133、`classic.*` 110、`resource_edit.*` 21、`interactive_results.*` 16、`workspace.*` 14、`bus.*` 12、`vault.*` 11、`page.*` 7 等 43 个域）已在 `peer-native` 单核闭环；
- Wave 3C（PR #782）已交付零 `unsafe` 全双工异步多路复用纯 Rust 客户端 **`crates/peer-core-rpc/src/local_client/`（4,710 LOC）**，内建 `core-daemon.json` 发现、`retire_daemon` 版本移交与 macOS P01 签名绑定器。

然而，只要外层壳仍绑定 Electron 41 + Chromium + Node + React 19 DOM（`apps/desktop/renderer/` 950 个生产文件 / 151,828 LOC，连同测试共 1,369 文件 / 201,515 LOC），Peer Desktop 便无法摆脱四项结构性天花板：
1. **体量与资源税**：macOS `.dmg` 约 `180–230 MB`（Electron Framework 独占 >140 MB），冷启至首帧可交互 `1,200–2,200 ms`，静置多进程（Main + GPU + Renderer + Utility）常驻内存 `280–450 MB`，空闲 10s CPU 仍有 `0.2%–1.5%` 定时器与合成唤醒；
2. **安全与 Hardened Runtime 豁免债**：`apps/desktop/build/entitlements.mac.plist` 被迫为 V8 开启 3 项高风险放宽项（`com.apple.security.cs.allow-jit`、`com.apple.security.cs.allow-unsigned-executable-memory`、`com.apple.security.cs.allow-dyld-environment-variables`），且保留了 Chromium 渲染进程、`app.asar` 与全局 `window.peerAgent` IPC 桥暴露面；
3. **跨栈双维护税**：主进程仍保留 ~8,400+ LOC Class B RPC 转发胶水与 `1,977 LOC` `preload/` 桥接声明，前端则需持续应对 DOM 布局回流、CSS 兼容层与 Playwright-Electron 重型测试维护；
4. **原生平台体验上限**：Web 渲染层难以获得原汁原味的 macOS CoreText 锐利排版、AppKit/Win32/GTK4 原生滚动与输入法体验以及零空转帧调度。

### 1.2 架构事实根本澄清：`longbridge/nsh v0.10.1` 是纯 Rust 原生框架，绝非 WebView 壳

经对 `longbridge/nsh @ v0.10.1` 全部 33 个 crate 源码逐项核验，必须在本决策中彻底打破「NSH = Tauri/Wry 类 WebView 壳」的常见误判：

| 层次 | 核心 Crate | `longbridge/nsh @ v0.10.1` 实证底层机制 |
|---|---|---|
| **响应与布局引擎** | `nsh-core`, `nsh-engine` | 独立引擎线程运行 Solid 风格响应式信号图 + **Taffy** Flexbox/Grid 布局 + 增量脏区/虚拟列表；每次 commit 单次派发到平台主线程（`crates/nsh-platform-macos/src/lib.rs:1-22`）。内置 `resvg` + `tiny-skia` 原生 SVG 渲染（`svg` 特性）、`naga` + `wgpu 30` GPU 着色器（`shader` 特性）与 `Access` 能力沙箱（`docs/dev/sandbox.md`）。 |
| **无样式基础控件** | `nsh-base` | 端口自 GPUI Kit，提供行为与无障碍语义（外观 100% 由应用主题控制）：`TextView`（流式增量 Markdown + CommonMark CJK 修正 + **原生 RaTeX/KaTeX 数学公式 `math` 特性 ~230 kB** + 主题驱动 `syntect` 高亮 + HTML reader）、`DiffView`（`imara-diff` + 文件索引 + Review）、`Editor`（`ropey`）、`RichEditor`、`Terminal`（纯 Rust `vte`）、`DataTable`、`Dock`、`SplitView`、`Resizable`、`Command`、`Combobox`、`Select`、`Menu`/`MenuBar`、`HoverCard`、`Sheet`、`AlertDialog`、`Tabs`、`Tree`、`Plot`、`Avatar`。 |
| **macOS 后端** | `nsh-platform-macos`, `nsh-platform-apple` | **AppKit + Core Animation + CoreText**（最低 **macOS 14.0**，`crates/nsh-cli/src/apple.rs:42`）。非交互纯叶节点经 `CALayer` 装箱免建 `NSView`；TextView 在引擎线程经 CoreText 排版，主线程仅绘制；`WKWebView` 严格延迟加载，仅在显式声明 `ViewKind::WebView` 时创建（`crates/nsh-platform-macos/src/native.rs:17-55`）。 |
| **Windows 后端** | `nsh-platform-windows` | **Win32 + Direct2D + DirectWrite**（最低 **Windows 10 1809**，`docs/dev/windows.md`）。全部 UI 自绘至 flip-model swap chain；仅 WebView2（`webview2-com`）以 DirectComposition 合成子 `HWND`。 |
| **Linux 后端** | `nsh-platform-linux` | **GTK 4 + Pango + Cairo**（最低 **GTK 4.14**，`README.md`）。WebView 经 `libloading` 运行时按需 `dlopen` `libwebkitgtk-6.0-4`，常态不加载 WebKitGTK（`crates/nsh-platform-linux/Cargo.toml:14`）。 |
| **双开发模式对比** | ① 纯 Rust（关闭 `js` 特性） ② 混合 TSX（`nsh-js` + `quickjs-jit 0.15.0`） | 模式①应用 UI 全部以 Rust `#[component]` + 信号编写，**完全不链接 QuickJS，零 JS 虚拟机**。模式②使用 Solid 风格 NSH TSX 渲染至原生视图，同样**无法直接运行现有 React 19 DOM + Tailwind CSS 代码**，且须在 macOS 保留 `allow-jit` 并维护 416 条 RPC 的 `nshm` 跨语言 FFI。 |
| **更新与测试基建** | `nsh-updater`, `nsh-testing`, `nsh-cli` | `nsh-updater` 提供 Ed25519 签名清单 + zstd 二进制差分 + HTTP Range 断点续传 + SHA-256 校验 + 原地原子替换；`nsh-testing` 提供无窗口 `Headless` 驱动与 `work_counts()` 回归断言。 |

### 1.3 前置实证资产与 `nsh 0.9.0` → `v0.10.1` 能力跃迁

既有实验分支 `origin/PeerAgent/exp-nsh-native-app @ 1737e045d`（21 commits / 90 files / +39,827 LOC）已在三端 CI（`macos-15` / `windows-latest` / `ubuntu-latest` X11 + headless `weston` Wayland）完整验证了纯 Rust NSH 技术路线：包括真实 Core 会话恢复、10,000 条消息虚拟列表锚点、审批/交接/拍板卡、多文件 `DiffView`、真实 `NSTextInputClient`/RichEdit IME 组合态护栏、无弹窗隐藏态 2x Retina PNG 抓图（`2560×1720`）、零私有 Apple API 静态扫描、确定性 CycloneDX 1.5 SBOM、WCAG AA 自动验图及隔离无桥 `web_view_html` 攻击面矩阵（`attacks.js`）。

相较 `0.9.0`，**`nsh v0.10.1` 已补齐几乎全部桌面生产级关键短板**：
1. **Window Model v2 多窗口一等支持**：不可见 App Host + `WindowKind::{Normal, Dialog, Panel, Popup, Overlay}` + `QuitMode::{Platform, LastWindowClosed, Explicit}` + `on("reopen")` / `on("lastWindowClosed")`，关闭主窗不误杀后台托盘与 Daemon；
2. **自定义交通灯偏移全屏修复**：`TitleBarOptions { style: Hidden, height, controls_offset, controls }`（`v0.10.1` #6520 / #6366），精确 1:1 复刻 `height = 48px`、`controls_offset = (16, 18)` 与标题栏点击透传；
3. **三端原生系统托盘**：`DesktopCommand::SetTray` 原生支持 macOS `NSStatusItem`（SVG 自动模板反色 + `onClick` 返回屏幕 `Bounds`）、Windows `Shell_NotifyIconW` v4（`TaskbarCreated` 重建）、Linux `StatusNotifierItem` + `dbusmenu` + Wayland XDG activation token；
4. **零空转节能调度**：`v0.10.1` #6547 彻底停止 macOS 空闲滚动的 display-link 唤醒与 32ms commit 轮询，#6660 对 Windows 按帧率上限节流，#6548 复用文本栅格表面，#6631 动画中跳过空闲 GC；
5. **剪贴板、拖拽、全局热键与富文本补齐**：三端图片剪贴板（上限 48 MB）与 `readFiles`、三端原生文件/目录/承诺文件拖拽、macOS Carbon `RegisterEventHotKey` 零辅助功能权限弹窗全局快捷键、原生 RaTeX/KaTeX 数学公式、原生 `vte` 终端、多窗口焦点与 Emoji 变体选择符修复（#6343/#6336/#6331/#6517），以及主题驱动 `syntax-*` 配色（**彻底消灭 `0.9.0` 的全部配色 patch**）。

**已核实的上游硬约束（须在实现中显式适配）**：
- 最低操作系统版本：**macOS 14.0+**（因 `NSView` displayLink）、**Windows 10 1809+**、**Linux GTK 4.14+**；
- Windows / Linux 不支持每窗口独立原生菜单栏（统一由自绘顶栏按钮与 `Menu.popup` 承接）；
- Windows WebView2 受 DirectComposition 子窗口层级约束（与 §2 D3 聚焦减法定位天然契合）；
- `nsh-base` 不内置 Mermaid 渲染器（通过 `TextView` `MarkdownPlugin` 离线无桥沙箱渲染缓存解决，见 §6.3）；
- `nsh-base/highlight` 默认依赖 `dep:two-face`（按 §7.4 许可证审计与上游拆分双轨处置）；
- `nsh package --target macos` 自 `0.10.0` 起未传 `--sign` 不签名且不产出更新归档（#6154），生产打包统一使用仓库自有 `scripts/package-desktop-nsh.mjs` 确保零 QuickJS、P01 精确布局与 SBOM 确定性。

---

## §2 · 主人拍板的顶层架构决策与硬不变量（Owner-Locked Architectural Decisions）

2026-12-20（Item #593，`e10438`），项目主人正式拍板以下三大顶层选型与四项不可违背的架构硬不变量，作为 `v0.2.0-rc.1` 研发与验收的唯一最高契约：

### 2.1 三大顶层架构决策

| 编号 | 决策主题 | 正式冻结决议（Owner-Locked） | 核心工程依据 |
|---|---|---|---|
| **D1** | **开发语言模式** | **纯 Rust 原生模式（关闭 QuickJS / `js` 特性）** | 零 JS 虚拟机、零 Chromium、零 Node、零 macOS JIT 豁免；UI 与 `LocalCoreClient` 进程内零序列化直调；直接承接 `exp-nsh-native-app` 三端实证资产与静态类型安全。 |
| **D2** | **首发平台节奏** | **`v0.2.0-rc.1` 一次三端同步齐发** | 同步交付 macOS `arm64`（Developer ID `82672N97RP` 签名+公证+staple+P01 绑定）+ Windows `x64`/`arm64`（含 ~40 行轻量 NSIS 过渡包装器兼容 `rc.55` `NsisUpdater`）+ Linux `x64`（AppImage / `.deb` / `.tar.gz` + ~60 行 `AppImageInstaller` 自替换适配）完整安装器与双更新清单，不割裂现有三端发布矩阵与老用户升级通道。 |
| **D3** | **内嵌浏览器定位** | **聚焦减法，改为轻量受控预览 `WebView`** | 彻底移除 Electron 1,800+ LOC 内嵌多标签浏览器（7 个主进程控制模块 + 独立浏览器窗 `NativeBrowserWindow` 复杂状态机）；Agent 全部网页操控 100% 走 [ADR 149](./149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md) Rust CDP（`crates/peer-browser`）；离线 HTML/SVG Canvas、Mermaid、OpenUI 交互结果（[ADR 118](./118-openui-interactive-results-and-runtime-boundaries.md)）与渠道账单校准（[ADR 142](./142-channel-local-monthly-spend-budget-and-isolated-sync.md)）按需启动隔离无桥受控 `WebView`（零宿主桥、`incognito(true)` + `allow_navigation(vec![])` + 128-bit CSP nonce；账单校准独占隔离会话存储），工作台浏览器 Tab 简化为轻量受控预览 `WebView`。 |

### 2.2 四项不可违背硬不变量（Hard Invariants）

1. **硬不变量 I1 · 纯 Rust 原生壳与零 JS VM 边界**：生产桌面主进程严禁启用 `nsh` `js` 特性，严禁链接 QuickJS / V8 / Chromium / Node，macOS Hardened Runtime 保持 **0 项 JIT/动态内存豁免**；`WebView` 仅作按需延迟创建的隔离沙箱/受控预览载体，常态 0 常驻 WebView 进程，且严禁暴露任何宿主全量 RPC 桥。
2. **硬不变量 I2 · 零字节 Schema 改动 & 零数据/钥匙串迁移**：`crates/peer-store/src/matter/v10/schema.sql` 必须保持 **0 字节改动**（`git diff --stat crates/peer-store/src/matter/v10/schema.sql` 全程为空）；保留 `CFBundleIdentifier = com.peeragent.desktop`、`CFBundleExecutable = Peer Agent`、Team ID `82672N97RP`、`Contents/Resources/bin/{peer-native,peer-credential-helper}` 同构布局与 `~/.peer-agent/` 全量目录结构，确保老用户升级后**零数据迁移、零钥匙串弹窗、零重新登录**，且 CLI 抽签 Helper 链路（`prepare-macos-cli-helper.mjs`）零中断。
3. **硬不变量 I3 · Frost v2 1:1 视觉与品牌零妥协**：完整复刻 Paper / Obsidian 全套语义 Token、A×G 双级激活（Azure 严禁上 CTA/激活填充）、零蓝焦点环、无描边纯色分段控件、`224px`/`276px` 全幅设置中心、字节同源原版 SVG 猫猫头像（`19°` 倾斜头 + 独立贴边小爪 + `Peer Core` 徽章留白）、98 枚精工 SVG 零 Emoji/符号字符、macOS 倾斜实心猫三态托盘（空闲 0 定时器），并由 `check-nsh-ui-conventions.py` 与双主题 2x Retina 离屏像素验收强门禁把关。
4. **硬不变量 I4 · 三端双清单无缝跨壳升级 + Wave 0–6 只读基线对照 + Wave 7 彻底删除 Electron**：`v0.1.0-rc.55`（Electron）老用户通过 macOS Squirrel.Mac（`beta-mac.yml`）、Linux AppImage（`beta-linux.yml`）、Windows NSIS 过渡包装（`beta.yml`）一键直升 `v0.2.0-rc.1`，随后由 `nsh-updater`（Ed25519 + zstd 差分，读 `beta.json.sig`）接管后续增量更新；列车分支 `PeerAgent/v0.2.0-rc1-train` 在 Waves 0–6 保持原 `apps/desktop/` 只读作 1:1 像素与行为对照基准，Wave 7 验收全绿后一次性彻底删除 `apps/desktop/electron/`、`apps/desktop/renderer/`、`electron*` / `playwright-core` 依赖再发 `v0.2.0-rc.1`。

### 2.3 与既有 ADR 的显式 Supersedes / Amends / Retains 边界

| 关联 ADR | 本文演进 / 修订范围 | 完整保留与继承的条款 |
|---|---|---|
| [ADR 165](./165-thin-desktop-shell-rust-core-convergence-and-legacy-retirement.md) | 承接其 §8「新壳平滑接入」预留，正式锁定 `longbridge/nsh v0.10.1` 为 `v0.2.0-rc.1` 唯一原生桌面壳，明确于 Wave 7 物理退役 Electron 残余 Class A/B 壳体与 950 文件 React Renderer，并补充 `LocalCoreClient` 7 项生产增量。 | Class A/B/C 三类边界铁律、416 条 `peer-native` RPC 单核收口、通用无壳依赖 `oauth.prompt`、P01 同包签名绑定、零字节 `v10/schema.sql` 改动与最大化减法退役边界。 |
| [ADR 133](./133-unified-rust-core-and-dual-host-architecture.md) | 将双宿主中的 Desktop 宿主从 Electron 推进至纯 Rust NSH 原生宿主，实现 Desktop + CLI + Core 全栈纯 Rust 统一。 | Rust Core 唯一底层内核与能力主链、`@peer-agent/protocol` 与 `@peer-agent/cli` 长期公开 npm 入口、CLI 零 Desktop 依赖。 |
| [ADR 158](./158-conversation-rendering-2-0-inline-sandbox-html-and-100x-streaming.md) | 会话区四层渲染在纯 Rust NSH 中由原生 `nsh-base::TextView`（流式增量 Markdown + CJK + 原生 RaTeX/KaTeX + 主题驱动代码高亮）与隔离无桥 `web_view_html`（离线 HTML/SVG Canvas + Mermaid 离线渲染缓存）落地，不再依赖 DOM/highlight.js/katex/iframe。 | 四层分层语义、审批/提问/权限卡 100% 由宿主原生控件绘制、沙箱禁联网/禁同源/禁宿主桥/512 KiB 预算红线与不内联进 ≤ 8 KB 静默摘要规则。 |
| [ADR 149](./149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md) | 正式退役 Electron 侧 1,800+ LOC 内嵌多标签浏览器、`NativeBrowserWindow` 复杂状态机与旧 Electron `<webview>` `HostBridgeCdpTransport` 依赖；Agent 网页执行 100% 收敛至 `crates/peer-browser` Rust CDP（`managed_isolated` / `explicit_attach`），工作台浏览器 Tab 收窄为轻量受控预览 `WebView`。 | Rust CDP 1.3 引擎、`AxSnapshotEngine`、`TargetManager`/`ProcessReaper`、`BrowserOriginScope` Vault 规则与多模态截图核验回执。 |
| [ADR 154](./154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md) | Gate 1–5 零泄漏发版防线全面迁移至纯 Rust NSH 三端流水线：以 L1 `nsh_testing::Headless` + L2 三端静默离屏 2x Retina/WCAG/IME/零私有 API + L3 真包/SBOM/跨壳热更新实机门禁替代 Playwright-Electron 检查。 | 全平权多 Runtime、对话原地无缝切换引擎 + 静默续接、单次 Worker Run 冻结、Manifest 同源、`Peer Core` 徽章留白与 Owner Local Build UAT Gate。 |
| [ADR 61](./61-beta-to-stable-channel-graduation.md) | 桌面更新引擎由 `electron-updater` 演进为 `nsh-updater`（Ed25519 签名 + zstd 差分），并在 `v0.2.x` 过渡期并行发布 `electron-updater` YAML 与 `nsh-updater` JSON/SIG 双清单以承接 `v0.1.0-rc.55` 跨壳跃迁。 | `auto` / `beta` / `stable` 三档偏好语义与 `auto` 通道从预发布向正式版的客户端单向自动毕业机制。 |
| [ADR 142](./142-channel-local-monthly-spend-budget-and-isolated-sync.md) / [ADR 118](./118-openui-interactive-results-and-runtime-boundaries.md) | Google AI Studio 隔离账单同步与 OpenUI 交互式结果改由按需隔离受控 `WebView` 承载，完全移除主进程 `llmConfigStore` 读盘与特权 Renderer `@openuidev/react-lang` 宿主耦合，统一经 `LocalCoreClient` 与 Rust Core 协作。 | 账单隔离会话、用户亲手登录与显式确认边界；OpenUI 程序/数据快照/交互状态独立持久化、禁用任意脚本与非授权能力边界。 |
| [ADR 163](./163-single-logical-conversation-unified-sqlite-kernel-and-worker-mailbox.md) / [ADR 164](./164-general-purpose-task-domain-single-presentation-and-chronological-timeline.md) | 零改动承接单逻辑主聊、`matters.sqlite` v10 零 DDL 真值内核与 `MatterPresentationV1` 12 表面单一投影；NSH 全部表面直接反序列化 `MatterPresentationV1`，绝不新建前端私译状态表。 | ADR 163 十条硬不变量、ADR 164 7 层通用任务域与自然时间轴、以及「本地先测、定版再 CI」与主人真包验收纪律。 |

---

## §3 · 目标架构与组件拓扑（Target Architecture & Component Topology）

### 3.1 纯 Rust NSH 桌面整体架构与安全沙箱边界

```mermaid
flowchart TD
    subgraph NativeDesktop["Peer Desktop 原生进程 (apps/desktop-nsh · 纯 Rust NSH v0.10.1 · 零 JS VM / 零 Electron)"]
        subgraph WindowHost["Window Model v2 多窗口与原生壳层 (Class A)"]
            MainWin["主窗口 (WindowKind::Normal · 无边框 48px 顶栏 · 三浮卡)"]
            ResWin["独立资源窗 (WindowKind::Normal · 文档/代码/Diff/目录多标签)"]
            TrayPop["系统托盘与状态浮窗 (SetTray 倾斜实心猫 + WindowKind::Popup · 60s 回收)"]
            OsInt["OS 原生集成 (菜单 / Carbon 热键 / 文件选择与拖拽 / 剪贴板 / Dock / FDA 浮窗)"]
        end

        subgraph UiLayer["纯 Rust UI 与视觉单一真源 (零 unsafe · ~35k-48k LOC)"]
            Theme["Frost v2 主题与控件 (Paper/Obsidian Token · 零蓝焦点 · 无描边分段 · 98 精工 SVG)"]
            CatSvg["原版 SVG 猫猫引擎 (resvg 19° 倾斜头 + 贴边小爪 + 引擎角标/Peer Core 留白)"]
            Views["全量业务视图 (工作台 / 对话流 TextView + KaTeX + 静默轨 / 群聊 / 11 分区设置 / 猫猫工坊)"]
            Updater["nsh-updater 客户端 (Ed25519 验签 + zstd 差分 + ADR 61 auto 毕业)"]
        end

        subgraph SandboxWeb["按需隔离受控 WebView 沙箱 (常态 0 进程 · 零宿主全量桥)"]
            CanvasWv["离线 HTML/SVG Canvas 与 Mermaid 渲染 (incognito · 禁导航 · 128-bit CSP nonce · 512 KiB 上限)"]
            PreviewWv["受控预览 WebView / OpenUI / ADR 142 隔离账单校准 (独立数据分区 · 显式确认)"]
        end

        subgraph RpcClient["进程内客户端核 (零 unsafe)"]
            TypedFacade["类型化领域 RPC 门面 (apps/desktop-nsh/src/rpc/ 或 peer-desktop-rpc)"]
            LocalClient["LocalCoreClient (4,710 LOC + 7 项增量 · 控制面高优队列 · 唤醒探活 · P01 移位重绑 · 6 类 host.*)"]
        end
    end

    subgraph RustCore["peer-native 唯一权威内核进程 (416 条 JSON-RPC 2.0 · 单写者)"]
        CoreRpc["peer-core-rpc (0600 UDS / Owner-ACL Named Pipe + 每实例随机 authToken)"]
        CoreDomain["peer-runtime + peer-project-agent (OAuth / MCP / Skills / Matter / 多 Runtime / 账本)"]
        CoreBrowser["crates/peer-browser (ADR 149 统一 Rust CDP 1.3 · Agent 唯一网页执行面)"]
        CoreStore["peer-store 单写者 (~/.peer-agent · matters.sqlite v10 零字节 DDL 改动)"]
        CredHelper["peer-credential-helper (仅 peer-native 经 P01 CDHash + O_NOFOLLOW 验签调用)"]
    end

    subgraph SharedEcosystem["共享生态与远程边界"]
        CliHost["原生 CLI / TUI (peer-native · 复用同签名 Helper 与共享 Daemon)"]
        MobileHost["原生 iOS / Android (ADR 155 · crates/peer-client-core Noise 盲中继)"]
    end

    WindowHost --> UiLayer
    Views -->|"MarkdownPlugin / 离线画布按需渲染"| CanvasWv
    Views -->|"按需预览 / 账单校准"| PreviewWv
    CanvasWv -.->|"仅严格白名单枚举 on_message (deny_unknown_fields)"| Views
    UiLayer --> TypedFacade
    PreviewWv -.->|"仅经宿主转调 llm.providers.list / usage.channelBudget.*"| TypedFacade
    TypedFacade --> LocalClient
    LocalClient -->|"NDJSON JSON-RPC 2.0 (64 MiB 帧限 + 高优取消通道)"| CoreRpc
    CoreRpc -.->|"反向 host.* (ping / openExternal / notification / lease)"| LocalClient
    CoreRpc --> CoreDomain
    CoreDomain --> CoreBrowser
    CoreDomain --> CoreStore
    CoreDomain -->|"P01 签名绑定校验"| CredHelper
    CliHost -->|"共享 Daemon 与 Keychain ACL"| CoreRpc
    MobileHost -->|"daemon-remote-access:* 零信任中继"| CoreRpc
```

### 3.2 三端 `v0.1.0-rc.55`（Electron）→ `v0.2.0-rc.1`（NSH）双清单升级与 P01/Keychain 延续时序

```mermaid
sequenceDiagram
    autonumber
    participant User as 老用户主机 (v0.1.0-rc.55 Electron + ~/.peer-agent)
    participant GH as GitHub Release (v0.2.0-rc.1 双清单产物)
    participant Inst as 平台过渡更新器 (Squirrel.Mac / AppImage / NSIS)
    participant NshApp as 新版 Peer Desktop (v0.2.0-rc.1 纯 Rust NSH)
    participant Core as peer-native Daemon 与 Helper (P01 + Keychain)

    User->>GH: 检查更新 (electron-updater 读 releases.atom)
    GH-->>User: 命中 v0.2.0-rc.1 并返回过渡清单 (beta-mac.yml / beta-linux.yml / beta.yml)
    User->>GH: 下载对应三端过渡包 (macOS .zip / Linux .AppImage / Win NSIS Setup.exe)
    User->>User: 校验 SHA-512 与签名身份 (macOS Team ID 82672N97RP + com.peeragent.desktop)
    User->>Core: installingAppUpdate=true 触发 core.shutdown 优雅关闭旧 Daemon
    Core-->>User: 旧 peer-native 停稳退出
    User->>Inst: 启动跨壳替换 (macOS ShipIt / Linux 原子 rename / Win /S --updated)
    Inst->>NshApp: 原子替换应用二进制并拉起新版纯 Rust Peer Agent
    NshApp->>Core: LocalCoreClient 校验 P01 BundleIdentity (同 BundleID/TeamID/CDHash) 并启动新版 peer-native
    Core->>Core: 只读核验 v10/schema.sql SHA-256 (0 字节变更) 并直连 ~/.peer-agent 与原 Keychain ACL
    Core-->>NshApp: core.initialize 成功 (零迁移 / 零钥匙串弹窗 / 零重登)
    Note over NshApp,GH: 升级完成后的 v0.2.0-rc.2+ 日常增量更新
    NshApp->>GH: nsh-updater 读取 beta.json + beta.json.sig (Ed25519 验签)
    GH-->>NshApp: 下发 zstd 二进制差分补丁 (HTTP Range 断点续传)
    NshApp->>Core: installAndRestart 前优雅发送 core.shutdown
    NshApp->>NshApp: 原地原子替换 (macOS Contents / Win 目录 / Linux AppImageInstaller) 并重启
```

---

## §4 · 18 项 OS 壳能力与 950 文件前端 1:1 能力对账契约（Zero-Drop Parity Contract）

### 4.1 Electron 主进程（Class B 归零 + Class A 18 项精确映射）

在基线 `origin/PeerAgent/dev/0.1.0 @ d0681a902604` 中，Electron 壳体剩余代码量如下：
- `apps/desktop/electron/main/` 生产源码：**99 文件 / 17,918 LOC**（`main.mjs` **781 LOC**；另含 90 测试文件 / 12,763 LOC）；
- `apps/desktop/electron/preload/`：**8 文件 / 1,977 LOC**（`preload.source.cjs` 785、`resource-window.source.cjs` 90、`browser-window.source.cjs` 44 等）；
- **Class B 转发胶水全量归零（~10,400 LOC）**：`classic-core-bridge.mjs`（2,948）、`peer-core-client.mjs`（1,489）、`project-agent-application-service.mjs`（879）、`project-agent-host.mjs`（344）、24 个 `ipc/register-*.mjs` 与 `catalog-ipc-main.mjs` / `trusted-window-registry.mjs`（~2,200）、`peer-core-daemon-handoff.mjs`（182）以及全部 `preload/`（1,977），在纯 Rust NSH 中直接由进程内 `LocalCoreClient` 直调 `peer-native` 416 条 JSON-RPC 方法替代。

**Class A 18 项 OS 壳能力（~9,500 LOC）→ `nsh v0.10.1` 精确 1:1 映射表**：

| # | 现有 Electron 主进程模块（`file:LOC`） | 保留的 OS 壳能力与行为语义 | `nsh v0.10.1` 精确等价实现方案 | 映射成熟度 |
|---|---|---|---|---|
| 1 | `main.mjs` (781)、`desktop-composition-root.mjs` (335)、`main-window-recovery.mjs` (188)、`host-restart*.mjs` (123) | 单实例锁、阶段化启动与有序释放、主窗重建、崩溃恢复、`host:restart`、`bootstrap:get`、`session:get` | `nsh_core::single_instance` + `nsh_core::restart`（`DesktopCommand::Restart`）+ Window Model v2 `QuitMode::Platform` / `on("reopen")` + Rust 启动状态机 | 100% 原生 |
| 2 | `native-window-chrome.mjs` (26)、`window-routing.mjs` (18) | macOS `hiddenInset` 标题栏、交通灯 `{x: 16, y: 18}`（48px 顶栏垂直居中）、全屏态推送、冷启底色防闪白（`#FAFAFB` / `#19191C`） | `TitleBarOptions { style: Hidden, height: Some(px(48.)), controls_offset: Some(point(px(16.), px(18.))), controls: System }` + `WindowState.mode == FullScreen` + `v0.10.1` #6520/#6366 + 原生表面冷启底色 | 100% 原生 |
| 3 | `tray-controller.mjs` (716)、`tray-popover-window.mjs` (228)、`tray-popover-model.mjs` (94)、`tray-icon-paths.mjs` (59)、`tray-copy.mjs` (31) | macOS 倾斜实心猫菜单栏图标（idle / 4 帧 450ms working / needsYou，空闲 0 定时器）、懒创建非激活状态浮窗（60s 隐藏自动卸载回收 RSS）、右键菜单 | `DesktopCommand::SetTray`（三端原生 SVG 模板图标 + `onClick` 返回屏幕 `Bounds`）+ `WindowKind::Popup`（macOS 非激活浮窗，跨全屏 Space、Esc/失焦关闭、60s 卸载视图树） | 100% 原生 |
| 4 | `app-menu.mjs` (195) | macOS 标准应用菜单（About/Edit/View/Window/Quit）、动态快捷键路由、录音期间暂停菜单拦截 | `nsh_core::desktop::Menu`（`setApplicationMenu`、`MenuRole::{About,Hide,Undo,Redo,Cut,Copy,Paste,SelectAll,Minimize,Zoom,Close,Quit,ToggleFullScreen}`）+ `v0.10.1` #6458/#6455 | 100% 原生 |
| 5 | `shortcut-service.mjs` (87)、`computer-use-hotkey.mjs` (43) | 应用内可自定义快捷键 + Computer Use 全局急停热键 | 窗口/应用级 `keymap.bind` + `DesktopCommand::RegisterGlobalShortcut`（macOS Carbon `RegisterEventHotKey` 零辅助功能权限弹窗、Win32 `RegisterHotKey`、Linux） | 100% 原生 |
| 6 | `ipc/register-workspace-ipc.mjs` 等原生对话框与拖拽 | 文件/图片/目录原生选择器、拖拽文件/目录到输入框获取真实路径 | `nsh_core` `Picker::{pick_files, pick_images, pick_folder}` + `file_drop`（AppKit / Win32 OLE `CF_HDROP` / GTK4 `GdkFileList`） | 100% 原生 |
| 7 | `clipboard` 与渲染层粘贴 | 纯文本/HTML/图片粘贴（截图直贴附件）与文件列表读取 | `nsh_core` `Clipboard::{read_text, write_text, write, read_image, write_image, has_image, read_files}`（三端支持 ≤ 48 MB 图片） | 100% 原生 |
| 8 | `editor-launch-service.mjs` (264)、`open-path-application-service.mjs` (155)、`editor-preference-service.mjs` (86)、`product-links.mjs` (28) | 外部打开链接、在 Finder/Explorer 显示路径、探测并唤起本机编辑器（VS Code/Cursor/Zed/Xcode/Terminal） | `nsh_core::open_url` + 轻量纯 Rust OS 适配模块（`open -R` / `explorer /select,` / `xdg-open` + 本机编辑器二进制探测移植） | 原生 + 轻量 Rust OS 胶水 |
| 9 | `mac-app-icon.mjs` (64)、`dock-icon-paths.mjs` (15)、系统通知与角标 | macOS Dock 随深浅外观动态切换图标（`icon-macos-dock.png` / `-dark.png`）、系统通知点击直达会话与未读角标 | `nsh-platform-apple::notifications` + Win/Linux `notifications` + `nsh-platform-macos::dock` + `objc2-app-kit` `NSApplication::setApplicationIconImage`（~30 LOC Rust） | 原生 + ~30 LOC AppKit 胶水 |
| 10 | `nativeTheme` 外观与系统偏好跟随 | 跟随 OS 深浅色、高对比度与减少动态效果（`prefers-reduced-motion`） | `nsh-platform-*::system` 原生推送 `Appearance::{Light, Dark}`、`reduce_motion`、`accent_color`、`lifecycle`、`wake_count` | 100% 原生 |
| 11 | `page-canvas-host.mjs` (135) | 离线 HTML/SVG Canvas 隔离预览（禁外网、禁 preload、禁下载/弹窗、512 KiB 预算、strict CSP） | `nsh_core::element::web_view_html` + `incognito(true)` + `allow_navigation(vec![])` + 128-bit CSPRNG CSP nonce + `#[serde(deny_unknown_fields)]`（已在 `exp-nsh-native-app/src/views/web.rs` 实证通过安全攻击测试） | 100% 已实证 |
| 12 | `resource-window-controller.mjs` (244) 等 9 文件 (~760 LOC) | 独立原生资源窗（交互式结果、文档/代码/Diff/目录多标签、历史导航、划词反馈） | Window Model v2 多开 `WindowKind::Normal` 独立窗口（共享同一 Rust 引擎与 `LocalCoreClient`，零跨窗序列化成本） | 100% 原生 |
| 13 | `embedded-browser-host.mjs` (748)、`browser-control-registry.mjs` (190)、`browser-window-controller.mjs` (172)、`browser-panel-reveal-coordinator.mjs` (170)、`browser-selection-feedback.mjs` (158)、`embedded-browser-commands.mjs` (155)、`browser-core-application-service.mjs` (194)、`provider-billing-sync.mjs` (258) | **按 D3 聚焦减法处置**：移除 1,787 LOC 内嵌多标签浏览器主进程控制面与独立浏览器窗复杂状态机；Agent 网页操控全归 Rust CDP（`crates/peer-browser`，ADR 149）；工作台保留轻量受控预览 `WebView`；保留 ADR 142 渠道账单校准隔离 `WebView`；`appshot:capture` 交轻量化原生截屏封装或 `peer-computer-use` | NSH 按需 `WebView`（轻量受控预览 + 账单校准独立隔离存储，读写经 `llm.providers.list` / `usage.channelBudget.*` RPC）；Agent 浏览器全走 `crates/peer-browser` | 聚焦减法 + 隔离 `WebView` |
| 14 | `startup-os-permissions.mjs` (322)、`full-disk-access-drag-float.mjs` (698)、`browser-fda-drag-application-service.mjs` (148) | macOS Full Disk Access 受保护目录探测、跳转系统隐私设置、拖拽应用图标到系统设置浮窗 | 纯 Rust `std::fs::read_dir` 探测 + `open_url("x-apple.systempreferences:com.apple.preference.security?Privacy_AllFiles")` + NSH `WindowKind::Panel`/`Popup` 浮窗 + AppKit `NSDraggingSession` 文件拖出（~120 LOC Rust） | 原生 + ~120 LOC AppKit 拖出 |
| 15 | `auto-updater.mjs` (601) 等 8 文件 (~1,208 LOC) | `auto`/`beta`/`stable` 三档与 ADR 61 单向毕业、每小时静默检更、不自动下载、进度条/卡顿看门狗、一键重启安装 | `nsh-updater`（Ed25519 验签 + zstd 差分 + Range 断点续传 + `installAndRestart`/`installOnQuit`）+ Rust 状态机 + 三端双清单桥接（见 §7） | 100% 原生 + 双清单桥接 |
| 16 | `signed-bundle.cjs` (84) | macOS P01 同包签名校验（`com.peeragent.desktop` + `peer-native` + `peer-credential-helper` + `CDHash` + 移位实时复验） | 已内建 `crates/peer-core-rpc/src/local_client/p01_bundle.rs`（578 LOC），补齐运行期 `(dev, ino, ctime_ns)` 指纹监测与自动 `rebind_bundle`（见 §6） | 95% 已内建 |
| 17 | `slow-timer-probe.mjs` (457)、`diagnostics-export.mjs` (28) | 主线程卡顿/长定时器诊断、诊断包导出 | `nsh_engine::perf` 帧耗时统计 + Rust 诊断快照汇出（复用 Core `diagnostics.*` RPC） | 100% 原生 |
| 18 | 反向 `host.*` 回调（`main.mjs`） | `host.ping`、`host.openExternal`、`host.notification.show`、`host.browser.*`、`host.capability.execute`、`host.lease` / `host.yield` | 注册于 `LocalCoreClientConfig.host_handler`（`DefaultReverseHostHandler`），并与 `core.initialize` `externalCapabilities` 精确对齐（见 §6） | 100% 原生 |

### 4.2 950 文件前端表面 1:1 能力收敛清点（`apps/desktop/renderer/src/`）

对基线 `origin/PeerAgent/dev/0.1.0 @ d0681a902604` 全目录清点，现有 React Renderer 共有 **950 个生产文件 / 151,828 LOC**（另含 419 个单测文件 / 49,687 LOC）。借助 `nsh-base` 原生吸收流式 Markdown / KaTeX / 代码高亮 / `DiffView` / `Editor` / `Terminal` / `DataTable` / `Command` / `Select` / `Combobox` / `Menu`，并消除全部 CSS 兼容层、`preload` 声明与 React hooks 样板，全量 1:1 业务表面预计收敛至 **~35,000–48,000 LOC 纯 Rust NSH**：

| 原 Renderer 目录 | 生产文件 | 生产 LOC | 测试文件 | NSH v0.10.1 目标落点与收敛说明 |
|---|---:|---:|---:|---|
| `project-agent/` | 375 | 68,569 | 163 | `BotListShell` 三浮卡主壳、`WorkspaceRoster`（置顶猫瓷砖 / 子任务抽屉 / `RosterPeekCard` / 右键菜单 / 团队分组 / `BotSidebarTools`）、中栏自然时间轴与静默编排轨（ADR 162/164）、拍板/交接/审批原生卡、三合一 `ComposerRuntimeCapsule` + 工作树基线选择 + 图片/文件附件、右栏 `MatterDetailView`（三区单焦点 + 协作日志 + `TaskWorkspaceView`）、群聊（`GroupThread` / `GroupEditor` / `@提及`）、`BotAvatar` + `CatAvatarWorkshop` + `BotSettingsTab`、`UsageQuotaModal`、`BotOnboarding` |
| `chat/` | 102 | 19,623 | 67 | 基于 `nsh-base::TextView` 落地流式增量 Markdown + CJK + 原生 RaTeX/KaTeX + 主题驱动代码高亮 + Mermaid 离线沙箱插件 + 消息引用与编辑事务 + IME 组合态护栏 + `Cmd+K` 全局命令/会话搜索 + 输入预测幽灵文本 |
| `app/` | 125 | 17,129 | 57 | 全幅 `SettingsPage`（4 组 11 分区，见下表）+ `FullDiskAccessStartupGate` + `BrandStartupLoader` + Overlay 叠层与未保存修改拦截（Guarded Navigation） |
| `workbench/` | 150 | 16,343 | 77 | 右栏工作台 Tab（`plan` / `files` / `documents`[Preview/Source/原生 `DiffView`] / `directories` / `changes` / Pages / 轻量受控预览 `WebView` / `launcher` / `interactive`）、Window Model v2 独立 `NativeResourceWindow`、离线 HTML/SVG Canvas、OpenUI 交互结果（ADR 118）、资源编辑草稿与提交连续性、划词反馈（**退役独立 `NativeBrowserWindow` 复杂多标签浏览器窗**） |
| `styles/` | 19 | 8,972 | 14 | 全部收敛为编译期单一真源 `apps/desktop-nsh/src/ui/theme.rs`（Paper / Obsidian 语义 Token、圆角阶梯、阴影与布局常数） |
| `settings/` | 20 | 4,706 | 4 | 执行引擎中心（`RuntimeEngines` + `RuntimeEngineDetail` + `AddRuntimeWizard` + `managedInstallWizard`）与统一用量/归因热力图（`UsageStatsPanel` + `UsageTrend` + `UsageAccountLayers` + `UsageAttribution`） |
| `assets/` | 68 | 3,907 | 0 | 品牌、引擎与 UI 静态 SVG 资产，随二进制编译期嵌入 `icons.rs` / 资源目录 |
| `ui/` | 37 | 3,557 | 12 | 98 枚精工 SVG（`PeerIcon`）+ `CraftedObjectIcon` + `src/ui/controls.rs` 通用表单/无描边分段/开关/下拉/模型选择器 |
| `capabilities/` | 21 | 3,376 | 4 | Skills 商店（Marketplace / SkillHub / 严守 ADR 136 保留的 Qoder 市场）安装管理与 MCP 能力清单 |
| `preload/` | 5 | 1,629 | 0 | **彻底归零**（由纯 Rust `LocalCoreClient` + 类型化门面直接取代） |
| `automations/` | 9 | 1,359 | 20 | 例行任务 / 自动化列表、运行记录、提议审批、暂停/重试 |
| `appearance/` | 8 | 1,188 | 0 | 外观主题面板（Paper/Obsidian、玻璃透明度、字号、代码字号、差异标记） |
| `(root)` | 5 | 817 | 0 | Window Model v2 窗口入口分流：Main、`tray-popover`、`resource`（原 `browser-resource` 按 D3 退役），彻底删除 `clientApi.ts` 胶水 |
| `tray/` | 2 | 365 | 0 | `WindowKind::Popup` 原生托盘浮窗（状态概览、进行中/需关注 Bot 列表、一键聚焦主窗） |
| `components/` + `diagnostics/` | 4 | 288 | 1 | 辅助控件与诊断导出界面 |
| **合计** | **950** | **151,828** | **419** | **100% 业务表面全覆盖；前端与壳胶水整体收敛为 ~35,000–48,000 LOC 纯 Rust** |

**设置中心 4 大组 / 11 个正式分区 + 3 个兼容路由别名 1:1 对账表**（源码锚点 `settingsNavigation.ts:3-25`、`SettingsPage.tsx:100-185`）：

| 设置分组 | 正式分区 ID | 必须 1:1 承接的核心内容 | 兼容路由别名 |
|---|---|---|---|
| **个人** | `general` / `appearance` / `instructions` / `shortcuts` | 通用与工作树默认偏好、外观与排版、全局规则与用户记忆（ADR 148 Item #212）、自定义快捷键与录音拦截 | `git` → `general` |
| **AI** | `runtimes` / `providers` / `routing` / `usage` | 执行引擎中心（`276px` 左栏 + 安装向导）、模型渠道（`276px` 左栏 + OAuth 通用 `oauth.prompt` + ADR 142 预算与隔离校准）、分工路由、四层统一用量趋势与归因热力图 | `model` / `models` → `providers` |
| **安全与连接** | `rules` / `remote` | 授权与权限（内嵌 `WorkspaceVault` + Computer Use 急停热键 + OS 沙箱）、移动端扫码配对与零信任中继（ADR 155 `daemon-remote-access:*`） | — |
| **应用** | `updates` | 版本信息、`auto`/`beta`/`stable` 更新通道（ADR 61）、发布说明与诊断包导出 | — |

---

## §5 · Frost v2 1:1 视觉与品牌零妥协契约（Visual & Brand Fidelity Contract）

所有色值、圆角、阴影、SVG 几何路径与排版规则均提取自基线 `origin/PeerAgent/dev/0.1.0` 生产源码，在 `apps/desktop-nsh/src/ui/theme.rs` 建立**编译期单一真相源**，禁止任何视图文件散落裸 Hex 色值、违禁焦点环或替代字符图标。

### 5.1 Paper / Obsidian 双主题精确语义 Token 表

源码锚点：`apps/desktop/renderer/src/styles/tokens.css`（L60–290 Paper；L560–715 Obsidian）、`settings-page.css:28`、`provider-settings.css:71`、`runtime-engines.css:61`、`scripts/check-ui-conventions.mjs:1-90`。

| 语义层级 | 权威 Token 名 | Paper（浅色）精确值 | Obsidian（深色）精确值 | NSH v0.10.1 落地与静态守卫 |
|---|---|---|---|---|
| **环境壳层（Chrome）** | `--chrome-canvas` / `--chrome-sunken` | `#EFEFF1` / `#E4E4E8` | `#151518` / `#101012`（中性哑光黑曜石，RGB 通道差 ≤ 7） | 窗口底层配合 `Backdrop`（macOS `NSVisualEffectMaterial::Sidebar` + 半透明着色）；严禁旧蓝灰偏色与顶部亮白高光线 |
| **内容纸面（Paper）** | `--paper-base` / `--paper-sheet` / `--paper-raised` / `--paper-sunken` | `#FAFAFB` / `#FAFAFB` / `#FFFFFF` / `#EFEFF2` | `#19191C` / `#19191C` / `#212125` / `#131316` | 三浮卡主框架（左栏列表 / 中栏对话纸面 / 右栏工作现场浮卡）依靠 `AdaptiveColor` 与发丝描边建立层级，零横线分隔、零框里套框 |
| **控件与分段（Control）** | `--control-fill` / `--control-fill-hover` / `--control-composer` | `#EFEFF2` / `#E6E6EB` / `#FFFFFF` | `#28282D` / `#313137` / `#212125` | **分段控件纯色实块无描边**（等价复刻 `check-ui-conventions.mjs:59` `segmentedStrokeSelector` 规则） |
| **双级激活（A × G）** | A 级（Bot 多行卡）`--chrome-glass-row-active`；G 级（单行键帽 / 主 CTA）`--chrome-keycap-bg/fg` | A: `rgba(255,255,255,0.82)`；G: `#1A1B1E` / `#FAFAFB` | A: `rgba(255,255,255,0.09)`；G: `#E6E8EC` / `#121316` | **红线：Azure 绝不上 CTA 或激活填充**；主 CTA 与分段激活块恒为石墨/柔白键帽 |
| **文字阶（Graphite）** | `--graphite-base` / `--graphite-soft` / `--graphite-mute` | `#1A1B1E` / `#585B64` / `#A4A8B2` | `#F2F3F5` / `#A1A5AE` / `#585C66` | 统一无衬线字体栈（`Inter` / 系统 sans / `PingFang SC` / `Noto Sans SC`），等宽代码栈 `IBM Plex Mono` / `JetBrains Mono` / `SF Mono` |
| **焦点环（零蓝铁律）** | `--ui-focus-color` / `--ui-focus-ring` | `rgba(26,27,30,0.56)`（2px，offset 2px） | `rgba(242,243,245,0.60)`（2px，offset 2px） | 封装 `keyboard_ring()` 仅键盘焦点显露中性石墨/柔白环，**全仓 Rust 静态门禁禁止蓝色焦点环** |
| **同心圆角阶梯** | `--ui-radius-{detail,sm,chip,control,row,inset,sheet,panel,popover,pill}` | `4 / 6 / 8 / 10 / 10 / 12 / 14 / 16 / 18 / 999 px` | 同左（启用 macOS/Windows `v0.10.1` 连续圆角） | `nsh-core` `rounded(px(...))` 严格引用主题常量 |
| **阴影（仅限 2 场景）** | `--shadow-card` / `--shadow-popover` | 浮卡 `0 10px 28px rgba(26,29,33,.10)`；浮层 `0 6px 20px rgba(26,29,33,.07)` | 浮卡 `0 12px 30px rgba(0,0,0,.34)`；浮层 `0 6px 20px rgba(0,0,0,.20)` | 列表项与普通卡片零阴影（`--shadow-row: none`） |
| **设置中心全幅布局** | 导航栏 `224px` + 右浮卡全幅；引擎/渠道左栏 `276px` + 右区 `1fr` | `224px` / `276px` / `1fr` | 同左 | Taffy Grid/Flex 精确锁死 `224px` 与 `276px`，右区满铺无多余最大宽截断 |

### 5.2 字节同源原版 SVG 猫猫头像（`BotAvatar` + `botCatParts`）

源码锚点：`apps/desktop/renderer/src/project-agent/BotAvatar.tsx`（L1–260）、`botCatParts.ts`（L1–145）、`botChannelBadge.ts`、`ExecutorIcon.tsx`（L1–120）：
- **几何与配色 100% 字节同源**：
  - 画布 `viewBox="0 0 100 100"`，8 种毛色（`black/circle` `#2E2F36`、`calico/square` `#FFFDF8`、`ginger/pill` `#F4A45B`、`siamese/arch` `#F5E9D6`、`blue/hex` `#8D99AE`、`tuxedo/diamond` `#363840`、`ragdoll/triangle` `#FDFBF7`、`silver/star` `#DCE2E8`），8 套浅/深柔彩背景主题（如 `#DFE8FF`/`#243150`），描边墨色 `CAT_INK = #241F1E`；
  - **精确头部倾斜**：`<g transform="translate(-8, 12) rotate(19 42 62)" stroke-linecap="round" stroke-linejoin="round">` 承载双耳、轮廓、斑纹 `CatMarkings`、腮红、5 态表情（`idle` / `gaze` / `alert` / `smile` / `asleep`）、鼻嘴胡须、头饰 `head` 与颈饰 `neck`；
  - **独立贴边小爪**：`<g transform="rotate(19 75 91)">` 椭圆 `cx=75 cy=91 rx=11 ry=8.5` + 双爪纹，独立于头倾变换紧贴边框右下；
- **纯 Rust 确定性渲染与缓存**：
  - 在 `apps/desktop-nsh/src/ui/cat_avatar.rs` 实现确定性构造器 `cat_avatar_svg(spec, dark, mood) -> String`，送入 `nsh-core/svg`（`resvg` + `tiny-skia`）并按 `(shape, color, dark, mood, head, neck)` 建内存 LRU 缓存；用户上传照片经 Core `project.bot.readAvatar` 字节解码渲染；
  - **右上角执行引擎徽章铁律**：完整复刻 `resolveBotChannelBadge()`——仅外部执行引擎（`claude-code` / `codex` / `opencode` / `gemini-cli` / 其他 ACP）在右上角圆盘（Paper `#FFFFFF` / Obsidian `#2B2F38`）绘制原厂品牌 SVG 轻彩角标；**`Peer Core`（`peer`）严格留白，禁止“猫套猫”或自绘多余角标**；
  - **右下角状态点**：严格由 `MatterPresentationV1` 状态语义渲染实心圆点 + 表面色描边环。

### 5.3 macOS 倾斜实心猫三态托盘与零空闲定时器铁律

源码锚点：`apps/desktop/scripts/tray-icon-artwork.mjs`（L1–55）、`tray-controller.mjs`（L24–95）、`tray-popover-window.mjs`（L1–60）：
- **三态矢量直出（零 PNG 预烘焙）**：
  - **Idle**：`IDLE_HEAD` + `translate(0, -0.5) rotate(14 12 13)`（实心黑 `#000000`，macOS `NSStatusItem` 自动作为模板图随系统深浅菜单栏反色）；
  - **Working**：`WORKING_HEAD` + 四角星 `STAR`（4 帧循环，帧间隔 `450ms`：`angle` `11° / 14° / 17° / 14°`，`starScale` `0.78 / 1.04 / 0.68 / 0.92`，`starOpacity` `0.78 / 1.00 / 0.68 / 0.92`）；
  - **NeedsYou**：`NEEDS_YOU_HEAD` + 右上提醒圆点（`cx=20.8 cy=4.1 r=2.35`）；
- **零空闲定时器铁律**：仅当 `working_count > 0 && !reduced_motion && !screen_asleep` 时运行单个 `450ms` 定时器；切入 `idle`、`needsYou`、减少动态效果或系统息屏时**立刻销毁定时器（0 次/分钟唤醒）**；
- **按需浮窗与 60 秒内存回收**：左键点击托盘由 `nsh` 回调精确屏幕 `Bounds` 定位 `WindowKind::Popup` 非激活浮窗，失焦或 Esc 立即隐藏，隐藏满 **60 秒** 销毁浮窗视图树回收 RSS；右键弹出原生 `NSMenu`（最近 5 个 Bot/会话 + 更多二级菜单 + 打开主窗 + 退出）。

### 5.4 98 枚精工 SVG 零字符图标与 `check-nsh-ui-conventions.py` 静态门禁

- 全部 **98 枚** `PeerIcon`、`CraftedObjectIcon` 与 `runtimeBrandCatalog` 品牌 SVG 编译期嵌入 `apps/desktop-nsh/src/ui/icons.rs`，结合主题前景色经 `resvg` 渲染；
- 新增 CI 必过静态检查脚本 **`scripts/check-nsh-ui-conventions.py`**（替代原 `scripts/check-ui-conventions.mjs` 的前端规范门禁）：扫描 `apps/desktop-nsh/src/` 强制拦截：
  1. 任何 UI 字符串中的 Emoji、Unicode 箭头或替代符号字符；
  2. 主题文件 `ui/theme.rs` 与猫猫色板 `ui/cat_avatar.rs` 之外的裸 Hex 色值；
  3. 任何蓝色焦点环或把 Azure 用作按钮/激活背景；
  4. 分段控件上的违禁描边或列表项上的违禁阴影；
  5. 任何绕过 `MatterPresentationV1` 的私有状态文案翻译表。

---

## §6 · `LocalCoreClient` 7 项增量扩展与安全 / P01 边界（`LocalCoreClient` Extensions & Security Boundary）

### 6.1 现有基线与 7 项聚焦增量

`origin/PeerAgent/dev/0.1.0 @ d0681a902604` 中的 `crates/peer-core-rpc/src/local_client/`（**4,710 LOC、零 `unsafe`**：`mod.rs` 1,364、`lifecycle.rs` 1,535、`host_handler.rs` 239、`p01_bundle.rs` 578、`tests.rs` 994）已具备并发多路复用、64 MiB 帧限、`$/cancelRequest`、`broadcast` 事件流、`retire_daemon` 版本移交与 macOS P01 校验器。为 100% 替代 Electron 壳，在 Wave 0 补齐以下 **7 项聚焦增量（不改写 JSON-RPC 线协议与 `v10/schema.sql`）**：

| # | 增量能力 | 精确设计契约与实现落点 |
|---|---|---|
| **1** | **控制面高优队列与有界写队列** | 借鉴 `exp-nsh-native-app/src/core_rpc/transport.rs:50`，为 `project.bot.stopResponse`、`project.bot.cancelSession`、`$/cancelRequest`、`core.ping`、`core.shutdown` 开辟独立高优发送通道并配总写队列背压上限，严防大文件读写或密集流推送阻塞用户的“停止生成”动作。 |
| **2** | **后台 30s 心跳与息屏唤醒探活** | 补齐已预留 `health_probe_in_flight: AtomicBool`（`mod.rs:536`）对应的 30 秒后台 `core.ping` 周期探测，并暴露 `LocalCoreClient::probe_now(&self)` 供 NSH 收到 `NSWorkspaceDidWakeNotification`（`wake_count()`）时毫秒级探活并自愈休眠断链。 |
| **3** | **事件通道 `Lagged` 重建语义** | 当 UI 暂时挂起导致 `tokio::sync::broadcast` 返回 `RecvError::Lagged(n)` 时，显式发出 `LocalCoreEvent::ResyncRequired { lagged }`，并在重连后发出 `ConnectionState::Connected { generation }`，驱动 NSH 状态树幂等拉取权威快照，杜绝静默丢事件。 |
| **4** | **macOS 运行期 `.app` 移位自动 `rebind_bundle`** | 对齐 `signed-bundle.cjs:56-75`，在 `p01_bundle.rs` 缓存 `.app` 与同胞二进制的 `(dev, ino, ctime_ns)` 指纹；在系统唤醒或凭据类 RPC 前复验，检测到用户在线拖动或重命名 `.app` 时自动重采 `BundleIdentity` 并调用 `client.rebind_bundle()`，校验失效则 fail-closed 弹出受控重绑提示。 |
| **5** | **Windows / Linux 打包路径解析补齐** | 扩展 `lifecycle.rs:295-355` 的 `resolve_binary_path`，在 macOS `Contents/Resources/bin/peer-native` 与同目录候选之外，补充 `<exe_dir>/resources/bin/peer-native(.exe)` 与 `<exe_dir>/bin/peer-native(.exe)`，100% 匹配三端安装目录布局。 |
| **6** | **6 类反向 `host.*` 完整桌面注册表** | 覆盖 `crates/peer-core-rpc/src/` 全部 6 类反向宿主回调：`host.ping`、`host.openExternal`、`host.notification.show`、`host.browser.*`（按 D3 仅保留必要预览/外链降级语义）、`host.capability.execute`（仅限经白名单声明的纯 OS 宿主能力，严禁回流业务逻辑）、`host.lease` / `host.yield`，并与 `core.initialize` 中的 `externalCapabilities` 精确一致。 |
| **7** | **类型化领域 RPC 门面** | 在 `crates/peer-desktop-rpc`（或 `apps/desktop-nsh/src/rpc/`）为高频调用域（`project.*`、`classic.*`、`settings.*`、`workspace.*`、`fs.*`、`git.*`、`resource_edit.*`、`interactive_results.*`、`page.*`、`usage.*`、`runtime.*`、`vault.*`、`bus.*`、`notifications.*`）提供强类型 Rust Request/Response struct，禁止业务视图手工拼 `serde_json::json!`。 |

### 6.2 macOS P01 同构包结构、Hardened Runtime 零豁免与 Keychain 延续

- **同构 `.app` 目录布局（100% 兼容 `p01_bundle.rs`、`sibling.rs` 与 `prepare-macos-cli-helper.mjs`）**：
  ```text
  Peer Agent.app/
    Contents/
      Info.plist                       # CFBundleIdentifier = "com.peeragent.desktop"
                                       # CFBundleName = "Peer Agent", CFBundleExecutable = "Peer Agent"
                                       # LSMinimumSystemVersion = "14.0"
      MacOS/
        Peer Agent                     # 纯 Rust NSH 二进制 (Developer ID 82672N97RP · Hardened Runtime · 0 JIT 豁免)
      Resources/
        icon.icns                      # App 图标
        app-icons/                     # macOS Dock 深浅色图标 (托盘使用编译期 SVG 模板)
        bin/
          peer-native                  # Developer ID 82672N97RP · Identifier = "peer-native"
          peer-credential-helper       # Developer ID 82672N97RP · Identifier = "peer-credential-helper" · 含 peer-helper-version:<ver>!
        capabilities/                  # 本地能力 Manifest JSON
        marketplace/                   # Skill Catalog 与审核 zip
        assets/nsh-updater.json        # Ed25519 公钥与频道配置
        THIRD_PARTY_NOTICES.md         # 审定开源许可声明
        sbom-macos-arm64.cdx.json      # 确定性 CycloneDX 1.5 SBOM
  ```
- **Hardened Runtime 权限收紧**：彻底删除 Electron 被迫开启的 3 项高风险豁免——`com.apple.security.cs.allow-jit`、`com.apple.security.cs.allow-unsigned-executable-memory`、`com.apple.security.cs.allow-dyld-environment-variables`；主程序 Entitlements 仅保留 `com.apple.security.network.client` 与 `com.apple.security.files.user-selected.read-write`（按需启动的 `WKWebView` 在 macOS 独立 XPC 进程内受系统自行隔离，不污染宿主）。
- **零数据迁移与零钥匙串弹窗**：继续直读 `~/.peer-agent/`（支持 `PEER_DATA_HOME` / `PEER_AGENT_HOME`）；因 `CFBundleIdentifier`、Helper `Identifier` 与 Team ID `82672N97RP` 100% 不变，升级后 Keychain ACL 完整延续，且 `release.yml` 中 `scripts/prepare-macos-cli-helper.mjs` 继续从 `Peer-Agent-<ver>-arm64.zip` 抽签过的 Helper 供 CLI 包使用，桌面与 CLI 共享钥匙串零中断。

### 6.3 离线 HTML/SVG Canvas、Mermaid 与受控预览 WebView 安全沙箱

- **离线 HTML/SVG Canvas（`page-canvas`）与 Mermaid 渲染器硬约束**：
  1. 严格使用 `nsh_core::element::web_view_html` + `.incognito(true)` + `.allow_navigation(vec![])`（`Root::capabilities_json` 中 `webview.hosts = []`）；
  2. 每次渲染使用操作系统 CSPRNG（`getrandom`）生成唯一 **128-bit CSP nonce**（`default-src 'none'; img-src data:; style-src 'nonce-…'; script-src 'nonce-…'; connect-src 'none'; base-uri 'none'; form-action 'none'; object-src 'none'; frame-src 'none'`）；
  3. 严禁注入任何宿主全量桥接对象；全部 `on_message` 负载经 `#[serde(deny_unknown_fields)]` 严格枚举反序列化并限制字节上限，继续过 `exp-nsh-native-app` 的 `attacks.js` 攻击矩阵门禁；
  4. 离线画布维持 `512 KiB` 单文件硬上限与 `page.get` 校验；Mermaid 通过复用式无网/无桥 `incognito` `WebView` 离线渲染为 SVG 并按内容摘要缓存，供 `TextView` `MarkdownPlugin` 经 `resvg` 高效回显。
- **ADR 142 渠道账单校准与受控预览 WebView**：仅在用户显式触发时创建独立隔离数据分区的 `WebView`，严禁向页面注入特权 RPC 桥，任何预算配置读/写均由 Rust 宿主侧经 `llm.providers.list` 与 `usage.channelBudget.*` 完成并保留用户显式确认闸。
- **能力执行治理链 100% 守恒**：一切文件读写、Shell、Git、MCP、Skills、授权审批均留在 `peer-native` 内走 `Capability Provider -> Manifest -> Runtime Projection -> Tool Call -> PermissionGrant -> Host Settlement`，NSH 界面绝不以点击、定时器或前端文本冒充权限或执行事实。

---

## §7 · 三端打包、跨壳升级桥接与三层静默测试体系（Packaging, Upgrade Bridge & Testing）

### 7.1 三端同步打包与签名公证矩阵（`v0.2.0-rc.1`）

生产打包统一由仓库自有编排脚本 **`scripts/package-desktop-nsh.mjs`**（演进自 `exp-nsh-native-app/lab/package_macos.py`）驱动 `cargo build --locked --release` 并精确装配 `peer-native`、`peer-credential-helper`、资源目录、开源声明与确定性 SBOM，避免黑盒依赖 `nsh package` 预编译 runner。

| 维度 | macOS `arm64` | Windows `x64` / `arm64` | Linux `x64` |
|---|---|---|---|
| **产物形态** | `Peer Agent.app` + `Peer-Agent-<ver>-arm64.dmg` + `Peer-Agent-<ver>-arm64.zip` | 便携目录 + `Peer-Agent-<ver>-win-<arch>.zip` + 轻量 NSIS 过渡安装器 `Peer-Agent-Setup-<ver>.exe` | `Peer-Agent-<ver>-x64.AppImage` + `Peer-Agent-<ver>-x64.deb` + `Peer-Agent-<ver>-x64.tar.gz` |
| **签名与公证** | Developer ID Application（Team ID `82672N97RP`）+ Hardened Runtime（**0 JIT 豁免**）+ `xcrun notarytool` 公证 + `xcrun stapler staple` + `codesign --verify --deep --strict` + P01 绑定复验 + `prepare-macos-cli-helper.mjs` 复抽 Helper | 维持现有签名策略并附 `SHA256SUMS.txt`（后续可平滑接入 EV/Trusted Signing） | 未签名并附 `SHA256SUMS.txt` |
| **系统运行要求** | macOS `14.0+`（系统内置 AppKit / CoreText / WebKit，零外置依赖） | Windows `10 1809+`（系统内置 Win32 / Direct2D / DirectWrite + WebView2 静态加载器） | `libgtk-4-1` (`>= 4.14`)、`libpango-1.0-0`、`libdbus-1-3`；仅开预览 WebView 时 `dlopen` `libwebkitgtk-6.0-4` |
| **过渡桥接清单（供 `v0.1.0-rc.55`）** | `beta-mac.yml`（正式版 `latest-mac.yml`）指向签名公证的 `.zip`（含精确 `sha512` 与 `size`） | `beta.yml`（正式版 `latest.yml`）指向轻量 NSIS 过渡安装器 `.exe`（支持 `/S` + `--updated`） | `beta-linux.yml`（正式版 `latest-linux.yml`）指向 `.AppImage` |
| **NSH 原生清单（供 `v0.2.0-rc.1+`）** | `beta.json` + `beta.json.sig`（正式版 `latest.json` + `.sig`，Ed25519 签名 + zstd 二进制差分） | 同左（`nsh-updater` 原地替换文件，日常更新不再反复拉起安装器） | 同左 + 约 60 LOC `AppImageInstaller` 适配（基于 `$APPIMAGE` 原子 rename 自替换） |

### 7.2 三端跨壳无缝升级桥接机制与版本工具链约束

1. **macOS Squirrel.Mac（`ShipIt`）桥接**：`v0.1.0-rc.55` 内 `PeerGitHubProvider` 经 `releases.atom` 拉取 `beta-mac.yml`；`ShipIt` 仅校验 Bundle 级身份（`CFBundleIdentifier = com.peeragent.desktop`、Team ID `82672N97RP` 与公证有效），并在 `main.mjs:706` 关闭旧 `peer-native` 后原子替换 `/Applications/Peer Agent.app` 并拉起 NSH 新版。Wave 6 必须以真实签名的 `v0.1.0-rc.55` `.app` 副本对本地回环 feed 完成 100% 实机更新验收。
2. **Linux AppImage 桥接**：`v0.1.0-rc.55` `AppImageUpdater` 拉取 `beta-linux.yml` 校验 SHA-512 并原子替换当前 `.AppImage` 后 `exec` 新版；NSH 侧补充 ~60 LOC `AppImageInstaller` 适配 `$APPIMAGE` 原子替换，确保 `v0.2.0-rc.1` → `rc.2+` 延续单文件 AppImage 一键增量更新。
3. **Windows NSIS 过渡包装器桥接**：`v0.1.0-rc.55` `NsisUpdater` 拉取 `beta.yml` 后会向安装器传入 NSIS 静默参数 `/S` 与 `--updated`，而 `nsh-cli` 默认 Inno Setup 仅识别 `/VERYSILENT` 会导致弹窗或静默失败。因此在 Windows 打包链中维护约 40 行 `makensis` 过渡包装脚本封装 NSH 产物目录，使 `rc.55` 老用户零感知一键升级；升级进入 `v0.2.0-rc.1+` 后，日常增量更新全面交由 `nsh-updater` 原地替换与 zstd 差分接管。
4. **ADR 61 `auto` 通道单向毕业与版本矩阵保护**：
   - Rust 更新状态机完整保留 [ADR 61](./61-beta-to-stable-channel-graduation.md) 的 `auto` / `beta` / `stable` 语义（每小时静默检更、不自动下载、卡顿看门狗、`installAndRestart` 前发送 `core.shutdown`）；
   - `scripts/check-version.mjs` 与 `scripts/stamp-version.mjs` 纳入 `apps/desktop-nsh/Cargo.toml`（`peer-desktop-nsh`）同步锁版，Wave 7 移除 `apps/desktop/package.json`；
   - **`scripts/rc-upgrade-matrix.mjs`（L78）必须显式追加历史跨次版本基线 `v0.1.0-rc.55`**，防止版本号从 `0.1.0` 升至 `0.2.0-rc.1` 时按 `releaseBase` 过滤退化为空矩阵。

### 7.3 替代 Playwright-Electron 的三层全静默自动化测试体系

现有 ~230 个依赖 Electron/Playwright 的脚本全面收敛为以下三层纯原生测试体系，严守**全静默、零弹窗抢焦点、三端 CI 量化断言**：

| 测试层级 | 运行位置与速度 | 强制门禁内容与验收标准 |
|---|---|---|
| **L1 · 无头逻辑与交互单测** | `cargo test`（毫秒级，三端并行） | **`nsh_testing::Headless`**：驱动真实 NSH 响应式引擎与 Taffy 布局，零窗口零 OS 权限执行 `press` / `type_text` / `submit` / `press_key` / `scroll` / `right_click` / `wait_for` / `on_dialog`，并断言 **`Headless::work_counts()`** 防止多余重排/挂载回归。 |
| **L2 · 三端全静默离屏 2x Retina 像素 / WCAG / IME / 零私有 API 门禁** | 三端 CI（`macos-15`、`windows-latest`、`ubuntu-latest` X11 + Wayland） | **macOS**：`NSApplicationActivationPolicy::Prohibited` + 隐藏 `NSWindow`（强断言 `windowVisible == false && windowFocused == false && !app.isActive()`）经 `cacheDisplayInRect_toBitmapImageRep` 直出 **2x Retina 无损 PNG（`2560×1720`）**，覆盖 Paper/Obsidian 双主题全部核心页面与 11 分区设置中心，执行基线 SSIM/Diff 像素验收 + `contrast.py` WCAG AA 自动验图 + `s3-input.mjs` 真实 `NSTextInputClient` IME 矩阵 + `private_api.py` 零私有 Apple API 静态审计。**Linux**：`xvfb-run` + `openbox`（X11）与 `weston --backend=headless-backend.so`（Wayland）双后端执行 `desktop_ci.py`。**Windows**：隐藏 Win32 窗口 + Direct2D 离屏抓图 + `desktop_ci.py` + Win32 RichEdit IME 矩阵。**全仓静态门禁**：`check-nsh-ui-conventions.py`、`cargo fmt --check`、`cargo clippy --workspace --all-targets -- -D warnings` 与 `#![forbid(unsafe_code)]`（仅受限 OS 桥接胶水模块在经审计边界内隔离且 0 私有 API）。 |
| **L3 · 真包 E2E、确定性 SBOM 与跨壳升级实机门禁** | 本地签名真包 + 发布前验证（承接 ADR 154 Gate 1–5 & Owner Local Build UAT Gate） | 真打包态 + 真 `peer-native` 冷启 / Finder 极简 PATH / 重度老用户脏数据 60 秒热空闲（实测空闲 CPU `< 0.1%`、0 托盘空闲定时器） / CycloneDX 1.5 SBOM 确定性比对 / `rc-upgrade-matrix.mjs` 强制实测 `v0.1.0-rc.55` → `v0.2.0-rc.1` 数据与 Squirrel.Mac / AppImage / NSIS 跨壳原地更新回环 / 10 项黄金路径真包冒烟。 |

### 7.4 `two-face` 语法库许可证审计与上游拆分策略

`nsh-base v0.10.1` 的 `highlight` 特性默认依赖 `dep:two-face`。升级至 `v0.10.1` 后虽然 `0.9.0` 的全部配色 patch 均已淘汰，但仍须采用双轨合规策略收口 `two-face`：
1. **即时合规轨（Wave 0 必过）**：通过 `sbom_audit.py` 生成确定性 CycloneDX 1.5 SBOM，逐一核验 `two-face` 嵌入语法包的 SPDX 许可证白名单；若全部满足闭合白名单则完整登记至 `THIRD_PARTY_NOTICES.md` 并直接消费官方 `nsh-base = "=0.10.1"`（避免长期维护 `[patch.crates-io]`）；若存在非白名单语法则在 Wave 0 沿用 `peer-nsh-syntax` 裁剪并保留最小上游补丁。
2. **长期解耦轨**：承接 `exp-nsh-native-app/docs/UPSTREAM_NSH_SYNTAX_RFC.md`，向上游 `longbridge/nsh` 提交将 `default-syntaxes` 从 `highlight` 特性拆分的 PR，实现零补丁、可按需精简语法集的长期维护终局。

---

## §8 · Wave 0–7 原子执行计划与 Electron 彻底退役门禁（Execution Plan & Retirement Gate）

在列车分支 **`PeerAgent/v0.2.0-rc1-train`**（切自 `origin/PeerAgent/dev/0.1.0 @ d0681a902604`）上分 **8 个独立可 `git bisect` 的原子波次**推进。Waves 0–6 保持原 `apps/desktop/` 只读作 1:1 像素与行为比对基线，Wave 7 验收全绿后一次性彻底删除 Electron 再发 `v0.2.0-rc.1`。

### 8.1 Wave 0–7 分波次范围与独立 Definition of Done

| 波次 | 核心实施范围与交付物 | 独立可测验收门禁（Definition of Done） |
|---|---|---|
| **Wave 0 · 底座升级、工作区并入与 `LocalCoreClient` 补齐** | 将 `apps/desktop-nsh` 纳入主仓构建体系（视 `edition = "2024"` / `resolver = "3"` 兼容性采用根工作区成员或 `workspace.exclude` 独立锁文件隔离，严保既有 `crates/` 与根 `Cargo.lock` 零破坏）并升级至 `longbridge/nsh = "=0.10.1"`，清除 `0.9.0` 配色 patch，落地 `two-face` SBOM 审计策略；补齐 `LocalCoreClient` 7 项增量与类型化 RPC 门面；搭好三端 CI 静默构建、2x Retina 离屏抓图、`contrast.py`、`private_api.py`、`sbom_audit.py` 流水线。 | `cargo test --workspace` 与 `apps/desktop-nsh` 全量单测全绿；`LocalCoreClient` 控制面高优抢占 / `Lagged` 重建 / P01 移位重绑单测全绿；三端 CI（macOS / Windows / Linux X11+Wayland）空壳冒烟与静默截图全绿；`v10/schema.sql` diff 为空。 |
| **Wave 1 · Frost v2 主题层、原版猫猫 SVG 引擎、98 精工图标与三浮卡主骨架** | 落地 `ui/theme.rs`（Paper/Obsidian 精确 Token、零蓝焦点环、无描边分段、A×G 双级激活）、`ui/controls.rs`、`ui/icons.rs`（98 枚 SVG + 引擎品牌 SVG）与 `check-nsh-ui-conventions.py`；落地字节同源 `cat_avatar_svg()`（8 毛色 / 8 背景 / 5 表情 / 头颈配饰 / 引擎角标 & `Peer Core` 留白 / 右下状态点）；落地 Window Model v2 无边框主窗（`height=48`、`controls_offset=(16,18)`）与三浮卡骨架（含 `WorkspaceRoster` 置顶瓷砖/子任务抽屉/`RosterPeek`/右键菜单/分组/底部工具栏）。 | Paper/Obsidian 2x Retina 离屏截图与只读 `v0.1.0-rc.55` 逐区域像素+对比度审验通过；8 毛色×配饰×引擎角标回归全绿；`check-nsh-ui-conventions.py` 退出码 0。 |
| **Wave 2 · 对话流核心、Composer 全能输入与群聊** | 基于 `nsh-base::TextView` 落地流式增量 Markdown + CJK + 原生 RaTeX/KaTeX + 主题代码高亮 + 静默编排轨（ADR 162）+ 自然时间轴（ADR 164）+ 原生拍板/交接/审批卡 + 万级消息虚拟列表锚点滚动；落地 Mermaid 离线沙箱插件与离线 HTML/SVG Canvas 沙箱（`incognito` + 128-bit CSP nonce + `512 KiB`）；落地全能 Composer（三合一引擎/模型/强度胶囊、工作树基线、拖拽/选择器/剪贴板截图附件、幽灵输入预测、IME 护栏、高优停止按钮）与多 Bot 群聊（`GroupThread` / `GroupEditor` / `@提及`）。 | `nsh_testing::Headless` 全流程测试（发送/流式中断/拍板/审批/群聊）全绿；macOS `NSTextInputClient` + Windows RichEdit IME 矩阵全绿；Canvas 攻击矩阵（`attacks.js`）100% 拦截。 |
| **Wave 3 · 右栏工作现场（`MatterDetailView`）、工作台全量 Tab 与独立资源窗** | 落地右栏 `MatterDetailView` 三区单焦点 + 协作日志 + 并行运行 + `TaskWorkspaceView`；落地工作台全部 Tab（`plan` / `files` / `directories` / `documents`[Preview/Source/原生 `DiffView`] / `changes` / Pages / 按需 `Terminal` / 轻量受控预览 `WebView` / OpenUI 交互结果）+ 资源编辑草稿与提交连续性 + 划词反馈；落地 Window Model v2 独立 `NativeResourceWindow` 多窗与外部编辑器唤起（VS Code/Cursor/Zed/Xcode/Finder）。 | 多窗口开合/焦点隔离/关窗不退后台验证通过；大补丁 `DiffView` 帧率与对比度验收通过；端到端 `Matter` 交付→合回→冲突解决真 Core 门禁全绿。 |
| **Wave 4 · 11 分区全幅设置中心、Bot 抽屉与猫猫工坊** | 落地全幅设置中心（`224px` 导航 + `276px` 引擎/渠道主从栏，4 组 11 分区 + 3 兼容路由别名，含 OAuth 通用 `oauth.prompt`、ADR 142 隔离账单校准、ADR 136 Qoder 技能市场、Computer Use 急停热键与 ADR 155 移动端扫码配对）；落地 `BotSettingsTab` + 实时交互 `CatAvatarWorkshop`；落地 `UsageQuotaModal`、`Cmd+K` 全局搜索、`BotOnboarding`、`Automations` 与 Skills/MCP 能力中心。 | 11 分区全量 Paper/Obsidian 双主题离屏截图验收通过；未保存修改拦截（Guarded Navigation）与 OAuth 回路测试全绿。 |
| **Wave 5 · 三端系统托盘、OS 深度集成与 `nsh-updater` 更新引擎** | 落地三端原生倾斜实心猫托盘（三态 + 450ms 动画 + 空闲 0 定时器）+ `WindowKind::Popup` 状态浮窗（60s 自动卸载）；落地 macOS Dock 深浅图标切换、原生系统通知点击直达、Carbon 全局急停热键、macOS FDA 探测与拖拽浮窗、Deep Link；接入 `nsh-updater`（Ed25519 验签 + zstd 差分 + ADR 61 `auto` 毕业 + 升级前优雅关 Daemon + Linux `AppImageInstaller`）。 | 静置 10 秒空转 CPU `< 0.1%` 与 0 托盘空闲定时器实测通过；浮窗 60 秒内存回收验证通过；`nsh-updater` 回环全量与差分更新单测全绿。 |
| **Wave 6 · 三端签名公证打包、双清单跨壳升级实机实测与全量性能对账** | 落地 `scripts/package-desktop-nsh.mjs`（macOS `.app`/`.dmg`/`.zip` 签名+公证+staple+P01；Windows `.zip` + ~40 行 NSIS 过渡安装器；Linux `.AppImage`/`.deb`/`.tar.gz`）+ 双更新清单（`beta-*.yml` + `beta.json.sig`）；执行真实签名 `v0.1.0-rc.55` Electron → `v0.2.0-rc.1` NSH 三端跨壳原地更新回环验证与全量性能对账；完成 ADR 154 Gate 1–5 五道零泄漏真包门禁与本地真包实测。 | macOS Squirrel.Mac、Linux AppImage、Windows NSIS 跨壳原地升级 100% 通过且零数据/钥匙串弹窗；`prepare-macos-cli-helper.mjs` CLI 联编通过；`rc-upgrade-matrix.mjs` 覆盖 `v0.1.0-rc.55` → `v0.2.0-rc.1` 全绿；性能达到 §8.3 目标基线。 |
| **Wave 7 · Electron 彻底删除、CI/`release.yml` 切换与 `v0.2.0-rc.1` 发布** | 一次性硬删除 §8.2 全部 Electron 资产与废弃依赖；切换 `.github/workflows/{ci.yml,ci-platform.yml,release.yml}`、`scripts/{check-version.mjs,stamp-version.mjs}` 全面指向 NSH 原生管线；按 [发版流程](../../playbook/release-process.md) 完成三端全量 L2 CI、五道真包门禁 10/10 与**主人本地精确树真包 UAT 明确批准**后合流并打 `v0.2.0-rc.1` 附注 Tag。 | `pnpm ls electron` 输出为空、全仓无任何 Electron/Playwright 运行时残留；`v10/schema.sql` 0 字节改动；三端 CI、L1–L3 门禁与主人实机批准全绿。 |

### 8.2 Wave 7 Electron 彻底删除清单与明确保留资产

- **彻底删除资产（Delete Permanently in Wave 7）**：
  - 目录与源码：`apps/desktop/electron/`（197 文件 / 33,584 LOC）、`apps/desktop/renderer/`（1,369 文件 / 201,515 LOC）、`apps/desktop/scripts/` 中 ~230 个 Electron/Playwright 依赖脚本、`apps/desktop/electron-builder.yml`、`apps/desktop/vite.config.*`、`apps/desktop/index.html`、`apps/desktop/package.json`；
  - NPM 依赖：`electron` (`41.2.0`)、`electron-builder` (`26.0.12`)、`electron-updater` (`6.8.9`)、`@electron/asar` (`3.4.1`)、`playwright-core` (`1.55.0`)、`react` (`19.2.0`)、`react-dom` (`19.2.0`)、`tailwindcss` (`4.3.0`)、`@tailwindcss/vite`、`vite` (`7.2.4`)、`katex`、`highlight.js`、`@openuidev/react-lang`、`thinking-orbs`；同步从根 `package.json` 与 `pnpm-workspace.yaml` 移除 `onlyBuiltDependencies: electron` 及 `electron-winstaller`。
- **明确保留的共享仓库资产（DO NOT DELETE）**：
  - `packages/protocol`（全端协议真源）、`packages/i18n`（多语言文案事实源，经构建脚本生成 Rust i18n 映射与 CLI/Mobile 保持一致）、`packages/runtime-manifest`（Runtime Manifest 单源）、`packages/npm-cli`（`@peer-agent/cli` 公开包）、`apps/gateway`、`marketplace/`（Skill Catalog 与审核包）、`scripts/` 发布/版本/升级矩阵门禁工具链。

### 8.3 量化工程收益目标（macOS `arm64` 生产签名包对照基准）

> 以下目标值综合 `exp-nsh-native-app` 实测数据与 `nsh v0.10.1` 体积剖析制定，作为 Wave 6 性能对账门禁指标，不冒充最终候选已测结果；实测回执随 Wave 6/7 候选树登记。

| 量化指标（macOS `arm64` 生产签名包） | `v0.1.0-rc.55` 基线（Electron 41 + `peer-native`） | `v0.2.0-rc.1` 目标（纯 Rust NSH v0.10.1 + `peer-native`） | 预期收益 |
|---|---:|---:|---:|
| **安装包 `.dmg` 体积** | `~180–230 MB`（Electron Framework >140 MB） | **`~30–45 MB`**（NSH UI 二进制 ~12–18 MB + `peer-native` + Helper + 资源） | 缩小 **5x–7x**（UI 壳体缩小 **>10x**） |
| **冷启动至首帧可交互** | `~1,200–2,200 ms` | **`~80–180 ms`** | 提速 **~10x** |
| **静置空闲 RSS（含 `peer-native`）** | `~280–450 MB`（4+ 进程） | **`~45–85 MB`**（单一 NSH UI 进程 + `peer-native`，无常驻 WebView） | 降低 **5x–6x** |
| **静置 10s 空闲 CPU 占用** | `0.2%–1.5%` | **`< 0.1%`**（`nsh v0.10.1` #6547 零 display-link 空转 + 0 托盘空闲定时器） | 降低 **>10x** |
| **macOS Hardened Runtime 豁免项** | `3` 项高危 JIT/内存豁免 | **`0` 项** | 攻击面实质收窄 |

---

## §9 · 被否决的替代方案与风险登记册（Rejected Alternatives & Risk Register）

### 9.1 被正式否决的替代方案（Rejected Alternatives）

| 替代方案 | 否决核心理由 |
|---|---|
| **方案 R-A · NSH 混合 TSX 模式（QuickJS-JIT + `nshm`）** | NSH TSX 基于 Solid 信号与原生 `<View>`/`<Text>`，同样无法复用现有 React 19 DOM + Tailwind CSS 代码，仍需全量重写；却额外引入 `quickjs-jit 0.15.0` VM、被迫在 macOS 保留 `com.apple.security.cs.allow-jit` 豁免，并须为 416 条 JSON-RPC 维护跨语言 `nshm` FFI 序列化层。 |
| **方案 R-B · NSH / Tauri 全屏 `WebView` 套壳复用 React** | 换汤不换药：仍常驻系统 WebKit/WebView2/WebKitGTK 渲染/网络/GPU 多进程（`200–350 MB`），须在 WebView 内暴露 400+ 条 `postMessage` 高危特权桥而摧毁“WebView 零宿主桥”安全红线，且三端浏览器引擎样式与滚动惯性割裂，违背彻底淘汰 Web 壳目标。 |
| **方案 R-C · `v0.2.0-rc.1` 仅先发 macOS，Windows/Linux 推迟至 `rc.2`** | 主人在 Item #593（`e10438`）明确否决分拆节奏：三端同步齐发可保持 `release.yml` 矩阵、文档叙事与 Windows/Linux 老用户通道一致，避免跨平台体验与升级时间线长期漂移。 |
| **方案 R-D · Windows 直接使用 `nsh-cli` 默认 Inno Setup 切断老用户静默升级** | `v0.1.0-rc.55` 的 `NsisUpdater` 向安装器传 `/S` 与 `--updated`，Inno Setup 仅识别 `/VERYSILENT` 会弹窗或静默失败，强迫 Windows 老用户手动重装。采用 ~40 行轻量 NSIS 过渡包装成本极低，即可换取三端 100% 无缝原地跃迁。 |
| **方案 R-E · 1:1 复刻 Electron 1,800+ LOC 内嵌多标签浏览器与独立浏览器窗** | 与 [ADR 149](./149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md)（Agent 全走 Rust CDP）及 [ADR 165](./165-thin-desktop-shell-rust-core-convergence-and-legacy-retirement.md) 减法哲学冲突，且在 Windows 触及 WebView2 DirectComposition 子窗口层级限制，维护成本远高于产品收益。 |
| **方案 R-F · Wave 0 立即删除 `apps/desktop/`** | 丧失开发期现场 1:1 像素截图与交互行为对照基准，极易在 950 文件规模的重建中产生隐性体验回退；保留只读至 Wave 6、Wave 7 一次性清理最安全。 |

### 9.2 系统风险登记册（Risk Register）

| 风险 ID | 风险描述 | 严重度 | 确定性缓解措施与强制验证门禁 |
|---|---|---|---|
| **R1** | **跨壳原地热更新失败**（Squirrel.Mac 签名校验拒绝、Windows `/S` 参数不兼容、Linux AppImage 升级后无法自替换） | 高 | 双更新清单（`beta-*.yml` + `beta.json.sig`）+ 精确保留 `CFBundleIdentifier`/Team ID + ~40 行 Win NSIS 过渡包装 + ~60 行 Linux `AppImageInstaller`；Wave 6 强制实机回环实测 `v0.1.0-rc.55` → `v0.2.0-rc.1`。 |
| **R2** | **151,828 LOC 前端重建出现功能遗漏或视觉漂移** | 高 | Wave 0–6 保留只读 `apps/desktop/` 对照；按 §4 能力对账表与 11 分区设置清点逐波验收；L2 强制 2x Retina Paper/Obsidian 双主题像素 SSIM/Diff + `contrast.py` WCAG AA + `check-nsh-ui-conventions.py` 静态门禁。 |
| **R3** | **Mermaid / 离线 HTML Canvas / OpenUI 沙箱逃逸或性能退化** | 高 | 强制 `incognito(true)` + `allow_navigation(vec![])` + 每帧 128-bit CSPRNG `getrandom` CSP nonce + 0 宿主桥 + `#[serde(deny_unknown_fields)]` + `512 KiB` 上限；Mermaid 渲染结果按内容哈希缓存；Wave 2 必须 100% 通过 `attacks.js` 攻击矩阵。 |
| **R4** | **macOS 最低系统版本抬升至 `14.0+` 与 Linux `GTK 4.14+` 运行时依赖** | 中 | `Info.plist` 显式声明 `LSMinimumSystemVersion = 14.0`，`.deb` 元数据显式声明 `libgtk-4-1 (>= 4.14)`、`libpango-1.0-0`、`libdbus-1-3`；发行说明与升级前提示明确系统版本门槛，WebKitGTK 保持按需 `dlopen` 缺失时优雅提示而非崩溃。 |
| **R5** | **`two-face` 语法库开源许可证或体积越界** | 中 | Wave 0 以 `sbom_audit.py` 执行确定性 CycloneDX 1.5 + 闭合 SPDX 白名单审计；合规即登记 `THIRD_PARTY_NOTICES.md`，不合规立即启用 `peer-nsh-syntax` 裁剪并推进 `UPSTREAM_NSH_SYNTAX_RFC.md` 上游拆分 PR。 |
| **R6** | **`rc-upgrade-matrix.mjs` 跨次版本（`0.1.0` → `0.2.0`）扫描退化为空集** | 中 | Wave 6 强制更新 `scripts/rc-upgrade-matrix.mjs:78` 显式纳入 `v0.1.0-rc.55` 基线并在 CI 断言矩阵非空，实测真数据升级后 `v10/schema.sql` 零损坏。 |
| **R7** | **Windows WebView2 DirectComposition 层级遮挡（Airspace）** | 中 | 受控预览 WebView 仅在用户显式打开对应工作台 Tab 或账单校准弹窗时挂载，弹出任意原生浮层/菜单/模态框（如 `Cmd+K`、审批卡、设置页）时自动隐藏或收起 WebView 视图，并在 Windows L2 离屏测试中显式验证叠层行为。 |

---

## 修订记录

- **2026-12-20（Item #593，`e10438`）**：初版 Accepted。基于 `Peer-Agent @ d0681a90260465d7ea9a3ceea32afff0be881aee`、`exp-nsh-native-app @ 1737e045d` 与 `longbridge/nsh @ v0.10.1` 六维法医审计，冻结纯 Rust NSH 原生模式（关闭 QuickJS）、`v0.2.0-rc.1` 三端同步齐发、内嵌浏览器聚焦减法为轻量受控预览 WebView、四项不可违背硬不变量、18 项 OS 壳与 950 文件前端 1:1 对账契约、Frost v2 视觉与猫猫/托盘/98 精工 SVG 铁律、`LocalCoreClient` 7 项增量、三端双清单跨壳升级桥接、L1–L3 全静默测试体系及 Wave 0–7 原子实施与 Wave 7 Electron 彻底退役路线。
