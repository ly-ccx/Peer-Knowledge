# ADR 141：Peer Bot 任务书（Matter）、工作现场与逻辑线程架构

创建时间：2026-11-30

最后更新：2026-12-08（ADR 159 修订 D1、D2、D6：SQLite 仍是身份真源，无损正文改由宿主文件发布。前次 2026-12-07 Item #230。代码与发布验收另记）

状态：Accepted（2026-11-30 项目主人拍板。架构与体验约束生效，Phase 2A/2B 已合入开发线，发布验收另记。2026-12-07 Item #230 `e3528` 已批准设计稿并启动施工，代码与发布验收另记）

级别：A（事项存储、命令与协议、System Context、交付与执行准入）。包含 B 级宿主接线与 C 级界面表达。

基线：Peer-Knowledge `main` `39d005ef`，含 ADR 140 v2。Peer-Agent `PeerAgent/dev/0.1.0` `15f4a144` 为开发线观察基线，紧凑工作现场取自开放中的 PR #390 `d46cd4a`。[开发线固定源码树](https://github.com/ly-ccx/Peer-Agent/tree/15f4a144c2a2923997f1744f33629c61af2e8e05) · [PR #390](https://github.com/ly-ccx/Peer-Agent/pull/390)

配套：[产品与交互设计](../../design/product/peer-matter-brief-and-work-panel-design.md) · [ADR 图谱](./00-adr-map.md)

## 1. 背景与问题

一件工作经常跨实现、重试、审阅和补测。当前工作现场聚合会话和宿主卡片，重试可能换 `sessionId`，同 Worker 续作也可能复用它。交付承诺、讨论和证据因此散落在不同入口。新增任务书给这件工作一个稳定身份，让用户在同一处回看当前约定、为什么停下及如何验证交付。主聊天仍是发起、澄清、分流与接收交还的入口。

## 2. 核心对象与五态

- **Matter** 持有同 Bot 内稳定的 `matterId` 和显示编号 `#N`、来源、标题、目标、约束、`doneMeans`、状态及有序 `MatterActivity`。有独立可验证的交付、需要跨回合跟进，或用户明确要求立单时创建。普通问答直接回复。主聊天同时存在多个合理目标时先请用户选定。
- **Run** 链接本事项的实际执行轮，定位到同 scope 的 `(sessionId, followUpEpoch)` 与来源版本。执行绑定 Git 仓库时，Run 记录与置顶产物固定展示宿主从真实 `deliveryBinding` 和工作区探测核验的分支血统 `repo · baseBranch@shortSha → taskBranch` 与隔离形态 `worktree / 主工作区`，基线或分支事实缺失时按字段标缺，禁止用当前目录状态补推。Session、GoalPlan、WorkingPlan 和 Evidence 保留各自事实。原地续作增 epoch 时保留前轮，轮内 steer 只追加活动，新 session 按宿主确认的替代谱系继承。Automation / Objective Watch 保留各自定义、长期意图与观察游标，通过获准的事件提供事项来源。
- **完成标准** Phase 2 采用一句话或轻量清单 `doneMeans`，条目可选 `open | met | waived`。`briefRevision` 审计约定变化，裁决记录目标版本、原 Evidence、理由及裁决者。交付前复核旧证据是否覆盖当前标准与目标版本。Phase 3 仅在实测有需求时再评估结构化验收项。

| 状态 | 进入规则 |
|---|---|
| `pending` | 新建、等调度或显式重排。已接收派发可显示排队。 |
| `in_progress` | 主 Bot 或 Worker 实际在推进。仅剩外部等待时必须离开此态。 |
| `waiting` | 我方无实际推进、等待一个明确唤醒源。绑定 PR/CI watch、timer、Objective Watch 或显式待用户回执，到达后按原队列唤醒。行内显示在等什么。进入恢复队列时可回 `pending`，实际推进才进入 `in_progress`。 |
| `delivered` | 当前标准已有可核验的证据或经用户批准豁免，交付目标已冻结，相关派发、停止及决策均已结算。走 D4。 |
| `cancelled` | 有取消权的用户或授权策略提出取消，宿主完成影响确认与原执行结算。过程显示「取消处理中」，原报告与证据保留。 |

