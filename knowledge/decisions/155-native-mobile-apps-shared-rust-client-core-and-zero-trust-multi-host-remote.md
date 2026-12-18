# ADR 155 · 原生 iOS/Android App、共享 Rust 客户端内核与零信任多宿主机远程连接

创建时间：2026-12-06

最后更新：2026-12-18（Item #592 `e9876` 补充指向 Accepted ADR 165 交叉引用：彻底退役旧 Gateway `remote-access:*` 并全面收敛至本篇 `daemon-remote-access:*`；明确本地桌面全量 RPC 由独立纯 Rust `LocalCoreClient` 承载，不挤占移动端 Noise 库 `crates/peer-client-core`）。前次 2026-12-10（Item #327 修订 D4/D5：废除对话级引擎强锁定与手动「交接上下文」拆分只读新线程 BottomSheet，移动端对话改为引擎胶囊原地直接切换 + 宿主机 Core 后台静默续接；单 Worker Run 冻结、ADR 159 Matter 投影与零信任安全红线保持。更早 2026-12-08 ADR 159、2026-12-07 Item #194 与 Item #218）

状态：Accepted。项目主人于 2026-12-06 在 Item #191（`e2906`）批准 M1–M5 全局定案。本篇登记 D1–D5、M4 原生双端 Beta 与 M5 正式上架。实现、真机与发布验收随实际候选登记。

级别：A。涉及远程网络边界、设备身份、密钥、同步、审批、离线存储和移动发布。

依赖 [ADR 148 · 持久化 AI 同事工作台](148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md) 的 Bot、群聊和审批契约，[ADR 153 · 多币种账本](153-unified-model-pricing-catalog-and-ledger.md) 的 Rust 结算及 [ADR 154 · 多 Runtime 与真包防线](154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md) 的实例、接棒、派发和发布门禁。复用 [ADR 133 · 双宿主](133-unified-rust-core-and-dual-host-architecture.md) 的 Rust Core 单一真源与 [ADR 147 · Matter 2.0](147-unified-matter-dossier-default-intake-and-verified-closure.md) 的任务、活动及产物归属。

> **2026-12-18 · 桌面薄壳化与远程链路收敛交叉引用（Item #592 `e9876`）**：[ADR 165](./165-thin-desktop-shell-rust-core-convergence-and-legacy-retirement.md) 正式彻底退役旧 Gateway 远程访问（`remote-access:*`、`remote-access-controller.mjs`、`setup-remote-access.mjs`），远程接入 100% 收敛至本篇纯 Rust 盲中继 `daemon-remote-access:*`；同时明确本机桌面全量 JSON-RPC 2.0 客户端（`LocalCoreClient`）独立建设于 `crates/peer-core-rpc`（或独立轻量 crate），绝不挤占或扩大本篇 `crates/peer-client-core` 面向移动端的零信任 Noise 远程边界。

## D1 · 原生双端与共享 Rust 客户端内核

移动客户端采用原生 iOS App 与原生 Android App。Mobile PWA 和 WebView 套壳方案正式否决。Desktop、原生移动端及无头 CLI/TUI 共用 Core 协议，用户可以离开工位继续查看、派发、审批和停止工作。每台宿主机的 Rust daemon 持有本机权威状态及执行和授权，移动端提供远程控制与本地离线投影。

| Peer-Agent 模块 | 职责与产物 |
|---|---|
| `crates/peer-client-core` | 零 `unsafe` 的共享客户端内核，直接依赖 `peer-protocol`，由 Desktop 和移动端复用。集中承载约 75% 复杂逻辑，包括端到端加密、硬件身份接缝、多宿主机联邦、断线增量同步、SQLite WAL 离线镜像、幂等队列、审批 CAS 客户端语义、多币种账本聚合及可订阅 ViewModel。Rust daemon 继续执行最终 CAS、计费与授权。 |
| `crates/peer-mobile-ffi` | Mozilla UniFFI 强类型绑定，生成 Swift `async/await` 和 Kotlin `suspend/Flow`，禁手写 C 指针桥接。统一 CI 构建流程从同一套 Rust 源码产出 iOS `.xcframework`（设备及模拟器）和 Android `.aar`（`arm64-v8a` / `x86_64`）。 |
| `apps/mobile-ios` | Swift 6 + SwiftUI，XcodeGen `project.yml` 管理 App、Widget、Live Activity 和通知解密扩展。负责原生界面、系统能力和 Secure Enclave 密钥桥。 |
| `apps/mobile-android` | Kotlin 2 + Jetpack Compose，Gradle KTS 构建。采用 Frost v2 定制主题，接入 Glance、语音磁贴、FCM / 无 GMS 直连和 StrongBox 密钥桥。 |
| 宿主机远程接入与 `crates/peer-relay` | 远程接入复用 `peer-native core --daemon` 与 Core RPC，CLI 负责无头配对。轻量 Rust `peer-relay` 可使用官方托管或独立二进制/Docker 自托管，只转发端到端密文。 |

