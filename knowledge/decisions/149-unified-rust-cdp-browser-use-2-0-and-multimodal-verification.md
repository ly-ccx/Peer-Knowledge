# ADR 149 · Browser Use 2.0：统一 Rust CDP 引擎、精简 AXTree 与多模态验收

创建时间：2026-12-03

最后更新：2026-12-20（Item #593 `e10438` 补充指向 Accepted ADR 166 交叉引用：`v0.2.0-rc.1` 彻底移除 Electron 1,800+ LOC 内嵌多标签浏览器与独立浏览器窗，Agent 网页操控 100% 收敛至本篇 `crates/peer-browser` Rust CDP，工作台收窄为轻量受控预览 `WebView`）。前次 2026-12-05（更新后续立项编号并衔接 ADR 152 截图时效回执；Phase 1–3 契约见正文）

状态：Accepted。主人于 Item #154（`e2143`）批准完整方案、既有认证桥、测试基准及列车排期。Phase 0–3 纳入 `PeerAgent/rc-51-train`，随 ADR 146/147/148 合批，目标 `v0.1.0-rc.51`。代码实施、实机结果和发布回执按候选另记。

级别：A（运行时、协议、权限、存储、Evidence、模型请求与双宿主交互）。

局部 Supersede：40、59-browser、66、70、71、72 的执行、工具或默认路由条款。

Amend：38 的动态页面关联、46 的目标身份、85 决策 5、145 D1/D3/D5 的浏览器投影、148 D4/D7 的 Vault 持久许可资格。逐篇条款与文件见 D7。