`needs-you` 是可叠加的置顶标记，来自未结算的宿主决策、问题或审批。仅剩等用户时，底层状态为 `waiting`，唤醒源为该回执。授权或执行效果未知时保留既有对账与恢复路径。Run 失败由主 Bot 裁决，迟到事实进入原有历史或显式风险提醒，终态重开需明确请求与原因。

> **2026-12-07 Item #230。** 右侧工作现场的任务书列表与详情改为读取同一次 `MatterDisplayState`。存储五态仍按上表。非 running 的活跃任务书不再折成「等待中」。见 [文末修订](#item-230-honest-states-2026-12-07)。代码与发布验收另记。

## 3. 核心决策

### D1 · SQLite 事务单源与 Markdown 导出

Rust Core 独占 `project-runtime/matters.sqlite`（SQLite WAL），`peer-store` 持有并以 `PRAGMA user_version` 管理 schema。创建、编辑、状态、活动、幂等回执与出站意图在同事务提交。按 scope 单调分配 `#N`，以 `UNIQUE(scope, number)` 约束，号码永不重用。整体 `revision` 和约定 `briefRevision` 用 CAS 保持当前性。每事项以唯一 `seq` 排活动。`(scope, operationId)` 重投相同请求返回原回执，异内容拒绝；编辑冲突返回现行版本并保留草稿。

按 `DATA_STORE_ENTRIES` 登记为 `device`，与 `memory-governance.sqlite`、`execution-resources.sqlite`、`bot-access.sqlite` 同类。普通便携复制排除数据库及 WAL/SHM。用户可显式导出或复制经授权和脱敏的只读 Markdown 快照。~~Matter 只写事务库，禁止双写和自动向用户 Git 仓库落文件。~~ 2026-12-08 ADR 159：身份、五态、CAS 与事件序仍只写事务库。无损正文由 Core 发布在宿主数据根并登记 SHA-256。仍然禁止向用户 Git 仓库自动落交接文件。ADR 140 v2 的人可直接编辑 Markdown 是长期记忆正文真源，事务与治理状态沿各自 SQLite。

### D2 · 同 Bot 逻辑独立线程与共享稳定前缀

主聊天与每个 Matter 共用同一项目主 Bot 的身份、记忆、权限、队列与宿主租约。宿主按主聊天或 `matterId` 路由持久输入、活动、自然回复、唤醒与历史投影，独立取回、独立压缩。旧输入默认主聊天。Matter 内有界 `WakeEnvelope` 按宿主确认的来源匹配轮次，继承 ADR 138 的事实围栏、32 KiB 总预算和 Failure Hold。2026-12-08 ADR 159 起，尾区携带文件指针与 SHA-256，不内联被截断的正文。

**Prompt-Cache 优先。** 同一已准入配置、策略和记忆版本下，主聊天与全部 Matter 回合共享字节级一致的 System Prompt 前缀（Persona + 项目规则 + ADR 140 `L7_CONTINUITY` 的 `MEMORY.md` 索引）。Matter brief、`doneMeans`、近期评论/活动、唤醒事件及其索引放在独立线程首条上下文块或当轮尾区。发送前复核当前准入及记忆撤销代次。缓存收益用 Provider 实际计量。

当轮尾区附同 Bot 活跃事项的一行只读目录，或提供有界只读 `list_matters` / `read_matter`，仅返回已授权的标题、状态和可公开的作用域线索，帮助发现重叠工作。宿主为既有事项写入冻结 `(botScope, matterId, sourceRef, revision)`，提交时复核；单回合限一个获准目标。建单以获准的显式来源创建唯一目标。跨事项读取、引用和 Worker 报告均不授予写权。

### D3 · 以真实 worktree 隔离决定并发

没有可靠独立 worktree 时，单事项写 Run 严格串行，写 Run 停稳后才串行审阅、补测。纯调研可并行，前提是完全不碰写 Run 的变动文件及相关共享活工作树状态。禁止共享活工作树上写入与基于这些变动的审阅或测试并发。