## D2 · 零信任多宿主机与 3 秒扫码配对

`peer-native core --daemon` 默认仅 loopback，外部监听及 Bonjour 广播默认关闭。用户在 Desktop 或 CLI 显式启用「远程访问」后才开放所选端点。配对目标为符合条件时 3 秒完成，流程需要双端验明身份。

1. **宿主机出码。** 「设置 → 远程访问 → 配对新手机」或 `peer daemon pair` 生成 5 分钟一次性 QR，包含 `hostId`、`hostDisplayName`、`hostEd25519PubKey`、`oneTimePairingSecret`、`candidateEndpoints[]`。无头场景可粘贴等价 `peer://pair/…`。凭据过期、已消费或吊销均拒绝，并可重新出码。配对密钥不得进入日志。
2. **设备建钥与握手。** 手机在 iOS Secure Enclave / Android StrongBox 生成不可导出的设备身份密钥，`HardwareKeyStore` 将平台签名回调提供给 Rust。使用 Noise IKpsk2（X25519、ChaCha20-Poly1305）建连，`oneTimePairingSecret` 用于 PSK 核验。宿主 Ed25519 身份与硬件签名验证绑定到当次 Noise 会话及双方身份，密钥原语各按其用途使用。身份不符、握手篡改或无法提供所需密钥保证即拒绝。
3. **双向确认与撤销。** 手机和宿主机显示同一个 6 位安全指纹供用户核对。Core 原子消费配对资格并发出持久化 `DeviceGrant`，授权限该宿主机和已绑定设备。设备管理显示名称和最近活跃时间，任一端可发起一键吊销。宿主机受理吊销后 1 秒内断开该设备长连接、撤去中继令牌、拒绝重连并停发推送。

`HostConnectionPool` 并发探测每台已配对宿主机可达路径，按下表优先级自动选路。切回 Wi‑Fi 时优先使用局域网，切到蜂窝网络时在可用路径继续当前会话。路径变化后仍校验现有设备授权与宿主身份，按 D3 恢复游标。多台 Mac、PC 或云主机的 Bot、审批、Matter 和账本可联邦汇聚或按宿主机筛选，底层对象和操作始终绑定来源宿主机。配对一台主机不取得其他主机授权。

| 优先级 | 通道 | 边界 |
|---|---|---|
| P1 | LAN mDNS/Bonjour 直连（`_peer-daemon._tcp.local.`） | 同网发现与连接，端到端加密照常执行。同网手机 2 秒内自动发现，已连接时局域网可用后目标 300 ms 内切入。 |
| P2 | Tailscale / WireGuard / 自建公网 TLS 端点直连 | 一样核验 Noise 和设备授权。网络可达性不等于配对或批准。 |
| P3 | `peer-relay` E2EE 中继（WebSocket over TLS 1.3） | 只处理外层 `targetHostId`、`deviceId`、`routingToken`，内层全部是 Noise 密文，代码、对话、命令与 API Key 零明文可见。服务零业务载荷落盘，可托管或使用 `ghcr.io/ly-ccx/peer-relay` 自托管。 |

## D3 · 加密离线推送与多端一致性

**端到端加密离线推送。** 宿主机对审批、提问、Matter 完成、预算阈值或 daemon 故障生成精简摘要，用该设备协商密钥加密为 `< 2 KB` 的 `encryptedEnvelope`。Push Relay 仅收 `devicePushToken`、`priority`、`collapseKey` 与密文，APNs/FCM 盲转。iOS `UNNotificationServiceExtension` 与 Android `FirebaseMessagingService` 调用 Rust 的 `decrypt_push_envelope` 本地解密。iOS 扩展峰值内存硬门 `< 12 MB`，解密器目标 `< 8 MB`。低危可用锁屏快捷审批，高危命令正文在生物识别前隐藏，通知只提供查看和进入完整高危审批的入口。无 GMS Android 使用精简 WebSocket/MQTT 直连保活，与 FCM 形成双通道，按可用性选择，复用同一密文与去重语义。用原生 Foreground Service 和必要电池设置承接国内直装场景，后续可接厂商通道。

