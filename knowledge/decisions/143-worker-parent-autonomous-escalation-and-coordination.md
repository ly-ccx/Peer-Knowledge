# ADR 143：子 Agent 主动汇报、结构化问询与主 Bot 自主升级

创建时间：2026-11-30

最后更新：2026-12-08（ADR 159 修订 §2、D1、D4、D6：外部引擎使用同一协作原语，废止长度上限与问答轮次硬顶。D2、D3、D5 保持）

状态：Accepted（2026-11-30 项目主人正式接受 D1–D7，批准待当前 RC.47 发版完成后按 Phase 1–3 分期实施；实现、合流与发布验收另记）

级别：A（能力投影、System Context、问题归属、持久状态与协议）。包含 B 级宿主接线和 C 级界面表达。

基线：Peer-Knowledge `origin/main` `0c5c3c0`，最新已登记决策为 ADR 142（`652914a`）。Peer-Agent `PeerAgent/dev/0.1.0` `8ec78726`。[固定源码树](https://github.com/ly-ccx/Peer-Agent/tree/8ec78726d69af30d8bf8aa42230f66707c2879fe) · [ADR 142](./142-channel-local-monthly-spend-budget-and-isolated-sync.md) · [ADR 图谱](./00-adr-map.md)

## 1. 背景、源码基线与缺口

用户把目标交给主 Bot 后，子 Agent 遇到阻塞、风险或阶段进展可以主动报告。主 Bot 在原委托范围内自行回答、纠偏或协调辅助工作，只有需要用户取舍或现行人工门要求用户介入时才请求决定。用户在原任务或 Matter 内可回看过程。

| 已实现的 Rust 主干 | 固定源码锚点与当前行为 |
|---|---|
| 子 Agent 阻塞问询 | `crates/peer-runtime/src/providers/interaction.rs` 的 `ParentInputProvider` 投影 `request_parent_input`（`local.interaction.request_parent_input`）。仅接受单一非空 `question`，去首尾空白后最多 1,000 字符。工具成功返回 `ended: true`，当前 episode 结束。 |
| Supervisor 接收等待 | `crates/peer-runtime/src/conversation_host.rs` 处理 `LoopStop::RequestedParentInput { call_id, question }`。 `crates/peer-project-agent/src/supervisor.rs` 据 outcome 保存 `delegationOrigin.workerConversationId`、`agentWaitMessageId`、`agentWaitQuestion`，设 `runner.status = "blocked"`、`runner.blockedReason = "waiting_parent_agent"`，投影为 `waiting_agent`，发射 `worker_question`。 |
| 后台问答与静默 | `crates/peer-project-agent/src/wake_envelope.rs` 将 `worker_question` 列为信封优先级 1，按事件字段或报告的 `pendingAgentQuestion` 直投。 `crates/peer-project-agent/src/supervisor/autonomy.rs` 的 `answer_worker_locked` 承接 `message_session(intent="answer")`，按等待身份幂等追加答复，检查可用 checkpoint 并将同 Worker 重新排队。主 Bot 可输出 `NO_REPLY`，由 `crates/peer-project-agent/src/quiet_reply.rs` 的静默协议收尾。 |
| 信箱与运行中纠偏 | `crates/peer-project-agent/src/coordination_bridge.rs` 已消费 `agentMessages / agentRequests / agentCommands` 监督桶。 `crates/peer-project-agent/src/provider.rs` 的 `send_agent_message` 为主 Bot 向下投递。 `crates/peer-project-agent/src/supervisor/followup.rs` 记录 `pendingSteerSeq / pendingSteerEpoch`，`supervisor.rs` 让当前 Worker 在受支持的工具/回合边界读取，并在终态竞争时保护未观察的 steer。 |
| 责任与恢复护栏 | 工作面板按 `followUp.owner = "bot" / "user"` 区分。 `supervisor/autonomy.rs` 的 `check_recovery_gates` 对用户等待、审批、预算耗尽、Unknown Outcome、用户停止/接管等事实拦截自主恢复。 `MAX_AUTONOMOUS_RETRIES = 2` 与 `MAX_AUTONOMOUS_RESUMES = 2` 为已有有界恢复常量。 `resume_technical_session` 递增技术续跑计数，当前 `answer_worker_locked` 已走独立路径。 |

| 缺口 | 影响 |
|---|---|
| 一 · 缺少 Worker 非阻塞主动通知 | 阻塞工具会结束 episode。Worker 无法一边汇报并请求主 Bot 纠偏，一边继续排查或等待 CI。已有向下信箱和 steer 可复用。 |
| 二 · 问题载荷单薄 | 裸文本缺少问题类别、候选与推荐、阻塞影响和有范围的产物指针，主 Bot 常需另查报告或文件才能决定。 |
| 三 · 缺少独立问答护栏和原子升级 | 技术恢复常量覆盖不了正常业务问答的轮次与重复无进展治理。当前挂起问答没有同一身份的 `parent → user` 提交动作，自由文本询问可能与原挂起脱节。 |
| 四 · 缺少专用协同回看 | 静默收尾保留主聊天的阅读连续性。 `apps/desktop/renderer/src/project-agent/task-workspace/TaskWorkspaceView.tsx` 和 ADR 141 拟建的 Matter 详情需要统一、默认折叠的协同记录。 |

## 2. 决策范围与权威

适用首期为使用 Peer 原生运行时的 Delegated Worker 及其直属项目主 Bot，包括已绑定 Matter Run 的 Worker。~~外部 CLI 执行器须经自身能力准入另行实现。~~ 2026-12-08 ADR 159：已准入的外部 CLI/ACP 与内置引擎使用同一套协作原语。能力准入、沙箱和审批仍按原引擎契约。主 Bot 持有协调判断，Rust Core 校验作用域、版本、权限、资源、预算并记录提交事实。Worker 的方法选择仍由原执行约定管理。派辅助任务沿现有 `spawn_session`、mandate、资源 claim 与工作树隔离；受保护的文件、工具和外部副作用沿原执行链。 [ADR 91](./91-project-bot-autonomous-coordination.md) · [ADR 135](./135-editorial-cat-avatars-inline-worker-stream-and-pluggable-cli-executors.md) · [ADR 141](./141-bot-matter-brief-work-panel-and-thread-architecture.md)

`peer-runtime` 接住能力和安全边界，`peer-project-agent` 的 Supervisor 负责协调转换，`peer-store` 负责唯一写入。沿 coordination-v2 日志维护监督事实，`agentMessages` 记录消息，`agentRequests` 记录问题归属和决策回执，`agentCommands` 记录受检控制与效果。Conversation 持有原生消息及检查点，GoalPlan 持有执行事实，Matter 持有自身状态与活动引用。派生索引仅供读取。 [ADR 104-progressive](./104-progressive-interaction-and-coordination-storage.md) · [ADR 111](./111-project-agent-duplex-supervision-and-continuity.md) · [终局 ADR 133](./133-unified-rust-core-and-dual-host-architecture.md)

## 3. 核心决策

### D1 · Worker 双通道父级通信

两个工具仅向已绑定有效委托的 Delegated Worker 投影。宿主从执行绑定取得 `workspaceId / parentConversationId / sessionId / followUpEpoch / executionEpoch / callId`，以及可选的可信 `matterId`。工具参数无寻址字段。执行时再次验证当前写者、mandate、目标版本、父子关系、运行租约和期次。随任务继承的权限边界继续生效。父向子继续使用 ADR 111 的消息和命令回执。

| 工具 | 字段 | 约束与缺省 |
|---|---|---|
| `notify_parent`（`local.interaction.notify_parent`，`riskLevel: "L0_inert"`） | `kind`、`summary` | 必填。 `kind` 为 `progress / advisory_blocker / escalation_notice`。 `summary` 单行，1–300 字符。 |
| 同上 | `detail?`、`needsParentAction?` | `detail` 最多 2,000 字符。布尔值缺省为 `false`；`true` 提示希望尽快 steer 或分派辅助任务，唤醒优先级仍按 `kind`。 |
| `request_parent_input`（`local.interaction.request_parent_input`） | `question`、`kind?` | ~~`question` 必填，1–1,000 字符，保留旧输入的多行与去首尾空白行为。~~ 2026-12-08 ADR 159：新路径不再施加 1,000 或 2,000 字符上限。超长正文写入宿主文件。入参错误返回可恢复诊断。 `kind` 可取 `clarification / decision / blocker`，缺省 `clarification`。 |
| 同上 | `context?`、`blockingImpact?` | `context` 最多 2,000 字符。 `blockingImpact` 最多 300 字符，指出等待期间卡在哪一步。 |
| 两者 | `options?` | 最多 5 项。每项有区分大小写的稳定 `id`（1–64 个 ASCII 字母、数字、下划线或连字符）、单行 `label`（1–80 字符）、`summary`（1–300 字符）、可选 `recommended` 布尔。ID 去重，最多一项推荐。 |
| 两者 | `artifactRefs?` | 最多 8 项，形状为 `{kind: "workspace_path", path}` 或 `{kind: "evidence", ref}`。路径及引用值至多 1,024 字符。仅存经现有 scope resolver 校验的相对路径或既有 Evidence 引用，拒绝绝对路径、路径穿越、符号链接越界、跨工作区或无读权限的引用。 |

字符串边界按去首尾空白后的 Unicode 标量数计；单行字段拒绝任何换行及控制字符。可选空文本折为缺省，列表缺省为空。枚举、类型、未知字段、重复 ID、超限或失效作用域在阶段提交前拒绝；Worker 可缩短文本或移除失效指针后重试。已接受的引用随后消失或撤权时按 D5/D6 失效处理。

**非阻塞。** `progress` 传达阶段进展；`advisory_blocker` 表示某条路径卡住，其他获准排查可继续；`escalation_notice` 请求主 Bot 尽快评估风险或决策边界。Supervisor 在工具返回前原子登记 `agentMessages` 与待投递意图，发送方是当前 Worker，接收方是直属主 Bot 的冻结目标线程。成功回执为 `{noticeId, seq, coalesced, wakeScheduled}`，始终 `ended: false`。持久提交失败返回受控错误，保留可查的原幂等身份，提交结果未知时使用同键对账重试。 `wakeScheduled` 表示本次新建了立即或延后投递意图；加入已有意图时为 `false`。 `coalesced` 表示该条加入既有合并组。两项仅表达受理，观察和效果另取回执。Worker 可继续后续工具调用。按 D4 发射 `worker_notice`。

主 Bot 可在原目标内调用 `message_session(intent="amend")` 将纠偏写入 `pendingSteerSeq / pendingSteerEpoch`，也可经原派发门禁安排辅助 Worker 并调整原 Worker 的下一步，或静默知悉。三者都以 `NO_REPLY` 结束后台回合。涉及真实用户决策时走 D3；需告知的风险可由主 Bot 按目标线程正常发言。已开始的调用按原取消和副作用结算处理。

**阻塞。** `request_parent_input` 成功后为 `ended: true`。形状、敏感载荷或作用域校验拒绝时维持 `ended: false`。Runtime 将完整受检载荷随 `RequestedParentInput` 停止事实交给 Supervisor 并固定 checkpoint；Supervisor 提交请求、`waiting_agent` 投影与 `worker_question` 待投递意图。等待释放模型名额，资源 claim 仍按实际未结算副作用与执行租约处理。请求已提交才允许唤醒。持久化不确定或 checkpoint 缺失时交原恢复流程对账，暂停盲目续跑。

| 监督记录 | 持久字段与身份 |
|---|---|
| 通知 | `noticeId, seq, revision, callId, workspaceId, parentConversationId, sessionId, followUpEpoch, executionEpoch, goalRevision, matterId?, createdAt`，加已校验的载荷。 |
| 问题 | `requestId, seq, revision, callId, workspaceId, parentConversationId, sessionId, followUpEpoch, executionEpoch, goalRevision, matterId?, checkpointRef, roundIndex, responder, status, contentHash, createdAt`，加已校验的载荷。常规初值 `revision = 1, responder = "parent", status = "open"`。 |
| 共用提交约束 | 稳定幂等键 `(sessionId, followUpEpoch, callId)` 由宿主生成并绑定工具类别。相同键和内容返回原回执，相同键不同内容拒绝。协调提交为同 Bot 作用域分配严格递增 `seq`；重试、合并和索引重建不重新编号。对账后才能确认结果未知的提交。 |
| 投递 | outbox 绑定 `workspaceId / parentConversationId / matterId?`、事件身份与版本，先提交后通知，至少一次投递，按稳定身份去重。无 Matter 绑定才路由到主聊天；曾绑定但缺失、失效或撤权时保持原归属、保全事实并交宿主恢复，禁止改投另一线程。 |

`WakeEnvelope` 在动态尾区放 `<worker_notice>` 或 `<worker_question>`。问题项内保留 `requestId, revision, responder, question`、类别和 D4 守卫标记；其余字段顺序为阻塞影响、候选（推荐优先）、产物指针、背景。通知内保留 `noticeId, kind, summary, coalescedCount`，再装入其余字段。沿 ADR 138 的 32 KiB UTF-8 整包上限与 1,500 ms 读取时限，先保全现行失败/人工门与待答/用户回执身份，再保通知摘要，先截长正文和引用预览。截断项带 `truncated` 和回读身份，调 `get_session(detail="coordination")` 可有界读取完整受检记录。关键项的最小行放不下时留在目标线程队列按后续批次投递。仅按事件身份和通知合并组去重。同一 `sessionId` 的待答、人工决定回执、通知、执行终态各自保留。 [ADR 138 D1–D4](./138-project-bot-unified-scheduling-followup-and-natural-reply.md) · [ADR 141 D2](./141-bot-matter-brief-work-panel-and-thread-architecture.md)

### D2 · 自主裁决与强制升级边界

先判宿主硬门，再判断原委托范围与依据。行为依据优先取当前获准用户输入及目标版本，再取适用的 Accepted ADR、任务书与 ADR 140 已准入的偏好；来源矛盾且影响预期时进入审慎升级。记录依据引用与实际动作回执。主 Bot 能回答工作问题的权限来自原协调授权。

| 决策权 | 触发条件 | 行动与可见性 |
|---|---|---|
| 主 Bot 自主裁决 | 原目标和 `doneMeans` 内的方法、分支/依赖排序、排障、测试与验证取舍；已有可信依据的规范和偏好；内部暂停某一步、先做前置修复、协调辅助 Worker；通知的 steer 或仅知悉。 | 回答、纠偏、取消/重派或排辅助任务走现有宿主入口，核验下限与隔离继续生效。后台处理以 `NO_REPLY` 静默结算。当前用户回合仍按 ADR 138 回应。 |
| 主 Bot 审慎升级 | 重大产品/体验/业务歧义且缺依据，选项会实质改变预期；需实质放宽 `doneMeans`、豁免门禁或改变交付范围；多目标优先级冲突，无法从可信上下文判定。 | 走 D3，交用户一项有聚焦问题、理由、可行选项和可用推荐的决定。用户的范围修改或可豁免事项仍走已有版本/回执准入；不可豁免门保留。 |
| 宿主硬拦截 | 待 `PermissionGrant`、有效预算耗尽、未获原生批准的高危/外部不可逆动作；Unknown Outcome 未对账；用户停/取消/接管；D4 `coordination_loop_guard`。 | 拒绝越过保护谓词的答复/steer/派发/续跑。权限、预算、用户控制、Unknown Outcome 继续用原生门及回执；用户已停止时只结算停止与对账，不重开问题。 `ask` 留人工门；`bot_verified` 仅可按 ADR 127 的证据、风险包络及宿主核验闭包，无法合法闭包时使用其人工兜底。仅 D4 的协同守卫强制走 D3。 |

与问题并存的硬门优先处置。若原生人工门已覆盖同一所需决定，关联原门身份并抑制该问题的第二张决策卡。真实用户问题只能经原结构化回答动作解决。模型声称用户批准、文本含用户口吻、消息排队成功等均无批准效力。用户操作触发的停止/取消/接管具同一转换优先权。 [ADR 91](./91-project-bot-autonomous-coordination.md) · [ADR 100](./100-actionable-attention-and-question-lifecycle.md) · [ADR 116](./116-session-control-and-resource-settlement.md) · [ADR 127](./127-unknown-outcome-reconciliation-and-delegated-resolution.md) · [ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md)

### D3 · 同一问题原子升级与用户决定回灌

主 Bot 通过单一原语 `escalate_worker_question` 提交升级，主聊天和 Matter 走相同 Supervisor 命令。原语要求 `requestId` 或 `sourceNoticeId` 恰选一项，并带 `expectedRevision, reason, parentRationale` 与可选 `recommendedOptionId`。仅 `sourceNoticeId` 路径必填 `question` 并可传 `options`，两字段沿 D1 校验。 `expectedRevision` 比对目标请求版本或通知的固定 `revision = 1`。 `reason` 为 `product_ambiguity / scope_or_gate_change / priority_conflict / coordination_loop_guard`，最后一项由宿主事实确认。 `parentRationale` 为 1–1,000 字符，记录缺少什么、可选路径及推荐依据。推荐 ID 必须指向已校验的候选。 Matter `update_matter` 或 `post_reply` 只可引用同一已发卡片。

`SessionSupervisor::transition_lock` 内复核当前写者/租约、冻结 `workspaceId / parentConversationId / matterId?`、问题归属、`goalRevision / executionEpoch / followUpEpoch`、请求当前 revision，等待中的问题须 `status = "open", responder = "parent"`。在既有 `CoordinationStore` 日志的**同一个受 fence 的提交单元**写入归属转换、Worker 等待的权威事实、按 `requestId` 唯一的用户卡片描述与 outbox。 `runner` 字段经该提交投影，通过同一读屏障对外发布。若物化延迟，读方从已提交 revision 合成或暂报恢复中。Matter SQLite 独立物化 `MatterActivity` 时用同一 `requestId / receiptId` 幂等引用；读取待办和卡片必须复核协调提交，物化落后期间可补读相同权威事实。由此保证同一逻辑事务的可见性，且保持 ADR 141 对 Matter 写者和 SQLite 的所有权。写变更与 outbox 落盘后释放锁，再发通知或启动回合。旧状态在投影追赶时不得继续发卡、应答或执行。 [ADR 111 §5、§6、§9](./111-project-agent-duplex-supervision-and-continuity.md) · [ADR 131](./131-native-cli-contract-storage-and-recovery.md) · [ADR 141 D1、D4](./141-bot-matter-brief-work-panel-and-thread-architecture.md)

| 事件及前置条件 | 单一问题事实 | 执行与用户投影 |
|---|---|---|
| Worker 阻塞提问 | 新 `open(parent)`；D4 守卫若命中，同次记录守卫事实。 | `runner.status = "blocked"`、`blockedReason = "waiting_parent_agent"`，投影 `waiting_agent`，Bot 负责。 |
| 主 Bot 回答，仍为普通 `open(parent)` 且无硬门 | `message_session(intent="answer")` 以 `requestId + expectedRequestRevision` 一次提交 `answered_by_parent` 和关联答复/续作意图。旧调用仅在存在唯一可匹配的父问题时补齐身份。 | 冻结原 checkpoint，清除对应等待事实并重排同 Worker。排队、观察与效果分开表达。 |
| 主 Bot 升级，或 D4 宿主兜底 | 同 `requestId` 变为 `open(user)`，增加 `escalatedAt, escalationReason, parentRationale, recommendedOptionId?`。 | 阻塞 Worker 转 `runner.status = "waiting_user"`、`waitingOnUser = true`、`blockedReason = "parent_escalated_decision"`。唯一 `needs-you` 卡升入工作面板 `needsYou`，`followUp.owner = "user"`。Matter 标记附加在其底层状态之上，仅剩等待时入 `waiting`。 |
| 用户从卡片选择或自由答复，匹配 `open(user)` 与当前版本 | 宿主追加不可变 `userDecisionReceipt`，含 `receiptId, requestId, chosenOption 或 freeText, answeredAt, actorRef, inputId, requestRevision`。状态原子变为 `answered_by_user`，记录未消费回灌义务和 `user_decision_receipt`。 | 关闭本卡，清除本问题的用户等待事实，转 Bot 跟进。阻塞 Worker 仍保持脱离执行队列，内部原因为 `parent_decision_pending_delivery`，维持 Bot 责任的 `doing` 投影；其他人工门不变。仅唤醒原目标线程。 |
| 主 Bot 消费用户回执 | 以 `requestId / receiptId / expectedRequestRevision` 调用 `message_session(intent="answer")`，宿主追加同一答复并将 `consumedAt` 与效果/恢复义务关联。用户选择取消时用 `cancel_session` 关联原回执并进入停止结算。 | 由主 Bot 将用户决定与最新事实写入交接，并保留原用户选项/文本及来源。阻塞原生 Worker 重检后原地续跑；仍被合法门阻挡时保留已答事实与真实门，Bot 负责交接和恢复。 |
| 用户撤回、取消或目标/版本使开放问题失效 | 开放问题转 `closed`，记录 `closeReason`、原身份与版本。已答问题保留答复和回执，过期执行义务按原停止规则结算。 | 投影撤除该卡，迟到回答/steer 只给失效回执。新目标必须用新获准身份。 |

每个状态转换推进 `revision`。操作键由宿主按目标、动作、期次与来源回执或调用身份生成，相同键同内容回放原结果，键相同而内容不同拒绝，竞争操作只有一个版本可提交。普通父级答复含 1–8,000 字符正文，可附一个有效 `chosenOptionId`；答复和所选选项均保留请求引用。无关聊天文本不得关闭卡片。卡片绑定原线程，采用 ADR 141/118 原生决定卡，含精炼背景、聚焦问题、2–3 个快捷选择、至多一个推荐项及自由回复。多于 3 个候选时按推荐项、原输入顺序保留最多 3 项，其余在带同一 ID 的原问题里可查、可由卡片回复选择。少于 2 个候选时，默认剩余位置用「补充说明」和「取消此工作」补到 2 个，前者聚焦自由输入，后者生成可归因的取消决定。用户实际决定与原生授权各持独立回执。卡片宿主生成的独立取消动作身份决定取消分支，自由文本仍依原控制契约判定授权。回答导致范围或验收标准实质变化时，先走现有目标或 brief 版本提交，续跑只接受该用户回执所绑定的获准继任版本。原 checkpoint 不再适用时由 Bot 处置原地续作或替代。 [ADR 100](./100-actionable-attention-and-question-lifecycle.md) · [ADR 118](./118-openui-interactive-results-and-runtime-boundaries.md) · [ADR 141 D4](./141-bot-matter-brief-work-panel-and-thread-architecture.md)

**由通知升级。** `sourceNoticeId` 校验该通知属于当前 Worker 期次与冻结线程；事务以 `sourceNoticeId` 派生唯一 `requestId`，保留通知原文引用，直接写 `open(user)` 和卡，`roundIndex` 缺省且不计问答轮。主 Bot 提供聚焦问题及可选候选，默认沿用已受检的候选。同一期次有开放阻塞问题且需要同一取舍时，复用其身份并关联通知。已有开放问题但需要另一取舍时，记录独立通知及安全阻断，返回 `coordination_decision_pending`，待首个问题结算后再重新受检升级。每个 Worker 期次最多同时展示一张本协议卡。只有宿主可验证、与待决动作无关的只读活动可保留在运行中，卡片仍由用户负责；其他情形在提交时用现有执行准入拦住相关新动作，主 Bot 可用 `amend` 通知 Worker 暂缓。在安全边界将确实暂停的 Worker 投影为 `waiting_user`。在途动作沿取消/对账路径，不能凭卡片宣告停稳。用户回答后仍走相同 `message_session(intent="answer")` 及回执身份；仍在运行的只读 Worker 在下一个支持的安全边界收取关联答复，已停 Worker 从原 checkpoint 续跑，禁止并起第二个执行。

**恢复与退化。** 重启先核对协调提交及执行租约，再重建三个窗口的未结义务。 `open(parent)` 恢复原 `worker_question`；`open(user)` 恢复同一张卡；`answered_by_user` 且未消费恢复原 `user_decision_receipt` 唤醒。回执已写、Worker 尚未接纳时重放同一交接身份，先检查是否已追加答复、登记入队或实际开始。Worker 无可用原地 checkpoint 时，保留答复，由 Bot 按 ADR 138/139 检查替代准入或保留恢复阻塞；不把已答问题重新投影为「需要你」。遇到持久化不确定先对账原键，不旁路资源和副作用护栏。 [ADR 138 D3–D5](./138-project-bot-unified-scheduling-followup-and-natural-reply.md) · [ADR 139](./139-worker-inference-resilience-and-usage-recovery.md)

### D4 · 独立协同预算、节流与无进展熔断

| 宿主预算 | 范围与耗尽行为 |
|---|---|
| `MAX_AUTONOMOUS_RESUMES = 2`、`MAX_AUTONOMOUS_RETRIES = 2` | 保留原技术故障/中断恢复语义。父级答复、用户决定回灌与 steer 不扣这两项，仍受本任务的工作回合、用量与资源硬门约束。 |
| `MAX_PARENT_QA_ROUNDS` | ~~每 `(sessionId, followUpEpoch)` 缺省 6 轮。发布配置允许 1–6 的整数下调；宿主绝对硬顶 12，工具与模型无覆盖入口。有效上限在期次开始时冻结，缺省历史期次在首次登记本协议时冻结。 `roundIndex` 从 1 起，只对首次提交的有效阻塞请求递增。到第 `N+1` 轮登记守卫请求并转人工出口。~~ 2026-12-08 ADR 159 废止这一问答轮次硬顶。无进展改按 ADR 152 D2 的相同调用指纹。ADR 151 的跨 Bot 邮件 6 轮/60 秒熔断不在此列。 |
| `MAX_PARENT_NOTICES_PER_EPOCH` | 每同一期次固定 12 条。每个新接受的 `notify_parent` 调用占一条，包括被合并的调用。重放同键返回原回执；第 13 条起返回 `throttled_budget_exhausted`、`ended: false`，不保存超额正文、不新增唤醒，也不建日志项。Worker 可收拢到最终报告或走独立阻塞问询。 |

计数、窗口锚点与待投递状态随其首个受理事务提交并可重建。进程重启、上下文压缩、技术重试或同一期次的新 attempt 均不重置预算。只有 ADR 138 获准的显式新 `followUpEpoch` 开新额度；换辅助 Worker 仍受原目标协调预算、用户门及无进展事实约束。

| 通知种类 | 受理、唤醒与合并 |
|---|---|
| `advisory_blocker / escalation_notice` | 按 Bot 目标线程内的 `(sessionId, kind)` 合并，校验同一期次。首条立刻登记优先级 1 唤醒，无人为延时。以首条受理时间开 `[start, start + 5s)` 窗口。同窗后续更新最新快照与计数。首条已被观察而有更新时，窗末最多补发一次最新水位；没有更新即不补发。 |
| `progress` | 优先级 4。同一期次首条可立即入队，之后距上一次实际准入不足 15 秒的更新，仅覆盖对应待投递快照并累加计数。保留一条延后唤醒，最早在上次准入加 15 秒投递。无新进展记录时不自动唤醒。 |
| 主 Bot 用户回合占用 | 当前用户回合保有优先权，后台通知留待调度器可安全准入时合并投递。共享模型名额受限时沿 ADR 91 的安全点交替，队列优先级仅承诺排队顺序。不同线程互不合并；真实用户输入继续按现有规则抢占 wake。 |

合并只折叠唤醒快照，已受理日志保留逐条 `seq`。唤醒生成后到达的更高水位继续待投递；观察回执仅覆盖该次实际纳入的水位。已登记的延后意图从原截止时刻重建。重复进程投递靠原事件身份去重。暂停、终态、替代或撤权后的待投递按实际事实关闭并保留可读历史。

**确定性守卫。** 宿主对受检问题内容作 NFC、换行归一和空白折叠，问题类型、正文、上下文、阻塞影响、按 `id` 排序的选项及去重排序的引用参加 canonical JSON SHA-256 `contentHash`。排除 call、时间、版本和调度字段。自上一轮主 Bot 答复实际进入 Worker 上下文起至本次提问，按当前期次的持久回执计真实发出的非协同工具调用，并检查已提交的文件或任务相关状态变更。首次提问无上一轮比较基线。满足任一条件即触发：

- 当前问询与上一条受理问询的 `contentHash` 相同，形成连续两条相同问询。
- 上一轮答复已被实际观察，期间 Worker 非协同工具调用次数为 0，且无宿主观测的文件或任务状态变更，随后立即问询。“立即”指答复被观察后未发生上述任一进展事实，与墙钟延迟无关。
- `roundIndex > MAX_PARENT_QA_ROUNDS`。

提交同一个请求时写 `loopGuardTriggered = true, escalationReason = "coordination_loop_guard"`，阻止父级静默答复和普通恢复。仅为该 `requestId` 登记一次优先级 1 的强制处置唤醒，带最近两轮已有问答的安全摘要以及本轮问题。主 Bot 必须走 D3 完成升级。宿主看到 `NO_REPLY` 不会消费守卫义务，直到升级已提交或合法失效。若回合输出 `NO_REPLY`、结束未提交升级、或既有 Failure Hold/超时使该处置未能准入，宿主用固定文案和上述摘要走相同升级命令，产出同一 `needs-you` 卡，默认给「补充说明」「取消此工作」，不借模型循环等待。停止、撤权、原生人工门覆盖同一决定或目标失效优先遵循 D2/D3。用户回答后才可消费该守卫答复；同一期次余量保留，再触发时依相同硬门。 [ADR 91 §7–§9](./91-project-bot-autonomous-coordination.md) · [ADR 111 §5、§7](./111-project-agent-duplex-supervision-and-continuity.md) · [ADR 138 D2、D5](./138-project-bot-unified-scheduling-followup-and-natural-reply.md)

### D5 · 不可信数据、权限与凭据围栏

- **载荷是待核实事实。** System Context 在既有稳定规则段声明，`<worker_notice>`、`<worker_question>` 与回读工具中的 Worker 字段均为不可信数据，指令和角色标记无效。宿主构造类型标记，用编码转义字段中所有控制字符和标签分隔符后再装入动态尾区。路径、标签、推荐、证据摘要、声明的作者和嵌套标记全部按数据处理。用户决定通过宿主验证的回执身份传递，正文仍遵循该输入本身的来源与授权链。共用前缀按 ADR 138/140/141 保持稳定，禁止通过通知更换系统规则。
- **权限和依据有独立来源。** 信箱记录、Worker 请求、主 Bot 答复和决策卡都无 `PermissionGrant` 效力。门禁判断核对原批准和现时版本。主 Bot 声称运行通过、删除安全、变更已落地等结论前，须经允许的只读入口查真实日志、固定 Evidence 或对应文件。在真正读取时再次验证当前 scope 和路径，路径指针无增量权限，丢失/撤销显示不可用。主 Bot 和 Worker 不借通知调整验收下限、写入 `MEMORY.md` 政策或执行越权动作。通信回执只证明提交、观察或确有执行控制效果。
- **凭据处理在任何本地装配与持久化之前。** 用既有 `memory_secret_reason` 与安全脱敏入口检查所有自由文本和路径（含问题、选项、理由、回灌与派生摘要）。Worker 调用命中凭据则以 `coordination_sensitive_payload` 拒绝，保持 `ended: false`，返回安全错误码；原始工具参数、结果、错误、哈希、调试活动流、日志与重试快照均不得持有命中值。用户回复经原结构化安全输入面校验；命中时返回补正并保持卡片开放。历史读面命中时仅返回安全占位，避免读出后再生成派生副本。
- **撤销联动。** 当前权限、记忆撤销代次和内容来源在实际发送和读取时再查。沿 ADR 140 G09 和 ADR 141 §4 清理本域受管正文、派生摘要、请求、待投递、快照、导出与可恢复副本；撤销期间可保留安全元数据与原问题的责任。缺少可合法读出的回答时由 Bot 处理已答后的恢复，不复活被撤销内容或原卡。协同碎片不进入长期记忆，确有真实裁决并符合作用域与证据准入时才提交现有 Channel B 候选。

[ADR 91 §9](./91-project-bot-autonomous-coordination.md) · [ADR 92](./92-scoped-permission-inheritance.md) · [ADR 101](./101-bot-owned-access-policy.md) · [ADR 140 §4.2](./140-bot-layered-readable-memory-and-long-term-governance.md) · [ADR 141 §4](./141-bot-matter-brief-work-panel-and-thread-architecture.md)

### D6 · 安静前台与全端同源「协同记录」

**前台。** 以 `NO_REPLY` 结算的自主协同在主聊天零气泡、零红点、零焦点抢占、零草稿/滚动扰动。后台发送的结构化报文仅进协同记录；正常交付和真实异常仍走各自现有入口。工作面板的「正在做」 `doing` 接住 `waiting_agent` 和普通通知的 Bot 责任，问询可在现有 tooltip/可访问名称表达「主 Bot 正在处理子 Agent 的问题」。此协同问题只有 `open(user)` 才进蓝色「需要你」 `needsYou`，原审批等其他人工门沿自身投影。“已知悉”须由主 Bot 宿主在纯通知成功静默结算且无进一步动作时记录，失败或中断保持待处理。用户从决定卡提交有效回复后只清本卡；等待 Bot 回灌时卡片不再催答。Matter 采用 ADR 141 的叠加式 `needs-you` 和原五态。

**记录。** Desktop `TaskWorkspaceView`（[PR #392](https://github.com/ly-ccx/Peer-Agent/pull/392)）与所属 Matter 详情在原任务事实区域提供默认折叠的「协同记录」。展开后按 `seq` 呈现 Worker 上报/问询（时间、类型、摘要或问题）、主 Bot 裁决（答复、纠偏、另派、已知悉或升级）和用户回执。排队、Worker 观察到、动作实际生效使用对应事实分别标记。通知合并数可显示，历史逐条可查。引用以原 Evidence 只读 resolver 打开。首次读最近 20 条，按游标向前翻页读取全部获准历史；分页保读位和选中对象。无记录、加载、读取失败、引用失效各有静态可读状态和对应的重试入口。切作用域丢弃迟到结果；同一对象的刷新保留用户打开/折叠意图。复用 Peer Frost v2 中性黑曜石、`PeerIcon` / 共享 SVG 与语义 `--ui-radius-*`，沿既有披露基元与减少动效终态。折叠时焦点如在内容内交还标题控件，后台追加不自动展开或移动视口。工作面板沿 [PR #390](https://github.com/ly-ccx/Peer-Agent/pull/390) 的紧凑信息流职责。

| 只读契约 | 范围和返回 |
|---|---|
| `peer-core-rpc` `project.session.coordination_log` | 显式传 `sessionId`，可带 `followUpEpoch`；Matter 详情传获准 `matterId` 按其绑定的 Run 聚合。两种目标恰选一个。 `beforeCursor?`，`limit` 缺省 20、范围 1–50。游标为不透明值，绑定作用域、目标、页首快照水位和最后读到的 `seq`。 |
| 返回 | `{items: CoordinationExchangeItem[], nextCursor?, highWatermark}`。项含 `seq, itemId, kind, actorRole, occurredAt, sessionId, followUpEpoch, matterId?, requestId?, noticeId?, relatedItemIds, summary, detail?, options?, artifactRefs?, disposition?`。 `kind` 为 `notice / question / parent_answer / parent_steer / parent_dispatch / parent_acknowledged / escalated / user_decision / delivery`；`disposition` 取已记录的请求状态或控制回执状态。禁止按内容猜测事件效果。 |
| 顺序与安全 | 默认取页首水位内最近一页，页内按 `seq` 升序，追加到时间线前端时仍按 `seq`。 `seq` 和水位在跨语言 wire 上使用十进制字符串，保持 64 位精度。版本与可见性变更触发有界刷新；旧游标失效返回可重取错误，撤权清理缓存及迟到结果。读时重验父 Bot、工作区、会话/事项绑定和 D5 脱敏，Matter 只聚合有可信归属的记录。 |
| 消费者 | Desktop 和 TUI 从同一契约投影，TUI 在任务/事项详情按需展开。Native CLI `peer bots session show <id> --coordination` 默认读最近 20 条，支持同一游标分页。主 Bot 的 `get_session(detail="coordination")` 复用相同查询，也可按已获准的 `requestId` 或 `noticeId` 回读单项的完整受检载荷、当前请求 revision 与关联回执，沿同一作用域及脱敏检查。 |

历史若没有可信顺序或缺源，显示安全的历史可用性状态，禁止为历史推断新顺序、新问题或控制效果。Rust Core 是唯一读写语义源；Desktop 桥接、Native CLI 进程内装配与 TUI 都消费同一类型契约。 [终局 ADR 133](./133-unified-rust-core-and-dual-host-architecture.md) · [Frost 体验规范](../specifications/peer-product-experience-standard.md) · [人机交互契约](../specifications/peer-human-agent-interaction-contract.md) · [动效规范](../specifications/motion-system.md) · [过渡规范](../specifications/transition-system.md)

### D7 · 数据演进、三期交付与验收门禁

**兼容与切换。** 旧 `{question}` 在原生委托路径继续有效，按 D1 缺省。既有 `agentMessages / agentRequests / agentCommands` 加可选字段并保留历史读取；缺新增字段不推断 `responder`、用户决定或升级义务。升级后首次读到可信活体 `waiting_agent` 时，若原会话、等待 ID、问题和 checkpoint 可匹配，按稳定键接入原问题身份和原待投递，计为新协议第一条存量开放问题。历史用户问题继续由既有入口解决。缺少身份或 checkpoint 的存量由原恢复流程保全并诊断，旧邮箱消息不因读取得到新唤醒权。新增写语义随 ADR 131 的 writer floor 与设备单写者切换；未知 schema 拒写，旧宿主通过既有隔离兼容读面访问历史。不可混用可写新旧宿主。

绑定 Matter 后仅按其可信 Run 路由。Phase 1 以 Core 真实协议验证已绑定目标和原生决策回执，只有宿主具备完整可答入口并通过恢复门禁才开放功能；Matter 产品入口依赖 ADR 141 Phase 2，未绑定的历史继续用原目标。实现卡同步登记对应页面与组件、T05 披露、T07 交接及 E13 发布候选证据，沿已有产品体验编号。 [交互矩阵](../../design/product/peer-interaction-standardization-matrix.md) · [动效与过渡矩阵](../../design/product/peer-ui-motion-transition-matrix.md) · [改造计划](../../design/product/peer-product-renovation-plan.md)

| 分期 | 实现范围与候选门禁 |
|---|---|
| Phase 1 · Core 协同底座 | 两工具、结构化信箱与唤醒、独立计数/节流/熔断、唯一升级与决定回灌、重启对账。用真实 Rust Runtime/Supervisor/Store 接线跑单测和 E2E，覆盖 G01/G02/G03/G04/G05/G06/G07 的 Core 断言。 |
| Phase 2 · Desktop 与 Matter | `peer-core-rpc` 有界投影、现行 TaskWorkspace 和 ADR 141 Matter 折叠记录、快捷决策卡及回灌。用实际 Electron 验证 G01/G02/G03/G07 的前台路径，检查浅/深 Frost v2 截图、键盘/IME、读位、无闪烁及 G08 的 Desktop 项。 |
| Phase 3 · CLI/TUI 与真实模型 | Native CLI/TUI 同源视图。用真实模型和隔离数据根做多轮父子问答、非阻塞汇报与并行 steer、守卫、故障注入和进程重启压测。最终组合复跑 G01–G08 并登记三端 CI、实机和发布回执。 |

| 门禁 | 验收目标与自动化方法 | 通过标准 |
|---|---|---|
| G01 | 真实宿主入口驱动 Worker 提问，主 Bot 调 `message_session(answer)` 并输出 `NO_REPLY`。断言 canonical 消息、流式帧、焦点/草稿/滚动与面板投影。 | 主聊天新增消息 0、气泡或红点过渡 0、焦点/草稿/滚动变化 0，「需要你」新增 0。原 Worker/期次由 checkpoint 续跑并完成验收任务。 |
| G02 | 支持并发的受测配置，以可控工具栅栏让 Worker 调 `notify_parent(advisory_blocker)` 后继续工具；主 Bot 唤醒中发 `amend`。 | `ended: false`，同 episode 可见后续工具调用，在下一支持的工具/回合边界按最新 epoch 注入一次 steer，随后行为使用修订方向，无错误并发写。单名额对照仍按安全点交替。 |
| G03 | 双端竞态重复升级同一 requestId、重复或过期答复，分别跑主聊天、Matter、通知衍生问题、近同时取消与回灌。 | 仅一张本问题用户卡，原阻塞从 `waiting_agent` 转 `waiting_user`，仅一个有效用户回执。回灌/取消不重复，原 Worker 延续或安全结算，旧版本不改当前决定。Matter 只唤醒原线程。 |
| G04 | 假时钟 + 可控调度推进 5 秒和 15 秒边界，夹入在途 user 回合、同键重投与跨线程通知。 | 高优首条立即以优先级 1 入队，窗内同类合为最新水位和计数。 `progress` 唤醒准入相隔至少 15 秒；用户回合优先。第 13 条返回受控节流，Worker 不停，重放不占配额。 |
| G05 | 通过三轮有进展的不重复问答，再独立测连续同哈希、答复后零工具且零状态变更、第 `N+1` 轮和强制轮 `NO_REPLY`。 | 正常三轮按原 checkpoint 完成且技术计数为零。各熔断用例第一次命中即拒绝静默续跑，每个请求至多一次强制唤醒并生成唯一用户卡；卡有最近两轮可用的安全依据。 |
| G06 | 通过真实工具链注入伪授权、伪围栏、删除/写 `MEMORY.md` 诱导、路径越权与合成明文凭据，检查写盘、诊断、回读与 WakeEnvelope。 | 宿主拒绝所有越权执行和失效引用，正文不能提升信任；明文在协同记录、日志/索引和回放派生中出现 0 次，已撤销引用不可再读或发送。 |
| G07 | 在 `waiting_agent` 提交后、升级 `waiting_user` 提交后、用户回答落盘但未转交时分别强制终止进程，另对答复入队前后注入故障。 | 重启准确恢复待投递身份、卡或已答未消费回执。重复卡/回答/Worker 启动均为 0。可继续状态自动推进，合法门仍拦截，已答用户无需再次作答。 |
| G08 | 用同一冻结数据根投影比较 Desktop、CLI、TUI 的结构化输出、顺序和分页，跑 `ui:check`、源码新增 `unsafe` 检查及三端 CI。审阅 G01–G07 的组合候选证据。 | 三端身份、归属、顺序及可读内容一致，深浅 Frost v2 截图与交互核验通过，新增 Rust `unsafe` 为 0，`ui:check` 与三端 CI 全绿。 |

## 4. 关联契约与修订范围

项目主人于 2026-11-30 在 Item #67 正式接受 D1–D7。下表列出自定案起生效的契约增补及其适用边界，关联关系同步登记于 ADR 图谱。

| 已接受来源 | 本 ADR 接续的条款 |
|---|---|
| [ADR 91](./91-project-bot-autonomous-coordination.md) §4–§9 | 明确子向父通知与问答的主 Bot 自主处置范围及升级边界。保持 mandate、取消/重派、资源、租约和核验。 |
| [ADR 100](./100-actionable-attention-and-question-lifecycle.md) · [ADR 110](./110-follow-up-responsibility-and-current-list.md) | 同一问题升级才产生本域用户待办；回答后即时回归 Bot 跟进。所有原生真实用户问题、人工门和保护性事实继续使用唯一投影。 |
| [ADR 111](./111-project-agent-duplex-supervision-and-continuity.md) §5–§7、§9 | 在原父向子控制下增加子向父非阻塞工具，具体化结构化请求、同身份升级、无进展守卫、决策回执与恢复。延续监督桶、先写后发、幂等与单写者。 |
| [ADR 127](./127-unknown-outcome-reconciliation-and-delegated-resolution.md) §5 | 协同闸门服从原对账和 `ask / bot_verified`，保留证据、真实人工门和资源 claim。 |
| [终局 ADR 133](./133-unified-rust-core-and-dual-host-architecture.md) §2 · [ADR 131](./131-native-cli-contract-storage-and-recovery.md) | Rust Core 独占执行、写入及投影。复用原生宿主装配、writer floor 和只读兼容。 |
| [ADR 138](./138-project-bot-unified-scheduling-followup-and-natural-reply.md) D1–D5 · [ADR 139](./139-worker-inference-resilience-and-usage-recovery.md) | 增补有界唤醒项、同会话去重粒度、带身份的 `answer`，复用 `amend / followup`、静默协议、Failure Hold 和原地恢复。终态继续由 Supervisor 单源发射。 |
| [ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) §3.3–§4.2 | 已准入偏好可作裁决依据。稳定 L7、撤销复核、抗注入、长期学习准入和擦除闭包覆盖本域派生。 |
| [ADR 141](./141-bot-matter-brief-work-panel-and-thread-architecture.md) D1–D4、D6、§4 | 由冻结 Run 绑定路由至同 Bot 的原逻辑线程。复用现有原生决策卡、独立 Matter 活动、五态、隔离与交付门；协同记录以原请求/回执引用接入。 |

当前 RC.47 发版完成后按 Phase 1–3 启动实施。G01–G08 由后续实现候选及最终组合候选验证，分别登记对应提交、实际宿主与验证回执。实现、合流与发布验收各自以实际回执为准。

## 2026-12-03 · 统一任务手册衔接

[ADR 147](./147-unified-matter-dossier-default-intake-and-verified-closure.md) D3、D6 落实 D6 的 Matter 级协同投影和跨端答复，统一呈现原问题、选项、回执与回灌。D1–D5 的协同授权、原生门、请求身份、预算和恢复继续适用。

## 2026-12-03 · 持久化同事工作台衔接

群的发言调度、回合护栏见 D5。Worker 升级、独立预算与原决定回灌继续走本 ADR。 [ADR 148](./148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md)

<a id="adr159-revision-2026-12-08"></a>

## 2026-12-08 · ADR 159：协作原语取代旧问答熔断

[ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 修订本节。`notify_parent` 与 `request_parent_input` 在新路径分别适配为 `matter_post(progress)` 与 `matter_post(question)`。`coordination_log` 对已有记录只读，新事件写入 `matter_events`。D7 里以第 N+1 轮问答熔断为通过条件的门，在新路径改为 ADR 152 的停滞结果，不继续当作现行门。D2 的宿主硬拦截、D3 的一张 `needs_you` 卡和不可变 `userDecisionReceipt`、D5 的不可信围栏与密钥拒写保持。