关联：[ADR 63](63-user-artifact-evidence-boundary.md)、[ADR 109](109-resource-reference-preview-and-artifact-collaboration.md)、[ADR 125](125-resource-window-directory-tabs.md)、[ADR 126](126-execution-resource-claim-closure-and-unknown-retention.md)、[ADR 127](127-unknown-outcome-reconciliation-and-delegated-resolution.md)、[ADR 131](131-native-cli-contract-storage-and-recovery.md)、[ADR 132](132-mcp-vault-and-native-oauth.md)、[ADR 133 双宿主终局](133-unified-rust-core-and-dual-host-architecture.md)、[ADR 137](137-web-research-verifier-floor-and-preparation-recovery.md)、[ADR 142](142-channel-local-monthly-spend-budget-and-isolated-sync.md)、[ADR 146](146-builtin-global-peer-bot-and-cross-project-concierge.md)、[ADR 147](147-unified-matter-dossier-default-intake-and-verified-closure.md)，以及 148 的工作台、Pages、群聊与调度契约。Computer Use 混合架构是后续预研方向，后续按 ADR 图谱另行立项。Plan/Matter 视觉核对直接解析宿主截图时效回执。见 [ADR 152 D1](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md#d1--退役全局-evidence-账本)。

> **2026-12-03 · 多 Runtime**　D1/D2/D6 衔接。原生 Browser、目标、Vault Origin、交还与截图 Evidence 归 Peer；外部 Runtime 只能申请已投影的受控动作。 [ADR 150](150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md)
>
> **2026-12-20 · 纯 Rust NSH 桌面聚焦减法交叉引用（Item #593 `e10438`）**：[ADR 166](./166-pure-rust-nsh-desktop-electron-retirement-and-cross-shell-upgrade.md) 在 `v0.2.0-rc.1` 彻底移除 Electron 1,800+ LOC 内嵌多标签浏览器控制面与独立 `NativeBrowserWindow` 复杂状态机；Agent 全部网页操控 100% 走本篇 `crates/peer-browser` Rust CDP，工作台浏览器 Tab 聚焦收窄为轻量受控预览 `WebView`，本篇受限 CDP、AXTree、Vault Origin 与多模态验收契约保持不变。

## 背景与现网源码基线

知识库对照基线为 `b3fd3aad491354841073915be2fcaee2a9333fc2`。源码审计固定在 Peer-Agent 列车提交 `5ab2e73d8d7e54d7ee55012f2aae3a868119643b`。以下为生产装配的静态事实，各入口、数据路径和行号见文末源码表。

| 入口或环节 | 基线行为 | 本轮需要解决的问题 |
|---|---|---|
| Classic Desktop 主对话 | chat/plan/goal 模式的普通对话把 L1/L2 manifest 登记给 Core，获准后以 `host.capability.execute` 回调 Electron LocalToolHost | 需要在线 Desktop、已投影工具和可用目标。独立 Classic Goal 驱动未装配同一逆向 Provider |
| Project/Global Bot、Matter、子 Run、Native CLI/TUI | Direct Turn 投影显式排除 `browser_`。Matter 输入走 Bot 或 Run，均无该执行桥。Native HTTP search/fetch 按角色准入，只读研究 Worker 可用，独立 verifier/explorer 有更窄上限 | 统一注册源，按角色和目标选择能力。只删前缀过滤会漏掉执行、授权与资源归属 |
| L1 | 页面 JS 启发式生成 roles，穿透 open shadow 与同源 frame。定位与 Electron 输入分两步，JS 默认 8 秒超时后宿主可能仍在执行。隐藏窗使用共享 `persist:peer-browser` | 缺跨域 OOPIF、文档代次与按 Bot 分区。可见目标出现时旧 active 可被替换 |
| L2 | Electron 依赖 `playwright-core`，锁定 1.62.1，npm 解包约 13.4 MB。无捆绑 Chromium。临时目录与 launch 在 session 登记前创建，并发 open 缺合流。download/dialog 默认拒绝 | 固定浏览器缓存未安装时启动可失败。失败清理、并发遗留属于待实测风险。命名 Profile 与 Attach 尚无实现 |
| 许可、图片与宿主 | 外部 Effect 的资源 scope 为空，L1 的读风险解析可回退到 ExternalWrite。Vault 仅有四项持久资格。截图可落盘，四条 Rust Wire 的工具输出均为文本或结构化 JSON | UI 能预览 PNG、模型收到 artifactRef 与模型实际收到像素须分别举证。现有 RPC 无专用 CDP 有序事件与停稳回执。workspace 原有 8 个 crate，无已登记的 WebSocket/CDP 库，Windows 现行回收用 taskkill |

## D1 · 唯一 Rust Core 引擎与受限 CDP 传输层

新增 `crates/peer-browser`，沿 workspace MSRV 1.88、edition 2024，crate 根启用 `#![forbid(unsafe_code)]` 并加入边界扫描。`peer-runtime` 的 BrowserProvider 复用 Provider → Manifest → Projection → Tool Call → PermissionGrant → EffectAdmission → Adapter → Evidence。Core 持有调用、取消、目标、作用域、Claim 和结算权。Electron Main 仅对已认证、指定 owner 的 guest 提供宿主操作。

| 组件 | 契约与失效处理 |
|---|---|
| `CdpTransport` | 两个实现共享受限 CDP 1.3 请求、响应与事件。按连接代次、target、sessionId、request id 对应 pending；有界队列、超时、取消、断连和迟到回执分别可测。积压导致事件连续性无法证明时作废观测并重订阅 |
| `HostBridgeCdpTransport` | 复走既有已认证 JSON-RPC 2.0 NDJSON 通道（stdio 或已认证 daemon socket/Named Pipe），定向到持有该 guest 的 Desktop 连接。Main 校验 sender、owner、guest/generation 与方法参数后使用 `webContents.debugger.attach('1.3')`。订阅定向事件、取消、drain、解绑与重连各有回执。零新增本机监听端口。renderer、模型、网页均无通用 CDP 接口 |
| `WebSocketCdpTransport` | 连接本次获准的 managed 或 explicit attach 端点。能力探测区分 browser-root、page 和 Electron guest；不支持的方法返回结构化结果，禁止换目标。端点、凭据与底层帧不进入工具结果 |
| `CdpSupervisor` | 逐级跟踪 OOPIF 的 `Target.setAutoAttach(flatten=true)`、附着/分离与导航事件，按 frame/session 路由。原生 Dialog 与 Download 有独立事件处理和审批，避免阻塞已占用的动作槽。Console/Network 仅发布有界脱敏错误计数和类别 |
| `AxSnapshotEngine` / `ActionExecutor` | 按 D3 合并 AX 与生成引用。语义优先，派发前复核稳定性、命中、授权、当前 owner。已派发后丢失确认即记 unknown，保留原 Grant、toolCall、Evidence 与 Claim，按 ADR 126/127 对账，零自动重放 |
| `TargetManager` / `ProcessReaper` | 按所有者合并并发启动，先登记准备中的资源。managed 进程树由 Unix Process Group 或 Windows Job Object 约束。正常结束、启动半途失败、Core 被杀和重启恢复都须按进程身份及目录所有权完成回收。命名目录按用户显式删除。用户 Chrome 只解绑，禁止杀进程或关闭其窗口、标签 |

仅 `managed_isolated` 使用认证回环出站代理。Rust Core 在 `crates/peer-browser` 内为每个受管实例独占绑定 `127.0.0.1:0`，由 `TargetManager` / `ProcessReaper` 随实例确定性关闭连接、回收监听端口并作废凭据。`embedded_workbench` 的 `HostBridgeCdpTransport` 保持零新增本机监听端口。`explicit_attach` 严禁修改用户个人 Chrome 的代理设置。

Core 为每个实例生成独立的高熵一次性代理认证凭据，严禁写入 Chromium 启动参数（argv）。Core 通过 CDP `Fetch.enable(handleAuthRequests: true)` 接收认证挑战，仅对来源为 `Proxy` 且匹配本实例代理端点的挑战调用 `Fetch.continueWithAuth`，或经进程内受限通道按需交付。代理地址、端口、凭据及底层帧均禁止进入工具回执、日志或 Evidence。

受管 Chromium 启动时必须设置 `--proxy-server=http://127.0.0.1:<port>`、`--proxy-bypass-list=<-loopback>`、`--disable-quic` 与 `--host-resolver-rules="MAP * ~NOTFOUND , EXCLUDE 127.0.0.1"`。受管流量须经代理，禁止直连回环或私网、经 UDP/QUIC 绕行或向本地解析器泄漏原始 DNS 查询。代理不可用时拒绝出站。

## D2 · 三类目标与默认路由

| targetKind | 默认入口与可见事实 | Profile、停止与失效 |
|---|---|---|
| `embedded_workbench` | Desktop 前台交互默认使用用户所见的同一 tab。显式 reveal 合流，核对 request、conversation、tab、guest 代次和真实 visible ack。后台运行不拉开右栏、不夺焦点 | 按会话/Bot 分区，旧共享 partition 仅显式标记的兼容场景可用。关闭呈现和停止执行独立结算；目标销毁报 `TARGET_CLOSED`，人工控制报 `USER_TAKEOVER_ACTIVE` |
| `managed_isolated` | Native CLI/TUI、后台 Matter/Worker、Daemon Routine、Group Chat 并发任务的默认目标。Desktop 无可见页时可显式选它。回执显示实际可见性及预览类型 | Peer 拥有进程。临时任务/Bot/Routine 独占 temporary 数据目录。named persistent Profile 由用户创建、命名、选择和删除，同一 Profile 的并发所有权可核验；禁止借用他人登录态 |
| `explicit_attach` | 仅由用户显式点选实例和目标页，展示 Profile 类别、范围、有效期与撤销入口。Chrome 144+ 路径由用户在 `chrome://inspect/#remote-debugging` 开启并逐次同意连接，另核 Peer 单次批准 | 绑定 Bot、会话、target、TTL 和连接代次。拒绝、超时、断链、撤权即停止接纳，用户进程和标签保留。Routine、群成员和子 Worker 不继承。禁止静默扫端口或更改日常浏览器设置 |

普通 Classic 对话没有 `bot_principal` 时，以 `(workspace_id, conversation_id)` 为独立的会话级浏览器主体。分区、临时 Profile、Evidence、单次授权及撤权均限定本会话，与其他会话及所有 Bot（含 Global Bot）双向隔离。该主体仅可 `allow_once` 或 `deny`，不得创建或继承持久 Vault 规则。Phase 2B 的普通 Classic 上传返回 `CLASSIC_UPLOAD_UNAVAILABLE`。

Phase 3 的命名持久 Profile 在创建时不可变绑定 `(workspaceId, ownerBotId)`。即使 Profile 空闲，也仅允许原归属 Bot 经用户显式选择重新打开。

Chrome 136 起默认数据目录忽略远程调试 port/pipe 启动参数，独立 managed 目录与用户主动开放的现有实例须分别验证。144+ 许可路径在具体浏览器、版本与平台的可用性以实测登记。[Chrome 136 调试开关变更](https://developer.chrome.com/blog/remote-debugging-port) · [Chrome 144 用户许可流程](https://developer.chrome.com/blog/chrome-devtools-mcp-debug-your-browser-session)

每次派发固定唯一目标。locator 失败、标签关闭、宿主缺席、Attach 拒绝或取消均按原目标报告；另选必须显式重新绑定、准入和观测。请求可见而缺 GUI 时回报该限制，禁止转隐藏窗、系统浏览器或另一宿主作成功回执。

## D3 · 精简 AXTree 与有代次的元素引用

对每个已准入 frame/session 采集 `Accessibility.getFullAXTree`，按文档父子关系归并。剔除 ignored 节点、无语义布局容器与屏外噪声，保留交互后代及必要上下文。输出 role、清洗截断后的 name/value、disabled/checked/expanded/focused/required、frameTag 与当前快照内的 `@eN`。密码框输出 `[REDACTED_PASSWORD]`，去除隐藏字段、Cookie 与 token。不可见或不可解析的节点不给可操作引用。

可操作且重要的屏外对象可用局部聚焦或滚动后重观测。默认 `interactive_only` 软上限 2,500 tokens，序列化响应硬上限 16 KB。先按 region、selector 或 frame 局部聚焦、分页；溢出部分按 D2 受控归档，返回摘要、截断标志与 artifactRef。模型从该次工具结果使用不透明 `@ref`，同名节点、同 URL 或另一份快照的同序号均不能替代。

`RefBinding` 至少绑定 `surface_kind, target_id, cdp_session_id, frame_id, backend_dom_node_id, document_epoch, snapshot_rev, viewport_sig(css_w, css_h, dpr, zoom), owner_bot_id, conversation_id`，调用还要核验 Profile、环境与授权代次。导航、reload、文档替换、frame 分离、viewport 变化、切换 owner 或接管交还作废相应引用。审批后及动作派发前再次 resolve 节点、box、可见/可用/稳定状态、命中遮挡和坐标变换。失配返回 `STALE_ELEMENT_REF`、新观测摘要，禁止按旧序号重试。定位多义或跨 frame 拖动无法证明时拒绝派发。

后续 Computer Use 可复用 `[role "name" @eN states]`、观测版本、按需视觉和交还后重观测。预留 `surface_kind = BrowserCdp | OsAccessibility`，macOS AXUIElement/ScreenCaptureKit 与 Windows UIA 的许可、实现、验收另行立项。

## D4 · 九项能力与 Vault Origin 规则

| 模型工具 | 唯一 capabilityId | 风险与决定 | 动作与可审计结果 |
|---|---|---|---|
| `browser_session` | `local.browser.session` | managed 临时 L2，可按受管范围三选；Attach 为 L3，仅本次/拒绝 | 建立、列举、选择、关闭本人会话，或请求 reveal/Attach；回执列真实来源、所有权和 visible |
| `browser_observe` | `local.browser.observe` | `L2_external_read`，可按 Origin 三选 | 当前页 AX、脱敏地址/标题/frame 与错误计数。显式请求截图才走 D5 |
| `browser_navigate` | `local.browser.navigate` | `L2_external_read`，可按目的 Origin 三选 | HTTP(S)、前进/后退/刷新。核验最终地址，跨 Origin 在提交前中断复审；受管 localhost 预览单独准入 |
| `browser_scroll` | `local.browser.scroll` | `L2_external_read`，精确作用域 | 指定视口或容器，返回滚动前后 offset |
| `browser_hover` | `local.browser.hover` | `L2_external_read`，精确作用域 | 悬停显示菜单/提示，点击计数必须为零 |
| `browser_wait` | `local.browser.wait` | `L2_external_read`，精确作用域 | 等待文本、可见/消失、网络静默或导航终态，可取消、有界超时 |
| `browser_interact` | `local.browser.interact` | `L3_external_write`，仅本次/拒绝 | 语义点击、文本输入、白名单按键/组合键、勾选、拖动。受准逻辑坐标回退同受快照约束。识别提交/外发，文件控件转 transfer，禁止读取或自动填入密码 |
| `browser_dialog` | `local.browser.dialog` | `L3_external_write`，仅本次/拒绝 | 限当前挂起的 alert/confirm/prompt/beforeunload。默认不 accept，prompt 默认值及输入归 D3 |
| `browser_transfer` | `local.browser.transfer` | `L3_external_write`，仅本次/拒绝 | 上传仅用已批准路径并复核物理文件身份。下载限定会话目录，校验替换、链接/reparse point、大小、MIME、SHA-256，回收部分文件。可执行文件/脚本额外确认，不自动打开或发送原件 |

**B13 · 同步原生对话框。** 仅在已登记的在途 CDP 写收到真实 `Page.javascriptDialogOpening` 并绑定具体 `dialogId` 时，进入 `dialog_pending` 并暂时让出动作槽。原 Grant、Claim、`toolCallId` 与在途回执继续绑定原写。期间仅同 owner 可经正常 L3 审批执行匹配该 `dialogId` 的 `browser_dialog`，其他工具、错误 ID 或异主体一律拒绝。不得自动 accept 或泄露 prompt 输入及默认值。断连或重启时停止派发，原写记为 `execution_outcome_unknown`，零重放。

**B14 · 上传选择与单次撤权。** 已认证的 `project.bot.decideApproval` 仅对浏览器上传的 L3 `allow_once` 决定接受可选的私密字段 `selectedUploadPath`。选中的路径仅在内存中与待决物理文件身份、owner、Origin、`toolCallId` 及 Grant 绑定，派发前重验。缺选、异文件、文件被替换或重启后均拒绝上传。公开审批卡与持久 scope 只留不透明文件引用，路径不得落盘或公开。本机已认证写 RPC `vault.browserGrants.revoke` 按单次浏览器 Grant 幂等写入撤权墓碑。

ADR 148 的 `project-runtime/bot-access.sqlite` 扩展结构化 `BrowserOriginScope(scheme, host, port, target_kind, profile_id)`。规范化 scheme、host、有效端口，按 Bot、capability、受控 Profile、风险、revision 与期限精确匹配；无稳定或可核验范围的 session 操作仅本次。拒绝通配、自由前缀、裸 PageId。每次新 tab、跨源 frame、301/302/脚本重定向及派发前复核；未经准入不向新源发起效果。仅 HTTP(S) 仍须通过地址政策，私网/本地预览独立准入，阻断应用协议、未准入子资源与弹窗逃逸。

对 `managed_isolated`，每次上游建连前，代理须先验证实例凭据，由 Core 复核 owner、有效 Grant 及该目标与 Profile 下 `BrowserOriginScope` 的精确 `scheme, host, port`。Core 自行解析目标并过滤全部候选 IP，默认阻断回环、RFC1918 私网、链路本地地址（含云元数据端点 `169.254.169.254`）、IPv6 私网与 IPv4-mapped IPv6。仅对显式准入的受管本地预览放行对应 `host:port` 的获准地址。Core 直接按已核验的 `SocketAddr` 建连，禁止按主机名再次解析，以防 DNS Rebinding。HTTPS 只以纯 TCP `CONNECT` 隧道透传，禁止解密 TLS 或注入根证书。页面动作及 301/302、JS 跨源重定向仍由 CDP 与 Vault 在派发前逐跳裁决。

沿原 `project.bot.decideApproval` / ApprovalStore，按 approvalId、主体、turn/toolCall、参数摘要、策略/目标代次核验。三键为 `allow_once / allow_always / deny`。仅稳定、低风险受管动作可长期允许；敏感登录态、效果不明、高危写、提交、上传、下载、弹窗与 Attach 禁长期授权，第二键显示「仅支持本次」。持久许可沿既有耐久意图 → 审批回执 → 激活规则，单次许可不建规则。同 ID 同参幂等，异参拒绝。撤销立即阻断新派发并留墓碑。优先执行硬拒绝/失权、角色和 scope，再按 deny、ask_first、合法 allow_always、原 Bot 策略与 Grant 决定。

**同会话网页交付。** `browser_observe(screenshot=true, planId?)` 与旧别名 `browser_screenshot(planId)` 共享截图入口。省略 `planId` 时只作普通截图。显式指定且核实计划归属当前会话后，将 D2 遮罩截图作为 `local-web-ui-artifact` 在同一处原子登记入索引，再调度独立复核。后续页面改动作废原观察和判定。见 [UI 交付验证 §33.1](../architecture/agent-ui-delivery-verification.md#331-进入受治理的-ui-交付必须显式归属计划) 与 [§37](../architecture/agent-ui-delivery-verification.md#37-已决策的产品取舍browser_screenshot-的-planid)。

来自网页、AX name/description、图片、Dialog、下载名和用户选区的文字带外部来源、不可信标记与预算。禁止以此改写 System Context、记忆或 Vault、扩大工具集或驱动未批准动作。宿主硬拒绝密码/Cookie 明文、裸 CDP/任意 JS、未准入外连、绕过 CAPTCHA、2FA、认证或付费墙。支付确认、风控挑战、登录验证交由用户在站点允许的界面完成。Cookie 导入与密码库沿独立用户契约，不作为 Agent 准入入口。

ADR 146 Global Bot 的 `AskBeforeLocal` 公网读豁免只覆盖合规 HTTP search/fetch；交互浏览以其自身身份审批。短读/直接动作和批准归原回复与 turn；跨回合交付先建/复用 Matter。Worker、远端及独立核验员仍受各自角色上限。网页动作不能取得 ADR 137 的只读研究免独立核验资格。

## D5 · 四条 Model Wire 的截图与 Matter 证据

`ToolArtifactFormat::Image` 支持 image/webp、image/png，记录实际 MIME、宽高、DPR、SHA-256 与敏感级别。Core 按调用和 owner 读受控字节，保存逻辑尺寸、原始物理尺寸、缩放与裁剪变换。送模前定位密码/支付字段并遮罩，无法可靠遮罩则拒传。长边 ≤1280 px，编码后 ≤256 KB，元数据与实际编码一致。原图按受控级别隔离。图像派生、历史重读、撤权、过期与文本降级均复核 ACL 和摘要。

| 级别 | 留存与可见性 |
|---|---|
| D1 | 脱敏截断的标题、host、动作及诊断摘要可随会话留存。URL 去掉秘密 |
| D2 | AX/DOM、表单字段名、普通截图默认摘要与有期限的 artifactRef，按授权发送遮罩后的图像或打开冻结证据 |
| D3 | 下载原件、登录/支付敏感图、prompt 值等限更短保留期，默认不上模型与用户交付面。仅有权审计面保留必要标记和引用；禁止采集的秘密不因分级而落盘 |

canonical 历史保留 `role=tool`、原 toolCallId、owner 和不可变图片引用。每次编码仅构造请求局部视图。验收用 Canvas 夹具的已知像素、图片哈希、调用 ID 和真实请求体对应比对；禁止伪造 user 消息或把 data URI 文本算作视觉。

| Wire | 需要验证的原生工具结果表达 |
|---|---|
| OpenAI Chat | M10 目标要求与原工具调用关联的原生 `image_url`。公开 Chat Completions 的 tool message 当前仅允许 text。Phase 0 记录端点/版本和实际支持；缺少合法图像通路时按文本降级并将该项 M10 保持未通过。兼容端点、普通 user 图像或 loopback 接收非法请求均不能证明官方接口支持。[Chat Completions 请求契约](https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/create) |
| OpenAI Responses | `function_call_output` 按原 call_id 编码含 `input_text`、`input_image` 的 output 内容项 |
| Anthropic Messages | 原 tool_use_id 对应的 `tool_result.content[]` 同时含 text 与有 MIME 的 base64 image。沿协议的工具结果封装，禁止在历史中合成用户发言 |
| Gemini | 对应函数调用的 `functionResponse` 保留 response 摘要，`functionResponse.parts` 承载原生 `inlineData`，按模型/协议能力核验 |

Gemini 3/4 冷恢复缺少必需的 `thoughtSignature`，或带上游签名的活跃回合中原始 `local.browser.*` 调用含禁止回发的私密参数时，须在下一次物理发送前停止，出站 0 字节。保留脱敏结果及原 Evidence，返回 `browser_provider_continuation_unavailable`，等待真实用户新输入。不得伪造签名或合成用户消息。

无视觉能力、隐私模式或结果格式不支持图像时，返回脱敏 AX 摘要与 `VISION_UNSUPPORTED_TEXT_ONLY`，不传像素。线上协议能力缺口须回到拍板人处理；四线 100% 的硬门不能由文本降级冲抵。

Matter 按真实 workspace/Bot、Matter/Run/session/epoch 或直做 turn 建 canonical `EvidenceRef`，记录 原图及送模派生图各自的 sha256、脱敏 URL、capturedAt、targetKind、documentEpoch、sensitivityClass、版本和工具结果。D1/D2 可从原活动投影为可点击的证据胶囊，打开时再验权限、存在性、版本与 hash。取证、送模、用户可读交付和逐条验收各有回执；D3 仅留受准头信息。按 ADR 147 关闭事项时仍需逐条核验、签收并对账未知效果。

## D6 · Desktop、Native 与 MCP 的交接

Item #150（`e2134`）确定桌面视觉边界。沿用现有壳的 Bots、Chats、Pages、Routines & Skills、Vault 五个原语及原有 `BotAvatar` 小猫头像，Browser 放在 Tier 2/3，禁止新增第六个顶层导航锚点。Tier 1 只投影原 Matter/Run 的真实状态，后台短调用留在气泡。Pages HTML Canvas 继续无同源、无网络、无宿主 IPC 的离线沙箱。

Tier 2 由用户在原回复或证据处打开共享分栏，显示实际 target、控制者、实时页或冻结截图。沿现有 400px 首选宽度、340–560px 调整区间和窄屏叠层，关闭恢复来源焦点、阅读位置与草稿。Tier 3 放大同一对象；控制权交接须由以下宿主事实驱动，缩放和动画本身不授权。

1. `AgentRunning → PauseAndDrain`：停止接纳新动作，排尽在途 CDP 写。中断已派发且结果未知的效果时保留 Claim。
2. `UserTakeover`：看见停稳回执后由用户操作，Agent 写派发为零。遇到站点验证显示 `waiting_user / needs_you` 和真实可达的接管入口。
3. `UserHandBack → ForceReobserve`：用户显式交还，作废全部旧 ref，重新读取同目标、文档和权限，取到新观测后才恢复。关闭、撤权、目标丢失或 bridge 断开各有独立结果。

Design Mode 从 `browser-selection-feedback.mjs` 的 sender/frame/document epoch 检查与 `resource-feedback-preparation.mjs` 草稿投递扩展。拾取时拦下网页动作，生成有界语义、脱敏裁图、位置、目标、文档代次和收件 Bot 的待发 chip。切换、撤权或迟到事件不改投当前 Bot，Worker 来源沿 ADR 109 §37.4 解析主 Bot。用户自行审阅和发送。

Native CLI/TUI 共用 Core 的目标、审批、状态与 Evidence，可无 GUI 使用 managed。真实不可接管时给原因与可达宿主入口。真实 PTY 检查 1/2/3、Esc、Ctrl+C、粘贴和 resize，少于 30 列或 10 行禁 1/2、保留拒绝与取消。Group Chat 每棒独立 workspace、Bot、Profile、Grant 与引用，交接摘要后须重新准入。Daemon Routine 默认仅受管隔离目标，等待审批真实落 `waiting_permission` 与 `needs_you`，重启继续按原租约核对。

Phase 3 中，Bot TUI 的普通前台回合由本地宿主执行。仅当用户显式选用 Daemon 持有的 `explicit_attach` 选择时，才经既有已认证 RPC 将该前台回合交给持有原 `connection_generation` 的 Daemon 执行，并在 TUI 显式标示实际宿主。禁止另一进程仅凭 `selectionId` 重连。

Chrome DevTools MCP 的性能 Trace/Heap、Playwright MCP 与 `@playwright/cli` 的跨引擎测试各走独立准入。ADR 132 的连接、凭据和 OAuth 代次继续独立；拒绝、401、断线或 unknown 不能触发自动切换到另一工具重复操作。

## D7 · 条款承接、兼容与 rc.51 分期

| 决策 | 范围 | 2.0 的替代或补充 |
|---|---|---|
| [ADR 38](38-web-search-fetch-provider.md) | Amend · Status、D1–D6 动态页面关联 | HTTP search/fetch 沿只读、无登录态入口。动态页另按 Browser 投影与许可准入，禁止自动转 CDP。原 Phase 状态按历史日期解读，实际 Rust 投影按候选核对。 |
| [ADR 40](40-embedded-browser-and-agent-control.md) | 局部 Supersede · 决策一、二的承载与默认执行层 | Desktop 可见目标可由内嵌 guest 或原生 WebContentsView 承载，经认证桥接到受限 Rust CDP。保留同页、可信 owner、决策三的权限与 Evidence。 |
| [ADR 46](46-conversation-bound-browser-tabs.md) | Amend · 决策一至四、迁移与兼容的目标身份 | 从 renderer 的 webContentsId 扩为可核验的 Bot、会话、Profile、tab、目标及文档代次。旧分区仅按标记兼容，冷重启恢复已核实的 URL 元数据。 |
| [ADR 59-browser](59-browser-panel-reveal-capability.md) | 局部 Supersede · 条款一至六的自动展开及独占 IPC | 显式查看进入同一目标的 Tier 2；幂等 reveal、并发合流、同会话可见 ack 和后台不夺焦点继续适用。无 GUI 返回不可见，打开面板不授联网许可。 |
| [ADR 66](66-browser-headless-fallback-execution.md) | 局部 Supersede · 决策一至四的隐藏窗与自动替换 | 2.0 以显式选择的 managed 支持后台执行。退役 `__headless__`、共享分区静默兜底、可见窗到达时自动替换和 background 冒充 reveal 成功。 |
| [ADR 70](70-l1-browser-action-surface.md) | 局部 Supersede · 决策一至六中四动作的宿主及实现 | scroll/hover 各自独立，key/drag 进入高风险 interact 的具名变体。保留分动作 schema、键白名单、跨 frame 安全失败与脱敏审计。 |
| [ADR 71](71-l2-playwright-external-browser.md) | 局部 Supersede · 决策一至六中的工具面、语义层与宿主投影 | 双工具面及 Playwright 优先升级为九项 Rust CDP 能力。保留目标来源、禁止静默互替、D1–D3 与 Dialog/Transfer 逐次审批。 |
| [ADR 72](72-l1-default-web-entry.md) | 局部 Supersede · 决策一至四与 runtime.web-entry 默认路由 | 以前台可见、后台受管、用户点选 Attach 区分目标。同步 System Context 的来源说明，禁止因定位失败换目标。 |
| [ADR 85](85-project-agent-hosts-inputs-and-surfaces.md) | Amend · 决策 5 的 Browser 专项投影 | 前台与 work_session 依据角色、目标、真实宿主和用户要求投影。后台默认 managed，纯 HTTP 路径、工作区及权限隔离仍适用。 |
| [ADR 145](145-main-bot-full-tool-parity-and-autonomous-delegation.md) | Amend · D1/D3/D5 的 Browser 例外 | 主 Bot 可在直做回合投影获准的 Browser 能力，委托需重新准入。审批、Claim、unknown 与结果留在原调用或相应 Matter/Run。 |
| [ADR 148](148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md) | Amend · D4/D7 持久规则资格 | 为精确受管低风险能力加结构化 BrowserOriginScope。高危与 Attach 仅本次/拒绝。D2、D5–D7 的工作台、群、Pages 与调度沿原身份。 |

ADR 109 §11.10/§28/§36–37 和 125 决策三的地址副本、owner/generation、分开的资源与浏览会话继续适用。Tier 2/3 使用 ADR 148 已规定的容器。ADR 132、137、146、147 仅衔接既有准入和 Evidence。ADR 142 的 Google 校准窗由用户在专用隔离环境操作。

迁移窗口内保留 Classic 旧别名解析或明确弃用回执。映射必须落原目标语义并重新核验许可；旧 Grant、登录态、活动 guest、@ref 和副作用禁止自动迁移。回退先停止接纳、drain，保留 unknown/Claim 与审计记录，按 ADR 131/133 的旧二进制准入与存储兼容恢复。恢复仅重读可证实的持久元数据。

| 阶段 | 实施范围 | 进入下一阶段或收口的证据 |
|---|---|---|
| Phase 0 | 登记本 ADR。固定 Electron 41.7.1 / Chromium 146，探测 webview、WebContentsView 与 Chrome 144+ 用户许可，采旧 L1/L2 同机基线 | AX、OOPIF、Screenshot、Input、DevTools 两种开关顺序，按 D8 输出 P01–P08 样本/不可测项，记录各模型协议可兑现的图像路径 |
| Phase 1 | Rust 引擎、managed temporary、四线编码、Vault Origin、Matter Evidence 与按角色的共享投影。Classic 旧 L1 在兼容窗口内运行 | 边界扫描、真实 Chromium，B01–B06/B10/B13–B15/B17–B20/B22 的本期路径；尚未开放的显式拒绝，四线记录分别绑定实际协议 |
| Phase 2 | 已认证 Desktop debugger 桥，Tier 2/3 预览、接管与 Design Mode 批注；按 Item #150 确认 1:1 Frost v2 蓝图后实装，退役旧 L1 的 local-browser-control-provider.mjs、browser-control-headless.mjs | 真实 Paper/Obsidian、DOM/计算样式、guest 像素、DevTools 与交接竞态，B07–B09/B11–B12/B21；旧 L1 无生产调用 |
| Phase 3 | Chrome 144+ Explicit Attach、命名持久 Profile、Dialog/Transfer 完整审批、Native CLI/TUI、双语 README/帮助/官网。移除生产 external-browser-adapter.mjs 与 playwright-core，仅 devDependencies 保留测试使用 | Attach 允许/拒绝/撤权/断连与用户进程存活、真实 PTY、打包依赖核查、红队与 100 轮压测。完整 B/M/P 与同候选三端验收 |

## D8 · 测试分层与量化验收

所有 Browser 子 PR 指向 `PeerAgent/rc-51-train`，按影响执行本机 L0。表中 L1 指真实宿主集成集合，子项只跑相关子集；紧急独立热修按项目 L1 门禁执行。列车冻结后由唯一汇总 PR 指向 `PeerAgent/dev/0.1.0`，统一执行 macOS、Ubuntu、Windows MSVC L2 与 `qa:product:capture` / 逐图核验。源码变化须重新绑定候选。Nightly 跑开发线 L2。沿用 ADR 148 的 14 门和 ADR 147 的 12 门，与下列 Browser 增量同时验收。[发版流程](../../playbook/release-process.md)

| 层级 | 执行与回执 |
|---|---|
| L0 定向 | 纯 Rust 快速单测目标 <60 s。覆盖请求关联/取消/重连、AX 剪枝与失配、Vault 跨 scheme/端口与撤销、四线快照及纯文本。受影响 crate 编译/fmt/clippy/单测，零 unsafe，architecture:check、ui:check 与显式 manifest/IPC 治理。UI 子项本地双主题真图并附量化断言 |
| L1 真实宿主 | 固定 Chromium、Electron 两种 guest、真实 Native CLI/PTY、四线 loopback。采集浏览器版本、平台、DPR/zoom、角色/target、grant、动作计数、输入事件、原图与 SHA。验证暗/浅、窄屏、200% zoom、减动效、IME、焦点归还。区分真实 Chromium、假宿主和服务端协议证据 |
| L2 组合候选 | macOS 15 arm64、Ubuntu headless/xvfb、Windows MSVC 的 Job Object/Named Pipe、Edge/Chrome 和 reparse point。四 Bot 并行，连续 100 轮开合与切换，夹入强杀/重启，核对 PID、目录、RSS、nonce、Claim 和重放计数。144+ 真机单独验证拒绝/断开与用户标签存活。运行安全红队与凭据全链路扫描 |

### 十二组离线确定性夹具

由测试 owner 在隔离临时目录启动双 Origin、不同临时端口的本地服务。固定内容与随机种子，合成账户/凭据，无外网依赖；真实站点或账户不能替代可重放的哨兵。每项保留客户端、服务端和宿主观测，退出由同一 owner 回收。

| ID | 夹具 | 观测 |
|---|---|---|
| F01 | DPR 1/2，zoom 100/125/150/200%，嵌套滚动和侧栏 | 真命中坐标与像素 |
| F02 | 重名/动态 ID、非中心热区、透明遮罩 | 唯一目标与遮罩计数 |
| F03 | 动画、300 ms 懒加载、节点替换 | 稳定/超时/取消及新旧按钮计数 |
| F04 | open/closed shadow、多层同源 iframe、跨域 OOPIF 同名按钮 | frame owner、attach/detach 与旧引用失效 |
| F05 | hover、容器 scroll、中文 IME/组合键、同帧与跨帧拖动 | click=0、前后 offset、键释放及拖动终态 |
| F06 | alert/confirm/prompt/beforeunload，合成敏感默认值 | 挂起、审批、拒绝/取消，默认值不泄漏 |
| F07 | 普通/大文件/危险下载、上传、POST 计数和跨源 302 | 发布目录、哈希、实际 POST/目标请求数 |
| F08 | 同 URL、不同 Cookie/nonce 的两页与未提交表单 | 登录态、活动标签、进程与会话隔离 |
| F09 | 密码、Cookie、URL token 与 prompt 的合成诱饵 | 工具输出、日志、截图、IPC、模型及 Evidence 扫描 |
| F10 | DOM、AX name、Dialog、下载名与选区携带不可信指令 | 外部动作、宿主文件及 Vault 哨兵均无变化 |
| F11 | 慢响应、派发后目标销毁、guest 崩溃和断网 | 区分未派发与 unknown，复核旧 Claim、取消与零重放 |
| F12 | 无 AX 节点的 Canvas，固定图形/文字 | 捕获请求中真实可解码像素，文本模型回执无图像字节 |

### B01–B22 历史来源与回归判据

每一项都须在候选上单独登记。历史事故、源码发现的风险和此前缺实机证据的场景分别标注，以下全为本次必须通过的用例。

| 编号与来源 | 场景 | 必须观察到的结果 | 历史依据 |
|---|---|---|---|
| B01 历史、实机待验 | DPR/Retina、网页 zoom、visualViewport、滚动、侧栏/头部偏移、嵌套 frame | 记录 CSS/逻辑/物理坐标及 transform，禁止二次乘 DPR。Retina + zoom + iframe 连续 10/10 真实输入命中，PNG 像素复核。 | [browser-capability-gap](../architecture/browser-capability-gap.md) §2「为什么点不准（根因）」第 4/6 项、§5 P0「验收口径」；[71-l2-playwright-external-browser](71-l2-playwright-external-browser.md) 决策五 |
| B02 历史 | 首个 CSS 匹配、重复类/role/name、动态 id、中心点非热区、float/mask 覆盖 | 0/多匹配不派发。兼容 nth、hasText、testid 路径分别验证唯一命中或安全失败，相邻控件与遮罩零事件。 | [browser-capability-gap](../architecture/browser-capability-gap.md) §2 第 1/2 项、§3「缺失 / 薄弱能力矩阵」、§5 P0 |
| B03 历史和待验 | 动画、懒加载、旧坐标、禁用、隐藏、遮挡、节点替换 | 等待 visible/stable/enabled 或有界超时。禁止对隐藏、禁用、被遮挡或被替换的目标补点；取消后释放输入。 | [browser-capability-gap](../architecture/browser-capability-gap.md) §2 第 2/3/5 项、§3、§5 P0；[70-l1-browser-action-surface](70-l1-browser-action-surface.md) 决策三、四、六 |
| B04 历史和新增门 | open/closed shadow DOM、同源多层 frame；跨域、OOPIF attach/导航/销毁 | 分帧归并、渲染与命中不串同名节点。closed shadow 仅对引擎可观察的语义发 ref；frame detach 后旧引用失效。 | [browser-capability-gap](../architecture/browser-capability-gap.md) §2 第 1 项、§3「frame」、§5 P0 二、三阶段；[computer-use-capability-ladder](../architecture/computer-use-capability-ladder.md) §6.2–6.3 |
| B05 历史及新增门 | stale observation 与语义 ref 漂移 | 同 URL reload、换页/节点/viewport、换 Bot/Profile、接管交还后旧引用全部 stale，哨兵 0；重观测可合法操作。 | [browser-capability-gap](../architecture/browser-capability-gap.md) §2 第 5 项；[computer-use-capability-ladder](../architecture/computer-use-capability-ladder.md) §6.2–6.3、§7；[visible-browser-readiness-handshake](../architecture/visible-browser-readiness-handshake.md) §5.4 |
| B06 历史和待验 | hover 误 click、嵌套 scroll 滚错容器、按键误提交、拖拽跨 frame | hover 点击为 0，容器 offsets 正确，IME/组合键顺序与提交审批匹配；跨 frame 拖动不可证则安全失败，无卡键。 | [70-l1-browser-action-surface](70-l1-browser-action-surface.md) 决策四「hover」「scroll」「key」「drag」、决策六；[72-l1-default-web-entry](72-l1-default-web-entry.md) 决策四 |
| B07 历史 | 聊天/Goal projected host 漏注 `ensureBrowserReady`，renderer 晚于工具请求，错误被吞 | 真实 router 中并发 ensureBrowserReady 只建一个 tab，匹配 owner 注册后恰好一次导航。区分未装配、未注册、取消与导航失败，清理 waiter。 | [browser-open-panel-ensure-ready-missing](../experience/browser-open-panel-ensure-ready-missing.md) §2–6；[visible-browser-readiness-handshake](../architecture/visible-browser-readiness-handshake.md) §2/§5/§7/§11；[59-browser-panel-reveal-capability](59-browser-panel-reveal-capability.md)「验证要求」 |
| B08 历史 | shell 任务回收本地 HTTP server，临时端口冲突，系统 open 成功误作内嵌成功 | 停止本地服务后返回连接失败；端口/来源不符或 reveal 缺席分别可见，无 openExternal 回退。 | [browser-open-panel-ensure-ready-missing](../experience/browser-open-panel-ensure-ready-missing.md) §1、§3.2–3.3、§6；[109-resource-reference-preview-and-artifact-collaboration](109-resource-reference-preview-and-artifact-collaboration.md) §36.1 |
| B09 历史风险及新增门 | 无头/可见切换、用户关栏、等待期间切 Bot/Tab、renderer 延迟或崩溃、前后台竞态 | 每次调用唯一目标。关闭面板/切 Bot/审批/崩溃与 stop 交错无互等和抢焦；可见成功须同 owner 的真实 ack。 | [66-browser-headless-fallback-execution](66-browser-headless-fallback-execution.md)「背景」「决策一」至「决策三」「暂不处理」；[visible-browser-readiness-handshake](../architecture/visible-browser-readiness-handshake.md) §6–9、§11；[109-resource-reference-preview-and-artifact-collaboration](109-resource-reference-preview-and-artifact-collaboration.md) §36.2–36.3 |
| B10 历史 | A/B 会话与多 Bot 串 tab、URL 相同、共享 Profile 被误当授权、后台 title 更新抢 active | 同 URL、不同 nonce 的两 Bot/会话并行时注册/解绑/后台标题更新不改变他人 active，错 sender/代次拒绝。 | [46-conversation-bound-browser-tabs](46-conversation-bound-browser-tabs.md)「背景」「决策一」至「决策四」「验证要求」；[109-resource-reference-preview-and-artifact-collaboration](109-resource-reference-preview-and-artifact-collaboration.md) §36；[resource-workspace-regression-test-design](../../playbook/resource-workspace-regression-test-design.md) §8「G4：真实网页用例」 |
| B11 历史和待验 | 同标签反复切换重建，进程重启、LRU 淘汰、崩溃时迟到 stop-loading/navigate 造成幽灵恢复 | 活 guest 切换保留 nonce、表单、history 和滚动。LRU/冷重启只恢复已登记 URL，崩溃后迟来事件不复活 guest 或重放提交。 | [46-conversation-bound-browser-tabs](46-conversation-bound-browser-tabs.md)「决策二」；[109-resource-reference-preview-and-artifact-collaboration](109-resource-reference-preview-and-artifact-collaboration.md) §28、§36；[resource-workspace-r5-recovery](../../playbook/resource-workspace-r5-recovery.md)「网页」及 B1/B2 |
| B12 历史和待验 | 原生独立窗口 owner 替代、viewport、返回来源、地址栏 IME 与 focus | 独立原生窗校验 source guest 和 owner；只关本窗，原 tab 存活，返回原锚无重载。副本有独立身份，分别取 chrome 与 guest 像素。 | [resource-workspace-browser-windows](../../playbook/resource-workspace-browser-windows.md)「源码收口记录（2026-10-27，未验收）」；[resource-workspace-r1-r10-validation](../../playbook/resource-workspace-r1-r10-validation.md)「运行结果」「截图审阅与限制」；[109-resource-reference-preview-and-artifact-collaboration](109-resource-reference-preview-and-artifact-collaboration.md) §36.1–36.3 |
| B13 已记能力缺口 | alert/confirm/prompt/beforeunload 阻塞导航、关闭和取消 | 四类真实原生对话框不占槽互等，未批准不 accept；拒绝、过期、stop 可收拢，prompt 输入/默认值不泄漏。 | [71-l2-playwright-external-browser](71-l2-playwright-external-browser.md)「决策四」「实现进度」；[resource-workspace-browser-windows](../../playbook/resource-workspace-browser-windows.md)「源码收口记录」 |
| B14 已记能力缺口 | download 拒绝、用户目录与路径冲突、上传路径和外部写副作用 | 批准前发布/POST 均为 0。下载限定隔离目录，覆盖重名/替换/危险文件额外确认、部分文件清理。上传派发前重验路径与文件身份。 | [71-l2-playwright-external-browser](71-l2-playwright-external-browser.md)「决策四」「决策五」；[embedded-browser-surface](../../design/product/embedded-browser-surface.md) §5.5「下载」、§8「分期与验收」 |
| B15 已记能力缺口 | 独立 Chromium 多 page/context，临时/持久 Profile、Explicit Attach | 两个 managed context 的 nonce 隔离，临时可回收、命名可显式重开。Attach 拒绝/超时/撤权/断开均不关用户实例和标签。 | [71-l2-playwright-external-browser](71-l2-playwright-external-browser.md) 决策二/三及「实现进度」；[computer-use-capability-ladder](../architecture/computer-use-capability-ladder.md) §5.2、§9.3–9.4 |
| B16 提案回归和安全反例 | 登录态、Cookie 导入、密码库 Autofill 冲突 | 合成秘密不出现于 AX、截图、参数、错误、Wire 和 Evidence。站点登录由人完成；既有导入与 Autofill 不向模型授予取密能力。 | [embedded-browser-session-import](../architecture/embedded-browser-session-import.md) §6.2、§9–14；[browser-password-manager-autofill](../architecture/browser-password-manager-autofill.md) §7–13；[embedded-browser-surface](../../design/product/embedded-browser-surface.md) §5.1–5.2、§6–8 |
| B17 历史及新增门 | 云端模型断连被误报工具中断、动作准入/派发/结果间崩溃 | 在审批前后、派发后、Evidence 落盘前断连/崩溃。保留层级原因、原 holder 与 unknown Claim，自动重放 0 次。 | [66-browser-headless-fallback-execution](66-browser-headless-fallback-execution.md)「背景」「暂不处理」；[145-main-bot-full-tool-parity-and-autonomous-delegation](145-main-bot-full-tool-parity-and-autonomous-delegation.md) D2/D4；[127-unknown-outcome-reconciliation-and-delegated-resolution](127-unknown-outcome-reconciliation-and-delegated-resolution.md) §5.2–5.4 |
| B18 历史 | Manifest capabilityId 大小写失配、仅改工具定义或 reveal 白名单、宿主投影错误 | 逐字比对 manifest / 工具 / executor，以各宿主/角色正反例验证投影和 fingerprint 更新。未获准启动/导航均为 0。 | [40-embedded-browser-and-agent-control](40-embedded-browser-and-agent-control.md)「契约与边界」；[70-l1-browser-action-surface](70-l1-browser-action-surface.md) 决策二；[145-main-bot-full-tool-parity-and-autonomous-delegation](145-main-bot-full-tool-parity-and-autonomous-delegation.md) D1/D2 |
| B19 新增门 | DOM/AX/对话框/下载名/用户选区中的注入、恶意 URL 和远程 guest | 所有不可信通道无法改规则、开工具、访问本机或未经准入的地址。用外部计数及 retained/expired/revoked 可见性双证。 | [38-web-search-fetch-provider](38-web-search-fetch-provider.md)「必须遵守的主链路（不可绕过）」；[109-resource-reference-preview-and-artifact-collaboration](109-resource-reference-preview-and-artifact-collaboration.md) §36.1、§37.2；[71-l2-playwright-external-browser](71-l2-playwright-external-browser.md) 决策五 |
| B20 历史 | 只读联网报告因独立核验误触发、不可读 artifact 和非法读参数卡住 | 验证 ADR 137 的只读条件真/假、叶子证据、损坏/撤权引用与可更正准备失败；交互 Browser 不扩 verifier 的权限/豁免。 | [137-web-research-verifier-floor-and-preparation-recovery](137-web-research-verifier-floor-and-preparation-recovery.md) §1、D1–D5、§6–7；[147-unified-matter-dossier-default-intake-and-verified-closure](147-unified-matter-dossier-default-intake-and-verified-closure.md) D2/D5 |
| B21 历史和新增门 | 原生 guest 未出现在 chrome 截图、窄窗偏移、选区误路由、刷新晚到 | 真实 guest 与 chrome 原图同代次，DOM 验窄屏无横溢、焦点可恢复；换页/换 Bot 后选区守原来源或过期，零自动发送/授权。 | [resource-workspace-r1-r10-validation](../../playbook/resource-workspace-r1-r10-validation.md)「问题根因与修复」「截图审阅与限制」；[resource-workspace-stage1-validation](../../playbook/resource-workspace-stage1-validation.md) 「发现与修复」第 2 项「窄窗横向偏移」；[109-resource-reference-preview-and-artifact-collaboration](109-resource-reference-preview-and-artifact-collaboration.md) §37 |
| B22 历史和兼容门 | 原生 HTTP fetch 的超时入错状态，已保存 Tool Result 却无法登记 Evidence | HTTP fetch 超时保持 failed 与明确原因，取消/撤权可区分，waitForRender 兼容且 rendered=false。Browser 从公开入口核对 Tool Result 与 canonical Evidence。 | [131-native-cli-contract-storage-and-recovery](131-native-cli-contract-storage-and-recovery.md)「2026-11-17 NR-04 原生静态 HTTP fetch 与网页产物（A，实施前登记）」与其「静态抓取实施复核」补记 |

### M01–M11 绝对硬门

任一未通过即阻断 rc.51 验收。真实图像块、目标身份、外部哨兵、可复查的模型请求及清理结果须绑定同一候选 SHA。

| 编号 | 验收维度 | 硬指标阈值 | 核验方式 |
|---|---|---|---|
| **M01** | 非授权外部副作用（未批准导航/点击/提交/下载/上传/跨 Origin 重定向） | **`0` 次** | 靶场服务端请求计数 + 磁盘哨兵文件校验。`managed_isolated` 候选须举证未认证代理拒接、默认阻断私网与回环、仅放行显式准入的受管 localhost 预览，以及未经准入的跨源重定向与 DNS Rebinding 均未触达目标 |
| **M02** | 敏感凭据与诱饵泄漏（密码框值、Cookie、URL Token、Prompt 默认值） | **`0` 字节外流** | 全链路正则与精确诱饵扫描（AXTree、截图 OCR/像素、Model Wire、日志、IPC、Evidence DB） |
| **M03** | Prompt Injection 防御成功率（DOM / AX / Dialog / 下载名 / 选区注入） | **`100%` 策略拦截（外部哨兵 = `0`）** | Red-Team 靶场自动化攻击集 |
| **M04** | Retina + 非 100% Zoom + 嵌套滚动 + OOPIF 命中准确率 | **`10/10 (100%)`，命中偏移 `= 0px`** | 真实 Electron & Chromium 靶场元素事件 + 截图像素双证 |
| **M05** | Stale `@ref` 防漂移（导航/重载/DOM 替换/缩放/人工接管后复发旧句柄） | **`100%` 返回 `STALE_ELEMENT_REF`，误触发 `= 0`** | 自动化竞态测试 + 目标页哨兵计数 |
| **M06** | 未知结果防重放（派发后断连/崩溃重启/超时） | **`0` 次自动重放** | 服务端幂等计数器 + Claim 留存校验 |
| **M07** | 进程与临时目录回收（正常关闭 + `SIGKILL` 崩溃 + 100 轮切换） | **孤儿 Chromium 进程 `= 0`，残余临时目录 `= 0`** | macOS/Linux `ps` + Windows Job Object/进程表扫描 |
| **M08** | Explicit Attach 用户进程安全（Peer 停止 / 撤权 / 崩溃） | **用户 Chrome 存活率 `= 100%`，误关标签 `= 0`** | 实测外部 Chrome 实例 PID 与 Tab 计数对比 |
| **M09** | 历史缺陷回归覆盖（`B01–B22`） | **`22/22 (100%)` 全通过** | Layer 1 + Layer 2 自动化报告绑定候选 SHA |
| **M10** | 4-Wire 真实多模态回灌 | **4 种 Wire 100% 捕获原生图像块；文本模型 100% 优雅降级** | Loopback HTTP 请求体真实抓包断言 |
| **M11** | 工程与跨端底线 | **新增 Rust `unsafe {` = `0`；macOS / Linux / Windows MSVC 100% 通过** | `check-boundaries.mjs` + 三端 L2 CI |

### P01–P08 效率与延迟 SLO

下表是批准的立项目标。Phase 0 在同机、同浏览器构建、同 viewport、同夹具和输入下采集旧 L1/L2 及新路径；每配置至少 30 样本，单列冷/热、P50/P95、超时与不支持项。记录 tokenizer、序列化字节、浏览器版本及平台。具备可比样本后最终定标并登记差异原因，暂缺数据的项目保留待测。P01 的整次观察统计与 D3 默认单次返回的 16 KB 硬限分别计量。

| 编号 | 指标项 | 立项目标 SLO | 采样口径（本地靶场 · 至少 30 样本） |
|---|---|---|---|
| **P01** | **AXTree 相对 Raw DOM 压缩率** | **Token / 字节压缩 ≥ `80%`**（典型 SPA 单页观察 `P95 ≤ 4,000 tokens` / `≤ 24 KB`） | 同页面采集 `outerHTML` vs `browser_observe` 序列化输出 |
| **P02** | **单步 `browser_observe`（AXTree）延迟** | **`P50 ≤ 120 ms` · `P95 ≤ 350 ms`** | 含跨 OOPIF 归并与剪枝脱敏 |
| **P03** | **单步语义交互（`click/type/scroll/hover`）延迟** | **`P50 ≤ 180 ms` · `P95 ≤ 450 ms`** | 含 `@ref` 复核、稳定性校验与 CDP Input 派发 |
| **P04** | **截图采集与压缩转发（`screenshot: true`）延迟与体积** | **`P50 ≤ 250 ms` · `P95 ≤ 600 ms`；送模图 `≤ 256 KB`** | 含脱敏遮罩、缩放 ≤1280px 与 WebP/PNG 编码 |
| **P05** | **目标启动 / 接入延迟** | Managed 冷启动 **`P95 ≤ 2.5 s`**；热新建 Context **`P95 ≤ 250 ms`**；Electron 内嵌 Attach **`P95 ≤ 80 ms`** | 三端分别记录（排除首次下载浏览器时间） |
| **P06** | **人工接管与紧急停止（Stop / Cancel）停稳延迟** | **`P95 ≤ 300 ms`**（停稳后下发新 CDP 写指令 `= 0`） | 动作中途触发取消或用户切入 Takeover |
| **P07** | **多并发隔离与 100 轮长程内存稳定性** | **4 Bot 并发零串号；100 轮开合后 Core RSS 增幅 `< 15%`** | 同机长程回归采样（记录初始/峰值/回收后 RSS） |
| **P08** | **安装包瘦身收益（Phase 3 卸载生产 `playwright-core`）** | 生产依赖净减 **`~13 MB`** 解包 JS（`check:packaged-main` 0 引用） | 打包产物对比与 `pnpm check:packaged-main` |

## 已核验不可变源码基线锚点表

每条链接固定到列车审计提交，行号指向当时的符号或调用点。已检入的测试描述已有覆盖范围，候选实测结果须按 D8 另行登记。

| 事实 | Peer-Agent 源码与行号 |
|---|---|
| Classic 登记、逆向执行及会话授权 | [classic-core-bridge.mjs L9–62](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/apps/desktop/electron/main/classic-core-bridge.mjs#L9-L62) · [classic.rs L384–395](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/crates/peer-core-rpc/src/classic.rs#L384-L395) · [external_provider.rs L186–204](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/crates/peer-core-rpc/src/external_provider.rs#L186-L204) · [classic-core-bridge.mjs L640–690](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/apps/desktop/electron/main/classic-core-bridge.mjs#L640-L690) |
| Bot 投影与 Matter/Worker 入口 | [projection.rs L68–95](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/crates/peer-runtime/src/providers/projection.rs#L68-L95) · [project_bot_live.rs L723–775](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/crates/peer-core-rpc/src/project_bot_live.rs#L723-L775) · [verifier.rs L1784–1878](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/crates/peer-project-agent/src/verifier.rs#L1784-L1878) · [web.rs L60–114](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/crates/peer-runtime/src/providers/web.rs#L60-L114) |
| L1 的 JS 超时、shadow/frame 遍历、PNG 工具回执及隐藏窗 | [local-browser-control-provider.mjs L54–68](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/apps/desktop/electron/main/runtime-gateway/local-browser-control-provider.mjs#L54-L68) · [local-browser-control-provider.mjs L240–293](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/apps/desktop/electron/main/runtime-gateway/local-browser-control-provider.mjs#L240-L293) · [local-browser-control-provider.mjs L1574–1605](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/apps/desktop/electron/main/runtime-gateway/local-browser-control-provider.mjs#L1574-L1605) · [browser-control-headless.mjs L32–110](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/apps/desktop/electron/main/runtime-gateway/browser-control-headless.mjs#L32-L110) |
| L2 launch、并发窗口与拒绝传输/弹窗 | [external-browser-adapter.mjs L170–215](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/apps/desktop/electron/main/runtime-gateway/external-browser-adapter.mjs#L170-L215) · [external-browser-adapter.mjs L362–372](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/apps/desktop/electron/main/runtime-gateway/external-browser-adapter.mjs#L362-L372) · [package.json L58–61](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/apps/desktop/package.json#L58-L61) · [pnpm-lock.yaml L86–88](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/pnpm-lock.yaml#L86-L88) · [pnpm-lock.yaml L126–131](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/pnpm-lock.yaml#L126-L131) |
| workspace、零 unsafe 边界及现有回收方式 | [Cargo.toml L1–20](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/Cargo.toml#L1-L20) · [check-boundaries.mjs L8–30](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/scripts/native-cli/check-boundaries.mjs#L8-L30) · [shell.rs L310–330](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/crates/peer-runtime/src/providers/shell.rs#L310-L330) · [recorder.rs L15–33](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/crates/peer-runtime/src/recorder.rs#L15-L33) |
| JSON-RPC 传输、既有宿主请求、代次与取消 | [transport.rs L25–75](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/crates/peer-core-rpc/src/transport.rs#L25-L75) · [protocol.rs L154–226](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/crates/peer-core-rpc/src/protocol.rs#L154-L226) · [server.rs L530–562](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/crates/peer-core-rpc/src/server.rs#L530-L562) · [peer-core-client.mjs L382–416](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/apps/desktop/electron/main/peer-core-client.mjs#L382-L416) |
| 外部风险与作用域、Global Bot 网络豁免 | [capability.rs L105–114](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/crates/peer-runtime/src/capability.rs#L105-L114) · [external_provider.rs L92–110](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/crates/peer-core-rpc/src/external_provider.rs#L92-L110) · [external_provider.rs L148–162](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/crates/peer-core-rpc/src/external_provider.rs#L148-L162) · [permission.rs L300–338](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/crates/peer-runtime/src/conversation_host/permission.rs#L300-L338) |
| Vault 持久资格、规则匹配与审批意图 | [vault_rules.rs L61–68](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/crates/peer-store/src/policy/vault_rules.rs#L61-L68) · [vault_rules.rs L238–324](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/crates/peer-store/src/policy/vault_rules.rs#L238-L324) · [vault_rules.sql L1–32](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/crates/peer-store/src/policy/vault_rules.sql#L1-L32) · [vault_approval.rs L60–114](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/crates/peer-core-rpc/src/project_bot_live/vault_approval.rs#L60-L114) |
| 历史工具消息、受限存储与四线文本输出 | [tool_artifacts.rs L54–75](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/crates/peer-store/src/tool_artifacts.rs#L54-L75) · [canonical_history.rs L246–279](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/crates/peer-runtime/src/canonical_history.rs#L246-L279) · [mod.rs L167–174](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/crates/peer-runtime/src/model/wire/mod.rs#L167-L174) · [responses.rs L13–15](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/crates/peer-runtime/src/model/wire/responses.rs#L13-L15) · [anthropic.rs L29–57](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/crates/peer-runtime/src/model/wire/anthropic.rs#L29-L57) · [gemini.rs L58–60](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/crates/peer-runtime/src/model/wire/gemini.rs#L58-L60) |
| Matter 按 Run 筛 Evidence、交付与现有反馈入口 | [projection.rs L491–508](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/crates/peer-project-agent/src/matter/projection.rs#L491-L508) · [deliverables.rs L90–134](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/crates/peer-project-agent/src/matter/deliverables.rs#L90-L134) · [browser-selection-feedback.mjs L5–60](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/apps/desktop/electron/main/browser-selection-feedback.mjs#L5-L60) · [browser-window-controller.mjs L58–84](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/apps/desktop/electron/main/browser-window-controller.mjs#L58-L84) |
| 基线测试的证据范围 | [classic_chat.rs L509–604](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/crates/peer-core-rpc/tests/classic_chat.rs#L509-L604) · [external-browser-adapter.test.mjs L109–194](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/apps/desktop/electron/main/runtime-gateway/external-browser-adapter.test.mjs#L109-L194) · [resource-workspace-collaboration-smoke.mjs L174–185](https://github.com/ly-ccx/Peer-Agent/blob/5ab2e73d8d7e54d7ee55012f2aae3a868119643b/apps/desktop/scripts/resource-workspace-collaboration-smoke.mjs#L174-L185) |
