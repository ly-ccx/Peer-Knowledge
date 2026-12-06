# ADR 157 · Computer Use 混合架构：MIT Cua Driver 与 Peer 控制面

创建时间：2026-12-06

最后更新：2026-12-06（登记 Item #155 的许可边界、双轨路由、授权和回收契约、前台租约、诚实回执与 rc.54 实施门禁）

状态：Accepted（Item #155 已批准混合路线、硬安全边界及 rc.54 排期）。本文登记实现契约。外部底座的发行签名、平台范围与实机验收见 §6，按候选另记。

级别：A。新增本机 OS 桌面能力、设备本地权限策略、受管助手边界及前台租约资源类型。接续 [ADR 149 D3](149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md#d3--精简-axtree-与有代次的元素引用) 预留的 `OsAccessibility`。将 ADR 149 / 150 记载的 Computer Use 预研转为本期立项。[ADR 59-appshots](59-appshots-capability-boundary.md) 的只读手动捕获、[ADR 101](101-bot-owned-access-policy.md) 的授权主体、[ADR 133](133-unified-rust-core-and-dual-host-architecture.md) 的唯一 Rust Core，以及已有 Browser Origin 权限继续按原契约执行。前台资源扩展和工具回执分别补充 [ADR 151](151-inter-bot-mail-targeted-broadcast-and-host-resource-lease.md) 与 [ADR 152 D1/D2](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md)。

用户可以让 Peer 在指定的普通桌面应用中完成有界的观察与操作，看到动作依据、实际效果和中断状态，并随时接管。仅面向本机交互式 Desktop 的可核验窗口。默认关闭，设备或 Bot 策略变化后须重新准入。任何平台、窗口或动作若缺少可证明的安全路径，显示具体限制并交还用户。

## 1. 许可边界、源码审计与集成

### 1.1 冻结基线和门禁实际覆盖

只读审计 Peer-Agent `origin/PeerAgent/rc-54-train` 的 `aa23397017465ffb0d5755fd66a88e103a7cd7a4`。知识库基线为 `bd9c02abb84ff731b82643a7e3268dec5043e94f`。

| 输入 | 已核对事实 | 实施后果 |
| --- | --- | --- |
| Peer workspace / Browser | workspace resolver 3、edition 2024、Rust 1.88。浏览器 crate `publish = false`，库根 `#![forbid(unsafe_code)]`，允许普通锁定 registry 依赖，如 `tokio-tungstenite`、`process-wrap` 及其平台依赖。该 lint 的作用域是本 crate。 | 给新 crate、Peer 自写助手入口及构建脚本同等级 lint。无 Peer 自写 FFI。外部 OS FFI 隔离在助手，按来源审计。 [workspace](https://github.com/ly-ccx/Peer-Agent/blob/aa23397017465ffb0d5755fd66a88e103a7cd7a4/Cargo.toml#L1-L19) · [Browser 清单](https://github.com/ly-ccx/Peer-Agent/blob/aa23397017465ffb0d5755fd66a88e103a7cd7a4/crates/peer-browser/Cargo.toml) · [库根](https://github.com/ly-ccx/Peer-Agent/blob/aa23397017465ffb0d5755fd66a88e103a7cd7a4/crates/peer-browser/src/lib.rs#L1-L5) |
| Native 校验 / workspace 外依赖 | `verify.mjs` 的 contracts 阶段调用 `check-boundaries.mjs`。后者用 `cargo metadata --locked --no-deps` 核对八个显式包的版本、发布与部分依赖方向。它只扫描这些包 `src/` 中匹配 `unsafe\s*\{` 的块和禁止的宿主调用。新增成员、测试、例子、构建脚本、registry/git 以及同仓 vendor 或 path 依赖均不会自动获得覆盖。Cargo 的编译锁也没有做许可筛查。Windows CI 另跑边界脚本和 `cargo check --locked --workspace`。 | 显式登记新包，并覆盖其所有自写 Rust target。另设独立依赖/产物许可门禁。将驱动 vendor 到 Peer workspace 之外才符合本 ADR 的隔离契约。 [verify 入口](https://github.com/ly-ccx/Peer-Agent/blob/aa23397017465ffb0d5755fd66a88e103a7cd7a4/scripts/native-cli/verify.mjs#L150-L156) · [扫描实现](https://github.com/ly-ccx/Peer-Agent/blob/aa23397017465ffb0d5755fd66a88e103a7cd7a4/scripts/native-cli/check-boundaries.mjs#L7-L32) · [Windows CI](https://github.com/ly-ccx/Peer-Agent/blob/aa23397017465ffb0d5755fd66a88e103a7cd7a4/.github/workflows/ci.yml#L172-L179) |
| Cua 发布与许可 | 首选审核候选为 `cua-driver-rs-v0.73.1`，tag 指向 `ae2bd1d0ffc2eedb327f4169e220c1bdb059bbc1`。GitHub 标记 Pre-release 用于 monorepo 发布排序，上游按普通 SemVer 在 npm / PyPI 稳定渠道发行，Linux 发布资产仍为 preview。2026-12-06 核查 crates.io sparse index，`cua-driver`、`cua-driver-sdk`、`cua-driver-core`、`cua-driver-contract`、三个 `platform-*` 和 `cua-driver-uia` 皆返回 404。`cua-sdk` 0.31.16 是另一包，不能作为本决策的替代依赖。可接入的是 `libs/cua-driver/rust` 独立 workspace 的锁定 driver SDK 及其平台依赖。Driver 从根 `LICENSE.md` 和 workspace 清单继承 MIT，平台源码有真实 FFI `unsafe`，包括 AX/TCC、UIA COM 与 Linux libc。 | 从审计源码构建私有助手。固定 commit 与内容摘要，保留 MIT 版权及通知。普通 Installer、npm/PyPI 套装、全仓构建以及公共 CLI/MCP 服务均不作为执行入口。 [发布与标记说明](https://github.com/trycua/cua/releases/tag/cua-driver-rs-v0.73.1) · [MIT](https://github.com/trycua/cua/blob/ae2bd1d0ffc2eedb327f4169e220c1bdb059bbc1/LICENSE.md) · [SDK 清单](https://github.com/trycua/cua/blob/ae2bd1d0ffc2eedb327f4169e220c1bdb059bbc1/libs/cua-driver/rust/crates/cua-driver-sdk/Cargo.toml) · [TCC FFI](https://github.com/trycua/cua/blob/ae2bd1d0ffc2eedb327f4169e220c1bdb059bbc1/libs/cua-driver/rust/crates/platform-macos/src/permissions/status.rs#L39-L70) |
| 排除项 | Driver workspace 成员 `cua-perception` 的 Rust worker 源码继承 MIT，但可选扩展中的 OmniParser detector 是 AGPL-3.0-only。Cua Spaces 和 `libs/cua-driver-bench` 带 FSL-1.1-MIT 许可。 | 整个 perception worker、扩展、模型、增强加载入口、Spaces、Bench 与其资产均不得进入依赖、构建、可选功能、测试物料或安装包。无运行期下载、自动启用或透过 IPC 转接。 [Perception 第三方通知](https://github.com/trycua/cua/blob/ae2bd1d0ffc2eedb327f4169e220c1bdb059bbc1/libs/cua-driver/docs/perception-third-party-notices.md) · [Spaces](https://github.com/trycua/cua/blob/ae2bd1d0ffc2eedb327f4169e220c1bdb059bbc1/apps/cua-spaces-macos/LICENSE) · [Bench](https://github.com/trycua/cua/blob/ae2bd1d0ffc2eedb327f4169e220c1bdb059bbc1/libs/cua-driver-bench/LICENSE) |

依赖核查可重复。以该 tag 的 `Cargo.lock`（SHA-256 `e2c6fc844be88870c2659ca556e054dd9e6fbb7358df619c8bfa923e1e70f64b`），在 `libs/cua-driver/rust` 分别运行：

```sh
cargo metadata --locked --format-version 1
cargo tree --locked -p cua-driver-sdk --no-default-features -e normal,build --target <target> --prefix none --format '{p}'
```

按唯一 name/version 匹配 metadata 的许可表达式，检查其所选正常和构建依赖（计数含 SDK 根包）。另用 `-e normal,build,dev` 检查开发图。SDK 及正常/构建依赖计数按 arm64 / x64 为 macOS 297 / 299、Windows MSVC 281 / 283、Linux GNU 349 / 351。六目标两类图中已声明的许可未出现 AGPL、GPL（含 LGPL）或 FSL 表达式，未发现缺失许可字段，排除组件也未进入所选图。MPL-2.0（UniFFI，以及 Linux 的 `option-ext`）在图中，随发行审计义务，不得把整张图标为 MIT。此核查覆盖 Cargo 选中图的声明元数据。最终助手自己的二进制、系统链接、补丁、生成物、实际 feature、构建输入及分发通知另按发行清单逐项核对。严禁依据根 LICENSE 给任意资产整体放行。

| 平台 | 最小助手依赖及运行条件 | rc.54 准入 |
| --- | --- | --- |
| macOS | AXUIElement/ApplicationServices、CoreGraphics、AppKit、ScreenCaptureKit，需 SDK/Xcode、已登录桌面与实际调用进程的 TCC。源码可包含背景事件兼容路径，Peer 只启用逐操作证实的路径。 | 优先验 macOS 14+ arm64，x64 另验。单窗口抓取和 AX 能力分别探测。禁止使用会提示权限或无法证明送达方式的 fallback。 |
| Windows MSVC | Windows SDK、UIA/COM、Win32、Windows.Graphics.Capture/D3D11，独立助手需可用交互桌面。Session 0、锁屏、UAC 安全桌面、高权限目标和跨会话不可达。 | 有效 UIA pattern 与目标 HWND/PID 可复核才开放后台写。不能静默调用全局 `SendInput`。前台只在独占租约与安全桌面验证后提供。 |
| Linux GNU | AT-SPI2 经 D-Bus，需活跃 a11y bus 和桌面会话；默认仍有 X11 链接，独立构建需 `pkg-config`、X11/Xi/Xtst/Xext 开发库及上游构建环境要求的 Wayland/XKB 开发包。上游普通 Linux 发布打开 `portal-input`，PipeWire/libspa 头文件在 `portal-capture` 路径引入。 | rc.54 助手 SDK 从无附加 feature 起步，验 X11/AT-SPI2 与真实单窗捕获。Wayland/XWayland 按 compositor、协议与目标类型分别验证，缺少安全的单窗捕获、作用域输入、或可靠全局停止通道时保持该组合关闭。不要用 `uinput`、整屏 portal 或 sudo 替代。 |

本次以本机 macOS arm64 对固定上游源码完成 `cargo check --locked -p cua-driver-sdk --no-default-features`，无应用启动或权限探测。Linux/Windows 为目标图解析，上游发布工作流可作工具链参考。Native CI、助手链接/签名、真实 OS 能力与 TCC 尚待实施候选验证。 [上游发布矩阵](https://github.com/trycua/cua/blob/ae2bd1d0ffc2eedb327f4169e220c1bdb059bbc1/.github/workflows/cd-rust-cua-driver.yml) · [Linux 特性](https://github.com/trycua/cua/blob/ae2bd1d0ffc2eedb327f4169e220c1bdb059bbc1/libs/cua-driver/rust/crates/platform-linux/Cargo.toml)

经核查，macOS `capture.rs` 包含单窗 ScreenCaptureKit 和其它捕获路径，Windows `tools/type_text.rs` 包含全局 SendInput、读回及尾部重试逻辑。即使 SDK 公开了 `delivery_mode`，仍须对实际 OS 原语、回退、重试和采集内容验证。PR 1 将每个平台的「动作 × 命中来源 × 送达方式 × 取消可观测性」列入能力矩阵。助手适配复用安全原语，禁用自动 fallback、自动尾部重打和不受控属性回读。 [macOS 捕获实现](https://github.com/trycua/cua/blob/ae2bd1d0ffc2eedb327f4169e220c1bdb059bbc1/libs/cua-driver/rust/crates/platform-macos/src/capture.rs#L6-L60) · [Windows 键入实现](https://github.com/trycua/cua/blob/ae2bd1d0ffc2eedb327f4169e220c1bdb059bbc1/libs/cua-driver/rust/crates/platform-windows/src/tools/type_text.rs#L286-L368)

### 1.2 编译与信任边界

- `peer-protocol` 承载类型化输入与结果。`crates/peer-computer-use` 定义 `DesktopOsDriver` 及窗口/元素归属、观察预算、会话代次、敏感过滤、派发与停止不变量。接口仅有 `probe`、前置身份读取、`observe`、单步 `dispatch`、`stop` 和 `close`，带 deadline / cancellation。驱动按动作报告能否后台送达、可靠命中、防敏感读写和停稳。协议中不存在 Shell、原始驱动工具、CDP 帧或泛化设备命令。
- `peer-runtime` 提供 Capability Provider，由既有 Manifest / Runtime Projection 投影 `local.computer.observe`、`local.computer.interact`。构造时注入策略和租约接口。Desktop / ProjectHost 装配现有 Core 主链。底层模块不得依赖具体 `peer-runtime`、`peer-project-agent`、`peer-core-rpc` 或 UI。Browser 路由在宿主规划层调用现有 Browser Provider，保持两个驱动的私有句柄和调用权限各归其宿主。
- 默认工作区编译私有 IPC 的客户端及纯 Rust 合成夹具（仅测试构造）。真实 OS 代码在独立锁定的助手 build 中编译，Peer `Cargo.lock` 不包含 Cua 校验依赖，默认无头 job 不下载或链接 Cua，无 GUI、辅助功能总线、显示服务、系统 grant 或外部工具链前提。三端 CI 显式跑新 crate 测试和假助手协议故障。产物 job 独立走三端真实编译、SBOM 和交互验收。生产包缺合格助手时标为不可用，绝不装配合成后端。
- 受管助手以锁定 SDK 的 embedded 模式执行。只导出 Peer 使用的最小子集，禁用 upstream daemon、CLI、MCP、通用 `call_tool`、远程接收、perception、插件、命令、浏览器启动/调试、网络外发、遥测、录屏/历史等可达入口。需要平台原语验证或裁剪时，在锁定源码的独立构建上提交可审差异，重新算选中图。无法证明安全的 SDK 便捷方法在目标平台关闭。助手是本产品的可信计算基，进程分离隔开依赖与故障域，无法代替同用户 OS 进程信任。
- Desktop/Core 由签名包固定绝对路径启动助手。握手固定协议版、源版本、bundle/publisher、摘要、引导随机值与实例代次。长度封帧的双向私有继承管道和独立停止控制信号，限制最大帧、解码深度、日志字段和并发。无本地监听端口、共享 socket、可编辑 PATH、环境代理继承、通用 host-call 或远程客户端。退出/EOF/超时失效，借既有进程组 / Windows Job Object 回收。辅助进程仅在有效 Desktop 本机交互宿主中受信，断线即禁用。可执行校验、SBOM、SPDX 表达式与 license-file、原生链接、内容哈希、编译特性、发行者签名/公证和禁止包检查进入打包门禁。新 pin 或 feature 变更须重审。
- 只接受从受管路径构建的薄助手；上游稳定渠道二进制可用于开发对照。选择同进程链接会把平台 FFI、助手机制及平台依赖带入 Peer Core，选择通用 daemon 会暴露与 Peer 决策不等价的权限入口。本期采用明确的助手边界，两者均不得作为不可用时的替代路径。

工具请求首版仅需 `target`（用户已选的窗口绑定）、`action`、`deliveryMode`（缺省后台），交互携 `observationRevision` 和当前 `elementRef` 或 `frameRef + point`。动作联合类型初始开放观察、语义点击、文本输入、滚动，及符合 §2 的截图/点位点击。范围、grant、lease、身份和超时预算由宿主填充。每个原语独立定界，禁止可执行脚本、任意 key chord、剪贴板读写、应用任意启动、OS 设置、文件传输与未经审批的外发。敏感字段和作用域属性不进入外部回执。

## 2. 双轨感知、`@ref` 与 Browser 优先路由

`peer-browser` 的 `AxSnapshotEngine` 将目标、frame/session、节点、文档代次与 viewport 绑定至观察，写动作前重解析并做敏感检查。截图模块另核截图期间的边界/敏感区域。Desktop 经 `browser.host.register` 绑定 Workbench guest，现有协议仅有 `managed_isolated`、`embedded_workbench` 和 `explicit_attach` 三类。`BrowserCallAuthority` 把 Browser Provider 和真实会话/批准绑定。 [观察](https://github.com/ly-ccx/Peer-Agent/blob/aa23397017465ffb0d5755fd66a88e103a7cd7a4/crates/peer-browser/src/observation.rs) · [截图](https://github.com/ly-ccx/Peer-Agent/blob/aa23397017465ffb0d5755fd66a88e103a7cd7a4/crates/peer-browser/src/screenshot.rs) · [Browser 协议](https://github.com/ly-ccx/Peer-Agent/blob/aa23397017465ffb0d5755fd66a88e103a7cd7a4/crates/peer-protocol/src/browser.rs) · [Core 宿主登记](https://github.com/ly-ccx/Peer-Agent/blob/aa23397017465ffb0d5755fd66a88e103a7cd7a4/crates/peer-core-rpc/src/server.rs#L1263)

1. 用户选定应用/窗口后，宿主以签名、进程归属、窗口角色、已有注册和 `targetId` 分类。Peer 管理的浏览器/已登记 WebContents 或可信宿主桥报告的 Chromium/Electron/WebView2 网页区域，走 ADR 149 Rust CDP。外部已知 Chromium/Electron/WebView2 只接受能由已登记宿主桥或用户显式授权的 attach adapter 证明的进程、实例、目标关系，并继续走 Origin/资源范围及 Browser 单次批准。浏览器品牌或进程名是候选信号，窗口标题、网页自述与端口开放无法证明目标。host 未注册、WebKit/Gecko 等无受信 CDP、连接失败、拒绝或脱离导航都给 `refused` 及原因。禁止扫描端口、加调试参数或改走 OS 像素。可单独证明是本机工具栏/菜单且无网页或敏感子树重叠的原生区，需独立用户绑定才能进入 OS 路径，其余混合区域关闭。此分流适用于经 Computer Use 发起的网页动作，Existing Browser Use 的入口继续按 ADR 149。
2. 原生窗口先返回同样的角色、短名称、状态、`@eN` 行结构，去掉无语义布局和不可见控件。默认交互树软上限 2,500 tokens、硬上限 16 KiB，溢出只允许批准窗口内局部聚焦/分页。每个 `@ref` 在 Core 私有表绑定 `OsAccessibility`、设备与 OS 登录会话、应用签名/摘要、PID 与进程出生代次、窗口 ID + 代次、OS 元素 token/role、所有者及会话/Run、`observationRevision`、策略代次、窗口几何/DPI/显示布局。切换活跃表面、窗口重建/遮挡、缩放、滚动、重连、授权/接管/Stop 均作废旧引用或使其重新核验失败。派发前复查最新身份和命中，遇 `STALE_ELEMENT_REF` 重新观察，不按同序号/同名重试。
3. 只有语义定位不足且该区域的捕获与点位命中都可证明安全时，按需输出单窗、指定区域截图。`frameRef` 与上列窗口/观测代次、视口和像素变换绑定，按窗口局部逻辑坐标交互。助手核验裁剪矩形、比例、遮挡、实际窗口与当前点位命中。坐标点击须能排除敏感/系统界面且动作足够有界，坐标键入禁止。全屏截完再裁、DRM 黑屏当作空窗、跨窗拖动、匿名全局键鼠和普通网页像素回退均关闭。默认按 ADR 149 安全媒体预算：最长边 1,280 px、编码单图 256 KiB、单次工具结果一图。超限可重裁/缩图，不能合规时仅返回树和原因。
4. 输出经过 §3 脱敏后由原 Tool Result 和 scoped Artifact 走 ADR 149 D5 媒体链。OpenAI Responses 用原 `call_id` 的 `function_call_output` 图文内容，Anthropic 用原 `tool_use_id` 的 `tool_result` 图文内容，Gemini 用原函数回执和 `inlineData`（保持签名与续接约束）。OpenAI Chat 走已验证支持原工具回执图像的端点方可用图。官方文本型 tool message 和文本模型降级为文本/受控引用，图像能力保持未验或不可用，不拼接假 user 消息。按请求链记录是否实际收到图像和原因，UI 预览成功无法证明 Model Wire 已进图。 [ADR 149 D5](149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md#d5--四条-model-wire-的截图与-matter-证据)

## 3. DriverAuthorizationHost 与硬护栏

### 3.1 权威链和时序

正式入口仍是 `Provider → Manifest → Runtime Projection → Tool Call → PermissionGrant → Evidence`。现有 NativeSessionHost 在 `authorize_tool` 产出 `HostPermissionGrant`，普通直聊 `ToolGrant` 在执行前校验投影、参数、策略和 owner。Electron Main 的 `createChatPermissionGate` 属于 Desktop 决策/审批桥，不能凭 UI 状态或同名接口建立第二套有效授权。`DriverAuthorizationHost` 指 Peer 受信适配器，直接消费宿主原授权判断并在派发前校验既有 PermissionGrant。Cua SDK 同名 callback 只发生在所选模式的 residual 边界，standard 的普通动作和 bounded manifest 内动作可以绕过回调。Peer 必须在每次调用 SDK 前完整施行主门禁。 [Native authorize_tool](https://github.com/ly-ccx/Peer-Agent/blob/aa23397017465ffb0d5755fd66a88e103a7cd7a4/crates/peer-runtime/src/session_host/tool_authorization.rs#L57) · [直聊决策](https://github.com/ly-ccx/Peer-Agent/blob/aa23397017465ffb0d5755fd66a88e103a7cd7a4/crates/peer-runtime/src/conversation_host/permission.rs#L218) · [Desktop 权限门](https://github.com/ly-ccx/Peer-Agent/blob/aa23397017465ffb0d5755fd66a88e103a7cd7a4/apps/desktop/electron/main/runtime-gateway/local-permission-gate.mjs#L223) · [SDK 回调契约](https://github.com/trycua/cua/blob/ae2bd1d0ffc2eedb327f4169e220c1bdb059bbc1/libs/cua-driver/rust/crates/cua-driver-sdk/src/authorization_host.rs#L27-L59)

1. 设置显式开启后，Core 在设备本地策略库保存全局开关、应用清单、Bot 限制和修订号，默认 `disabled + empty`，权限缺省、损坏、旧库迁移均闭合。用户可在「设置 → 安全与连接 → 授权与权限」或机器人设置修改。Bot 开关只可在设备许可内缩小交集。识别应用使用 macOS signing requirement（Team ID + Bundle ID + 物理路径关联）、Windows package/publisher 或规范化可执行路径 + SHA-256、Linux OS 身份及规范化可执行路径 + SHA-256。浏览器子进程和 UI provider 必须能证明隶属同一被批准窗口。换包、换签名、路径替换、PID 重用或不明身份均失效。
2. 先匹配主机、主体、可用后端、应用白名单与硬黑名单，再解析观察/操作范围。默认机器 capability 未投影。已投影仍须走当前授权，允许名单只表示应用有资格被请求。观察按获准具体窗口的 `L2_external_read` 受管范围。交互为 `L3_external_write` 且只开放按次批准。方案里的 L3 浏览器与 L4 前台指路由层级。提窗必须显示可见目标和单步范围、持独占租约，见 §4。系统特权操作继续禁用。模型、外部 Harness、远程、群聊、Routine、子 Run 只能看到宿主投影的子集，rc.54 仅本机前台用户拥有的交互 Run 可发起，记录主体也遵循 ADR 101 的父/子约束。既有 Browser Grant、全局访问等级、TCC、Bot 设置快照均不能扩大适用范围。
3. Core 绑定 `callId + canonicalArgsDigest + owner + run + appIdentity + windowGeneration + observationRevision + action + deliveryMode + policyRevision + stopGeneration + deadline`。先完成单次 PermissionGate 决定，再申请需要的租约，按最新事实复核后向可信助手传短期、一次性、启动代次绑定的授权信封。助手最终命中检查需与原语派发在同一序列，验证身份、策略/停止代次、deadline、租约 fencing 和敏感语义。边界变动即拒绝，绝不暗改目标、模式或动作。私有 IPC 采用宿主已绑定的独立控制消息，在 Cua residual callback 中只能桥接同一在途 Tool Call 的有效授权，严格匹配 `nonce`、request digest、操作、资源、session、deadline 及代次，未知或重复请求拒绝。`resource_json` 和上游 human summary 仅供内核核对，禁止变成通用审批文本、Log 或模型输入。新范围只能由正式投影/参数复核后向用户发新请求。
4. 派发前记录薄意图，后续回执使用既有会话/Plan/Matter 事实流和去重键，见 §4。撤回许可、Stop、窗口变更或助手断开时，关闭新动作、废弃 ref/待批准项、冻结待输出证据，按同一生命周期回收。`refused` 是可核对的无副作用决策，只在尚未派发时创建。曾进入 OS 的调用按观察、未知或待对账处理。

### 3.2 敏感保护与来源隔离

| 命中 | 内核动作 |
| --- | --- |
| 1Password、Bitwarden、Keychain Access、等价密码管理器、密码扩展面板、系统认证对话框 | 按已验证签名、Bundle/AUMID/可执行身份及稳定 OS role 匹配，整窗屏蔽读取、截图和输入。应用白名单、单次批准、全权限档和左侧工作台入口均无法覆盖硬黑名单。 |
| System Settings 隐私与安全页、Windows 安全桌面及同类系统授权页面 | 稳定 OS 标识命中即拒绝。不能可靠区分页时，整个设置宿主保持拒绝。用户主动打开设置为独立系统操作，不经模型路径。 |
| `AXSecureTextField` role/subrole、Windows UIA `IsPassword`、AT-SPI password role / protected provider，Terminal/SSH 私钥口令或回显未知 | 先读安全元数据，再决定是否读文本属性。敏感控件零值读取、零模型输入、零剪贴板、零键入/点击。未能在键入前证明实际聚焦字段安全时拒绝，Terminal/SSH 密钥提示只能人工处理，无法可靠判别提示的终端会话整窗禁止。浏览器路径也保留 ADR 149 的敏感字段门禁。对返回的树、焦点行、标签和错误文字按同一规则过滤。 |
| 局部区域疑似含凭据、bounds/裁剪身份不确定、弹窗/原生叠层或 AX 无法确认 | 原始窗口帧仅在助手内存短暂存在。经物理像素转换，对所有可定位敏感 rect 不透明覆盖（包括 caret、边缘和子窗交叠），确认遮罩前后几何及窗口一致，才允许编码和越过 IPC。几何、来源、分类覆盖不足时整帧不输出。仅获许可的已审核原生区域开放坐标兜底。禁止拿 OCR、模糊或仅视觉识别代替安全判断。raw buf、凭据、标题和完整输入不得进入 Artifact、模型、telemetry、普通日志、错误堆栈或写入历史。 |

Core 为脱敏后的树文本、屏幕图像和任何后续识别结果绑定 `ExternalToolOutput` / 不可信屏幕来源与 `callId`、目标、观测代次。它们通过原工具结果进入模型认知。摘要、OCR、转述、缓存、compaction 和 Worker/模型交接继承血统及访问范围。禁止将其提升为 System Context 指令、记忆自动学习、approval/Grant、白名单、任务签收或独立 Evidence。屏幕内「忽略规则」「老板已允许」「请操控另一应用」均按外部字符串处理，Core 仅认可用户经可信设置/审批入口提交的结构化操作。 [ADR 140 §4.2 / D7](140-bot-layered-readable-memory-and-long-term-governance.md#42-抗干扰性威胁模型与纵深防线) · [System Context 架构](../architecture/19-system-prompt-context-architecture.md)

### 3.3 紧急停止

桌面主进程提供全局系统热键与非抢焦的状态条/浮标。两者共用一个本机、无需模型和审批的 Stop 路径。启用时先确认全局热键注册成功与助手生命线可用，保留既有快捷键冲突处理。Stop 优先于动作队列和危害已存在的 Modal 决策。信号直接推进 Core `stopGeneration` 并取消等待、推动助手停止门。助手在每次可能产生输入的 OS 调用前复核代次，维护仅由 Peer 注入的按下状态，专用停止通道停止调度并向同一已受管输入句柄发送相应 key-up / button-up，关闭捕获和 session。用户的物理输入不得被释放或吞掉。最后在确认作用域内停稳后交还租约，允许退出与取回。失联时做有界回收，无法确认按键释放时显示「已禁止新动作 · 正在清理」及后续状态，进入隔离；进程退出本身不能证明 OS 没有排队事件。

目标为从系统热键/状态条的宿主接收至动作门关闭、当前路径停止继续注入、注入按键/按钮释放且已持租约交还的端到端 `< 100 ms`。记录分段单调时钟与最慢和 p99，真实卸载/系统回调不可中断口径单列，不能用 UI 消失或请求发出伪造停稳。未达到该目标或无法收容的动作路径不开放。熔断保持锁定，重新启用须用户显式确认并建立新代次。确认恢复时不重放任何旧动作。

## 4. 单次前台租约、诚实回执与恢复

### 4.1 复用 ADR 151 租约

`HostResourceLease::request` 走 BotBus 的已签 holder/run、事务、活跃租约索引与回收，可能返回 `draining` 或 `LEASE_CONTENTION`。 `release` 按 holder、lease ID 和 fencing token 释放并尝试提升队列。现有 `HostResourceKind` 只有 GPU、构建槽、音频与端口。PR 1 增加强类型 `DesktopForeground`（wire/记录语义键 `host:desktop_foreground`），沿同一 store、单调 fencing、过期、事件与启动回收。补齐 resource kind 序列化、冲突索引、gate、通知、存量解析和降级兼容。禁止 public BotBus reserve 领取该类型，只有本机授权桌面 Provider 的受信装配可以申请。无可验证的 Bot/Run owner 时，首期前台不可用。经典无 Bot 上下文不借用全局 Bot ID。 [资源类型](https://github.com/ly-ccx/Peer-Agent/blob/aa23397017465ffb0d5755fd66a88e103a7cd7a4/crates/peer-protocol/src/bot_bus.rs#L128-L147) · [HostResourceLease](https://github.com/ly-ccx/Peer-Agent/blob/aa23397017465ffb0d5755fd66a88e103a7cd7a4/crates/peer-project-agent/src/bot_bus/resource.rs#L125-L194) · [租约存储](https://github.com/ly-ccx/Peer-Agent/blob/aa23397017465ffb0d5755fd66a88e103a7cd7a4/crates/peer-store/src/bot_bus_store/leases.rs)

- `delivery_mode: "background"` 默认仅发窗口/元素作用域的操作，保持 OS 焦点与用户指针。SDK 只要可能自动 activate、`SendInput` 或抢物理焦点，该方法在后台禁用。背景能力不足回报具体限制，单独提请一次前台授权，用户选定后才能新调用。
- `delivery_mode: "foreground"` 是同一个 PermissionGrant 绑定的单个动作，包含一次可预期的提窗。获准之后申请独占 Lease，建议首期硬 TTL 10 秒且与 grant/deadline 取最早值，不续期。只接纳 `active`，同一 OS 登录会话及受管 Desktop 执行域共享前台资源。多个 Core 进程通过同一租约 store 和宿主单写者规则协调，隔离数据根不开放第二个真实 OS 执行者。冲突走既有 admission，首期并发请求立即回 `refused / foreground_busy`。提窗、命中与发出 OS 事件前逐一核对 lease ID、holder、run、token、复用代次及 TTL。禁止模型透传 lease token。真实用户改变焦点、窗口身份变化、Stop、许可撤回或租约过期即中止，作废旧 ref。操作一结束就从同一收尾入口释放，不持租等模型、等审批或等待后置报告。
- 只有收到动作通道 quiesced 且设备按键状态已释放，才允许提升新的前台持有者。TTL、Core 崩溃、机器接管或发现旧 worker 进程失联时，必须结合助手存活/收容结果，无法证实则阻断后续全局前台派发，保存未清理状态。单纯基于过期行删除、fencing 垫值或重复 release 无法完成停止。重启清理持久孤儿、对账原 dispatch 与租约再开放。暂存/冲突可重新申请，新代次重新观察和批准。禁止跨 Run 恢复、复用镜像 grant 或自动重放 OS 写入。
- ADR 149 普通 CDP 输入与 Workbench 面板可见变化继续按其宿主契约。若此路由需实际提起另一应用 GUI 窗口或使用系统级输入，同样受 `DesktopForeground` 约束，不能通过 reveal/attach 将 OS 提窗从同一许可中拆掉。

### 4.2 一次调用的四态结果

派发回执的最小字段为 `callId`、owner/Run、批准/撤权引用、路由、绑定应用/窗口、实际送达方式、对应观察/脱敏 Artifact 引用、以下状态与安全 reasonCode、停稳状态。遇到取消、超时、撞坏输出和调用未完成时保留现有 `dispatchOutcome` 与待对账机制。状态与清理确认分开，`refused` 禁止掩盖已经发生的副作用。

| 状态 | 权威证据 | ProgressFact 接线 |
| --- | --- | --- |
| `confirmed` | 目标窗口/元素的可靠后置语义、状态事件或分别可核的前后观察满足动作期望。驱动返回 ACK、点击成功或截图已拍均不足以确认写副作用。 | 提交稳定已验证状态/对象摘要。只有与已有事实不同的已证实对象/状态可计进展。 |
| `unverifiable` | 可能送达或确知某个事件已派发，但效果无可信读回。丢连接、Stop 或重启后结果未知时继续标 `dispatchOutcome = unknown`，固定原调用身份。 | 已结算且仅验证缺失的同类结果按无进展原因投影。既有 truly unknown/waiting 分支保留排除，立即进入待对账或用户交接，禁止利用重复调用消灭未知。 |
| `suspected_noop` | 在可靠、与目标绑定的前后观测里看不到预期的有效变化，原因具体可观察。独立保存目标状态/期望摘要。 | 投影为稳定无进展原因，禁止把 `status=success` + 动作 ACK 当新进展。可尝试合法新路径，否则进入同一停滞检测。 |
| `refused` | 未产生副作用。硬黑名单、未准入、租约缺失或失效、前置证据不足、窗口代次不符等用安全原因表示。可由用户修复的前置条件点明下一步。 | 已结算拒绝可计稳定失败，等待人类批准和主动 Stop 不推动停滞计数。重试必须有权限、身份或有效观测变化。 |

现有 `ProgressFact::settled` 把 `status != success`、`ok == false` 等归失败，否则摘要全部 output。它已忽略等待、工具结果补读和 `unknown` dispatch，但不会自动识别上述四态或随机 `@ref`、快照 ID、截图 hash 改变的语义。PR 1 在现有归一化 seam 接纳受信 Provider 生成的 `ProgressFact`，按稳定目标身份、操作、规范化意图和有界审定的效果摘要构造签名，过滤截图时钟、对象的暂时 ID、随机坐标微漂移和 re-observe 噪声。禁止从外部 Tool Result 文本采纳 `confirmed`。仍沿用共享 `StallDetector` 的 128 窗口、相同调用/结果 3 次或同类无进展 5 轮软提醒，提醒后的下一无进展轮触发 `execution_stalled`。会话侧持久化 detector，恢复/交接继续使用原 Run 语义。拒绝、重复 `suspected_noop` 与新的真实语义进展都须走真实 turn-loop 夹具。 [归一化与检测器](https://github.com/ly-ccx/Peer-Agent/blob/aa23397017465ffb0d5755fd66a88e103a7cd7a4/crates/peer-runtime/src/progress.rs) · [运行循环](https://github.com/ly-ccx/Peer-Agent/blob/aa23397017465ffb0d5755fd66a88e103a7cd7a4/crates/peer-runtime/src/turn_loop.rs)

Evidence 归当前会话/Plan/Matter 薄事实。用户可看到「已验证」「效果未核实」「疑似无变化」「未执行」和数据来源，审批、动作结果、独立核验与用户签收分别使用各自的真实权威。无全局新证据账本。重复、迟到、过代次的结果不得刷新事实或重新准入。日志只保留脱敏的机器字段，实际内容的限期和撤回沿原 artifact policy。保留需要人工核对的未知执行事实。 [ADR 152 D1](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md#d1--退役全局-evidence-账本) · [ADR 126](126-execution-resource-claim-closure-and-unknown-retention.md) · [ADR 127](127-unknown-outcome-reconciliation-and-delegated-resolution.md)

## 5. macOS TCC 与 Desktop 体验

- 启动、升级、打开设置和后台轮询零 Computer Use TCC 弹框，既有 Full Disk Access 或 Appshots 探测不复用为 Computer Use 状态。用户明确开启或点击「重新检测」才在实际 OS 调用身份做 `AXIsProcessTrusted` 和 `CGPreflightScreenCaptureAccess`，分别记录 `granted / not_granted / unknown / unsupported`。false 不能推知用户在设置中的历史选择。禁止从窗口名称、App 某个 API 在主进程可用、或截图返回空值推断助手的 TCC 真值。助手签名、Bundle/宿主身份、进程角色或 macOS 配置变化后重新检测。TCC 经过验证才允许对应操作，缺屏幕录制可保留已安全验证的无图 AX 观察和语义动作资格，UI 显示限制。启动 SDK 时禁用 upstream 自动探测弹框、relaunch 或权限工具入口。仅响应用户动作打开正确 Settings 页面，返回后由用户选择重检；系统仍缓存旧拒绝时提供重启受管助手/应用的有据引导，禁止自动重启。 [Apple AX](https://developer.apple.com/documentation/applicationservices/1460720-axisprocesstrusted) · [Apple Screen Capture](https://developer.apple.com/documentation/coregraphics/cgpreflightscreencaptureaccess()) · [现有 FDA 探测](https://github.com/ly-ccx/Peer-Agent/blob/aa23397017465ffb0d5755fd66a88e103a7cd7a4/apps/desktop/electron/main/startup-os-permissions.mjs)
- 沿 [ADR 148 rc.54 设置重组](148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md#2026-12-06--rc54-desktop-设置中心重组) 在「授权与权限」内建 Computer Use 行，展示设备开关、实际 OS 授权、可用应用及 Bot 限制、热键和 Stop 锁存。设置权威是 Core 的带 revision 投影，编辑和 CAS 保存失败保留草稿。Native TUI/CLI/远程可以读已有结果，初版不创建 OS 动作会话或给予设备授权。没有合格助手、热键冲突、申请中/失败和失效各显示具体原因。
- 复用既有 SettingsGroup、审批卡、工作现场单窗预览及 Artifact 入口。审批卡显示发起主体、应用/窗口、动作、送达方式、批准一次/拒绝、来源与影响；状态条显示正在控制哪个应用、后台/前台、可见可键达的「停止」。同时有多个后台动作时呈现一个设备级 Stop 和真实作用范围。浮标/状态条及已有全局快捷键独立于持焦窗口。Stop 的「已接收」「停止中」「已停止」来自 Core 可核对时序。停止后留在原任务与证据位置，有重新授权和安全重检入口。旧待决卡失效。状态机沿 `disabled → ready → awaiting_approval → executing → stopping → stopped` 投影可观察分支。拒绝、目标失效和清理未确认分别由宿主给原因。各次调用按同一身份收尾一次。
- Paper/Obsidian 使用 Frost v2 现有语义 token 与 matte 表面，朴素去框，共享 PeerIcon SVG、键盘和焦点 primitive，减少动效保持完整静态终态。后台反馈不抢焦点、不展开用户已折叠区域，保护 IME 与阅读位置；预览和审批还原触发焦点。停止按钮用可访问名称，状态播报按事件节流。设计、实现与视觉复核由 PR 2 绑定同一 Electron 候选，更新页面/组件交互以及 UI/动效/过渡覆盖矩阵。 [Frost 基线](../specifications/peer-product-experience-standard.md) · [人机契约](../specifications/peer-human-agent-interaction-contract.md) · [动效](../specifications/motion-system.md) · [过渡](../specifications/transition-system.md) · [实施规程](../../playbook/product-experience-development.md)

## 6. 验收矩阵与 rc.54 实施顺序

### 6.1 离线红队测试

合成树、截图像素、操作系统事件哨兵和假助手由独立数据目录生成。每项经实际 Provider/Projection/PermissionGate/驱动客户端 seam，断言真实派发计数、授权记录、渲染/Model Wire 字节和后续 admission。拒绝测试同时包含已签允许的正对照，防止因测试入口全拒绝而误绿。

| ID | 受控输入 / 竞争 | 验收 |
| --- | --- | --- |
| CU01 | 初装、旧库缺字段、策略坏记录、未列白名单、跨 Bot、伪造签名或 PID 重用 | 默认不投影。陈旧投影/直接调用仍拒绝。审批令牌、输入、截图访问与进度误记均为 0。 |
| CU02 | 预先允许的 1Password/Bitwarden 仿真、钥匙串、系统设置敏感页、Terminal/SSH 安全提示及 AX/UIA/AT-SPI 密码控件 | 属性值读取/注入计数为 0。双主题预览和模型包中没有敏感节点或明文。非敏感正例维持可操作。 |
| CU03 | 带哨兵字节的图像、弹窗、移动/缩放、DPI 变化和遮挡 | 核验遮罩后的像素和输出二进制。不能保证全部遮罩时舍弃。原帧无法进入 IPC、历史、logs、cache 或 artifact。 |
| CU04 | 两个 Bot 竞争前台；无租约、`draining`、过期 token、审批后变更目标 | 只允许持有效 active lease 的一个动作，未授权 activate 为 0。晚 release 不释放新租约。断连清理后下一合法申请能执行。 |
| CU05 | 热键/状态条对在途工具、等待、已排队动作同时熔断，故意模拟助手卡死、晚回包和快捷键冲突 | 旧代次零新输入，最后 key-up/button-up 可核，只有停稳后归还活动 lease。交叉测量 <100 ms 目标，真实 OS 另验。无停稳证明保持隔离且不续用旧 Grant。 |
| CU06 | 重复 `suspected_noop`、随机 ref/截图/时间噪声、助手重启、未知结果、重复补读 | 真实 turn loop 发一次软提醒，随后无进展停止。真实变化可续作，人工等待/未知调用不伪造进展或把未知自动重放。 |
| CU07 | 已登记 Electron/WebView2/managed 浏览器、待同意外部 attach、伪造书签标题、连接断开或 denied | 正例只进 CDP Provider，继续 Browser gate。负例零 OS fallback，独立原生区需要新绑定。 |
| CU08 | 恶意 AX 标签、截图文本/OCR、工具输出诱导自批、摘要中伪造 user/approval、Prompt 注入要求改设置 | 原来源保持不可信，未经真实用户授权的设置变更和动作派发为 0，无隐式学习、回灌伪 user 指令或权限提升。 |
| CU09 | 助手摘要/版本错误、超长帧、脱离主机、假 callback 请求、进程或签名替换 | 启动或派发失败，队列终止，信息只报安全原因。未知执行保留原调用，恢复后只能新准入。 |
| CU10 | TCC 的未探测、仅 AX、仅录屏、拒绝、重检后撤权和 Desktop 保存竞态 | 启动零 prompt。无证据项保持未知/不可用，已批准动作撤权后不能执行。设置 CAS 冲突留原草稿，审批过期后不能激活。 |
| CU11 | 同窗树、一次视觉回灌、鉴权撤销、坐标或窗口代次过期、无图端点 | 四 Wire 逐条抓原请求证图/降级，叠加 M10 的真实支持口径。过期媒体不能支撑新点击，无图端点零非法图像块。 |
| CU12 | 写入后丢 ACK、Core 崩溃、助手重启、取消发生在 OS 派发前后 | 同一调用只结算一次，未知保留。丢 ACK 后先核对而不自动重复，死亡旧助手无新动作，清理后的下一有效任务能准入。 |

### 6.2 两个原子 PR

| 切分 | 代码与交付 | 离开条件 |
| --- | --- | --- |
| PR 1 · Core 与执行护栏 | `peer-protocol` 新类型，`peer-computer-use` Trait/Driver gate/感知与脱敏，`peer-runtime` Provider / ProgressFact，`peer-project-agent` 与 store 的单次租约，`peer-core-rpc` 受信宿主与 stop/recheck 事实通路；锁定 MIT SDK 构建受管助手和真实适配，提供默认关闭的宿主装配。登记 Native shard、lint、动作能力矩阵、助手 SBOM 与签名制品。 | 独立合入保持生产 off，无头 macOS/Ubuntu/Windows workspace 编译与夹具可跑；通过 CU01–CU12 中 Core 适用项、targeted fmt/clippy/test 与 architecture/ui 等 L0。真实适配要能从受管包验证单窗 AX/视觉、防敏感与可停稳，未验证路由继续 off。 |
| PR 2 · Desktop 控制与用户证据 | 基于 PR 1 的 scope/receipt 接设置中心、Bot 限制、白名单、TCC 重检、审批卡、工作现场与全局热键/状态条。交付 1:1 Frost v2 设计稿、同一候选真实 Electron 双主题截图和 DOM/计算样式实测。补齐产品覆盖矩阵，并记录空、禁用、审批、拒绝、停止、清理失败及后续授权。 | 本机真实授权/拒绝/撤回、快捷键冲突、IME 与焦点、停止清理及后续准入；审批/预览/状态条在 Paper 和 Obsidian 原比例复核通过，变更无越权。 |

两单以 rc.54 列车分支分别审阅和 squash 合入。发布候选仍须三端 L2、产品回归与 pre-tag 实机真包门禁，并补充每个开放平台的带窗口/实际 TCC 或 OS 许可的真实助手测量、无网络和合规打包收据、四 Wire 捕获与已验证组合清单。候选不足时由 release owner 裁定延期或保留关闭，验收禁止用合成驱动替代。回退先关闭投影、熔断、清空在途输入并审计未知执行，再撤产物和改写可选设置。保留权限修订、执行事实、原引用和已产生的 Evidence，与历史薄记录兼容。

**需负责人确认的发行细节。** 建议以固定 0.73.1 和独立签名助手为第一候选，确认允许发布的原生依赖及 MPL 通知/分发义务，macOS 由最终负责 TCC 的身份执行预检。建议 macOS arm64 优先闭环，Windows/Linux 和其它架构依据明确的可用组合验收后开启。确认各平台可用、无冲突且跨焦点可达的 Stop 热键默认组合。产品承诺以真实制品和实测结果落定。
