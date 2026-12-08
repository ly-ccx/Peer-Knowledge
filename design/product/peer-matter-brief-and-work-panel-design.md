# Peer 任务书（Matter）与工作现场产品及交互设计

创建时间：2026-11-30

最后更新：2026-12-08（ADR 159 修订宿主文件与协作原语。前次 2026-12-03 登记 ADR 147）

状态：项目主人于 `e1614` 接受统一工作现场设计，待 Peer-Agent 实施与候选验收。Phase 2A/2B 的既有实现已合入开发线 `fdeb9e6a097c91716f476eff71c0f4dec3c2ec63`。[ADR 141 修订增补](../../knowledge/decisions/141-bot-matter-brief-work-panel-and-thread-architecture.md#unified-work-panel-2026-12-02) · [Peer-Agent PR #411](https://github.com/ly-ccx/Peer-Agent/pull/411)

设计时基线：Peer-Knowledge `main` `39d005ef`，含 ADR 140 v2。Peer-Agent `PeerAgent/dev/0.1.0` `15f4a144` 含已合入的 #388 / #389，紧凑工作现场按开放中的 PR #390 `d46cd4a` 观察。[开发线固定源码树](https://github.com/ly-ccx/Peer-Agent/tree/15f4a144c2a2923997f1744f33629c61af2e8e05) · [PR #390](https://github.com/ly-ccx/Peer-Agent/pull/390)

> 2026-12-03 衔接：[ADR 147](../../knowledge/decisions/147-unified-matter-dossier-default-intake-and-verified-closure.md) · [Desktop / Native TUI 2.0 设计](./peer-matter-dossier-2-0-design.md) 接续任务手册详情、决定、默认入口与交付闭环。本文保留 ADR 141 的工作现场和历史验收记录，现行任务手册规格由新设计承接。
> 当前立项把工作现场改为按需 Tier 2 / Tier 3，空闲任务条退役。阅读、调用与既有历史仍走同一 Matter / Run。[ADR 148](../../knowledge/decisions/148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md) · [Desktop / Native TUI 2.0 设计](./peer-persistent-workspace-2-0-design.md)

## 1. 从主聊天立单，在工作现场跟进

当交付可以独立验证且需要持续跟踪时，主 Bot 建一份任务书。用户明确说「立单跟进」也可直接发起。标题、目标、必要约束和一句完成标准足以起步。「设置在哪」直接答。「修复设置重启后丢失并验证旧配置可读」建单。「每周查一次是否退化」先配守望，触发后按规则决定是否建单。同一交付的补充归原单，独立成果可另立。用户在主聊天只说「继续」且有多个合理事项时，先请用户选择，选中侧栏或最近更新时间不参与路由。

| 已观察接缝 | 用途与限制 |
|---|---|
| PR #390 的 `BotWorkPanel`、`BotWorkMatterList`、`BotWorkSessionRow` 与 `botWorkPanelState.ts` | 复用紧凑行、折叠、宽窄容器和历史入口。现有行来自 session、card、grant、objective；父子折叠受 lane 约束，交付预览按执行截取。同件事跨轮可能换 session，也可能原地续作。[工作现场列表](https://github.com/ly-ccx/Peer-Agent/blob/d46cd4a8e48871b89e5e8597c14a15b3cadc2533/apps/desktop/renderer/src/project-agent/conversation/BotWorkPanel.tsx#L204) · [行投影](https://github.com/ly-ccx/Peer-Agent/blob/d46cd4a8e48871b89e5e8597c14a15b3cadc2533/apps/desktop/renderer/src/project-agent/state/botWorkPanelState.ts#L131) |
| `SessionDetail`、`TaskWorkspaceView`、`taskConversationState.ts` | 原详情已有核验、Evidence、报告和协作入口。现有 `taskRefs: [sessionId]` 与可选 `answerTo` 直发到主聊天。Phase 2 以持久目标接入事项线程，仍可下钻原会话。[引用输入](https://github.com/ly-ccx/Peer-Agent/blob/d46cd4a8e48871b89e5e8597c14a15b3cadc2533/apps/desktop/renderer/src/project-agent/task-workspace/TaskWorkspaceView.tsx#L144) |
| `useBotWorkPanelData`、`taskOverview:list` / `taskOverview:changed`、`BotWorkGitSection` | 继续提供产出变更和参考材料。TaskOverview 的 `taskId` 可能来自对话、计划或自动化，Matter 使用独立身份。工作区 Git 快照仅提供工作区观察。 |
| `peer-core-rpc`、`SessionSupervisor`、`MessageSessionOutcome`、`WatchHost` | 使用已准入的输入、`followUpEpoch`、`delivery`、单源执行终态和守望游标。报告的 `changed_files`、`evidence_refs` 和 `verdict_outcome` 可定位原始事实。测试数量与 diff 统计需另有固定来源。[Rust 输入 RPC](https://github.com/ly-ccx/Peer-Agent/blob/15f4a144c2a2923997f1744f33629c61af2e8e05/crates/peer-core-rpc/src/project_bot_live.rs#L508) |

## 2. 工作现场与事项详情

<a name="unified-work-panel-design"></a>

### 2.1 统一清单与空态

统一清单依序显示「需要你」「进行中」「已关闭」。同一 Bot 下，普通委派和结构化 Matter 使用同一种行。计划与执行按可信 `sessionId` 合并，已关联的子 Session 随 `matterId` 归入事项详情。计数使用去重及分组后的条目数。刚派发的普通任务和存量任务直接可见。用户可见的「未认领旧会话」分组、任务书零值占位与「认领为任务书」动作统一退役。[来源、归属与后台兼容](../../knowledge/decisions/141-bot-matter-brief-work-panel-and-thread-architecture.md#unified-work-panel-2026-12-02)

| 组 | 显示规则 |
|---|---|
| 需要你 | 有未结算的宿主决策、问题或审批才渲染，零条时完全不占位。受影响的行从原组移到这里，右侧显示「待确认」。激活行直达对应决策。 |
| 进行中 | 收纳推进、排队、等待与等报告的 Matter 和普通派发，按最近有效更新倒序。等待原因、唤醒来源与取消处理中的详情随原宿主状态可达。 |
| 已关闭 | 合并交付、成功、失败和取消，按权威更新时间倒序。已发生的结果、失败原因和取消回执随原详情可达。 |

有内容的主分组默认展开。「需要你」和「进行中」各显示前 5 条，「已关闭」默认显示最近 3 条。超出才出现「再显示 N 项」，N 为该组实际隐藏的条目数，按游标有界加载。「收起多余项」回到默认条数。分组标题单独控制整组开合。顶栏「历史」打开当前 Bot 的全量检索与归档。

顶栏只呈现非零的类别，依次为「待确认」和「进行中」，例如「1 待确认 · 2 进行中」「2 进行中」或「1 待确认」。仅有已关闭项时不显示胶囊。没有任何主清单条目时，保留顶栏、历史和次级入口，主区只显示一行次级文字「暂无事项」。空主分组、零值计数和占位卡不渲染。读取中、读取失败或失效继续显示真实的加载或恢复状态。

中英词条共用同一语义。「需要你 / Needs You」「进行中 / In Progress」「已关闭 / Closed」「待确认 / Pending Confirmation」「历史 / History」「再显示 N 项 / Show N More」「收起多余项 / Show Fewer」「暂无事项 / No work items yet」。计数和相对时间通过现有本地化接口输出。

### 2.2 Frost v2 像素标尺

视觉基准取 `e1614` 所附 `work-panel-unified-list-v1.html` 的「仅看新版」面板（SHA-256 `3df197c9bb313b0e7dbed228a362c550506e44c6b44ae751f10895046d936979`）。设计稿的外侧画布、对照工具栏、标签和示范点击回执属于原型注释。产品行激活直接导航。以下尺寸按默认字号、100% 缩放核对，放大字号时允许控件增高，保持可读和可达。

Desktop 继续按主区可用宽度选择 `344px` 停靠栏或 `min(380px, 92vw)`、`100dvh` 的覆盖抽屉。平贴分界为 `1px`，辅助区底距 `0px`。原型浮起面板的外壳为 `14px` 圆角、`1px` 边界、Frost 浮层阴影。以下局部圆角和轻填充为本次拍板的工作现场清单几何与选中态。实现消费共享 Frost / `--ui-*` 表面、文字、状态和焦点语义，原型的 `--f-*` 用于截图比对。可见文本和必要状态线索须达到现有 Frost 可访问性对比度，原型颜色与对比度口径有差异时使用达标的 Frost 语义色并在截图审阅中记录。

用于开合工作现场的顶栏切换按钮仅在面板实际打开时呈现激活态，关闭后立即恢复透明的非激活态，工作现场所有灰底表面必须复用与会话栏用户气泡同源的共享 Frost 语义灰底 token，严禁硬编码灰色或混用不一致的灰阶。

| 部位 | 定版尺寸与层级 |
|---|---|
| 顶栏 | 高 `44px`，右内距 `12px`、左内距 `14px`，底部 `1px` 分界。左侧依次是 `15px` 工作现场 SVG、`13px / 600` 标题和非零计数胶囊，间隔 `8px`。胶囊用二级表面、次级文字 `11px / 500`、`1px` 细边、`1px 8px` 内距与 `99px` 圆角。 |
| 顶栏操作 | 右侧「历史」和关闭间隔 `4px`，高度 `26px`、圆角 `7px`，默认透明，悬停使用轻 Frost 表面。「历史」左右内距 `8px`，`13.5px` 三横线 SVG 与 `12px / 500` 标签间隔 `5px`。关闭为 `26 × 26px`，居中 `13px` × 形 SVG，可访问名称为「收起工作现场」。 |
| 内容区和分组头 | 内容区内距 `8px 8px 10px`。组头通栏、无框、`12px / 500`、内距 `6px 6px 4px`、圆角 `6px`，前景为弱化灰，「需要你」标题和箭头为 Frost amber。左侧 `12px` chevron 与标题间隔 `6px`，收起旋转 `-90deg`。右侧总数 `11px`、弱化前景、`tabular-nums`。组内行距 `1px`，列表底距 `4px`。 |
| 条目行 | 通栏无边框，`min-height: 32px`、`padding: 5px 8px`、`border-radius: 7px`、`gap: 8px`。默认透明，悬停和选中分别用极轻的 Frost hover、active 表面填充，焦点沿共享 `focus-visible`。 |
| 展开余项 | 「再显示 N 项」用 `12px` 弱化文字、`6px` 圆角，内距 `4px 8px 6px 31px`，左缩进与任务标题线对齐。悬停使用轻表面。 |
| 次级区 | 主清单下方的分割线高 `1px`、四周留距 `6px`。依次收纳「产出与变更」「参考材料」「自动化与守望」，均沿组头与无框单行风格，产出与参考仅显示非零计数。产出与参考默认折叠，自动化有内容时按设计稿默认展开，空区默认折叠。展开的条目用 `14px` SVG、`12.5px` 次级文字、`8px` 间隔、`5px 8px` 内距和 `7px` 圆角。必要的材料空提示或守望说明用 `11.5px` 弱化文字，内距 `2px 8px 4px 31px`。 |

任务行由左到右固定四个位置。

1. **状态图标**为不可压缩的 `15 × 15px` 共享 `PeerIcon` 或 SVG。以 `16 × 16` viewBox、`1.5px` 描边及圆端线段为基准，几何见下表。
2. **标题**使用 `12.8px / 460`（紧凑字号 `12.8–13px`），占剩余宽度，`min-width: 0`，单行省略号。已关闭行用次级前景 `--text-secondary` 语义。用键盘和辅助技术可读取完整标题及状态。
3. **信号**在有未读新进展或未读失败时显示 `5px` 圆点，沿 Frost 前景色并提供「有新进展」「失败未读」说明。「需要你」用「待确认」替代圆点，文字 `11px / 500`、Frost amber 与淡 amber 背景、内距 `1px 6px`、圆角 `5px`。无信号时空位不占宽。
4. **相对时间**用 `11.5px` 弱化前景、`tabular-nums`，保持短格式「刚刚 / 2m / 13m / 37m / 3h」，取原有效更新时间。

| 行状态 | 图标 |
|---|---|
| 推进 | Frost amber 半圆进度环。默认圆心 `(8, 8)`、半径 `5.5`，右半填充 `M8 2.5A5.5 5.5 0 0 1 8 13.5Z`。 |
| 排队、等待或等报告 | 中性灰线性时钟或等待环。原型未列等待样例，沿共享状态图标，详情说明实际等待、唤醒来源和恢复路径。 |
| 需要你 | Frost amber 感叹圆环，半径 `5.6`，竖线 `M8 5.2v3.2`、圆点 `(8, 10.8)` 半径 `0.7`。 |
| 成功、已交付 | Frost green 圆勾，半径 `5.5`，勾线 `M5.6 8.2l1.6 1.6 3.3-3.5`。 |
| 失败 | Frost red 圆叉，半径 `5.5`，叉线 `M6 6l4 4M10 6l-4 4`。行内状态只表达一次。 |
| 已取消 | 弱化中性灰圆杠，半径 `5.5`，水平短线 `M5.5 8h5`。 |

图标形状和可访问名称传达状态。详情展示完整状态、原因及证据。任务行沿共享动效语义，原稿的短促反馈为行底色约 `110ms`、顶栏操作约 `120ms`、chevron 旋转约 `140ms`。动效可打断，减少动效时给出相同静态终态。

### 2.3 导航、恢复与详情

点击或键盘激活整行直接打开 Matter 详情或普通任务的原工作区，「需要你」直接定位到对应的原生决定。重跑、追问、diff、协同记录、验收标准和 Evidence 沿详情中的既有入口和权限。状态或路由刷新以真实宿主回执为准。Core 通知触发静默重读，按 Bot 保存折叠、选中和读位。返回列表恢复原行焦点和视口，关闭抽屉归焦触发点。选中行移组时沿同一条目恢复焦点，部分读取失败时保留获准的最后可读快照、标时和重试入口。切 Bot、失效和撤权清除过期投影。

Matter 详情分为三段。

1. **约定与产物。** 显示 `#N`、标题、现态、原发起消息或触发来源、简报与 `doneMeans`。完成标准是一句话或轻量条目，可标 `open | met | waived`。改约定通过 `briefRevision` 回看，实质放宽标准或豁免须有用户回执。交付前核对 Evidence 对目标版本和当前标准的覆盖。产物固定到提交/结果版本，缺源注明原因。Phase 3 仅在实测有需求时再评估结构化验收项。
2. **执行与依据。** 活跃 Run 显示角色、真实推进或等候原因和原控制入口。停止走原 session 权限及停稳回执。按 `sessionId` 与 `followUpEpoch` 看历史轮次，重试沿已确认的替代谱系。有 Git 执行绑定时，事项详情与子 Agent 视图中的活跃和历史 Run 及置顶产物直接展示宿主从 `deliveryBinding` 和工作区探测核验的 `repo · baseBranch@shortSha → taskBranch` 及 `worktree / 主工作区`，让用户一眼看清从哪个基线切出、在哪个分支推进，缺失字段按实标缺，并与工作现场及输入区的单仓或多仓 Git 分支观察保持同一口径。下钻子 Agent 执行沿单个 `44px` 顶栏面包屑 `peer-dev > #27 标题 > 🐱 R3 实现`。角色行猫标和文字同排居中，Git 血统独占一行铺满可用宽度，长引用可重排且箭头跟随目标分支。Run ID 默认显示前 `8` 字符，使用 `11px` 辅助色等宽字，tooltip 保留全长。返回恢复原事项读位、选中轮和焦点。原会话未记录测试计数、diff 或起止时，展示原报告及缺项。
3. **协作与决定。** 时间线按宿主 `seq` 显示事项评论、约定变化、派发、等待、裁决和证据链接。输入前标明「发到 #27 · 标题」。详情专属输入框自动增高，使用 `resize: none`。发表评论记录原意，可唤醒主 Bot 评估；明确追加工作只提交意图，后续执行走原准入。区分待发送、已保存、已调度与未知回执。失败保留该事项的草稿、IME 与引用，重试使用同一操作键。终态评论可继续，新执行须先明确重开。

## 3. 需要用户决定与交付

遇到真实取舍，主 Bot 在事项内挂一张 `Needs You` 快捷决策卡。给出精炼背景、一行聚焦提问和 2–3 个快捷选项，最多一个推荐项，始终允许自由文字回复。例如「旧设置有两种迁移路径。已有数据要全部保留吗？」可选「保留并迁移（推荐）」或「只迁移仍在使用的设置」。选项点击和自由文字均以宿主实际回执为准，有效答复经真实 IPC 结算为 `MatterActivity` 的 `decision_answered` 时间线条目，主 Bot 在该事项线程继续。普通任务沿原宿主卡处理。宿主确认最后一项决定结算后，行回到当前生命周期分组，顶栏计数同步更新。过期或失效显示恢复入口，仍有其他未决项时保持「待确认」。[ADR 118 原生卡片与回执](../../knowledge/decisions/118-openui-interactive-results-and-runtime-boundaries.md)

常规事项证据完整且无决策门，主 Bot 核验后直接置 `delivered`，主聊天只收到一张轻卡，列结果、依据和事项入口。不可逆或有外部副作用、用户签收、未通过标准的豁免、高风险越界变更，须经 `needs-you` 和既有宿主确认。受保护动作在获准后执行，交付等真实结算和证据齐备；签收体现在回执中。用户不满意可评论或显式重开。

## 4. 与 ADR 141 同步的宿主契约

| 产品行为 | 工程承载 |
|---|---|
| 稳定编号、活动和可读导出 | Rust Core 独占 SQLite WAL `project-runtime/matters.sqlite`，由 `peer-store` 持有，`PRAGMA user_version` 管 schema。单调 `#N`、`UNIQUE(scope, number)`、CAS `revision` / `briefRevision`、有序 `seq`、幂等 `operationId` 与事务 outbox 同源。按 `DATA_STORE_ENTRIES` 登记为 `device`，与 `memory-governance.sqlite`、`execution-resources.sqlite`、`bot-access.sqlite` 同类，普通便携复制排除库和 WAL/SHM。用户显式导出或复制脱敏只读 Markdown。~~禁止双写或向用户 Git 仓自动写文件。~~ 2026-12-08 ADR 159：身份仍只在 SQLite。`spec.md` 等正文由宿主写在数据根。仍然禁止自动写入用户 Git 仓。ADR 140 v2 的长期记忆正文使用可直接编辑的 Markdown 真源。 |
| 同 Bot 内的独立事项讨论 | 单一主 Bot 共享身份、记忆、权限、统一队列与租约。Prompt-Cache 优先，同一已准入配置、策略及记忆版本下主聊天和全部 Matter 回合共享字节级一致的 System Prompt 前缀（Persona + 项目规则 + ADR 140 `L7_CONTINUITY` 的 `MEMORY.md` 索引）。动态 brief、完成标准和近期活动仅在独立线程首条块或尾区。并行事项可见一行有界活跃目录，或用只读 `list_matters` / `read_matter`。写入绑定当前回合宿主授予的单一目标，冻结 `(botScope, matterId, sourceRef, revision)`。自然回复、`NO_REPLY`、有界唤醒及 Failure Hold 沿 [ADR 138](../../knowledge/decisions/138-project-bot-unified-scheduling-followup-and-natural-reply.md)。 |
| 调度和跟进 | ~~四个原子写工具 `create_matter`、`update_matter`（brief、`doneMeans`、状态、`needs-you` 问题）、`comment_matter` 和 `dispatch_matter_run`。同 Worker 续作用 `message_session`，新任务用 `spawn_session`。~~ 2026-12-08 ADR 159：新路径使用五个协作原语。旧名保留为适配层。派发、等待、停止、核验和交付分别看宿主回执。 |
| 工作树安全 | 无独立 worktree 时，单事项写 Run 严格串行，写完再串行审阅/补测。只允许完全不碰变动文件及相关共享活工作树状态的纯调研并行。有宿主核实的隔离时，最多 1 写 + 1 只读审阅/补测。只读针对冻结提交，需检出或跑测试时用独立 worktree。绑定、阻塞及阶段诊断按 [ADR 144](../../knowledge/decisions/144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md) 投影。单 Matter 多写须另经独立 Accepted ADR。全部服从 Bot/宿主全局配额与同写目标互斥。 |
| 历史与自动来源 | 普通委派直接进入统一视图，原记录和回执可读。存量按原身份显示，`adopt_legacy_session` 保留后台和 CLI 兼容用途。Automation / Objective Watch 自动建单默认关闭，Phase 3 按单条规则开关，按 `(scope, sourceDefinitionId, sourceEventId)` 去重并设冷却窗口，默认追加给同类未关闭事项。来源、时间和回链可查看。 |
| 跨端使用与记忆 | Desktop、Native CLI 与 TUI 共用 `peer-core-rpc` 的 `project.matter.*`。Native CLI 保留 `peer bots matter list/show/comment`，TUI 2.0 从 `F4` 或 `F6` 进入同一个工作现场，Enter 进入选中项详情或原决策交互。交付的已验证结论与架构裁决经 Channel B 与 Read-Before-Write 准入长期记忆，保留原信任级别。G09 硬擦除同步墓碑化 Matter 引用并脱敏受管正文与派生。[ADR 140 v2](../../knowledge/decisions/140-bot-layered-readable-memory-and-long-term-governance.md) |

## 5. 分期与体验验收

| 分期 | 交互落点与验收 |
|---|---|
| Phase 1 · 紧凑壳 | 从 PR #390 起步，只按可信 `sessionId` / `supersedes` 做极轻的确定性折叠，无编号、临时详情假壳或扩窗重挂。缺谱系按历史执行单列，可达原 Evidence、停止与审批。引用输入仍明确发到主聊天。 |
| Phase 2 · Matter 主链 | 已接入 Rust 事务 Store、四工具、`Needs You` 快捷决策卡、逻辑独立线程和 CLI/Desktop 联通。TUI 2.0 设计扩展原 Native TUI 只读入口。验证两个事项交错答复、主聊天轻卡只发一次、决策过期和回执未知时保留草稿、等待状态与唤醒来源一致、重开保留旧交付、跨端读到同一状态。用宽窄、键盘、真实 IME、减少动效与重连核对焦点、草稿、读位及权限。[ADR 141](../../knowledge/decisions/141-bot-matter-brief-work-panel-and-thread-architecture.md) |
| Phase 3 · 对照与触发 | 执行对照冻结来源，按同范围的可信前驱或用户指定基线比较。测试只比较同套件口径与范围，diff 只比较同仓库与基准口径，并标各自修订。缺固定事实或不可比时并排说明，保留原结果入口。验证逐规则自动建单的启用、重放、冷却和合并。 |

设计复用 Frost `--ui-*`、共享 SVG、Composer、动效及过渡的既有接缝；用户掌握焦点与阅读位置。工作现场、详情与输入已按 P06/P10、C216–C218 登记，Phase 2B 补记 U10/U13、T02/T03/T08/T09，原过渡见 T01/T05/T06/T07。实现任务进入 E04/E05/E06/E09/E15/E17，最终候选在 E13 回填行为证据。[Frost 体验规范](../../knowledge/specifications/peer-product-experience-standard.md) · [人机交互契约](../../knowledge/specifications/peer-human-agent-interaction-contract.md) · [动效](../../knowledge/specifications/motion-system.md) · [过渡](../../knowledge/specifications/transition-system.md) · [交互覆盖矩阵](./peer-interaction-standardization-matrix.md#adr-141-任务书与工作现场2026-11-30规范已接受) · [动效与过渡覆盖表](./peer-ui-motion-transition-matrix.md#adr-141-任务书导航与回执连续性2026-11-30规范已接受) · [改造计划](./peer-product-renovation-plan.md#adr-141-任务书与工作现场2026-12-01phase-2-已合入) · [体验交付规程](../../playbook/product-experience-development.md)

### Item #126 实施验收

- **Desktop 视觉。** 以实际 Electron 功能界面截取浅色、深色各四态，逐张对照定版 HTML 的顶栏、组头、32px 行、留白、图标、分隔、hover 和选中态。覆盖「需要你」有且仅显示一次、Matter 与刚派发的普通任务同时「进行中」、「已关闭」的成功/失败/取消，以及全空态。检查排队与等待图形、无重复失败标签、非零顶栏计数、超出条数和窄窗长标题。空态检查差异以 §2.1 为准。
- **列表与详情。** 单测覆盖仅 Matter、仅普通派发、混合来源、计划和执行重复、已关联子 Session、尚未关联派发、更新后关联、可信重试与续作、跨 scope 隔离、决定移组、已关闭排序以及先去重后计数分页。用已有工作区数据复核原历史、结果和原会话可达，并复核 `adopt_legacy_session` CLI 兼容。验证子 Run 失败仍可追踪，待结算及未知执行结果进入原恢复路径。
- **交互与恢复。** 在真实宿主验证行直达详情、需要你直达原卡、原决定回执和余项开合及历史检索。覆盖键盘、Enter/Escape、IME、窄宽切换、减少动效、读位和归焦，验证重连、读取失败及切 Bot 后没有重复行或跨 scope 迟到数据。详情中的重跑、追问、diff、协同记录、验收和 Evidence 仍可访问。
- **TUI 2.0 与双语。** 同步 `F4` / `F6` 面板中的分组、计数、去重、空态、更多、历史及 Enter 导航，使用原生终端状态语义。同步中英文 i18n、可访问名称、快捷动作帮助和用户文档。逐端检查旧的「未认领旧会话 / 认领为任务书」及英文对应词条、菜单和引导均已从产品界面移除。
- **交付证据。** 实施 PR 记录 P06/P10、C216–C218 及关联动效与过渡条目，随实现回填对应矩阵和改造任务。绑定候选 SHA、截图、合并投影单测、真实宿主交互与 TUI PTY 回执。按 Peer-Agent 验证分层核对 macOS、Windows、Linux 三端 CI 全绿，最终组合发布候选保留独立验收回执。