| 机制 | 一致性与失败语义 |
|---|---|
| `eventSeq` / `lastSeenSeq` | 每台宿主机生成单调事件序，按宿主机记录游标。重连只补缺失增量，持久化事件投影和游标一并提交，重复或迟到帧去重。SQLite WAL 缓存每 Bot 最近 500 条对话、已缓存产物/Diff、未决审批、Matter 摘要、Runtime 清单与当日用量。离线展示最后同步时间和可读范围。 |
| `clientMutationId` | 文字与语音指令绑定唯一 UUID，断网进入本地待发队列并显示「待发送（可撤回）」。重连按原 ID 幂等重发，宿主机按目标和原指令回执去重，已派发且效果未知的动作按原 `attemptId` 保全与对账，禁止静默重放。 |
| `approvalTicketId` | 宿主机是单写者，按 ADR 154 的动作与授权绑定对一次性单据原子 CAS。首个合法决定生效，另一端收到 `AlreadyResolved` 及真实处理端，在收到事件后归档，目标 200 ms 内更新。离线、超时、断连或撤权时 fail-closed。高危核对 `biometric_attestation` 和本次审批参数及设备。 |
| `revision` | 多端改 Bot、Runtime 或草稿共用现有乐观锁 CAS。冲突显示较新快照并保留本地输入。账本按 ADR 153 汇聚，原币种和订阅参考分别展示，不自行换汇或替代宿主结算。 |

### 2026-12-07 · Item #194 Wave B2.5 宿主接口

- Noise 会话只分发明确列出的业务请求，绑定当前宿主与设备授权。会话无权调用任意 Core RPC、注册 Desktop 身份、执行工具或直接写授权。吊销先持久封闭设备授权并通知现存会话，再独立处理中继路由清理。已跨入宿主的动作按原回执对账。
- D3 事件是宿主现有读取面的派生投影。游标与派生状态一起发布，可重放近期增量；宿主超过保留窗口时明确要求客户端重新获取权威投影。重建只替换同步派生事实，保留设备身份和本地待发、结果未知的动作。消息通过 Core 的稳定输入 ID 接收及查询。多币种保留原币种与成本性质。
- 移动审批修订为宿主审批记录的摘要。高危放行签名绑定宿主、DeviceGrant、票、参数、修订、决议与一次性随机量，随机量在宿主接收时以设备为域持久消费。真实审批入口按已有工作区写锁核对预期记录，复用 Vault 与实时等待者的原决议和回执路径。本地 Desktop 和 CLI 继续走原入口语义。
- 交接、空闲释放和停止沿 Core 各自的准入与核验。停止请求与真实停稳分别报告。移动端增加强类型接口，继续导出已有 native 方法。
- 配对设备可注册隔离通道的推送 token。宿主按设备协商密钥加密唤醒信封，推送唤醒副本只包含事件类别和对象身份。Wave B2.5 验证密文产生与撤权，正式 APNs/FCM 分发沿 D5 的 M5 排期。

## D4 · Frost v2 移动交互与高危审批

沿用 [Peer 产品体验规范](../specifications/peer-product-experience-standard.md)和[人机交互契约](../specifications/peer-human-agent-interaction-contract.md)。复用原版 19° 歪头 `BotAvatar` 矢量、8 种花色与配饰，外置引擎只加右下 14–16 px `ExecutorIcon`。朴素去框，单层纸面用 16 px 外边距与 0.5 px 发丝线分层，零嵌套边框。Paper/Obsidian 使用既有语义色，文字对比度 ≥ 4.5:1。CTA 用石墨实心键帽，Azure 只用于选中、链接及进行态。主导航、语音、审批及 Stop 放在屏幕下 45% 拇指区，触控目标至少 iOS 44 × 44 pt、Android 48 × 48 dp。支持动态字体及系统返回（Android Predictive Back），按原规范恢复焦点和读位。

