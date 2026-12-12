# Peer 当前产品改造计划

## RC.54 执行引擎管理（Item #192 Phase 4）

E08/E15/E17 承接运行时目录、三页签详情、实例 CAS、池释放回执和对话与项目 Bot 选择器。L0 核对真实 Core 下的 Finder 发现、并发保存、旧默认回落、空闲及忙碌回合、草稿与双主题。E13 在组合候选核对发行包、三端 L2 及标准视觉包。 [ADR 154](../../knowledge/decisions/154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md)

## ADR 151 跨 Bot 协调与宿主机租约（2026-12-04，待实施验收）

B1/B2 与 ADR 150 R1 并行。B3 在主理人批准双端 1:1 设计后由 E04/E08/E11/E15/E17 承接控制、权限、同源回执及过渡，E13 按实际候选验收。遵守 `e2134` 不改壳、不动原版小猫。 [ADR 151](../../knowledge/decisions/151-inter-bot-mail-targeted-broadcast-and-host-resource-lease.md)

## ADR 150 多 Runtime 与统一用量（2026-12-03，rc.52 R1 待实施验收）

R1 由 E08 承接设置与 Bot 绑定，E04 承接真实审批，E15 接统一用量；R2 经 E11 对齐 Native 命令、异构群与限流接棒。E13 按各期候选登记 R01–R07 及恢复实证。 [ADR 150](../../knowledge/decisions/150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md)

## ADR 149 Browser Use 2.0（2026-12-03，rc.51 待实施验收）

E09 在 Phase 2 接入 Tier 2/3、元素批注与同目标停稳；E13 在最终列车候选对照 12 靶场、22 项历史回归、11 项零容忍门和 8 项 Phase 0 定标的 SLO。 [ADR 149](../../knowledge/decisions/149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md)

## ADR 148 持久化同事工作台（2026-12-03，待实施与验收）

Matter Core 前驱后，Phase 1 合并协议、权限、调度与迁移。Phase 2 合并 ADR 147/148 Desktop 的 E04–E12、E15、E17。Phase 3 合并 Native 与双语。E13 使用同一最终 rc.51 候选核实 14+12 门，三端 L2 后发版。 [ADR 148](../../knowledge/decisions/148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md) · [Desktop / Native TUI 2.0 设计](./peer-persistent-workspace-2-0-design.md)

## ADR 147 统一任务手册 Matter 2.0（2026-12-03，待实施）

Phase 1 交 Core 发起、核验、关单、活动和真实 loopback 闭环，Phase 2 按 E04/E05/E06/E09/E12/E15/E17 收敛 Desktop 入口、Frost 与双主题实拍，Phase 3 补 Native PTY 及双语文档。E13 在 rc.51 最终组合候选核对 12 项硬门。 [ADR 147](../../knowledge/decisions/147-unified-matter-dossier-default-intake-and-verified-closure.md) · [Desktop / Native TUI 2.0 设计](./peer-matter-dossier-2-0-design.md)

## ADR 146 内置全局 Bot（2026-12-03，待实现）

E04/E05/E06/E07/E08/E10/E11/E12/E17 纳入内置全局 Bot。Phase 1 先实现 Core 主体、锁、权限和设置接缝。Phase 2 落 Desktop 与双主题 Electron 专项。Phase 3 落 Native CLI/TUI、PTY 及双语文档。E13 以 rc.51 最终组合候选核对终端、宽窄与真实批准、恢复和跳转。 [ADR 146](../../knowledge/decisions/146-builtin-global-peer-bot-and-cross-project-concierge.md) · [Desktop 与 Native TUI 设计](./peer-global-bot-design.md)

## ADR 144 默认工作树隔离与阶段回执（2026-12-02，待实现）

Phase 1 沿 E04/E06 的任务详情与 Matter Run 接入同源诊断，E15/E17 核对 Desktop/TUI 的目标纠正、重连和回执连续性。Phase 2 验证实际写作用域、资源互斥与合回/清理恢复。最终组合走 E13。 [ADR 144](../../knowledge/decisions/144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md)

## 大历史输入连续性（2026-12-02，Item #108）