Phase 2 有宿主可验证的 worktree 隔离时，可开 **1 写 + 1 只读审阅/补测**。只读针对冻结提交，需检出或运行测试时使用独立 worktree，禁止访问写 Run 的活工作树。已有 `deliveryBinding.executionIsolation === 'worktree'` 可作为兼容门禁输入，宿主还须确认实际绑定。新绑定与准备阻塞沿 [ADR 144 D1–D2](./144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md)。Phase 3 的不重叠 worktree 多写属于后续方向，开放单 Matter 多写须经独立 ADR 接受。所有阶段统一受 Bot/宿主全局并发配额、同写目标互斥和原执行准入约束。

### D4 · 有据交付与 Needs You 快捷决策

常规事项证据完整且无人类决策门时，主 Bot 可核验后直接置 `delivered`，向主聊天发一张带目标、依据和回链的轻卡。不可逆或外部副作用、用户签收、未通过标准的豁免、高风险越界变更须先挂 `needs-you`，原宿主批准先于受保护动作，交付须等相应确认与真实证据齐备。签收保留为回执。已交付可直接评论，用户也可显式重开为 `pending`，已有获准执行实际启动时可进入 `in_progress`，历史交付继续可查。

遇到真实取舍时，主 Bot 可在事项内挂 `Needs You` 卡。卡片含精炼背景、一行聚焦提问、2–3 个快捷选项，最多一个推荐项，始终可自由文字回复。复用 ADR 118 原生交互卡与宿主回执，沿原审批权与版本守卫。有效选项或文字答复作为 `MatterActivity` 落库；宿主确认该决策已结算后，自动清掉对应的「需你处理」高亮并仅唤醒该 Matter 线程。其他未决来源继续显示。答复传达用户决定，受保护动作仍由原宿主完成授权检查。

### D5 · 历史只读与显式来源规则