| 主 Tab | 内容与动作 |
|---|---|
| 同事 | 切换单台或全部宿主机，显示待拍板条、总管战报、无边框置顶小猫宫格与 Bot/群聊进度列表。群聊复用三猫叠头像，显示 9 px 状态点、宿主机标识与外部引擎角标。无待办时隐藏待拍板条。长按排序或取消置顶，按住语音可指定 Bot 与 Runtime 派发。 |
| 对话 | 按 Bot 或群继续聊天，呈现流式消息、折叠工具轨迹和真实产物卡。~~新建或空对话可从引擎胶囊选择已准入实例，首个有效输入持久接收后会话锁定引擎。跨引擎续聊拉起原生「交接上下文」BottomSheet，由宿主执行 [ADR 154](154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md) D4 的 Core 预览与提交。~~ ~~复用最多 8 KB UTF-8 的 `ContextHandoffPack`，按宿主回执打开同一 Bot 下的新线程。~~ ~~2026-12-08 ADR 159：包仍不超过 8192 字节 UTF-8，只含文件指针与 SHA-256，按宿主回执打开同一 Bot 下的新线程。~~ **2026-12-10 Item #327 修订**：单条对话不再锁死引擎，也废除手动交接拆分只读新线程的 BottomSheet；任意阶段点击引擎胶囊即可原地切换已准入就绪引擎并当场生效，头像右上角品牌角标跟随活跃引擎动态刷新（`Peer Core` 保持纯净原版猫），由宿主机 Core 按 [ADR 154 2026-12-10 修订](154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md#item-327-seamless-runtime-switch-2026-12-10) 自动静默隔离会话并续接上下文（详见 [文末修订](#item-327-seamless-runtime-switch-2026-12-10)）。工作现场以半屏/全屏原生 BottomSheet 呈现 Matter、产物、Diff 和 Routines（仍读取 ADR 159 的 `lifecycleState`、文件指针与 SHA-256）。运行中常驻 500 ms 远程 Stop。 |
| 审批 | 多宿主机统一收件箱，按待处理、提问与已完成查看。显示命令、路径、影响范围及实际 Runtime，收到其他端的处理回执后归档。 |
| 宿主机与引擎 | 连接通道、延迟、CPU、RSS 和受管进程，支持释放空闲 CLI 进程。平权展示每台宿主机的引擎、版本与认证态，以及同源多币种额度、订阅参考与可展开用量。入口含扫码配对、已绑定设备、外观与安全锁。 |

原生产物审查器提供竖屏单列统一 Diff、横屏分栏、行号、语法高亮、Frost 增删行和文件跳转。截图与 HTML 报告支持缩放，由审查器进入审批或回到对应对话对指定文件提出修改。配对诊断呈现 LAN、Tailscale/其他直连及 Relay 的真实握手结果。

- **中低危审批。** 使用原生三按钮「允许一次 / 本工作区长期允许 / 拒绝」，长期规则只对有资格的动作开放。系统快捷入口同样遵守 D3 的 CAS 和授权。
- **高危审批。** 删文件、push、越界写和改安全设置须展开风险详情、向右滑动到底，再通过 Face ID / Touch ID 或 Android 指纹等平台生物识别完成硬件验签。iOS 用 `LAContext`，Android 用 `BiometricPrompt` 和 Android Keystore，原生滑轨提供分阶触感。宿主机验证本次 `biometric_attestation` 后才允许 CAS 消费单据。高危仅本次或拒绝。硬件不可用、校验失败、滑动未完成、取消和断网均不能执行；锁屏、微件与快捷按钮同样受该门限制。
- **紧急 Stop。** 从手机发出 Stop 到宿主机受管进程树真实停稳的实机预算为 ≤ 500 ms，沿 ADR 150 平台收容与 ADR 154 的结算。等待远端回执时如实显示请求状态，断线或效果未知保留原执行身份及待对账状态。
- **iOS 系统集成。** Dynamic Island 紧凑显示小猫与运行点，展开显示进度、引擎和跳转/Stop。ActivityKit Live Activities 更新锁屏和后台进度，任务结束后收起；WidgetKit 提供三种尺寸；App Intents 与 Action Button 承接按住语音派活，真机验证 Action Button 3 秒内发出指令。
- **Android 系统集成。** Live Updates / Foreground 进度通知显示在跑状态，支持通知栏低危快捷审批和回复。Jetpack Glance 微件展示在跑 Bot 与 USD/CNY 花销，`TileService` 语音磁贴打开原生派活界面，真机验证从任意 App 下拉磁贴后 3 秒内完成语音派发。

## D5 · 移动端发版门禁与分期