E02/E11/E12 的 P0 补项，待实现与候选验收。验证超限旧工作区首次取得租约后排空积压、Desktop/TUI 冷开及重连接替、独立线程继续执行、阻塞与解除主动刷新，以及诊断脱敏。用隔离副本核对原正文、回执、游标和旧工具效果。[ADR 104-progressive](../../knowledge/decisions/104-progressive-interaction-and-coordination-storage.md#411-规范读写预算2026-12-02) · [ADR 85](../../knowledge/decisions/85-project-agent-hosts-inputs-and-surfaces.md#决策)

## 快速会话退役（2026-12-01，决议已接受）

Item #92 从 F5-D、E02/E03/E11 的候选范围移出 Quick Chat 窗口与弹选。退役验收覆盖升级后忽略旧设置、菜单与快捷键设置移除旧动作，以及启动、保存和恢复默认时均不注册 Quick Chat 热键。[ADR 85 修订](../../knowledge/decisions/85-project-agent-hosts-inputs-and-surfaces.md#2026-12-01-退役快速会话)

## ADR 142 渠道月度预算与隔离校准（2026-11-30，待实现）

Phase 1 进下一 RC。E08/E15/E17 覆盖 P33/P36、C002/C026 的渠道组保存、Frost 摘要、校准回执和窗口连续性，Rust 计费、PT 月度查询、隔离及手动降级走定向验证，最终组合走 E13。Phase 2 批量开启、终端顶部展示与独立账单适配器按需排程。[ADR 142](../../knowledge/decisions/142-channel-local-monthly-spend-budget-and-isolated-sync.md)

## ADR 141 任务书与工作现场（2026-12-01，Phase 2 已合入）

| 分期 | 对应工作包与退出条件 |
|---|---|
| Phase 1 | E06/E15 承接 PR #390 紧凑壳，核对可信折叠与原详情、执行控制和历史入口。 |
| Phase 2 | E04/E05/E06/E09 承接事务 Store、四工具、五态、Needs You、独立线程、Desktop 与 Native CLI 接线及 TUI 只读。E15/E17 核对 P06/P10、C216–C218 与 U10/U13/T02/T03/T08/T09 的宽窄、键盘、IME、读位与焦点。 |
| Phase 3 | 沿相同工作包验证固定来源的可比轮对照与逐规则去重建单。单 Matter 多写须另经独立 Accepted ADR。 |

Phase 2A/2B 已合入开发线 `fdeb9e6a097c91716f476eff71c0f4dec3c2ec63`。真实 IPC 及 Core 的 Electron 专项、Native CLI 集成、Native TUI PTY 与三端 PR L2 已在候选 `efa84a5ef8f39a9ed42cb48583fc04e3782cac34` 通过。最终组合候选走 E13 发布门禁。[Peer-Agent PR #411](https://github.com/ly-ccx/Peer-Agent/pull/411) · [PR L2](https://github.com/ly-ccx/Peer-Agent/actions/runs/46608144338) · [ADR 141](../../knowledge/decisions/141-bot-matter-brief-work-panel-and-thread-architecture.md) · [交互矩阵](./peer-interaction-standardization-matrix.md#adr-141-任务书与工作现场2026-11-30规范已接受) · [动效与过渡矩阵](./peer-ui-motion-transition-matrix.md#adr-141-任务书导航与回执连续性2026-11-30规范已接受)

## ADR 118 固定结果的来源状态

P14，`15915dd7` 补来源状态及观察范围，`237b4ae5` 的 macOS 安装副本验证磁盘写满后保存失败、保留输入和显式重试。最终组合候选与系统辅助技术验收继续推进。见[实施台账](../../playbook/v0.1.0/interactive-results.md)。

## ADR 118 普通回复与试算控件边界

P14，`237b4ae5` 完成普通回复与生成控件动作归属的 Electron 专项。工作区在生成树前说明本机试算范围，原宿主治理状态由原事实源持有。系统读屏、生产兼容和最终组合验收见[实施台账](../../playbook/v0.1.0/interactive-results.md)。

## ADR 118 固定结果跨设备摘要

`fa9348e9` 补齐 P06／P14 的 `origin_only` 阅读状态，沿原 EvidenceView、TUI 任务详情和 CLI 固定引用读取。已用真实合成任务的可携带副本核对 Desktop、TUI、CLI 同版摘要。新候选的全仓工程检查与标准包见 [IUI 台账](../../playbook/v0.1.0/interactive-results.md)。

## ADR 118 无试算会话的表现恢复

`f4d7fb9d` 补齐主区旧布局及静态摘要读位的关闭检查点。专项通过，固定提交的整包采集和全仓复跑按 [IUI 台账](../../playbook/v0.1.0/interactive-results.md) 跟进。

## ADR 118 Bot 归属替换退出恢复

已打开的 Desktop 主区和独立视图接入原保存核对、复制和明确放弃，`9f37d847` 隔离 Electron 专项通过。无存活视图的旧布局、真实模型正式交付与标准包按 [IUI 台账](../../playbook/v0.1.0/interactive-results.md) 继续。

## 任务详情核验状态可读性

`c53a27f9` 修复标准包复核中发现的低对比度，隔离 Electron 核验专项通过，整包复采与审阅按 [IUI 台账](../../playbook/v0.1.0/interactive-results.md) 跟进。

## ADR 118 Desktop 静态墓碑恢复（增量验证）

代码 `aac32860` 接入固定墓碑读取、Desktop 原报告及独立窗口读位恢复。生产清理与完整产品验收继续按 IUI 台账推进。

## ADR 118 Remote 固定结果（增量验证）

`03f0589a` 已接原配对与项目授权下的任务详情。手机宽度 Chromium 专项和真实 HTTP/WebSocket 回环通过。CLI exec、生产清理和完整产品验收仍按 [IUI 台账](../../playbook/v0.1.0/interactive-results.md) 推进。

## ADR 118 TUI 任务报告降级（增量验证）

`4e3d1cb7` 已接 `/result N` 的固定摘要和有界初始条件表格。使用既有任务报告、焦点和工作区归属，实际终端渲染覆盖翻页、退出和错误作用域。CLI exec、Remote 与完整产品验收继续按 [IUI 台账](../../playbook/v0.1.0/interactive-results.md) 推进。

创建时间：2026-10-23
最后更新：2026-12-04（对齐 ADR 140 v3 Memory 2.0）

> 状态：当前改造的分解与排序基线；已补齐全产品页面/组件交互状态及 UI/动效/过渡覆盖矩阵。E02–E04 P0、E05–E06、E07–E08、E09–E10、E11–E12 及 E15–E17 本批消费者已在隔离分支落地并完成内容/diff 审阅；候选验证待发布。其他工作包继续待实现/待核；历史分批交付不等于合入开发线；本轮按用户授权合并全部开放 PR，状态见下节。不安装或发布。
> 定位：[路线图](peer-product-roadmap.md)决定押什么，[改造总纲](peer-transformation-charter.md)锁壳层与阶段，本文把当期体验收敛拆成有依赖和退出条件的工作包。产品方向仍以[北极星](peer-product-alignment.md)为准。
> 约束：[Frost 体验规范](../../knowledge/specifications/peer-product-experience-standard.md)、[人机交互契约](../../knowledge/specifications/peer-human-agent-interaction-contract.md)、[动效规范](../../knowledge/specifications/motion-system.md)、[过渡规范](../../knowledge/specifications/transition-system.md)与[执行规程](../../playbook/product-experience-development.md)。

ADR 118 的当前增量：C221/C222 固定材料试算组件及编辑会话（`9c726072`）之后，C223/C224 与正式资源协议、typed IPC/preload、原生状态/阅读检查点和受版本保护的恢复记录已在 `518420a4` 接线；实际隔离 Electron → SQLite 链与三图实现者自审通过，SDK 四图也重采核对。发布源仍为领域夹具；Artifact/混合标签、布局及返回消费者、按需模块故障、原草稿链、Verifier 目标和组合验收尚未完成，功能默认关闭，ADR 保持 Proposed。不沿用历史 E13/RC35 产品验收覆盖新入口；详细范围与缺口统一维护在 [IUI 台账](../../playbook/v0.1.0/interactive-results.md) 和对应两份矩阵新条目。

后续进展：`98693645` 已验证原生缺控件文件时保留摘要、源码及草稿，确认保存后重载并恢复原读位，4 图实现者自审完成；主工作区相应恢复仍待正式标签链验证。`30cb612b` / `11e2a617` 完成含固定引用的布局格式 2、同 owner/CAS 和已打开旧写者拒写证明。134 项 Node、118 项 Bun 组合通过；上述其余缺口及完整验收仍未关闭。

增量 `f5eaa173`：在 `8b3ffbcf` 主区标签/连续性之后，新增 C228 条件交回原草稿；实际 prepare/claim/持久草稿/ack/宿主读回，以及原 Composer 人工发送、队列/Conversation/委托固定材料已接。295 项 Node、55 项 Bun、真实 Electron 与 6 图自审仅证明该专项，不能沿用旧发布证据或据此启用功能。

增量 `fd4fce5a` / `c85b3a42`：固定目标/完整冻结条件的 Verifier 真实检查证据已接 Desktop/TUI 控制模型链；C223/C224 保存恢复区分历史已提交、可信未提交与未知，接管先结算原请求并保留待确认本地输入。后者 153 项 Node、46 项 Bun、真实 Electron 双窗口及 8 图实现者自审通过，复用原 Frost/静态状态，无新增动画。

增量 `4d33ae4e`：C223/C224/C228 冻结摘要从固定发布程序的初始控件重建标签；可终止 Worker 外计算、事务内再次核对，原视图退役即中止，明确重试不丢原点击条件或后续输入。174 项 Node、54 项 Bun、真实 Electron 双窗口与 8 图实现者自审通过；沿原草稿链可见 Trial name / Divisor 等标签。

最新增量 `c57f603b`：P14/P06 原任务工具别名经真实任务/调用及规范发布来源解析，在原 EvidenceView 打开固定结果；unchanged 保留原发布任务，旧文件证据继续原路径。178 项 Node、9 项 Bun、Desktop build/type/architecture/IPC 及实际 Electron 专项通过，8 图实现者自审已记录。主 Bot 报告/回复的固定引用、新版本入口、其余多入口、真实模型和最终完整验收继续按 [IUI 台账](../../playbook/v0.1.0/interactive-results.md) 推进；Proposed/default-off 不变，单项通过不代表阶段退出。

增量 `8140ce58`（2026-11-04）：P06/P14 的主 Bot 报告与回复已接共享固定引用投影，原 Plan/sourceRevision 和权限/核验门不变；真实 Desktop ToolHost 与 TUI 宿主链、279 项 Node、28 项 Bun、工程检查及 Electron 专项通过。从持久回复引用打开原 EvidenceView，8 图已逐张实现者自审，independent=false；发布及模型为控制夹具。head/predecessor 导航、完整留存/多入口、实际模型与最终组合验收继续推进，功能默认关闭且 ADR 保持 Proposed。

增量 `0af50095`（2026-11-04）：新增 C229/P06/P14 受控版本导航，主区原标签与独立窗口只打开宿主确认的 head/predecessor；保留旧原始输入和检查点，新版本不迁移旧值。实际导航发现并修正共享焦点选择器误取旧标签的问题。172 项 Node、32 项 Bun、工程检查及 Electron 专项通过，10 图逐张实现者自审，independent=false；完整模型/入口/留存/产品验收仍见 [IUI 台账](../../playbook/v0.1.0/interactive-results.md)。

## ADR 118 受保护条件准入与恢复（2026-11-04，增量验证）

P06、C221/C223/C224 的 `ecb77e0d` 已接可识别凭据/原生权限载荷准入：原文仅留有界编辑内存供修正，宿主和共享校验不保存、求值或冻结；原确认状态及 Bot 草稿保留。沿 Frost 原控件/静态提示，无新动效、导航、权限或存储格式。175 项 Node、82 项 Bun、Desktop/TUI 类型、Desktop 构建和架构/UI 检查通过；真实隔离 Electron 通过，11 张图逐张实现者自审，review.json 源码绑定及限制见两份覆盖矩阵。

真实模型验证命令另在 `c7e83b28` / `ece95b44` 提交；两条实际编码路径的首次生成、驱动失败种子修复和原生主动拒绝后的诚实降级已有专项证据。仍待主 Bot 委托→独立核验→交还完整故事、完整留存/清理、多入口及最终组合门禁/标准产品 packet，不因此退出 IUI-00—04 或开放默认关闭的能力。

## 已确认 Demo 接入真实 Bot 工作现场（2026-11-01）

后续用户指定的文件阅读区整理已在 `36801263` 落地：文件身份/地址/模式/动作分层，沿 Frost 字号、ChoiceStrip、MotionDetails 与真实读取骨架，补齐 C219/C220；源码真实加载、路径、Diff 空态及 340/420px 分栏已局部设计自审。读取与草稿/权限/存储边界不变，测试及完整回归仍待 E13；范围见两个覆盖矩阵的新文件阅读条目。

代码草稿：[PR251](https://github.com/ly-ccx/Peer-Agent/pull/251)，接入 `46e51a11`，动效补齐 `ffc9e71c`。

用户本次授权范围：把当前任务条替换为右侧浮动面板，展示 Bot 公开注意力、真实任务、委派 Agent 的进度/卡点与产出资料，宽屏默认展开，窄屏从顶部 SVG 图标打开。C 级表达改动，覆盖 P06/P10、C216–C218，复用 E04/E05/E06/E09/E15/E17，不新增运行时或授权契约。

实现已按源码和 diff 自审；用户追加要求启动真实开发窗口并补动画，现已加入共享 token 驱动的可逆开合、宽屏留位、概览/资料淡入及真实步骤宽度过渡，保留同一面板、主对话与 Composer。用户指定的本机源码宽窄/开合/快速反向终态、Escape 归焦与资料视图保留已局部查看；未测逐帧性能、系统减少动效或真实步骤更新。范围、真实来源、加载/失败/历史边界及恢复责任已同步[交互矩阵](peer-interaction-standardization-matrix.md#bot-工作现场浮动面板2026-11-01)与[UI/过渡覆盖表](peer-ui-motion-transition-matrix.md#bot-工作现场的响应式连续性2026-11-01)。新增投影用例和原身份用例适配未运行。联合候选的 build/test/type/architecture/IPC 与完整产品回归仍由 E13 发布前执行，本记录不是发布验收或独立复核。

## PR214/215 汇合验证（2026-10-24）

用户明确要求本次合并并提前本地测试。E16/E17-F5 增加入场落定释放与退出终点保护，PR215 防闪烁沿共享 useMotionSettled/visualMotion 收敛，保留保存防重、失败恢复和定位；原 PR214 的类型/测试夹具接线已修正。

原生 Quick Chat 菜单的宿主漏收既有关闭事件也已补齐，使旧 DOM 退出后再接下一次入场；属于 B 级窗口事件接线，无新 IPC 契约或能力边界。

本地已核对 12 设置分区、5 个抽屉 tab、菜单反向与归焦、草稿保留、宽窄窗和减少动效，以及两处强度保存/失败的回执后稳定性。源码头、完整冒烟/CI 结果及实际合并标识以[本次验证记录](../../playbook/v0.1.0/surface-motion-merge-validation.md)为准。E13 仍负责完整发布包、真实模型/安装版/辅助技术与其他宿主；本次局部通过不提升整个产品为已验收。

## 菜单、浮层、抽屉和设置过渡补齐（2026-10-24）

E16/E17-F5，P1；关键草稿保存恢复继续按 E02/E08 优先。**全量源码梳理与本批实现/diff 审阅完成，测试和产品回归待 E13 发布前**。基线代码 040a3e1b / 知识 e4184b8；本批代码 [59451598](https://github.com/ly-ccx/Peer-Agent/commit/59451598dc513e0702bbacc961c1b366f73efbe3)；沿既有隔离分支和 PR214/74 交付，不混原工作区 dirty。

| 子任务 | 当前落地与范围 | 发布前保留 |
|---|---|---|
| F5-A 菜单/轻层 | C214 MotionSurface 接 21 模块 25 处；共享入退场/关闭停用/反向与 ref 所有权；含经典菜单、补全、查找、悬停预览 | 开关/子层/快速反向/原焦点/IME/读位/锚点移除/窄窗 |
| F5-B 模态/抽屉 | 逐点盘点全部 Overlay/Drawer 和按钮关闭；补绕过、push/cover/rail、RTL；子会话先保存再退场，失败/期间新编辑保现场，旧代次与重复关闭隔离 | dirty/异步保存失败/迟到/反向、原生窗口/嵌套/无结束事件 |
| F5-C 设置/折叠 | 12 分区一次 fade；移除服务目录级联与独立 timer；C215 MotionDetails 接 13 模块 17 处原生折叠；保原 SettingsDisclosureContent；修 OAuth 空壳关闭 | 原生折叠/嵌套/内容变化/溢出/减少动效/读屏 |
| F5-D 宿主与例外 | 系统表单/窗口、Gateway 原生与终端、内容历史明确静态/宿主负责，不重挂 guest | 实际 Electron/多屏/终端/远程与辅助技术；不以静态登记代替验收 |

新增 C214/C215 后实际 Desktop 非测试 TSX 215，数量不是符合率。C 级表达与 UI 关闭准备，无协议、IPC、权限、Evidence、持久化或 System Context 变更。四个关闭准备边界用例已补写未运行。逐源清单见[实施记录](../../playbook/v0.1.0/surface-motion-sweep.md)；[交互矩阵](peer-interaction-standardization-matrix.md)和[UI/动效/过渡覆盖表](peer-ui-motion-transition-matrix.md)已同步，后续取证回写这些原行，不另开验收账本。

## 回复状态与设置后台读取补修（2026-10-24）

E16/E17-F4（C 级菜单过渡补修，P1）：左下角设置应用菜单原为 open 条件直接挂载/移除，未接入退场保留或 motion class。C122 接共享 rise/淡入与 fast 淡出，位移消费 shift-sm；关闭即 inert/aria-hidden，视觉退场由 watchVisualMotion 有界收尾，重开取消旧收尾。导航及原 Escape/Tab/外点/归焦不等待动画，焦点调用保读位；reduce/隐藏/API 缺失沿静态终态。P04、U08/U11、M02/M04/M18、T03；内容/diff 已审阅，真实开关/反向/偏好与无结束事件待 E13。

E07/E17-F3（C 级排版修复，P1）：用户指出回复头像/名称过小，身份与内容间留白过大。头像由 19 px 改消费 `--space-8`，名称由 11 px 注释字改为 `--ui-font-body`，身份行后只留 `--space-2`。别名锚点脱离 flex 排版但保留原 ID/定位，空公共正文载体不占 gap；连续回复与消息身份不变。P06/C138/C144、U02/U03/U12、T06；只审阅内容/diff，多别名、无正文失败、长名/字号、引用定位与读位留 E13。

E08-F2（C 级反馈归属修复，P1）：用户继续指出调整模型时对话左侧出现“正在保存…”。首次 F1 只抑制后台读取，仍将模型保存反馈挂在对话布局中，现移除该挂载。模型/强度/通道保存只在原模型按钮表达忙态，失败/未保存请求在入口留提示，原浮层保留重读、重试及舍弃；机器人抽屉反馈归模型设置组。普通保存不插对话文字、不闪成功提示，真实回执与 pending 恢复链不变。覆盖 P06/P17/P34、C114/C128/C137/C161/C163/C203；内容/diff 审阅，慢保存、失败后关开与窄窗/读屏仍待 E13。

E08/E11-F1（B 级适配修复，P0）：复核确认旧 TUI 包持有该机器人租约，TUI 模型投影漏传强度列表/默认值，把已声明的 `max` 误拒绝。补原元数据到路由的传递，保留严格能力校验；桌面非持有方重试的 `HOST_OFFLINE` 映射明确接管指引。本地校验不能写成模型端拒绝；不改个人模型配置，不旁路接管。根因与边界见下方记录，候选验证仍 E13。

E04/E08-F1（P1）：用户反馈“等待/耗时较久”占位与截图返回后的设置闪字。C 级表达修复：无公开正文时显示已有 Activity 真实阶段；有公开进展后普通过程留详情，权限/恢复/停止明确。删除固定 15 秒替换；仅接收回执不冒充模型运行。后台设置读取静默保留当前控件，真实失败/保存/待恢复反馈继续可见；已知强度拒绝在第一层说明原因和模型菜单位置。详见[状态、事实、恢复及验证缺口](../../playbook/v0.1.0/reply-status-feedback-20261024.md)。

本轮现场只读观察了失败卡、原始详情及模型菜单；没有修改个人模型配置、重试或发送真实模型请求。状态边界测试已补，既有产品脚本收紧公共正文安静呈现的要求；本地测试与完整回归未运行，待 E13。界面提示修复不代表模型端速度或无输出问题已解决。

## 全部 PR 汇合与模型分工补修（2026-10-24）

用户明确要求合并两个仓库全部开放 PR，并修复全局模型分工缺少思考强度。原清单为代码 16 项（197、198、199、200、201、203–213）、知识 7 项（67–73）；含 draft 与堆叠目标分支。逐项审阅、保留原提交身份，CI 阻塞修复推回原 PR，按真实检查结果正常合并，不绕过保护。合并状态与最终候选见[交接记录](../../playbook/v0.1.0/experience-ui-motion-transitions.md#全部-pr-汇合与模型强度补齐2026-10-24)。

- 模型分工：八个角色在跟随档位、固定模型、自动池模式均可独立设置或清除强度；保留模型路由关系，只有一个模型也可设置。选项来自合格候选实际声明的交集，已保存预览显示最终强度；不兼容由宿主拒绝/保草稿，不静默改模型或降档。显式强度也约束恢复候选，已冻结任务不改变。
- PR204 与 E06/E17 合并后：档案拖动保留原宽度记忆/双帧入场，同时接共享 usePointerResize 的 capture/遮罩、Esc/失焦/取消/卸载清理；关闭态分隔条不可交互。PR206 保留 Markdown、单行引用回显与卡片键盘，和 E02/E11 草稿/焦点恢复整合。
- A/B 边界先登记 [ADR83](../../knowledge/decisions/83-model-routing-by-role.md) 与 [SDK 事件约束](../../knowledge/specifications/runtime-sdk-boundary-architecture.md)：RoleSetting 复用可选 reasoningEffort，SDK 正式声明既有 stream.discard。沿原设置/IPC/事件链，不新增能力、许可、Evidence 或 Context Source。
- C114/C128 统一模型面板：浏览服务商不写配置，滑块保留到实际保存回执收尾；忙碌入口可接回焦点并阻止重复动作，失败保旧保存事实及待重试草稿。
- E05 阅读保护：在原生 scroll 捕获阶段记录实际手势后的锚点，补 React 投递延迟的恢复与 listener 清理；打开会话的同帧最终几何再作一次有界复核，当前仍 pinned 才贴底，卸载取消、空闲不循环。检查脚本以真实滚轮表达意图，保留原位置门限。
- C123 待处理期限：到期只请求宿主重读并刷新父计数，真实回读才更新清单；逐对象/期限有界，时钟偏差不反复轮询，失败保旧清单、离开清理 timer。
- E02/E04 问题卡片：回执 unknown 保留选择和原 inputId/answerTo，只有 canonical/received 才收起；重试沿同一输入，检查真实持久记录仅一条。
- E16/E17 发送/退场占位：新增 C213 复用集中式 motion-enter-layout、既有时长/缓动展开新输入与等待回复；历史/虚拟重挂载不重播，缺 API/reduce/后台静态；已解决问题先固定零占位再等待 React 移除；动作前记焦点归属，真实回执后交本地输入，reduce/正常一致，外移/后台撤销。
- 本次合并门禁 CI 与此前基础点查分别记账；完整发布 packet、安装包、真实模型/授权和跨宿主验证继续 E13，不因 PR 合并自动完成。新增 C212/BotDrawerResizer、C213/ConversationRow 后实际 Desktop 非测试 TSX 213、TUI 13。

## 用户授权的基础交互点查与补修（2026-10-24）

代码 `a0ae1a334292305161693b58bb87522322a6c3df` / [集成 PR213](https://github.com/ly-ccx/Peer-Agent/pull/213)，基于本地合并线 `ed0f81b4`。用户明确要求提前实机点查，本次执行范围内的手动交互及三项针对性检查；不是发布验收。详细路径、结果和限制见[实施交接的基础点查记录](../../playbook/v0.1.0/experience-ui-motion-transitions.md#用户授权的基础交互点查2026-10-24)。下文“未运行”是原批交付记录，本节只更新本次实际执行的部分。

- E05/E12：消息列表和输入框原先作为同级节点使用相同 workspace key，更新后残留多个列表，造成内容叠影和多个“回到最新”。为两者分配独立身份，重进对话及窗口重载后复查通过；新增实际渲染树身份用例。
- E10/E17：机器人壳的新建自动化误接经典聊天草稿，页面返回机器人后看不到模板。改用既有 AutomationCenter 编辑器；顶部及空态两个创建入口、舍弃返回均已点查。经典聊天入口保留原行为，无新增调度或授权路径。
- 已点查打开对话、页面往返、12 个设置分区、五个档案标签、任务详情/Evidence 返回、记忆编辑取消、模型/权限菜单、需要你/历史浮层、新建机器人、附件选择取消、Skills/MCP 与自动化入口。草稿与阅读模式往返保留、dirty 设置继续/舍弃也已检查；临时草稿已清理。
- `useConversationWindow.browser.test.ts`、`BotConversation.identity.test.ts`、`automationCreateNav.test.ts` 三项通过。仍须 E13 最终组合候选的全量 build/test/type/architecture/IPC 与产品 packet；本次没有真实模型发送、授权/执行、创建自动化或修改已保存配置。正常开发窗口重载已恢复首屏并可重新打开对话；崩溃页自身恢复仍未重演，不标修复。

## 本轮实施进度（2026-10-24）

| 工作包 | 当前状态 | 交付与后续责任 |
|---|---|---|
| E15 / R2–R3 · UI 消费者收敛 | **本批消费者实现已审阅；候选验证待发布** | ChoiceStrip 统一能力/Skills tabs 与 MCP 本地枚举；能力、已装 Skills/MCP 读失败保快照，未知数量不显示零，详情/开关按真实回执，嵌套控件不误开卡；文件新建显式确认/取消、失焦留名称/IME；Gateway 既有样式作角色适配 |
| E16 / R2–R3 · 动效治理 | **G11/G12 与 F5 当前实现已审阅；候选验证待发布** | F5 轻层/设置/原生折叠补齐；共享 motionEnvironment/visualMotion 统一偏好、隐藏、取消、无 API、finished 拒绝与有界收尾；粒子采样/帧可中止、捕获失败保真源；接入 Overlay/presence/disclosure/问题、档案/FLIP/塌缩、头像/思考球及流式显示泵 |
| E17 / R2–R3 · 过渡连续性 | **本批消费者实现已审阅；候选验证待发布** | 问题静态关闭及条件归焦，rail/折叠/档案反向取消旧收尾；MCP 编辑离开 guard，文件创建原作用域回执、显式取消/条件归焦；经典授权立即提交原回调，不等退场；显式查找/定位静态到位，不改变阅读意图 |
| E11 / R3 · 跨入口一致性 | **当前路径实现已审阅；候选验证待发布** | 精确复用 PR198；终端卡片/编辑焦点分开，先保存后卸载/关闭，失败留原编辑器；远程 IME、原请求回执、阅读锚点、详情关闭与旧响应隔离；CLI/ACP 沿现有事实对照，原生宿主行为仍待发布取证 |
| E12 / R3 · 启动、大历史与恢复 | **当前路径实现已审阅；候选验证待发布** | G10 固定品牌等待移除；bootstrap 重读/失败保旧壳层。Desktop 追读每批最多 4 页，可继续；TUI 50 条公共投影且不递归 stat 全部历史；远程每次一页、缺口明确。ADR104/105 恢复/备份身份不变，未知执行不自动重放 |
| E09 / R2 · 附件、引用、产物与 Evidence | **当前路径实现已审阅；候选验证待发布** | G08；图片/文本/元信息、按原 ID 有界定位、核验/任务/观察/自动化 Evidence 与 Workbench 预览受控读取/重读；失败与过期明确，复制/打开/关闭可恢复 |
| E10 / R3 · 记忆、目标和自动化 | **当前路径实现已审阅；候选验证待发布** | G09；读取失败保快照、逐对象写锁/回执、会话草稿/版本冲突核对、修订记录/导出取消与真实路径；自动化 pending/未知回执随会话草稿保留，各 view 状态反馈，后台安静，TUI 只读错误与真空分开 |
| E07 / R2 · token 与共享组件 | **本批消费者实现已审阅；候选验证待发布** | 共享普通/紧凑控件与焦点 token、SettingsRow/FormFeedback/按钮/输入；设置/新建/模型/档案消费者收敛，模型专属 keyframes 复用 motion。其他存量继续按矩阵 E15 分批迁移 |
| E08 / R2 · 新建、模型、配置 | **当前路径实现已审阅；候选验证待发布** | 复用 PR197/200；新建名称/IME/未知创建；模型浏览不写入、真实配置与当轮快照分开；G04 与通用/Git/routing/vision/档案保存恢复、连接/目录/元数据 dirty 离开；新增只在会话内保留非凭据草稿 |
| E05 / R2 · 滚动与导航 | **实现已审阅；候选验证待发布** | Bot/经典共享用户意图策略；布局碰到底不恢复跟随，发送/compaction/背景查找不抢回。按机器人保存有界会话内阅读锚点，旧页每批最多 4 页，可中断/继续/回最新；经典重用真实 turn 快照 |
| E06 / R2 · 焦点与浮层 | **实现已审阅；候选验证待发布** | 模态/菜单/档案/查找/tooltip 共享逻辑层级，modal inert/Tab/focusin、最上层 Escape、单次外点/归焦；G05 tabs、G06 拖动撤销/屏障/清理、G07 tooltip 已实现；隐藏内容 inert，昂贵切换显式激活 |
| E02 / R1 · 草稿和发送恢复 | **实现已审阅；候选验证待发布** | Desktop Bot 与 TUI 共用本机恢复 kernel/store；完整 envelope 先落盘，同目标/同 inputId 手动 retry；只以匹配的真实 input 或公共会话确认。G01/G03 已实现，发布前核对重开/切换/写失败/冲突/损坏/附件/未知回执 |
| E03 / R1 · IME | **实现已审阅；候选验证待发布** | 共享 composition/229/Process/keyup，候选 Escape 不删正文，菜单和全局动作先让给 IME；TUI 复用真实宿主键名/事件 seam。各系统 IME 与真实终端仍须取证，不宣称终端总能提供 composition 信号 |
| E04 / R1 · 决策与结果一致性 | **实现已审阅；候选验证待发布** | generic ok 不制造 done；宿主真实 approval/current card 和当前核验/验收事实优先，旧 presentation resolution 不覆盖；TUI cancel 独立并拒绝执行。清单/生命周期/权限策略沿现有真源消费，核验/签收/Git交回不合并。跨消费者/迟到/过期/撤权对照归 E13 |
| E13 | **发布前待执行** | 原批用例未全跑。完整门禁与产品回归须绑定按[发版流程](../../playbook/release-process.md)冻结的最终组合候选 |

代码 `7f38f121c7bff5859e54ea98b25d315e07ad3cc8`；[PR212](https://github.com/ly-ccx/Peer-Agent/pull/212)（draft，叠加 PR211）、[实施交接](../../playbook/v0.1.0/experience-ui-motion-transitions.md)。**本批消费者实现已审阅，候选验证待发布**。起点 `ec1de36b01d844497ea9ad663bc2e2b03bcfa0d9`，知识父提交 `572f153f3b3bd68b2e1f0a6fd0111b943f9f3b96`；两仓分支 `codex/experience-ui-motion-transitions`。只提交隔离分支的本批文件，未混入主工作区 dirty，也未合并 GitHub PR。

流式显示泵的文本批次为 B 级影响：只交出已收到文本并保留顺序，不新增请求/合成正文；其余是 C 级表达。没有新增协议、IPC、存储、权限、Evidence、触发器或 Context Source。新增 C210/ChoiceStrip、C211/FileEntryInput，实际 Desktop 非测试 TSX **211**、TUI **13**。只做内容/diff 自审；边界用例已补写/调整但均未运行，测试、build/type/architecture/IPC、截图及交互回归留到 E13 最终合并候选。不是独立评审或发布 Pass。

本地联调补修（2026-10-24）：用户点击机器人触发 `Illegal invocation`。代码 `ed0f81b4` / [集成 PR213](https://github.com/ly-ccx/Peer-Agent/pull/213) 已将 E05 `useConversationWindow` 的 request/cancel 包装为显式 `Window` 调用，保留原同帧调度、阅读意图与取消策略。C 级 UI 接线；新增真实 hook+有 receiver 约束的用例，未运行。仅确认重启该开发实例后可打开同一机器人、历史与输入框可见；未发消息或操作原任务，不等于全量回归。崩溃页原重载未恢复，采用重启恢复，reload 机制仍待 E12/E13 核对。

E11–E12 前一批代码 `ec1de36b01d844497ea9ad663bc2e2b03bcfa0d9`；[PR211](https://github.com/ly-ccx/Peer-Agent/pull/211)（draft，叠加 PR210）、[实施交接](../../playbook/v0.1.0/experience-entry-recovery.md)。**当前路径实现已审阅，候选验证待发布**。本批起点 `df25f859`；知识父提交 `73faf96679306977acbbaa6b666986532e70bb83`。两仓分支 `codex/experience-entry-recovery`。通过真实分支 merge `546a81bf` 复用 PR198 head `86eb3fbbd055a4225ac4b74ac8dc6bcb3e1312d3`，保留原提交身份；未合并 GitHub PR，也未纳入 PR206 的 Markdown/System Context 或主工作区 dirty。B 级影响限 TUI client 的有界读取/关闭生命周期，Desktop/Gateway 为 C 级表达；没有新增协议、IPC、持久路径、权限、Evidence、触发器或 Context Source。本批无新增 TSX，实际 Desktop 209、TUI 13。测试用例已补写但未运行，构建/类型/架构/IPC 与回归留发布前。G11/G12 与其他存量继续 E16/E17/E13。

E09–E10 前一批代码 `df25f859b71025a2173096d6a0bdda0c1fdfa4ee`；[PR210](https://github.com/ly-ccx/Peer-Agent/pull/210)（draft，基于 PR209）、[实施交接](../../playbook/v0.1.0/experience-previews-controls.md)。起点 `815ab136`；知识父提交 `b8206bd9781329d28dfc157a3b71fb0460f8d7d9`。只在隔离 worktree 实现 C 级表达与恢复，未新增 IPC、协议、存储、能力、许可、Evidence 或触发器；测试/回归继续留发布前，不合并其他 PR。

E07–E08 前一批代码 `815ab1363143788aab3c672e850db96cb7685e45`；[代码 PR209](https://github.com/ly-ccx/Peer-Agent/pull/209)、[实施交接](../../playbook/v0.1.0/experience-settings-closure.md)。基于 E05–E06，另 merge 复用 PR197 `21c3f424`、PR200 `132a0e47` 原提交；没有合并 GitHub PR 或复制 dirty。自身增量 C 级 renderer/i18n；依赖已有协议/runtime 变更归 PR197。没有新增持久草稿或配置事务协议；未知创建先查列表，部分宿主写入仍按现有契约恢复。测试与回归留到发布，矩阵仅标实现已审阅。

E05–E06 前一批代码 `2a0ee98be84344b8ae6499ee48b6d25b281afa32`，父提交 `b64337f3`；[代码 PR208](https://github.com/ly-ccx/Peer-Agent/pull/208)（draft，依赖 PR207）、[实施交接](../../playbook/v0.1.0/experience-navigation-layers.md)。C 级 renderer/i18n 表达修改，不改运行时事实或增加持久阅读路径。测试和回归仍留到发布；TUI/远程与原生跨窗口适配归 E11，未随共享组件批量标达标。

前一批代码 `b64337f3329539ac2fcc2a16220b62842cdf1ae0`，实施父提交 `7f900bdb`，知识父提交 `9126ed5`；[存储/协议边界](../../knowledge/architecture/project-input-recovery.md)、[实施交接与覆盖限制](../../playbook/v0.1.0/experience-p0-input-decisions.md)、[矩阵本轮登记](peer-interaction-standardization-matrix.md)。本轮新声明的数据路径先写约束再实现；不新增工具、许可、Evidence 或 Context Source。原主工作区 dirty 文件未进入交付。下列旧源码事实仍作基线，不代表该实现已进入发布或主线。

代码评审：[Peer-Agent PR207](https://github.com/ly-ccx/Peer-Agent/pull/207)（draft，未合并）。

## 1. 当前判断

Peer 已进入 **0.1.0 项目代理闭环的收敛期**。机器人壳、任务派发、授权、验证、记忆、目标、多入口与恢复已有实现和发布记录。接下来的主任务，是让它们在同一条委托链里保持一致、可靠、可恢复的体验。

下一阶段围绕六件事：意图有回执、行动有归属、执行有边界、结果有依据、中断可恢复、注意力归用户。先保护真实工作与用户控制，再统一组件和动效；共享元素、羽化、品牌特效最后安排。

0.1.0 继续以修复、兼容与验收收口；大范围视觉重排、远程新权限和新能力另列后续版本。新规范不自动把所有存量差异升级成 GA 阻塞，阻塞与否由对核心流程的实际影响决定。

## 2. 事实基线：版本与状态不能混

| 层次 | 本次核对事实 | 能说明什么 |
|---|---|---|
| 最新稳定版 | GitHub stable/latest 为 `v0.0.18` | 不能把预览线叫正式 0.1.0 |
| 最新预览发布 | [RC26](https://github.com/ly-ccx/Peer-Agent/releases/tag/v0.1.0-rc.26)，2026-10-23 10:25（北京时间），tag 指向 `3583d06a971f16bcf8f0b23090bc452f2b21e08a` | 已公开发布，不等于 GA，也不等于下面本地组合版本 |
| 远端开发线 | `origin/PeerAgent/dev/0.1.0` 为 `3583d06a` | 本轮取用的正式集成基线 |
| 本地试用组合 | `cb2f5695ea164fec7a291570c27c640217c98f1b`，比远端开发线多 10 个提交，包含 PR197/199/200 及 PR198 较早切片 | PR198 最新 head 尚未包含；可读到新实现；本地 merge 不代表 GitHub PR 已合并或已发布 |
| 知识发布依据 | `origin/main` 为 `43fece5fde940d60009158382450b0a5533374c5`；主工作区 HEAD 仍为 `cfa51a2` 且含其他在制文件 | 发布事实以远端固定版本记录为依据，不用旧工作区计划推翻新交付 |
| 新体验规范 | 知识提交 `19454d4`、代码 AGENTS 提交 `347e5550` 均已推到 `codex/product-experience-standard` | 用户已指定为开发基线；尚未合入主开发分支，需在集成工作中显式纳入 |

[RC26 固定发布记录](https://github.com/ly-ccx/Peer-Knowledge/blob/43fece5fde940d60009158382450b0a5533374c5/playbook/v0.1.0/rc26-candidate.md)记载：连续公开回复、统一悬浮面板、任务核验详情、渐进读取、可移植恢复已经交付；240 张必需截图逐图自审与 Verify、组合候选门禁和隔离官方包恢复有对应证据。本轮只核对记录与仓库/PR状态，没有重跑这些检查。

仍需单独覆盖：真实模型质量与时延的代表性、原生 macOS blur 合成、Windows/Linux 交互安装、完整读屏、长期日用及 GA 决策。RC26 的用户主动更新记录不作为本轮个人运行实例的验证。本轮没有启动、替换或重启应用。

## 3. 在途改动先归位

2026-10-23 查询到的开放 PR 如下。它们是当前快照，下一次集成/发版必须重新盘点。

| 项 | 当前状态 | 进入计划的方式 |
|---|---|---|
| [代码 #197](https://github.com/ly-ccx/Peer-Agent/pull/197) 模型与强度统一面板 | open；head `21c3f424`；本地组合含其实现 | 复用这次面板，检查保存、作用范围、冻结回合与窄窗，不重做选模器 |
| [代码 #198](https://github.com/ly-ccx/Peer-Agent/pull/198) TUI 切换、回车、对话卡片 | open；head `86eb3fbb`；本地仅合入旧切片 `c8423eb2`，未含最新 head；原生复现记录限该 PR 声明范围 | 作为跨入口修复基线；不要把普通任务 composer 修复泛化成全部机器人输入已达标 |
| [代码 #199](https://github.com/ly-ccx/Peer-Agent/pull/199) 只读 Git 与委派预检 | draft；head `b0767a16`；静态审阅交付，测试留到发布 | A/B 级能力准入；依赖 ADR106 的评审与合入，不用本地可见代码宣称正式可用 |
| [知识 #67](https://github.com/ly-ccx/Peer-Knowledge/pull/67) ADR106 | draft，尚未合入 main | 不能通过本计划把待评审契约改成 Accepted |
| [代码 #200](https://github.com/ly-ccx/Peer-Agent/pull/200) 新建机器人名称优先 | open；head `132a0e47` | 复用新入口，保留受管空项目与已有目录绑定两种语义 |
| 两仓体验规范分支 | 已推送，当前未列入开放 PR | 集成时单独纳入本次规范和 AGENTS；不以“已经 push”代替主线生效事实 |
| 本轮交互矩阵与体系规范 | 两仓 `codex/product-interaction-matrix`，分别承接前次已推送的规范/计划提交，只改文档和 AGENTS | 纳入规范集成；源码登记和待核状态不是产品代码已改造或主线已合入 |

祖先核对确认：PR197/199/200 的上述 head 已在本地 `cb2f5695` 中，PR198 最新 `86eb3fbb` 不在；本地 `Merge PR #198` 的第二父提交是 `c8423eb2`。集成前必须核对精确 head，不能只看 merge 标题。

下次发布按[发版流程](../../playbook/release-process.md)确认本轮纳入和顺延范围。冻结候选前确认纳入项已审查、解决冲突并完成合流。规范分支也需完成提交范围明确的集成。

## 4. 已有能力如何处理

| 领域 | 已有基础 | 本轮计划定位 |
|---|---|---|
| 机器人壳与任务现场 | ADR80/84/85，Beta 与 RC 已交付 | 维护当前“机器人列表 → 项目代理 → 原任务”动线，旧原型 A 只作历史/经典入口 |
| 授权与继承 | ADR101 主 Bot 权限主体、子任务动态继承已进入发布记录 | 统一作用范围、回执、失效与撤回表达；不重新发明权限系统 |
| 生命周期、核验与进展 | ADR102/103 及后续结果跟进已有实现 | 找跨列表/对话/详情不一致的消费者，不另起状态表 |
| 连续回复与按需过程 | RC26 连续段落、同一头像、任务核验详情 | 保住已有连续性，处理失败/停止/恢复边缘；不重新展开全部内部链路 |
| 存储与大历史 | ADR104/105 渐进交互读取、增量协调日志、可迁移内容证明 | 继续沿查询边界和派生索引，不重做“大爆炸 SQLite 迁库” |
| Frost 共享实现 | tokens、motion、focus scope、SettingsGroup、滚动策略已存在 | 补契约覆盖与调用方收敛，避免再引组件库或复制上游令牌 |
| 记忆、目标、主动性 | 0.1.0 已有实现；来源、撤回、触发与静默契约存在 | 按真实日用闭环核对，优先表达可理解的来源和控制 |
| TUI、CLI、远程 | 共享 Runtime 与相关发布/修复记录存在 | 语义一致、宿主适配；0.1.0 远程只看/发消息，批准仍回电脑 |
| Browser/Computer Use、ACP | 既有 Provider/宿主入口与专题计划 | Browser 已按 ADR 149 入 rc.51；rc.52 优先多 Runtime R1，通用 ACP 随 R2，Computer Use 与 OS 沙箱随后预研 |

## 5. 按整条用户旅程收敛

| 用户旅程 / 产品面 | 本次具体工作 | 规范重点 | 工作包 |
|---|---|---|---|
| 首启、绑定、新建机器人 | 名称/已有目录语义、无模型/无权限、加载失败和返回 | 意图与边界明确，错误可恢复 | E01、E08 |
| 列表、搜索、需要你 | 数字与明细一致、真实下一步、定位原任务 | 行动权单一投影，不靠颜色独自表达 | E04 |
| Composer、引用、附件 | 草稿隔离与恢复、发送回执、失败重试、IME、并发读附件 | 不误发、不无声丢失、不重复执行 | E02、E03、E09 |
| 对话、长历史、过程 | 同一回复身份、滚动意图、过程可收起、详情按需 | 输入/阅读/焦点由人掌握 | E05、E06 |
| 授权、计划、问答 | 可读范围、提交回执、原问题归属、失效与迟到决定 | 批准不等于执行成功，普通回答不代替授权 | E04 |
| 任务详情、核验、结果、Git 交回 | 机器结束/核验/签收/交回分开；缺口在第一层 | 结论有依据，能回到原现场 | E04、E09 |
| 模型、设置、档案 | 实际值、来源、角色/机器人作用域、保存失败 | 一套控件与持久事实，冻结当轮配置 | E07、E08 |
| 记忆、目标、自动化、通知 | 来源/撤回、触发条件、暂停/恢复、只在有意义变化时打扰 | 能控制、能追溯、安静推进 | E10 |
| 文件、图片、浏览器、终端、预览 | 对象来源、局部滚动、缩放/分栏终止路径、错误返回 | 真实对象、键盘可达、嵌入能力不越界 | E09 |
| TUI/CLI/远程与经典界面 | 共用事实/输入身份、焦点清理、终端键名、能力限制提示 | 同一执行真相，不照搬 Desktop 像素 | E11 |
| 启动、重启、升级、长期数据 | 有界读取、恢复事实、不重复副作用、兼容备份 | 可恢复、不开性能旁路 | E12 |
| 全局视觉、动效、无障碍 | 8/12/16 曲线、字体、组件状态、减少动效/透明度 | 一套语义，降级仍完整 | E06、E07、E13 |

### 5.1 全量范围与状态责任

上表是用户旅程索引，具体拆解以以下两张矩阵为准，不另造一份完成清单：

- [全产品交互状态矩阵](peer-interaction-standardization-matrix.md)：78 个页面/入口；原始登记 Desktop 201 个非测试 TSX（348 个具名声明），按已实施增量扩到当前 211 个，目录 C001–C211；TUI 当前全部 13 个非测试 TSX、CLI/ACP、Gateway 网页、托盘/通知/窗口及 TS/MJS/CSS 交互 seam。每行列状态模板、源码机制/事实、差异或具体待核项、排程和 E 工作包。
- [UI、动效、过渡体系覆盖表](peer-ui-motion-transition-matrix.md)：U01–U16 的 UI 角色、M01–M18 的运动语义、T01–T10 的上下文交接，分别映射现有实现、缺口、优先级和任务。

这是源码覆盖登记，不是当前 211 个 Desktop 模块已全部达标。静态已有 S、确认差异 G、发布待验证 V、语义不适用 N/A 分开；无默认态之外的验证不填 Pass。G01–G12 是排程依据，不自动等于故障严重度。

新页面/组件/交互状态进入开发时同步 P/C/U/M/T 责任；拆分/移除时保留来源映射。隐藏/兼容界面仍登记，但不借矩阵把远程批准、机器人市场或其他远景功能提前扩进 0.1.0。

## 6. 源码可确认的优先缺口

### C1：跨机器人草稿与失败待发状态

本地 `cb2f5695` 中，`BotComposer.tsx` 使用局部 `useState` 保存文本，`useComposerAttachments.ts` 保存附件；`BotConversation.tsx` 以 `key={workspaceId}` 重建 Composer。发送回调是 void，Composer 发起调用后立即清空本地文本与附件。`useBotConversation.ts` 已有按 inputId 的 pending/failed/retry，**不能说所有发送失败都会丢失**；但 pending 在切换 workspace 的 effect 中清空，本次看到的路径没有承接未接收输入的跨切换恢复。

E02 本轮已先记录 A 级本机存储/协议约束，再用既有 projectRuntime device 目录恢复正文、引用、附件和未确认 envelope；renderer 不新增 fs 或 localStorage 真源。实际改造与待验证边缘见首页进度。

### C2：组合输入的共享事件边界

初始源码已有 `nativeEvent.isComposing` 与 `Process`，没有证据证明“中文必然误发”。本轮 E03 已把 composition、229/Process、keyup 和 IME→补全→提交的优先级纳入共享 seam，主 Bot/经典/Quick Chat 已接入，候选 Escape 保留正文；TUI 依实际终端信号处理。未使用全引擎 500 ms 吞键窗口，行为验证留到发布。

### C3：验证记录与新规范覆盖不是同一个集合

RC26 有完整的当时发布验证；新规范新增的跨切换草稿、完整读屏、文本放大及部分宿主边缘不能由旧截图数推导达标。现有集中 keyframe 检查也不覆盖全部语义、性能、焦点和减少动效要求。E13 将条款映射到已有回归场景，缺的记录为待覆盖，不虚构已完成的全产品审计。

### C4：从源码差异补齐到三个标准化体系

矩阵 G01/G03 将输入恢复覆盖到主 Bot 和 TUI 项目输入；不能把经典 composer 的修复当成全部入口完成。G04–G09 对应设置静默失败/dirty 离开、tabs 键盘、分割条取消、tooltip、图片失败与记忆读取/写入回执。G10–G12 对应品牌等待、粒子 JS 减少动效与问题折叠 API 降级；G10 已随 E12 移除固定等待并补重读，G11/G12 已随 E16/E17 实现静态/中断/API 兜底；三者实际行为仍待 E13。

这些差异都附固定源码；其余状态列具体待核边缘，发布再取行为证据。E15–E17 接住 UI、动效和过渡的横向责任，具体修改仍由已有闭环工作包与当前允许文件承接，不启动一次全产品重写。

## 7. 工作包与依赖

表中 P0/P1/P2 表示排程优先级，不等于已经认定的缺陷严重度；发布阻塞依据实际缺陷及既有 GA 分级，不能把每个 P1 工作包都算成未关闭的 P1 故障。

“实现退出”只要求本次改动、内容/diff 审阅、真实事实映射与未运行项记录。表中交互/结果条件在发布验收时实测；用户明确要求时才提前执行测试。工作包不是并行发给多个模型的指令，也不预先授权变更所有锚点目录。

| ID / 优先级 | 交付物与代码锚点（代码仓相对路径） | 依赖 / 分级 | 结果条件与边界 |
|---|---|---|---|
| E00 / P0 | 本次事实基线、在途清单、规范集成、全产品 P/C/U/M/T 矩阵与旧文档收敛 | 本文；C 级文档 | 发布/远端/本地/草案分别标注；不把旧卡重新列为未实现 |
| E01 / P0 | PR197–200 与 ADR106 的范围、冲突、来源和集成责任清单 | E00；沿原 PR A/B/C | 先完成 ADR 审查再集成对应 A 级实现；不把本地试用组合当发布候选 |
| E02 / P0 | **实现已审阅，候选待发布验证**。草稿与发送恢复：`project-agent/conversation/BotComposer.tsx`、`state/useBotConversation.ts`、`BotConversation.tsx`、TUI ProjectApp/client；复用输入队列/回执 | E00；状态编排 B；新增持久边界 A 先行 | 每机器人草稿隔离；失败后文本/引用/附件可继续；切换/重开不无声丢失未确认输入；未知送达仍按原目标/同 inputId 重试，消费真实 receipt；不因手工重试重新分配身份 |
| E03 / P0 | **实现已审阅，候选待发布验证**。共享输入事件与 IME 处理：BotComposer、经典 Composer、TUI 已有提交 seam | E02 的发送责任；C/B | Enter 确认候选不发送，补全/Escape 只消费当前层；正常快速键入与 Shift+Enter 可用；不重写 Provider |
| E04 / P0 | **实现已审阅，候选待发布验证**。决策与结果一致性：CardView/ApprovalReceipt、TaskVerification、Attention/Lifecycle 消费者、BotAccessControl | E01；C/B；缺协议事实升级 A | 同一决定/任务的列表、卡片、详情一致；过期/拒绝/取消/未知独立表达；签收与 Git 交回分别显示 |
| E05 / P1 | **实现已审阅，候选待发布验证**。滚动与导航控制：BotConversation、conversation scroll hook、`chat/state/threadScrollPolicy.ts` 与调度器 | E02；C/B | 上滚/引用定位不被新内容抢回；图像晚到与虚拟测量不改阅读意图；明确返回最新才恢复跟随 |
| E06 / P1 | **实现已审阅，候选待发布验证**。焦点、菜单、抽屉、对话框、分段与分割条：共享 overlay/focus scope 和现有选择器 | E04/E05；C | 最上层 Escape、进出焦点、Tab、隐藏内容、拖动取消完整；正常背景更新不夺焦点 |
| E07 / P1 | **本批消费者实现已审阅，候选待发布验证**。token/共享组件收敛：tokens、SettingsGroup、设置行、模型面板、档案与消息操作 | E01/E06；C | 同一角色同一尺寸/状态；深浅/字号/长值/窄容器可用；保留既有已批准材质，不重画全部界面 |
| E08 / P1 | **当前路径实现已审阅，候选待发布验证**。新建、模型与配置闭环：NewBotSheet、ModelSelectionPanel、BotModelControls、设置/机器人档案 | E01/E07；C/B | 名称与绑定明确，模型实际值/来源可读；保存失败保留编辑；当轮快照与下轮修改分开；复用 PR197/200，剩余消费者继续按矩阵；主机幂等/持久化若需新契约另立 A/B 卡 |
| E09 / P1 | **当前路径实现已审阅，候选待发布验证**。附件、引用、产物与 Evidence/预览：BotAttachments、QuoteChip、TaskVerification、Workbench 现有 views | E02/E04/E06；C/B，准入变化 A | 读入/未支持/失效明确；产物和证据可分别到达；预览键盘和关闭可用；无 iframe/renderer 执行旁路 |
| E10 / P1 | **当前路径实现已审阅，候选待发布验证**。新增记忆演进按 [ADR 140 记忆体验规范](../../knowledge/specifications/adr-140-memory-experience-and-interaction.md)的 v3 Phase 1–3 / UX-01–UX-10 验收，覆盖设置四视图、回复内引用／纠正／撤销、跨会话 L4 确认、Worker 实发及批次回滚。G11–G13 随代码候选验收。记忆/目标/Automation 的可控性：MemoryTab、ObjectivesTab、既有主动性/通知入口。对比度修复 `2fdaf1b1` 已实现，复采见[交互结果实施台账](../../playbook/v0.1.0/interactive-results.md) | E04/E07；C/B | 看懂来源、作用范围、触发、静音与撤回；普通进展不打扰；不扩大触发器和记忆权限 |
| E11 / P1 | **当前路径实现已审阅，候选待发布验证**。Desktop/TUI/CLI/远程/经典入口语义对照；复用 PR198 精确 head、共享 Runtime/输入恢复 | E01–E04；C/B | 切换先保存再关闭/卸载，失败留原输入；卡片显式焦点与同一事实/回执；远程每 bot 会话草稿/原 inputId、过期响应隔离并提示回电脑批准；真实终端/跨窗口/读屏仍 E13，不照搬桌面像素 |
| E12 / P1 | **当前路径实现已审阅，候选待发布验证**。冷启动按真实就绪、失败重读；Desktop 四页追读暂停续读、TUI 索引公共页、远程一页/显式缺口；沿 ADR104/105 | E01/E02；B，边界变化 A | G10 实现；不递归扫描全部历史决定刷新、不伪造连续历史；未知执行恢复不自动重放，备份/检查点/身份保持既有契约，无全库重写；大数据/冷启耗时与真实恢复候选 E13 取证 |
| E13 / 发布门槛 | 规范条款 → 既有 acceptance guide / qa packet 的覆盖表；真实模型/安装包/辅助技术缺口 | E01–E12、E15–E17 中当期纳入项；C/B | 合并全部 PR 后验证最终候选；新旧证据分别绑定；每张必需图实际审查；完整读屏/安装/日用缺口明确 |
| E14 / P2 | 边缘羽化、共享元素、精细按压/手势、品牌增强 | E05–E07 稳定后；C | 用户理解/效率有具体收益，减少动效可用；不作为 0.1.0 默认必交范围 |
| E15 / P1 | **本批消费者实现已审阅，候选待发布验证**。UI 体系 U01–U16：规范 §9、token/原语/组合/容器/领域/宿主映射；按 C 行迁移真实消费者 | E06/E07/E08，按当前路径与 E04/E09/E10/E11 同卡落实；C，事实缺失升级 A/B | 12 类适用状态有责任；修 G05/G07/G08/G09 的控件/状态表达，不引组件库/主题分叉；共享层修改不能直接把全部页面标达标 |
| E16 / P1 | **G11/G12 当前实现已审阅，候选待发布验证**。动效 M01–M18：motion.css/tokens、presence、WAAPI、canvas/头像/FLIP 与各消费者 | E04/E05/E06；C；显示批次 B；G11/G12 优先，增强仍归 E14 | 减少动效同时短路 CSS 和 JS；取消/卸载/缺 API/finished 拒绝有幂等静态终态；不以动画写许可/成功/签收 |
| E17 / P1 | **本批消费者实现已审阅，候选待发布验证**。过渡 T01–T10：导航/浮层/标签/折叠/输入/交还/列表/预览/主题升级；复用既有 seam | E02/E04/E05/E06，当前路径与 E08–E12 同卡落实；C/B，持久边界 A | 来源/目标 ID、draft/pending、focus、scroll 与恢复责任连续；修 G04/G06/G10/G12，快速反向/失败可收尾；已就绪内容不为品牌强制等待 |

E05–E12、E15–E17 按触及范围穿插到功能修复，不要求先做一个巨型组件平台。每张实际执行卡仍按手册写明确的允许文件、禁止范围、依赖和实现退出条件，热点文件同一时刻只由一个任务负责。

## 8. 交付节奏

| 批次 | 当期范围 | 退出条件 | 不混入 |
|---|---|---|---|
| R0 事实与集成准备 | E00/E01；规范/矩阵分支和现有 PR 范围归位 | 有唯一集成基线、待审依赖、分支状态与未运行项 | 自动合并、发布、安装、重启 |
| R1 委托不丢失、决定不失真 | E02/E03/E04；涉及草稿存储时先 ADR | 关键输入和决策路径完成实现审阅；发布覆盖计划明确 | 全局换皮、远程权限扩张 |
| R2 用户控制与共享部件 | E05–E09 与 E15–E17 的当前路径，复用已有 Frost/PR 面板 | 同一组件有完整状态与焦点/恢复契约，P/C/U/M/T 映射及来源/目标连续，触及路径收敛 | 一次迁移全部存量页、逐 token 特效 |
| R3 日用一致性 | E10–E12；优先实际问题和发布范围内缺口 | 主动工作、多入口、重启/大数据行为可理解且共享真值 | 手机新能力、市场、团队网络 |
| R4 最终候选与 GA 收口 | E13；修复后产生新候选按完整门禁重验 | 本轮纳入项完成合流、最终组合全门禁、产品审查、日用与用户 GA 决策 | 用旧候选检查代替新组合、以本计划宣布 Ready |
| 后续 0.1.x | 非阻塞外观迁移、E14、结果时间线/Skill 候选等 | 每项重新立卡并保留界限 | 为赶 0.1.0 临时吞入所有愿望 |

不承诺日期或预订下一个 RC 编号；按依赖和结果推进。R2/R3 的非阻塞增量可转 0.1.x；R1 中经证据确认的数据丢失、错误批准、假成功属于当前闭环修复优先项。

## 9. 发布与验收策略

- 日常只做实现和内容/diff 审阅，不自动跑 unit/integration、build/type/architecture/IPC 或截图/交互回归；测试可按契约要求编写，运行留待发布。用户针对当次明确要求时才提前执行。
- 按[发版流程](../../playbook/release-process.md)核对本轮纳入项和顺延项。以纳入项已审查、已合流的源码冻结唯一候选。纳入项遇到合流或必过检查阻塞时暂停本轮。
- E13 把两张矩阵编号映射到 acceptance guide、现有 packet 字段或明确的新人工交互步骤；没有覆盖的标待覆盖/限制，不能从旧图数推导通过。
- 最终组合候选执行全 build/test/type/architecture/IPC 与完整产品回归；Capture 在仓库外隔离目录，AI 逐张审图写 review，再 Verify。说明实现者自审还是独立审阅。
- 发布包、真实模型、源构建受控流程、辅助技术和七天日用分别记录。GA 依然需要既有完整流程、无 P0/P1、用户日用与明确决策；本计划不降低门槛，也不强制远景功能阻塞 GA。
- 不安装/重启个人实例；升级或回退仅在用户授权与兼容备份策略下执行。RC25/26 以后不能沿旧故事承诺任意降级继续写同一份新数据。

## 10. 效果指标与非目标

| 指标 | 希望看到的变化 | 取证方式 |
|---|---|---|
| 输入安全 | 未确认输入有恢复路径；一次输入只被处理一次 | 持久回执/输入身份与发布交互场景，不只看按钮 |
| 判断成本 | 第一层能知道下一步是谁、为什么、点什么 | 决策卡/结果卡的实际流程审阅 |
| 注意力 | 后台变化不抢焦点/阅读；只在有意义变化时打扰 | 视口、焦点和送达事实，按发布场景验证 |
| 恢复能力 | 失败、重启和重连后无未知副作用重放 | 同一任务/attempt 的回执和恢复记录 |
| 一致性 | 同一事实在列表/对话/详情/入口含义相同 | 统一投影与消费者映射 |
| 维护成本 | 同类控件和动画复用共享接口 | diff 中的重复与例外清单 |

矩阵已登记且本轮 E02–E04 已做实现审阅；未做全产品实机审计，因此没有计算现有产品的“规范符合率”，也不把上述目标编成未经测量的百分比。首轮发布覆盖基线建立后再记录改善。

明确后置：团队/代理群聊、市场、无限 Canvas、额外默认云同步、远程批准/附件、L3 系统 UI、全新存储拓扑。它们必须另走既有路线图与 ADR；不能借“全面改造”获得实施授权。

## 11. 文档收敛与维护

- `peer-product-roadmap.md`：当前事实、近中远景与优先级。
- `peer-transformation-charter.md`：当前项目代理壳、F 的真实阶段及后续体验收敛；A–E 保留历史。
- 本文：工作包、依赖、旅程覆盖、实现与发布退出条件。
- `peer-delivery-status.md`：发布/集成/静态观察/待验证分别记录。
- `v0.1.0-release-plan.md`：当前发布范围与 GA 规则，历史版本故事加时效说明。
- `project-agent-landing-plan.md`：历史拆分保留，旧版本排期不重新执行。

每次后续代码提交只更新自己触及的工作包及对应交付记录，写清来源 SHA、事实等级和未验证项。不要继续把新结论只追加到页尾、让首页保持过时状态。未由证据确认的缺口标为待核对；本轮之外的 dirty 文件保持原样。

## 12. 矩阵任务如何关闭

- 已登记：本轮完成页面/组件清单、状态模板、源码差异、U/M/T 体系和任务映射；提交文档只关闭这一层。
- 实现已审阅：实际卡按允许文件落地，列影响的 P/C/U/M/T 与 G 编号，完成内容/diff 审阅，未运行项如实记录；不要求日常测试。
- 候选验证通过：E13 在合并全部 PR 的最终候选/包取证，覆盖适用状态、反向/取消/失败/恢复/减少动效及宿主限制。缺少证据的行继续待核，不从共享组件修改批量填 Pass。

当前实现进度：R1 的 G01–G03、E04，R2 的 E05/E06（G05–G07）、E07/E08（G04）、E09/G08 与 R3 的 E10/G09 当前路径已审阅，均待 E13。E11/E12 当前路径与 G10、E15–E17 本批消费者与 G11/G12 也已完成实现审阅。后续先按 E13 对最终候选取证并修复实际阻塞，再按逐行 V 收敛未触及消费者；保留跨列重挂载焦点、真实 IME/辅助技术、原生窗口、主题与宿主恢复的验证责任 → 非阻塞外观收敛 → E14 可选增强。经证据确认影响关键链路的故障按既有发布阻塞处理；没有把所有矩阵待核项升级成 GA 必交功能。

Item #440 合回卡片按 [ADR 159](../../knowledge/decisions/159-matter-first-collaboration-bus-and-file-backed-handoff.md#item-440-handoff-target) 验收。切换目标和收尾只响应显式操作，菜单退出恢复焦点，保留会话阅读位置。发布验收另记。
