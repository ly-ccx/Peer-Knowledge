# Peer 全产品交互状态覆盖矩阵

## 2026-12-13 · Item #452 另行合入结清回执

P06/P10。另行合入以宿主的成功回执为准。活跃卡片退出后，用户可查看任务或关闭当前回执，后续消息和切换 Bot 清除回执。重开对话不恢复待办。保留工作树与清理工作树两种结果均可在任务详情追溯。[ADR 159](../../knowledge/decisions/159-matter-first-collaboration-bus-and-file-backed-handoff.md#item-440-handoff-target)

## 2026-12-12 · Item #406 结构化拍板与无主事项提示

P06/P10。用户从聊天或任务书回答同一组问题。两处共享草稿与提交锁，单题可点选即答，多题填完后整组提交。自由回复须显式绑定问题，取消后普通消息沿用原路径。本机主人提交时由宿主核对问题与事项版本，冲突保留输入并提供刷新。已答、已替换和已取消的问题只读。审批、旧问询和候选交付继续各自处置。任务书展示活动等待；无主巡检一次唤醒后仍无人接手时，提示“仍在进行，暂无执行者”。 已有源码与隔离双主题交互验证，发布验收另记。[ADR 160](../../knowledge/decisions/160-autonomous-orchestration-waits-cli-worktree-workbench-and-decision-gates.md)

## 2026-12-10 · Item #327：对话原地无缝切引擎、后台静默续接与旧锁定态解封

P06/P28、C137/C161。单条对话线程不再于首条消息后强锁死执行引擎；彻底废除锁标（`本对话已绑定`）、弹窗内的「交接上下文到其他引擎…」「使用其他引擎新开空白对话…」两行动作、底部切换确认卡、手写 8 KB 交接预览弹窗以及拆出只读新线程机制。用户在对话底栏引擎/模型弹窗点击任意就绪引擎当场原地生效，下一条消息直接在当前对话由新引擎响应；Bot 头像右上角品牌角标跟随活跃引擎动态刷新（`Peer Core` 保持纯净原版猫）。设置中心与 Bot 抽屉仍配置「新对话默认引擎」。后端对同引擎同实例指纹继续原生 `resume`，对跨引擎切换或指纹变更（含 `A → B → A` 切回）自动开启干净新原生会话并在有历史且目标为外部引擎时于切换首轮静默拼入 `≤ 8 KB` 脱敏可读摘要（零密钥/旧 Grant/隐藏推理/大体积原始工具日志；`Peer Core` 原生直读无需注入）。历史 `handed_off` / `legacy_mixed_readonly` / `lockedRuntime` 对话平滑解封可继续选引擎发消息。单次后台子 Worker Run/Attempt 仍冻结引擎。架构已定案，代码实现、存量解封与发布验收另记。 [ADR 154](../../knowledge/decisions/154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md#item-327-seamless-runtime-switch-2026-12-10) · [ADR 150](../../knowledge/decisions/150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md#item-327-seamless-runtime-switch-2026-12-10) · [ADR 155](../../knowledge/decisions/155-native-mobile-apps-shared-rust-client-core-and-zero-trust-multi-host-remote.md#item-327-seamless-runtime-switch-2026-12-10)

## 2026-12-08 · ADR 159：交付卡、报告与 diff

P06/P10。架构已接受，代码与像素验收未完成。右侧工作现场的任务书详情展示三段：主 Bot 短结论、可打开的 `report.md`、默认折叠的 Git 清单。`report.md` 的 Markdown 走 ADR 158 Layer 0，可执行 HTML 只走 `allow-scripts` 沙箱。`+add -del` 只来自宿主 `diff.json`。`truncated` 与 `unavailable` 必须可见。验收和同帖追改是原生按钮。不恢复输入框任务条。列表与详情继续共用 Item #230 的 `MatterDisplayState`，并增加 ADR 159 派生的 `lifecycleState` 与 `waitingOn`。 [ADR 159](../../knowledge/decisions/159-matter-first-collaboration-bus-and-file-backed-handoff.md)

## 2026-12-07 · ADR 158：会话区四层渲染与内联画布

P06。主会话按四层绘制，状态为 ADR 158 Accepted · Phase 1/2 实施中。Layer 0 是增量富文本，含表格水平滚动与复制、Worker 高亮、懒加载 KaTeX 与净化后的静态 Mermaid / SVG。Layer 1 的审批、提问、停止、任务书内联行和已校验的声明式卡由 Desktop、iOS、Android 原生控件绘制，键盘焦点和读屏名称落在原生控件上。Layer 2 只接受 `::peer-canvas{file title height}` 或已闭合且符合有效文档启发式的 `html` / `svg` 围栏。顶栏是 Frost v2 无硬框分段，选项为 `预览` / `源码` / `全宽`，激活项为纯色块，不新造颜色，不加硬描边外框。`全宽` 打开右侧同一画布文件。未闭合围栏保持源码或骨架。Layer 3 的 `ui://` 反向动作仍走宿主授权。Phase 2 的可见表面要先有主人签收的 1:1 交互稿。本条不表示代码或像素验收已经完成。 [ADR 158](../../knowledge/decisions/158-conversation-rendering-2-0-inline-sandbox-html-and-100x-streaming.md)

## Item #387 · 候选验收与交还

P06/P10、C216–C218。候选轻卡出现在派单对话。右侧依据 Core 区分主 Bot 正在审阅、待用户确认与已交付。确认在途时同一控件只发送一次，接收失败保留同一操作身份供重试。完成与交付回执仍以 Core 的证据门禁为准。验证范围为隔离桌面与原生宿主，发布验收另记。 [ADR 159](../../knowledge/decisions/159-matter-first-collaboration-bus-and-file-backed-handoff.md#item-387-candidate-review-closure)

## 2026-12-11 · Item #374：任务书失败的主对话回执与诊断

P06/P10、C216–C218。宿主持久回执在原派发主对话展示一次，包含任务书编号、标题、阶段和安全原因。用户显式点击才打开工作现场，右侧以同一 Run 事实区分启动失败、执行失败、验收失败和效果未知。旧数据缺诊断字段时按已知阶段降级。完整诊断和继续协作保留在任务书线程。发布验收另记。 [ADR 159 D5](../../knowledge/decisions/159-matter-first-collaboration-bus-and-file-backed-handoff.md#d5)

## 2026-12-07 · Item #230：诚实任务书状态与右侧同源浮卡

P06/P10、C216–C218。右侧「工作现场 → 任务书」列表与任务书详情使用同一次 `MatterDisplayState`，不再把非 running 的活跃任务书折成「等待中」。未决决定或审批为「待你拍板」，运行中 Run 为「推进中」，Run 已 `result_ready` 待签收为「待验收」，最新 Run 失败或受阻为「执行受阻」，仅真实外部阻塞的 `waiting` 为「等待中」，`pending` 且零 Run 为「未启动」。`create_matter` 对同项目同目标的未关闭任务书去重。主 Bot 只在 `status == Pending`、`runs.is_empty()`、无未决用户决定、无外部副作用或资源 Claim 同时成立时，附 `reason` 取消自己误建的空重复草稿；已启动 Run 或含外部状态的任务书仍只由用户取消。总览与详情共享同一纯白/黑曜石浮卡，顶栏去硬框，底栏与主 Composer 同源。Item #230（`e3528`）已由项目主人于 2026-12-07 批准设计稿并启动施工，代码与发布验收另记。 [ADR 141](../../knowledge/decisions/141-bot-matter-brief-work-panel-and-thread-architecture.md#item-230-honest-states-2026-12-07) · [ADR 147](../../knowledge/decisions/147-unified-matter-dossier-default-intake-and-verified-closure.md#item-230-honest-states-2026-12-07) · [ADR 148](../../knowledge/decisions/148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md#item-230-unified-panel-2026-12-07)

## 2026-12-07 · Item #228 方案 B：工作现场减法与连续过程时间轴

P06/P10/P13、C216–C218。主对话顶栏不再挂横向任务书条，输入框上方不再渲染 `1 个任务 / 历史任务 N` 汇总条。任务书、产出与文档、自动化与守望、统一历史只在右侧「工作现场」出现一份。收起时不回弹横条；仅在顶栏「工作现场」图标右上角显示极简中性数字徽标，展开或活跃数为 0 时隐藏，不用蓝或红报警色。点图标、对话内联任务行或左侧栏子任务行展开右侧并聚焦对应任务书。同一可见回复的多段执行（公平调度切片自动续跑或重试续接）并入一条连续时间轴，段间用无边框分隔行标明换段原因；底部「这次回复的其他过程 (N) → 查看过程 1」退役。过程全量开关为「全部事件」/「All events」，去掉无定义缩写 `DSH`。Item #228 方案 B 已由项目主人于 2026-12-07 批准设计稿并启动施工，代码与发布验收另记。 [ADR 87](../../knowledge/decisions/87-user-turn-live-process-presentation.md#item-228-continuous-trace-2026-12-07) · [ADR 134](../../knowledge/decisions/134-sidebar-tasks-fullwidth-workspace-and-composer-touchbar.md#item-228-plan-b-2026-12-07) · [ADR 135](../../knowledge/decisions/135-editorial-cat-avatars-inline-worker-stream-and-pluggable-cli-executors.md#item-228-plan-b-2026-12-07) · [ADR 147](../../knowledge/decisions/147-unified-matter-dossier-default-intake-and-verified-closure.md#item-228-plan-b-2026-12-07) · [ADR 148](../../knowledge/decisions/148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md#item-228-plan-b-2026-12-07)

## RC.54 执行引擎管理（Item #192 Phase 4）

P28、P06、C137、C161。设置的执行引擎页从 Core 的 Manifest、实例目录与池快照投影。详情分总览、权限和诊断。添加、克隆、编辑、默认及删除等操作等待 CAS 结果。冲突显式重载，删除默认后的 Peer 回落显示 Core 回执。对话选择写入本轮草稿，项目 Bot 可保存具体实例或继承全局默认。全局 Peer 的本机原生作用域沿现有准入规则。实例切换清空旧引擎模型选择，已经入队的输入保留原身份。最终列车仍按 E13 验收。 [ADR 154](../../knowledge/decisions/154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md)

## RC.54 主回复准入和切片恢复（2026-12-06，Item #213 A）

P06/P58、C137/C155/C202。用户发出消息后，以原 inputId 保留接收事实。Core 区分模型配置锁、账户数据库争用、账户版本变化和一般账户读取失败。短争用由宿主有界重试，持续阻塞保留一条暂挂回执，按原消息恢复。同一工作的已结算切片与活跃切片按 turnId 衔接，保留累计步骤、异常、耗时与原过程。停止卡依据同工作后续尝试或新用户回合更新动作，重试回到原输入。[ADR 87](../../knowledge/decisions/87-user-turn-live-process-presentation.md) · [ADR 95](../../knowledge/decisions/95-progress-driven-execution-policy.md) · [ADR 152](../../knowledge/decisions/152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md)

## 2026-12-06 · RC.54 设置中心（Item #212）

P33 / C002，E08。设置按个人、AI、安全与连接、应用四组导航。既有设置、Vault、记忆、引擎探针、诊断及会话宿主提供真实状态和回执。核对长授权查找及撤销、全局规则非空承接与清空、Git 未保存拦截、历史继续及原生诊断保存、取消和失败。

## 2026-12-06 · Item #187 桌面经典壳层退役

旧设置的壳层偏好在 Desktop 启动时被忽略。Bot 壳、全局搜索、历史与设置仍沿现有宿主数据与动作入口。复核启动、设置往返与焦点恢复。 [ADR 85](../../knowledge/decisions/85-project-agent-hosts-inputs-and-surfaces.md#2026-12-06-退役桌面经典壳层)

## RC52 Desktop 壳层精修（2026-12-05，Item #183）

P32 与 Bot 壳顶部工具带。记录收起/展开和资源接管、导航可用性、录制/取消、冲突拒绝、单项与全量恢复默认、发送偏好、失焦和 IME 优先级。Electron 主进程的已提交快捷键快照驱动菜单和界面。MCP 已有动作及真实验证状态经清晰的菜单与圆点文本呈现。 [ADR 134](../../knowledge/decisions/134-sidebar-tasks-fullwidth-workspace-and-composer-touchbar.md#2026-12-05--rc52-桌面窗口轨与快捷键item-183)

## ADR 151 跨 Bot 协调与宿主机租约（2026-12-04，待实施验收）

P06/P07/P10/P17/P56–P59。B3 消费 Core 租约、排队、放行、静音、强释及审计回执。复用全局 Peer、状态栏及设置入口，保留焦点和读位。验证断线重连、租约超时、处置失败及派单独立授权。 [ADR 151](../../knowledge/decisions/151-inter-bot-mail-targeted-broadcast-and-host-resource-lease.md)

## ADR 150 多 Runtime 与统一用量（2026-12-03，rc.52 R1 待实施验收）

P04/P06/P07/P17/P33/P34/P36。引擎探测、原子绑定和用量刷新以 Core 回执呈现；Bot 名册与冻结 Run 身份分开取值。候选验证旧档、换号、拒绝、限流与双主题 14px 外部微标。 [ADR 150](../../knowledge/decisions/150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md)

### RC.54 额度与用量（2026-12-06，Item #213 B 线）

P36、E15。打开侧栏「额度与用量」应立即看到同代次的上次读数；冷读区分未知与确认无活动。Core 提供 L1/L2 统计、各渠道 L3/L4 观测、刷新状态、安全失败原因和账号代次。渠道按配置顺序独立出现，计划窗口、现金余额和预算保留各自口径；换号或改凭据废弃迟到结果。支持整体强刷、展开失败原因及单渠道重试。关闭沿共享 Overlay 归焦。 候选验证见代码 PR，最终列车验收另记。

## ADR 149 Browser Use 2.0（2026-12-03，rc.51 待实施验收）

P52 / E09。Tier 2 分列实际目标、可见性、截图与实时页；Tier 3 核验停稳、人工控制、交还、强制重观测及撤权。拾取只入原 Bot 草稿。Paper/Obsidian 真实 guest、DOM 和 PTY 回执随候选登记。 [ADR 149](../../knowledge/decisions/149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md)

## ADR 148 持久化同事工作台（2026-12-03，待实施与验收）

确认空闲零占位；四锚点、团队与群、探视卡、三层工作台、原位三决策及 Pages/Routines/Vault 共用 Core 状态。核对群来源与 Vault 回链、旧记录、失权、持久回执、无损新对话。覆盖 P02–P04/P06/P07/P10/P12/P16/P17/P24/P56–P59，完成双主题与 Native PTY 后登记候选。 [ADR 148](../../knowledge/decisions/148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md) · [Desktop / Native TUI 2.0 设计](./peer-persistent-workspace-2-0-design.md)

### RC.51 Desktop 导航收敛（2026-12-04）

P02/P06/P10/P16/P17/P56–P59：侧栏只保留名册和原底栏。工作现场打开有作用域的文档与自动化目录；规则、授权与 Profile 仍读写 Core 原事实，在全局及 Bot 设置操作。核对双主题、项目／全局范围、撤销回执、浏览器几何与后续操作。 候选验证另行登记。 [ADR 148 修订](../../knowledge/decisions/148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md#2026-12-04--rc51-desktop-导航收敛)

## ADR 147 统一任务手册（2026-12-03，待实施与验收）

P06/P07/P10/P12/P24/P59、C137/C142/C146/C155/C169/C216–C218。各入口按 Core 真实归属回手册，Run 用 epoch 下钻。统一活动保留问答与回灌；两处输入面向主 Bot，静默备注显式区分；结项和原消息回链映射真实版本。旧 Matter 展示见下文历史登记。 [ADR 147](../../knowledge/decisions/147-unified-matter-dossier-default-intake-and-verified-closure.md) · [Desktop / Native TUI 2.0 设计](./peer-matter-dossier-2-0-design.md)

## ADR 146 内置全局 Bot（2026-12-03，待实现与验收）

P02–P04/P06/P07/P16/P17/P33–P34/P56–P59，C026/C126–C127/C142/C166。空库内联模型连接、已有用户的原选中恢复、显隐与置顶三态、全局记忆页、审批与显式打开项目须有相应的宿主快照或决定回执。Desktop 与 Native TUI 共用偏好根。 [ADR 146](../../knowledge/decisions/146-builtin-global-peer-bot-and-cross-project-concierge.md) · [Desktop 与 Native TUI 设计](./peer-global-bot-design.md)

## ADR 144 受管写任务的 Git 绑定与阻塞（2026-12-02，待实现与验收）

P06/P10、C216–C218。Desktop 任务详情与 Matter Run、Native TUI 读取同一 Core 投影，呈现已核实目标与基线、请求和实际隔离、dirty 提示及准备失败原因。在仍可由 Bot 处理时显示 Bot 责任，只有真实待决定才走原 `needs-you` 或授权入口。重试须等原任务的新回执。 [ADR 144](../../knowledge/decisions/144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md)

2026-12-07 Item #229（`e3513`）已批准设计稿并启动施工，代码与发布验收另记。P06 主对话输入框底栏的 Git 入口为两段式「工作树与基线」弹窗。第一段展示当前 Bot 正在运行的托管隔离 Worktree，含仓库、分支、基线与改动数，点击定位右侧工作现场；没有活跃工作树时只给一句诚实说明。第二段每个绑定仓库一行，选择远端主线或列车基线，持久化为后续自动开托管 Worktree 的默认 `baseRef`，且不改动主工作区当前分支。底栏触发器在有活跃工作树时显示「{N} 个工作树」，空闲单仓显示基线简称，空闲多仓显示「{N} 个仓库」。弹窗不再罗列本地废弃分支，不再提供手工新分支名后的新建并切换，不再对主目录执行 `git checkout`，也不展示主目录 `↑/↓` 脏状态。只读 Git 查询仍是 `local.git.query`。 [ADR 106](../../knowledge/decisions/106-readonly-git-and-delegation-capability-admission.md)

## 已签收输入与消费受阻（2026-12-02，待实现与验收）

P06/P58、C137/C155/C202。Desktop 和 TUI 主对话从 Core 恢复已签收未落盘输入，按工作区、线程与 inputId 交接到规范气泡。恢复、租约或技术受阻时展示原因与当前可用动作。验证重开、切换、迟到刷新和双写失败。[项目输入恢复](../../knowledge/architecture/project-input-recovery.md)

## 快速会话退役（2026-12-01，决议已接受）

P26、C032–C035、G02 标为退役，保留原编号供历史回执引用。P32 的快捷键清单移除 Quick Chat 动作。候选验证覆盖带历史设置的升级与无旧全局热键注册。[ADR 85 修订](../../knowledge/decisions/85-project-agent-hosts-inputs-and-surfaces.md#2026-12-01-退役快速会话)

## 子任务工作台 WorkingPlan 披露（2026-12-01）

P06、C216–C218。追问框上方的紧凑胶囊使用当前子任务的宿主 WorkingPlan 只读投影。悬停临时预览，显式激活固定后可滚动查看步骤；表面原地向上展开，顶部关闭按钮替代胶囊的交互。键盘激活后焦点进入关闭按钮，关闭或 Escape 回到胶囊，点击外部把焦点交给实际目标。编辑区位置、草稿和停止入口沿原工作台归属。候选 `e4832d0ba` 已通过隔离 Electron 专项。[Peer-Agent PR #412](https://github.com/ly-ccx/Peer-Agent/pull/412)

## ADR 142 渠道月度预算与校准（2026-11-30，规范已接受）

P33/P36、C002/C026。渠道条与用量卡独立显示本地预算、来源、范围和覆盖，即使厂商探针失败。同步、手动校准、官方入口与清除登录态由用户触发，预览确认后才写入，失败保留非敏感输入。待实现及候选验收。[ADR 142](../../knowledge/decisions/142-channel-local-monthly-spend-budget-and-isolated-sync.md)

## ADR 141 任务书与工作现场（2026-11-30，规范已接受）

P06/P10、C216–C218。Phase 1 沿用 PR #390 紧凑壳，按可信会话身份与替代关系折叠历史。Phase 2A/2B 已合入 `fdeb9e6a097c91716f476eff71c0f4dec3c2ec63`，从 Rust 事务 Store 经 `project.matter.*` 投影任务书，宿主持有原执行与 Evidence。2026-12-07 Item #230 的列表与详情状态、同目标去重和空重复草稿边界以文首登记为准。[Peer-Agent PR #411](https://github.com/ly-ccx/Peer-Agent/pull/411) · [ADR 141](../../knowledge/decisions/141-bot-matter-brief-work-panel-and-thread-architecture.md) · [交互设计](./peer-matter-brief-and-work-panel-design.md)

| 入口 | 事实与交互 | 恢复 |
|---|---|---|
| 工作现场 | Matter 五态由 Store 提供，仅实际推进时显示进行中，等待行显示已登记的唤醒源。`needs-you` 置顶原行。按窗口与主区实测宽度在 `344px` 停靠栏与覆盖抽屉之间切换。宽屏平贴、仅 `1px` 左边线，辅助区贴底 `0px`，使用单层平面。窄屏实测 `380 × 760px`、右距 `0px`。对话 flex 子项以 `min-width: 0` 防根级横向溢出。 | 抽屉可关闭并还焦到触发点。Core 通知静默重读，保留可见锚、展开态和焦点。局部失败保可读快照，切 Bot 或撤权时移除旧投影。 |
| 三段式任务书与 Run | 约定与产物、执行与依据、协作与决定。共用一个 `44px` 顶栏面包屑 `Bot > #N 标题 > 角色`。角色行猫标和文字同排居中，Git 血统独占一行铺满，基准分支/SHA 指向工作树分支，长引用可重排。Run ID 默认显示前 `8` 字符，`11px` 辅助色等宽，全长可见于 tooltip。专属输入框 `resize: none`。 | 返回恢复原事项、Run 焦点与读位，缺源注明原因。停止走原宿主回执。 |
| Needs You 与事项输入 | 快捷选项或自由答复经真实 IPC 持久结算，时间线追加 `decision_answered`，重读后即时清除已结算的「需你处理」徽章与对应顶栏提示点。独立线程按当前目标落盘和收回复。 | 失效或失败保草稿及引用，按同一操作键重试。未决审批仍走原入口。 |
| 未认领旧会话 | 包含失败会话的独立只读分组，与「已交付」分开。可认领卡片右下角显示 `24px` 描边 Frost v2「认领为任务书」。 | 显式认领成功后由 Core 分配 `#N`，原行移出旧分组，打开该任务书。 |
| 选区与对话恢复 | 选区临时离开可视区时保留身份，浮层隐藏且操作禁用。重新可见时依当前文字矩形重定位。 | 清空、跨正文、失焦和原操作各自收尾。恢复实测由用户点击「重试」重新读取，后台读取成功后恢复入口收敛，显示原对话。 |

验证绑定 `efa84a5ef8f39a9ed42cb48583fc04e3782cac34` 的隔离 Electron 专项。实测覆盖深浅宽窄、详情与 Run 往返、决策结算、旧会话认领及真实 Core 通知刷新。最终组合发布验收见 E13。[PR L2](https://github.com/ly-ccx/Peer-Agent/actions/runs/46608144338)

## ADR 140 项目手册与记忆治理（2026-12-04，规范已接受）

[ADR 140 记忆体验规范](../../knowledge/specifications/adr-140-memory-experience-and-interaction.md)登记 P07/P08/P11–P13/P16/P27/P62 与 C082/C152/C166。ReplyContext 消费真实使用与变更回执，原生任务现场消费已发送快照回执，机器人设置的记忆 Tab 设「全部活跃」「待你确认」「主题手册」「健康与归档」。原回复展开具体来源及版本，可本轮忽略、报错纠正或撤销刚记住的条目。⌘K 按对象 ID 定位，失败保源锚。内置和外部编辑器共享受管 Markdown，坏 YAML 保留原稿及修复提示。单项目与多项目均可凭独立跨会话观察进入 L4 待审，本机明确确认后才生效。Phase 1–3 的 UX-01–UX-10 为候选验收要求，新增交互尚未实现或运行验收。

## 联网只读任务的核验结论表达（2026-11-25，候选，[ADR 137](../../knowledge/decisions/137-web-research-verifier-floor-and-preparation-recovery.md)）

用户目标：拿到只读联网调研的结果时，分清哪些经过核验、哪些没有，并且不被核验员读不到的证据卡住签收。

- **事实来源**：`independentVerifier=not_required`、检查项 `independent_verifier` 的 `reason=not_required` 与 `model_review` 的 `reason=not_reviewed` 全部来自宿主核验结论（`compute_verification_verdict`）。界面只表达，不产生核验事实。
- **任务现场顶部状态条**（`TaskWorkspaceView` 的核验按钮，文案与色调由 `verdictStrip` 决定）：该状态显示「无需核验」且不带「通过」色调，不显示「核验通过」；点击仍打开裁决抽屉。既有「核验通过」「核验未通过」「核验中」三种标题与色调不变。
- **核验裁决抽屉**（`TaskVerification`）：独立复核行显示「无需独立核验」，质量标准行显示「未经独立核验」；「结论：已验证」仅指证据闸门。未做独立核验这一事实在这里直接可读。
- **控件与恢复**：显式「重新核验」沿用既有入口与 3 次上限；只有无裁决失败记录的既有会话保留失败标题与历史，用户可手动签收。无新增动效、焦点、键盘或滚动行为，无新增 CSS。
- **状态覆盖**：default、窄窗既有布局复用；loading / empty / error / stale 沿用任务现场既有分支；disabled 不适用（无可禁用控件）。
- **验证**：`verdictStrip.test.ts` 与 `TaskVerification.labels.test.ts` 覆盖中英文案、色调及既有通过、未通过、尚未核验分支；裁决抽屉用例先红后绿。实现者自审（`independent=false`）；未做产品截图回归、读屏与安装版验收。

## 原生 Ratatui Bot 壳、Classic 对话与 ModelPicker（2026-11-19，P6 候选 `3b486756`）

沿 ADR 108/122/129–131 在纯视图 `peer-tui` 与原生宿主 `peer-cli/src/terminal/` 实现日常交互 TUI：
- **Bot 模式（默认）**：未绑定项目目录进入引导绑定页，显式确认后创建绑定；已绑定目录进入列表页（标题 `Peer`，`▸` 选中与独立预览行）或对话页（`Peer · <Name>`），支持 `/tasks`、`/task N`、`/memory`、`/objectives`、`/cards`、`/approve N`、`/deny N`、`/answer N`、`/takeover`、`/model`/`F3`、`/classic`/`F2`、`/older`、`/latest`、`/save-draft`、`/help`、`/quit`；草稿经 `InputDraftStore` CAS 持久化，恢复失败提示不阻塞输入，租约被占用时只读提示并需显式 `/takeover`。
- **Classic 模式（`--classic` / `F2`）**：延迟建会话使空开退出零落盘；流式正文、工具审批（小窗防误批、粘贴不触发批准）、Ctrl-C 取消等待原 Runtime 停稳并标明未完成状态后可续跑；`F3`/`/model` 打开分组 `ModelPicker`，浏览不修改配置，不可用模型拒绝选中，`Esc` 保留草稿与阅读位置。
- **验证范围**：无测试特性 `--release` 二进制（`PATH=/nonexistent`）通过 15 项 `peer-tui` 单元测试、22 项真实 PTY 端到端用例与 ADR 130 内存/延迟基准（空载 RSS 8.38 MiB、输入 p95 0.23 ms、取消 p95 84.53 ms、1.03 GiB 尾页 16 KiB 扫描、100 周期 FD 增量 0）。实现者自审；物理 OS IME 候选窗、读屏器、4 小时真实长稳与已安装发布版仍待后续验收。[ADR 130 证据](../../playbook/native-cli/evidence/p6-adr130-memory-bench-20261119.json)

## 原生终端打开并续跑普通会话（2026-11-19，候选）

用户打开指定会话先读原持久历史，Enter 显式发送。接收与执行来自 Runtime 和原会话 Store，提交受阻时保留草稿并提示原因。当前调用展示工具参数和 scope，y 仅允许本次，n / Esc 拒绝本次，Ctrl-C 停止当前回合并等待停稳。小窗不能批准，粘贴只是编辑输入。真实 PTY 覆盖只读打开、历史分页、审批、并发拒绝、未登记旧会话和取消后续跑。实现者自审，物理输入法、读屏、长期内存和已安装版本待验。[迁移验收摘要](../../playbook/native-rust-cli-migration.md#native-session-resume-20261119)

## 原生 ACP 工具参数与结果（2026-11-19，候选）

编辑器在原 `toolCallId` 的待批准状态查阅工具参数，使用 ACP 的批准或拒绝选择。完成后展示已保存结果和同一调用的 Evidence，拒绝与迟到批准沿原权限及停稳事实处理。超限详情明确截断。SDK 及两平台进程自测覆盖真实批准、落盘、取消和后续会话。实现者自审，编辑器界面与辅助技术待验。[回执](../../playbook/native-cli/evidence/p4-acp-tool-presentation-20261119.json)

普通 exec 模型配置不可用或模型 HTTP 401/403 返回 3。无效模型选择返回 2。已派发并结算的工具授权、Evidence 与已知用量来自原 Host，摘要遭认证拒绝时结束。 本机验证见[认证退出回执](../../playbook/native-cli/evidence/p4-native-exec-auth-exit-20261118.json)。

## 普通中断恢复的事实与控制（2026-11-18，dc9df727）

CLI，ADR129/130/131。用户显式运行 `recover --session <id>` 恢复既有中断会话；命令不初始化全屏终端或请求模型。实际原owner仍活或不能证明死亡时静态拒绝且不接管；已有canonical stop可修复记账。状态来自原执行control、原Grant/Result/Evidence、实际OS和原用量Store回执：stopped且无pending才允许新run，recovery_required明确保留unknown；已停本地runner不表示工具效果成功。只取消原call匹配的open批准，不触碰同参数其它call或已决定历史。Ctrl-C/TERM取消后保留已写事实；FD互斥由OS释放，未知mkdir锁给出离线核对提示且保全。重复恢复不重放效果或重复收费。最终包22真实Host、5既有状态恢复、当前Node/Bun各5根82互读和9PTY见[回执](../../playbook/native-cli/evidence/p4-native-ordinary-recovery-portability-20261118.json)；完整662原生门禁只属于28dc前一树。实现者自审、受控服务；真实平台/模型/旧安装drain、完整unknown对账、Ratatui/长期内存及默认安装仍待验收。

## 原生普通 exec 的运行与中断（2026-11-18，候选）

CLI，ADR65/92/101/129–131。用户从 argv 或 stdin 发起普通会话；Runtime 以真实 conversation/stream 为主体，沿同一 Provider/Projection/Grant/Evidence 执行，不创建 Goal、不继承 Bot Full。当前 access 及修订由 Host 持有；拒绝、取消、撤权与外来正文更新关闭后续派发，已经观察的费用和实际工具结果仍须保存。结果 JSON 的 ok 表示 Runtime 正常结束，不能替代任务核验或签收。修改原授权记录时保全原事实、拒绝覆盖并保持 unknown 阻断；独立新会话仍可准入。尚未迁移的实际 Skill/Hook 配置明确阻断，不静默省略。公开二进制与真实 Runtime 的模型/文件/Shell/MCP、取消/撤权/外来输入和后续工作验证见[普通 Host 回执](../../playbook/native-cli/evidence/p4-native-ordinary-host-20261118.json)。实现者自审、隔离数据与受控服务；owner 死亡恢复、TS 生产互斥、完整 Ratatui、真实服务及默认安装验收继续开放。

## 原生 CLI 待批准请求的归属与到期（2026-11-17）

CLI，`8526db01`，tree `aa059e57`；沿ADR92/101/131既有边界。用户可一次批准或拒绝当前工具；Host记录新请求的5分钟deadlineAt，只有真实Approve/Deny归local_ui，缺TTY/读取不可用、取消与超时归policy。待批准到期不会使过去已签发Grant凭时间失效；执行仍检查当前策略/参数/lease。取消与到期先保存实际未派发的Tool Result/Evidence，再停稳本轮，不把迟到y用于下一提示。旧open只沿已有owned恢复闸变stale/expired，不重写旧误归因或把历史audit当新许可。实际non-TTY、PTY批准/拒绝/TERM、2.5秒测试截止/迟到y、后续独立任务和25项Host授权/恢复已通过，300秒边界另有虚拟时钟/真实Host Store检查；完整原生门禁572 Rust/237公开Episode/603根3374实际互读/9PTY及固定featureless产物复核通过，独立全仓CI待核对。实现者自审；无真实用户数据、安装或完整Ratatui/IME/读屏/长时验收。见[权限回执](../../playbook/native-cli/evidence/p4-native-permission-wait-20261117.json)。

## 原生CLI Grok设备授权（2026-11-17）

CLI，`5182ad5e`，按ADR131/28实施前修订。用户显式`models auth <channel>`取得公开URL/userCode/有效期；等待提示不代表已登录，只有真实Vault CAS/回读后的管理回执表示凭据提交。Ctrl-C/TERM取消当前操作，保留原凭据、配置与任务；新登录从新device grant开始。拒绝/过期/无scope/身份冲突/secret回显拒绝后均可沿明确登录修复。模型执行仍从实际Grant与ToolResult/Evidence取事实。387 Rust/148公开Episode与featureless固定URL TLS Host通过，为实现者自审；真实服务、OS Vault、安装与完整Ratatui流程未验收。另沿ADR108输出原三种shell补全/帮助，stdout为脚本、用法错误退出2、不写配置；实际Bash与正式产物复核通过。见[回执](../../playbook/native-cli/evidence/p4-native-grok-20261117.json)。

## 原生CLI用量与中断核对（2026-11-15）

CLI，`9fb1b4ff`，ADR25/56/129–131。用户从原exec/recover核对任务与用量。Model只提供归一化请求观察；Store提供runtime_turn/conversation_lifetime，Session Control提供停稳事实。错误/取消仍结算已知用量；坏账本保留并阻断首次准入，原已停稳回合经recover核对原提交，不重放工具或更换任务身份。 28项真实公开CLI测试、8项PTY及实现者自审；完整P4/发布验收另行执行。见[回执](../../playbook/native-cli/evidence/p4-durable-ledger-host-20261115.json)。

## Bot 设置保存后的读取连续性（2026-11-15）

P06，`6406f7af`。用户在 Bot 设置中修改模型或策略后，真实保存回执发布的 profile 保持当前；早发的详情/列表读取不能回滚它。详情重验证最多四轮，持续变化沿原读取失败/重试恢复；新读取仍能反映宿主后续变更。没有自动翻转已保存策略或新增授权事实。 25 项聚焦、9 项邻接测试及 type/build 通过。原 CI 失败、复现与 Electron 跟进见[回执](../../playbook/native-cli/evidence/p4-ci-profile-recovery-20261115.json)。

## ADR 118 固定结果的来源状态

P14，`15915dd7`。用户在原固定结果中查看打开时核对的来源状态及保存时的观察范围。宿主绑定原材料、规范会话与当前 Bot。缺少可信位置时显示无法核对，固定结果和试算条件继续按原回执。见[实施台账](../../playbook/v0.1.0/interactive-results.md)。

## ADR 118 生成控件的行动归属

P14，`237b4ae5`。用户在固定结果中先读到模型试算及控件范围，再调整本机条件。宿主审批、人工问题与签收按原结构化事实展示。同名生成按钮经 Electron 对照只改变试算值。保存和失败恢复继续按原回执。见[实施台账](../../playbook/v0.1.0/interactive-results.md)。

## ADR 118 跨设备读取固定摘要

P06／P14，`fa9348e9`。用户从原回复或任务查看迁移后仍可核对的固定结果。当前 Bot、原任务、发布索引及已完成的原工具结果共同决定只读摘要。正文缺失时沿原证据视图或终端任务详情提示原设备和未验证状态。回到来源继续使用现有导航，原阅读和草稿保留。CLI 使用同一固定引用和 `origin_only` 状态。隔离 Electron、独立 PTY 及 CLI 已取证，整包和系统辅助技术另验。见[实施台账](../../playbook/v0.1.0/interactive-results.md)。

## ADR 118 Composer 的系统输入法与明确发送

P06／E03。用户可以先完成输入法选词，再把当前文字和同一份冻结条件送入原对话。真实组合期间的回车只交给输入法，空格选词保留现有草稿与条件卡；第一次独立回车交给原发送入口。共享键盘守卫仅按逻辑或物理 Enter 身份保持按键，仍接受 229 和 Process 作为组合信号。原草稿和队列回执决定恢复与送达，原焦点留在 Composer。

`7e1a76c5` 的隔离 macOS 实测复现并修正候选空格后首个回车插入换行的问题。真实组合回车和空格选词均无队列或规范输入，随后一次回车只写入一条含确认汉字及原冻结回执的规范消息。样本使用预置固定材料、临时 Electron 测试壳及本机当前输入法。见[实施台账](../../playbook/v0.1.0/interactive-results.md)。

## ADR 118 无试算会话的旧布局退出

P06，`f4d7fb9d`。最后一个试算标签已关或独立窗口只有静态摘要时，退出失败由宿主实际布局或读位回执解释。用户可确认放弃本地表现意图，确认后重新核对原归属；身份恢复则保留布局继续保存。隔离 Electron 覆盖两入口和持久记录隔离。

## ADR 118 已打开视图的 Bot 替换恢复

P06，`5b03de5c` / `9f37d847`。原主区或独立视图保存无法继续时，用户可以核对原保存、复制仍保留的本地输入，经确认放弃后自行关闭。替换和保存结果来自宿主事实。隔离 Electron 核对未知阻断、取消、确认和旧读位隔离。无存活原视图的旧布局恢复另行覆盖。详见 [IUI 台账](../../playbook/v0.1.0/interactive-results.md)。

## 任务详情当前核验检查的可读性

P06，代码 `c53a27f9`。用户在任务详情核对当前结果依据及独立复核状态。标签和状态分别使用现有 Frost 次级正文和正文色，四种状态仍来自同一结构化核验回执。隔离 Electron 验证四种状态、旧核验隐藏及重试，深浅原图已由实现者复核。详见 [IUI 台账](../../playbook/v0.1.0/interactive-results.md)。

## ADR 118 读取布局超时后的读位恢复

P06，代码 `3d314482`。用户从原交付重新打开固定结果，读取超时时保留当前视图并提供重试。第一次收到确认布局后，尚未滚动的视图恢复已保存的读位，已移动的视图保留本地读位并沿原布局保存。隔离 Electron 覆盖两种路径、迟到回执和原资源实例，原草稿随原流程保留。

## P06 回复操作的可读性

代码 `37fe6442`。用户从当前回复打开详情或引用原文。鼠标悬停、键盘聚焦和触屏可见态沿原页脚控件，控件使用 Frost 次级文字色。详情与引用继续使用原消息和宿主来源；关闭详情或取消引用沿既有返回路径。当前提交的产品截图仍待复核。

## ADR 118 Desktop 静态墓碑恢复（增量验证）

P06/P14 的固定 Evidence 和资源窗口可打开 cleaned 版本，显示固定墓碑摘要与明确状态；静态视图无试算控件。真实 Electron 专项通过。损坏墓碑在宿主拒绝。

## ADR 118 Remote 任务详情固定结果（增量验证）

既有 `project.session.read` 展示宿主核对的固定结果身份和可用状态。D0/D1 有界模型摘要复用路径脱敏，D2 以上只显示身份和状态。原任务详情关闭、切换、撤权和退出时清理投影。浏览器专项覆盖 390 像素布局、纯文本和退出；实体手机及完整发布验收待验。

## ADR 118 TUI 任务报告固定结果（P61，增量验证）

`ProjectApp → TaskResultText` 在原任务报告接受 `/result N`，以本机 Bot、session 和固定引用核对来源；状态区分加载、可读、求值失败时保留模型摘要、已清理和重试。初始条件表格明确为本机计算。终端渲染专项覆盖键盘翻页、退出、跨任务拒绝和不产生新 Evidence；完整产品验收仍待候选。

## ADR 118 受保护条件的未保存恢复（2026-11-04，增量验证）

P06、C221/C223/C224，代码 `ecb77e0d`，契约先于实现补入 ADR §12.1。用户粘贴可识别凭据或原生权限载荷时，原确认值不变，原文保留在有界编辑内存；共享内容校验和宿主状态准入拒绝保存、求值及冻结。只检查形状的编辑接口不能提供持久化准入。用户移除内容后可正常保存，不以脱敏替换后的值冒充其条件，不回显匹配原文到诊断。

复用 Frost 输入、原保存/草稿与静态告警；不抢焦点、发送或创建权限事实。真实隔离 Electron 经正式 preload/IPC/SQLite 核对拒绝前后确认状态相同、原输入保留和修正后保存；原 Composer、接管、读位、版本导航及缺模块恢复继续通过。`peer-interactive-workspace-9k5kHi` 的 11 张图逐张实现者自审，review.json 绑定上述源码，independent=false，指纹 `9fcfe380d01dc3bb059b4c0ad341d2b5ac2ec7c3e39a6680f2b341becb20186f`。不等于标准全产品、安装版、系统 IME、完整缩放/减少动效、读屏或性能验收；Proposed/default-off 保持。

## ADR 118 固定版本导航 C229（2026-11-04，增量验证）

P06/P14、C229 InteractiveVersions，代码 `0af50095`。用户检查并显式打开新/上一版本；事实来自当前视图绑定的已确认 manifest/head/predecessor 与原发布回执，不能从同名标题或助手文字推断。

| 状态 | 事实与操作 | 连续性与恢复 |
|---|---|---|
| 未检查 / 正在检查 | 仅查同 owner/resultId 元数据，静态处理中回执 | 不刷新来源、不求值；当前输入/读位保留，切换后的旧响应丢弃 |
| 已确认关系 / 正在打开 | 原标签入口或宿主绑定的原主窗口打开固定目标 | 当前版本不替换，新版本使用自己的状态，显式导航焦点交给实际目标标签 |
| 缺源、待登记、冲突、旧桥或归属失效 | 不显示“没有更新”或自动换最新值，提供重试检查 | 原窗口及草稿保留；不重发发布、不获得写者或任务执行权 |

172 项 Node、32 项 Bun、工程检查和真实 Electron 专项通过。10 图逐张实现者自审，independent=false；机器断言验证新值 9、旧有效值 3/未完成“-”、标签焦点及原生前驱打开。完整产品/真实模型/其余入口验收仍按 [IUI 台账](../../playbook/v0.1.0/interactive-results.md)，Proposed/default-off 不变。

## ADR 118 主 Bot 报告与回复的固定结果引用（2026-11-04，增量验证）

P06/P14，代码 `8140ce58`。用户从 Bot 回复打开已发布结果；宿主按真实被引用任务/owner 及原发布回执生成固定 meta.evidenceRefs，不从正文 URI 或模型自报产物推断。报告和回复复用只读元数据投影；head 推进、unchanged、待登记和旧任务均保留各自真实来源，回复共用原 20 条预算，完整报告仍可追溯。原权限、核验、签收与 Composer 责任不变。

279 项 Node、28 项 Bun、实际 Electron 专项通过；TUI 真实宿主和默认 Desktop ToolHost 均覆盖报告到 canonical 回复，模型为控制传输。Electron 从持久回复的固定引用经正式 EvidenceView 打开，原草稿/人工发送、双窗口与恢复继续通过；8 图实现者自审，independent=false。版本导航、完整多入口、真实模型及最终验收仍见 [IUI 台账](../../playbook/v0.1.0/interactive-results.md)，不能据此启用默认关闭的能力。

## ADR 118 任务证据别名与固定交付来源（2026-11-03，增量验证）

P14/P06、既有 EvidenceView/EvidenceDeliveries，代码 `c57f603b`。用户从原任务的工具证据进入交互结果；共享 PublicationSource 按真实 task/Plan/Session/report、工作 conversation 和当前 Bot owner 解析发布回执，核对原规范索引后返回固定引用及明确未验证的模型摘要。无任务 context 的工具别名不猜测归属；相同 wire call ID 的其他任务/Bot 不改绑来源。unchanged 修订继续显示原发布任务，不新增产物。

元数据列表仍只读原索引，不读取程序/数据正文。来源/索引缺失、待登记或不一致时保持不可用；不查询项目文件、不补发发布、不重建 Evidence。旧任务没有 parent Bot 绑定时，普通文件证据继续沿原资源投影；它不因此取得交互身份。

178 项 Node、9 项 Bun 与实际 Electron → 正式 preload/授权 IPC → 原 ApplicationService/EvidenceView → 主区/独立窗口通过。最终 `peer-interactive-workspace-umOyTs` 的 8 图已逐张实现者自审，independent=false；包括原草稿/人工发送、已提交/未提交接管、中断输入和 chunk 降级。测试重载遵从真实未保存保护，等确认后明确重试；没有绕过保护。主 Bot 报告/回复引用、新版本入口、真实模型及最终全产品验收继续见 [IUI 台账](../../playbook/v0.1.0/interactive-results.md)，不将本批任务入口计为完整闭环。

## ADR 118 冻结条件标签与异步确认（2026-11-03，增量验证）

P06 / C223/C224/C228，代码 `4d33ae4e`。用户将点击时的条件交回原 Bot 草稿时，摘要采用固定发布程序初始控件的名称；宿主在有界、可终止 Worker 中重建标签，不信任 Renderer 或已丢弃的渲染树。没有初始命名控件的字段保留稳定条件序号。当前合法参数即使导致试算失败，也不改变原控件名称或被替换成默认值。

| 状态 | 事实来源 | 用户控制与恢复 |
|---|---|---|
| 正在冻结 | 原保存 revision/digest、固定内容和真实视图/写者 | 每视图只运行一个摘要请求，相同请求共享确认；关闭或销毁该视图中止原 Worker |
| 等待期间发生修改、接管或归属失效 | 提交事务重新核对状态、写者、owner 和当前分类底线 | 不提交旧条件或取最新值替代；失败保持原点击候选，明确重试先以新保存身份重新确认同一候选 |
| 已冻结 / 草稿准备完成 | 不可变 followup、原草稿 CAS/ack 及宿主读回 | 旧冻结摘要不重算；之后的本地编辑保留，仍需在原 Composer 审阅并人工发送 |

174 项 Node、54 项 Bun（两批）、真实 Electron 主区/独立窗口和 8 图实现者逐图自审通过；截图包 `peer-interactive-workspace-ApPG3l`，independent=false。原正文、引用、附件、阅读位置及保存接管/中断/chunk 降级恢复继续通过。此专项关闭已命名初始控件的摘要标签缺口，不代替真实模型、标准全产品 packet、安装版、系统 IME、完整缩放/减少动效、读屏或性能验收；ADR Proposed/default-off 不变。

## ADR 118 保存回执结算与接管（2026-11-03，增量验证）

P06 / C223/C224 编辑会话，代码 `c85b3a42`。用户希望回执丢失后继续保留本地条件，明确接管时核对原保存，再以实际当前检查点保存；原保存表、当前 writer 与 CAS 是事实源。没有待确认输入的干净视图仍采用当前检查点，不把所有失去写者的视图都当成有未保存输入。

| 状态 | 事实来源 | 用户控制与恢复 |
|---|---|---|
| 已提交但确认丢失 / 原写者失效 | 原 requestId、完整参数摘要及原不可变回执，writerCurrent | 可读回历史提交，保持失效写者只读；明确接管后保留待确认本地值，不用历史提交恢复编辑权 |
| 已证明未提交 / 仍未知 | 同一事务的缺记录、写者代次或已越过的 CAS 基础；结构化 saveStatus | 缺记录时只有可信未提交结算才能解除原请求责任；旧端不完整回复、未来 revision、损坏/参数冲突继续阻止接管、关闭与冻结 |
| 明确重新取得写者 / 新保存 | 实际当前 revision、新 token、新保存 requestId | 保留后续有效值、原始未完成数字与草稿；旧请求重试仍用原全部字段，新提交不复用原 operation 身份 |

153 项 Node、46 项 Bun、真实 Electron 双窗口与 8 图实现者自审通过。覆盖原窗口恢复 6/8、另一窗口先保存 7/9，以及原 Composer、冻结反馈、布局/关闭和 chunk 故障恢复；非独立验收。后续条件标签进展见上节，完整产品/真实模型/安装版/系统 IME/辅助技术与性能仍见 [IUI 台账](../../playbook/v0.1.0/interactive-results.md)。ADR 保持 Proposed，功能默认关闭。

## ADR 118 条件交回原草稿（2026-11-03，部分实现）

P06 新增 C228 `InteractiveDraftPreparation`，并接既有 ResourceFeedbackCards/BotComposer，代码 `f5eaa173`。用户把点击时的有效条件交回原 Bot 草稿，审阅后明确发送；保存回执、冻结材料、持久草稿与队列接收分别为事实源。沿 Frost 按钮、静态状态、SVG 和既有输入恢复链，不自动发送、导航或聚焦 Composer。ADR 仍 Proposed，功能默认关闭。

| 状态 | 事实来源 | 用户控制与恢复 |
|---|---|---|
| 捕获 / 保存 / 冻结 | 点击候选、真实 writer/CAS、固定冻结记录 | IME/无效输入不能取旧值代替；后续编辑留在原视图，失败重试同一候选 |
| 正在准备 / 未确认 / 已放入草稿 | 原主窗口 claim/draft CAS/ack，宿主再次读回同一材料 | 原正文/quote/附件保留；确认丢失复用 followupId，不重新读取当前条件；可重新选择新条件 |
| 超额 / 冲突 / 归属变化 | 共享额度、实际草稿 revision、owner/view/window 当前性 | 准备前拒绝超额并保留原草稿；不能自动换接收者或接管写者 |
| 审阅 / 移除 / 明确发送 | 原 Composer 与既有输入接收记录 | 可移除条件或取消发送；只有明确发送进入原队列，固定值/版本穿过消息与委托 |
| 旧桥接 / 损坏传输 / 冻结记录缺失 | 正式 API、协议解析及宿主冻结记录核对 | 明确不可用；保留原文字节，不以空反馈推进新端游标或开始委托 |

295 项 Node、55 项 Bun 与真实 Electron 主区/原生/Composer/队列/Conversation 专项通过，6 图实现者自审。确实覆盖原草稿保留、准备不发送/不聚焦及人工发送后固定值 5/4；Verifier、精确条件标签、全产品/真实模型/安装版/系统 IME/辅助技术及性能仍待完成。详见[IUI 台账](../../playbook/v0.1.0/interactive-results.md)。

## ADR 118 主资源区与输入恢复接线（2026-11-03，首期仍未完成）

P06，C223/C224 后新增 C225 `ResourceInteractiveViews`、C226 `ResourceLayoutNotice`、C227 `InteractiveContinuity`，代码 `8b3ffbcf`。用户从规范交付打开同一固定结果，在主区/独立窗口调整条件、关后重开和回到原标签；布局、参数保存、派生计算与发布/核验各有自己的事实源。ADR 仍为 Proposed，功能默认关闭。

| 状态 | 事实来源 | 用户控制与恢复 |
|---|---|---|
| 交付打开 / 最近 / 关后重开 | 规范 EvidenceIndex 发布元数据、固定引用与当前真实 owner；独立布局行 | 不把 URI 文本变成产物；固定版本与读位独立保留，不写进旧文件会话或 Settings |
| 布局读取迟到 / 丢回执 / 冲突 | 有序表现意图、实际行 revision/CAS 回执 | 保留期间的显式打开/关闭/读位；重试先核对真实行；明确选择本地或已保存布局，后者先确认输入并阻断旧读位回调 |
| 两窗口编辑 / 返回来源 | 实际 sender/viewHandle、单写者 token、原生 return/ack | 明确接管会使原窗口只读，输入保留；返回仍匹配同 owner 固定引用，不复制独立窗口的几何覆盖原现场 |
| 关闭等待新输入 / 丢释放回执 | 状态会话的实际保存与 release 回执 | 等待时的新编辑必须再次确认；释放未知保持只读，不能继续接受输入后再丢弃 |
| 应用关闭 / 视图卸下 / 中断输入 | 应用连续性入口、实际原稿与检查点、布局未决回执 | 未确认先阻止此次退出，不自动再次关闭；恢复区按控件标签显示可复制原文，明确保存中断草稿不改变有效值或发送模型请求 |
| 主区控件 chunk 缺失 | 局部错误边界、仍存活的会话与真实保存回执 | 原摘要/源码入口和对话草稿保留；明确保存后打开独立视图，不刷新整个主应用 |

62 项 Node / 62 项 Bun 契约、23 项既有资源用例及两条真实 Electron 专项通过。8 图实现者逐图自审；实际 preload/授权/SQLite，发布源与外壳为夹具。主区关闭自动化处理 beforeunload dialog；未测试完整系统 IME、安装版、读屏、实际文档/浏览器混合标签或真实模型。原 Composer/队列/Verifier 与完整产品验收仍待完成，见[实施台账](../../playbook/v0.1.0/interactive-results.md)。

## ADR 118 固定材料试算组件（2026-11-03，产品接线未完成）

P06 资源结果，C221 `InteractiveSurface` / C222 `InteractiveComponents`（`9c726072`）之后，新增 C223 `InteractiveResource` / C224 `NativeInteractiveResource`（`518420a4`）；依据仍为 Proposed ADR 118 及用户明确恢复的完整实施目标。用户希望调整固定材料的筛选与参数，关闭重开后保留同版输入与阅读位置，并准确理解保存/计算状态。正式资源协议、IPC/preload 与原生框架已接通；Artifact/混合标签和原草稿链尚未完成，功能仍默认关闭。

| 状态 | 事实来源 | 用户控制与恢复 |
|---|---|---|
| 初始 / 只读 / 接管 | 固定发布版本、真实 sender 的 viewHandle、SQLite writer/CAS | 开始试算或明确接管；旧窗口迟到保存拒绝，保留其本地输入 |
| 编辑 / 组合 / 未完成数字 | 独立编辑会话的原始草稿与有效值 | 不强制提交 IME，不把旧有效值交成新条件；关闭/冻结前先确认保存 |
| 计算成功 / 除零 / 超限 | 共享公开 AST 的有界同步求值及 SDK 已同步状态 | 错误时隐藏派生输出，保留控件；调整或恢复初始条件，不取数、不调用模型 |
| 保存中 / 丢确认 / 冲突 | 真实状态请求、幂等 ID、宿主 revision 回执 | 未确认不显示已保存；先重试原请求，再保存后续编辑；单写者失效需明确接管 |
| 冻结候选 | 点击时捕获的字段、确认 revision/摘要与宿主冻结回执 | 等待时的新输入留在原现场；同 followupId 重试不混入新值。原 Composer prepare/claim/ack 尚未接线，未显示已放入草稿 |
| 打开 / 取消 / 丢确认 / 归属或窗口失效 | 实际 sender、当前 owner、窗口 generation/lifetime、同 requestId 的视图回执 | 打开可取消；迟到回复不能释放新视图；刷新/崩溃收回旧句柄，接管仍须明确 |
| 原生关闭 / 重开 / 格式或状态损坏 | 真实状态和阅读检查点确认、独立 SQLite 阅读记录、固定结果摘要 | composition/未确认保存阻止关闭；重开不重跑取数。损坏不重建为空；降级页不覆盖原读位。旧 Settings 不保存 interactive 记录 |
| 控件模块加载失败 / 明确恢复 | 共享延迟加载错误边界、仍存活的编辑会话与真实保存回执 | `98693645` 原生降级仍可读固定摘要/源码；明确保存草稿后只重载隔离视图。中断 composition 的原文本只作为草稿保存，不能冒充有效参数；主工作区备用独立窗口动作待正式标签链验证 |

`9c726072` 当时的 106 项 Node、98 项 Bun 组合及四图隔离组件审阅保留为历史事实。`518420a4` 的 130 项 Node、115 项 Bun、46 项既有资源组合与真实 Electron 原生专项通过，3 张原生图逐图自审；SDK 生产/开发专项与四图也重采，按主题两份构建逐字节一致，再次检查两张唯一图片。原生使用实际 preload/授权/SQLite，但发布源为领域夹具。非独立验收，不代表完整产品、真实发布任务/模型、安装版、系统 IME或读屏器通过；混合标签、返回消费端、按需模块故障和交还草稿链仍待完成。后续责任见 [IUI 实施台账](../../playbook/v0.1.0/interactive-results.md)。

`98693645` 的真实原生缺文件/恢复/确认重载专项及 4 图自审已补齐该加载失败路径；固定值、版本和原读位实际恢复，没有新发布或取数。`30cb612b` / `11e2a617` 完成有引用映射的布局格式与旧写者拒写证明，尚非混合标签界面验收。累计本批 134 项 Node、118 项 Bun 组合通过；主工作区恢复和前段仍列待办的其他范围未因此关闭。

## 主 Bot 输入框悬浮层次（2026-11-02）

P06 / C136，C 级表达调整。用户希望输入框更有独立悬浮卡片感；代码 `project-agent/styles/bot-conversation.css` 的 `.bot-composer` 接入已有 Frost `--control-composer` 与 `--shadow-composer`，禁用按钮基于同一表面混色。尺寸、圆角、间距、焦点边线、拖入/禁用状态沿用原实现，不增加玻璃、位移或入场动画。

输入、生成、停止与错误继续由原受控 Composer、kernel/store 和宿主事实承担；IME、草稿/引用/附件恢复、焦点与阅读位置沿用原链路。未改变权限、执行、Evidence、IPC 或持久化边界。内容/diff 自审已完成；用户要求的浅色真实组件预览已逐图自审，见[截图与范围](evidence/bot-composer-floating-20261102/README.md)。该图来自原工作区的组件隔离渲染，不是最终 RC33 组合候选、安装版或独立验收。测试与其余主题/交互/辅助技术覆盖留待发布，未关闭原输入恢复缺口。

## RC33 联合候选源码验收（2026-11-02）

P06/P10/P21/P29、C210/C216–C220、U02/U08/U10/U13/U14与T03/T04/T08/T09：工作现场、第四栏文件/子会话、引用、模型选择与输入建议设置在最终联合 `429fa64d` 重新完成13项工程门禁、255张标准截图及输入建议/资源工作区各8张实际逐图自审和verify。指纹 `fbd9b7dcf07e0a9d2db7b63224bd365eb5b240da2a40d54b252c07398b9f0edc`；未沿用RC32指纹。既有较早“未运行”记录保留为当时事实，本条仅提升已列范围；不泛化为整行所有状态。RC32因GitHub macOS14 runner停用未发布；RC33迁到macOS15且保留原签名、公证和包内门禁，已发布RC33，14项资产、三平台更新源、四个npm包及Pages线上核验通过。范围、首次采集桥接失败/一次重采与覆盖限制见[RC33候选台账](../../playbook/v0.1.0/rc33-candidate.md)。实现者自审，不是独立、安装交互、完整IME或读屏验收。

## RC32 窄屏留位与划词引用修复（2026-11-01，发布准备）

P06，工作面板、原消息虚拟列表与划词引用；U10/U13、T03/T08/T09。联合预检发现宽屏切入窄屏时，旧面板动画留位可把对话短暂压得过窄，带偏阅读位置并使可见引用按钮消失。C 级修复只在原 BotWorkPanel 的 spacer 上按当前可用宽度限制留位；阈值从原 BOT_WORK_PANEL_MIN_WIDTH 投影为 rem，与字号缩放一致，不再另立断点或动效。主对话、选区、草稿、焦点及关闭/恢复继续由原 Module 负责，未改滚动跟随规则、引用范围或用户控制。

原划词引用窗口专项的锚定、滚动、窄屏重排、详情栏、键鼠、草稿和正文边界断言均保持并通过；未以放宽断言或移除虚拟化取代修复。最终联合候选的完整回归和逐图验收仍待发布收据，不把此项专项自审称为独立或安装版验收。

## 资源文件阅读区的 Frost 整理（2026-11-01）

P06、C210/C218/C219/C220，代码 [PR251](https://github.com/ly-ccx/Peer-Agent/pull/251) `36801263`。用户要求整体审视右侧文件阅读区，修复文件名被按钮挤成单字、长地址与正文混层、视图按钮粘连及加载裸文字。C 级 renderer 表达：文件身份、路径、视图切换分层；标题/控件/元信息沿 Frost 字号，模式复用 ChoiceStrip 并保留禁用原因，操作用带可访问名称的紧凑 SVG 按钮。

来源与恢复：仅消费既有 observed document、metadata/diff 及历史引用；路径默认使用与当前 resolvedPath 匹配的宿主 relativePath，完整地址可键盘展开并选择。加载骨架仅表达真实首次读取，刷新保留已接受内容；空差异与错误分开；读取、校验、草稿、权限、Evidence 和阅读坐标仍归原 Module，不新增 IPC 或存储。共享 useMotionAllowed 停止后台/减少动效的读取指示，MotionDetails 处理路径开合；不逐数据刷新重播正文。

按用户本次要求做局部原生 Electron 设计复看，查看同一真实 CSS 文件的首次加载、完整路径、源码/Diff 空态、键盘显式激活及 340/420px 面板；实现者自审，保存前后截图与逐图观察。没有模拟读取状态、发消息、接管 Bot 或执行编辑。ScopedDocumentPage 原用例夹具已适配，未运行测试、build/type/architecture/IPC 或完整产品回归；真实写入/原生新窗口、失败/过期、200%/多语言/系统减少动效/强制颜色/辅助技术及性能留 E13。

## Bot 工作现场浮动面板（2026-11-01）

代码：[PR251](https://github.com/ly-ccx/Peer-Agent/pull/251)，接入 `46e51a11`，动效补齐 `ffc9e71c`；当前为草稿交付，不表示合入或发布。

P06/P10，新增 C216–C218。用户已确认交互 Demo，要求把任务、子 Agent 进度与产出资料接入真实界面。C 级 renderer/i18n 表达改动，替换 Composer 上方的当前任务条；主对话与 Composer 在面板开合、宽窄切换时保持同一挂载身份。2026-12-07 Item #228 方案 B 进一步退役残留的输入框上方汇总条和主对话顶栏横向任务书条，收起工作现场时不回弹；见本页文首。代码与发布验收另记。

C216–C218 悬停留白（`86093d86`）：任务、Agent 与资料行统一左右 12px、上下 8px token 内距，底色与焦点边界包住内容，正文/进度条仍与标题对齐；默认与 hover 几何不变。仅样式 C 级改动，未更换事实源、操作、焦点或恢复责任；本次仅内容/diff 审阅与 CSS 热更新，测试及截图/交互回归留待发布。

C218 历史代码预览（`61c58d73`）：任务保存的差异片段改用既有 DiffViewer，保留增删/双列行号及非标准输入的源码控件降级；文案区分任务历史记录与最新文件，原来源任务及受控当前文件入口保持。代码区域可聚焦、独立滚动，Overlay 仍负责关闭和返回来源。C 级 UI/i18n 接线，仅内容/diff 审阅和源码热更新，未运行测试或截图/交互回归；不移动读取、权限或 Evidence 边界。

| 对象/状态 | 事实来源 | 用户控制与恢复 |
|---|---|---|
| 当前注意力 | 原公开 ProjectAgentActivity、阶段标签与 public text segment；不读取隐藏推理 | 无当前活动时明确为空；恢复状态不沿用旧忙态；显式进入原回复详情 |
| 任务与 Agent | 原 sessions/followUp、parentSessionId、TaskOverview 步骤与模型标签 | 真正需要人时才标“需要你”；优先展示原任务未解决问题，技术卡点仍由 Bot 跟进；点击进入原任务详情，取消/批准仍走原流程 |
| 步骤进度 | 宿主 planProgress/currentGoalTitle、verificationProgress | 无可计算总量不画百分比；100% 叶子步骤不表示核验、签收或 Git 交还完成；投影重读失败停止使用旧步骤详情 |
| 产出与资料 | 当前项目 TaskOverview 的 Evidence 派生产物，以及对话/当前 Activity 已登记的 read/write/edit 来源 | 保留任务/路径身份，不从助手正文抓文件名；历史预览与当前文件分开，当前文件沿原受控资源工作区打开；未知位置不补造 |
| 加载/空/失败/更多资料 | 原 taskOverviewList；复用有界刷新与宿主已节流的变化通知 | 隐藏面板推迟读取，无轮询或逐 token 全量重拉；失败保已有资料并可重读，真实空态单列；每次增加 100 项投影，提供原项目文件浏览入口 |
| 宽窄与键盘 | 实际对话容器宽度和字号；临时的每种布局开合选择 | 宽屏默认展开并平滑留位，窄屏默认只留顶部图标，点击为非模态浮层并轻移/淡入；保留手动收起选择与面板视图/读位；逻辑关闭立即 inert/aria-hidden 并归焦，短退场后静态隐藏，快速反向接续当前帧；外点/最上层 Escape/按钮关闭、IME 优先，减少动效直接落终态 |

边界与状态：已有 session 列表最多返回最近 50 项，界面达到该边界时说明范围；项目产物可继续载入，未登记文件通过既有项目浏览器访问。现有资料投影没有总数或游标，不以短页断言历史已经全部载入；界面仅显示已成功读取的任务范围，可显式扩大范围。新面板不新增 IPC、权限、Evidence、System Context 或存储契约。已完成内容/diff 实现者自审，并按用户要求启动真实源码开发窗口，查看宽窄、开合/快速反向最终状态、Escape 归焦和资料视图保留；范围与未验证项见[UI/过渡覆盖表](peer-ui-motion-transition-matrix.md#bot-工作现场的响应式连续性2026-11-01)。新增状态投影用例与原身份用例适配均未运行；完整测试、构建、类型/架构/IPC 与产品回归仍留待 E13 发布联合候选，不是独立评审或发布验收。

## 标准模型选择器收敛（2026-11-01）

P06／P21／P29，BotModelControls、ComposerModelMenu、InputPredictionPanel、ModelRoutingPanel、BotPolicyFields、FallbackVisionSetting 和 QuickChatPopover；U02／U08／U14，T03／T04：所有已配置模型单选／多选共用 ui/model-picker 的触发器／模型面板、分组 Adapter、参数、定位／过渡和 Frost 样式。调用方继续拥有角色／项目过滤、集合校验、原生浮层宿主及保存失败恢复；供应商目录导入保持管理职责。规范见 [model-picker](../../knowledge/specifications/model-picker.md)。仅内容／diff 实现者自审，未运行测试或产品回归，待发布验收，不沿用旧组件证据。

## 智能输入建议设置简化（2026-11-01）

P21／InputPredictionPanel，U02／U14、T03／T04：用户仅需默认开启的总开关与模型选择；未选模型不请求，选择旁披露对话／草稿使用。沿已有设置与角色路由回执保存；旧关闭选择、预算和项目限制保留。移除重复占位提示、额度／项目／独立续写控件及常驻保存／用量文字。异常反馈置于所属设置行并复用 Frost 间距、换行与重试；加载／保存禁重入，失败保留编辑，离开仍沿原未保存恢复；不新增动画或焦点／滚动行为。仅内容／diff 实现者自审，未运行测试或截图／交互回归，待发布验收；此前专项证据不覆盖本修订。

## 任务控制与资源交接（2026-11-01）

P06 / P08 / P17 的任务状态、Agent 活动行和详情，按 [ADR116](../../knowledge/decisions/116-session-control-and-resource-settlement.md) 实施 A/B 级控制与准入、C 级表达。用户目标：取消、暂停或换执行者后有真实收尾责任，后继工作可沿现有队列继续。控制事实来自 coordination-v2 的 SessionControlOperation/StopBarrierReceipt，资源事实来自本设备 SQLite，最终产品状态仍由 decideLifecycle 投影；点击、时钟或模型文本不生成权限、执行成功或 Evidence。

| 状态 | 事实与责任 | 控制与恢复 |
|---|---|---|
| 旧接管被取消取代 | 原取消来源与同绑定停稳回执；旧操作追加 superseded | 自动幂等修复，保留成果和未知调用；不要求再委托 |
| 受管停止中／尚不能确认 | 当前控制阶段、实际 Runner/Provider 句柄 | 有界等待后保留范围与 nextAction；同事实不重复停止、不放锁 |
| 等活动拥有者／历史保护／本机恢复 | 同源 discriminator blocker，与 followUp 分开 | 详情显示涉及目录，沿原任务详情查看此前任务；保留取消自己的排队任务与原诊断路径 |
| 多目录扩容冲突 | 宿主派发前规范范围与完整资源需求 | 同一屏障停稳、交出可交目录，再以完整需求重新排队；unknown 保护不解除 |
| 用户撤回但历史结果未知 | 已复核 canonical 输入、原 unknown 和撤回回执 | 退出当前跟进，历史仍可查；不清预算、调用或 Evidence |

Desktop/TUI 共享事实和原因；沿既有 Frost、SVG、任务详情与工作会话入口，无强制解锁按钮或新权限路径。完成源码/内容/diff 实现者自审，未运行测试或产品回归，未升级现场应用。SC-R 覆盖状态交叉矩阵、双宿主、迟到回调、重启与真实句柄，未标产品验收通过。

本轮智能输入建议验证：代码 [PR249](https://github.com/ly-ccx/Peer-Agent/pull/249)，c78f861f 的 19 项源码 Electron 检查、8 图逐图自审及摘要绑定 verify 通过；50 项专项通过。实现者自审，完整覆盖限制见专项回执，不是发布联合候选。

## 智能输入建议与草稿所有权（2026-10-31）

P06／P21／P29，BotComposer、ComposerDraftControls 与 GeneralPanel 的 InputPredictionPanel：用户目标是减少下一句表达与续写成本。空草稿 next_turn 和末尾 continuation 只呈现单候选灰字；Tab／右方向键或明确按钮只写入原草稿编辑事务，Enter 仍仅发送真实正文。未采纳内容不保存、不计为输入、不触发任务／授权／Evidence；前台焦点、IME、命令／引用菜单、附件／决定／繁忙与项目准入均保留原优先级。

状态事实来自 runtime-core 版本控制器、主进程快照及 request／validate 回执；设置开关、草稿外发、显式模型和每日限额经原设置事务保存，预算沿原 usage 日志预约／结算。失败／超时／过期回普通编辑，不抢焦点、不弹聊天错误或自动重试；关闭与切换取消旧代次。采纳／手工输入共用本地撤销顺序，原持久恢复、引用、附件、发送链不换所有者。

按用户本次明确指令实施并提前验证，覆盖与限制见[专项回执](../../playbook/v0.1.0/input-prediction-validation.md)。这是实现者自审（independent=false），不继承旧 RC 验收，也不代表安装版、OS 中日文候选窗、完整读屏或未来联合候选门禁通过。

## RC30 后长会话输入：草稿身份检查（2026-10-30）

2026-11-01 用户在载入 1,274 条长会话副本、包含此修复的源码窗口手动试用，确认打字顺畅。这是该窗口的用户反馈，不替代完整发布、系统输入法或辅助技术验收。

P06 / BotComposer、输入恢复会话与 Desktop 草稿服务：用户更新 RC30 后反馈 Peer RSI 长会话仍卡顿。除了此前 renderer 订阅隔离，逐键保存还经 `directory.get()` 构建完整机器人概览，触发历史摘要、子任务、审批及问题卡片读取。[代码 PR245](https://github.com/ly-ccx/Peer-Agent/pull/245) 将草稿读写改为 `hasActiveBot()`，仅查询同一档案的有效身份与非归档状态。

B 级内部查询拆分，没有移动权限、Evidence、IPC、System Context 或存储边界。合法 surface、缺失/非法/归档档案的拒绝继续有效；正文、引用、附件、资源反馈仍原样逐次写入既有草稿存储，发送前 flush、失败提示与同 inputId 重试保留。没有新的延迟写入或输入定时器；IME、焦点、阅读位置和页面结构沿原组件，后台事实仍走原查询。

针对故障的隔离性能采样：10,000 条合成消息加本机任务目录的私有快照（1,234 份计划、18 个子任务及约 13.4 MB 子会话），修改前后各 20 次保存。服务耗时中位数 10.57→0.54 ms、P95 13.84→0.97 ms；四类概览读取各从 20 次降为 0。只导出聚合结果，原始用户内容不入库。这不是安装版端到端键入、真实 IME、后台流式或完整产品验收。

新增有效/缺失/非法/归档身份及禁止草稿调用完整概览的回归用例；内容/diff 已审阅。按 Validation Scope 未运行测试、构建/类型/架构/IPC 或截图/交互回归；完整发布验证及安装版体验待后续候选，不能将 RC30 的发布验收继承给此修复。

## Bot 输入延迟与草稿订阅隔离（2026-10-30）

P06 / BotConversation、BotConversationComposer、BotComposer：用户在长会话或并行任务回复期间输入时，原完整 InputRecoveryView 订阅让逐键 draft 更新和保存 revision 回执均唤醒整个会话、历史列表与引用索引；textarea 每键以 height=0 → scrollHeight → height 强制同步布局。源码确认这两条热路径，未做安装版性能采样或量化加速结论。

C 级界面修复：沿既有 session 按稳定字段引用投影，历史只订阅 ready/pending/received/sending；草稿与保存错误由独立输入区订阅，成功保存的 revision 不再触发无变化内容重绘。输入原样同步进入现有恢复会话，保存、发送前持久化、inputId、未知结果与失败重试保持原机制；发送读取当前引用，保留正文、附件、资源反馈及 Bot 身份。切 Bot 的原清理/flush 与引用定位仍有效，不新增存储或延迟写策略。

输入框沿项目已有原生 field-sizing: content，在 36–200px 间自适应，长内容内部滚动；删除逐键测量与重复尺寸观察，保留 IME/Enter 防护、草稿准备、焦点和线程阅读意图。不支持原生自适应时沿 rows/min/max 与内部滚动保持可编辑。已补连续输入投影不变、发送/重试与保存失败恢复用例；仅内容/diff 实现者自审，未运行测试、构建、截图/交互回归或真实性能采样。发布覆盖长历史、并行流式、引用/附件、中文候选、窗口宽度和长短文本切换。

## Bot 回复的直接引用入口（2026-10-30）

P06 / BotConversation、ContinuousReply、ReplyBubble、ReplyContext：多任务回复交错时，用户可在已落盘且正文非空的 Bot 回复下直接点击“引用”，也可继续选中正文片段引用。入口与“回复详情”常驻同一页脚，窄列可换行；未落盘的流式文字、空回复与系统状态不新增整条引用入口。

事实源为原 agent_reply 的 messageId 与正文。点击仅更新既有恢复草稿的 quote 字段，复用 quoteRefsFor 的空白归一化与最多 240 字符摘录，使预览与发送一致，保留原正文草稿、附件及资源反馈。沿 QuoteChip 显示已加载来源、定位原文与移除；发送及未知/失败重试仍由既有输入恢复和幂等队列负责，任务作用域沿原 quoteRefs 解析，不从引用文字推断授权或完成。

这是 C 级表达改动：共享 SVG、Frost token 与原生按钮；点击后清理选区，输入框以 preventScroll 获得焦点，不主动恢复历史跟随。没有新增协议、执行或 Evidence 路径。仅完成内容/diff 实现者自审，未运行测试、构建或截图/交互回归；发布时覆盖长回复/选段、交错任务、带附件草稿、引用移除/定位、失败重试、键盘/IME与历史读位。

## 独立第四栏与机器人管理分离（2026-10-30）

RC30 回归补充：[代码 PR243](https://github.com/ly-ccx/Peer-Agent/pull/243) 修复资料栏关闭后的透明边框占位，关闭依据仍取原 dockPhase，不新增计时业务或权限事实。打开资源、拖拽取消、窄窗往返、跨 Bot 切换继续保留原草稿与资源身份。隔离资源场景 19 项通过，未触及用户实例；回复操作的发布验收改为检查深浅主题均常驻可见，过时的 hover 前隐藏条件不再适用。完整组合候选仍须重新捕获、逐图自审并 verify；该补充不是发布验收通过声明。

P06/P08/P17、BotListShell / BotProfileDrawer / ResourceWorkspace，C 级展示调整（[代码 PR237](https://github.com/ly-ccx/Peer-Agent/pull/237)）。用户目标：网页、文件、变更与子 Agent 会话在独立第四栏查看，打开或关闭机器人资料／设置不替换资源现场。资料保留概况、任务、目标、记忆、设置；资源入口在主会话及真实对象链接，第四栏继续使用原工作区容器、混合标签与读取链。

| 状态/对象 | 事实来源 | 用户控制 | 恢复与限制 |
|---|---|---|---|
| 资料／设置打开、收起 | 原 DrawerMemory 与各设置回执 | 独立开关、原页签、宽度调整；非模态键盘导航 | 收起保留已挂载编辑现场；不关闭资源、不取消任务 |
| 网页、文件、变更 | 既有 Browser/Document session、宿主 scoped 读取与比较 | 原标签切换、关闭、放大、导航、失败重试 | 原浏览器挂载、文档草稿与来源继续由原模块负责 |
| 子 Agent／任务会话 | 原 conversationId；任务携带 sessionId / planId | 任务详情的现场入口打开第四栏标签；同会话复用标签；原主 Agent 入口处理待决事项 | 只读 ChatSurface、无新 Composer；标签切换保留挂载，关闭只移除视图；切 Bot 清除临时会话标签；不创建会话或派发动作 |
| 资料与资源并排／宽度不足 | 当前视口、资料宽度与既有布局边界 | 空间足够时并排；不足时沿原资源覆盖与返回入口 | 主会话草稿和读取对象不重建；关闭资源恢复可用触发点，已隐藏触发点回退主会话 |
| 回复依据／Evidence 详情 | 既有 inspect 与 EvidenceRef | 原按需查看、返回 | 只有显式检查进入资源详情；回到设置清除检查槽并恢复原资源标签，不残留空详情 |

没有移动 Runtime、授权、Evidence、System Context、IPC 或本地存储边界。状态／接线用例已补充，完成内容与 diff 自审；本轮未运行测试、构建、类型／架构／IPC 检查或截图／交互回归。发布 E13 覆盖双栏独立开关、多个子会话与文件交替、关闭非活动／最后标签、读取失败、跨 Bot、宽窄与放大、IME/Escape/焦点及减少动效；不继承历史资源工作区验收结论。

## 官网项目 Bot 叙事与使用入口（2026-10-29）

C 级官网/文档/README 更新，以项目 Bot 承接工作为主线，任务/GoalPlan/成功标准仍为执行基础。目标是让新用户理解委托、过程沟通、关键决定与结果交还，并选择与界面对应的版本。

| 状态/对象 | 事实来源 | 用户控制 | 恢复与限制 |
|---|---|---|---|
| 下载与版本 | 已核实 GitHub Releases 与 npm dist-tags（0.0.18 / RC28），开发改进独立标记 | 打开对应发布页，选择 CLI 通道 | 保留全部发布入口；不从分支提交推断已发布 |
| 界面素材 | 实际 0.1 源码 renderer、隔离虚构项目 | 阅读图片与来源说明 | 深浅原图，无真实模型执行或安装包验收含义 |
| 五阶段讲解 | 随站点维护的双语示意内容 | 点击或方向键/Home/End 选择 | 保留阶段/焦点；无脚本可读首阶段和完整文档 |
| 偏好/复制 | 用户选择与浏览器剪贴板返回 | 语言、系统/浅/深、复制命令 | 存储不可用仍可阅读；复制失败提供手动路径 |

官网不会产生授权、执行、核验或签收事实。沿 SVG 和 Frost 中性层级，不引入第二套设计系统。完成内容/diff 自审与交付预览；本轮未运行测试、截图/交互回归或发布验收，不是独立审阅。

## RC28 恢复流程发布验收（2026-10-28）

最终候选 `e0c87d2d` 的标准隔离 Electron 产品包252张必需截图实现者自审、摘要绑定与 verify 通过；恢复专项8张覆盖冲突检查、保全接管、未知旧操作隔离、二次确认保留成果结束与草稿/历史保留。键盘焦点和原有事件跟进沿共享交互路径；就绪事件/回执竞态已补单次复查，不增加轮询。4项低于原生1040px最小宽度的760px压力布局限制保留登记。只确认本候选源构建与受控模型场景，不替代其它在制改动、安装版、真实模型、全读屏/IME或长期验收；不是独立审阅。详见[候选与边界](../../playbook/v0.1.0/rc28-candidate.md)及[逐图证据](../../playbook/v0.1.0/evidence/rc28-source-acceptance.json)。

## Bot 模型控件辅助行（2026-10-27）

仅精简模型字段下的重复说明：固定选择不显示“本机器人”，未解析时不重复“选择模型”；真实继承来源继续显示，原 title 保留配置范围和无可调强度说明。沿原 policy/view 与保存回执投影，不改模型选择、任务冻结配置、授权或保存/重试逻辑。C 级内容/diff 审阅、本地 HMR，未运行测试或截图/交互回归。

## 启动页文档草稿与修改历史（2026-10-27）

ResourceDraftLibrary 的用户目标是找回本机文档编辑和查看修改历史。列表沿现有索引与 registry 显示已保存/尚未确认保存的事实，标题、刷新、空状态和折叠历史分层；文件名与完整路径分别显示，不把草稿内部 ID 当正文。无数据分页不占位，有前页/后页时保留原游标与禁用逻辑；错误/加载/来源不可用仍局部可见。原确认框、清理/归档/只读版本、草稿数据、会话/任务与权限边界不变，不新增自动打开或副作用。C 级内容/diff 自审、本地 HMR；未运行测试或截图/交互回归。

## 暗色机器人列表选中背景（2026-10-27）

P06/BotRow，仅增强暗色 is-open 的填充亮度，使当前会话区别于侧栏底和普通悬停；复用 graphite-base / chrome-active，保留原选中事实、文字、16px 圆角、点击/键盘/焦点及草稿/阅读状态。浅色不变，不加装饰竖线或改变布局。C 级内容/diff 审阅、本地 HMR；未运行测试或截图/交互回归。

## 工作区拖拽线位置（2026-10-27）

用户澄清为蓝色可拖动竖线：资源模式将拖拽命中区置于两块纸面之间的缝中，脱离纸面 overflow 裁切；可见指示线上下各留 16px，默认透明，仅悬停/聚焦/拖动时高亮。原宽度变化/限制、取消/双击/键盘与任务/草稿/读位不变，缩小/放大与退场沿既有隐藏和 inert。此前误改的标题横线已还原。C 级内容/diff 审阅、本地 HMR，未另跑测试/截图/交互回归。

## 思考强度滑条动效（2026-10-27）

同日按用户澄清改为填充区内持续向右的粒子流：固定纵向位置、完整横向穿行、两端淡入淡出与错相循环。保持纯装饰且不表示执行进度，未改变档位、原生输入、保存或其他本地配置；内容/diff 审阅、本地 HMR，未另跑测试/交互回归。

共享模型选择器的 C 级展示调整：填充与视觉滑块同步过渡，实际拖动直接跟手、松手沿原档位吸附；少量装饰光点仅在可见且允许动效时显示。原生 range 是唯一交互/辅助技术入口，视觉层 aria-hidden 且不接收指针；动效不代表模型运行、保存成功或新授权。保留原强度与兼容档位、真实配置回执、取消/Escape/blur 和保存时的局部反馈，不改当前任务或回复配置。减少动效及强制颜色仍完整显示值和操作。内容/diff 自审、本地 HMR，未运行测试或截图/交互回归，原 R1–R10 通过不覆盖本次新增样式。

## 提供商切换自动选择首个模型（2026-10-27）

同日补修切换反馈：模型名称/保存图标改变不再带动已打开浮层横向跳位；保留原容器、触发点和焦点，列表/参数更替做局部轻淡入与高度过渡。快速反向可中断，减少动效/无 WAAPI 完整显示静态终态；保存与失败仍取原配置回执，不延迟或额外触发配置提交。仅本地展示与定位（C 级），内容/diff 自审并同步 HMR，未运行测试/截图/交互回归；发布覆盖横纵锚点、内部/外部滚动、模型数量/参数差异、保存等待/失败、快速切换与减少动效。

P06/P17、共享 ModelSelectionPanel，C 级交互小修：用户明确选择不同提供商后，沿列表顺序选中首个可用模型，复用原 onSelectModel 保存及兼容思考强度处理；重新选择当前提供商不重置已选模型。方向键浏览不写配置；禁用提供商、无可用模型或真实保存锁定时不越过原准入。沿既有局部保存/失败反馈、焦点与定位，不改变当前回复、任务冻结配置、权限或执行。内容/diff 已审阅，同步本地 Vite 热更新；本次未运行新增测试、构建或截图回归，发布验收覆盖切换、同提供商、键盘浏览、不可用项及保存失败。

当前资源工作区验证更新（2026-10-27）：用户明确要求的 R1–R10 组合已运行，697 项模块、10 组深浅色实际 Electron 联调、98 个具名检查及 89 张截图实现者自审通过。实际链覆盖 scoped 读取、固定选区草稿、保存、授权允许/拒绝/取消、版本冲突、真实本地一次写入及只核对不重写；原 Composer、后来输入、个人任务/已有成果保留。修复长文档滚动、编辑按钮 pending 失焦和刷新等待。不是独立审查、真实模型、安装包或完整 G8 发布验收，未重启个人应用/发布。详见[本轮结果与限制](../../playbook/resource-workspace-r1-r10-validation.md)。下文各子包“未运行”保留其历史候选状态。

创建时间：2026-10-23
最后更新：2026-12-04（对齐 ADR 140 v3 Memory 2.0）

> 状态：全产品源码登记与改造依据，未完成全产品实机验收。纳入[当前改造计划](peer-product-renovation-plan.md) E00–E17。
> 规范：[体验/UI](../../knowledge/specifications/peer-product-experience-standard.md)、[人机交互](../../knowledge/specifications/peer-human-agent-interaction-contract.md)、[动效](../../knowledge/specifications/motion-system.md)、[过渡](../../knowledge/specifications/transition-system.md)。UI、动效与过渡的专门覆盖见[体系覆盖表](peer-ui-motion-transition-matrix.md)。

## Bot 回复文档引用可预览（2026-10-24）

P06、Markdown FilePathCode 与新增 BotDocumentPreview，按 [ADR108](../../knowledge/decisions/108-bot-reply-document-preview.md) 扩展既有 file:read 的可选 Bot 引用契约（A 级）。用户点击回复中的 inline code 路径或 Markdown 文件链接，在原现场打开只读抽屉；Markdown 默认正文，可看源码，其他文本按源码显示。只在点击后读取，路径本身不证明文件存在，不自动打开、弹外部程序或写文件。复用 Drawer/归焦/减少动效、MarkdownDocument/SourceViewer 与资源读取取消/重试；切 Bot 重置临时预览，刷新失败保留已有正文，关闭回原触发处，不抢草稿/阅读位置。

宿主按 workspaceId 查询真实项目根，接受已登记工作区及按既有配置顺序、Git origin 身份核对的 companion knowledge；按根名解析跨库引用，符号链接和 ../ 不得越界。前端不能提供新授权根，relativeTo 也受同一核对；不改用户/模型权限、Grant、Runtime Projection、Evidence 或 System Context。结果沿原大小/二进制检查，缺失/OS 权限不足/越界/歧义/根不可用在同一预览中明确提示并可重读。已补路径解析、边界及原读取管线用例，内容/diff 已审阅，未运行测试、构建检查或截图/交互回归；真实权限、跨库/软链接、Markdown 链接、焦点/键盘/读屏和窄窗验收继续 E13。本轮按用户授权提交并推送至现有 PR，不发布新版本；其他本地修改保留。

2026-10-25 文档预览过渡补充（C 级）：用户点击路径后，同一只读抽屉用共享 slide-inline 320 ms 入场、200 ms 退场；读取及错误只更换内部内容，不重挂抽屉。修正共享入场观察器在开发 StrictMode 清理时取消 CSS 动画的问题：只解除旧监听，后续观察同一在播动画；完成与减少动效仍清理动画、达到静态终态，不新增组件计时器。关闭继续保留原触发处归焦。已补观察器重跑/偏好降级用例但未运行，内容/diff 审阅；其他本地改动保留，未发布，真实交互验收继续 E13。


## 机器人回复中使用三点提示（2026-10-24）

P06/C137/C144、ReplyPresence/ReplyContext，C 级展示与客户端读快照交接修复。用户需简洁确认机器人仍在回复；已知运行中的普通 provider/正文/tool 阶段统一三点跳动与“正在回复”，有公开正文后也保持提示，过程沿原详情入口。普通接收回执及刷新按钮不再作为回复底部文案，回执由原输入承担；没有 Activity 不把文本或回执推成执行中。宿主 done 到正式 agent_reply 到达之间沿同一提示但三点静止，不显示“正在同步回复”；已知 done 且有 replyText 时不因内部 agent_turn 已持久化而提前移除预览。正式回复到达后替换提示，不保留旧忙态。授权、重连、正在停止、失败/停止、同步故障和重开未知状态各自保留。

读取会话不再提前清除 Activity：renderer 捕获的 read/push fence 随完整分页快照一起发布，正文和活动在同一回调更新；迟读不得清除更新的推送，旧页/未完成或失败的补页不清运行态。该 fence 仅是客户端临时排序元数据，不新增 IPC/宿主事实/权限或持久字段。复用 PeerIcon ellipsis SVG、集中 motion-dots 与现有 token 错峰，执行结束及减少动效时静态三点；不新增 keyframes/计时器，正常文字不额外流光，沿原焦点与回复 DOM 身份。补状态、done 交接及分页发布/推送竞争用例，内容/diff 已审阅，未运行测试或截图/交互回归；真实流式/断联/重开、分页补读、键盘/读屏/减少动效验证留待 E13。本轮按用户授权提交至既有 PR，不发布版本。

## 无快速通道时隐藏选择器（2026-10-24）

P35/C050、RoutingParameterFields，C 级展示收敛：按用户要求，候选未全部支持现有快速通道时，不渲染请求通道标题、下拉框或不支持说明；支持时才显示原正常/快速与角色继承选择。沿既有 modelSupportsFastMode 与候选交集，不改准入规则或自动清除保存值；宿主解析失败仍在原已保存预览中表达。档位仅剩思考强度时占满参数行，不留空列；隐藏控件不占键盘焦点，不新增动效。仅内容/diff 审阅，未运行测试或截图/交互回归，视口/能力变化与键盘验证留待 E13。本轮按用户授权提交至既有 PR，不发布版本。

## 档位参数、角色继承与通道覆盖（2026-10-24）

P35/C050，依 [ADR83 补充](../../knowledge/decisions/83-model-routing-by-role.md) 扩展可选模型分工契约（A 级）。四个档位均可设置模型、已声明的公共思考强度和正常/快速通道；角色未提供值时继承其档位，null 强度明确模型默认、false 通道明确正常，固定/自动模式未提供时使用模型默认/正常。原显式值保留，模型/模式切换不静默清除参数，失效项可见并可恢复。新增 RoutingParameterFields 复用共享 Dropdown，候选能力交集与原 OAuth 准入决定可选项；无模型、无公共强度和不支持快速通道均给原因，未假造新 Provider 能力。

主进程只校验本次修改的参数，失败保留草稿；已保存预览展示实际模型、强度与通道。共享解析、故障恢复候选、任务快照持久化/读取与 Desktop/TUI 执行保持同一参数，显式正常不会被请求旧值覆盖；已冻结任务保留原参数。沿原存储/typed IPC/Provider encoder，不新增权限、Evidence 或 Context Source。Bot 控件仅同步展示继承后的实际通道，未重写 Bot 配置。新增契约、继承/清除、能力拒绝、候选过滤、冻结持久化和执行传递用例，未运行；仅内容/diff 审阅，真实模型/订阅通道、失效保存、窄窗/键盘/读屏及完整产品验收继续 E13。其他本地修改保留，本轮按用户授权提交至既有 PR，不发布版本。

## 模型分工失效引用与列对齐（2026-10-24）

P35/C050，C 级局部展示修复。用户需辨认现有模型分工并自行修复失效选择；当前模型目录缺少已保存 ID 时，主模型、固定模型与备选显示“原模型已不可用，请重新选择”，保留原 ID，不自动替换。角色跟随关系与解析结果取宿主 modelRoutingPreview 同一份已保存配置；无法解析时提示检查上方档位/重选固定模型，加载与读取失败不冒充无模型。沿 useEditableResource 保留选择草稿、预算编辑及保存失败恢复。

角色、选择方式、档位/模型、思考强度、已保存解析、日花费上限统一六列，删除 Frost 外层旧五列覆盖。以组内实际可用宽度折成带字段标签的两列/单列，长解析换行、不挤掉预算。复用原 CascadingMenu/Dropdown 的键盘、归焦与 MotionSurface，不新增导航或动画，不改路由规则、能力、存储或权限。仅内容/diff 审阅，未运行测试、截图或交互回归；失效与重新选择、慢保存/失败、窄窗/字号/读屏留待发布 E13。

## 远程授权版本归入诊断（2026-10-24）

P39/C038，C 级展示调整：按用户要求，RemoteAccessPanel 的机器人访问权限标题移除“授权版本”；原 delegationVersion 仅在页面底部默认收起的“诊断详情”内显示。沿用 MotionDetails、原生 summary 键盘语义和共享 SVG 展开图标，展开/收起不提交配置，状态轮询继续消费原宿主快照；补中英文诊断标题及可见焦点。后台授权修订递增、策略签名比较、旧版本拒绝、权限勾选与保存链完全沿原路径，不改协议、权限或存储边界。仅内容/diff 审阅并交开发服务，未运行测试或截图/交互回归；诊断开合/轮询保持展开、键盘/减少动效及实际撤回校验留待发布 E13。

## 主 Bot 权限菜单展示层级（2026-10-24）

P06/P17、C017/C124/C179，C 级展示调整：BotAccessControl 复用既有 Dropdown 的 portal、定位、listbox 键盘/归焦与 MotionSurface，仅按需增加菜单标题、选项图标和 description 展示；说明直接消费既有 accessLevelTitle，不改模式值、权限存储、宿主校验或 expectedRevision 保存链。权限菜单局部用图标/名称/说明三列组合，对勾在右侧，16px 连续圆角，受视口宽度限制并允许文字换行/局部滚动；其他 Dropdown 消费者保留原呈现。完全访问的标题、说明、盾牌图标、对勾与入口沿现有 state-danger 警示色，普通项保持中性。共享 PeerIcon 注册 Lucide hand/shield-alert，沿既有 ISC 许可；帮我批准复用 terminal 图标。

事实源仍是 useBotAccessPolicy 的宿主读取/保存回执，加载、禁用、防重、失败与重试保持原样；图标隐藏于读屏，选项名称与说明通过 aria-describedby 关联。不改 PermissionGrant、角色职责、显式拒绝或子任务继承。内容/diff 已审阅并交开发服务，未运行测试、构建或截图/交互回归；发布 E13 需验证三模式/保存失败、真实键盘/读屏、主题/字号/窄窗与菜单避让。

## 机器人头像移除上传入口（2026-10-24）

P17/C163，C 级设置交互收敛：按用户要求移除“上传自己的图片”按钮及 BotSettingsTab 的 chooseAvatar 请求分支，清理无人使用的中英文文案键；头像区域保留预览、重新生成和既有颜色选择。重新生成仍通过原 projectAgentUpdateProfile、动作忙态/防重、失败重试和宿主 profile 回执更新，不清除现有头像，不改存储/IPC/宿主兼容能力。内容/diff 已审阅并交本地开发服务，未运行测试或截图/交互回归；重新生成成功/失败、键盘与已有图片头像的展示仍待发布 E13。

## 机器人入口圆角局部统一（2026-10-24）

P01/C126/C129、BotListShell 启动页，C 级样式调整：按用户指定，bot-row 与 bot-main-pick 从 12px 的 ui-radius-row 改用既有 16px ui-radius-panel，与回复气泡当前半径一致；保留统一连续曲线。只改这两处圆角引用，不改全局 token 或背景/边框/间距/导航/状态，现有本地修改保留。内容/diff 已审阅，交本地开发服务查看；测试及截图/交互回归留待用户明确要求或发布 E13。

## 暗色机器人列表当前项辨识（2026-10-24）

P01、BotRow/bot-list.css，C 级局部样式补修。用户需在暗色侧栏辨认正在打开的机器人；Frost 暗色 chrome-canvas 与 chrome-raised 同为 #383838，旧 is-open 用前者填充，背景与侧栏相同。仅暗色 is-open 改用 chrome-active；按用户反馈移除额外侧边标记和加亮边框，沿用原边框/阴影，仅通过背景明暗区分当前项。普通悬停/键盘浏览继续 chrome-hover，浅色样式保留。事实源仍是 openedId，无新增选择状态、导航、权限或动效；焦点/草稿/阅读位置沿既有链。内容/diff 已审阅，未运行测试或截图/交互回归；Frost/Catppuccin 暗色、悬停与已打开项同时出现、减少动效/强制颜色仍待发布 E13。

## 历史失败卡片与原回复归属（2026-10-24）

P06/C137/C144、conversationSections，C 级展示修复。用户目标：新输入的结果和报错应对应本次回复。现场持久记录显示最新输入已 post_reply 成功并保存正式回复，而截图中的 HTTP400 request_id 对应较早的 DeepSeek 请求。独立 cards 快照将未在当前消息页内的旧 agent_unavailable/agent_stopped 追加到最新回复后，造成当前失败的错觉。

卡片快照只按 cardId 或原 turnId 增补已加载的失败消息；当前页没有原消息的失败/停止卡不再合成新消息追加。分页读到原消息时仍显示原错误、时间和宿主 recoveryAction，当前真实失败仍在自己的消息位置，授权/任务决策卡沿原入口；不修改失败事实、恢复许可、交付记录或 Provider 请求。新增旧页缺席、加载历史、同轮部分回复后失败的用例，仅内容/diff 审阅，未运行测试或截图/交互回归；发布 E13 继续验证分页、当前失败及详情定位。

## Composer 模型说明按需查看（2026-10-24）

P06/P34/C128，C 级本地表达补修：移除模型控件下方随 activeSelection 出现的“本轮正在使用的模型……修改用于后续回复或新任务”段落，避免生成阶段改变输入区高度。当前回合模型仍取原 activeSelection，在模型控件既有 title/aria-label 内与已配置值、生效范围一并按需说明；设置页既有非 compact 来源行、保存/错误反馈、当前/后续模型事实与保存路径不变。仅内容/diff 审阅并交开发服务，未运行测试或截图/交互回归；悬停/读屏、生成前后高度与发布验证继续 E13。

## 机器人设置默认收起与入口状态（2026-10-24）

P01/P06/P08/P17、C127/C162，C 级本地补修。用户正常进入或切换机器人时优先看对话：既有 drawerState 的同一 localStorage 偏好键只写 tab/width，读回始终 closed、sessionId=null，并忽略旧 open/sessionId/objectiveId；手动打开沿原状态函数恢复记住的页签，主动任务/目标定位仍由当前交互指定。没有新增存储位置、运行时事实、IPC 或权限边界。

BotListShell 将已加载偏好的 workspace 归属与抽屉状态一起提交，归属不匹配时先呈现收起态，避免切换首帧沿用上个机器人的已展开面板，也避免把旧机器人的偏好写入新键。机器人设置按钮默认透明，仅 hover 或机器人档案面板实际展开且非 inspect 时高亮；按用户后续反馈，展开态涵盖概况、任务、目标、记忆和设置全部页签，不再限定 settings。键盘 focus-visible 继续可辨；此次只修正展开态表达，点击入口仍沿原设置导航。仅触及 drawerState、其既有状态用例、壳层接线与按钮样式；其他本地改动保留。

内容/diff 已审阅；更新了偏好恢复/旧版记录兼容用例，未运行测试、构建或截图/交互回归。当前交开发服务供用户查看；启动/普通切换不闪旧抽屉、手动打开/页签宽度、显式定位与焦点/静态终态仍待发布 E13，不宣称已完成实机验收。

## 模型菜单浏览位置连续性（2026-10-24）

代码实现：[5c1394b7](https://github.com/ly-ccx/Peer-Agent/commit/5c1394b7)，包含本节定位与下节选项间距修复。

P17/P34/C114，C 级本地补修：原 ResizeObserver 按每次内容高度重新判断上/下展开，浏览较短提供商时会把同一个浮层翻到触发器上方。定位收敛至 useModelSelectionPosition，复用 positionAnchoredOverlay，在每次真实打开时记录高度，后续定位以该高度作为基准；内容缩短保留打开时的最小高度，增长受视口剩余空间约束，在局部 model-selection-body 滚动。提供商入口与主浮层身份保留；关闭/重开重新测量，触发器移动、滚动与窗口 resize 仍按既有锚定规则避让边界。共享菜单层级、preventScroll 归焦、保存回执与错误恢复不变，没有新业务状态或动画计时器。

本次仅内容/diff 审阅并交开发服务热更新，未运行测试或截图/交互回归；长短列表、选中后出现强度/通道、窄窗与缩放、滚动/重开/无 ResizeObserver 及辅助技术仍待 E13，不将源码定位视为真实逐帧验收。

## 模型菜单相邻选项间距（2026-10-24）

P17/P34/C114，C 级本地样式补修：服务商菜单与模型候选列表采用 column flex 和既有 space-1（4 px）间距，分开相邻选中/悬停背景。保留原 checked/aria-selected、浏览态与键盘焦点；不通过移除选中标记修正视觉粘连，不改保存、权限或动效。仅内容/diff 审阅并交开发服务热更新，未运行测试或截图/交互回归；多项/长名/滚动/窄窗与辅助技术继续 E13。

## 档案模型保存局部反馈（2026-10-24）

P17/C114/C128/C161/C163，C 级表达修复，基线 `53eb9850`，实现提交 [6176ca67](https://github.com/ly-ccx/Peer-Agent/commit/6176ca67)。用户调整某个角色的模型/强度时，只在对应模型入口显示控件内忙态，模型设置组不插入正常“正在保存”段落；其他角色选择按钮保持亮度与位置。角色依据已有 pending policy 与受控已保存 policy 的逐角色差异判定，不新增保存真源或乐观成功。BotPolicyFields 将既有模型状态交给各 BotModelControls，组级反馈保留首次加载、失败和待恢复入口，正常保存留在当前控件。

ModelSelectionPanel 将写入锁与不可用态分开：保存锁期间提供商仍可浏览，候选列表保持原亮度；候选项 aria-disabled 并在 chooseModel 阻止写入，滑块与请求通道继续禁用，真正不可用的模型仍沿原生 disabled 表达。原共享保存锁、重复提交保护、宿主回执、失败重试/舍弃、模型/强度原子写入与刷新沿既有路径。没有改权限、IPC、存储、运行时边界或抽屉身份，T03/T05/T06 不引入新动画和计时器。

仅内容/diff 审阅并交当前开发实例热更新，供用户本地查看；未运行测试、构建或截图/交互回归。慢保存下的明暗/布局、失败后重开/重试/舍弃、键盘与跨角色阻写、投影迟到/换机器人和辅助技术仍待 E13，不宣称运行时逐帧或独立验收通过。

## 服务商设置布局局部补修（2026-10-24）

P33/C002/C013/C026，C 级；代码基线 `7b6c9972`，实现提交 [53eb9850](https://github.com/ly-ccx/Peer-Agent/commit/53eb9850)。连接信息、模型与余额区域沿设置组统一 inset，移除模型/用量的叠加横向 padding；模型展开保持 paper-sheet，仅标题悬停使用 paper-hover；模型参数、分区标题和折叠图标使用 graphite-soft。来源采用设置帮助文字色，usageTime 显示简短本地同步时间，time/title 保留原时间。修改限于 ConfiguredModelRow.tsx、provider-settings.css 和 llm-settings.css，复用既有 token，无新增主题或动效。

操作区保留测试/设置及非默认模型的设为默认，复制/删除接入既有 OverflowMenu（C030）。模型操作按钮样式限定为直接子按钮，避免覆盖共享菜单项；模型展开静态终态释放外层 overflow 并保留圆角，以容纳菜单，实际溢出待验证。M05/T03/T05 沿用既有展开、菜单层级、归焦与减少动效路径；空/加载/失败、模型/配额 props、默认标记及操作禁用条件沿原组件处理。

C013 复用 useConfirm/ConfirmProvider 给单模型删除增加确认，显示具体模型名与“删除配置、不可撤销”，仅确认 true 后交原 onDelete；取消、Escape 或关闭沿共享 false 路径返回，不调用删除。原宿主回执、删除后关闭编辑与刷新保持原路径；不新增授权事实、IPC、存储或宿主删除路径。

本次仅内容/diff 审阅，供用户在当前开发实例手动查看。未运行测试、构建或截图/交互回归；更多菜单开合/键盘/禁用、模型确认/取消/关闭与删除回执、深浅主题、字号/窄窗、读屏与完整发布验收继续 E13。不是独立复核，也不升级已有状态的验收结论。

## PR214/215 汇合验证（2026-10-24）

本次按用户明确要求提前本地测试。C031/Overlay、C114/C128 模型菜单、C212 档案、C214/MotionSurface 和 C215/MotionDetails 接线已补修：按真实打开/对象代次释放入场 fill，保存回读不重播；保留 busy 防重、失败恢复和锚点定位；退出保留终点并有界收尾。快照等值提前返回不跳过选中/高亮合法性核对，头像按实际资源变化读取。

Quick Chat 独立菜单补上既有关闭事件向宿主的转发，隐藏即清旧 DOM，再开接新状态；B 级窗口事件接线，无新增 channel/payload 或能力边界。

本地专项通过 12 设置分区、5 抽屉 tab、菜单 Escape/外点/快速重开、草稿/焦点、push/cover/减少动效，以及设置/composer 两处延迟成功与失败保存。每种保存观测 1100ms，包含回执后抽屉和浮层连续性；真实错误反馈可调整内容高度。详见[验证记录](../../playbook/v0.1.0/surface-motion-merge-validation.md)。本节只升级列明用例；以下历史 S/V 和未运行说明按对应批次理解，未覆盖的状态、IME/原生窗口/读屏和安装版继续 E13。

## 菜单、浮层、抽屉与设置过渡全量源码复核（2026-10-24）

E16/E17-F5，P1（草稿保存恢复沿 E02/E08 的关键链路优先）；**源码实现/内容审阅完成，候选验证待 E13**。代码基线 040a3e1b，知识基线 e4184b8；本批代码 [59451598](https://github.com/ly-ccx/Peer-Agent/commit/59451598dc513e0702bbacc961c1b366f73efbe3)；只在既有两仓隔离分支交付。逐源清单和边界见[实施记录](../../playbook/v0.1.0/surface-motion-sweep.md)，逐家族语义见[体系覆盖表](peer-ui-motion-transition-matrix.md#菜单浮层抽屉与设置过渡复核2026-10-24)。

| 覆盖入口 | 当前实现/补齐 | 保留缺口与任务 |
|---|---|---|
| P04/P20/P21/P27/P34 · 应用/侧栏/页首/模型/配色/补全/查找菜单 | C214 承接 21 模块的 25 处轻层；关闭即停交互，视觉收尾不决定选择/导航；锚点预览随实际来源更新 | P1 E16/E17-F5 已实现；开关/子层/快速反向、ref/归焦/IME/读位/窄窗待 E13 |
| P01–P03/P05/P08–P18/P24/P25/P36/P40/P43–P46 · 模态/抽屉 | 逐个盘点 Overlay/Drawer 挂载及内部关闭路径；补按钮绕过，档案 push/cover 与 rail 沿原身份；选区草稿保存成功后才退场，失败不藏编辑现场 | 保存期间新编辑/失败/旧代次、nested/anchor 移除/无事件/API 异常和跨窗口待 E13 |
| P17/P28–P41/P45/P46 · 设置/配置/详情折叠 | 设置每分区只一次 fade；目录不逐卡级联；C215 承接 13 模块 17 处原生折叠，原生语义与受控值保留 | 字号/焦点/嵌套/溢出与动态高度、保存未知/dirty 离开、减少动效待 E13 |
| P55–P78 · 原生/远程/终端/兼容 | 系统 select/dialog/context menu、终端与远程原生/行内面明确登记静态或宿主负责 | 原生退出不为动画延迟；不跨宿主导入 renderer CSS。真实宿主/辅助技术验证仍 E11/E13 |

本批新增 C214/C215，实际 Desktop 非测试 TSX **215**；数量是源码登记。新增 closePreparation 仅为 UI 关闭前保存/校验，不新增协议、IPC、权限、Evidence、持久化或 System Context 边界。四个关闭准备边界测试已写未运行；没有测试、构建/类型/架构/IPC、截图或交互回归，不是独立评审或发布验收。

## 回复进展与设置刷新补修（2026-10-24）

E16/E17-F4，P1，P04/C122：设置应用菜单补共享 rise 入场与 fast 淡出，关闭立即 inert/aria-hidden，视觉保留经 watchVisualMotion 收尾，重开撤销旧收尾；原导航/关闭/归焦不等待动画，焦点使用 preventScroll。reduce/隐藏/API 缺失静态完成，无自建业务计时器。仅内容/diff 审阅，真实开关/快速反向/偏好/事件缺失与读屏待 E13。

E07/E17-F3，P1，P06/C138/C144：回复身份头像用 32 px 共享间距 token、名称用 14 px 正文字号和主文字色，身份行后留 8 px。零高度别名锚点不再参与 flex gap，空正文载体不占位；原 ID、连续 DOM 与定位入口保留。内容/diff 已审阅，多别名/无正文失败/长名/200%/引用定位与阅读锚点待 E13。

E08-F2，P1，P06/P17/P34：首次补修遗漏主动保存，模型保存仍向对话布局插字。现移除 C137 外层反馈，C128/C114 接控件内忙态、可重开的失败入口与浮层内恢复；C161/C163 把抽屉反馈归入模型组；C203 合并保存失败与 pending 的重复重试。仅反馈位置/表达变化，原配置和保存事实不变；慢保存、保存失败后关开、首次读取失败、窄窗与读屏等待 E13，不标已验收。

E08/E11-F1，P0，P06/P17/P34/P58/P64/C159：TUI 角色路由投影补原声明的强度列表/支持标志/默认值，修复 `max` 误拒绝。现场实际执行权在旧终端包，桌面重试返回 `HOST_OFFLINE`，现给宿主接管指引；本地校验与服务端拒绝分开，不更改模型配置或绕过租约。B 级适配已审阅，声明/未知/真不支持、跨宿主和恢复测试待 E13。

E04/E08-F1，P1；C137/C144/C152/C154/C203，P06/P13/P17/P34。删除 15 秒覆盖阶段的提示；公开正文承接进展，无正文投影真实活动，只有接收回执不显示思考；权限/恢复/停止/失败不混淆，未知状态只重读。对话不再接收设置加载小字，设置现场只首次读取显示加载，后台重读不变几何；真实读写失败/保存/无模型/待重试保留。已知宿主强度拒绝直接说明处理位置，原诊断保留详情。

当前实现与内容/diff 已审阅；现场只读确认当前失败卡/详情/模型菜单，截图中的长等待未重演，未发送模型请求。新增边界测试与产品脚本待 E13；真实阶段流转、截图返回瞬间、读屏/reduce/跨窗口仍 V。详见[本轮记录](../../playbook/v0.1.0/reply-status-feedback-20261024.md)。

## 全 PR 合并与模型强度覆盖（2026-10-24）

本轮范围、最终来源及真实合并状态见[交接记录](../../playbook/v0.1.0/experience-ui-motion-transitions.md#全部-pr-汇合与模型强度补齐2026-10-24)。全局模型分工补齐 role 的独立 reasoningEffort：tier/fixed/auto 均可设置/清除，主进程校验及已保存预览、默认与失效值明确；单模型不再整表禁用；实际能力声明/候选交集决定可选项。恢复候选也须满足显式强度，已冻结任务保持原快照。A/B 约束先写 ADR83 与 SDK 边界规范，非 Renderer 自造配置事实。E02/E04 另修 unknown 回执提前关闭问题卡片：只有 canonical/received 收起，保留原输入身份与问题关联，重试核对持久去重。

PR204 合入后新增 C212 档案分隔条，复用共享手势及取消/卸载清理；框架保留 interaction layer，隐藏时 inert。PR206 引用回显/Markdown 与 E11 卡片焦点、E02 草稿合并；原 PR201 流式撤回补入 SDK 正式事件。当前 Desktop 213、TUI 13 个非测试 TSX，不按数量宣告符合率。CI 结果与实机/发布覆盖按交接分别登记，其余 V 不批量关闭。

## 基础交互实机点查（2026-10-24）

用户明确授权提前点查；代码 `a0ae1a33` / [集成 PR213](https://github.com/ly-ccx/Peer-Agent/pull/213)。修复 C137 同级消息列表/输入框重复 key 导致的叠影，以及 C127→C064 新建自动化误入经典聊天草稿；沿原 renderer 组件与宿主 API，无权限/Evidence/存储边界变化。路径和限制见[点查记录](../../playbook/v0.1.0/experience-ui-motion-transitions.md#用户授权的基础交互点查2026-10-24)。

| 覆盖对象 | 本次实际确认 | 保留责任 |
|---|---|---|
| P01/P04/P06；C001/C127/C137/C138 | 首屏打开同一机器人、页面往返与正常开发窗口重载后重开，无错误页/重复列表；搜索无结果再清空；草稿与阅读模式保留，单个回最新可用 | 多机器人、发送/未知回执/大历史/崩溃页恢复仍 V |
| P03/P05/P08–P11/P14–P17 | 新建名称输入后退出；需要你/历史开关；五标签、任务详情/Evidence 关闭返回、记忆编辑舍弃、模型/权限菜单 Escape | 未创建机器人，未处理原待办/取消任务/写记忆/改权限或模型；真实动作、来源失败及跨窗口仍 V |
| P28–P41（页面入口） | 12 个设置分区逐一打开；个性化 dirty 导航继续编辑后草稿保留，显式舍弃后原保存值不变；设置返回对话正常 | 保存失败/并发/深链/辅助技术与真实通知仍 V |
| P42–P46（页面入口）；C064 | Skills 市场/已安装、MCP 标签与新增取消；自动化顶部和空态新建进入现有编辑器，舍弃返回 | 未安装技能/连接 MCP/创建或运行自动化；未知写入/冲突/真实送达仍 V |

针对性检查三项通过：浏览器帧 API receiver、真实对话树同级身份、经典自动化入口兼容。实施者自查，无独立评审；未把所有状态或 211 个模块标通过。下文“未运行”保留原交付时点，发布全量验证继续 E13。

## 本轮落地：E15–E17（2026-10-24）

代码 `7f38f121c7bff5859e54ea98b25d315e07ad3cc8`；[PR212](https://github.com/ly-ccx/Peer-Agent/pull/212)（draft，叠加 PR211）、[实施交接](../../playbook/v0.1.0/experience-ui-motion-transitions.md)。**本批消费者实现已审阅，候选验证待发布**。起点 `ec1de36b01d844497ea9ad663bc2e2b03bcfa0d9`，知识父提交 `572f153f3b3bd68b2e1f0a6fd0111b943f9f3b96`；两仓分支 `codex/experience-ui-motion-transitions`。只提交隔离分支的本批文件，未混入主工作区 dirty，也未合并 GitHub PR。

| 工作包 / 范围 | 当前实现与事实来源 | 发布前仍须取证 |
|---|---|---|
| E15 · 能力/Skills/MCP | C210 共享 tabs/radio、roving/方向/RTL/IME/真实 panel，昂贵页显式激活；reader 区分失败/未知数量与真空、保快照/重读；逐项动作同步锁、真实回执更新；MCP 敏感编辑留当前表单并接 dirty 离开，nested Switch 键盘不激活卡片 | 网络/部分写入/未知/外部配置与实际 scope、读屏/长名/200%/触控；不新增事务/幂等协议，连接信息不代表授权成功 |
| E15/E17 · 文件创建与远程角色 | C211 复用 IME，确认 Enter 直到 keyup；失焦不创建/不丢名称，显式确认/取消、busy/失败/重名留现场，原 scope 身份隔离迟到，确认时仅原输入仍持焦点才交回筛选；Gateway 原生控件字体/几何/焦点角色适配、强制颜色/粗指针 | 完整 WAI tree 键盘仍 V；项目切换不新增跨项目持久草稿。远程仍是独立宿主的既有 palette 适配，视觉/对比度/软键盘待验 |
| E16 · G11 粒子 | motionEnvironment 在采样前和执行前短路；AbortSignal 中止捕获，隐藏/偏好变化停帧；捕获失败不替代真实来源，像素可用后才遮盖源；清理幂等，回到前台不重播旧粉碎 | 真实 canvas/CSP/解码/API 失效、隐藏中断/卸载/重复 active；真实签收/验收仍来自原事实，粉碎增强继续 E14 |
| E16/E17 · G12 与共享收尾 | visualMotion 统一静态、API 缺失/ready/finished 拒绝、无结束事件的有界 fallback；问题已解决由 props 决定，关闭只改 footprint；只在原卡拥有焦点时交本地 composer。Overlay/presence/disclosure/档案/FLIP/塌缩接同一清理，反向取消旧收尾 | 快速反向、StrictMode/卸载/晚 promise、消失 trigger、嵌套与实际焦点；WorkStream 跨列 remount 的焦点保持未修成保 DOM，不据此标通过 |
| E16/E17 · 显示与决定 | 头像共享 observer/偏好，指针 gaze 静态短路；思考球随隐藏/减少动效暂停。typewriter 静态/后台直接交出已收到文本，停止 rAF；经典授权点击立即交原回调，同帧防重，无动画决定许可 | 正文/思考/工具交接顺序与取消的最终候选对照；授权仍原 host grant/receipt，未知不重放。其余 CSS 循环与未触及消费者继续各行 V |

流式显示泵的文本批次为 B 级影响：只交出已收到文本并保留顺序，不新增请求/合成正文；其余是 C 级表达。没有新增协议、IPC、存储、权限、Evidence、触发器或 Context Source。新增 C210/ChoiceStrip、C211/FileEntryInput，实际 Desktop 非测试 TSX **211**、TUI **13**。只做内容/diff 自审；边界用例已补写/调整但均未运行，测试、build/type/architecture/IPC、截图及交互回归留到 E13 最终合并候选。不是独立评审或发布 Pass。

UI 映射 U01/U03/U05–U12/U14–U16；动效 M01–M06/M08/M12/M14/M15/M18；过渡 T01/T02/T04–T09。覆盖下表对应 P/C 行和 §6 seam；G11/G12 标为“实现已审阅，候选验证待发布”，不把 211 个模块或所有三体系行批量标达标。

本地联调补修（2026-10-24）：用户点击机器人触发 `Illegal invocation`。代码 `ed0f81b4` / [集成 PR213](https://github.com/ly-ccx/Peer-Agent/pull/213) 已将 E05 `useConversationWindow` 的 request/cancel 包装为显式 `Window` 调用，保留原同帧调度、阅读意图与取消策略。C 级 UI 接线；新增真实 hook+有 receiver 约束的用例，未运行。仅确认重启该开发实例后可打开同一机器人、历史与输入框可见；未发消息或操作原任务，不等于全量回归。崩溃页原重载未恢复，采用重启恢复，reload 机制仍待 E12/E13 核对。

## 前一批落地：E11–E12（2026-10-24）

代码 `ec1de36b01d844497ea9ad663bc2e2b03bcfa0d9`；[PR211](https://github.com/ly-ccx/Peer-Agent/pull/211)（draft，叠加 PR210）、[实施交接](../../playbook/v0.1.0/experience-entry-recovery.md)。**当前路径实现已审阅，候选验证待发布**。在 E09–E10 上叠加，真实 merge 保留 PR198 `86eb3fbb` 的原提交；未合并 GitHub PR，未混入 PR206 的 Markdown/System Context 或主工作区未提交代码。

| 工作包 / 范围 | 当前实现与事实来源 | 发布前仍须取证 |
|---|---|---|
| E11 · TUI/经典 | PR198 Enter/LF/kpenter、失败正文/诊断与卸载；本批补 Tab 进入卡片焦点、方向/Enter 选择、Esc 回编辑，按原卡 ID 保焦点；真实 host 决定 action。client.close 先确认 shared recovery 的草稿落盘，再关闭轮询/卸载/释放 host；失败留原编辑器，退出仍保证 host drain | 终端/IME 信号、按住/释放/重复 Enter、旧卡消失、自由回答、失败保存与退出重开、客户端不授予执行；终端 sticky/滚动行为不以源码替代验收 |
| E11 · 远程 | 显式查看/发消息范围不变；composition/229，Enter 换行、Ctrl/⌘Enter 发；按 bot/session 保存正文与未确认 envelope；原 requestId+ok+received 才确认。任务先显示 loading/错误/重读，关闭/切换/退出使旧响应失效并归焦；传统任务 device/workspace 保选择且晚 JSON 不跨退出 | 软键盘/真实 IME/触控/读屏、离线/撤权/未知/晚回执；页面重载仍不承诺草稿，远程不新增附件/批准/执行 |
| E11 · CLI/ACP/原生入口 | CLI 参数/text/json/退出码/SIGINT 与 ACP 结构化 permission/updates 沿原 Runtime，补交接对照；托盘与通知沿用既有事实与窗口 seam | 真实终端/多窗口/安装与更新/读屏行为仍 V；没有重写未触及入口，也未把机器协议当图形 UI |
| E12 · 启动 G10 | 删除 2200ms 的 minHold gate，session 真实就绪即进入壳层；复用 reader 的 loading/error/reload，初读失败可重读、刷新失败保旧壳层；可选目录预取不挡可用，也不接迟到结果 | 冷启/真实磁盘与错误/重试/窗口关闭、减少动效静态终态；没有实测启动耗时 |
| E12 · 大历史 | Desktop 最近追读最多 4 页，未接上保消息/旧游标并显式继续，期间卡片事实继续读；TUI 不递归 stat 全历史，50 条公共索引页、同目标请求合并/关闭后不发布；远程一页/ID 去重/显式缺口，加载更早保锚点，返回 bot 恢复会话读位 | 大突发/跨多批/读取失败/游标不前进/切换与用户手势；索引冷暖、长历史耗时/内存与真实终端滚动仍 E13 |
| E12 · 恢复与备份 | 原 recovery admission、checkpoint、public index 与 portable seal 继续决定可恢复性；unknown 保留原输入/任务身份，不自动重发/执行重放，诊断显示原结构化恢复事实 | 最终候选安装包重启/未知副作用/损坏索引/内容证明/备份迁移对照；本批未执行迁移、恢复或个人数据操作 |

覆盖 P01/P06/P56–P77、C001/C008/C137/C138 及 §6 对应 TS/MJS seam；Desktop 非测试 TSX **209**、TUI **13**，本批无新增 TSX。UI/动效/过渡映射见 U05/U06/U10/U11/U12/U15/U16、M09/M13、T01/T06/T08/T10。G10 当前实现已审阅；G11/G12 仍待 E16/E17。只做内容/diff 自审；用例已补写但未运行，无构建/类型/架构/IPC、截图或交互回归，不是独立评审或发布 Pass。

## 前一批落地：E09–E10（2026-10-23）

代码 `df25f859b71025a2173096d6a0bdda0c1fdfa4ee`；[PR210](https://github.com/ly-ccx/Peer-Agent/pull/210)（draft，基于 PR209）、[实施交接](../../playbook/v0.1.0/experience-previews-controls.md)。**当前路径实现已审阅，候选验证待发布**。本批 C 级 renderer/TUI 表达/i18n 增量，沿既有读取与写入契约；原主工作区未提交改动未进入交付。

| 工作包 / 范围 | 当前实现与事实来源 | 发布前仍须取证 |
|---|---|---|
| E09 · 附件与图片 G08 | BotAttachments 图片含路径来源进入同一灯箱，文本只读、未支持明确元信息；经典缩略图失败可继续进灯箱。ImageLightbox 区分读取/解码失败与加载，手动清缓存重读，复制/打开读真实回执；只给绝对路径显示路径动作 | 超限/不可读/解码失败/晚图/移除归焦/原尺寸/关闭返回；OS clipboard/openPath，真实 IME 与辅助技术 |
| E09 · 引用与预览 | QuoteChip 按原消息 ID 定位；ReplyAnchors 同消费者。每批最多 4 页，失败保引用并可继续；新手势取消迟到定位。Workbench 文本/图片/diff 分别有身份与读回执，失败保旧预览且明确过时；HTML 原 sandbox 不变 | 缺文件/旧消息/旧读取/分页取消/路径失效/局部阅读；既有产物 openPath 与 Evidence 分别到达，不由预览制造核验 |
| E09 · Evidence | TaskVerification、SessionDetail、目标 observation、Automation RunReceipt 接 EvidencePreview；来源元数据每请求至多 100 条，可继续显示；明细按 ref 受控读取、重新读取，metadata_only/not_found/unavailable 分开 | 来源/正文缺失、截断/权限/历史 attempt、嵌套关闭与归焦、artifact 与 Evidence 的事实边界 |
| E10 · 记忆 G09 | 读取错误与真空分开，失败保旧快照；逐记录及 switches/export 独立同步锁、真实写回执与刷新分开。来源/trust/范围保留；会话编辑可恢复；按宿主修订语义保存后关闭旧记录编辑；导出真实路径可显示，原生取消独立表达 | 冲突/撤回/恢复/修订新 ID、读取/写入/刷新失败、导出取消/打开失败、外部变化/切换/200%/归焦；无新增记忆权限 |
| E10 · 目标/自动化 | 目标逐对象写锁、会话草稿、expectedVersion、失败重读；来源/触发/预算/暂停/观察 Evidence 可查。自动化列表/编辑/详情/运行独立读状态，失败保内容，未知先重读，不自动重放；冲突显式核对当前版本；提案同帧锁且保用户展开意图 | 版本冲突/失效/未知创建/取消/运行重试、静音与真实送达；后台只刷新事实，不抢焦点/滚动或反复播报普通读取 |
| E10 · TUI 只读入口 | 同工作区 memory/objectives 读失败保上次快照，初次失败不显示真空，目标读实际 outcome；可重开命令恢复，不虚构编辑入口 | 真终端/宿主异常/来源范围、返回与读位；多入口完整适配仍 E11 |

新增 C207–C209；实际 Desktop 非测试 TSX **209**、TUI **13**。resource reader/action、会话编辑及 automation 生命周期下沉至 TS/hook，未新增协议、IPC、持久路径、许可、触发器、Evidence 或 Context Source。G08/G09 的上述实现已审阅；G10–G12 继续 E16/E17，未触及的历史入口保持各自 V。补写恢复 kernel 用例但**均未运行**，无构建/类型/架构/IPC、截图或交互回归；这不是独立评审或发布 Pass。

## 前一批落地：E07–E08（2026-10-23）

代码 `815ab1363143788aab3c672e850db96cb7685e45`；[PR209](https://github.com/ly-ccx/Peer-Agent/pull/209)（draft）、[实施交接](../../playbook/v0.1.0/experience-settings-closure.md)。**实现已审阅，候选验证待发布**。本轮基于 E05–E06 `2a0ee98b`，以保留原提交身份的分支 merge 复用 PR197 `21c3f424` 和 PR200 `132a0e47`，没有合并 GitHub PR 或纳入主工作区 dirty。自身增量为 C 级 renderer/i18n；PR197 的协议/runtime 扩展仍归原依赖评审。

| 工作包 / 范围 | 当前实现与事实来源 | 发布前仍须取证 |
|---|---|---|
| E07 · token/共享部件 | tokens 补普通/紧凑控件高度与焦点语义；复用 Frost 色/space/字号/曲率。SettingsRow、FormFeedback、统一按钮/输入与设置/模型/新建消费者落地；模型样式独立，专属 keyframes 改共享 motion，强制颜色/实色/减少透明度兜底 | 深浅/注册主题/200%/长名/窄容器、对比度与真实目标尺寸；没有以共享 CSS 修改宣告全产品通过 |
| E08 · 新建 | 复用名称优先布局；名称规范化提示、字段错误关联、IME、单次提交。失败保名称，取消目录选择不清名称；抛错标“未确认建成”，先查列表，不自动重发 | 无效/保留名/目录取消、受管同名、创建已确认但列表读失败、未知/部分宿主写入；未新增创建幂等协议 |
| E08 · 模型 | 浏览服务商只浏览，模型/强度/通道选中取受控值；共享层级/IME/roving。宿主 profile/role projection 为已保存配置，当前运行快照另行展示；失败请求按 workspace 保留，手动重试只应用原编辑字段，保留较新无关角色/范围 | 继承/固定/档位/范围变化、凭据失效/旧读取/换机器人、真实本轮与下轮一致；经典入口的事实与多窗口边界另取证 |
| E08 · 保存/离开 G04 | shared editableResource 区分 saved/draft/loading/saving/error/stale；旧读取不盖新编辑，写回执才更新 saved，失败保留/重试。个性化/Git/通用/模型分工/视觉兜底与机器人名称、策略动作消费；设置分区/返回/全局页面及深链离开受 guard 控制 | 保存失败、规范化回执、并发输入/远端变化、保存并离开/舍弃/继续、焦点与旧导航；会话内草稿不是进程重启持久化 |
| E08 · 连接/目录/模型设置 | 敏感连接字段不进共享草稿 cache；编辑/目录/模型设置的 dirty 与忙碌在原现场处理，Overlay 先处理离开再退场。目录不因父 render 清选择；手动添加保留原模型，新连接首个手动模型确认后关闭；真实导入完成即收尾，不固定等 420ms | OAuth/Key/目录读取/部分导入/回滚失败、外部关闭/OS、模型元数据与多窗口；现有多项宿主写入仍非新原子事务 |

新增 C203–C206 四个 TSX 文件；复用 C114/PR197 后实际 Desktop 非测试 TSX 206 个，与目录 C001–C206 一致，TUI 仍 13。主矩阵旧版本与前批记录保持历史原义。只做内容/diff 审阅，测试虽已编写/调整但未运行；没有构建/类型/架构/IPC 检查、截图/交互回归、安装或重启。

## 前一批落地：E05–E06（2026-10-23）

代码 `2a0ee98be84344b8ae6499ee48b6d25b281afa32`，父提交 `b64337f3329539ac2fcc2a16220b62842cdf1ae0`；[代码 PR208](https://github.com/ly-ccx/Peer-Agent/pull/208)（draft，依赖 PR207）、[实施交接](../../playbook/v0.1.0/experience-navigation-layers.md)。状态：**实现已审阅，候选验证待发布**。本次是上一批实现的后续独立提交，没有合入主工作区 dirty 或其他在途功能代码。

| 工作包 / 差异 | 当前实现与控制 | 发布前仍须取证 |
|---|---|---|
| E05 · 主 Bot | 共享 follow policy 区分用户滚动和布局事件；主动上滚/定位停止跟随，只有主动到底或“回到最新”恢复。按 workspace 保存有界会话内 ID/几何锚点，最多 40 份、每份 160 条测量；旧页每次最多查 4 页，可继续/回最新，手势或新定位使旧恢复失效 | 新回复/图片/代码展开/虚拟重测/向前分页、换机器人返回、锚点缺失/读取失败、用户中断恢复、读屏与设备输入；不保证进程重启后的阅读位置 |
| E05 · 经典现场/查找 | 已有快照实际参与返回定位，优先真实 turn ID；compaction 不再强制恢复跟随。页内查找只在用户查询/上一条/下一条时滚动，后台重算只更新高亮；减少动效不 smooth。ChatSurface 的新逻辑放 hook/状态 seam，文件净减 | 压缩删除原 turn 的回退、各虚拟窗口尺寸、查找仅覆盖已渲染内容的既有限制；不是新全文索引或持久阅读仓 |
| E06 · 层级/焦点 | Overlay/Drawer、push 档案、Dropdown/CascadingMenu/OverflowMenu、查找、tooltip 共用表达层 layer ownership；逻辑父子覆盖 portal/先子后父挂载。最上层处理 Escape、一次外点只关闭一层；模态隔离背景、约束 Tab/focusin，同时允许自有 portal。关闭恢复触发者或仍合法的相邻/父上下文，外点保留新焦点 | 多层/空层/触发者消失、异步数据与关闭竞态、真正 Electron 窗口/guest、辅助技术；共享基础已改不代表每个消费者都验收通过 |
| E06 · G05 | 能力/Workbench/档案/资源 tabs 补齐 roving、方向键/Home/End、panel 关联；昂贵视图方向键只移焦点，Enter/Space/点击再激活。资源标签关闭回相邻目标；隐藏内容 inert。Dropdown 本地/远程选项过滤按 radio 表达 | RTL、多实例、最后一个标签/异步关闭、禁用项、焦点与选中分离、guest 仍保持同 key/DOM 身份 |
| E06 · G06 | 两侧分割条共享 capture/rAF/真实指针屏障；up 提交，Escape/cancel/blur/lostcapture/卸载撤销；清 cursor/userSelect/监听/帧/屏障，右侧还原最大化和自动收栏预览。键盘值范围与双击复原；档案分段手势取消并拦后续 click | 跨 webview/iframe、失焦/卸载/重复结束/多指、窄窗和键盘复原；不代替 PR204 档案宽度新功能的集成 |
| E06 · G07 | Tooltip Escape、hover 保持/跨间隙宽限、原 describedby 合并、锚点隐藏/移除关闭；不夺焦点。SettingsDisclosure 收起前记录并交回触发者，立即 inert 隐藏控件 | 键盘/鼠标切换、缩放/边界、原描述与读屏、反向关闭、系统静态偏好 |

只涉及 renderer 表达与 i18n，C 级；没有改变 Provider、IPC、协议、存储、许可、Evidence、签收或运行实例。未新增 TSX 模块；TS/hook seam 登记在 §6。TUI/远程及原生跨窗口适配继续归 E11，E08 dirty 离开、G08–G12 的其他差异仍按原工作包。测试用例已编写但未运行，未进行构建/类型/架构/IPC 检查、截图或交互回归。

## 前一批落地：E02–E04 P0（2026-10-23）

代码提交：`b64337f3329539ac2fcc2a16220b62842cdf1ae0`（分支 `codex/experience-p0-input-decisions`）；[实施交接](../../playbook/v0.1.0/experience-p0-input-decisions.md)。状态为**实现已审阅，候选验证待发布**。只做内容/diff 审阅，未运行测试、构建、类型/架构/IPC 检查、截图或交互回归。

| 工作包 / 差异 | 已实现与事实来源 | 覆盖行 / 仍待发布核对 |
|---|---|---|
| E02 · G01 | BotComposer 受控正文/quote/附件进入本机 draft store；完整 pending envelope 落盘后才提交；真实 input/public user_input 才确认；切换与重开恢复但不自动重发 | P06、C136/C137/C155/C202；跨 bot/重开、附件读入和写失败、磁盘冲突/损坏、确认落盘失败 |
| E02 · G02 | 已退役 Quick Chat 恢复入口，历史记录留作兼容 | P26、C035；旧验证记录供追溯 |
| E02 · G03 | TUI project client 接同一恢复 kernel/store；原生 textarea 恢复，消费实际队列 receipt；`/retry-input <id>`、`/save-draft` | P58/P65、TUI ProjectApp/InputRecoveryStatus；真实终端退出/重开、失败/未知和非宿主 |
| E03 | Desktop 共享 composition guard 保护 Enter/Escape/方向/退格、229/Process 与 keyup；补全 Escape 仅关闭当前候选并保留正文；菜单/浮层/全局快捷键先让给 IME。TUI 复用 Enter press/repeat/release、LF/kpenter seam，仅消费宿主实际提供的 composition 信号 | P06/P21/P58/P66；C012/C017/C030/C031/C079/C136；各 OS/IME 事件序列、候选→第二次 Enter、Shift+Enter，不能宣称所有终端 IME 已支持 |
| E04 | CardView 不再以 generic ok 设置 done；真实 approval 绑定 workspace/approvalId，普通提交回读当前卡；新宿主投影优先于旧局部回执。approval/plan/result/completion 卡不再被旧 presentation resolution 覆盖；TUI cancel 持久为 cancelled 且不给执行许可；未知历史核验不写失败 | P05/P07/P12/P17/P22/P24/P59/P61；C134/C142/C170；列表/原卡/详情对照、过期/撤权/迟到、核验≠签收≠Git交回仍待候选取证 |

30 秒仅结束输入回执的界面等待，进入送达未确认；不判定宿主失败、取消或重发。保存失败阻止新发送、保留本机内容；并发草稿冲突不覆盖另一窗口，提示复制保留后重开。只保证已成功落盘的数据；硬退出前未完成的 IPC 写入/文件读入不承诺恢复。孤立附件 blob 不自动删除，空间维护后置。

原矩阵固定源码 `cb2f5695` 的 201 TSX/348 声明保留为历史覆盖基线。本轮独立实施父提交为 `7f900bdb24345f32f755aed622511539ec42c1c3`（RC26 + 已授权规范指令提交），没有复制本地主工作区或在途 PR 的代码。该父提交少 PR197 的 ModelSelectionPanel；新增 C202/InputRecoveryNotice 后，实际分支 Desktop 为 201 个非测试 TSX，矩阵目录累计 C001–C202；TUI 新增 InputRecoveryStatus 后为 13 个。ModelSelectionPanel 等在途模块保留登记，不误称已集成。模型面板 PR197、TUI PR198/206、Goal 契约 PR203 的最终 head 合并对照归 E01/E11/E13。

## 1. 覆盖边界和证据口径

原始登记源码固定为代码仓 `cb2f5695ea164fec7a291570c27c640217c98f1b`，是本地组合，**不是已发布候选**。排除工作区未提交 CSS、AGENTS 和其他任务文件。远端发布/在途精确 head 的区别沿用[改造计划 §2–3](peer-product-renovation-plan.md)，本表不声明又产生了新发布。PR198 最新 head 不在原始登记源码中；后续 E11/E12 的精确接入见首页历史回执。

原始固定源码登记 Desktop renderer 全部 **201 个非测试 TSX 模块**，包含 **348 个具名函数/导出声明**（包括内部子组件、图标、Provider、包装与启动装配，不能说成 348 个独立页面）。每个模块均在 §5 有独立行，同文件子组件随该行登记；其异步、焦点、布局依赖的 TS/MJS/CSS seam 在 §3、§6 和体系覆盖表另列。另登记 TUI 全部非测试 TSX、CLI/ACP、Gateway 两套网页、托盘/通知/窗口等原生入口。

“整个产品”指现有客户端及现有可达/兼容/隐藏实现，不把规划中的团队、市场新能力、远程批准、远程附件列成已存在页面。已有 Skills 市场入口属于现有能力；“机器人模板市场”仍是未来范围。测试夹具、截图脚本和历史 Demo 不是生产页面。

| 标记 | 含义 | 不能推导 |
|---|---|---|
| S | 静态源码看到了相应分支/调用/共享接口 | 不等于交互、像素或辅助技术已通过 |
| G01–G12 | §3 指定的源码可确认差异/恢复风险 | 不等于已复现实机事故或判定缺陷严重度 |
| V | 需要在发布候选核对；行内写明具体边缘 | 不能标 Pass，也不能当作确定缺陷 |
| N/A | 对组件语义不适用，并由状态模板解释 | 不能用来跳过适用状态 |
| 隐藏/装配/兼容 | 保留登记，但不算默认公开入口 | 不代表默认用户会看到 |

P0/P1/P2 是**改造排程**，不是 bug 严重度；发布门槛沿用现有规则。凡表内 V 项都由 E13 在该项进入发布范围时取得证据，工作包只列改造责任，不表示本轮已执行。

## 2. 状态模板：每行都适用，不靠只画默认态交付

基础状态：N 默认、H hover、P pressed、F focus-visible、S selected/checked、D disabled/unavailable、B busy/submitting、Ø empty、L loading、X error、T stale/expired/outcome-unknown、R recovery/retry。`T` 不与过渡编号 T01–T10 混用。

| 模板 | 必须评估的状态与行为 | 不适用项 |
|---|---|---|
| A 动作 | N/H/P/F/D/B/X/R；危险动作的确认、取消及副作用未知 | 无选值的按钮 S；无取数的按钮 Ø/L/T，若异步则补入 |
| F 编辑/配置 | N/H/P/F/D/B/L/X/T/R；编辑/dirty/invalid/保存/还原/离开未保存；IME；有选值则 S | 非集合 Ø；不支持的操作不虚构按钮 |
| Q 列表/搜索/选择 | N/H/P/F/S/D/B/Ø/L/X/T/R；键盘、筛选无结果、分页、选中对象消失 | 单纯容器自身 H/P/F，由其行/控件承接 |
| I 委托输入 | N/H/P/F/D/B/Ø/L/X/T/R；composition、引用/附件、排队、接收回执、未知去重、草稿恢复、停止与取消区别 | 输入框自身 S；模型选择等子控件另用 Q/F |
| V 阅读/进程/结果 | N/Ø/L/X/T/R；跟随/历史/定位/晚加载、流式/停止/核验/部分结果；内含动作适用 A | 纯正文 H/P/F/S/D/B；读屏状态不能每 token 广播 |
| O 浮层/窗口 | N/L/X/T/R；打开/关闭/反向/嵌套/背景刷新/卸载；按语义决定 modal；焦点进出、Escape、窄窗、减少动效 | 遮罩自身 S/D/B；内部控件单独采用模板 |
| G 手势/几何 | N/H/P/F/S/D/X/R；死区、capture、越界、取消/失焦/卸载、键盘替代、复原 | 纯手势 Ø/L/B/T；若保存布局异步则补 B/X/T/R |
| R 只读显示/图标 | N；数据读取时补 Ø/L/X/T/R；信息层级/长值/主题/放大 | 纯装饰 H/P/F/S/D/B；装饰图标 aria-hidden，交互由外层命名 |
| H 宿主/装配 | bootstrap、连接、权限不可用、租约、恢复、关闭、错误；保留静态入口与真实事实 | 无独立界面者 H/P/F/S 为 N/A；消费者负责动作状态 |

矩阵的“源码已有”只列实际看到的机制；模板中其余适用状态默认 **V**。这让每个状态有去向，同时避免把没有逐一实测的 12 个状态预填成已完成。表中“检查”均指日常实现/diff 审阅或发布时验证，不新增日常回归门槛。

## 3. 已确认的源码差异与优先修复

下列 G 行保留 §1 初始差异的证据，当前实施状态以首页落地表与本行更新为准；链接选用已推送、且该文件 blob 与本地组合完全相同的 RC26/PR 来源，避免给出未推送 merge commit 的不可达链接。结论限列出的路径。

| ID / 排程 | 当前实现与缺口 | 改造任务 / 静态退出条件 |
|---|---|---|
| G01 / P0 | [BotComposer](https://github.com/ly-ccx/Peer-Agent/blob/3583d06a971f16bcf8f0b23090bc452f2b21e08a/apps/desktop/renderer/src/project-agent/conversation/BotComposer.tsx) 发起 void onSend 后立即清空文本/附件；BotConversation 按 workspaceId 重建；useBotConversation 虽已有 inputId/失败重试，但切换时清 pending | E02：正文、引用、附件、未确认发送按机器人有恢复责任；不能误称所有失败都丢失。新增持久边界先 ADR；**本轮实现已审阅，候选验证待发布**，见首页 |
| G02 · 已退役（历史） | [QuickChatWindow.submit](https://github.com/ly-ccx/Peer-Agent/blob/3583d06a971f16bcf8f0b23090bc452f2b21e08a/apps/desktop/renderer/src/app/components/QuickChatWindow.tsx) bot 路径成功回执后才清草稿，已有保护；但 inputId 在每次 submit 内重新生成。未知送达后人工重试缺少同 ID 延续 | E02/E11：保存待确认 envelope 与目标，未知重试同 ID；不把“可能重复接收”的风险写成已复现重复副作用；**原实现审阅记录**，退役范围见首页 |
| G03 / P0 | [TUI ProjectApp](https://github.com/ly-ccx/Peer-Agent/blob/c8423eb2d55c8c6cf6029fe30053e42b1ca40730/apps/tui/src/project-agent/ProjectApp.tsx) textarea 先 clear 再 submit；普通文本调用 client.submit 后固定返回 ok，未使用其 receipt，异常只给 notice。client 本身已有真实同步队列回执 | E02/E11：消费真实 receipt，失败恢复编辑文本与输入身份；项目输入与经典 composer-submit 分开处理，不能用 PR198 普通 composer 修复代替；**本轮实现已审阅，候选验证待发布**，见首页 |
| G04 / P1 | [SystemInstructionsPanel](https://github.com/ly-ccx/Peer-Agent/blob/3583d06a971f16bcf8f0b23090bc452f2b21e08a/apps/desktop/renderer/src/app/components/SystemInstructionsPanel.tsx) 读取/保存 catch 静默，无可见失败；本地 draft 与 SettingsPage 的 key={section} 重挂载没有共同的离开未保存契约 | E08/E17：保存失败明确反馈且保住编辑；分区切换先处理 dirty；不改变既有 System Context 准入路径；**E08 实现已审阅，候选验证待发布**，见首页 |
| G05 / P1 | [CapabilityTabs](https://github.com/ly-ccx/Peer-Agent/blob/3583d06a971f16bcf8f0b23090bc452f2b21e08a/apps/desktop/renderer/src/capabilities/components/CapabilityTabs.tsx) 有 role=tab/selected，但无方向键/roving；[ResourceTabStrip](https://github.com/ly-ccx/Peer-Agent/blob/3583d06a971f16bcf8f0b23090bc452f2b21e08a/apps/desktop/renderer/src/workbench/ResourceTabStrip.tsx) 有 roving tabIndex 但无方向键，非活动页选择按钮不能经普通 Tab 进入；二者本地也未提供 panel ID 关联 | E06/E15：先统一 tabs/radio 语义、键盘与 panel 关联，再统一指示器；BotDrawerSegments 已有方向键，保留复用；**E06 实现已审阅，候选验证待发布**，见首页 |
| G06 / P1 | [SidebarResizer](https://github.com/ly-ccx/Peer-Agent/blob/3583d06a971f16bcf8f0b23090bc452f2b21e08a/apps/desktop/renderer/src/workbench/SidebarResizer.tsx) 有键盘/双击/rAF，但当前指针路径只注册 move/up，无 pointercancel/blur/卸载收尾；右 WorkbenchPanel 已有 capture/cancel/blur/lostcapture，cancel 仍沿用提交宽度收尾，未提供 Escape 撤销 | E06/E17：共享拖动会话收尾，区分提交与撤销；清 cursor/userSelect/监听/帧；分隔条补值范围语义。不能把左右都描述成没有键盘或没有 cancel；**E06 实现已审阅，候选验证待发布**，见首页 |
| G07 / P1 | [Tooltip](https://github.com/ly-ccx/Peer-Agent/blob/3583d06a971f16bcf8f0b23090bc452f2b21e08a/apps/desktop/renderer/src/app/components/Tooltip.tsx) 有 hover/focus、describedby、定位清理；没有 Escape 关闭入口，anchor mouseleave 立即 hide，内容 hover 保持无承接 | E06/E15：补可关闭/可保持的提示契约，合并原 describedby；主操作不能只靠 tooltip 命名；**E06 实现已审阅，候选验证待发布**，见首页 |
| G08 / P1 | [ImageLightbox](https://github.com/ly-ccx/Peer-Agent/blob/3583d06a971f16bcf8f0b23090bc452f2b21e08a/apps/desktop/renderer/src/chat/components/thread/ImageLightbox.tsx) 共享 Overlay、适应/原尺寸已存在；缺加载失败/onError 分支，路径读取无图时仍为 Loading，复制失败无提示 | E09/E15：缺失/读取失败/解码失败与真 loading 分开；复制/打开失败可恢复。保留现有共享灯箱，不重做图片系统；**E09 当前路径实现已审阅，候选验证待发布**，见首页 |
| G09 / P1 | [MemoryTab](https://github.com/ly-ccx/Peer-Agent/blob/3583d06a971f16bcf8f0b23090bc452f2b21e08a/apps/desktop/renderer/src/project-agent/drawer/MemoryTab.tsx) 有筛选/分页/编辑/撤回/恢复，但初始读取 catch 设空数组，无法区分读取失败与真空；多项写入只 then(reload)，缺统一失败/处理中表达 | E10/E15：保留来源与草稿，补读取错误和逐项写入回执/恢复；不把记忆提升为权限或 Evidence；**E10 当前路径实现已审阅，候选验证待发布**，见首页 |
| G10 / P1 | 初始差异：[useBrandStartupMinHold](https://github.com/ly-ccx/Peer-Agent/blob/3583d06a971f16bcf8f0b23090bc452f2b21e08a/apps/desktop/renderer/src/app/state/useBrandStartupMinHold.ts) 常规偏好强制 2200ms 展示；本批删除 gate，App 只看真实 session，就绪后不再人为等待，失败可重读/保旧壳层 | **E12/E17 当前实现已审阅，候选验证待发布**；S bootstrap reader/可选预取取消；V 冷启耗时/错误恢复/reduce/原生窗口，不以源码宣称性能 Pass |
| G11 / P1 | [ParticleShatterOverlay](https://github.com/ly-ccx/Peer-Agent/blob/3583d06a971f16bcf8f0b23090bc452f2b21e08a/apps/desktop/renderer/src/app/fx/ParticleShatterOverlay.tsx) 和执行函数未读减少动效；CSS 虽隐藏 canvas，仍会采样/运行 JS rAF；调用方在 shattering 时仍激活组件 | E16：采样/运行前短路、捕获可取消、失败保真实来源；隐藏/减少动效停帧、幂等清理；**当前实现已审阅，候选验证待发布**，见首页与 PR212。装饰增强仍 E14 |
| G12 / P1 | [useQuestionDismissal](https://github.com/ly-ccx/Peer-Agent/blob/3583d06a971f16bcf8f0b23090bc452f2b21e08a/apps/desktop/renderer/src/project-agent/conversation/useQuestionDismissal.ts) 已测量折叠并支持减少动效；直接 node.animate，无 API 缺失短路，finished 拒绝被忽略且无独立 fallback | E16/E17：共享 visualMotion 对无 API/拒绝/无结束事件静态收尾，反向/卸载取消旧移除；只对原持焦点问题交本地输入。**当前实现已审阅，候选验证待发布**；不制造运行时已解决事实 |

IME 已有 isComposing/Process 保护，不宣告“中文必然误发”。Overlay 已有最上层处理、focus scope、减少动效与超时兜底；其重复关闭幂等和焦点交回时点列 V，不宣告已产生双重提交。透明合成、200% 放大、对比度、读屏、帧率、安装与真实模型，本轮均未实测。

## 4. 逐页面/产品入口矩阵

源码路径以下均相对于代码仓；`r/` 代表 `apps/desktop/renderer/src/`。模板含全部适用状态，页面内容和对应子组件共同承担。每行 V 均纳入 E13。

| ID / 页面或入口 | 模板 / 当前实现与事实来源 | 缺口/待核边缘 | 排程 / 改造任务 |
|---|---|---|---|
| P01 启动、失败恢复、OS 权限门 | H/O；S E12 session 就绪即进入、reader 加载/失败重读/保旧壳层；App/ErrorBoundary/OS IPC | G10 实现已审阅；V 冷启/权限不可用/重试/窗口关闭/静态终态 | P1 · E12/E17 |
| P02 首启/升级引导/经典迁移提示 | O/F；project-agent/onboarding、设置 shell 事实 | V 无模型/取消/返回/重复进入，不能误写迁移完成 | P1 · E08/E11 |
| P03 新建机器人/绑定目录 | F/O；NewBotSheet、BotListShell，新建 lifecycle 回执；含 PR200 本地切片 | E08 名称/IME/单次创建、失败与未知回执已审阅；V 重名/真实受管目录/原生取消/列表读失败 | P1 · E01/E08 |
| P04 机器人列表/搜索/行操作 | Q；BotList/BotRow、useBotList 与目录投影；E16/E17-F4 左下角应用菜单接共享入退场 | V 空/无结果/归档/对象删除/长名称/键盘选择 | P1 · E04/E07 |
| P05 需要你筛选与清单 | Q/O；S AttentionSheet 仍读 listAttention，CardView 决定依宿主事实 | 到期安排有界宿主重读及父计数刷新，回读前保原行；E04 实现已审阅；V 计数/原卡/详情、迟到/过期/读失败 | P0 · E04 |
| P06 主机器人对话 | I/V；S 受控 draft + 本机 store + 真实 input receipt；重开不自动发送；E08-F2 移除对话外层模型反馈段落；E07/E17-F3 身份可辨识、去除空节点间距；悬浮表面见 2026-11-02 补记；Phase 2B 工作现场、任务书与 Run 同源下钻，选区暂离可见区域仍保身份。生成式回复头像 `28px` | a0ae1a33 消息/输入框独立 key，基础打开/页面往返/草稿与阅读模式点查通过；E02/E03/E05 与 E09 引用来源/附件预览实现已审阅；V 切换/重开/未知、引用失效/四页后继续/手势取消、晚图与读位；PR #411 实测选区回到可见区重定位及重新读取加载原对话。PR #418 双主题实测回复头像 | P0 输入 / P1 预览 · E02/E03/E05/E09 |
| P07 授权/计划/问答/项目熟悉 | A/F/V；S 宿主 approval 匹配回执、generic ok 回读卡；旧展示记录不盖授权/验收 | E04/E16/E17 实现已审阅，G12 见首页；V 过期/拒绝/取消/迟到/多卡、静态/反向/归焦 | P0 · E04/E16/E17 |
| P08 档案框架与五个标签 | O/Q；BotProfileDrawer、Drawer、分栏/覆盖布局与 tab 记忆 | PR204 已汇入组合候选；先登记有效 Layer 再进入 scope，无 Layer 不拥有焦点；E06/E17 层级/tabs/手势与 push 静态/中断收尾已审阅；V resize/反向/源消失与最终候选实机 | P1 · E06/E16/E17 |
| P09 档案·概况 | V/A；OverviewTab、profile、宿主/模型解析 | V 无模型/来源不可用/打开目录失败/长路径 | P1 · E08/E12 |
| P10 档案·任务 | Q/A；TasksTab、sessions、生命周期 cancelable | V 空/加载/过期报告、取消失败、历史与当前分组 | P0 · E04/E12 |
| P11 任务详情/原任务现场 | O/V；SessionDetail/ConversationSceneDrawer、useTaskReport 与 ChatSurface；流程查看隐藏输入区，见 2026-10-28 补记 | E09 报告 Evidence 引用可直接受控预览并返回；E05/E06 现场阅读沿用；V 旧 turn/报告/嵌套关闭与草稿；无输入区布局待发布验证 | P0 · E04/E05/E09 |
| P12 核验/签收/CompletionReview | V/A；S 核验 outcome/历史 attempt 独立；未知历史不写失败；签收依实际事实 | E04 事实分离及 E09 核验 checks/outputs 的 Evidence 入口已审阅；V 历史 attempt/旧来源、签收/Git边界 | P0 · E04/E09 |
| P13 回复过程/协调/记忆上下文 | O/V；ReplyDetails/AgentProcessView/CoordinationDetails/ReplyContext | E05/E06 继承阅读与层级基础；V 用户收起/后台更新、详情读失败/返回锚点 | P1 · E05/E06/E10 |
| P14 Evidence 明细/文件/失效引用 | V/O；EvidenceView/EvidenceList、projectAgentReadEvidence | E09 读/重读、正文与元信息/缺失状态、100 条元数据窗口已审阅；V 权限/截断/旧来源/嵌套返回 | P1 · E09 |
| P15 档案·目标 | F/Q；ObjectivesTab、objectives/automation 投影 | E10 逐对象动作、会话 draft/版本冲突、触发来源与 observation Evidence 已审阅；V 外部变化/重开/暂停/终态 | P1 · E10/E17 |
| P16 档案·记忆 | F/Q；MemoryTab、memory CRUD 与 switches | G09/E10 读失败保快照、逐项回执/刷新、修订新 ID/草稿/导出恢复已审阅；`2fdaf1b1` 已保存正文接主题主文字色，V 候选对比度/冲突/来源/外部变化/取消/归焦 | P1 · E10/E15 |
| P17 档案·设置/权限/模型/宿主 | F；BotSettingsTab/BotAccessControl/BotHostControl、受管设置与策略；E08-F2 模型读写/恢复反馈留模型设置组 | E08 名称草稿/模型/策略与并发反馈已审阅；V 权限/宿主/删除与跨窗口；其他字段按 E10 | P0 决策 / P1 配置 · E04/E08 |
| P18 历史清单/预览/继续 | Q/O/V；HistorySheet/HistoryConversationList、listHistory/continueHistory | V 搜索无结果/分页/读取失败/重复继续/身份保持 | P1 · E05/E11/E12 |
| P19 项目诊断 | V/A；ProjectDiagnosticsPanel、诊断报告 IPC | V 生成/复制失败、报告缺失、敏感值展示边界 | P1 · E12/E15 |
| P20 经典壳/侧栏/项目编辑 | Q/F；Sidebar/EditProjectDialog、workspace 与 conversation store | V 重命名/归档/移除/切换的草稿和焦点；保留兼容 | P1 · E06/E11 |
| P21 经典对话/Composer/队列 | I/V/G；ChatSurface、ComposerDraftControls、MessageQueue、composerPersistence | E03 与 E05/E06 经典阅读/查找已审阅；V OS 事件、结构重写/虚拟测量、队列/停止 | P0 输入 · E02/E03/E05/E11 |
| P22 经典 Goal/批准/验证/调查 | V/A/F；GoalPlanPanel/goal 子组件、GoalPlan/runner/structured interaction | V 计划/执行/核验/签收不混；失效决定与重连 | P0 · E04/E11 |
| P23 经典工作台雷达/任务/历史 | Q/V；HomePage→GlobalWorkbenchPage、TaskOverviewPage、TasksPage/HistoryPage | E16 粒子/FLIP/思考球与显示收尾已审阅；V 旧消费者事实/签收文案、跨列焦点/真实降级 | P1 · E04/E11/E16 |
| P24 经典结果/Git 交回/冲突处理 | V/F/A；ConversationResultView/SourceCheckoutPanel/HandoffConflictPanel | V diff失败/冲突重试/提交未知、操作成功与关闭分开 | P0 事实 / P1 控件 · E04/E09/E17 |
| P25 选区对话/引用/子任务 | I/O；SelectionChatWorkspace/SelectionQuoteAction、持久子会话与 quote refs | V 原文失效/返回定位/已有草稿/保存失败/权限边界 | P1 · E02/E05/E09 |
| P26 Quick Chat 独立窗口/原生弹选 | 已退役 | 原 G02/E03 和深浅原生合成记录供追溯 | [ADR 85 修订](../../knowledge/decisions/85-project-agent-hosts-inputs-and-surfaces.md#2026-12-01-退役快速会话) |
| P27 全局/会话搜索/页内查找 | Q/O；ConversationSearchPalette/ChatFindBar、搜索 API/当前文本 | E05/E06 查找只显式导航、IME/归焦已审阅；V 旧请求/无结果/未挂载内容/源消息 | P1 · E05/E06 |
| P28 设置框架/搜索/返回 | Q/F；SettingsPage，分区导航非跨面板全文搜索 | G04/E08 实现已审阅；V 搜索空结果、dirty 分区/返回/全局导航/deep-link 与焦点 | P1 · E08/E17 |
| P29 设置·通用/主动性/通知 | F；GeneralPanel、getSettings/updateSettings | E08 回执/draft/retry 已审阅；V 静音时段/locale/真实送达与并发 | P1 · E08/E10 |
| P30 设置·外观 | F/G；AppearanceProvider/Panel/Slider/PaletteSelect | V 深浅/注册主题/字号/实色/重开回读、视口不重置 | P1 · E07/E15/E17 |
| P31 设置·个性化 | F；SystemInstructionsPanel、既有设置入口 | G04/E08 实现已审阅；V 读失败/保存未知/迟到与 dirty 离开；System Context 准入未变 | P1 · E08/E17 |
| P32 设置·快捷键 | F；ShortcutsPanel、录制/冲突/注册状态 API | V 组合键/IME/取消录制/冲突/注册失败/恢复默认；Quick Chat 动作已退役 | P1 · E03/E06/E08 |
| P33 设置·服务商/渠道/模型 | F/Q/O；LlmSettingsPanel、ConfiguredModelRow、目录与模型弹层 | E07/E08 表单/目录/手动模型与错误/离开已审阅；V OAuth/凭据/配额/部分写入与多窗口 | P1 · E07/E08 |
| P34 模型/强度/请求通道弹层 | F/Q/G；ModelSelectionPanel/BotModelControls、角色模型解析；含 PR197；E08-F2 保存忙态归模型按钮，错误/待恢复在原浮层，收起后入口留提示 | E07/E08 复用 PR197并补浏览/受控值/层级、失败恢复与当前/下轮分离；V 慢保存/失败关开/首读失败、真实快照/继承/长值/窄窗与读屏 | P1 · E01/E07/E08 |
| P35 设置·模型分工/视觉兜底 | F；ModelRoutingPanel/FallbackVisionSetting、router preview/update | 本轮补独立角色强度/单模型/候选能力约束、已保存预览；E08 routing patch/预算与 vision fallback 回执/保留已审阅；V 解析失败/范围/缺渠道/保存与当轮快照 | P1 · E08 |
| P36 设置·用量/账号明细 | Q/V；UsageStatsPanel/AccountUsageDetails、用量/订阅 quota | V 空/过期/请求失败/未知单位、图表键盘替代 | P1 · E08/E15 |
| P37 设置·Git | F；GitPanel、当前 workspace 配置 | E08 当前宿主前缀/显式保存/IME/dirty 保留已审阅；V 无项目/非法值/未知回执/离开 | P1 · E08/E17 |
| P38 设置·开发/宿主调试 | F/H；DeveloperPanel/BotHostDeveloperControl | V 无 bot/租约冲突/接管失败；不把调试能力当默认授权 | P1 · E08/E12 |
| P39 设置·远程访问/配对 | F/Q；MobileRemoteAccess 读取 Core 的配置、局域网和中继状态、配对、设备和吊销回执。网页网关沿原入口披露。 | 默认关闭、一次性二维码、只在握手后核对六位指纹、真实设备在线状态。CAS 冲突重读，吊销后刷新，轮询在离开时释放。真机和中继仍待验。 | P1 · E08/E11 |
| P40 设置·更新与关于/版本徽标 | V/O/A；UpdatesPanel/UpdateModal/VersionBadge、updater phase | V 请求与真实下载分开、失败/重试/关闭/目标消失；T10 | P1 · E12/E17 |
| P41 设置·已归档 | Q/A；ArchivedConversationsPanel、持久 archive/restore/delete | V 空/失败/删除确认/恢复回原对象/焦点 | P1 · E06/E11 |
| P42 能力总览/Skills/MCP 标签 | Q/V；CapabilitiesPanel/CapabilityWorkbench/CapabilityTabs | E15 读失败/数量未确认/重读与共享 tabs 已审阅；V scope/迟到/读屏与未知值；Manifest 不等于 Projection | P1 · E06/E08/E15/E17 |
| P43 已安装 Skills/详情/上传 | Q/F/O；SkillsInstalledPanel/SkillDetailDialog/SkillUploadDialog | E15 installed/available 独立读失败、逐项 pending/回执、详情重读已审阅；V 上传/卸载/范围/未知与真实焦点 | P1 · E08/E09/E15 |
| P44 Skills 市场/分类/安装 | Q/F；SkillMarketplacePanel/QoderMarketplacePanel、服务端列表/安装 | V 网络失败/无结果/旧搜索/安装回执/目标项目 | P1 · E08/E09 |
| P45 MCP 配置/认证/资源/Prompt | F/Q/O；McpSettingsPanel、安装/OAuth/credentials/manifest API | E15/E17 reader/重读、同步锁/fieldset busy/表单失败、dirty 离开与本地 radio 已审阅；V OAuth/部分写入/Manifest/资源与真实关闭 | P1 · E08/E09/E15/E17 |
| P46 自动化清单/编辑/提案 | Q/F/A；AutomationCenter/AutomationProposalCard、automation API | a0ae1a33 机器人壳改接既有编辑器，两处创建入口及舍弃返回点查通过；E10 会话 draft/pending/未知回执保留、失败重读/冲突核对、提案同步锁与用户展开意图已审阅；`2fdaf1b1` 列表搜索提示接主题主文字色，V 候选深浅色对比度/未知创建/时区/静音/部分写入 | P1 · E10/E17 |
| P47 自动化详情/运行记录/回执 | Q/V/A；AutomationDetail/RunsTable/RunReceipt，同一 AutomationCenter 内 | E10 各 view 反馈与运行读取/取消/重试回执、Evidence 入口已审阅；V 未知/刷新失败/源失效/真实送达 | P1 · E10/E12 |
| P48 Workbench 框架/标签/分栏 | O/Q/G；WorkbenchContext/Panel、稳定 browser 挂载与 resize stage | G05/G06 实现已审阅；V 键盘/最大化/撤销/窄窗、guest 生命周期与源上下文 | P1 · E06/E17 |
| P49 文件树/新建/筛选 | Q/F；FilesView/TreeNode、受管 readDir/watch/mkdir/write IPC | E15/E17 失焦留名称、IME、确认/取消、busy/错误、scope 与条件归焦已审阅；V 读取/权限/重名/并发与完整树键盘 | P1 · E06/E09/E15/E17 |
| P50 文档/源码/Markdown/diff | V/Q/O；DocumentView/SourceViewer/MarkdownDocument/DiffViewer | E09 按来源隔离读取、失败保旧预览/重读、解码和外部打开失败已审阅；V sandbox/旧读取/局部读位/长内容 | P1 · E06/E05/E09 |
| P51 图片附件/Markdown 图片灯箱 | V/O/G；共享 ImageLightbox、BotAttachments/AttachmentStrip | G08/E09 读取/解码/复制/打开失败与显式重试、经典缩略图恢复入口已审阅；V 键盘/晚图/窄窗/关闭归焦 | P1 · E09/E17 |
| P52 浏览器标签/导航/页面错误 | Q/F/H；BrowserView/BrowserPage、webview 事件与受管 browser API | E06 资源 tabs/隐藏 guest、拖动屏障已审阅；V Electron 原生焦点/加载/崩溃/重试 | P1 · E06/E09/E12 |
| P53 浏览器会话导入/密码管理 | F/O/Q；SessionImportWizard/PasswordManagerPanel、凭据/OS 权限服务 | V OS 权限/锁定/取消/部分导入/揭示失败；保密信息不入普通日志 | P1 · E08/E09 |
| P54 后台运行/终端输出/停止 | Q/V/A；BackgroundRuntimePanel/BackgroundThreadsView/TaskMonitorRailView | V 无结果/截断/停止失败/未知回执/回原任务；无 renderer 执行旁路 | P1 · E04/E09/E12 |
| P55 原生托盘/系统通知/窗口关闭 | H/A；electron/main/tray-controller、task-notification-broker、window-routing | V 同一行动权去重/通知点回原任务/关窗继续/静音 | P1 · E10/E11/E12 |
| P56 TUI 首次绑定 | H/F；ProjectApp bind、共享 registry/lifecycle/lease | V 同意/拒绝/取消/原目录失效、进入经典清理 | P1 · E08/E11 |
| P57 TUI 机器人列表 | Q；ProjectApp bots/BotListView、公共目录快照 | V 空/读失败/长名称/方向键/终端 resize | P1 · E06/E11 |
| P58 TUI 主对话/输入 | I/V；S shared recovery、真实 receipt、原 ID 手动重试；E11 关闭先保存再卸载，失败保编辑 | G03/E03/E11 实现已审阅；V 真实退出重开、终端 IME/键名、非宿主/读位 | P0 · E02/E03/E11 |
| P59 TUI 卡片选择/回答 | A/F/Q；S Tab 显式卡片焦点、原卡 ID 导航/Enter、Esc 回输入；动作仍走 card-actions/host | E04/E11 实现已审阅；V 卡消失/旧编号/自由回答、重复键、过期与非宿主限制 | P0 · E04/E11 |
| P60 TUI 任务列表 | Q；ProjectApp tasks、snapshot.sessions | V 空/读失败/状态更新、序号变化与原 session 身份 | P1 · E04/E11 |
| P61 TUI 任务详情 | V；ProjectApp task、supervisor report/detail | V 部分/未知核验、Evidence 引用、回原列表 | P0 事实/P1 入口 · E04/E09/E11 |
| P62 TUI 记忆 | Q/V；ProjectApp memory、host.memory.list | E10 只读失败与真空分开，同工作区保旧快照已审阅；V 来源/冲突/真实终端；编辑不新增，完整适配 E11 | P1 · E10/E11 |
| P63 TUI 项目目标 | Q/V；ProjectApp objectives、host.objectives.list | E10 只读失败恢复与实际 outcome 已审阅；V 触发/暂停/等待读数、真实终端和返回，完整适配 E11 | P1 · E10/E11 |
| P64 TUI 诊断 | V；S PR198 diagnostics 仅列恢复卡，ProjectApp/原宿主恢复事实 | E11/E12 来源已接入；V 当前/历史故障、未知不重放、长内容和终端宽度 | P1 · E11/E12 |
| P65 TUI 帮助/命令反馈 | V/I；ProjectApp help、parseProjectCommand/project-copy | S 恢复命令与失败保留；V 非法命令/无卡、命令不成为用户任务、返回焦点 | P1 · E03/E11 |
| P66 TUI 经典模式 | I/Q/V；S 精确复用 PR198 head 86eb3fbb；Enter/LF/kpenter、失败草稿、切换前卸载；本批先保存再关闭 client/host | E11 实现已审阅；V 真实终端/草稿/队列/权限/失败保存与退出清理 | P0 输入/P1 其余 · E01/E03/E11 |
| P67 CLI 帮助/版本/参数错误 | H/V；index.tsx/cli-argv/cli-version/cli-exit | V 非 TTY、无效参数/退出码、版本来源；图形交互态 N/A | P1 · E11 |
| P68 CLI headless exec | H/V；cli-exec/cli-exec-goal/cli-output、shared Runtime | V text/json 与 stderr、权限不足/SIGINT/超时/部分结果；不假成功 | P1 · E04/E11/E12 |
| P69 CLI 更新/安装反馈 | H/V；cli-update、npm-cli 的平台/安装/更新入口 | V 无适配平台/网络/权限/校验失败、版本回读；不动个人运行实例 | P1 · E11/E12 |
| P70 ACP stdio | H/V；acp/stdio/agent/permission/updates | V 请求取消/断开/批准与结果语义；机器协议入口无图形 UI 态 | P1 · E04/E11 |
| P71 远程登录/退出/会话过期 | F/H；S auth/request generation，解析 JSON 后再核对、清私有视图、pagehide 失效/恢复可重读 | E11 实现已审阅；V 过期/迟到/退出未确认、浏览器恢复/读屏 | P1 · E11/E17 |
| P72 远程设备/配对 | F/Q；S web-surface 保旧设备快照，授权读取失败不显示假空，真实空才清列表；pairing 仍按账号 API | E11/E15 失败保快照与 Frost 控件宿主适配已审阅；V 过期码/离线/撤回/重复认领、触控/读屏/强制颜色 | P1 · E11/E15 |
| P73 远程传统任务读取 | F/V；S 原授权 device/workspace 选择保留并随设备更新，改目标使旧读取失效，JSON 后再核对身份/退出 | E11 实现已审阅；V 未授权/未知/离线/部分结果；只读重试不代表执行或核验 | P1 · E04/E11 |
| P74 远程机器人列表 | Q；S ID 稳定节点/选中，失败保旧列表，离线与真实撤权分开，撤权清原私有预览 | E11/E15 ID/选中稳定与原生控件角色适配已审阅；V 长名/200%/触控/焦点与授权范围 | P1 · E11/E15 |
| P75 远程对话/历史分页 | V/Q；S session-only history、单页有界读取/ID 去重/显式缺口；更早页保几何锚点，按 bot 恢复读位，回到已加载最新才跟随 | E11/E12 实现已审阅；V 突发/断页/游标停滞、软键盘/读屏/触控；全量重载仍无持久阅读保证 | P1 · E05/E11/E12/E17 |
| P76 远程任务内联详情 | V/O；S loading/error/retry，独立 task ticket、关闭/换 bot/退出使旧请求失效，关闭/Escape 归焦 | E11 实现已审阅；V 源消失/缺报告/恢复/读屏；预览不替代核验/签收 | P1 · E04/E11/E17 |
| P77 远程发消息 | I；S composition/229，Enter 换行/Ctrl或⌘Enter 发送；原目标/inputId/body 锁、匹配 requestId+ok+received 才清空，不自动重发 | E11 实现已审阅；V 离线/未知/迟到/页面恢复/真实 IME；重载仍清内存，4000字/无附件，批准回电脑 | P1 · E02/E11/E15 |
| P78 隐藏/兼容/诊断性组件 | R/H；AppshotsPanel 不在设置导航；CapabilityInventory 等旧源保留 | V 维持隐藏与合法 deep-link 回退；未来开放先立卡，不算当前公开页 | P2 · E00/E11 |
| P79 设置·授权与权限 / 聊天·电脑操控急停 | F/A/V；ComputerUseSettings、SandboxDiagnostics 和 Bot 主聊天状态条读取 Core 投影。Desktop 负责注册系统级急停热键。 | 助手或热键未就绪时禁用；权限预检手动触发；白名单冲突保编辑并重读；沙箱和出口按探测报告。状态条空闲无占位，停稳由回执确认。活动事实接入和真实助手待验。 | P0 停止及授权 / P1 桌面诊断 · E04/E08/E11 |

## 5. 逐组件源码登记与状态责任

以下每行包含该文件的具名子组件；纯 helper/icon 声明保留是为防漏，不代表都独立呈现。`r/` 路径固定为 §1 版本，源码已有栏是静态分支/事实接口摘要，**没有标注的适用状态都是 V**。行内未出现 G 的“待核”不是确定缺陷。E13 承担所有行的发布验证映射，其他 E 号承担改造。

| ID / 源码（r/ 前缀）与具名子组件 | 状态模板 / 源码已有机制与事实 | 差异或具体待核项 | 排程 / 改造任务 |
|---|---|---|---|
| C001 · `App.tsx`<br>`App`, `MainApp` | H/O · S E08 dirty 导航；E12 真实 bootstrap 放行/失败重读/保旧壳层；S F5：内部纯关闭/取消统一 requestClose，业务结果与导航沿原回执交接 | 基础设置 12 分区/dirty 继续与舍弃/正常重载点查通过；G10 实现已审阅；V 冷启/reduce/设置外导航/结果与窗口目标 | P1 · E08/E11/E12/E17 |
| C002 · `app/components/AccountUsageDetails.tsx`<br>`AccountUsageDetails` | V · S 受控 quota 明细/加载/过期信息；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核未知额度与过期不写成零，重试入口和长值 | P1 · E08/E15 |
| C003 · `app/components/AppErrorBoundary.tsx`<br>`AppErrorBoundary` | H/A · S 渲染失败保留错误详情与 Reload；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核重载说明与保住的数据、无主题依赖的可读兜底 | P1 · E12/E15 |
| C004 · `app/components/AppshotsPanel.tsx`<br>`AppshotsPanel` | F · S 截图权限、热键、OS 设置入口；当前设置导航隐藏；接口：`appshotCapture`, `appshotOpenScreenSettings`, `appshotPermissionStatus` 等 | 隐藏保留；未来开放前核对录屏权限/失败/热键冲突 | P2 · E00/E11 |
| C005 · `app/components/ArchivedConversationsPanel.tsx`<br>`ArchivedConversationsPanel` | Q/A · S 归档读取、恢复/删除、pendingId/error 与确认；接口：`conversationsDelete`, `conversationsList`, `conversationsRestore` | 待核删除失败保留原项、恢复定位、空与读失败 | P1 · E06/E11 |
| C006 · `app/components/BotTargetPicker.tsx`<br>`BotTargetPicker` | Q · S 受控机器人目标选择与 disabled；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核长名/无目标/目标被删、跨 bot 编辑归属 | P1 · E08/E15 |
| C007 · `app/components/BotTimeField.tsx`<br>`BotTimeField` | F · S 受控时间字段/禁用，供策略设置消费；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核非法时间/键盘/时区说明与提交失败 | P1 · E10/E15 |
| C008 · `app/components/BrandStartupLoader.tsx`<br>`BrandStartupLoader` | R · S 仅真实启动期间显示品牌，不作为成功事实；E12 删除 minHold gate | G10 实现已审阅；V 错误静态/就绪交接/reduce/原生窗口 | P1 · E12/E16/E17 |
| C009 · `app/components/BrandWordmark.tsx`<br>`BrandWordmark` | R · S 品牌字标 SVG/文字表达；事实：受控 props / 所属 hook（装配模块由子树承接） | 纯显示交互态 N/A；待核主题/放大和装饰命名 | P2 · E15 |
| C010 · `app/components/CapabilitiesPanel.tsx`<br>`CapabilitiesPanel` | H/Q/F · S E15 catalog reader 的加载/失败/保快照/重读，独立入口仍可用；能力表单的 scoped UnsavedChangesProvider | E15 实现已审阅；V 初读失败/切页/外部配置/读屏，未知不当空 | P1 · E08/E15/E17 |
| C011 · `app/components/CapabilityInventory.tsx`<br>`CapabilityInventory` | R/Q · S 能力清单的旧展示实现；事实：受控 props / 所属 hook（装配模块由子树承接） | 兼容/引用可达性待核；Manifest 与 Projection 含义不可混 | P2 · E00/E11 |
| C012 · `app/components/CascadingMenu.tsx`<br>`CascadingMenu` | Q/O · S 共享 layer，root/sub Escape、IME、Home/End/禁用项、portal 焦点与单次外点；S F5：MotionSurface 统一入退场、关闭即 inert/aria-hidden、反向取消旧收尾；行为仍由原受控状态决定 | E06 实现已审阅；V 根/子层切换、锚点丢失、位置/空/归焦 | P1 · E06/E17 |
| C013 · `app/components/ConfiguredModelRow.tsx`<br>`ConfiguredModelRow` | F/A · S 受控模型行、编辑/错误/删除等操作；事实：受控 props / 所属 hook（装配模块由子树承接）；S F5：原生折叠接 MotionDetails，共享尺寸/透明度过渡、settled 后释放 overflow；原 summary/状态与读取回执保留 | 待核长模型名、保存中防重入、单行错误与焦点 | P1 · E07/E08 |
| C014 · `app/components/ConfirmProvider.tsx`<br>`ConfirmProvider` | O/A · S 共享确认请求与模态，替代 native confirm；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核危险动作初始安全焦点、并发请求与重复关闭 | P1 · E06/E17 |
| C015 · `app/components/ConversationResultView.tsx`<br>`ConversationResultView`, `AcceptanceArtifactButton` | V/A · S GoalPlan、diff、artifact 按实际 API 读取；接口：`gitDiffRange`, `goalPlansGet`, `goalPlansList` 等 | 待核取数失败/部分证据、签收和交回分开、回原任务 | P0 · E04/E09 |
| C016 · `app/components/Drawer.tsx`<br>`Drawer` | O · S Overlay 共享层级与可选真实 restoreFocusRef；S F5：透传同一关闭准备契约，内部取消/关闭使用 requestClose | E06 实现已审阅；V 各消费者 modal 语义/嵌套、关闭与读位 | P1 · E06/E17 |
| C017 · `app/components/Dropdown.tsx`<br>`Dropdown` | Q/O · S 共享 layer/Tab 退出/归焦；实际 listbox+combobox、本地过滤 radio；S F5：MotionSurface 统一入退场、关闭即 inert/aria-hidden、反向取消旧收尾；行为仍由原受控状态决定 | E06 实现已审阅；V 无结果/旧选值/键盘滚动/触发者消失/多层 | P1 · E06/E15 |
| C018 · `app/components/FallbackComposer.tsx`<br>`FallbackComposer` | I · S 降级输入包装与受控提交；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核降级状态不误发、失败保草稿、禁用有原因 | P0 · E02/E03 |
| C019 · `app/components/FallbackRuntimeView.tsx`<br>`FallbackRuntimeView` | V · S 降级 Runtime 信息展示；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核不可用/恢复与真实执行结果区分 | P1 · E04/E12 |
| C020 · `app/components/FallbackVisionSetting.tsx`<br>`FallbackVisionSetting` | F · S 展开式视觉兜底，E08 消费 useFallbackVisionSetting 的当前值/保存与错误恢复 | E08 保存已审阅；V 缺渠道/未知回执、折叠焦点与隐藏内容 | P1 · E08/E17 |
| C021 · `app/components/FullDiskAccessStartupGate.tsx`<br>`FullDiskAccessStartupGate` | H/O · S OS 权限快照、打开系统设置、拖应用入口与错误；接口：`getStartupOsPermissions`, `openFullDiskAccessSettings`, `startAppDrag`；S F5：内部纯关闭/取消统一 requestClose，业务结果与导航沿原回执交接 | 待核权限不可用/往返/取消拖动/无 API、后台不抢焦点 | P1 · E08/E12/E17 |
| C022 · `app/components/GeneralPanel.tsx`<br>`GeneralPanel` | F · S E08 shared saved/draft/读写回执、最小字段 patch | E08 实现已审阅；V 静音作用域/时间/locale 回执、同帧与离开 | P1 · E08/E10 |
| C023 · `app/components/GitPanel.tsx`<br>`GitPanel` | F · S E08 当前宿主值/显式保存/规范化回执、IME 与失败保留 | E08 实现已审阅；V 无项目/非法前缀/未知、离开与回读 | P1 · E08/E17 |
| C024 · `app/components/HandoffConflictPanel.tsx`<br>`HandoffConflictPanel` | F/V · S 冲突选择、预览、busy/error 与 resolve API；接口：`goalPlansCleanupHandoffPreview`, `goalPlansPreviewHandoffMerge`, `goalPlansResolveHandoffConflicts` | 待核旧预览失效/部分失败/重复提交、关闭保留已发生事实 | P0 · E04/E09 |
| C025 · `app/components/LlmBrandIcon.tsx`<br>`LlmBrandIcon` | R · S 模型服务商图标；事实：受控 props / 所属 hook（装配模块由子树承接） | 纯装饰操作态 N/A；待核 fallback/SVG 和外层名称 | P2 · E15 |
| C026 · `app/components/LlmSettingsPanel.tsx`<br>`LlmSettingsPanel` | F/Q/O · S E08 catalog read 失败保旧事实、敏感表单 guard/写锁、视觉兜底恢复；S F5：目录与已连接视图一次 fade 交接，删除私有关闭 timer/逐卡级联；OAuth 不再向不可关闭浮层传 noop onClose，避免 Escape 留空壳 | E08 实现已审阅；V OAuth/凭据/部分写入与回滚、多阶段/原生窗口 | P1 · E07/E08/E17 |
| C027 · `app/components/McpSettingsPanel.tsx`<br>`McpSettingsPanel` | F/Q/O · S 原安装/启停/OAuth/资源/Prompt；E15 reader/共享反馈、同步操作锁、fieldset busy、本地 transport radio 与敏感编辑 guard；S F5：内部纯关闭/取消统一 requestClose，业务结果与导航沿原回执交接 | E15/E17 实现已审阅；V 部分写入/未知/认证晚回执/dirty 与真实退出；宿主契约未新增 | P1 · E08/E09/E15/E17 |
| C028 · `app/components/ModelCatalogDialog.tsx`<br>`ModelCatalogDialog` | Q/F/O · S E08 基于事实内容更新目录、保用户选择、导入锁/dirty、手动新增保旧模型 | E08 实现已审阅；V 空/迟到/部分失败与回滚、真正取消/归焦 | P1 · E06/E08 |
| C029 · `app/components/ModelSettingsDialog.tsx`<br>`ModelSettingsDialog` | F/O · S E08 表单错误保留、单次保存、离开前 save/discard/stay、忙碌字段禁用 | E08 实现已审阅；V 无效 metadata/写失败/关闭/回执、读屏 | P1 · E08/E17 |
| C030 · `app/components/OverflowMenu.tsx`<br>`OverflowMenu` | Q/O · S 共享 layer、方向/Home/End、跳过禁用项、roving 与触发者归焦；S F5：MotionSurface 统一入退场、关闭即 inert/aria-hidden、反向取消旧收尾；行为仍由原受控状态决定 | E06 实现已审阅；V 空/全禁用、外点/Tab/相邻工作点 | P1 · E06 |
| C031 · `app/components/Overlay.tsx`<br>`Overlay` | O · S layer ownership、native inert、Tab/focusin、portal 子层、幂等关闭/API 降级与真实归焦；E08 onRequestClose 在退场前处理 dirty；S F5：关闭准备可同步或异步拒绝；在途合并，卸载失效旧结果；确认后退场即 inert，既有 watcher 有界收尾 | Layer 注销后 ownsScope 必须失效，避免卸载顺序让旧焦点拦截器重捕获归焦；E06/E08/E16/E17 实现已审阅；共享 visualMotion 处理 API/ready/finished/无事件/隐藏，保 dirty veto；V 嵌套/关闭竞态/归焦 | P1 · E06/E08/E16/E17 |
| C032 · `app/components/QuickChatPopover.tsx`<br>`QuickChatPopover` | 已退役 | 原组件登记供追溯 | [ADR 85 修订](../../knowledge/decisions/85-project-agent-hosts-inputs-and-surfaces.md#2026-12-01-退役快速会话) |
| C033 · `app/components/QuickChatPopoverHost.tsx`<br>`QuickChatPopoverHost` | 已退役 | 原组件登记供追溯 | [ADR 85 修订](../../knowledge/decisions/85-project-agent-hosts-inputs-and-surfaces.md#2026-12-01-退役快速会话) |
| C034 · `app/components/QuickChatTaskCard.tsx`<br>`QuickChatTaskCard` | 已退役 | 原组件登记供追溯 | [ADR 85 修订](../../knowledge/decisions/85-project-agent-hosts-inputs-and-surfaces.md#2026-12-01-退役快速会话) |
| C035 · `app/components/QuickChatWindow.tsx`<br>`QuickChatWindow` | 已退役 | 原组件登记供追溯 | [ADR 85 修订](../../knowledge/decisions/85-project-agent-hosts-inputs-and-surfaces.md#2026-12-01-退役快速会话) |
| C036 · `app/components/ReleaseNotesView.tsx`<br>`ReleaseNotesView` | V · S 发布说明只读展示；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核空/长文/链接打开失败、版本身份与滚动 | P1 · E09/E12 |
| C037 · `app/components/RemoteAccessPairing.tsx`<br>`RemoteAccessPairing` | V/A · S 受控配对信息与 copied/failed 反馈；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核码过期/刷新/复制失败，不能泄露到普通日志 | P1 · E08/E11 |
| C038 · `app/components/RemoteAccessPanel.tsx`<br>`RemoteAccessPanel` | F/Q · S gateway/controller 状态、加载/错误/重试；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核断联/撤回/授权范围、无 bot 与真实失败区分 | P1 · E08/E11 |
| C039 · `app/components/RuntimeFacts.tsx`<br>`FactCard`, `RuntimeFacts` | R/V · S FactCard 汇总运行时事实；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核未知/过期事实、有来源入口，不从文本推导成功 | P1 · E04/E12 |
| C040 · `app/components/SettingsDisclosureContent.tsx`<br>`SettingsDisclosureContent` | O · S 保留退场 DOM、立即 inert/aria-hidden，收起时交回真实控制按钮 | E06/E16/E17 收起 inert/归焦与 shared watcher 已审阅；V 快速反向/卸载/无 trigger/背景中断 | P1 · E06/E16/E17 |
| C041 · `app/components/SettingsPage.tsx`<br>`SettingsPage` | Q/F · S E08 分区/返回/deep-link 与全局页面 guard；重挂载前明确编辑责任；S F5：12 个公开分区沿 key=section，仅当前内容一次 fade；移除整页与所有子项叠加 rise，后台数据刷新不重播 | G04/E08 实现已审阅；V 快速导航/保存中/继续编辑/焦点、多实例 | P1 · E08/E17 |
| C042 · `app/components/ShortcutsPanel.tsx`<br>`ShortcutRow`, `ShortcutsPanel` | F · S 录制/注册状态、更新/恢复热键、aria-live；接口：`getShortcutStatus`, `resetShortcut`, `updateShortcut` | 待核 IME/冲突/系统拒绝/取消录制、合理广播频率 | P1 · E03/E06/E08 |
| C043 · `app/components/SourceCheckoutPanel.tsx`<br>`SourceCheckoutPanel` | F/V/A · S 源头检查/文件、提交/拒绝/重试 handoff、busy/error；接口：`goalPlansCommitSourceCheckout`, `goalPlansDeclineSourceHandoffs`, `goalPlansInspectSourceCheckout` 等 | 待核真实 Git 事实与按钮回执、未知提交不盲重试、冲突恢复 | P0 · E04/E09 |
| C044 · `app/components/SystemInstructionsPanel.tsx`<br>`SystemInstructionsPanel` | F · S E08 shared saved/draft、读取/保存错误/重试/还原、会话内保留 | G04 实现已审阅；V host 变化/未知回执/离开；Context Source 未变 | P1 · E08/E17 |
| C045 · `app/components/Tooltip.tsx`<br>`Tooltip` | O/R · S Escape/hover 保持、短间隙宽限、原描述合并；passive layer 不抢焦点/Tab；S F5：MotionSurface 统一入退场、关闭即 inert/aria-hidden、反向取消旧收尾；行为仍由原受控状态决定 | G07 实现已审阅；V 鼠标/键盘切换、原描述/读屏、锚点失效 | P1 · E06/E15 |
| C046 · `app/components/UpdateModal.tsx`<br>`UpdateModal` | O/V/A · S updater 状态投影、关闭状态与真实操作；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核无新版本/错误/下载/安装分开、关闭不重复发请求 | P1 · E12/E17 |
| C047 · `app/components/UpdatesPanel.tsx`<br>`ExternalLinkIcon`, `UpdatesPanel` | V/A · S 版本/更新状态与产品链接；接口：`openProductLink` | 待核离线/版本未知/打开失败、受支持安装方式提示 | P1 · E12/E15 |
| C048 · `app/components/VersionBadge.tsx`<br>`VersionBadge` | V/O · S 徽标/弹层、pendingDownload 承接请求；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核下载前 pending 与真实 phase、closeTarget 消失降级 | P1 · E12/E17 |
| C049 · `app/components/settings/DeveloperPanel.tsx`<br>`DeveloperPanel` | F/H · S 开发配置入口，内含宿主开发控制；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核无 bot/读失败/危险范围与租约状态，不默认扩权 | P1 · E08/E12 |
| C050 · `app/components/settings/ModelRoutingPanel.tsx`<br>`ModelRoutingPanel`, `ModelDropdown`, `Chevron`, `RemoveIcon` | F/Q · S E08 dirty routing patch/原始预算草稿/宿主回执、保存预览独立重读 | 本轮 tier/fixed/auto 强度不改变模型路由关系，清除恢复模型默认，宿主校验/失败留草稿；E08 实现已审阅；V 无模型/非法 cap/继承、预览失败与远端目录变化 | P1 · E07/E08 |
| C051 · `app/fx/ParticleShatterOverlay.tsx`<br>`ParticleShatterOverlay` | R/O · S E16 偏好/可见性在采样前短路，AbortSignal 取消捕获、帧停止、真实源在像素就绪后才隐藏；失败保原内容 | G11 实现已审阅；V canvas/API/CSP/隐藏/重入/卸载；真实验收不由 onDone 决定 | P1 修降级/P2 特效 · E16/E14 |
| C052 · `app/pages/GlobalWorkbenchPage.tsx`<br>`GlobalWorkbenchPage`, `InboxRow`, `ActionArrowIcon` | Q/V/A · S 全局雷达、InboxRow、实际 workspace/attention 事实；接口：`onConversationsChanged`, `workspaceList`, `workspaceSetActive` | E16 思考球隐藏/reduce 暂停已审阅；V 真实可见性/旧消费者事实文案与 G11 交互 | P1 · E04/E11/E16 |
| C053 · `app/pages/HistoryPage.tsx`<br>`HistoryPage` | Q · S 经典历史过滤与查询；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核空/无结果/读失败区别、回原任务和位置 | P1 · E05/E11 |
| C054 · `app/pages/HomePage.tsx`<br>`HomePage` | H/V · S 经典首页包装，委托 GlobalWorkbenchPage；事实：受控 props / 所属 hook（装配模块由子树承接） | 包装不另造主语；待核兼容入口与范围选择 | P1 · E11 |
| C055 · `app/pages/TaskOverviewPage.tsx`<br>`WorkItemMeta`, `SectionLink`, `TaskOverviewPage`, `TopLine`, `HeroLayout`, `ListLayout`, `HandoffRow`, `DiscussionCard`, `WorkItem`, `ArtifactHoverPreview`, `ArtifactPreviewPortal`, `ArtifactList`, `ResultCard` | Q/V/O · S 多类任务/产物/交回/结果卡和预览，受控事实投影；接口：`openPath`；S F5：MotionSurface 统一入退场、关闭即 inert/aria-hidden、反向取消旧收尾；行为仍由原受控状态决定；悬停预览按锚点身份登记被动层，内容晚到重定位 | E16 显示阶段定时器改共享 watcher、静态中断已审阅；V 旧 lifecycle/预览键盘/真实签收 | P1 · E04/E09/E11/E16 |
| C056 · `app/pages/TasksPage.tsx`<br>`TasksPage` | Q/A · S 任务筛选/搜索/标记已读/删除；接口：`goalPlansDelete`, `taskOverviewMarkRead` | 待核批处理失败、选择对象消失、删除确认/恢复 | P1 · E04/E06/E11 |
| C057 · `app/pages/WorkStream.tsx`<br>根装配；无独立组件声明 | G/V · S E16 FLIP/塌缩复用 visualMotion/token；偏好/隐藏停止，缺 ResizeObserver 用 resize，缺帧 API 静态 | 实现已审阅；V 跨列 remount 焦点/选择/锚点/反向，未改成保 DOM 布局 | P1 · E05/E16/E17 |
| C058 · `app/pages/actionLabelDisplay.tsx`<br>`ActionLabel` | R · S ActionLabel 的图文表达；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核动词/对象与真实动作一致，非装饰箭头用 SVG | P1 · E04/E15 |
| C059 · `app/pages/goalThreadGrouping.tsx`<br>`ThreadList` | Q/V · S ThreadList 归组与原目标节点导航；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核当前/历史分组、节点移除与原现场定位 | P1 · E04/E05 |
| C060 · `appearance/AppearancePanel.tsx`<br>`AppearancePanel`, `ThemeModeCards`, `ThemeLivePreview` | F/G · S 模式卡/实时预览、主题/材质/字号偏好；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核放大/强制颜色/减少透明、设置应用失败与读位保持 | P1 · E07/E15/E17 |
| C061 · `appearance/AppearanceProvider.tsx`<br>`AppearanceProvider` | H · S 外观设置与系统 scheme 的统一投影；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核系统变更/多窗口/重挂载不丢草稿和 focus | P1 · E07/E17 |
| C062 · `appearance/AppearanceSlider.tsx`<br>`AppearanceSlider` | F/G · S 受控外观连续值；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核范围值/键盘/取消、字体放大不压没关键操作 | P1 · E06/E15 |
| C063 · `appearance/PaletteSelect.tsx`<br>`PaletteSelect` | Q/O · S phase/activeIndex、键盘与共享视觉收尾；事实：受控 props / 所属 hook（装配模块由子树承接）；S F5：移除私有退出 timer/强制 reflow，接 MotionSurface 和共享 layer/Tab/IME；原 ARIA listbox/选值保留 | 待核重复开合/丢 transitionend/当前选项消失/归焦 | P1 · E06/E16/E17 |
| C064 · `automations/AutomationCenter.tsx`<br>`Icon`, `AutomationCenter`, `Metric`, `Editor`, `AutomationDetail`, `RunsTable`, `RunReceipt`, `PageBack`, `FormSection`, `Field`, `Choice`, `Review` | Q/F/V · S 列表/Editor/Detail/RunsTable/RunReceipt、草稿与运行 API；接口：`automationRunsCancel`, `automationRunsGet`, `automationRunsList` 等；S F5：原生折叠接 MotionDetails，共享尺寸/透明度过渡、settled 后释放 overflow；原 summary/状态与读取回执保留 | 机器人壳新建进入 Editor 及舍弃返回已点查；E10 会话草稿/冲突核对、各 view 独立读状态、真实回执与刷新分开已审阅；V 未知创建/取消/时区/送达 | P1 · E10/E17 |
| C065 · `capabilities/components/CapabilityCard.tsx`<br>`CapabilityCard` | Q/A · S 受控能力摘要与打开详情；事实：受控 props / 所属 hook（装配模块由子树承接） | E15 受控 aria-pressed 已审阅；V 键盘发现/禁用原因、来源与实际能力区分 | P1 · E08/E15 |
| C066 · `capabilities/components/CapabilityDetailPanel.tsx`<br>`DetailList`, `CapabilityDetailPanel` | V/A · S 详情与展开 Manifest；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核长参数/缺字段、Manifest 不是当前授权、关闭回卡 | P1 · E08/E09 |
| C067 · `capabilities/components/CapabilityEmptyState.tsx`<br>`CapabilityEmptyState` | R/A · S 能力空态/引导入口；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核真空与失败区分、主动作与原因明确 | P1 · E08/E15 |
| C068 · `capabilities/components/CapabilitySection.tsx`<br>`CapabilitySection` | R/Q · S 能力分组容器；事实：受控 props / 所属 hook（装配模块由子树承接） | 容器交互态 N/A；待核标题层级/列表空与密度 | P1 · E07/E15 |
| C069 · `capabilities/components/CapabilityTabs.tsx`<br>`CapabilityTabs` | Q · S E15 复用 C210，共享 roving/方向/Home/End/RTL/IME/真实 panel；焦点浏览、显式激活 | G05/E15 实现已审阅；V 多实例/无可选项/读屏/数据读取 | P1 · E06/E15 |
| C070 · `capabilities/components/CapabilityWorkbench.tsx`<br>`CapabilityWorkbench` | Q/O/F · S 真实已安装数量 reader、未知值不显示零、失败重读；MCP/Skills 切换经 dirty guard，详情/上传状态沿原 | E15/E17 实现已审阅；V scope 变化/旧数量/失败与确认/恢复后焦点 | P1 · E06/E08/E15/E17 |
| C071 · `capabilities/components/QoderMarketplacePanel.tsx`<br>`SkillAvatar`, `DownloadIcon`, `QoderMarketplacePanel` | Q/F · S 搜索/分类/分页、详情/安装与项目列表；接口：`getQoderSkillDetail`, `installQoderSkill`, `listQoderTaxonomies` 等 | 待核旧搜索覆盖/离线/安装失败、安装目标明确 | P1 · E08/E09 |
| C072 · `capabilities/components/SkillDetailDialog.tsx`<br>`ScopeBadge`, `SkillDetailDialog` | V/O/A · S E15 原 scope 详情 reader/失败重读；启停等待真实回执后 accept 失效旧读取，失败保现场，写入中不外点/Escape 关闭 | 实现已审阅；V 卸载失败/未知/跨 scope/关闭焦点；安装和授权事实不合并 | P1 · E06/E08/E15 |
| C073 · `capabilities/components/SkillMarketplacePanel.tsx`<br>`DownloadIcon`, `SkillIcon`, `SkillMarketplacePanel` | Q/F · S Skills 市场分类/搜索/分页与安装；接口：`installSkillHubSkill`, `listSkillHubCategories`, `querySkillHubSkills` 等 | 待核无结果/失败区别、旧请求、安装回执/项目作用域 | P1 · E08/E09 |
| C074 · `capabilities/components/SkillUploadDialog.tsx`<br>`SkillUploadDialog` | F/O · S 文件上传、uploading/error、说明折叠；接口：`uploadSkill` | 待核格式/超限/取消/部分上传、成功依真实回执 | P1 · E08/E09 |
| C075 · `capabilities/components/SkillsInstalledPanel.tsx`<br>`SkillIcon`, `SkillSection`, `SkillsInstalledPanel` | Q/F · S E15 installed/available 独立 reader 保快照/真空，逐对象 pending/同步锁/真实回执；accept 失效旧读取，嵌套 Switch 键盘不激活卡 | 实现已审阅；V 外部变化/作用域/卸载/借用和未知回执；不新增幂等协议 | P1 · E08/E09/E15 |
| C076 · `capabilities/components/SkillsPanel.tsx`<br>`SkillsPanel` | Q/H · S E15 C210 有 panel 关联/roving/显式激活，原 revision/上传成功后进入已安装 | 实现已审阅；V 视图重挂载/搜索与阅读状态、实际上传/安装回执 | P1 · E08/E15/E17 |
| C077 · `chat/components/AutomationProposalCard.tsx`<br>`AutomationProposalCard`, `ProposalCard` | V/A · S 提案折叠、pendingAction/actionError；事实：受控 props / 所属 hook（装配模块由子树承接） | E10 同帧写锁/按提案隔离、后台不重置展开已审阅；V 提案失效/拒绝/真实创建回执 | P1 · E04/E10 |
| C078 · `chat/components/ChatSurface.tsx`<br>`ChatSurface` | I/V/O · S 经典任务现场、流式/权限/模型/Goal/附件与恢复装配；接口：`approveLocalAction`, `automationProposalAct`, `chatAbort` 等；S 流程入口以 showComposer=false 隐藏输入区，见 2026-10-28 补记；S F5：查找条保留表达载体，真实 open 决定交互层/查找高亮，关闭不等动画 | S E05 手势/快照/真实 turn 恢复移至 hook/seam，净减文件；V 压缩/虚拟/旧消费者 | P0 输入/决策，P1 阅读 · E02/E03/E04/E05/E06/E11 |
| C079 · `chat/components/ComposerDraftControls.tsx`<br>`ComposerDraftControls`, `ComposerDraftField` | I/Q · S 共享 composition guard、补全 Escape 保留正文；既有草稿 store/搜索接口；S F5：MotionSurface 统一入退场、关闭即 inert/aria-hidden、反向取消旧收尾；行为仍由原受控状态决定 | E03 实现已审阅；V OS 事件、快速第二 Enter、旧异步结果 | P0 · E02/E03 |
| C080 · `chat/components/ComposerTokenUsageDisplay.tsx`<br>`ComposerTokenUsageDisplay` | R/V · S 受控上下文用量；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核未知/估算/限制说明、不可用不渲染假零 | P1 · E08/E15 |
| C081 · `chat/components/ConversationAccessControl.tsx`<br>`ConversationAccessControl` | F/O · S 经典会话权限控件的加载/错误/禁用投影；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核实际 scope/撤回/失效与旧决定，不在 renderer 造许可 | P0 · E04/E11 |
| C082 · `chat/components/ConversationSearchPalette.tsx`<br>`BotSearchSections`, `ConversationSearchPalette` | Q/O · S 全局会话/机器人搜索、loading/activeIndex；接口：`conversationsList`, `projectAgentSearch` | S E06 保留 IME 优先和 Overlay 归焦；V 旧响应/无结果/来源定位 | P1 · E03/E05/E06 |
| C083 · `chat/components/CreateBranchDialog.tsx`<br>`CreateBranchDialog` | F/O · S 分支源/名称/push/upstream 受控表单；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核非法/重复分支、提交失败/未知、未保存关闭 | P1 · E08/E09 |
| C084 · `chat/components/EditProjectDialog.tsx`<br>`EditProjectDialog` | F/O · S 项目名/关联目录/主目录编辑与 busy/error；接口：`workspaceAddLinkedFolder`, `workspaceRemoveLinkedFolder`, `workspaceSetPrimary` 等 | 待核移除失败/dirty 关闭、当前 world 不被悄换 | P1 · E08/E11/E17 |
| C085 · `chat/components/GoalPlanPanel.tsx`<br>`GoalTaskStatusIcon`, `GoalContractSection`, `PlanProjectionSection`, `RunTraceItem`, `RunTraceSection`, `TaskNode`, `RunnerSection`, `VerifierItem`, `ExplorerItem`, `CompactApprovalBar`, `PlanCard`, `GoalPlanPanel` | V/F/A · S Goal/Plan/RunTrace/Runner/Verifier/Explorer 与真实批准/暂停/交回 API；接口：`goalPlansDiscardLine`, `goalPlansIsolate`, `goalPlansList` 等；S F5：收起时长取共享 token/watchVisualMotion，反向/隐藏/卸载取消旧收尾；立即 inert/aria-hidden，卸载清宿主 data-closing | 待核同事实投影、过期批准/手工标准、机器结束不等签收 | P0 · E04/E11 |
| C086 · `chat/components/MessageQueue.tsx`<br>`QueueDragHandle`, `EditIcon`, `TrashIcon`, `ForceSendIcon`, `MessageQueue`, `PEER_QUEUED_MESSAGE_DND_TYPE` | Q/G/F · S 待发消息拖动/编辑/删除/强发回调；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核键盘改序、pointercancel/卸载、强发作用域与去重 | P0 输入/P1 手势 · E02/E03/E06 |
| C087 · `chat/components/SelectionChatWorkspace.tsx`<br>`SelectionChatWorkspace` | I/O · S 持久选区子会话、draft/保存/待发文本与 parent 来源；接口：`conversationsGet`, `onConversationsChanged`, `selectionCreateChild` 等；S F5：真实草稿保存成功后才退场；失败/期间新编辑留现场与局部恢复，旧 parent/代次失效，重复关闭不重复保存 | 待核保存失败/原文失效、关闭回位/不覆盖已有草稿 | P1 · E02/E05/E09 |
| C088 · `chat/components/SelectionQuoteAction.tsx`<br>`SelectionQuoteAction` | A/O · S 选区定位、引用 API、busy/error/confirmation；接口：`conversationsGet`, `selectionQuote`；S F5：MotionSurface 统一入退场、关闭即 inert/aria-hidden、反向取消旧收尾；行为仍由原受控状态决定 | 待核键盘等价入口、失效 Range/滚动重定位与恢复 | P1 · E05/E06/E09 |
| C089 · `chat/components/Sidebar.tsx`<br>`PinIcon`, `Sidebar` | Q/F/O · S 经典 workspace/会话管理、搜索/菜单/改名/确认；接口：`onConversationsChanged`, `onWorkspacesChanged`, `openPath` 等；S F5：MotionSurface 统一入退场、关闭即 inert/aria-hidden、反向取消旧收尾；行为仍由原受控状态决定 | 待核键盘/拖动/上下文菜单、切换草稿和删除后归处 | P1 · E06/E11 |
| C090 · `chat/components/SidebarConversationRow.tsx`<br>`PinIcon`, `SidebarConversationRow` | Q/A · S 受控行、pin/选中/键盘与禁用；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核 hover 操作 focus 可发现、长标题/重命名/失效对象 | P1 · E06/E15 |
| C091 · `chat/components/SidebarWorkbenchCounts.tsx`<br>`SidebarWorkbenchCounts` | R · S 工作台数字摘要；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核计数与原清单同投影、过期不伪装最新 | P0 · E04/E11 |
| C092 · `chat/components/gitGlyphs.tsx`<br>`GitBranchGlyph`, `GitWorktreeGlyph` | R · S Git branch/worktree SVG；事实：受控 props / 所属 hook（装配模块由子树承接） | 纯装饰交互态 N/A；外层动作名称/状态文本须明确 | P2 · E15 |
| C093 · `chat/components/goal/ChatGoalApprovalCard.tsx`<br>`ChatGoalApprovalCard` | V/A · S 受控 Goal 批准卡、busy/error；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核旧计划/范围变化/拒绝/重试与真实决定回执 | P0 · E04 |
| C094 · `chat/components/goal/GoalActivityLabel.tsx`<br>`GoalActivityLabel` | R/V · S 真实 Goal 进展标签；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核等待/核验/未知区分，不用颜色独自表达 | P0 · E04/E15 |
| C095 · `chat/components/goal/GoalInvestigationCards.tsx`<br>`GoalInvestigation` | V/A · S 调查/探索卡与本地 dismiss；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核收起不改运行事实、失败/报告不可用与原任务 | P1 · E04/E11 |
| C096 · `chat/components/goal/SuccessCriteriaEditor.tsx`<br>`SuccessCriteriaEditor` | F · S 标准 draft/error、goalPlansRevise；接口：`goalPlansRevise` | 待核保存失败/并发修订/未保存离开与真实版本 | P1 · E04/E17 |
| C097 · `chat/components/markdown/InlineMarkdown.tsx`<br>`FilePathCode`, `WorkspacePathContext` | V/O · S 内联文本/文件路径、存在检查、图片预览与打开；接口：`openPath` | 待核缺失/无权限/旧预览/打开失败，来源可辨 | P1 · E09/E15 |
| C098 · `chat/components/markdown/MarkdownMessage.tsx`<br>`HistoricalPreviewBlock`, `CopyableCodeBlock`, `CodeBlockContent`, `MarkdownMessageImpl`, `MarkdownMessage` | V/A · S 富文本/历史预览/代码块/复制与展开；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核复制失败、长代码局部滚动、链接来源、静态阅读 | P1 · E05/E09/E15 |
| C099 · `chat/components/thread/AssistantContent.tsx`<br>`ToolProgressInline`, `LiveToolProgress`, `AssistantContentImpl`, `ProcessingDetailsSection`, `ThinkingTextGroup`, `TimelineGroups`, `ToolCallCard`, `CompactionSummaryCard`, `AssistantContent` | V/O · S 真实工具/思考/压缩详情、timeline 与 motion presence；事实：受控 props / 所属 hook（装配模块由子树承接） | E16 ThinkingOrb 按偏好/隐藏暂停已审阅；V 用户收起意图、真实工具/文本区分及其他状态循环 | P1 · E04/E05/E16 |
| C100 · `chat/components/thread/AttachmentStrip.tsx`<br>`AttachmentStrip`, `ResolvedImageChip`, `AttachmentThumb`, `PEER_ATTACHMENT_DND_TYPE` | Q/G/V · S 附件重排/缩略图/读取失败和 pending；事实：受控 props / 所属 hook（装配模块由子树承接） | E09 失败图片可进共享灯箱、解码故障/来源缓存隔离已审阅；V 键盘重排/拖动/缺失图/移除 | P1 · E02/E06/E09 |
| C101 · `chat/components/thread/BatchSearchToolCard.tsx`<br>`BatchSearchToolCard` | V/O · S 搜索调用批量展示、展开与 error/pending；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核失败/空结果分开、收起保留意图、参数证据可达 | P1 · E04/E09 |
| C102 · `chat/components/thread/ChatFindBar.tsx`<br>`ChatFindBar` | Q/O · S 查找使用 shared layer/IME、用户导航修订与后台高亮分开，reduce 不 smooth；S F5：查找条接 MotionSurface fade，关闭立即停 layer/高亮/检索并清查询；隐藏实例不清除别处高亮 | E05/E06/E17 实现已审阅；显式定位静态到位；V 未渲染范围/归焦/真实快捷键 | P1 · E05/E06 |
| C103 · `chat/components/thread/ChatHeader.tsx`<br>`ChatHeader` | F/Q/O · S 标题改名、菜单与模型/任务操作受控；事实：受控 props / 所属 hook（装配模块由子树承接）；S F5：MotionSurface 统一入退场、关闭即 inert/aria-hidden、反向取消旧收尾；行为仍由原受控状态决定 | 待核改名失败/dirty 退出、长标题与焦点 | P1 · E06/E08 |
| C104 · `chat/components/thread/ChatHeaderCapabilities.tsx`<br>`ChatHeaderCapabilities` | Q/O · S 当前能力/Skills 列表、启停/卸载与错误；接口：`disableSkill`, `enableSkill`, `listCapabilities` 等；S F5：MotionSurface 统一入退场、关闭即 inert/aria-hidden、反向取消旧收尾；行为仍由原受控状态决定 | 待核清单失败/实际 Projection、卸载后当前请求/焦点 | P1 · E08/E09 |
| C105 · `chat/components/thread/ChatTurn.tsx`<br>`StreamingElapsedTime`, `ChatTurnImpl`, `ChatTurn` | V · S 稳定 turn 展示、elapsed 与受控子内容；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核流式到持久身份、停止不完整、历史不重播 | P1 · E05/E16/E17 |
| C106 · `chat/components/thread/ContextAccountUsage.tsx`<br>`ContextAccountUsage` | V · S 订阅 quota 请求、状态与时间读数；接口：`llmGetSubscriptionQuota` | 待核过期/未知/请求失败与刷新，不推断计费 | P1 · E08/E15 |
| C107 · `chat/components/thread/ContextUsagePanel.tsx`<br>`ContextUsagePanel` | O/V · S 上下文用量锚定面板与定位；事实：受控 props / 所属 hook（装配模块由子树承接）；S F5：MotionSurface 统一入退场、关闭即 inert/aria-hidden、反向取消旧收尾；行为仍由原受控状态决定 | 待核无数据/过期、键盘入口/关闭归焦/长值 | P1 · E06/E08 |
| C108 · `chat/components/thread/ImageLightbox.tsx`<br>`ImageLightbox` | O/V/G · S 统一图片预览、适应/原尺寸、复制路径/打开；接口：`openPath` | G08/E09 读/解码错误、手动重读、绝对路径动作/复制打开失败已审阅；V 原尺寸/晚图/窄窗/归焦 | P1 · E09/E17 |
| C109 · `chat/components/thread/ImagePreviewBar.tsx`<br>`ImagePreviewBar` | Q/V · S 受控图片预览条；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核缺图/移除/文件名与外层可达名称 | P1 · E09/E15 |
| C110 · `chat/components/thread/InteractionToolCard.tsx`<br>`InteractionToolCard` | V/F/A · S 结构化问答/交互卡与 optimisticAnswer；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核选项/自由输入/失效/提交失败、乐观态不冒充决定事实 | P0 · E04/E11 |
| C111 · `chat/components/thread/MessageActionBar.tsx`<br>`MessageActionBar` | A/O · S 复制/删除确认反馈；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核复制失败、删除后焦点、hover 与 focus-within 可发现 | P1 · E06/E09/E15 |
| C112 · `chat/components/thread/MessageRail.tsx`<br>`MessageRail` | R/V · S 消息操作/元信息侧轨；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核放大/窄窗、操作发现与正文阅读不冲突 | P1 · E07/E15 |
| C113 · `chat/components/thread/MessageRichParts.tsx`<br>`MessageRichParts` | V/A · S 受控富消息片段与动作；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核部分数据/不可用操作、来源/Evidence 关系与长内容 | P1 · E04/E09 |
| C114 · `chat/components/thread/ModelSelectionPanel.tsx`<br>`EffortRange`, `RequestChannelToggle`, `ModelSelectionPanel`, `AnchoredModelSelectionMenu`, `ComposerModelMenu` | F/Q/G/O · S E08 已接入 PR197；服务商浏览无写入、受控选中、共享层级/键盘/动效；滑块保持至保存 Promise 收尾；E08-F2 支持控件忙态/错误提示与浮层反馈，选择锁定和恢复菜单分开；S F5：MotionSurface 统一入退场、关闭即 inert/aria-hidden、反向取消旧收尾；行为仍由原受控状态决定 | 实现已审阅；V 慢保存/失败关开/首读失败、真实 slider/取消、继承/长名/窄窗和跨窗口 | P1 · E01/E06/E08 |
| C115 · `chat/components/thread/PermissionGateStrip.tsx`<br>`PermissionGateStrip` | V/A · S E17 点击立即交原 onApprove/onReject/onApproveAlways，原展示对象同步防重；移除 useExitAnimation 派发延迟 | 实现已审阅；V 原宿主 approval/范围/迟到/撤权/失败；点击不创造 grant | P0 · E04；P1 E17 |
| C116 · `chat/components/thread/ReasoningEffortSlider.tsx`<br>`ReasoningEffortSlider` | F/G/O · S 强度选值、dragValue/dirty/saving 与浮层定位；事实：受控 props / 所属 hook（装配模块由子树承接）；S F5：MotionSurface 统一入退场、关闭即 inert/aria-hidden、反向取消旧收尾；行为仍由原受控状态决定 | 待核离散档/键盘/失败回读/拖动取消，复用统一模型入口 | P1 · E06/E08/E15 |
| C117 · `chat/components/thread/SkillCapsuleCard.tsx`<br>`SkillCapsuleCard` | V/O · S 技能摘要、展开与键盘；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核用户折叠意图/缺来源/长名，技能提示不是执行证明 | P1 · E08/E09 |
| C118 · `chat/components/thread/ThinkingTimeline.tsx`<br>`ThinkingTimeline` | V · S 真实思考/工具 timeline 的受控展示；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核等待/错误语义、不自动展开内部过程或重播历史 | P1 · E04/E05/E16 |
| C119 · `chat/components/thread/TokenUsageDisplay.tsx`<br>`TokenUsageDisplay` | V/A · S lastKnownContext 与 token 提示；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核 stale/估算/缺数据，不能把上一轮值当实时 | P1 · E08/E15 |
| C120 · `chat/components/thread/VirtualChatTurnList.tsx`<br>`VirtualChatTurnList` | V/G · S 虚拟消息列表/测量 seam；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核旧 index/图片晚到/字体变化/定位，保持阅读意图 | P1 · E05/E17 |
| C121 · `main.tsx`<br>根装配；无独立组件声明 | H · S 根挂载、主题和错误/确认 Provider 装配；事实：受控 props / 所属 hook（装配模块由子树承接） | 装配无独立交互态；待核启动失败仍有恢复入口 | P1 · E12/E15 |
| C122 · `project-agent/AppMenu.tsx`<br>`AppMenu` | Q/O · S 机器人壳应用菜单与键盘；E16/E17-F4 受控 open 与视觉保留分开，shared rise/fast fade、关闭立即 inert/aria-hidden，watchVisualMotion 收尾/取消，焦点保读位；S F5：MotionSurface 统一入退场、关闭即 inert/aria-hidden、反向取消旧收尾；行为仍由原受控状态决定 | 内容/diff 已审阅；V 开关/快速重开/reduce/隐藏/API 缺失、最上层 Escape/焦点、切经典/设置后返回 | P1 · E06/E11/E16/E17 |
| C123 · `project-agent/AttentionSheet.tsx`<br>`AttentionSheet` | Q/O · S 真实 attention 清单、loading/error/retry、事实订阅；接口：`onProjectAgentChanged`, `onProjectAgentConversationChanged`, `projectAgentListAttention` | 到期只作一次宿主重读及父计数刷新，真实事实更新清单；时钟偏差不反复轮询，失败保旧行、卸载清理 timer；V 失效行/计数同步/点回原任务/空态与错误 | P0 · E04 |
| C124 · `project-agent/BotAccessControl.tsx`<br>`BotAccessControl` | F/O · S 主 Bot 访问策略、加载/保存/失败/重试；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核继承/Full/Session/撤回真实范围，子任务不自造策略 | P0 · E04 |
| C125 · `project-agent/BotAvatar.tsx`<br>`BotAvatar` | R · S 头像读取与状态 SVG/材质；接口：`projectAgentReadAvatar` | E16 共享 observer/偏好/隐藏与 gaze 短路已审阅；V 缺图/无 observer/离屏和实际能耗 | P1 · E15/E16 |
| C126 · `project-agent/BotList.tsx`<br>`BotList` | Q · S 受控搜索/列表选择、组合输入保护；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核无结果/切换/搜索 Escape/长名称与选中消失 | P1 · E03/E06/E07 |
| C127 · `project-agent/BotListShell.tsx`<br>`BotListShell` | H/Q/O · S 机器人壳/新建/档案/历史/任务上下文装配；接口：`projectAgentMarkRead` | PR204 列表分隔条接共享取消/屏障/清理；a0ae1a33 移除经典自动化草稿 callback，基础导航/抽屉往返点查通过；待核跨 bot 草稿、嵌套 drawer/focus 与旧请求；不增长大组件 | P1 · E02/E06/E17 |
| C128 · `project-agent/BotModelControls.tsx`<br>`BotModelControls` | F/Q/O · S E08 配置与当前运行快照分开、受控下轮值/继承、atomic role patch；E08-F2 对话模型保存只在入口表达忙态，真实失败/待保存请求留提示，原浮层恢复 | 实现已审阅；V 保存失败关开/重试舍弃、投影迟到、范围收紧、running/next 对照 | P1 · E01/E08 |
| C129 · `project-agent/BotRow.tsx`<br>`BotRow` | Q/A · S 受控机器人行、键盘与行动权入口；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核需要你/进行中语义、hover 操作可达与长名 | P0 事实/P1 视觉 · E04/E07 |
| C130 · `project-agent/HistoryConversationList.tsx`<br>`HistoryConversationList` | Q · S 历史搜索/limit/加载/重试与键盘；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核空/无结果/加载失败区别、分页选择不跳 | P1 · E05/E11/E12 |
| C131 · `project-agent/HistorySheet.tsx`<br>`HistorySheet` | Q/O/V · S 历史列表/预览、继续确认、读失败/重试；接口：`conversationsGet`, `projectAgentContinueHistory`, `projectAgentListHistory` | 待核双击继续/旧预览/原身份、关闭回列表位置 | P1 · E05/E11/E17 |
| C132 · `project-agent/NewBotSheet.tsx`<br>`NewBotSheet` | F/O · S E08 复用 PR200、受控名称/规范化/IME/错误关联 | E08 实现已审阅；V 双击/无效名/绑定取消、未知或部分创建/列表读取失败 | P1 · E01/E08 |
| C133 · `project-agent/conversation/AgentActivityRow.tsx`<br>`AgentActivityRow` | R/V · S 命名活动/图标和真实 agent activity；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核同身份去重、未知/等待人/核验不混淆 | P0 · E04/E16 |
| C134 · `project-agent/conversation/ApprovalReceipt.tsx`<br>`ApprovalReceipt` | V · S approval/plan 真实回执，批准/拒绝/过期/取消独立文字 | E04 实现已审阅；V 范围/历史对象、策略变更与迟到 | P0 · E04 |
| C135 · `project-agent/conversation/BotAttachments.tsx`<br>`BotAttachments` | Q/V/O · S 附件列表/移除和共享灯箱预览；事实：受控 props / 所属 hook（装配模块由子树承接） | E09 图片/文本/元信息受控预览与移除归焦已审阅；V 故障/晚图/真实键盘；只读预览不构成 Evidence | P1 · E02/E09 |
| C136 · `project-agent/conversation/BotComposer.tsx`<br>`BotComposer` | I · S 受控正文/quote/附件、共享 IME、发送/停止；恢复责任在 kernel/store；悬浮表面见 2026-11-02 补记 | E09 受控引用按消息 ID 定位、移除回输入已审阅；G01/E03 沿用；V 附件读完/保存失败/真实 IME | P0 · E02/E03/E09 |
| C137 · `project-agent/conversation/BotConversation.tsx`<br>`BotConversation` | I/V/O · S 既有 quote/Evidence/配置恢复；E12 追读超批保消息，明确继续读取；E08-F2 设置反馈从对话布局移回模型控件 | a0ae1a33 修复消息/输入框同级重复 key；基础对话往返点查、渲染身份用例通过；E02/E08/E09/E12 已审阅；V 多批/源失效/换 bot 与迟到，不制造连续历史 | P0 输入；P1 · E05/E08/E09/E12 |
| C138 · `project-agent/conversation/BotMessageList.tsx`<br>`BotMessageList`, `SystemCard` | V/Q · S shared policy+有界 reading memory；恢复分批/取消、显式回最新、任务焦点只交接一次；E07/E17-F3 头像/名称与首段按共享 token 分组 | 本轮补原生 scroll 捕获实际手势后的阅读锚点；同帧最终几何有界复核，仅当前 pinned 贴底，离开释放帧；React 投递延迟仍保位置，卸载释放 listener；原生帧 receiver 用例及较早基础历史阅读/回最新点查通过；E09 定位状态与 E05/E06 沿用；本地 `ed0f81b4` 修复帧 API receiver，打开对话已作单路径恢复确认；V 手势取消/虚拟重测/晚图/完整恢复 | P1 · E05/E06/E09/E12/E17 |
| C139 · `project-agent/conversation/BotNarration.tsx`<br>`BotNarration` | V · S 公共叙述和 aria-live；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核流式广播频率、停止/完成保留叙述、无私有思考 | P1 · E04/E05/E16 |
| C140 · `project-agent/conversation/BotProcess.tsx`<br>`BotProcess`, `Preview` | V/O · S 过程预览/用时与真实记录；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核收起权、未知用时、历史重开不伪装进行中 | P1 · E04/E05/E16 |
| C141 · `project-agent/conversation/BotSelectionQuote.tsx`<br>`BotSelectionQuote` | A/O · S 选区与浮动引用位置；事实：受控 props / 所属 hook（装配模块由子树承接）；S F5：MotionSurface 统一入退场、关闭即 inert/aria-hidden、反向取消旧收尾；行为仍由原受控状态决定 | 待核键盘等价、Range 失效/滚动、引用源定位与 draft | P1 · E05/E06/E09 |
| C142 · `project-agent/conversation/CardView.tsx`<br>`CardView`, `CardDiagnostics`, `CardItem` | V/A/F · S busy/error；真实 approval 或回读当前卡；generic ok 只表示提交；新 props 优先 | 本轮 unknown 回执保留选择，canonical/received 才收起，沿原 inputId/answerTo 重试；动作前记焦点归属，reduce 即时移除也交本地输入，外移/后台撤销交接；E04/E16/E17 实现已审阅；G12 静态/异常收尾与原持焦点问题交本地输入；计划审批按既有关联 sessionId 展示任务标题并进入原任务详情，待决定与批准/拒绝继续采用宿主卡片和回执；V 快速变化/过期/迟到/真实焦点 | P0 决策/P1 降级 · E04/E16/E17 |
| C143 · `project-agent/conversation/CompletionReview.tsx`<br>`CompletionReview` | V/O · S 核验摘要展开与既有 review 投影；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核旧 attempt/partial/unverified 第一层可见、收起保意图 | P0 · E04/E09 |
| C144 · `project-agent/conversation/ContinuousReply.tsx`<br>`ContinuousReply` | V · S 连续公共回复与 live 状态，稳定对象组合；E07/E17-F3 别名锚点保原 ID 并定位于回复起点，不参与 flex gap；空正文载体不占位 | 内容/diff 已审阅；V 多别名/无正文失败/引用定位/读位，以及段落身份/晚到持久消息/停止与失败不重放 | P1 · E05/E16/E17 |
| C145 · `project-agent/conversation/DelegatedWork.tsx`<br>`DelegatedWork`, `WorkRow` | Q/V/A · S 子任务 WorkRow、状态与原任务入口；事实：受控 props / 所属 hook（装配模块由子树承接）；F5：关联任务及更多任务使用 C215，展开完成释放裁切 | 取消失败提示按实际文本可见区域检查，保留重试；V 同 lifecycle/cancelable、并行分组不误归属、嵌套展开 | P0 · E04/E06 |
| C146 · `project-agent/conversation/EvidenceList.tsx`<br>`EvidenceList` | V/Q · S 按 Evidence 引用读取来源；接口：`projectAgentReadEvidence` | E09 读取/重读、100 条请求/更多与不可操作禁用已审阅；V 来源失效/无权限/缺失/重复引用 | P1 · E09 |
| C147 · `project-agent/conversation/LiveReply.tsx`<br>`LiveReply` | V · S 真实活动和流式公共回复、aria-live；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核已停止/未知/持久接管不闪退/不重复播报 | P1 · E04/E05/E16 |
| C148 · `project-agent/conversation/QuoteChip.tsx`<br>`QuoteChip` | V/A · S 受控引用内容/来源/移除入口；事实：受控 props / 所属 hook（装配模块由子树承接） | E09 原 ID 定位与移除回 composer 已审阅；V 长引用/历史来源/失败仍保引用 | P1 · E02/E09/E15 |
| C149 · `project-agent/conversation/RecoveryHistory.tsx`<br>`RecoveryHistory` | V · S 既有恢复记录的只读投影；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核历史失败与当前恢复分开、无检查点不诱导自动重放 | P0 · E04/E12 |
| C150 · `project-agent/conversation/ReplyAnchors.tsx`<br>`ReplyAnchors`, `ReplyAnchorPreview` | Q/O · S 回复与输入锚点/预览；事实：受控 props / 所属 hook（装配模块由子树承接） | E09 消费者补定位失败/继续与手势取消，组件沿用真实原 ID；V 分页/原文缺失/键盘与读位 | P1 · E05/E06/E09 |
| C151 · `project-agent/conversation/ReplyBubble.tsx`<br>`ReplyBubble` | V · S 稳定回复气泡与受控内容；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核首次/历史/重连身份、字号/窄窗和静态终态 | P1 · E05/E07/E16 |
| C152 · `project-agent/conversation/ReplyContext.tsx`<br>`ReplyContext`, `ReplyDetailsContext`, `MemoryContext` | O/V/Q · S 回复详情/MemoryContext、pending/failed 和 memory 按需读取；接口：`projectMemoryList` | 待核来源 unavailable、收起/切 tab、返回同回复与焦点 | P1 · E06/E09/E10 |
| C153 · `project-agent/conversation/ReplyDetails.tsx`<br>`ReplyDetails` | V/O · S 过程/工具/恢复等按需详情、loading/error；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核详情失败不抹正文、保持展开/原回复定位 | P1 · E04/E05/E09 |
| C154 · `project-agent/conversation/ReplyPresence.tsx`<br>`ReplyPresence` | R/V · S replyPresenceState 复用 Activity/公开段落/回执；无 15 秒阶段覆盖，有正文普通过程静默，权限/恢复/停止明确；接收不冒充模型运行 | E04/E08-F1 已审阅；V 真实流转/未知/终态到卡、读屏/reduce；终态不转圈，未知刷新只重读 | P1 · E04/E08/E16 |
| C155 · `project-agent/conversation/UserBubble.tsx`<br>`UserBubble` | V/A · S sending/received/unknown 独立；unknown 同 ID retry，不制造执行中回复 | G01 实现已审阅；V 迟到/公共 echo 去重、重开静态与 arriving | P0 · E02/E16/E17 |
| C156 · `project-agent/diagnostics/ProjectDiagnosticsPanel.tsx`<br>`ProjectDiagnosticsPanel` | V/A · S 按需 diagnostics、busy/status/live 反馈；接口：`projectAgentDiagnostics`；S F5：原生折叠接 MotionDetails，共享尺寸/透明度过渡、settled 后释放 overflow；原 summary/状态与读取回执保留 | 待核失败/复制、长报告/敏感值和任务来源定位 | P1 · E12/E15 |
| C157 · `project-agent/drawer/AgentProcessView.tsx`<br>`AgentProcessView` | V · S 已命名代理的活动/错误过程视图；事实：受控 props / 所属 hook（装配模块由子树承接）；S F5：原生折叠接 MotionDetails，共享尺寸/透明度过渡、settled 后释放 overflow；原 summary/状态与读取回执保留 | 待核同一活动身份、后台不抢焦点/不展开私有过程 | P1 · E04/E05 |
| C158 · `project-agent/drawer/BotDrawerSegments.tsx`<br>`BotDrawerSegments` | Q/G · S roving/手动激活、RTL、手势死区、取消/失焦/lostcapture/Escape/卸载与 click 抑制 | E06 实现已审阅；V 手势结束竞态、多实例与 panel | P1 · E06/E15/E17 |
| C159 · `project-agent/drawer/BotHostControl.tsx`<br>`BotHostControl` | H/A · S 宿主身份/接管、busy/status 与实际 takeover；接口：`projectAgentTakeoverHost` | E08/E11-F1 实际旧 TUI→桌面交接，已读租约确认而非按点击判定；V 失效/拒绝/多进程竞争，未替换安装包 | P1 · E11/E12 |
| C160 · `project-agent/drawer/BotHostDeveloperControl.tsx`<br>`BotHostDeveloperControl` | H/Q · S 开发页选择 bot/宿主控制；接口：`projectAgentList` | 待核空/读取失败/旧选择、与公开控制语义一致 | P1 · E08/E12 |
| C161 · `project-agent/drawer/BotPolicyFields.tsx`<br>`BotApprovalFields`, `BotPolicyFields` | F · S E08 消费受控 profile/role models，失败保留模型请求；E08-F2 抽屉读写/恢复反馈归模型设置组；S F5：原生折叠接 MotionDetails，共享尺寸/透明度过渡、settled 后释放 overflow；原 summary/状态与读取回执保留 | 配置路径已审阅；V 不支持项/作用域/保存失败，权限/验收仍按 E04 | P0 决策/P1 配置 · E04/E08/E10 |
| C162 · `project-agent/drawer/BotProfileDrawer.tsx`<br>`BotProfileDrawer` | O/Q · S 五 tab、push/cover、focus scope、dock phase 与报告按需读；接口：`openPath`, `projectAgentGet`, `projectAgentListHistory` 等；S F5：cover 关闭按钮走 requestClose；push 观察真实 CSS motion 收尾，移除固定 360ms timer；保原宽度/双帧入场 | PR204 已汇入候选；先注册 Layer 再 autofocus，空 Layer 不拥有 scope；E06/E16/E17 push 可见性/偏好与退出 watcher 已审阅；V resize/反向/未保存与最终候选实机 | P1 · E06/E17 |
| C163 · `project-agent/drawer/BotSettingsTab.tsx`<br>`BotSettingsTab` | F/A · S E08 名称会话内 draft/读写反馈、concurrency 回执与策略动作锁/重试；E08-F2 模型反馈归自身设置组；S F5：原生折叠接 MotionDetails，共享尺寸/透明度过渡、settled 后释放 overflow；原 summary/状态与读取回执保留 | E08 实现已审阅；头像上传入口已按用户要求移除，保留重新生成/颜色；V 关闭返回、未知/删除归处/头像生成失败恢复；其他记忆目标编辑归 E10 | P1 · E08/E10/E17 |
| C164 · `project-agent/drawer/CoordinationDetails.tsx`<br>`CoordinationDetails` | V · S 真实协调日志/等待与决策细节；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核增量读取失败/旧 revision、执行与报告不同事实 | P1 · E04/E12 |
| C165 · `project-agent/drawer/EvidenceView.tsx`<br>`EvidenceView` | V/O · S Evidence/文件的受控详情；事实：受控 props / 所属 hook（装配模块由子树承接）；S F5：原生折叠接 MotionDetails，共享尺寸/透明度过渡、settled 后释放 overflow；原 summary/状态与读取回执保留 | E09 按 ref 读取/重读、元信息/缺失/不可用、错误保旧事实已审阅；V 权限/截断/旧源/局部阅读 | P1 · E09/E17 |
| C166 · `project-agent/drawer/MemoryTab.tsx`<br>`MemoryTab`, `MemoryScope` | Q/F/A · S 筛选/分页/编辑/固定/忘记/恢复/学习开关；接口：`projectMemoryEdit`, `projectMemoryExport`, `projectMemoryForget` 等；S F5：原生折叠接 MotionDetails，共享尺寸/透明度过渡、settled 后释放 overflow；原 summary/状态与读取回执保留 | G09/E10 读失败保快照、逐项/开关/导出回执、修订后关闭旧编辑已审阅；V 冲突/外部变更/新 ID/草稿/OS取消 | P1 · E10/E15/E17 |
| C167 · `project-agent/drawer/ObjectivesTab.tsx`<br>`ObjectivesTab`, `ObjectivesScope`, `ObjectiveCard` | Q/F/A · S 目标编辑/预算/自主性/暂停恢复、loading/error；接口：`automationsList`, `onProjectAgentChanged`, `projectObjectivesDelete` 等；S F5：原生折叠接 MotionDetails，共享尺寸/透明度过渡、settled 后释放 overflow；原 summary/状态与读取回执保留 | E10 逐目标写锁、会话 draft/expectedVersion、触发/观察 Evidence 与一次定位已审阅；V 冲突/失败/终态/送达 | P1 · E10/E17 |
| C168 · `project-agent/drawer/OverviewTab.tsx`<br>`OverviewTab` | V/A · S 项目/模型/主机概况与打开入口；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核未知/路径缺失/长值、跳转保留当前上下文 | P1 · E08/E12/E15 |
| C169 · `project-agent/drawer/SessionDetail.tsx` / `project-agent/drawer/ConversationScene.tsx`<br>`SessionDetail`, `ConversationSceneDrawer` | V/O · S 任务报告与嵌套 ConversationSceneDrawer，旧配置按需读；接口：`getSettings`, `llmListProviders`；S 流程查看输入区修复见 2026-10-28 补记；S F5：原生折叠接 MotionDetails，共享尺寸/透明度过渡、settled 后释放 overflow；原 summary/状态与读取回执保留；S F5：内部纯关闭/取消统一 requestClose，业务结果与导航沿原回执交接 | E09 原始 Evidence 预览入口已审阅；E05/E06 现场沿用；V stale/不可用报告、子现场草稿与读位 | P0 事实/P1 连续性 · E04/E05/E09/E17 |
| C170 · `project-agent/drawer/TaskVerification.tsx`<br>`TaskVerification` | V · S 核验/attempt 历史投影；未知历史不默认 failed；不写签收事实；S F5：原生折叠接 MotionDetails，共享尺寸/透明度过渡、settled 后释放 overflow；原 summary/状态与读取回执保留 | E09 checks/outputs 原始 Evidence 与输出摘要分别可达，E04 核验真源不变；V 旧 attempt/缺失/截断/签收 | P0 · E04/E09 |
| C171 · `project-agent/drawer/TasksTab.tsx`<br>`TasksTab` | Q/A · S 当前/历史/经典任务、resume 状态与错误；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核空/分页/恢复失败、生命周期判断不由名称推导 | P0 事实/P1 列表 · E04/E12 |
| C172 · `project-agent/onboarding/BotOnboarding.tsx`<br>`BotOnboarding` | F/O · S 机器人首次使用引导与受控动作；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核无模型/中断重开/取消、不伪造完成熟悉 | P1 · E08 |
| C173 · `project-agent/onboarding/ClassicShellNotice.tsx`<br>`ClassicShellNotice` | R/A · S 经典模式迁移提示；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核切换取消/恢复入口、提示不改原数据/权限 | P1 · E08/E11 |
| C174 · `project-agent/onboarding/UpgradeBanner.tsx`<br>`UpgradeBanner` | A/V · S 读取/更新 shell 设置、pending；接口：`getSettings`, `updateSettings` | 待核写失败/重复点击/关闭重开，不称未完成迁移已完成 | P1 · E08/E11 |
| C175 · `project-agent/state/TaskCancellation.tsx`<br>`TaskCancellationProvider`, `TaskCancelButton` | A/H · S 共享 cancel pending/failed、宿主 cancelable 与焦点收尾；接口：`projectAgentCancelSession` | 待核慢取消/失败/跨 bot、停止回复与取消任务明确分开 | P0 · E04 |
| C176 · `settings/UsageStatsPanel.tsx`<br>`GroupTable`, `TokenHeatmap`, `HeatmapDayStrip`, `TokenTrendChart`, `DayDetailPanel`, `UsageStatsPanel` | Q/V/G · S 分组表、热图/趋势、日期详情与 loading/error；接口：`usageGetDaily`, `usageGetDay`, `usageGetStats` | 待核空/过期/失败、图表键盘文字替代、单位与长值 | P1 · E08/E15 |
| C177 · `ui/boolean-controls/Checkbox.tsx`<br>`Checkbox` | F · S 原生 checkbox 语义与 SVG 勾选；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核 disabled/focus/indeterminate 需求、外层 label/forced colors | P1 · E06/E15 |
| C178 · `ui/boolean-controls/Switch.tsx`<br>`Switch` | F/A · S button role=switch/aria-checked、受控值与 disabled；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核忙态/保存失败不谎报已生效、名称和键盘 | P1 · E06/E15 |
| C179 · `ui/icons/PeerIcon.tsx`<br>`PeerIcon` | R · S 共享 SVG 图标注册；事实：受控 props / 所属 hook（装配模块由子树承接） | 装饰交互态 N/A；待核新图标来源/外层 aria-label 一致 | P1 · E15 |
| C180 · `ui/settings/SettingsGroup.tsx`<br>`SettingsGroup` | R/F · S E07 复用共享分组并消费 token 尺寸/焦点，与 SettingsRow 配合 | 容器交互态 N/A；E07 样式已审阅，V 长文/值列/放大/主题 | P1 · E07/E15 |
| C181 · `workbench/BackgroundRunDetails.tsx`<br>`BackgroundRunDetails` | V/A · S 后台运行结果/输出与复制错误；事实：受控 props / 所属 hook（装配模块由子树承接）；S F5：原生折叠接 MotionDetails，共享尺寸/透明度过渡、settled 后释放 overflow；原 summary/状态与读取回执保留 | 待核部分/截断/未知结果、来源回任务和复制恢复 | P1 · E04/E09/E12 |
| C182 · `workbench/BackgroundRuntimePanel.tsx`<br>`BackgroundRuntimePanel` | Q/V/O · S 后台运行选中/历史 limit/确认、loading/error/stale；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核取消与重试范围、读失败保原记录、关闭恢复焦点 | P1 · E04/E06/E12 |
| C183 · `workbench/GlobalBackgroundTasksButton.tsx`<br>`BackgroundRunsProvider` | H/A · S BackgroundRunsProvider 与全局运行入口；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核计数同投影、多窗口订阅清理、打开原任务 | P1 · E04/E11 |
| C184 · `workbench/OpenTargetSplitButton.tsx`<br>`EditorAppIcon`, `OpenTargetSplitButton` | Q/O/A · S 编辑器选择与受控打开目标、键盘/禁用；事实：受控 props / 所属 hook（装配模块由子树承接）；S F5：MotionSurface 统一入退场、关闭即 inert/aria-hidden、反向取消旧收尾；行为仍由原受控状态决定 | 待核编辑器失效/打开失败、菜单归焦/长应用名 | P1 · E06/E09 |
| C185 · `workbench/ResourceTabStrip.tsx`<br>`CloseIcon`, `ResourceTabStrip` | Q/A · S Arrow/Home/End/roving、真实 tab/panel ID、Delete/close 后相邻焦点 | G05 实现已审阅；V 动态新增/最后一个/异步关闭/多实例 | P1 · E06/E15/E17 |
| C186 · `workbench/SidebarResizer.tsx`<br>`SidebarResizer` | G · S shared resize session，capture/rAF/屏障、up 提交/其余撤销，键盘/范围/复原 | G06 实现已审阅；V guest/失焦/卸载/多指/重复收尾 | P1 · E06/E17 |
| C187 · `workbench/SidebarToggle.tsx`<br>`SidebarToggle` | A · S 受控侧栏开关；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核 aria-expanded/控制对象、focus/快捷键与阅读位置 | P1 · E06/E15 |
| C188 · `workbench/WorkbenchContext.tsx`<br>`WorkbenchProvider`, `WORKBENCH_DEFAULT_WIDTH`, `WORKBENCH_MIN_WIDTH`, `WORKBENCH_MAX_WIDTH`, `MAIN_MIN_WIDTH`, `MAIN_RESTORE_WIDTH`, `SIDEBAR_DEFAULT_WIDTH`, `SIDEBAR_MIN_WIDTH`, `SIDEBAR_MAX_WIDTH`, `SIDEBAR_COLLAPSE_THRESHOLD` | H/G · S 按 conversation 保存打开/标签/文档/浏览器、布局与 reveal；接口：`acknowledgeBrowserPanelReveal`, `initialSettings`, `onBrowserPanelRevealRequest` | 待核导航/resize/关闭保对象，不为视觉动作销毁 guest | P1 · E05/E12/E17 |
| C189 · `workbench/WorkbenchPanel.tsx`<br>`MaximizeIcon`, `RestoreIcon`, `WorkbenchPanel` | O/Q/G · S shared resize 撤销恢复阶段；键盘/范围/复原，tabs/panel 与隐藏 inert；保留稳定 guest key | G05/G06 实现已审阅；V guest 不销毁、local/root 两宿主、最大化/窄窗 | P1 · E06/E17 |
| C190 · `workbench/WorkbenchToggle.tsx`<br>`WorkbenchToggle` | A · S 受控工作台开关；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核名称/expanded、首次/重开 focus 与正确会话目标 | P1 · E06/E15 |
| C191 · `workbench/file-preview/DiffViewer.tsx`<br>`DiffLines`, `DiffFilePreviewPortal`, `DiffFileIndex`, `DiffViewer` | V/Q/O · S diff 行/文件索引与 hover preview portal；事实：受控 props / 所属 hook（装配模块由子树承接）；S F5：MotionSurface 统一入退场、关闭即 inert/aria-hidden、反向取消旧收尾；行为仍由原受控状态决定；悬停预览按当前锚点切换/移除，关闭销毁事件订阅 | 待核空/二进制/截断、键盘等价预览/原行定位与局部滚动 | P1 · E05/E06/E09 |
| C192 · `workbench/file-preview/FileKindIcon.tsx`<br>`FileKindIcon` | R · S 文件类型 SVG；事实：受控 props / 所属 hook（装配模块由子树承接） | 装饰状态 N/A；待核未知类型 fallback 和非颜色识别 | P2 · E15 |
| C193 · `workbench/file-preview/MarkdownDocument.tsx`<br>`Heading`, `CodeBlock`, `MarkdownDocument` | V/A · S 文档 Markdown、标题/代码块/复制；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核复制失败/长代码/链接、标题可定位与阅读保持 | P1 · E05/E09/E15 |
| C194 · `workbench/file-preview/SourceViewer.tsx`<br>`SourceViewer` | V · S 受控源码行与语法展示；事实：受控 props / 所属 hook（装配模块由子树承接） | 待核超长/截断/行定位/200% 放大与局部横滚 | P1 · E05/E09/E15 |
| C195 · `workbench/views/BackgroundThreadsView.tsx`<br>`BackgroundThreadsView` | Q/V/A · S shell tasks 列表、选中/停止 busy/error；接口：`listShellTasks`, `stopShellTask` | 待核停止未知/失败、不从输出文本推导终态、回原任务 | P1 · E04/E09/E12 |
| C196 · `workbench/views/BrowserView.tsx`<br>`IconBack`, `IconForward`, `IconReload`, `IconStop`, `IconGo`, `IconOpenExternal`, `IconGlobe`, `IconPlus`, `IconMore`, `BrowserPage`, `BrowserView` | F/Q/H · S BrowserPage/webview 事件、地址/导航/标签、菜单/导入/密码入口；接口：`captureBrowserPage`, `clearBrowserSiteData`, `openBrowserExternal` 等；S F5：MotionSurface 统一入退场、关闭即 inert/aria-hidden、反向取消旧收尾；行为仍由原受控状态决定 | S E06 资源 tab/panel、隐藏 guest；V Electron guest 焦点/拖动/生命周期、加载错误 | P1 · E06/E09/E12/E17 |
| C197 · `workbench/views/DocumentView.tsx`<br>`DocumentIcon`, `AddIcon`, `DocumentView`, `DocumentPage` | Q/V/O · S 文档/图片/diff、editor 默认值与受管文件读取；接口：`gitDiff`, `listEditors`, `openPath` 等 | E09 文档/图片/diff 独立读、过期预览/解码和外部打开恢复已审阅；E06 tabs 沿用；V 长内容/局部读位/归焦 | P1 · E06/E09/E17 |
| C198 · `workbench/views/FilesView.tsx`<br>`FileTreeIcon`, `RefreshIcon`, `NewFileIcon`, `NewFolderIcon`, `SearchIcon`, `TreeNode`, `FilesView` | Q/F/G · S 原 watch/readDir/mkdir/writeFile；E15/E17 C211 复用 IME，blur 不创建，显式创建/取消、同步锁/原 scope/失败留名/条件归焦 | 实现已审阅；V 目录读取/并发/重名/权限与完整树键盘；未新增跨项目持久草稿 | P1 · E06/E09/E15/E17 |
| C199 · `workbench/views/PasswordManagerPanel.tsx`<br>`PasswordManagerPanel` | Q/F/O · S 凭据列表/筛选/揭示/填充/保存删除、loading/error；接口：`deletePasswordVaultEntry`, `fillPasswordVaultEntry`, `listPasswordVaultEntries` 等；S F5：内部纯关闭/取消统一 requestClose，业务结果与导航沿原回执交接 | 待核锁定/揭示失败/超时与 dirty 离开，秘密不入日志 | P1 · E08/E09/E17 |
| C200 · `workbench/views/SessionImportWizard.tsx`<br>`SessionImportWizard` | F/O/H · S preflight→来源→站点→导入，OS 设置/拖动与错误；接口：`getAppDragTarget`, `getBrowserSessionImportPreflight`, `importBrowserSiteSession` 等；S F5：内部纯关闭/取消统一 requestClose，业务结果与导航沿原回执交接 | 待核取消/部分失败/过期权限/返回步骤保选择 | P1 · E08/E09/E17 |
| C201 · `workbench/views/TaskMonitorRailView.tsx`<br>`BranchIcon`, `FolderIcon`, `DeviceIcon`, `TerminalIcon`, `HammerIcon`, `GlobeIcon`, `ArtifactIcon`, `CheckIcon`, `MonitorSection`, `MonitorRow`, `TaskMonitorRailView` | Q/V/O · S 真实任务/运行/产物 rail、展开和 motion presence；事实：受控 props / 所属 hook（装配模块由子树承接）；S F5：保留现有可逆 presence，真实 visible=false 即 inert/aria-hidden，退出不保留可操作旧控件 | E16/E17 presence.cancelExit 防旧退出移除重开 rail 已审阅；V 当前对象失效/停止确认/真实反向 | P1 · E04/E05/E09/E16 |
| C202 · `project-agent/conversation/InputRecoveryNotice.tsx`<br>`InputRecoveryNotice` | I/V/A · S 真实加载/保存错误/冲突和 unknown pending、原 ID 手动重试；事实：shared recovery snapshot | 实现已审阅；V 非就绪阻止提交、冲突保留、迟到与静态状态 | P0 · E02/E03 |
| C203 · `project-agent/BotModelFeedback.tsx`<br>`BotModelFeedback` | F/V · S useBotModels 当前 workspace 首读/保存/错误/pending；E08-F2 对话不挂模型反馈段落，浮层不显示正常读写小字；真实失败/无模型/待重试留原浮层，抽屉反馈归模型组；失败与 pending 只留一组重试/舍弃 | 实现已审阅；V 截图/回焦/通知、慢保存/失败关开与恢复、换机器人/未知/范围变化；不把 pending 当 saved | P1 · E08/E15 |
| C204 · `ui/forms/FormFeedback.tsx`<br>`FormFeedback` | F/V · S 共享 loading/saving/dirty/error/stale/saved 与恢复；事实：传入结构化表达状态 | E07/E08 实现已审阅；V alert/status、重复通知/主题/读屏；不制造宿主成功 | P1 · E07/E08/E15 |
| C205 · `ui/forms/UnsavedChanges.tsx`<br>`UnsavedChangesProvider` | F/O · S 编辑器注册 dirty/busy/save/discard，导航请求待处理，安全初始焦点；事实：各 form snapshot；S F5：内部纯关闭/取消统一 requestClose，业务结果与导航沿原回执交接；未保存提示沿共享浮层降级的 Frost 中性抬升表面（chrome-raised），安全默认动作沿表单主按钮 | E08 实现已审阅；V 保存并继续/舍弃/取消/忙碌变更、层级/归焦/OS 卸载；不是持久草稿仓 | P1 · E08/E17 |
| C206 · `ui/settings/SettingsRow.tsx`<br>`SettingsRow` | R/F · S 共享可收缩行/label、说明与真实 control ID 关联 | E07 实现已审阅；V 放大/长值/窄容器；容器 pressed/busy N/A，由控件承担 | P1 · E07/E15 |
| C207 · `ui/resources/ResourceFeedback.tsx`<br>`ResourceFeedback` | V/A · S 共享读取/提交/取消/未确认/确认反馈；事实：传入 resource snapshot/action receipt | E09/E10 实现已审阅；V status/alert、后台不重复播报与恢复操作 | P1 · E09/E10/E15 |
| C208 · `ui/resources/ResourceEditor.tsx`<br>`ResourceEditor` | F/V · S 复用 editableResource 的会话草稿/失败/旧读取/元数据版本与显式舍弃；保存期间禁改；S F5：原生折叠接 MotionDetails，共享尺寸/透明度过渡、settled 后释放 overflow；原 summary/状态与读取回执保留 | E10 实现已审阅；V 保存/收起返回/冲突/旧记录、焦点与 IME；不新建持久路径 | P1 · E10/E15/E17 |
| C209 · `project-agent/drawer/EvidencePreview.tsx`<br>`EvidencePreview` | V/O · S 引用导航与共享 Drawer/EvidenceView，读取仍受既有 Evidence boundary 管理；S F5：内部纯关闭/取消统一 requestClose，业务结果与导航沿原回执交接 | E09 实现已审阅；V 多层/源失效/关闭归焦/辅助技术；不执行 Evidence 内容 | P1 · E09/E17 |
| C210 · `ui/forms/ChoiceStrip.tsx`<br>`ChoiceStrip` | Q/F · S E15 共享 tabs/radio、受控值与焦点分开、方向/Home/End/RTL/disabled/IME；tabs 显式激活、radio 只更新本地选择 | 实现已审阅；V 多实例/选项消失/读屏/真实触控；选值不是写入回执 | P1 · E06/E15/E17 |
| C211 · `workbench/views/FileEntryInput.tsx`<br>`FileEntryInput` | F/I · S E15/E17 composition/keyup、repeat、显式确认/取消、readonly busy 与错误关联；失焦保 draft | 实现已审阅；V 真实 IME/软键盘/待发重复/读屏与条件归焦；写入事实归父层原 IPC | P1 · E03/E15/E17 |
| C212 · `project-agent/drawer/BotDrawerResizer.tsx`<br>`BotDrawerResizer` | G/O · S PR204 宽度/键盘/默认值，合并后 usePointerResize 承接 capture/真实遮罩、Esc/失焦/取消/卸载恢复；关闭态禁用 | 已审阅；V 真实跨 guest/窄窗/读屏/拖动取消与宽度恢复，沿 PR207/213 最终候选 | P1 · E06/E15/E17 |
| C213 · `project-agent/conversation/ConversationRow.tsx`<br>`ConversationRow` | R/G · S 新输入/等待回复沿共享 motion-enter-layout 展开真实占位；原 key/DOM 保持，历史恢复/虚拟重挂载不重播 | 已审阅；V 最终候选帧连续性、窄窗与阅读锚点；reduce/隐藏/无 API 静态，终态不代表收到或执行 | P1 · E05/E16/E17 |
| C214 · `app/components/MotionSurface.tsx`<br>`MotionSurface` | O · S F5 单个原生 DOM 元素的最后已提交内容保留，无额外布局节点；共享 rise/fade，关闭即 inert/aria-hidden；watchVisualMotion 收尾、重开/卸载取消、ref 合并 | 内容/diff 已审阅；V 快速反向/StrictMode/晚结束、ref 所有权/键盘/读屏、reduce/隐藏/API 缺失与拒绝；不拥有选择、焦点、portal 或业务 | P1 · E06/E16/E17 |
| C215 · `app/components/MotionDetails.tsx`<br>`MotionDetails` | O/V · S F5 保留原生 details/summary、open/onToggle/ref，支持检测后的 intrinsic height/opacity/content-visibility 过渡；结束释放 overflow；旧收尾可取消 | 内容/diff 已审阅；V 嵌套/快速开合/动态内容/控件不裁切、原生键盘/辅助技术、reduce/隐藏/API 缺失；无支持直接原生静态 | P1 · E06/E16/E17 |
| C216 · `project-agent/conversation/BotWorkPanel.tsx`<br>`BotWorkPanel` | O/V · 公开注意力、原任务/followUp、真实步骤；稳定主对话与 Composer；Phase 2B 主区实测切换 `344px` 平贴栏与覆盖式模态抽屉，辅助区贴底，顶部保留入口与分布局开关 | PR #411 已测宽窄切换、防溢出、关闭归焦及 Core 静默更新读位；V 放大/缺 ResizeObserver、IME、并行流、切 Bot | P1 · E05/E06/E15/E17 |
| C217 · `project-agent/conversation/BotWorkSessionRow.tsx`<br>`BotWorkSessionRow` | V/A · session/status/followUp 原投影；原未决问答、当前步骤/核验进度、真实 Agent 身份与模型；只读展示，导航原详情；Phase 2B `MatterWorkList` 单列未认领旧会话，`MatterDetailView` 下钻 Run，原会话事实沿原入口 | 内容/diff 已审阅；V 人工门/技术卡点/停止未决、步骤完成与核验签收分开、长名称与旧投影；不新增决定或执行；PR #411 实测失败旧会话可读、显式认领分配编号并移除旧行，单顶栏下钻与快捷决定入时间线 | P1 · E04/E15 |
| C218 · `project-agent/conversation/BotWorkMaterials.tsx`<br>`BotWorkMaterials` | V/O · 真实产物与登记文件的来源/类型；已有 Overlay 预览宿主保存的图片/diff，当前文件经原资源工作区重读；Phase 2B 工作现场辅助区贴底。任务书与 Run 的产物和 Git 血统引用固定来源 | 内容/diff 已审阅；V 旧文件丢失/权限拒绝/无预览、同路径不同任务、多层归焦、深浅与强制颜色；预览不等同核验；PR #411 实测宽窄辅助区底距 `0px`、Git 血统一行铺满，长引用可重排 | P1 · E09/E15/E17 |
| C219 · `workbench/ResourceDocumentHeader.tsx`<br>`ResourceDocumentHeader` | R/Q/O · 文件身份、宿主相对位置/完整地址；受控模式、禁用原因与显式激活，沿共享 ChoiceStrip/MotionDetails/SVG；动作由原读取/草稿拥有者传入 | 内容/diff 自审及用户指定的真实源码、路径、键盘激活、340/420px 局部复看；V 历史/失败、200%/多语言/辅助技术、原生新窗口；不持有读取或写入真源 | P1 · E06/E09/E15/E17 |
| C220 · `workbench/ResourceReadState.tsx`<br>`ResourceReadState` | V · 真实读取、空比较/失败的统一层次；骨架不造进度，当前活动且 motionAllowed 才循环，减少动效静态可读 | 内容/diff 自审及真实首次加载/空差异截图复看；V 失败/过期、系统偏好/隐藏切换和辅助技术；状态结束由调用方事实决定 | P1 · E09/E15/E16 |

## 6. 非 TSX 交互 seam 与其他宿主

| 源码入口（代码仓相对路径） | 当前实现/状态责任 | 缺口或待核 / 排程 / 任务 |
|---|---|---|
| r/app/hooks/useMotionSettled.ts；MotionSurface/Overlay/BotProfileDrawer | S F5-I 按真实打开/对象代次观察 CSS 动画，落定后释放入场 fill/过渡；反向/隐藏/卸载取消旧收尾，无组件固定 timer | 本地验证按专项记录；V 安装版/真实辅助技术和其他宿主 · P1 E16/E17/E13 |
| r/app/state/closePreparation.ts；Overlay.tsx/Drawer.tsx | S F5 UI 关闭准备的 pending/代次隔离；同步 false、异常、拒绝均不启动退场，重复关闭合并；业务保存仍走既有 API | 四个纯关闭准备边界用例本次通过；V 真实编辑中关闭/旧 parent/卸载与迟到 · P1 E08/E16/E17 |
| r/ui/resources/resourceState.ts/useResourceState.ts；ResourceEditor.tsx | S E15 同步 snapshot/accept 供 Skills 确认后失效旧读；reader 按身份/请求 ticket 保最新，失败保旧快照；动作逐对象同步锁、取消/真实回执独立；editableResource 保非凭据会话 draft | E09/E10 实现已审阅；V 迟到/卸载/读写与刷新失败/取消 · P1 E09/E10 |
| r/chat/hooks/useTypewriterStream.ts；r/project-agent/state/useAvatarMotion.ts/avatarMotionRegistry.ts | S E16 静态/后台交出已有文本并停止帧；头像共享可见性/偏好与缺 API 静态，恢复不重放已结束退出 | B 级显示批次/顺序，其他 C 级；V 正文/思考/工具交接/取消与真实离屏 · P1 E16/E17 |
| r/automations/automationEditorState.ts/useAutomationResources.ts | S editor 会话草稿及原版本、bootstrap/runs/receipt 身份隔离；宿主仍决定调度/写入/通知 | E10 实现已审阅；V 冲突核对/未知创建/晚读取/部分失败；不自动重放 · P1 E10 |
| apps/tui/src/project-agent/projectReadState.ts | S 当前 workspace 只读快照，拒绝/异常与真空分开，失败保旧事实；不虚构编辑能力 | E10 实现已审阅；V 实际宿主/终端/范围切换 · P1 E10/E11 |
| r/app/state/useDesktopBootstrap.ts；r/project-agent/state/conversationPager.ts/useBotConversation.ts | S E12 reader 就绪/重试与预取失效；最近追读四页/保发布快照、手动继续，卡片事实独立，成功后才 markRead | G10/E12 实现已审阅；V 长突发/多批/失败/reduce/冷暖性能 · P1 E12/E17 |
| apps/tui/src/project-agent/tui-project-client.ts/cardFocus.ts | S 索引公共页 50 条/合并在途读取，不递归 stat 全树；close 保存成功才失效，旧结果不发布；纯 focus 意图不产生许可 | E11/E12 实现已审阅；V 切换/失败保存/原 ID/终端事件/大历史 · P1 E11/E12 |
| r/app/components/interactionLayers.ts；app/hooks/useInteractionLayer.ts/useFocusScope.ts；focusScope.ts | S 逻辑/DOM 父子、最上层与单次外点、modal inert/focusin、portal 归属/触发者恢复；旧 overlayStack 仅兼容查询 | E06 实现已审阅；V 嵌套/触发者失效/辅助技术/真实窗口 · P1 E06/E17 |
| r/app/hooks/usePointerResize.ts；app/components/selectionNavigation.ts | S 单指 resize capture/rAF/真实屏障/撤销与清理；共享选项导航只计算合法目标 | G05/G06 实现已审阅；V 跨 guest/取消/RTL/多指 · P1 E06 |
| r/app/state/motionEnvironment.ts/visualMotion.ts；app/hooks/useMotionAllowed.ts/useMotionPresence.ts；app/components/overlayCloseTarget.ts/anchoredOverlay.ts | S E16 偏好/隐藏订阅与幂等 finish/cancel，WAAPI ready/finished/拒绝/无事件有界收尾；Overlay/presence 复用，reverse 不调用旧关闭 | 实现已审阅；V 真实动画/竞态/源消失/反向与卸载；仅显示生命周期 · P1 E16/E17 |
| r/project-agent/conversation/useComposerAttachments.ts；state/useBotConversation.ts/useInputRecovery.ts；chat/state/composerPersistence.ts | S 附件串行读取、受控 draft/pending、旧经典持久 seam；新 seam 按架构契约隔离 | G01 实现已审阅；V 附件读入/写失败/切换 · P0 E02/E03/E09 |
| protocol/project-input-recovery；runtime-core/project-input-recovery；runtime-node/project-agent/input-draft-store；Desktop application service/IPC/preload | S workspace+surface manifest CAS/atomic、附件 blob、32 pending/96 MiB 引用上限；无 fs renderer 或自动重发 | V 同 ID/并发/损坏/写失败/限额/真实调用方策略；[存储契约](../../knowledge/architecture/project-input-recovery.md) · P0 E02 |
| r/chat/state/compositionGuard.ts；app/hooks/useCompositionGuard.ts | S composition/229/Process 优先，确认 Enter 直到 keyup；无 500ms 吞键窗口 | V 系统/浏览器事件顺序和 blur/卸载 · P0 E03 |
| runtime-node/project-agent/card-projection；r/project-agent/state/cardDecisionReceipt.ts；TUI host/card-actions | S 当前决定/核验/签收事实拥有投影；cancel 独立且不授予执行 | V 过期/迟到/旧记录/恢复、跨入口一致 · P0 E04 |
| r/project-agent/state/useBotModels.ts/botModelState.ts；chat/components/thread/ModelSelectionPanel.tsx/model-selection.css | S workspace pending、当前 profile/运行快照分开、真实回执；retry 只应用原编辑字段且保留无关最新配置 | E08 实现已审阅；V scope/迟到/切换/未知与既有 host 校验 · P1 E08 |
| r/ui/forms/editableResource.ts/useEditableResource.ts/useSettingsAction.ts/settingsNavigation.ts；app/hooks/useProviderCollection.ts/useProviderFormGuard.ts/useFallbackVisionSetting.ts；app/components/settings/routingDraft.ts | S 会话内非凭据 draft、真实读写回执/有界单次写、latest request、dirty 导航与 routing 最小 patch；敏感连接表单不入 cache | E07/E08 实现已审阅；V 宿主失败/外部配置/多阶段/OS 与进程重启限制；未新增 IPC/持久路径 · P1 E07/E08/E17 |
| r/chat/state/threadScrollPolicy.ts/streamingScrollScheduler.ts/threadReadingRestore.ts；chat/hooks/useThreadScrollGesture.ts；project-agent/conversation/useConversationWindow.ts；state/conversationReadingMemory.ts/conversationPager.ts | S 用户意图与几何分开、同帧调度、有界会话内锚点、分批恢复/中断、真实 turn 定位 | E05 实现已审阅；`ed0f81b4` request/cancel 显式 Window 接线，挂载与清理的防回退用例未运行；V 晚图/虚拟/源失效/压缩、OS 输入与完整恢复 · P1 E05/E13 |
| r/project-agent/conversation/useCardPresence.ts/useQuestionDismissal.ts；state/conversationMotion.ts | S G12/E16/E17 animateVisual 静态/缺 API/拒绝/fallback，反向与卸载取消旧收尾；只原持焦点才交本地 composer，真实 resolved 仍 props | 实现已审阅；V 连续卡片变化/旧 promise/静态终态/真实 IME 与焦点 · P1 E16/E17 |
| r/workbench/workbenchResizeStages.ts、browserPanelReveal.ts、browserSessionState.ts | 窄窗/分栏阶段、稳定 browser 顺序、会话身份 | G06；V iframe 越界/卸载与取消恢复 · P1 E06/E17 |
| r/app/fx/particleShatter.ts/useShatterExitCollapse.ts；styles/particle-shatter.css | S G11/E16 采样/引擎前置偏好检查，AbortSignal/隐藏停止捕获和帧，失败保真实源；collapse 使用共享终态/token | 实现已审阅；V 捕获/解码/CSP/API/卸载与实际签收事实独立 · P1 E16；装饰 P2 E14 |
| apps/desktop/electron/main/tray-controller.mjs、window-routing.mjs | 托盘/窗口路由；不是普通 DOM 组件 | V 跨窗口焦点、关窗/重新打开、原任务目标/错误 · P1 E11/E12/E17 |
| apps/desktop/electron/main/task-notification-broker.mjs、task-notification-policy.mjs；runtime-node 的 surfacing | 原生送达/去重/前台抑制与机器人送达策略各有职责 | V 各入口对同一事实不重复打扰，通知设置遵循真实 scope · P1 E10/E11 |
| apps/tui/src/index.tsx | S E11 单次模式切换，先 await client.close 保存成功再 unmount/释放 host；失败保原输入；退出 finally 保证 host drain | 实现已审阅；V 启动失败/并发退出/真实终端清理 · P1 E11/E12 |
| apps/tui/src/app.tsx | S PR198 精确 head 的经典 Enter/失败草稿/模式卸载已接入；仍沿普通 composer/选择器/状态面板 | 实现已审阅；V 真终端/IME/保存失败/队列/权限 · P0 E01/E03/E11 |
| apps/tui/src/project-agent/InputRecoveryStatus.tsx | S 显示保存失败/冲突、sending/unknown 和原 ID 恢复命令 | 实现已审阅；V 终端长文本与错误恢复 · P0 E02/E11 |
| apps/tui/src/project-agent/ProjectApp.tsx | S 既有本机 recovery/真实 receipt/E10 只读快照；E11 卡片焦点与编辑分开、原卡 ID/回输入、诊断与模式切换 | 实现已审阅；V 旧卡/重复键/失败保存/真终端/阅读 · P0 E02/E04；P1 E10/E11/E12 |
| apps/tui/src/project-agent/BotListView.tsx | 选择窗口/空态/行动权计数；Q | V 长名/范围变化/终端尺寸/选择锚点 · P1 E04/E11 |
| apps/tui/src/project-agent/BotConversationView.tsx | 公共回复/Markdown/引用/卡片，sticky scrollbox；V | V 用户读历史/新内容/分页、稳定消息身份与状态文字 · P1 E05/E11 |
| apps/tui/src/project-agent/CardLine.tsx | 编号/选项/选中/恢复卡及非宿主电脑批准提示；A/Q/V | V 旧编号/失效/自由回答/真实范围、键盘可达 · P0 E04/E11 |
| apps/tui/src/b3-wordmark-view.tsx | 品牌文字显示；R | 纯装饰动作态 N/A；V 窄终端/无颜色/不拖慢可用 · P2 E11/E16 |
| apps/tui/src/composer-status-view.tsx | 受控输入/上下文状态；R/V | V 未知/限流/上下文估算、长状态不挤没输入 · P1 E08/E11 |
| apps/tui/src/goal-status-view.tsx | Goal/runner 状态显示；V | V 决定/执行/核验/签收区分、窄终端静态可读 · P0 事实 E04/E11 |
| apps/tui/src/markdown-view.tsx | Markdown/代码的终端表示；V | V 长行/链接/流式/终端宽度/选择复制；不逐 token 重播 · P1 E05/E09/E11 |
| apps/tui/src/themed-primitives.tsx | ThemedText/Textarea 等宿主原语；H/R/F | V 无颜色/主题/IME/终端输入兼容；不复制桌面像素 · P1 E03/E07/E11 |
| apps/tui/src/thinking-view.tsx | 受控思考/过程显示；V | V 收起权/真实状态/历史恢复，装饰循环可静态 · P1 E04/E11/E16 |
| apps/tui/src/composer-submit.ts、runtime-controls.ts、surface-state.ts、tui-shutdown.ts、conversation-scroll.ts | 已有普通输入提交、键名、生命周期/退出与滚动 seam | V 不将经典修复泛化到 ProjectApp；按宿主判断 IME 能力 · P0 E03/E11 |
| apps/tui/src/approval-card.ts、user-input-card.ts、goal-status-panel.ts、command-registry.ts | 经典权限/自由输入/目标/命令选择 | V 回答/批准分离、无宿主权限、旧决定/未知结果 · P0 决策 E04/E11 |
| apps/tui/src/cli-argv.ts、cli-exec.ts、cli-exec-goal.ts、cli-output.ts、cli-exit.ts、cli-update.ts；packages/npm-cli 的安装/更新入口 | 帮助、参数、headless text/json、退出码、更新；无图形页面 | V 非 TTY/SIGINT/超时/无权限/部分结果；H/P/F/S 动画 N/A · P1 E11/E12 |
| apps/tui/src/acp/stdio.ts、agent.ts、permission.ts、updates.ts | ACP 是机器协议入口，现有 adapter 负责状态/批准 | V 不把聊天文本当许可/结果；断开/取消/错误的消费者语义 · P1 E04/E11 |
| apps/gateway/src/web-surface.mjs | S E15 字体/几何/焦点/原生表单角色适配、粗指针与强制颜色；E11 设备失败保快照、授权读取错误不作空；保原 device/workspace，任务晚 JSON/改目标/退出身份隔离 | 实现已审阅；V 配对/移动/过期/拒绝/焦点；其余 palette/200%/实际对比度待 E13 · P1 E11/E15/E17 |
| apps/gateway/src/project-web-surface.mjs、project-web-client.mjs、project-web-state.mjs | S E11/E12 深模块承担会话 history/ID 去重/显式缺口、阅读锚点、scope ticket、IME 与原回执/草稿；同源 CSP/原 HTTP 边界 | 实现已审阅；V 真实浏览器/软键盘/读屏/旧源/重载限制；不新增远程授权 · P1 E02/E11/E12/E15/E17 |
| apps/gateway/src/account-*.mjs、remote-project-http.mjs、remote-task-router.mjs；desktop runtime-gateway/remote-project-access.mjs | 支撑上述页面的账号/授权/设备连接/结构化 API | 本轮只读作事实源；缺 UI 事实才按 A/B 补契约，不为统一外观改安全策略 · P1 E11 |

## 7. 发布覆盖映射与维护

| 本矩阵范围 | 既有 acceptance-test-guide 入口 / packet 场景族 | 新增或仍待明确的证据 |
|---|---|---|
| P01–P06/P18/P55 | A–D/K/L；startup、composer-*、history-*、conversation-*-failed | G01/G03 的跨切换草稿、未知回执去重、IME 事件序列；原生窗口/托盘焦点 |
| P07/P10–P14/P17/P22/P24 | E–G；image-live-*、coordination-*、verification-*、completion-review-*、task-report-* | 列表/原卡/详情消费同一决定；迟到/失效/停止与取消、G12 无 API/取消终态 |
| P08/P13/P20–P27/P48–P54 | D/F/L/P；classic-*、conversationFlow/details、selection-* 等现有条件 | G05/G06/G07/G08 的键盘/拖动/错误/焦点；不能从截图推断已覆盖 |
| P15/P16/P29/P46/P47 | H/J/K；bot-memory、automation-* | G09/E10 读失败保旧事实、逐项回执/会话 draft 与未知先核对已审阅；V 自动化暂停/取消/实际重试和送达 |
| P28–P45 | I/O/P；providers-*、settings-floating-*、fallback-vision-*、ui-appearance-* | G04/G10；全设置 dirty 离开、复制失败、200% 字号、完整读屏与对比度 |
| P56–P77 | M/N；TUI 与远程专题记录、流程5 | 精确 PR198 head；真实终端组合输入/键名/卸载，浏览器软键盘、断联/登出/授权撤回 |
| 全部 UI/动效/过渡 | O/P、体系覆盖表 U/M/T 编号 | G11；无透明/强制颜色/减少动效、反向/卸载、JS API 降级、安装包/真实模型/日用；不可用时记录限制 |

上表是现有入口到新要求的映射，不宣称现有脚本已包含新增场景。E13 在实际发布卡中注明每个 matrix ID → 用例/脚本字段/人工步骤 → 候选 commit/包 → 结果与证据；无覆盖写待覆盖，不能填 Pass。沿现有 packet/review/verify，不再造第二套验收账本。

新增页面或组件时：先补对应 P/C 行、状态模板、事实源、失败恢复、UI/M/T 语义和工作包，再实现。拆分/移除组件时迁移原 ID 责任并记录原因；不按文件数量宣称规范符合率。日常只做内容/diff 审阅，完整测试与产品回归留到发布或用户明确要求。

## 2026-10-25 文档候选与相对来源（P06／E09，ADR108）

用户目的：点击回复中的真实文件引用，分支名不冒充文档入口，相对引用不因仓库归属不明而直接误报缺失。自动候选使用文件特征并尊重明确的分支语义；不在消息渲染时扫描磁盘。宿主先按 Bot 根解析裸相对路径，仅在 not_found 时检查已登记根／已确认 companion 的同一路径，返回至多 16 个经边界及真实文件检查的候选，正文为空，用户明确选择后沿原 file:read 重新校验。

显式 ./、../、relativeTo、仓库前缀和绝对目标保持原基准，不能失败后换仓库。来源选择沿同一抽屉，用户选择时焦点交稳定标题，关闭回原对话触发者；无背景夺焦、草稿或阅读位置变动。没有候选、权限不足、配置无效与越界保留具体原因，不新增授权根、IPC channel、模型工具或执行路径。

状态：实现与内容/diff 自审；文件识别、来源选择、候选再验证与读取管线用例已补未运行。已按明确授权正常重启实验室实例并确认原任务与成果保留，仅更新必要运行产物；本次提交限相关修复和文档，不发布。截图／交互及完整发布验收待 E13 或用户明确要求。

## C133 历史子任务动画与当前状态（2026-10-25）

用户目标：任务已完成或取消后，主对话保留“开始工作”历史但不再暗示仍在执行。AgentActivityRow 的历史文字继续取原 AgentActivity，动画单独按同一 sessionId 读取已有 BotWorkIndex；已知启动/运行/核验时活动，终态、等待、未知或快照读取失败时静态。保留原点击任务详情、消息身份、滚动/焦点和减少动效行为，无新操作、重试或写入入口。仅 C 级展示变更，内容/diff 已审阅，回归用例已补未运行；发布 E13 继续覆盖实时完成/取消、重启/分页、并行任务、不可读快照与减少动效。动效记录见 UI/动效/过渡覆盖表“历史子任务活动动画”。

## 2026-10-25 资源工作区首批接线（ADR109，未验收）

Bot 主会话新增非模态资源区、混合标签和启动器，接入网页/Markdown/源码/图片/目录/Git 比较。意图由显式点击或原 Browser reveal 协议承接；文件范围由宿主核对，展示不创建权限、执行或 Evidence。加载/拒绝/缺失/截断局部反馈，目录刷新失败保留前次树；当前任务与成果未重跑。

实施状态与剩余包见 [实施卡](../../playbook/resource-workspace-implementation.md)。本批仅内容/diff 自审与回归代码编写；未运行测试、截图/交互或真实模型验收，不能登记 G1–G5 范围内通过。


### 同日补记：用户授权提前验证

本批在隔离实例完成 335 项相关自动测试、桌面构建/类型/IPC 检查，及明暗主题各 10 个真实 Electron 合成场景。实施者查看宽/窄四张最终截图；修正透明顶部、标签对比度与局部横向定位，保留焦点/草稿和原 guest。分页来源遗漏和物理路径别名误拒绝已有后端回归。此为首批范围内有限验证与自审，仍非完整阶段/发布/独立验收；详情与未覆盖项见[实施卡](../../playbook/resource-workspace-implementation.md)。未重启日常应用或重跑现场任务。


### 同日补记：资源外壳与会话一致

资源区与会话面板共用 16px 连续曲线、10px 玻璃外缝、纸面/描边/阴影，消除平铺与旧灰底；单区返回条避开原生窗口按钮。明暗主题下并排、展开、窄窗文档/启动器几何核对通过，实施者查看八张最终截图；原生按钮位置由 Electron 坐标核对，非完整无障碍/发布验收。只变更表达与焦点承载，不改变任务状态或运行写入。详见[实施卡](../../playbook/resource-workspace-implementation.md)外壳补正记录。


资源工具栏补记：外缝与内部留白分开处理；按用户最新反馈，标题工具栏四周统一 8px，四个图标按钮固定 32×32px 并居中，嵌套区域不重复加 padding。明暗主题四种布局的按钮尺寸及扣除边框后的 8px 内边距实测通过，未改任务/权限/执行；本轮仅定向 UI 复核与自审，非发布验收。

资源工具栏背景补记（2026-10-26）：默认无填充；hover/pressed 复用共享按钮背景 token，focus-visible 轮廓保留。按钮尺寸、等距留白、操作语义与当前任务不变。仅内容/diff 审阅，未新增测试/截图验收结论。

资源并排补记（2026-10-26，T09/U 资源承载）：新开默认侧面，显式展开/恢复图标控制 maximized；先临时收机器人导航（保留恢复入口），确实不足才切单区。资源拖动/键盘按实际侧栏上限夹取，不触发旧工作台自动铺满，保留焦点、原宽度偏好和各领域状态。当前为实现与内容/diff 自审，新增用例未运行；不沿用先前候选的截图通过结论。详见[实施卡](../../playbook/resource-workspace-implementation.md)。

资源启动器补记（2026-10-26）：输入框与入口改为共享密度、单列透明列表，保留 16px 圆角与 hover/pressed/focus；移除主动根目录探测的笼统健康文案，实际读取仍按当前 Bot 范围核对，错误局部按宿主 status 表达并可重试。隐藏启动器不主动核对最近文件。仅实现及内容/diff 自审，未新增测试或截图通过结论；详见[实施卡](../../playbook/resource-workspace-implementation.md)。

资源测量补记（2026-10-26）：当前实例确认 compact=true / maximized=false 的错误整页状态；未测量不再按 0 宽判窄窗。callback ref 绑定实际容器，打开/激活后重测，隐藏/脱离的零尺寸不覆盖可用测量。日常暗色宽窗已点查侧面打开及主动展开/恢复，最终两栏可见；自动回归断言已补未运行，非完整产品验收。原应用进程及任务/成果未重启重放；详见[实施卡](../../playbook/resource-workspace-implementation.md)。

资源顶栏/退场补记（2026-10-26，T05/T09）：设置与工作区使用有名称的 32px 纯图标，工作区最右，真实展开态独立表达。关闭立即交还交互与焦点，useMotionPresence 保留同 owner 的 inert 呈现，集中横向收拢/既有淡出归还空间，保留领域实例；重新打开/切 Bot 撤销旧退场，减少动效由共享收尾落静态终态。暗色宽窗入口/关闭焦点/重新打开已点查，未逐帧度量或运行完整回归；实施和未覆盖项见[实施卡](../../playbook/resource-workspace-implementation.md)。

设置分栏补记（2026-10-26，T05/T09）：push 的间距与宽度用同一 slow/decelerate token 过渡，settled 后保留键盘/重置过渡，pointer drag 直接跟手。既有会话几何层在真实宽度变化时优先保住可见段落，更新原行级锚点；主动滚动、追随最新意图、草稿/焦点不被布局接管。两项几何回归已补未运行；当前暗色宽窗只查看最终布局，非逐帧或完整动效验收，详见[实施卡](../../playbook/resource-workspace-implementation.md)。


### 2026-10-26 第一阶段查找与比较补齐（未验收）

P06/U09/T03/T04/T08/T09 资源路径：显式有界搜索、同轮歧义候选与独立查找动作、实时 Activity 成功文件来源投影、Diff 选择索引/完整正文/任务事实来源及目录面包屑已接线。所有文件/目录/比较读取仍由当前 Bot 宿主 resolver 核对，缺服务/来源/基准失败关闭；不新增根、权限、执行、写入或验收真源。切 owner 撤销旧查询，任务来源消失不残留旧比较；用户明确刷新/选位置，不后台抢焦点或自动搜索。新增契约/状态回归仅编码未运行，当前仅内容/diff 自审，不沿用旧候选的通过结论。正常重启后方能加载完整宿主更新；本轮不重启现场或重放成果。范围与待验收项见[实施卡](../../playbook/resource-workspace-implementation.md)。

第一阶段收尾补记：文档静态图片显式导航、来源先确认再读取、起始行与模式读位、不可静默移动的比较基准、多比较独立标签/最近重核、目录请求代次与宿主枚举限额已接线。依 ADR109 §24 延伸现有 DocumentSession 导航/比较描述及 FileAccess 只读 port，无新增物理存储、允许根或模型工具。源码用例已补未运行，状态为内容/diff 审阅，仍待 G1–G5/G6 基础真实交互验收；不把旧测试或几何替身登记为当前产品通过。

2026-10-26 验证更新：本批已实现路径的 240 项模块测试和明暗各 18 项真实 Electron 基础联调通过，16 张截图完成实现者自审；重复行定位意图和紧凑页横移均有实景失败后修复、复测记录。未扩大为完整 G0–G8、真实模型、安装包或无障碍通过；原任务/成果未重跑，见[验证记录](../../playbook/resource-workspace-stage1-validation.md)。

合并前复核补记：稳定收起的资源纸面边框不再贡献父层可滚动宽度，避免局部滚入引起整页 2px 横移；退出期保留原裁剪责任。真实 Chrome 几何回归与第一阶段 241 项测试通过；CI 严格图标分隔符、按钮名称定位及实际画布检查的适配记录见上述验证记录，不扩大允许根、权限或执行。

任务来源合并复核：按 ADR109 §25 由宿主复核 Session/GoalPlan 与 deliveryBinding，只读访问所属隔离工作树；task 来源保留到比较/文档/相对链接/最近记录与恢复。非法来源失败关闭，不提升全局根或工具权限。243 项模块测试、明暗各 19 项真实资源联调通过；最终提交的全量 CI 以验证记录为准。

### 2026-10-26 R5-01 文件版本与阅读恢复（实现自审，未验收）

P06 / C 文档阅读路径：宿主确认本机来源/资源身份与实际字节版本，刷新发现变化保留原正文，由用户明确加载当前版本；拒绝、来源变化和旧服务局部反馈，不扩大允许根。DocumentSession 沿现有设置保存观察回执与最多 12 组版本/模式坐标，不保存正文或权限事实。隐藏/切换使旧代次失效，不改变 Composer、任务或执行。用例已补，测试/实景未运行，不沿用第一阶段通过结论。范围及 O1–O7 见[实施卡](../../playbook/resource-workspace-r5.md)；Git 历史正文、网页/目录恢复未交付。

同日截图验证更新：用户明确要求后，最终候选 51 项模块测试、Desktop 构建/类型检查和真实 Electron 明暗各 6 组断言通过。11 张图由实施者逐张自审；实际覆盖变化保旧、显式采用、失败重试、范围拒绝与设置落盘后进程重启读位恢复。初读错误保留 alert，已有正文的刷新失败用 status。非独立、非全部 O1–O7 实景或发布验收；未操作个人任务，详见上述实施卡验证节。

### 2026-10-26 R5-02 历史正文（实现自审，未验收）

P06 文档/比较路径与新 DocumentHistoryTools：完整 SHA 的历史文件和 live 并列；提交比较提供准确路径的起点/终点正文入口。宿主先核范围，再读准确提交普通 blob；历史缺失不以当前正文替代。恢复/最近保留仓库提交，嵌套本地链接沿同一提交，目录/符号链接/子模块有局部说明，Git 安全读取不支持时失败关闭。复用 MotionDetails、现有按钮/图标/来源反馈；不发送模型消息或改变任务。已编写回归用例、内容/diff 自审；未运行构建/测试/截图，不沿用 R5-01 的 11 图。见 [R5-02 实施卡](../../playbook/resource-workspace-r5-history.md)。


### 2026-10-26 R5-03 网页与目录现场（实现自审，未验收）

P06：目录来源/展开/选择/过滤/坐标按 Bot 与宿主确认的根恢复，失败不换来源、用户操作中断迟到恢复、目录跳转请求只消费一次。网页活 guest 与 URL 重建明确分级，真实崩溃局部失败并显式重试；不自动写入或导航重放。 已编写前后端回归用例并作内容/diff 自审，未运行构建、类型/测试或截图，不沿用 R5-01 的通过结论。见 [R5-03 实施卡](../../playbook/resource-workspace-r5-recovery.md)。


### 2026-10-26 R5a 统一详情承载（实现自审，未验收）

P06 / Bot 信息、回复依据、任务详情：单个资源框架承载，typed domain ref 与一层返回，不持有执行真源。工作现场保留原子会话，任务/核验/目标 Evidence 同区读取；文档/目录携带结构化任务来源，非法恢复不降级 Bot scope。机器人按钮按实际可见领域高亮；启动与切 Bot 收起。 已补回归用例并作内容/diff 自审；未运行构建、类型/测试、截图或交互，不登记为候选/发布验收通过。子会话 guest 前台接续仍属 R5w2。见 [R5a 实施卡](../../playbook/resource-workspace-details.md)。


### 2026-10-26 R6 只读适配与安全退化（实现自审，未验收）

P06 文档/源码/图片/Diff：HTML/SVG 只读源码，Markdown 外部图片显式导航、本地路径不自动探盘；图片文件头/尺寸/解码失败局部反馈与有界缩放。文档/源码/Diff 展示预算明确，复杂与混合元数据 Diff 保原文，无假行号；文件索引提供持续点击阅读，来源消失不替换。沿 Frost/SVG 与原工作区，不新增动效、权限或执行/版本真源；切图隔离迟到事件，不重跑任务。已补回归用例并作内容/diff 实现者自审，未运行构建、类型/测试、截图或交互，不登记为候选/发布验收通过。PDF/Office、ICO/AVIF 未新增正文/图片适配；详见 [R6 实施卡](../../playbook/resource-workspace-rendering.md)。


### 2026-10-26 R5 / R5a / R6 定向组合验证

资源路径当前组合完成 338 项模块、Desktop 构建/类型、架构/UI/IPC 检查，明暗 30 组真实隔离 Electron 联调通过。31 张截图逐张实现者自审；覆盖版本保旧与独立读位、同提交历史导航、目录进程恢复、设置草稿返回、静态呈现、图片局部失败及真实 guest 保活/URL 恢复/崩溃重试。不是独立审查、安装包/真实模型验证或完整阶段/发布验收；保存前强制结束、任务/Evidence 全流程及完整 IME/读屏/减少动效等限制见 [组合验证记录](../../playbook/resource-workspace-r5-r6-validation.md)。个人现场与任务不动，没有成果重放。


### 2026-10-26 R6a 辅助导航与比较增强（源码完成，待验证）

P06 资源导航与比较：宽资源纸面内展示右侧单实例文件树或当前比较索引，窄栏保留独立入口；项目/知识库/任务比较独立保留来源与完整基准。前台检查默认关，沿原 scoped 读取；隐藏/失焦/切 owner 停止新轮次，失败保旧。比较新结果先作为候选，用户明确加载，所选文件消失不自动替换。仅导航和读取投影，无新 IPC/权限/写入；沿既有中速动效及减少动效终态，主会话/guest 不迁移。已编写模块用例并作内容/diff 自审；本包未构建、测试或截图，上一轮组合通过不覆盖本包。详见 [R6a 实施卡](../../playbook/resource-workspace-navigation.md)。


### 2026-10-26 R6a 定向验证

348 项模块、Desktop 构建/类型、架构/UI/IPC 通过；明暗共 12 组生产 Electron 检查，16 图逐张实现者自审，覆盖单实例辅助导航、局部读位/键盘返回、真实变更/候选/失败保旧、多来源隔离、窄栏与 guest 保活。非独立/安装包/真实任务或完整发布验收。详见 [R6a 记录](../../playbook/resource-workspace-navigation.md)。后续 R7 不计入此结论。


### 2026-10-26 R7 交付关联与历史表达（源码完成，待验证）

P06 交付与资源关联：仅从受治理 UserArtifact 投影真实交付；宿主核 Bot/Plan/Session，错归属不回退；保存预览、历史正文缺失和当前文件分开。折叠记录接同一非模态工作区，引用对恢复后重核，不复制历史正文、扩大根、重跑成果或创建验收事实。复用 Frost/SVG、MotionDetails 与原读位/返回。已补前后端用例并作内容/diff 自审，R7 未构建/运行测试/截图；R6a 的 348 项/16 图不覆盖本包。详见 [R7 实施卡](../../playbook/resource-workspace-deliveries.md)。


### 2026-10-26 R5w1-01 归属基座（源码完成，未接产品入口）

P06 / 独立资源视图：Protocol 只读引用与有界导航、宿主 sender/view/window/generation Registry、准备限额/取消/迟到失效及固定 owner 已落源码；不持有许可/执行/正文/草稿。已补正反用例与内容/diff 自审，未构建/运行测试/截图。尚无原生窗口/preload/IPC/返回 UI 接线；不记为用户可用或新增 UI/动效覆盖，默认右侧形态不变。02/03 和网页 R5w2 仍待做。见 [R5w1 实施卡](../../playbook/resource-workspace-windows.md)。


### 2026-10-26 R5w1-02 原生只读窗口（源码完成，未验证）

P06：文档/目录/Diff 的显式原生副本入口、专用最小 preload 与 resource role、原 scoped Reader 的每次归属核对、真实路径回执、加载/失败/关闭清理已接线；默认继续右侧展开。复用 Frost/SVG 与既有只读 Adapter，无新增装饰动画。基础返回原 Bot 与文档独立读位已接；目录/比较精确锚点及重启连续性仍欠 03。已写用例并作内容/diff 自审，未构建/测试/截图，不记为产品验收；旧 R6a 通过不覆盖本包。详见 [R5w1 实施卡](../../playbook/resource-workspace-windows.md)。


### 2026-10-27 R5w1-03 阅读连续性（源码完成，未验证）

P06：目录复用树及有界恢复、比较选择/相对锚点、文档分模式位置、原视图与副本分离、串行 checkpoint、原 sender 双向返回确认、原生关闭有界收尾、SettingsStore 阅读记录及显式重启恢复已接线。修正 02 私有 root/target 回执漏传；不扩大权限、不恢复任务/重跑写入。没有新增装饰动画或默认覆盖形态；关闭/超时只退休呈现，减少动效与静态终态沿共享组件。已写前后端用例、作内容/diff 自审，未构建/测试/截图，不登记产品验收通过。R5w2 网页实例接续仍待做。见 [R5w1 实施卡](../../playbook/resource-workspace-windows.md)。

### 资源工作区 R5w2（2026-10-27，源码审阅，未验收）

网页工具栏新增显式“另开网址副本”，主视图保留；独立最小 chrome 与受隔离网页、真实加载/崩溃/失效、用户返回源标签或已关闭提示。窗口 owner/generation、Registry 单目标、原生失效不降级新实例，见 ADR109 §36 与 playbook/resource-workspace-browser-windows.md。未运行本包测试/原生交互，不继承 R6a 通过；没有恢复或重跑个人任务。

### R8 输入与主窗口选区子集（2026-10-27，部分源码，未验收）

明确资源/版本/范围和主 Bot 收件对象，复用可移除 Composer 引用卡、本机输入恢复、幂等队列及 user-role 历史投影；预览与选择不发送，正文/Diff 无可靠映射时为讨论引用。主窗口文档/具体比较已接，目录/网页/原生交接仍待 R8-03；不是整包验收。见 ADR109 §37 与 resource-workspace-feedback.md。仅源码审阅/用例编写，测试及产品验收未运行。


### R8-03 目录、网页与独立窗口引用（2026-10-27，源码完成，未验收）

P06：目录有限清单、网页真实菜单选区/iframe 来源、原生读取租约内引用、原主 sender 的 claim→持久输入草稿→回执已接线。固定主 Bot 与来源子会话分别表达，未确认保存不称成功，不自动发送或唤醒任务。 用例已编写；仅内容/diff 自审，未运行模块、前后端、焦点/IME/原生窗口或截图组合验收。见 [R8 实施卡](../../playbook/resource-workspace-feedback.md)；R9/R10 仍待实现。


### R9-01 正文草稿协议与状态（2026-10-27，局部源码，未验证）

仅补正文草稿/基础版本/写者租约/稳定修改 ID/未知结果的 protocol 与纯 kernel，尚无新增产品页面或可用编辑动作。状态约束保护后来输入、明确接管和恢复不重跑；实际持久化、主/原生窗口接线、IME/焦点/读位/冲突呈现仍待 R9-02/03。用例已编写但未运行，不登记静态或动态验收。见 [R9/R10 实施卡](../../playbook/resource-workspace-editing.md)。


### R9-02 本机正文存储子集（2026-10-27，源码完成，未运行）

补齐事务正文/基础版、写者宿主占有、稳定提交记录、未知结果保留、有限历史及明确清理语义；当前没有新增产品界面，不把数据存储完成当作 UI/原生/IME/焦点/动效验收。sender/lease/Reader/IPC 与编辑器仍待接线，原文件写入链仍关闭。用例已编写但未运行。见 [R9/R10 实施卡](../../playbook/resource-workspace-editing.md)。


### R9-02 宿主与本机意图 IPC（2026-10-27，源码收口，未运行）

真实 sender/窗口代次/原生读取租约、原始文本观察版本、写者显式接管、旧保存拒绝、取消/超时/迟到读取、保存摘要与不含正文/token 的状态通知已接线。正文仍属本机草稿，预览和恢复不执行文件写入；来源/收件变化不重定向。当前无新增可见编辑页面，R9-03 才落编辑器/IME/焦点/读位/关闭 flush，不能把本节当作 UI 或运行验收。用例已写，未运行。见 [R9/R10 实施卡](../../playbook/resource-workspace-editing.md)。


### R9-03 正文草稿编辑与恢复（2026-10-27，源码接线，未运行）

主窗口独立草稿标签与原生只读来源内编辑、本机自动保存/确认回执、双写者显式接管/内容冲突、恢复列表/只读留存历史及明确清理已接源码。IME 和原始换行分离，源光标/正文/比较读位各自保持；关闭/checkpoint 先安全 flush，失败保留输入和恢复入口。异步结果不跨 Bot 抢焦点；不改原文件、不发送、不启动任务，R10 受治理写回入口仍未开放。用例已编写/纳入组合清单，只做内容/diff 自审；未运行测试、截图/交互/原生联调，不登记动态验收。见 [R9/R10 实施卡](../../playbook/resource-workspace-editing.md) 和 ADR109 §38.7。



### R10-01 条件修改底层能力（2026-10-27，源码完成，未运行）

条件文件协议、人工提交专用 Manifest/Projection、共享 SDK/Node Host/Provider Adapter、同宿主 edit/write 互斥与权限后复核已落源码。部分写入/失败 fsync 保留 unknown，成功必须实际读回；不把按钮/草稿当许可，不把有限 Diff 当完整 patch，不改变主 Bot 的模型能力。当前没有开放提交按钮，R10-02 的真实授权/日志/Evidence 持久化与 R10-03 局部提交/只核对 UI 仍待实施。本段没有新可验收产品面；仅源码内容/diff 审阅和用例编写，未运行测试、截图/原生/前后端联调，不登记动态验收。见 [R9/R10 实施卡](../../playbook/resource-workspace-editing.md) 与 ADR109 §39。



### R10-02a 原始执行日志与只核对恢复（2026-10-27，源码完成，未运行）

新增严格实际 ToolCall/Grant/Result/Evidence 同源记录、后置治理记录、SQLite v2 保留迁移和有界容量预留；Provider 原始结果先落盘再执行 PostToolUse。文件实际结果与仍存活的后置治理分开，恢复/重复请求只查原操作；当前文件内容相同不构成成功证据，后来输入保留。prepared 明确撤回不伪造执行，已运行取消只用实际句柄。尚未接主应用实际 sender/view/source/policy/授权/受控 Evidence 读取，提交按钮继续隐藏；本段无新可验收产品面。源码内容/diff 自审、用例已写，未运行测试/截图/前后端或原生联调，不登记动态验收。见 [R9/R10 实施卡](../../playbook/resource-workspace-editing.md) 与 ADR109 §39.4。



### R10-02b 实际提交与授权接线（2026-10-27，源码接线，未运行）

宿主 view/writer/revision 固定意图、Reader/原生租约来源、实际 Bot 策略/ApprovalStore/独立资源 gate、challenge 身份/摘要/期限、原始执行记录受控读取已接主进程与 typed IPC/preload。等待授权不锁编辑；重复请求/恢复/核对不重写。真实 Hook 拒绝/超时保留原审批关联和负面空 scope，不变成虚假成功或未知。关闭草稿页不等于取消已确认提交，来源/窗口失效不重定向；应用关闭先收口实际句柄再关闭日志。提交/授权 UI 待 R10-03，未开放写回按钮；本段没有新增可验收产品面。用例已写、必要 preload 已生成，只做内容/diff 自审；未运行测试/截图/前后端/原生联调，不登记动态验收。见 [R9/R10 实施卡](../../playbook/resource-workspace-editing.md) 与 ADR109 §39.5。



### R10-03 局部提交与实际结果（2026-10-27，源码接线，未运行）

主/原生编辑器已接独立提交控制器和局部状态/授权/核对控件，右侧容器不变。保存版本固定、IME/后来输入保留，未知 nonce 不自动更换，后台/迟到响应不抢焦点或降级原终态。固定稿只读入口与实际 Result/Evidence 受控读取分开；正文清理不借回当前稿，实际有限 Diff 如实标预览。同窗实际 view 可恢复原 challenge，其他窗口只提示授权位置、不代批；内核同基础防重写，明确不同基础可做独立新修改而保留旧 unknown。成功不等于验证/签收，不产生任务运行或重放。Frost/ui-button/MotionDetails 与原 IME/读位 seam 复用；详情明确展开，无新增循环动画。源码用例和后端组合用例已写，必要 preload 已生成，仅内容/diff 自审；未运行测试/截图/交互/前后端/原生联调，静态实现不登记 G7/G8 验收。见 [R9/R10 实施卡](../../playbook/resource-workspace-editing.md) 与 ADR109 §39.6。

### R1–R10 跨阶段源码审阅：原生关闭检查点（2026-10-27，未运行）

最新入口/宿主/事实/恢复与用例落点见[源码覆盖表](../../playbook/resource-workspace-source-coverage.md)，历史验证不继承到当前累计候选。按 ADR109 §38.8 修正原生关闭：失败/超时保留窗口，迟到回执不能关闭，一次许可只消费一次，beforeunload 阻止后下一次仍核验。草稿/IME/后来输入保持，关闭不取消提交或重跑写入。顶栏称“独立视图”，避免已有明确提交入口时仍笼统声称原文件只读。新增前后端用例已写、preload 已生成；仅内容/diff 与保留性审阅，未运行测试/截图/联调，G7/G8 未验收，未重启/发布。

## 2026-10-28：恢复失败与输入回执分离

Bot对话/任务状态：输入已持久接收不代表恢复已就绪，历史分叉与恢复待对账分别由主进程事实表达；不生成空白Bot回复，不以读取重试暗示可修复历史。保留原输入/任务/检查点/交付，恢复在消费输入、激活任务和调用模型之前受阻。当前实现使用已有反馈容器和诊断details；定向协议/投影/宿主联调与真实历史离线副本验证，不扩大为完整发布或安装验收。详情见[协调历史恢复](../../playbook/coordination-history-recovery.md)。

## 2026-10-28：普通用户恢复与安全续跑（开发，未验收）

主 Bot 恢复提示增加实例交接、只读检查、来源绑定保全恢复、单独隔离和保留成果结束旧执行。宿主是唯一事实源；已接收消息/草稿/历史/报告保留，已完成或未知操作不重放。任务名与下一步默认可见，错误码/备份位置按需查看。变更契约见 ADR104；用户要求本轮不运行测试、不发布，源码交付不代表产品验收。

源码补充：历史准入与实际宿主就绪分开表达；停止在途操作有超时失败说明，旧任务支持二次确认后保留工作树并结束。隔离同时约束旧事件、验收、合回和清理；刷新不会把新任务纳入旧隔离。仅做实现者内容审阅，未进行独立审阅、真实模型、安装版或无障碍验收。


## 2026-10-28 R1–R5：读取、加载与监督回执

目标是减少隐藏页读取与首次切页依赖，并让主 Bot 保持对子任务问题、中断及恢复的跟进。涉及 Bot 列表/详情 Hook、Settings/Capabilities/Automation/Classic Chat/Workbench 的局部加载、代码高亮、任务详情及 CoordinationDetails。事实源仍是 host/protocol/canonical journal，界面不产生 PermissionGrant、执行成功或验收事实。

| 范围 | 状态、控制与恢复 | 本批验收 |
| --- | --- | --- |
| 可见性与增量读取 | pending 合并、恢复可见补读；后台执行/通知继续；保留选择、草稿和读位 | 源码交互通过；252 张逐图自审及指纹 Verify 通过（非独立） |
| 功能与 CSS 按需加载 | 局部等待/错误/重试；重试只重载视图；纯文本可读降级 | 同上；未模拟全部网络/chunk 失败 |
| 监督、问答和续接 | 内部问题由主 Bot 承接；真实用户问题沿原生卡处理；排队/准入/实际效果分开；用户暂停和未知结果保留 | 同上；真实模型与安装包另验 |

没有新增动效体系、运动常数或背景夺焦/自动滚动行为；等待原有有限布局稳定后测量阅读位置。具体原始失败、修复、测量、覆盖限制和最终候选见[实施回执](../../playbook/v0.1.0/code-structure-refactoring.md)。本批通过不替代整个体验改造或发布验收。

最终包：`ec311a87-4a14-41e0-9d51-7f285837fb5d`，源码指纹 `873f4fd57b7c850d83a07ac91079606a84ce8f796a75306b8103d6c720f4b2fd`。原机器断言遗漏的资源主栏焦点滚动与经典聊天窄窗裁切，均先复现再修复，最终重采集；不据截图声称真实模型耗时或完整无障碍已验收。

## 2026-10-28：流程查看隐藏输入区（开发，未验收）

P11/C078/C169：用户进入流程是为了阅读原任务过程。ConversationScene.tsx 的 ConversationSceneDrawer 对内嵌与抽屉入口统一传入 showComposer=false：隐藏输入框、模型/模式/访问配置、待发队列、选区引用及消息操作，关闭文件拖入；查看实例不自动投递待发队列。继续保留真实流事件、加载/空态、错误/重试、任务状态、受治理批准、查找、附件预览和回到最新。普通对话默认输入行为保持原样。

状态来自既有 conversationStore、任务与权限投影；关闭、返回与焦点恢复沿用现有 Drawer/内嵌导航，主对话草稿不清空。输入的 hover/IME/提交状态在流程页不适用，补充意图通过返回对话入口处理；无新增动画或运行时、权限、Evidence 契约。代码 [PR227](https://github.com/ly-ccx/Peer-Agent/pull/227)，source=`dec39299c907eecc95398da2f68303dc8c1e26f5`。仅做实现者内容/diff 审阅；测试、键盘/滚动/截图、安装包与无障碍验证留待发布，未宣称候选通过。

### 2026-10-28 中断恢复补记（主 Bot / 子任务 / Composer 错误恢复）

原目标内的技术中断由主 Bot 跟进：委派 Runner 明确失败时，生命周期投影为 waiting_agent，沿既有无进展保护保留责任；用户主动暂停、取消、真实批准和未知执行结果保持各自边界。coordinate_work 严格校验整数版本并提供纠正路径，错误入口不等于需要新授权。错误事实来自既有 Runner、Tool Result 与消息 streamFailure；旧记录原因未知时只显示未知中断，不声称断网。本地提交失败保留原上游错误和本地错误码，暂不显示可直接重放的回复继续按钮；错误仍可查看和收起，任务恢复先核对已有执行事实。原消息身份、内容、草稿和阅读位置保留，不新增动效。依据见 [ADR94 §9](../../knowledge/decisions/94-reply-attempts-silent-wait-and-recovery.md)。源码和新增回归用例已做内容/diff 审阅；测试、键盘/截图、真实模型与安装包恢复验证待发布，未标候选通过。

### 2026-10-29 C210：同一授权事实的刷新连续性

CI 暴露相同待处理卡片重读为新对象后，真实终态回执被对象身份保护丢弃、按钮短暂重现。保留既有宿主回执验证，只对相同 workspace 与完整 cardDecisionKey 的已终态 approval/plan_approval 跨等值刷新保留显示；新来源已有终态时优先显示新事实，挑战内容/refs/作用域变化立即失效，无真实宿主证明不生成回执。问题卡、失效请求、权限真值与调用链不变；不靠 timer 或点击制造授权，不新增动画或抢焦点。实际 CardView 组件回归先复现，再核对等值新对象、变更挑战、跨工作区、缺失证明和更新终态，连同原回执用例 6 项及 Desktop 类型检查通过；Electron 场景与完整 CI 结果见代码 PR229/227/228，不继承此前截图包或安装版验收。

### 2026-10-29 当前任务：用户取消已交回结果（回归通过，产品待验收）

用户明确不再需要旧任务时，主 Bot 通过现有 control_work/cancel_session 进入统一取消链；工作已取消或已交回不再阻止结清未签收子任务。旧范围回执仍核对实际子任务，停止中和结果未知保持当前列表，完成停止回执后才退出。历史报告、原核验、Evidence 与已产生的隔离成果保留；不把取消冒充签收，不影响无关工作与已签收结果。当前列表、计数和详情继续读取同一个 followUp；无新增 renderer 状态、按钮、动效或焦点/滚动逻辑。恢复、边界与当前验证见 [ADR110 §6](../../knowledge/decisions/110-follow-up-responsibility-and-current-list.md#6-已交回结果的用户取消2026-10-29)。按用户要求提前执行三个变更文件的 109 项回归，全部通过；CI 状态以 ADR110 §6.1 为准。内容/diff 为实现者自审；产品截图、真实模型与安装版未验收，不登记相应动态覆盖。

### 2026-10-29 当前任务：保留未知历史的委托撤回

§6 的真实试用仍被旧 Bash 未知结果阻塞。按 [ADR110 §7](../../knowledge/decisions/110-follow-up-responsibility-and-current-list.md#7-撤回委托与历史执行结果分离2026-10-29)，当前 canonical 用户可在受管回合收口后撤回委托，历史 unknown 账本与成果完整保留，禁止重放。列表与计数消费宿主 user_withdrawn 责任事实；CoordinationDetails 读取已完成撤回回执及未知调用数，明确说明撤回时历史结果未知。宿主仍保护活动执行、停止失败、租约和来源范围；事件唤醒不能自行放弃，已停止工作的追加 cancel 不打开执行准入。复用原有详情部件和 token，不改输入、焦点、读位或动效。原失败与新增回归、覆盖范围以 ADR110 §7 补记为准，不继承前一次 109 项或 CI 的通过结论。


### 2026-10-29 当前任务与 SessionDetail：撤回终态闭环

最终收口：状态、行动权、下一步、标签及可取消性同源为取消终态，旧中断不再产生继续执行提示；取消成功须同时退出当前责任。最终本地重新构建加载后10项关键回归通过，实际旧任务保持当前为空、历史与未知账本保留。最终候选、远端CI和自审限制见 ADR110 §7.4。

修正 GoalPlanStore 取消终态和共享生命周期决策优先级，原生已接纳撤回在冷恢复后退出当前列表。SessionDetail 直接消费宿主 followUp.owner=none，沿原结束后追问文案，不按旧 reason 白名单重新分配责任。实际本地 kxt 窗口已核对当前任务为空、历史已取消、未知结果说明保留；未知预算/失败叶子/中断事实未改。359项相关回归与4项详情标签用例通过，protocol/Desktop 类型检查通过。此为实现者当前故障核对，不是全产品、独立或安装包验收；没有新增动画、焦点、草稿或读位行为。完整范围和远端CI状态见 [ADR110 §7.3](../../knowledge/decisions/110-follow-up-responsibility-and-current-list.md#73-历史组合修复与实际窗口核对2026-10-29)。

### 2026-10-29 恢复入口按需退出与全部结束旧执行（开发，未验收）

用户反馈恢复完成后入口永不消失，18 项旧执行只能逐项结束，每项都暂停并重启一次。

- **显示与事实来源。** 主 Bot 恢复入口只在有事需要处理时显示：宿主恢复受阻、维护进行中或失败、尚未准入、或仍有待核对的旧工作/子任务。事实来自宿主在维护状态文件里持久记录的待处理数量，读会话时不跑完整检查。
- **全部结束旧执行。** 新增该操作，二次确认写明数量。范围由检查时的计划确定，可续跑项不在其内；只暂停和重启一次，语义与逐项结束相同。
- **准入后复查。** 按钮改为“安全继续”，只在有可续跑项或宿主未就绪时出现，不再重写输入保全。
- **退出与焦点。** 退出复用已解决卡片的共享退出过渡；焦点只在原本位于面板内时交回输入框；草稿、阅读位置与保全包不变；减少动效时直接到静态终态。
- **失败后的状态。** 维护动作失败时，面板直接换成宿主随失败返回的复核结果，错误说明保留到下一次操作；重试从当前事实出发，不再因沿用旧 token 被拒为“记录已发生变化”。标题写明上一步没有完成、机器人仍暂停；停止失败有单独说明，不与标题重复。
- **产品检查。** 历史恢复用例为三项冲突加一个因供应商中断停下、中断未消费的旧子任务。先逐项结束一项，再用“全部结束旧执行”结束其余三项（键盘确认）。断言：
  - 入口退出，焦点回到输入框，草稿保留；
  - 子任务落成已取消，原中断作为历史保留。

  必需截图新增 `recovery-confirm-all-*`，末张由 `recovery-retained-*` 改为入口退出后的 `recovery-settled-*`。

2026-10-29 用户在真实机器人上点“全部结束旧执行”失败，并要求自测。根因与修订见 [ADR73 2026-10-29 补充](../../knowledge/decisions/73-goal-interruption-suspension-vs-failure.md#补充2026-10-29取消终态优先于历史中断) 与 ADR113 §4.6 现场复测。按用户要求提前执行了以下验证：

- runtime-node 单元测试 1427 项、桌面端恢复与 i18n 相关测试，均通过。
- 在该机器人真实数据的本机副本上，用真实恢复控制器回放：旧代码复现“67 项已结束 · 18 项待核对”与停止失败；修复后一次结束 24 项，入口退出。
- 隔离 Electron 恢复检查两种宽度均通过；换回旧取消逻辑时同一检查失败。
- 用户随后在真实机器人上点“确认结束 22 项旧执行”成功，恢复记录回到就绪、待处理 0，入口退出。

以上验证用的是过渡实现：取消时消费中断。合并 PR233 后改用 ADR110 §7.3 的持久化规则，消费中断的做法撤回。合并结果重新执行了以下验证，均通过：

- 两边相关的 runtime-node 测试 226 项；
- 桌面端恢复、撤回与 i18n 测试 30 项；
- 桌面端与 i18n 类型检查；
- 隔离 Electron 恢复检查，两种宽度。

截图仅由实现者自查，不是独立审阅，也不是发布验收。

契约见 [ADR113 §4.6](../../knowledge/decisions/113-checkpoint-content-addressed-storage-and-retention.md#46-恢复入口按需显示全部结束旧执行与准入后复查)，代码见 [PR234](https://github.com/ly-ccx/Peer-Agent/pull/234)。完整回归仍留待发布，未宣称候选通过。


## 2026-10-29：主 Bot 监督闭环补齐（源码，未运行）

结果返回但未签收的任务可沿原 session/plan 在有效 mandate 内返修，主 Bot 的具体反馈先进入原生工作消息，再发布可调度状态。当前待办仍只消费 followUp；宿主对旧 delivered/技术等待做有界责任对账，保留人工门、用户停止、历史隔离、未知副作用和预算。任务 report 增加只读恢复指引，区分回答 Agent、人工决定、旧任务承接、原回执核对、观察已排队执行及返修；入队不冒充生效。没有改动输入、焦点、阅读位置或新增 UI。用例已编写，内容/diff 自审；未运行测试、真实模型或安装包回归。见 ADR111 §12。

## 2026-10-29：子 Agent 问题承接与单一活动行（源码，未运行）

主对话 AgentActivityRow 按 sessionId 合并活动：在首次出现处更新最新事实，不再逐条堆叠开始/结果返回；原事件与任务详情保留。显示阶段和活动性读取当前宿主 session，历史 started 不继续显示为正在工作。阅读锚点、虚拟行 key 和 DOM 身份按 session 固定，跨页加载更早事件不更换该 Agent 的阅读对象；不主动滚动、抢焦点或清草稿。当前任务详情与原生取消入口保留。

普通子 Agent 工作问题先交主 Bot 的关联 requestId/revision 回答；既有报告中的“需要批准”不能产生人工门。主 Bot 区分原用户目标与只读调研子步骤，原授权内的普通选择自行承接，真正人工决定通过主对话的原生关联问题交还；不反复核验无变化报告替代交还。来源仍为已有 Context Sources 和原生消息/权限/核验链。已补角色边界、活动合并、历史不改写和阅读身份用例；仅内容/diff 自审，未运行测试、交互截图或真实模型验证。依据 ADR111 §13。


## 2026-10-29：原任务回复与责任收口（隔离现场已观察）

主对话后续用户回合纳入同一 Bot 未决任务摘要；有未决任务时交付走既有 post_reply，同预算一次修正，普通最终文本不再冒充任务结果交付。实际已投递 sources 保留跟进关系，核验/人工/未知边界继续由宿主控制。原只读查询中断经精确对账后恢复同一任务，不新增任务或靠动画隐藏。

源码 e4c13e1c 的隔离实例已实际完成一条旧阻塞任务：真实独立核验通过、关联回复投递、policy 签收，当前任务计数/卡片退出，原 Agent 行静态显示已完成；历史和 Evidence 保留。无新增 UI/动效/焦点或滚动实现。仅实现者窄范围现场观察，非独立验收；用例已写未运行，完整产品/安装包/无障碍验证仍待发布。详情见[监督实施回执](../../playbook/v0.1.0/supervision-closure.md)。


## 2026-10-29：紧凑原文引用预览（用户选定稿，源码已审阅）

用户选定首轮“紧凑原文预览”方向（参考图 exec-82deb37e-b07c-429d-9d2d-b1814cd6505d.png）：引用保留在回复正文内，第一行显示真实来源与可用的原消息时间，右侧共享 SVG 与“查看原文”；第二行是一行原文预览。淡底、8px 语义圆角与既有字号/间距 token，去掉横向作者挤压两行长文及额外分隔线，正文排版保持原样。

这是 C 级表达改动：ReplyAnchor 仅从已加载消息取得 author/content/createdAt，缺失/无效时间省略；不从任务创建时间或当前时钟补造。CSS 仅显示省略，完整原文和原消息 ID 保留。整块为一个原生 button，沿既有分页定位入口返回原现场；多来源各自保留，真实选段依旧显示原选段。hover/pressed、focus-visible、长名称、窄容器换行和 forced-colors 沿既有 token/原生交互；没有新动画，reduced-motion 不影响静态内容。Composer 草稿引用沿原部件，不新增权限、执行或 Evidence 路径。

目标是快速辨认正在回应哪条消息并按需定位；读取未就绪/来源不存在继续由原定位入口处理，背景更新不夺焦点、不抢阅读位置。源码及内容/diff 审阅完成，未运行测试、截图/交互回归、广泛构建或安装包验收；后续发布覆盖两种语言、长名称/路径、缺时间、窄窗/文字放大、分页定位与键盘恢复。该登记不是产品验收通过。

## 任务摘要与完整任务披露（2026-11-02）

P06/P08/P17，SessionDetail：按用户确认的精简 demo，默认仅保留任务身份、宿主当前状态、当前进度与「打开完整任务」入口。创建时间、取消、核验、追问、最近说明、协调信息、模型、证据及工作会话入口全部进入默认关闭的完整任务披露。用户可原地展开/收起，任务切换重置为收起，同任务后台刷新不重置用户展开选择。无当前进度说明时明确显示暂无更新，不用任务指令或虚构百分比填空。

状态与阻塞仍来自 DrawerSession/原宿主投影；当前停止、结果未知、资源保护与核验观察进度优先于历史说明。最近说明只采用绑定本任务的 TaskConversationContext，不产生执行成功、PermissionGrant 或签收。需要用户的状态保持可见，具体问题与回答动作可从完整任务到达，取消与工作会话仍走原控件与受控入口。C 级表达调整，无协议/Runtime/存储边界变化。初始交付仅内容/diff 自审，补充默认收起与当前事实优先用例；当前发布验收状态见下节。

## 2026-11-02：RC34 最终联合源码验收

任务摘要与完整任务披露（P06/P08/P17）以及主 Bot 输入表面在最终提交 `a875cacb06e600cab3f68565ac7324a0779c8fbe`、源码指纹 `ec69e4ecfb7c933bfa3fa04b98aaa1250cfe8fa48d11fc892be4920cdd46617b` 完成标准源码产品回归：255张必查图全部实际逐图审查并 verify 通过。默认只含状态、当前进度和完整任务入口，完整区保留取消、核验、证据、追问及失败恢复。核验四种结论、任务取消失败/重试/成功、停止/结果待核实/接手/已取消、宽窄两主题及阅读/草稿/焦点保持均沿宿主事实。输入建议19项/8图和资源工作区19项/8图也已重新运行并逐图审阅。

这是实现者自审（independent=false）的最终源码验收，不能升级为真实模型、安装版完整回归、系统IME或读屏器验收。Quick Chat透明源码截图的原生材质对比未认证；不关闭其它未覆盖的E13缺口。工程首轮失败与隔离重跑、精确候选及后续安装范围见 [RC34回执](../../playbook/v0.1.0/rc34-candidate.md) 与 [绑定证据](../../playbook/v0.1.0/evidence/rc34-source-acceptance.json)。

## 2026-11-02：RC35 原任务入口与取消反馈验收

P06/P08/P17：最终联合源码 `4a58e2846875f85de69915764a127096721c5b0d` 重新完成标准255图、输入建议8图及资源工作区8图逐张自审和相应机器验收。任务默认首层继续仅当前进度、宿主状态与完整任务入口。回复下方新增既有来源绑定的原任务入口，状态明确标为“回复时”；当前标题从任务索引取，当前状态仍以打开任务为准。用户取消回应保留每项受影响任务的来源，不能把部分停止写成全部取消。

键盘打开任务、返回、草稿保留及历史状态不随当前刷新被改写已覆盖；取消失败不提前变终态，停止中与结果待核实分别呈现。任务入口不生成授权、执行成功或签收事实。实现者自审 `independent=false`，真实模型、正式安装版完整交互、系统IME、读屏器和长期运行限制仍保留，未关闭无关缺口。现场原任务后来已被取消，验证尊重该取消并核对占用释放，不重新启动以制造推进证据。详见 [RC35回执](../../playbook/v0.1.0/rc35-candidate.md) 与 [源码证据](../../playbook/v0.1.0/evidence/rc35-source-acceptance.json)。

## 2026-11-02：完整会话外置与详情默认收起（用户确认 Demo，源码已审阅）

P06/P08/P17，TasksTab、SessionDetail 与 TaskConversationButton：用户希望直接辨认当前进度/状态并到达完整会话。列表每条任务与摘要操作行均常驻「打开完整会话」，不要求先选中任务或展开详情；摘要旁的「任务详情」独立控制默认隐藏的区域，核验、证据、操作、创建时间和取消沿原组件保留。此条取代前述“工作会话入口全部进入披露”的现行设计；早期 RC 验收仍为对应版本历史，不覆盖本次调整。

状态/进度继续来自 DrawerSession、taskProgressPreview 和匹配任务的 TaskConversationContext；无进度不拿内部任务指令补造，无百分比。TaskConversationButton 复用原资源工作区/ConversationSceneDrawer，保留 workspace/conversation/session/plan 来源；缺会话或工作区未就绪时禁用且解释，不自动转去其他会话。原生 button 的焦点/键盘与 aria-expanded/aria-controls、Frost token、PeerIcon 沿用；切换 session 默认收起，同任务刷新保留本地展开选择。收起不取消执行，不改主对话草稿、权限、Evidence 或签收。

C 级 UI 落地，代码基线 `4a58e284`；无新增 Runtime/IPC/存储/能力边界。新增/调整外置入口、默认隐藏与真实会话来源用例，更新发布脚本选择器；仅内容/diff 实现者自审。未运行单元/集成、build/type/架构/IPC 或截图/交互回归，未安装/重启；最终联合发布候选重新验收，不继承 RC34/RC35 的通过结论。

### 主 Bot 阅读视口与回到最新

P06 主 Bot 对话读取历史时仍提供显式回到最新，按钮由既有跟随状态控制。`80d64c94` 将按钮移出阅读视口，保留键盘按钮及原滚动控制。标准回归增加视口几何断言，采集中。

### 主 Bot 工作现场摘要

P06 工作现场行优先显示用户可读状态、任务摘要、关联来源及下一步。`8907cb5e` 仅调整默认行的表达，模型执行信息留在按需详情；原主回复导航场景加入断言，隔离验证进行中。

### 2026-11-05 主 Bot 锚点与派发失败责任补记（P06 / P13 / P58 / P64）

[ADR 91 §15](../../knowledge/decisions/91-project-bot-autonomous-coordination.md) 实施候选将消息身份解析与动作准入分开，派发失败沿既有工作账保留 Bot 待办；公开回复送达不结束执行责任。Desktop/TUI 共用解析与恢复 seam，错误候选仅含有界 ID/短正文，原 Tool Call 和 Evidence/送达索引不改写；权限、人类决定、停止及未知效果保持原归属。

本次未修改 Renderer、输入框、视觉或交互动作。用户仍通过原输入、停止、任务控制和恢复入口操作；技术参数纠正不要求重新确认同一需求。对派发前拒绝、回复已送达、任务已接纳、效果未知分别保存事实。新增责任事实只进入原 L7 Source，不产生执行授权。

已进行范围内 Module/宿主验证及临时导航夹具真实写入与读回；具体候选和失败/限制统一见 ADR §15.11（历史）及 §15.13（PR 候选） 与其验收回执。实机错误表达、IME/键盘/读屏/焦点/读位、真实云模型及安装版升级仍为 V，未关闭 E13/E05/E11 的其他缺口，不将后台逻辑测试当作产品截图验收。


## 本地持久化失败与流终态连续性（2026-11-06，范围内候选）

P06 的 done/aborted/error 只归并原会话表达层，不再用全量消息快照覆盖下一轮占位。草稿保留，沿原流路由/静态结束状态，无新增动画或焦点动作。工作面板按同一宿主 followUp.local_persistence_failed 保留 Bot 当前技术阻塞，用户可进入原任务/恢复入口；排队不表达为执行成功。真实回调+Store 和任务投影的范围内检查见 [F1/F4/F7](../../playbook/v0.1.0/persisted-turn-recovery.md)。不据此宣称安装版、系统辅助技术或完整产品回归已验收。

## ADR 127 未知结果的范围、核对与委托收口

UO-06b（PR #317、#318 及收尾 PR）。任务详情的未知结果保护按宿主 claim 的声明范围指名对象（"涉及文件/涉及目录"），scope 经协议 normalizer 校验后透传，坏形状丢弃不猜测，原始前缀不触达读者。询问卡在宿主核对证据合格时第一层显示核对结论（声明范围内未观察到影响/已观察到实际影响），事实每次列表读取时现算，不冻结进授权摘要；同时提供"今后由主 Bot 核对后直接收口"的一键委托，已委托显示回执行，无合格证据不出现委托入口。设置页工作流组新增"未知结果收口"两档选择（每次询问我／主 Bot 核对后直接收口），保存走独立审计 seam（策略写入记 obligation 日志），失败保留原值并显示错误码。委托与撤回只影响后续收口，已收口不重开；收口只结束占用，任何界面不把结果标成成功。状态覆盖：default、busy（委托/保存提交中，防重入）、error（结构化错误码）、已委托（receipt 行）；无新动效，无焦点转移。核对结论与策略均为宿主只读投影，renderer 不持有权限真值。

## 原生 CLI Git scope 与恢复候选（2026-11-17）

`b308ff75`/tree `e2758723`：目标为从真实Git观察取得可回读事实。根/发现scope来自Host的canonical路径、原参数摘要与当前身份/策略；终端只显示原批准请求并提交本次决定，不制造Grant或执行成功。实际PTY分别批准/拒绝平台system config与自有外置include，6秒等待保持lease；最初Grant保留，补充决定与同一Tool Result/Evidence存档。无审批者/坏参数不spawn；只读任务无写目录claim；starting/身份不匹配继续显示恢复阻断，不改unknown。完整原生583 Rust/619根3459互读/9PTY与固定featureless5项公开函数通过，额外7根35互读；39项Node协调专项与33项存储版本/重建检查通过。产物与大元数据以真实不可变JSON检索，不重新执行Git补历史。见[回执](../../playbook/native-cli/evidence/p4-native-git-provider-20261117.json)。实现者自审，非完整P4/普通Ratatui/真实厂商/安装/内存或独立产品验收；不切默认、不操作个人实例。

## 原生 CLI NR-01 候选（2026-11-14）

2026-11-16 本地原生包 `4cf7a4c8`：T10 增加真实 terminal hangup 退出验证，关闭终端后不继续忙等、不启动任务或模型；窗口已不存在时不声称 termios 可被观测恢复。Crossterm 保持唯一 poll/read owner，改用有界 tty source；已有草稿、Ctrl-C/EOF、授权、焦点和静态表达不变。33解包Runtime、9PTY（含原8项及hangup）、5次额外hangup、264源码Rust与本地产物10项检查见 [打包回执](../../playbook/native-cli/evidence/local-native-package-20261116.json)。实现者自审；当前仍是迁移候选、未安装，不代表完整会话TUI / P4/P5 / 多平台 / 物理IME或读屏验收。

NR-04 MCP 凭据 / OAuth（2026-11-16，`c8479317`）：用户显式运行 `mcp auth <server-id>` 查看结构化待授权 URL，自己打开浏览器；`mcp refresh` 显式刷新，二者不产生工具许可。状态来自真实 OAuth / Vault 提交：等待外部、回调拒绝、取消、保存已确认、提交不确定；callback 页面只说明“已收到，回 CLI 核对”，不抢先宣称登录成功。Ctrl-C/TERM/HUP 关闭受管 listener，错误 / 轮换保留原代；旧密文只由 Desktop 迁移。静态、无动效或焦点抢占。运行时拒绝时不读密钥，真实 grant 后才注入，并在写入模型 / Evidence 前脱敏。26个MCP公开场景、生产 Desktop 冷读、8PTY 等见 [凭据回执](../../playbook/native-cli/evidence/p4-mcp-vault-oauth-20261116.json)。实现者自审；真实浏览器 / IdP / OS keychain / 读屏与安装未验收，完整 TUI 和 P4/P5 仍未通过。

ADR 129–131，Peer-Agent `c24dc465` / PR 327。新 `crates/peer-tui` 仅临时草稿 / 静态候选说明，不发送、不执行、不持有权限真值。目标是原生终端输入 / 退出骨架，不代表 Bot 功能或默认入口已迁移。

状态：空 / 中文与组合字 / 大粘贴 / 大小超限 / 发送未启用 / 退出确认 / Esc 继续 / resize / 正常与异常收尾。事实源是纯 Composer reducer 与终端 guard；用户拥有草稿和明确退出决定。静态，无动效（motion N/A）；终端 cell / caret 保持可见，输入内容不发模型。

验证：Ratatui TestBackend + Rust reducer，8 项真实 PTY（含 Unicode paste、resize、Ctrl-C / Ctrl-D、SIGTERM、panic / error、尺寸拒绝）通过。物理 IME / 日用终端 / 读屏 / 已安装包未覆盖；临时草稿没有持久恢复，P2 后续接入，不能算 T06 / T10 全面验收。详见 [迁移账本](../../playbook/native-rust-cli-migration.md)。

NR-01 scoped 补充（2026-11-14，`9f33d9a2`）：doctor 在无 HOME、有显式 PEER_AGENT_HOME / PEER_USER_DATA_PATH 的真实子进程入口识别配置且不创建数据，PATH 无 JS Runtime；边界组合先失败后修复。临时草稿 / 无执行状态不变，8 项 PTY 仍通过，不扩大为完整 CLI 或发布接受。

NR-04 模型适配补充（2026-11-15，`84007b83`）：公开 `exec --plan` 的相同静态授权 / 结果 / 停稳流程支持四种基本 API-key wire，Context 的供应商事实来自实际配置。用户目标是原生执行已准入任务；状态仍由 canonical Goal/policy/lease、真实 Provider 结果与 Evidence 决定，模型终态不签收 Goal。保持连接的供应商流在权威终止后退出，错误/截断不派发部分工具；失败沿原 managed pause / unknown 恢复。四 wire 多轮工具、凭据头、21 根冷读、8 PTY 验证见 [P4 首卡证据](../../playbook/native-cli/evidence/p4-model-wires-20261115.json)。实现者自审；不是完整 CLI / P4 / 产品发布接受，真实供应商与安装包仍未验证。

NR-04 Context（2026-11-15，`10c86bd7`）：相同任务现在可读 workspace 根注册项目指导。Host 在准入前观察有界、稳定文件；内容遵守 Source trust，不能产生许可。读取超限/坏编码/变更时给静态错误、保全文件与待准入任务，修正指导后同身份可重试；普通未注册文件与附件不因此成为指令。Unicode 截断不切半个字符，FIFO 不能卡住原生进程。实际入口否决、同任务恢复与 Source/快照对照见 [Context 证据](../../playbook/native-cli/evidence/p4-context-source-20261115.json)。无新输入控件、焦点或动效；实现者自审，完整 Source / TUI 及发布仍待验收。

NR-04 Instructions（2026-11-15，`f6949bae`）：用户已有配置指导与 workspace 指导进入同一注册 Source；无设置时保留现有 TUI 的语言/分支前缀缺省值，全局指导仍需显式 Host 开关。未知或损坏设置在请求前给出静态阻断并保留原文件，普通修正后同一待执行任务可继续。配置文字不产生授权，真实 Ask 路径仍形成 denied Result/Evidence。公开入口覆盖坏配置恢复和 FIFO 设置及时失败，28 项同文件跨进程对照与 8 PTY 见 [发现证据](../../playbook/native-cli/evidence/p4-instruction-discovery-20261115.json)。未增加控件或动效；Source seam 的 global/targetPaths 不等于生产入口已装配。实现者自审，完整 P4/P5、真实供应商与安装包仍未验收。

NR-04 usage scope（2026-11-15，`83a0733f`）：公开 exec 的 replied/max_turns JSON 分别标记单请求观察与回合已知量；实际工具循环 lastRequest=59、turnTotal=144，下一任务重新累计。计数不构造 Goal 验收、工具 Evidence 或 Context 百分比；部分用量的 unknown 继续由 canonical Work budget 保留。无新增焦点/控件/动效；[scope 证据](../../playbook/native-cli/evidence/p4-usage-scopes-20261115.json) 记录 21 项真实公开入口、7 TS 序列 / 17 观察与 8 PTY。durable ledger、异常用量恢复和完整 Context pipeline 尚未完成，实现者自审。

## 原生 CLI NR-03 执行、授权与中断恢复候选（2026-11-14）

用户通过 `exec --plan` 执行已存在且当前绑定有效的委托片段，`recover --plan` 对账中断。状态包括当前绑定拒绝、等待批准、允许/拒绝、执行、超时/取消、实际停稳、unknown 保护与后续不同任务准入。事实由原生 Host 的当前 policy/lease/Goal/journal、live token/handle、真实 Provider Result/Evidence 和原资源账本持有；模型最终回复只结束片段，Goal 验收仍 pending。授权先呈现动作与范围，参数为次级详情；TTY 一次明确 y/n，非 TTY 拒绝，Ctrl-C 或信号可中断。拒绝/失败保留真实结果，不向用户索取笼统全访问来绕过。

真实效果后崩溃保持 pending/unknown，原生 OS 死亡观测只证明 runner 停稳，不能改写效果；未证明结束的能力句柄继续阻断。现有状态恢复不重放调用、不删除锁或历史，不改用户原数据。12 项公开可执行入口测试、其中真实 PTY 批准/拒绝与取消，以及当前 TS 冷读配对检查见 [P3 证据](../../playbook/native-cli/evidence/p3-native-execution-20261114.json)。这是隔离源码候选的实现者自审；普通终端、物理 IME、读屏、真实供应商与安装包未验收。当前 Ratatui 草稿入口尚未接发送，完整 TUI/Bot 平价留待后续卡。

2026-11-15 原生CLI canonical用量恢复 `0ffdec08`：结构化recover回执给出本批settled/remaining；未知快照提示核对受阻并保留来源，真实停机优先于记账校验，后续模型准入受阻。原工具unknown不因记账清除。32公开CLI、47根254 TS/Rust往返及8PTY通过，属于实现者自测；无安装/真实模型/完整产品发布验收。见 playbook/native-cli/evidence/p4-canonical-usage-recovery-20261115.json。

2026-11-15 原生CLI容量Host `daa4c478`：结构化contextAccounting来自真实count/provider观察；计数失败或漂移明确degraded，未知窗口的percent保持null。单请求容量与回合/历史账单分离，后续内容标pending；数据不创建许可、Tool Result或Evidence。33公开CLI、51根274 TS/Rust往返与8PTY为实现者自测；完整压缩和发布体验未验收。见 playbook/native-cli/evidence/p4-native-capacity-host-20261115.json。


NR-04 会话壳（2026-11-17，`7627d4c8`）：用户显式检查安装/列会话/导出阅读副本。事实源为当前exe/Helper文件属性、真实Store index及稳定的有界展示快照；这些不是工具许可、Evidence或会话发送。静态doctor必查失败、列表空/损坏、导出源变更/终端控制拒绝、默认拒绝覆盖、取消、成功和发布未知分别表达；Ctrl-C/TERM可取消扫描/背压/锁等待。发布前失败保留原target，提交后回执未知保留新副本，用户可从当前代显式force重试。不自动迁移/删会话、不动草稿/焦点/阅读位置，motion N/A。10个公开CLI/4个展示Store测试、完整406 Rust/9PTY及五次1GiB文件导出专项见[回执](../../playbook/native-cli/evidence/p4-native-session-shell-20261117.json)。实现者自审；不是完整TUI/P4/P5、长期内存、读屏/物理IME/真实服务/安装或发布验收。

NR-04 共享执行与模式投影（2026-11-18，1fb27901/a942b36e）：用户既有工具调用的授权归实际Host。运行中Shell撤权停止并回收原进程组，原Grant和失败结果分开保留，随后可接新任务；MCP owner/版本/transport错配在启动前明确失败。普通会话模式与allowlist仅限制可见性，不能批准工具；Goal入口明确投影goal。事实来自真实PolicyStore、canonical dispatch Recorder、Manifest/registry与原EffectAdmission。无新TUI交互或注意力转移，draft/focus/reading/motion N/A；普通Ratatui发送仍未接通。1fb精确整闸589Rust/247Episode/627根3521互读/9PTY；a942 scoped为123Runtime/128实际TS投影向量及8模式迁移子集、11公开release函数/15根89互读。独立CI仍待验，未过完整P4、长期内存或发布体验验收。见[共享Host](../../playbook/native-cli/evidence/p4-native-shared-provider-host-20261118.json)、[模式投影](../../playbook/native-cli/evidence/p4-native-runtime-projection-20261118.json)；实现者自审。


2026-11-18 NR-04 native terminal Store (fcfee273): stable conversation/message/source CAS keeps streaming provisional until canonical body, metadata and matched marker cleanup complete. Interrupted publication preserves known call/grant/result facts; fresh-source Store-only recovery and explicit isolated offline orphan-lock maintenance do not replay execution. TS streaming participates in the same locks.98 Rust/148 Node and26 actual TS/Bun/native roots66 checks are implementer self-review. No renderer/focus/draft/motion change; motion N/A. Ordinary send, P4 final gate and P5-P7 remain open. See [receipt](../../playbook/native-cli/evidence/p4-native-terminal-store-20261118.json).

P13 / ReplyContext、ReplyDetails、BotProcess（RC 51）：默认单行活动或完成概要，纯问答沿原回复动作；窄栏与模态宽画布使用选中回复的公开 Activity、持久工具回执和可测请求段。失败筛选与时间段定位只影响阅读；记忆策略变更重读，返回原回复与宽画布触发器。旧记录无模型计时保持不可用。发布验收待核。2026-12-07 Item #228 将同一可见回复的多段执行改为一条连续时间轴，退役底部「这次回复的其他过程」跳转栏；全量开关为「全部事件」/「All events」。设计稿已批准并启动施工，代码与发布验收另记。

## RC.54 Item #215 · 薄账本与工作现场

P06/P10、C216–C218：首屏以任务书和活跃计数开场，零事项空态不受旧历史干扰。宿主替代链驱动可展开归档。真实任务书的决定、验收、运行与交付来源保持可追溯。顶部三动作各有归属，机器人设置始终选择四个页签之一。验证范围登记于实际代码候选。 [ADR 148](../../knowledge/decisions/148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md#thin-ledger-desktop-2026-12-06)。2026-12-07 Item #228 方案 B 在此之上退役主对话顶栏横向任务书条和输入框上方汇总条；收起工作现场时不回弹横条，活跃提示只留在「工作现场」图标上的中性数字徽标。同日 Item #230 改为诚实 `MatterDisplayState`，并让总览与详情共享右侧浮卡。代码与发布验收另记。

### Item #376 · 执行回执、目录与查看现场（2026-12-11）

| 触点 | 统一规则 |
| --- | --- |
| Worker 排队及启动 | 排队保留任务身份。执行槽位到手后签本 episode 的短租约，心跳守卫整个准备和执行过程。 |
| 原主对话 | 同一个 Run/epoch 一条宿主失败回执，区分确定启动失败和效果尚未确认。后续真实重跑使用自己的回执。 |
| Bot 侧栏 | 最后一条可见消息决定未读与时间。失败/交付空正文卡用安全本地化摘要；未知空卡沿用最近可显示的正文、附件或卡摘要。 |
| 查看现场及详情 | 使用同一 Run/epoch 的诊断和双语文案，保留未知效果与历史记录的诚实降级。派单 JSON、哈希和路径完整换行且可原样复制。 |

[ADR 159 生命周期与回执](../../knowledge/decisions/159-matter-first-collaboration-bus-and-file-backed-handoff.md#item-376-worker-lease)

Item #440 合回卡片按 [ADR 159](../../knowledge/decisions/159-matter-first-collaboration-bus-and-file-backed-handoff.md#item-440-handoff-target) 验收。切换目标和收尾只响应显式操作，菜单退出恢复焦点，保留会话阅读位置。发布验收另记。