[ADR 154 的 Gate 1–5](154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md#d6--五道零泄漏发版防线)继续约束桌面发版。含移动端的 Beta 及正式候选额外通过下列移动准入，任一项失败、缺证据或候选漂移，阻断 TestFlight、APK、Internal Testing 或正式上架。按[发版流程](../../playbook/release-process.md#移动端原生发布门禁)记录受测候选、真机/OS、通道、阈值、截图和回执。

1. **共享 Rust 协议和制品。** `cargo fmt`、`cargo clippy -- -D warnings`、`cargo test`、零 `unsafe`，CI 同源产出 `.xcframework` / `.aar`。实测未开启远程访问时零外部监听、扫码发现、过期/复用及吊销拒绝、Noise 篡改立即断开、LAN/Relay 抓包零明文、按序补拉和并发审批 CAS。中继审计日志零明文，单连接内存 `< 32 KB`，支持万级并发连接。iOS 解密扩展实机峰值 `< 12 MB` 且零超时截断。
2. **双端双主题快照。** iOS 用 swift-snapshot-testing 与 XCUITest 真实模拟器截图，Android 用 Compose Roborazzi 并以真机复核。在两种主题下注入多宿主机非空重数据，覆盖置顶区、长命令审批、超长路径 Diff、USD/CNY 双币账本、工作现场/切引擎 Sheet 和 Stop（2026-12-10 Item #327：由原「交接上下文 Sheet」改为「原地切引擎 Sheet」，不再渲染锁标或拆分新线程）。截图逐张由主理人像素终审，核对 19° 小猫、≥ 4.5:1、零嵌套边框、窄屏及字体放大。验证 200 Bot 列表、支持 120 Hz 的真机滚动零掉帧，以及原地切换引擎后流式续写与上下文连续。
3. **真机五项必验流。** iOS 与 Android 在真实 daemon 上分别完成：① 3 秒扫码配对及通道诊断；② Wi‑Fi ↔ 5G 无丢消息续流（恢复 `< 1.5 s`）；③ 锁屏收到加密审批推送，前往高危审批执行滑动和 Face ID/指纹，未验签必须拒绝，并发仅首个决定生效；④ 后台情况下 500 ms 内熔断远程 Codex 受管进程树；⑤ 杀后台后以飞行模式冷启（`< 300 ms`）查看缓存历史和 Diff，恢复联网 1 秒内增量补平。验证 Android 同时覆盖 FCM 设备和无 GMS 国内直装机。M4 在隔离测试通道完成推送与锁屏演练，公网中继和正式推送分发安排在 M5。

| 里程碑 | 交付边界 |
|---|---|
| M4 · `rc.56` 原生双端 Beta | Wave 1 抽取共享 Rust、UniFFI 和宿主远程接入，交付 Desktop/CLI 扫码配对与 LAN/Tailscale 等直连。Wave 2 并行交付 iOS TestFlight、Android 直装 APK / Internal Testing，完成四个主 Tab、切引擎、工作现场 Sheet、生物识别审批、原生 Diff、宿主机一览及真实 Stop。 |
| M5 · `rc.57+` 原生双端正式上架 | 正式提供可托管/自托管 `peer-relay`、APNs/FCM E2EE 离线推送与无 GMS 直连、iOS 灵动岛 / Live Activities / WidgetKit / Action Button、Android Live Updates / Glance / 语音磁贴。Coach 复盘、OS 内核沙箱（#158）、Computer Use（#155）沿各自决策验收。中继密文、推送内存及长期压测有界均须有实测回执。 |

<a id="adr159-revision-2026-12-08"></a>

## 2026-12-08 · ADR 159：移动端读同一投影

[ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 修订对话行的交接包（用户对话级的交接弹窗已由下方 2026-12-10 Item #327 废除）。Matter 半屏继续原生绘制，并读取同一 `lifecycleState`、文件指针和 SHA-256。原生壳、零信任远程和真机门禁保持。

<a id="item-327-seamless-runtime-switch-2026-12-10"></a>

## 2026-12-10 · Item #327 修订：移动端对话原地无缝切换引擎

本节对齐 [ADR 154 · 2026-12-10 Item #327 修订](154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md#item-327-seamless-runtime-switch-2026-12-10)，修订 D4 对话交互与 D5.2 快照断言：

- **取代范围**：废除 2026-12-07 Item #218 在移动端对话中引入的首条消息锁定、锁标展示、原生「交接上下文」预览/提交 BottomSheet 及拆出只读新线程流程。
- **现行移动端行为**：用户在对话页点击引擎胶囊，即可在原地直接切换当前宿主机上已准入的就绪引擎，当场生效并动态刷新头像右上角品牌角标（`Peer Core` 保持纯净原版猫）；历史 `handed_off` / `legacy_mixed_readonly` / `lockedRuntime` 对话同步解封可读可写。底层原生会话隔离、防 `A → B → A` 过期 `resume` 及切外部引擎首轮 `≤ 8 KB` 脱敏可读摘要注入完全由宿主机 Rust Core 静默完成，移动端不向任何引擎透传密钥、旧 Grant 或原生 session ID。
- **保留范围**：D1 原生 SwiftUI / Compose 壳与零 WebView 套壳、D2 零信任 Noise 配对与多宿主机联邦、D3 加密离线推送与 CAS 审批、D4 高危生物识别审批与 500 ms 远程 Stop、D5 真机门禁，以及 Matter 半屏对 ADR 159 `lifecycleState` / 文件指针与单 Worker Run 冻结的投影全部保持不变。实现与真机验收随代码候选另记。