> 工作现场的会话展示与用户认领入口以 [2026-12-02 修订增补](#unified-work-panel-2026-12-02) 为准。

旧历史默认只读聚合，永不批量回填 `#N`。用户或获授权的主 Bot 可显式认领挂载原会话，保留唯一归属、原回执和来源身份。Phase 1 从 PR #390 紧凑壳起步，只按可信 `sessionId` / `supersedes` 做轻量确定性折叠，引用发言沿现有入口回主聊天。

Automation / Objective Watch 自动建单默认关闭。Phase 3 按单条规则显式启用，使用 `(scope, sourceDefinitionId, sourceEventId)` 幂等去重并设冷却窗口，默认向同类未关闭事项合并追加。保留触发来源和规则回链，触发事实不授予执行或交付权限。

### D6 · 四个原子工具与全端同源

| 主 Bot 写工具 | 宿主动作 |
|---|---|
| `create_matter` | 校验已获准来源，原子建单、分配编号并回传身份和版本。2026-12-07 Item #230 起，同项目同目标的未关闭任务书由宿主去重，不另分配 `#N`。见 [文末修订](#item-230-honest-states-2026-12-07)。 |
| `update_matter` | CAS 更新 brief / `doneMeans` / 状态或提出 `needs-you` 问题。实质放宽标准和豁免须核对用户原回执。 |
| `comment_matter` | 幂等追加评论、跟进请求或裁决说明，校验引用；评论本身不授予执行。 |
| `dispatch_matter_run` | 冻结 Matter 约定和执行关系，走统一 Supervisor。用 `message_session` 续作同 Worker，用 `spawn_session` 承接新任务。仅返回实际获准结果及来源身份。 |

`peer-core-rpc` 的 `project.matter.*` 提供版本化读写契约，Desktop 通过受信桥接投影。Phase 2 同步提供 Native CLI `peer bots matter list/show/comment`（有界只读与同契约评论）及 Native TUI 只读视图（当前 Bot 内按 `F6` 开关列表，Enter 打开详情），动作和回执统一由 Rust Core 判定。事项及子 Agent 执行共用单个 `44px` 顶栏面包屑，例如 `peer-dev > #27 标题 > 🐱 R3 实现`。

## 4. 协议、恢复与关联边界

- **持久副作用。** 事务 outbox 交给既有宿主执行调度、输入唤醒与交付轻卡。事实按原事件身份和 revision 去重，轻卡以 `(matterId, activityId)` 去重。调度、交付和取消争用同一准入条件，未决派发或停止结算阻止交付，迟到结果不能启动终态事项。中断后先用原回执对账，效果未知保全原记录并阻止盲重派。数据库事务不跨模型或 Worker 调用。
- **读写边界。** `peer-project-agent` 负责 Matter 语义与宿主门禁，`peer-store` 负责写入。Scope、角色、来源、版本和现时权限由 Core 校验，Worker 无 Matter 写能力。读分页有界，游标绑定 scope，变更通知仅提示重读；重连按水位补读，撤权丢弃迟到投影。未知 schema 拒绝写入，旧桥保留可用历史入口。活动引用原报告和固定 Evidence，原源缺失、清理或撤权时明示原因，禁止由当前工作区补造。导出沿相同门禁。
- **执行与输入。** [ADR 138](./138-project-bot-unified-scheduling-followup-and-natural-reply.md) 的 `SessionSupervisor` 仍是执行终态唯一发射者，自然回复与 `NO_REPLY` 在目标线程消费。按 [终局 ADR 133](./133-unified-rust-core-and-dual-host-architecture.md)、[ADR 131](./131-native-cli-contract-storage-and-recovery.md) 和 [ADR 85](./85-project-agent-hosts-inputs-and-surfaces.md) 复用单核、writer floor、租约、持久输入和本机授权。按 [ADR 118](./118-openui-interactive-results-and-runtime-boundaries.md) 复用固定引用与原生动作，按 [ADR 137](./137-web-research-verifier-floor-and-preparation-recovery.md) 保持联网只读核验下限及普通 headless 范围。
- **与记忆双向联动。** 交付中已验证的结论和有真实裁决回执的架构决定作为 [ADR 140 v2 Channel B](./140-bot-layered-readable-memory-and-long-term-governance.md#35-终态订阅与三通道学习准入) 的候选来源，按各自证据、来源身份和 Read-Before-Write 准入长期记忆。用户明确裁决保留原出处与信任级别，未经独立验证的工程断言不得标为 `verified`。过程碎评论不自动学习。[ADR 140 v2 G09](./140-bot-layered-readable-memory-and-long-term-governance.md#23-验收口径与-slo) 永久擦除同时使 Matter 引用墓碑化、清除受管派生中的受影响正文和转述，含库页/WAL/SHM、可恢复副本、消息、待投递、请求和导出投影。未完成时禁止回读和再次发送相关内容，完成回执须覆盖本域。保留允许的安全元数据和独立 Evidence，防止历史回放或受管恢复复活原记忆。

## 5. 分期与门禁回执

| 分期 | 交付范围与候选门禁 |
|---|---|
| Phase 1 · 紧凑壳 | 以 PR #390 为起点，保留现有历史、停止、审批与原详情。只做轻量可信折叠，缺链单列，无 Matter 编号、完整详情壳或临时重挂锚点。用真实已有回执核对折叠、原入口可达和原状态表达。 |
| Phase 2 · Matter 主链 | Rust 事务 Store、四工具、快捷决策卡、独立线程、Desktop/Native CLI 联通与 TUI 只读。验证多客户端编号/CAS、同键回放、断流重启与未知副作用对账、权限与擦除反测、A/B 交错回复及前缀逐字节一致、等待唤醒与交付门、真实 worktree 才允许的 1 写 + 1 只读。 |
| Phase 3 · 对照与触发 | 来源冻结且口径可比的轮次对照、逐规则去重自动建单。验证共享活目录拒绝并发、全局配额/同目标互斥、不可比时注明原因与原证据可查，以及重放、冷却、暂停与默认合并。单 Matter 多写作为后续独立决策。 |

分别给源码实现、定向验证和最终组合发布候选登记回执。使用隔离数据根、真实 Core 协议和宿主入口验证权限、恢复与工作树行为。验收包括 Desktop 键盘、IME、焦点与读位，以及终端对等；正式发布沿全量门禁。

Phase 2A/2B 已合入 `PeerAgent/dev/0.1.0` `fdeb9e6a097c91716f476eff71c0f4dec3c2ec63`，覆盖 SQLite WAL 事务 Store、Desktop 工作现场与详情、Native CLI 和 TUI。候选 `efa84a5ef8f39a9ed42cb48583fc04e3782cac34` 已通过隔离 Electron 专项、Native CLI 集成与 TUI PTY，三端 PR L2 门禁通过。最终组合候选沿独立发布门禁验收。[Peer-Agent PR #411](https://github.com/ly-ccx/Peer-Agent/pull/411) · [PR L2](https://github.com/ly-ccx/Peer-Agent/actions/runs/46608144338) · [交互覆盖矩阵](../../design/product/peer-interaction-standardization-matrix.md#adr-141-任务书与工作现场2026-11-30规范已接受)

## 6. Native TUI 2.0（2026-12-01，Item #99）

项目主人接受 Peer Frost v2 Terminal Edition。该设计将 §3、§5 中 Phase 2 的 Native TUI 只读入口升级为工作现场内的任务书详情、快捷决策及独立线程评论。F4 和 F6 进入同一工作现场；选中任务书及关联 Run 时在同一主区域逐级导航。Run 的协同记录沿 ADR 143 的只读投影。当前终端运行的 Worker 通过现有 ConversationOutput 端口提供临时输出流，已提交的报告与工具依据仍由原宿主投影提供。

终端通过 Native CLI 宿主调用 Core 的同一 `project.matter.*` 处理契约。快捷决策携带 operationId 与当前版本，评论携带 operationId 和 Matter 身份。宿主沿既有租约与事务校验提交，终端刷新权威回执与活动。Ratatui 仅接收展示数据与发出视图动作。此次采纳更新终端界面与宿主接线，发布验收另记。

<a name="unified-work-panel-2026-12-02"></a>

## 修订增补（2026-12-02）：统一工作现场清单与退役「未认领旧会话 / 认领为任务书」

项目主人于 `e1614` 接受 Item #126。RC.49 中，普通 `spawn_session` 派发即使刚刚开始，也被排到「未认领旧会话」，而任务书区持续显示零值。工作现场改为当前 Bot 工作区的统一事项流。本增补替代 D5 中可见的手工认领和按来源分列的旧展示，并将 §2 的行内等待说明移至详情及可访问状态说明。§6 的 TUI 2.0 工作现场使用同一投影。

### 界面退役与兼容

- Desktop、Peer TUI 2.0 和其他产品可见界面移除「未认领旧会话」（Unclaimed legacy sessions）分组、「认领为任务书」（Claim as Brief）按钮及其菜单、键盘和辅助技术入口。统一清单取代任务书专用零计数、占位与分开的交付、取消折叠组。Bot 与宿主自动追踪委派，普通派发从首次可见起即入列。
- `project-runtime/matters.sqlite` 继续作为 Matter 的 SQLite WAL 事务真源。结构化 `needs-you` 决策、同 Matter 在真实隔离下的 **1 写 + 1 冻结版本审阅/补测**、Run 的 Git 血统与 Evidence 仍遵循 D1–D4。保留 `adopt_legacy_session` 的后台存储及 CLI 兼容接口和原授权、唯一归属、来源、回执约束。投影本身只读，既有记录直接可读，无需批量回填 `#N`、转换记录或改变普通派发建单条件。自动化与守望的自动建单仍沿 D5 的逐规则准入。

### 统一工作流投影

- **来源与身份。** 在当前 Bot 工作区的授权 scope 内，工作现场合并结构化 Matter 和普通委派的 GoalPlan / Session。先按 `matterId` 合并同一 Matter，按可信 `sessionId` 将指向同一普通派发的计划与执行合为一行。已有宿主确认的 Matter 归属或 Run 关联时，对应子 Session 及其计划只在该 Matter 的详情下可达。关联缺失时保留普通委派条目，标题、时间、相似文本和前端选中态均不能建立归属。重试和续作沿已确认的谱系，保留原轮次和结果入口。去重先于分组、计数及分页。重连和迟到更新沿既有 scope、版本与水位校验，切 Bot 或撤权时丢弃过期投影。
- **需要你。** 有来自宿主的未结算决策、问题或审批时优先投影到此组，每个受影响条目只显示一次。点击直接进入对应的原决策交互。宿主确认结算后按剩余未决项与当前生命周期重新投影。此组为零时整组隐藏。
- **进行中。** 收纳 `active`、`running`、`queued`、`waiting`、`awaiting_report` 及对应的 Matter `pending`、`in_progress` 等未关闭状态。推进、排队和等待按宿主事实表达。真实终态到达前保留原状态及恢复入口，未知执行结果继续对账。2026-12-07 Item #230 起，任务书行的可见标签改由 [MatterDisplayState](#item-230-honest-states-2026-12-07) 派生，不再把非 running 活跃任务书折成「等待中」。
- **已关闭。** 合并 `delivered` / `succeeded`、`failed`、`cancelled` 等已结算终态，按权威更新时间倒序排列。Matter 的关闭资格仍由 Matter 状态与 D4 判定，子 Run 的成功或失败保留为执行事实。默认仅展示最近几项，余项按需展开，顶栏「历史」进入当前 Bot 的全量检索和归档。

每组只在有条目时显示，顶栏只汇总非零的「待确认」和「进行中」。行点击直达事项详情、原任务工作区或对应决定，详情保有原授权下的重跑、追问、diff、协同记录、验收及证据。主清单之后以细分隔线收纳「产出与变更」「参考材料」「自动化与守望」。

后续 Peer-Agent 实施在同一 PR 更新 Desktop、Peer TUI 2.0 对应入口与中英 i18n、用户文档，清除旧分组、动作和面向用户的引导。真实 Electron 浅色及深色逐图核对「需要你」「进行中」「已关闭」「全空」四种状态，覆盖 Matter 与普通派发去重、老数据兼容、决策回执和三端 CI。发布验收按候选另记。[定版设计与实施验收](../../design/product/peer-matter-brief-and-work-panel-design.md#unified-work-panel-design)

## 2026-12-03 · 统一任务手册衔接

[ADR 147](./147-unified-matter-dossier-default-intake-and-verified-closure.md) D1–D4、D6 接续 §2、D4、§6 与 12-02 增补中的新工作默认立单、验收、活动和跨端入口。有可信归属统一打开手册，旧无主会话沿原身份只读回看。保留同 Bot 线程、逐规则建单、受限后台兼容及 D3 隔离准入。

## 2026-12-03 · 持久化同事工作台衔接

D2 接续原工作现场和底栏展开方式。原 Matter 与 Run 归属、活动和历史读模进入同一按需工作台。 [ADR 148](./148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md)

<a id="thin-ledger-desktop-2026-12-06"></a>
## 2026-12-06 · RC.54 Desktop 工作现场与归档

Item #215（`e3191`）批准薄账本设计。本节替代 2026-12-02 增补的桌面统一清单首屏和默认展开已关闭预览。桌面始终显示任务书标题与活跃计数，零活跃显示空态。未结算的旧派发决定仍需有入口。已关闭任务书与旧历史进入默认折叠的归档区，支持搜索及继续载入。

同一旧派发的尝试按宿主 `supersedes / supersededBy` 或已核实的同委派 Work 关系收拢，保留逐次记录、来源、状态和完整会话入口。同名不构成关系，缺链和分页范围须保留真实可读状态。恢复入口仅在宿主投影确认实际暂停时显示，执行仍经原准入。此补订应用于 Desktop 读投影，不修改历史事实、Matter 编号、派发准入或 Native 的默认呈现。

<a id="item-230-honest-states-2026-12-07"></a>
## 2026-12-07 · Item #230：诚实任务书状态、同目标去重与空重复草稿

Item #230（`e3528`）已批准设计稿并启动施工，代码与发布验收另记。本节修订 §2 的可见状态、D6 的 `create_matter`，以及谁可以提议 `cancelled`。存储五态、D4 交付门、Needs You 的宿主回执，以及已启动 Run 的用户取消边界继续有效。同一修订见 [ADR 147](./147-unified-matter-dossier-default-intake-and-verified-closure.md#item-230-honest-states-2026-12-07)。

### 单一 `MatterDisplayState`

右侧「工作现场 → 任务书」列表与任务书详情读取同一次派生，两处标签 100% 同源。废除把非 running 的活跃任务书一刀切显示成「等待中」。`MatterDisplayState` 只是展示投影，不新增存储状态，也不改写 `pending`、`in_progress`、`waiting`、`delivered`、`cancelled`。已交付与已取消仍用各自终态，不进入下表。其他投影这份任务书状态的入口使用同一派生。

按下列顺序取第一条命中。最新 Run 指宿主按准入顺序记录的最后一轮，不以客户端时钟挑选。

| 顺序 | 宿主事实 | 展示 |
|---|---|---|
| 1 | 存在未结算的宿主决定、问题或审批 | **待你拍板** |
| 2 | 存在运行中的 Run | **推进中** |
| 3 | 最新 Run 已是 `result_ready`，签收尚未写入 | **待验收** |
| 4 | 最新 Run 失败，或该轮执行受阻且当前没有更新的运行中 Run | **执行受阻** |
| 5 | 存储状态为 `waiting`，唤醒源是真实外部阻塞（PR/CI watch、timer、Objective Watch 或其他已登记的外部唤醒），且不是未决用户决定，也不是失败或未启动 | **等待中** |
| 6 | 存储状态为 `pending`（`status == Pending`），且 `runs` 为空 | **未启动** |

`result_ready` 待签收只显示「待验收」，它本身不是「待你拍板」。另有未结算决定或审批时，顺序 1 优先。只有顺序 5 命中才显示「等待中」，详情同时保留该外部唤醒源。未命中上表的活跃任务书保持宿主事实可读；列表与详情给出同一个未命中结果，禁止改写成「等待中」。

### `create_matter` 防呆去重

同一项目 scope、同一已确认目标下，若已有未关闭任务书，`create_matter` 不分配新 `#N`，回传既有 `matterId`、`revision` 和去重事实。已有多份时回传编号最小的那一份。标题相似、时间相邻或目录相近不能当成同一目标。多个真实独立目标仍分单。operation ID 重放沿 D1 的原回执。

### 主 Bot 有界取消空重复草稿

`Actor::Bot` 的主 Bot 可以取消自己误建的空重复草稿，而且只能取消这种草稿。宿主不采信模型自称「重复」或「误建」。调用者必须是这份任务书的创建者；Worker 没有 Matter 写工具，不能走这条路径。同一项目、同一已确认目标下必须仍有另一份未关闭任务书，取消不得拿走最后一份。

在此之上，下列四项安全前置必须同时成立：

1. `status == Pending`。
2. `runs.is_empty()`。
3. 没有未决用户决定。
4. 没有外部副作用，也没有资源 Claim。

请求还要附带非空 `reason`。`reason` 写入取消活动，供审计。任一条件不成立就拒绝，并且不改变状态。

取消仍走既有取消交易，不新开写工具，原活动保留。已经启动过 Run，或带有外部副作用、资源 Claim、未决用户决定的任务书，取消权仍只在用户或既有授权策略。未知执行效果沿 [ADR 126](./126-execution-resource-claim-closure-and-unknown-retention.md) 与 [ADR 127](./127-unknown-outcome-reconciliation-and-delegated-resolution.md)，不能靠这条路径抹掉。

<a id="adr159-revision-2026-12-08"></a>

## 2026-12-08 · ADR 159：双层真源与五个协作原语

[ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 修订 D1、D2、D6。D6 的 `create_matter`、`update_matter`、`comment_matter`、`dispatch_matter_run` 在新路径由五个协作原语取代，旧名保留为兼容适配层，并继续执行 Item #230 的同目标去重与空草稿取消。D3 的串行和 1 写 + 1 冻结审阅、D4 的原生 Needs You、D5 的不批量回填保持。存储五态不新增 CHECK 值。统一 6 态 `lifecycleState` 由 Core 派生。
