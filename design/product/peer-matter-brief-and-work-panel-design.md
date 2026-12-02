# Peer 任务书（Matter）与工作现场产品及交互设计

创建时间：2026-11-30

最后更新：2026-12-02（工作树安全与分期对齐 ADR 144。2026-12-01 同步 Phase 2B 实施与专项验证）

状态：配套 [ADR 141](../../knowledge/decisions/141-bot-matter-brief-work-panel-and-thread-architecture.md) 的已接受体验约束。Phase 2A/2B 已合入开发线 `fdeb9e6a097c91716f476eff71c0f4dec3c2ec63`，最终组合发布验收另记。[Peer-Agent PR #411](https://github.com/ly-ccx/Peer-Agent/pull/411)

设计时基线：Peer-Knowledge `main` `39d005ef`，含 ADR 140 v2。Peer-Agent `PeerAgent/dev/0.1.0` `15f4a144` 含已合入的 #388 / #389，紧凑工作现场按开放中的 PR #390 `d46cd4a` 观察。[开发线固定源码树](https://github.com/ly-ccx/Peer-Agent/tree/15f4a144c2a2923997f1744f33629c61af2e8e05) · [PR #390](https://github.com/ly-ccx/Peer-Agent/pull/390)

## 1. 从主聊天立单，在工作现场跟进

当交付可以独立验证且需要持续跟踪时，主 Bot 建一份任务书。用户明确说「立单跟进」也可直接发起。标题、目标、必要约束和一句完成标准足以起步。「设置在哪」直接答。「修复设置重启后丢失并验证旧配置可读」建单。「每周查一次是否退化」先配守望，触发后按规则决定是否建单。同一交付的补充归原单，独立成果可另立。用户在主聊天只说「继续」且有多个合理事项时，先请用户选择，选中侧栏或最近更新时间不参与路由。

| 已观察接缝 | 用途与限制 |
|---|---|
| PR #390 的 `BotWorkPanel`、`BotWorkMatterList`、`BotWorkSessionRow` 与 `botWorkPanelState.ts` | 复用紧凑行、折叠、宽窄容器和历史入口。现有行来自 session、card、grant、objective；父子折叠受 lane 约束，交付预览按执行截取。同件事跨轮可能换 session，也可能原地续作。[工作现场列表](https://github.com/ly-ccx/Peer-Agent/blob/d46cd4a8e48871b89e5e8597c14a15b3cadc2533/apps/desktop/renderer/src/project-agent/conversation/BotWorkPanel.tsx#L204) · [行投影](https://github.com/ly-ccx/Peer-Agent/blob/d46cd4a8e48871b89e5e8597c14a15b3cadc2533/apps/desktop/renderer/src/project-agent/state/botWorkPanelState.ts#L131) |
| `SessionDetail`、`TaskWorkspaceView`、`taskConversationState.ts` | 原详情已有核验、Evidence、报告和协作入口。现有 `taskRefs: [sessionId]` 与可选 `answerTo` 直发到主聊天。Phase 2 以持久目标接入事项线程，仍可下钻原会话。[引用输入](https://github.com/ly-ccx/Peer-Agent/blob/d46cd4a8e48871b89e5e8597c14a15b3cadc2533/apps/desktop/renderer/src/project-agent/task-workspace/TaskWorkspaceView.tsx#L144) |
| `useBotWorkPanelData`、`taskOverview:list` / `taskOverview:changed`、`BotWorkGitSection` | 继续提供产出变更和参考材料。TaskOverview 的 `taskId` 可能来自对话、计划或自动化，Matter 使用独立身份。工作区 Git 快照仅提供工作区观察。 |
| `peer-core-rpc`、`SessionSupervisor`、`MessageSessionOutcome`、`WatchHost` | 使用已准入的输入、`followUpEpoch`、`delivery`、单源执行终态和守望游标。报告的 `changed_files`、`evidence_refs` 和 `verdict_outcome` 可定位原始事实。测试数量与 diff 统计需另有固定来源。[Rust 输入 RPC](https://github.com/ly-ccx/Peer-Agent/blob/15f4a144c2a2923997f1744f33629c61af2e8e05/crates/peer-core-rpc/src/project_bot_live.rs#L508) |

## 2. 工作现场与事项详情

Desktop 按窗口及主区实测可用宽度选择宽屏停靠或窄屏覆盖。停靠栏 `344px` 平贴，左侧 `1px` 分隔，辅助区底距 `0px`。窄屏抽屉宽 `min(380px, 92vw)`，高 `100dvh`，实测 `380 × 760px`、右距 `0px`。沿用右上 `×`、折叠与历史入口，关闭抽屉时归焦触发点。对话 flex 子项使用 `min-width: 0`。行内显示 `[状态] #27 修复设置重启丢失 · 等 CI · 更新时间`，完整标题与原因可用键盘读取，颜色之外保留文字。活跃项按最近有效变更排序，折叠和读位按 Bot 恢复。默认按交付时间展示最近 5 个已交付事项，更多按游标加载。已取消独立折叠，保留原因和原产物。下半区继续呈现产出变更、参考材料、自动化与守望，工作区快照标明作用域。

含失败记录的未认领旧会话单列为可读历史。符合认领条件的卡片右下角提供 `24px` 描边 Frost v2 按钮「认领为任务书」。显式提交标题、目标及完成标准后，由 Core 分配 `#N`，成功后移除旧会话行。

| 组 | 用户看到的状态 |
|---|---|
| 待处理 · `pending` | 已建、排队或待重排。 |
| 进行中 · `in_progress` | 主 Bot 或 Worker 实际在推进，仅等 CI、审阅、限额恢复或定时时退出此态。 |
| 等待中 · `waiting` | 行内直接说在等什么。必须绑定明确的唤醒源（PR/CI watch、timer、Objective Watch 或显式待用户回执）。仅剩用户决定时，按决策回执唤醒。 |
| 已交付 · `delivered` | 可查看交付版本、完成标准和依据。支持追加评论或显式重开为 `pending`，获准执行实际启动可进入 `in_progress`。保留原交付记录。 |
| 已取消 · `cancelled` | 显示已结算的取消和原因，未结算时标「取消处理中」。 |

`needs-you` 是优先置顶覆盖标记。原事项行移到「需你处理」，从重复位置移除。无 Matter 归属的原宿主卡继续可达，在原回执上处理。Core Matter 通知触发静默重读，保留可见行的阅读锚点、折叠展开态及焦点。部分读取失败时保留最后可读快照、标时及重试入口。切 Bot、失效和撤权清除不再获准的投影。

Phase 2 详情分为三段。

1. **约定与产物。** 显示 `#N`、标题、现态、原发起消息或触发来源、简报与 `doneMeans`。完成标准是一句话或轻量条目，可标 `open | met | waived`。改约定通过 `briefRevision` 回看，实质放宽标准或豁免须有用户回执。交付前核对 Evidence 对目标版本和当前标准的覆盖。产物固定到提交/结果版本，缺源注明原因。Phase 3 仅在实测有需求时再评估结构化验收项。
2. **执行与依据。** 活跃 Run 显示角色、真实推进或等候原因和原控制入口。停止走原 session 权限及停稳回执。按 `sessionId` 与 `followUpEpoch` 看历史轮次，重试沿已确认的替代谱系。有 Git 执行绑定时，事项详情与子 Agent 视图中的活跃和历史 Run 及置顶产物直接展示宿主从 `deliveryBinding` 和工作区探测核验的 `repo · baseBranch@shortSha → taskBranch` 及 `worktree / 主工作区`，让用户一眼看清从哪个基线切出、在哪个分支推进，缺失字段按实标缺，并与工作现场及输入区的单仓或多仓 Git 分支观察保持同一口径。下钻子 Agent 执行沿单个 `44px` 顶栏面包屑 `peer-dev > #27 标题 > 🐱 R3 实现`。角色行猫标和文字同排居中，Git 血统独占一行铺满可用宽度，长引用可重排且箭头跟随目标分支。Run ID 默认显示前 `8` 字符，使用 `11px` 辅助色等宽字，tooltip 保留全长。返回恢复原事项读位、选中轮和焦点。原会话未记录测试计数、diff 或起止时，展示原报告及缺项。
3. **协作与决定。** 时间线按宿主 `seq` 显示事项评论、约定变化、派发、等待、裁决和证据链接。输入前标明「发到 #27 · 标题」。详情专属输入框自动增高，使用 `resize: none`。发表评论记录原意，可唤醒主 Bot 评估；明确追加工作只提交意图，后续执行走原准入。区分待发送、已保存、已调度与未知回执。失败保留该事项的草稿、IME 与引用，重试使用同一操作键。终态评论可继续，新执行须先明确重开。

## 3. 需要用户决定与交付

遇到真实取舍，主 Bot 在事项内挂一张 `Needs You` 快捷决策卡。给出精炼背景、一行聚焦提问和 2–3 个快捷选项，最多一个推荐项，始终允许自由文字回复。例如「旧设置有两种迁移路径。已有数据要全部保留吗？」可选「保留并迁移（推荐）」或「只迁移仍在使用的设置」。复用 [ADR 118](../../knowledge/decisions/118-openui-interactive-results-and-runtime-boundaries.md) 原生卡片与宿主回执。选项点击和自由文字均以宿主实际回执为准，有效答复经真实 IPC 结算为 `MatterActivity` 的 `decision_answered` 时间线条目，刷新后同步清除已结算的「需你处理」徽章及对应顶栏提示点，主 Bot 在该事项线程继续。过期或失效显示恢复入口，仍有其他阻塞时保持对应高亮。

常规事项证据完整且无决策门，主 Bot 核验后直接置 `delivered`，主聊天只收到一张轻卡，列结果、依据和事项入口。不可逆或有外部副作用、用户签收、未通过标准的豁免、高风险越界变更，须经 `needs-you` 和既有宿主确认。受保护动作在获准后执行，交付等真实结算和证据齐备；签收体现在回执中。用户不满意可评论或显式重开。

## 4. 与 ADR 141 同步的宿主契约

| 产品行为 | 工程承载 |
|---|---|
| 稳定编号、活动和可读导出 | Rust Core 独占 SQLite WAL `project-runtime/matters.sqlite`，由 `peer-store` 持有，`PRAGMA user_version` 管 schema。单调 `#N`、`UNIQUE(scope, number)`、CAS `revision` / `briefRevision`、有序 `seq`、幂等 `operationId` 与事务 outbox 同源。按 `DATA_STORE_ENTRIES` 登记为 `device`，与 `memory-governance.sqlite`、`execution-resources.sqlite`、`bot-access.sqlite` 同类，普通便携复制排除库和 WAL/SHM。用户显式导出或复制脱敏只读 Markdown，禁止双写或向用户 Git 仓自动写文件。ADR 140 v2 的长期记忆正文使用可直接编辑的 Markdown 真源。 |
| 同 Bot 内的独立事项讨论 | 单一主 Bot 共享身份、记忆、权限、统一队列与租约。Prompt-Cache 优先，同一已准入配置、策略及记忆版本下主聊天和全部 Matter 回合共享字节级一致的 System Prompt 前缀（Persona + 项目规则 + ADR 140 `L7_CONTINUITY` 的 `MEMORY.md` 索引）。动态 brief、完成标准和近期活动仅在独立线程首条块或尾区。并行事项可见一行有界活跃目录，或用只读 `list_matters` / `read_matter`。写入绑定当前回合宿主授予的单一目标，冻结 `(botScope, matterId, sourceRef, revision)`。自然回复、`NO_REPLY`、有界唤醒及 Failure Hold 沿 [ADR 138](../../knowledge/decisions/138-project-bot-unified-scheduling-followup-and-natural-reply.md)。 |
| 调度和跟进 | 四个原子写工具 `create_matter`、`update_matter`（brief、`doneMeans`、状态、`needs-you` 问题）、`comment_matter` 和 `dispatch_matter_run`。同 Worker 续作用 `message_session`，新任务用 `spawn_session`。派发、等待、停止、核验和交付分别看宿主回执。 |
| 工作树安全 | 无独立 worktree 时，单事项写 Run 严格串行，写完再串行审阅/补测。只允许完全不碰变动文件及相关共享活工作树状态的纯调研并行。有宿主核实的隔离时，最多 1 写 + 1 只读审阅/补测。只读针对冻结提交，需检出或跑测试时用独立 worktree。绑定、阻塞及阶段诊断按 [ADR 144](../../knowledge/decisions/144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md) 投影。单 Matter 多写须另经独立 Accepted ADR。全部服从 Bot/宿主全局配额与同写目标互斥。 |
| 历史与自动来源 | 旧会话默认只读聚合，绝不批量回填 `#N`；用户或获授权的主 Bot 可显式认领挂载。Automation / Objective Watch 自动建单默认关闭，Phase 3 按单条规则开关，按 `(scope, sourceDefinitionId, sourceEventId)` 去重并设冷却窗口，默认追加给同类未关闭事项。来源、时间和回链可查看。 |
| 跨端使用与记忆 | Desktop、Native CLI 与 TUI 共用 `peer-core-rpc` 的 `project.matter.*`。Phase 2 已接入 Native CLI `peer bots matter list/show/comment` 与 Native TUI 的 `F6` 只读视图（Enter 进详情）。交付的已验证结论与架构裁决经 [ADR 140 v2](../../knowledge/decisions/140-bot-layered-readable-memory-and-long-term-governance.md) Channel B 与 Read-Before-Write 准入长期记忆，保留原信任级别，过程碎评论不自动学习。G09 硬擦除同步墓碑化 Matter 引用并脱敏受管正文与派生，禁止经事项历史、导出或恢复复活。 |

## 5. 分期与体验验收

| 分期 | 交互落点与验收 |
|---|---|
| Phase 1 · 紧凑壳 | 从 PR #390 起步，只按可信 `sessionId` / `supersedes` 做极轻的确定性折叠，无编号、临时详情假壳或扩窗重挂。缺谱系按历史执行单列，可达原 Evidence、停止与审批。引用输入仍明确发到主聊天。 |
| Phase 2 · Matter 主链 | 已接入 Rust 事务 Store、四工具、`Needs You` 快捷决策卡、逻辑独立线程和 CLI/Desktop 联通，TUI 提供只读。验证两个事项交错答复、主聊天轻卡只发一次、决策过期和回执未知时保留草稿、等待行与唤醒来源一致、重开保留旧交付、跨端读到同一状态。用宽窄、键盘、真实 IME、减少动效与重连核对焦点、草稿、读位及权限。 |
| Phase 3 · 对照与触发 | 执行对照冻结来源，按同范围的可信前驱或用户指定基线比较。测试只比较同套件口径与范围，diff 只比较同仓库与基准口径，并标各自修订。缺固定事实或不可比时并排说明，保留原结果入口。验证逐规则自动建单的启用、重放、冷却和合并。 |

设计复用 Frost `--ui-*`、共享 SVG、Composer、动效及过渡的既有接缝；用户掌握焦点与阅读位置。工作现场、详情与输入已按 P06/P10、C216–C218 登记，Phase 2B 补记 U10/U13、T02/T03/T08/T09，原过渡见 T01/T05/T06/T07。实现任务进入 E04/E05/E06/E09/E15/E17，最终候选在 E13 回填行为证据。[Frost 体验规范](../../knowledge/specifications/peer-product-experience-standard.md) · [人机交互契约](../../knowledge/specifications/peer-human-agent-interaction-contract.md) · [动效](../../knowledge/specifications/motion-system.md) · [过渡](../../knowledge/specifications/transition-system.md) · [交互覆盖矩阵](./peer-interaction-standardization-matrix.md#adr-141-任务书与工作现场2026-11-30规范已接受) · [动效与过渡覆盖表](./peer-ui-motion-transition-matrix.md#adr-141-任务书导航与回执连续性2026-11-30规范已接受) · [改造计划](./peer-product-renovation-plan.md#adr-141-任务书与工作现场2026-12-01phase-2-已合入) · [体验交付规程](../../playbook/product-experience-development.md)
