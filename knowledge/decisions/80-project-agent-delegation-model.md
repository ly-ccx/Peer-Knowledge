# 80. 项目代理委托模型：一个项目一个代理，任务由代理开出

创建时间：2026-09-24
最后更新：2026-12-07（划掉前置结论 1–2 与决策 2 的只读硬上限和强制委派，现行主 Bot 能力指向 ADR 145 D1–D3）

## 状态

Accepted（2026-09-26，P0-2）。Partially Superseded by [ADR 145](145-main-bot-full-tool-parity-and-autonomous-delegation.md)：仅前置结论 1–2 与决策 2 的只读硬上限、以及「能力不够就强制 `spawn_session`」。其余委托模型仍以本文为准。2026-09-26 页头里的开工状态句只描述当时记录，不表示 2026-12-07 的实施或发布事实。

落地修订见 ADR 85：宿主租约与持久输入队列、待批准持久化与 `stale` 恢复、系统通知只来自送达策略、后台任务不投影 L1 内嵌浏览器。落地版本为 0.1.0（`design/product/v0.1.0-release-plan.md`）。

后续设计修订见 [ADR 91](91-project-bot-autonomous-coordination.md)（2026-10-10，Accepted，实施未开始）：主 Bot 在用户目标内自主补充、修订、并行、取消、重派与接手；确认方向错误时取消旧流程并保留有效工作。该 ADR 部分覆盖下述第 4–6 条及决策 7 的调度/取代政策，具体边界和兼容以 ADR 91 §12 为准。以下保留原评审结论，不将新设计写成已发布实现。

> **2026-12-02 修订。** 前置结论 1–2 与决策 2 中的主 Bot 只读上限、强制派发由 [ADR 145](./145-main-bot-full-tool-parity-and-autonomous-delegation.md) D1–D3 取代。决策 10 的 GoalPlan 前置要求作用于委派。主 Bot 可用共享 Policy、Claim 与 Evidence 在真实 turn 中直接执行。保留任务角色、嵌套、消息锚点与签收依据。

评审关闭了运行时契约 §13 与分层文档 §13 里和本 ADR 有关的点，结论如下。与任务卡冲突时以任务卡为准。

1. ~~**只读范围。** 代理白名单含本机只读文件工具。不开放任意 shell。`web_fetch` 与外网搜索不进白名单；需要上网的事开任务。~~ **已部分取代。** 主 Bot 工具以 [ADR 145](145-main-bot-full-tool-parity-and-autonomous-delegation.md) D1 为准，与当前 Bot 授权等级一致的全量工具，包括已准入的写文件、Shell 与公网工具。只读上限只留给 Explorer 与只读 Worker。结构化 `git_query` 仍见 [ADR 106](106-readonly-git-and-delegation-capability-admission.md)。Full 不覆盖角色闸。
2. ~~**能力不够就开任务。** 只读工具答不了的问题，代理直接 `spawn_session`，不先问「要不要开任务」。~~ **已部分取代。** 短活直做；复杂、隔离或长时工作才委派，见 ADR 145 D3。仍须确认的只有：签收策略判为 `confirm` 的结果、空白机器人建 README、不可逆操作、需要你批准的权限。
3. **不碰 Goal 工具。** 代理不调用 `goal_*` 与 `request_user_input`。查任务用 `list_sessions` / `get_session`，问用户用 `post_reply` 的问题卡。任务回合仍用 `request_user_input`。
4. **编排。** 单线程 actor，用户消息抢占唤醒回合。`spawn_session` 结构化建 GoalPlan，任务里不再跑 intake。
5. **调度。** 模型回合与任务条数是两件事：全局同时最多 4 个 Provider 回合；每个项目同时最多 1 条原地写任务 + 2 条只读任务，worktree 里的写任务不占原地写槽。事件 2 秒合并。非用户唤醒最短间隔 30 秒。熔断按 B4-07：代理回合连续失败 5 次后停 10 分钟。
6. **插话。** 拿不准并入还是取代时，代理规则默认并入；运行时只执行实际调用的工具。被取代的任务进 `paused`，不直接取消。引用插话在执行层强制限定范围。
7. **签收与合回。** 代签发生在代理汇报之后。策略代签不自动合入源头分支；现有交付流程里的确认保留，`autoHandoffOnPolicyAccept` 默认关闭。
8. **TUI。** 当前目录已有机器人时，`peer` 默认打开该机器人；`peer --classic` 保留直接任务。谁来跑见 ADR 85。

## 级别

### RC补修：本地计划批准历史（2026-10-02，Accepted）

实际rc.2核验器缺少已发生的本地计划批准事实。复用既有GoalApproval：本地桌面/TUI先持久化真实approved/local_ui决定，监督者从ApprovalStore回读并校验workspace/session/plan/conversation及批准记录身份，冻结到GoalPlan.approval，再执行准入。批准重放可恢复落盘与启动之间的崩溃窗口；写失败、错误绑定及非人工批准不启动。既有Verifier Source仅在L7事实brief投影闭合批准字段；缺失历史保持unknown，running不升级为人工批准。它不授予能力权限，不是工具Evidence引用或签收事实；所有核验/关闭/合回门保留，旧被压缩记录不补造。范围与验证见 `playbook/v0.1.0/rc-local-plan-approval-facts.md`。

### RC补修：命令结果核验快照（2026-10-02，Accepted）

真实RC1任务的Bash精确检查引用已持久化，但核验器只见旧文件快照，无法核对该引用。沿负责人已授权的RC功能收口补齐既有Evidence事实链：EvidenceIndex.bodyPreview可追加command快照，由实际local.shell.exec成功终态、exit0且allow的Provider结果生成。结构化stdout/stderr/退出码脱敏后限4000字符；拒绝、失败、运行中、超时、中断、助手正文或goal wrapper不能生成成功快照。旧记录不补造。Verifier只从本计划引用读取，显式外国plan不能借相同conversation准入；标准引用优先、总12000字符，保留时间戳与截断事实。正文仅是既有user请求里的不可信事实；不增加能力、权限、系统来源、IPC或存储目录，核验/签收闸门不变。实施清单与验证见 `playbook/v0.1.0/rc-command-evidence.md`。

### RC补修：执行任务角色与准入事实（2026-10-02，Accepted）

真实双写任务在本地批准且进入独立worktree后仍因重放父消息的编排/批准要求而waiting_user。任务是执行者，不是项目代理；父锚点原文与历史继续属于事实类上下文。新增 `work-session` Context Source：仅work_session角色进入L1_AGENT的静态执行角色规则，说明已有GoalPlan、当前执行工作区、投影工具及父编排职责；不把锚点/任务正文提升为系统指令。独立L7_CONTINUITY section仅渲染宿主从当前GoalPlan读取的有限准入phase，不从renderer/快照/父正文推断批准；running说明本地计划准入已经完成，不能表示任意能力授权或结果签收。Explorer/Verifier专项约束保持，权限和隔离仍由原执行链强制。

Desktop与TUI共同接入该Source，事实由各自真实计划读取适配，经典/project_agent/非任务角色没有此section。允许System Context source、注册与导出/类型、相关测试、Desktop projectTurnSystemContext和TUI任务executor的窄装配与测试；不增加IPC/能力/依赖/main.mjs。先契约、再红测试/实现、完整门禁和真实批准后双任务复测，GA仍等待负责人。

A 级。改变用户的对话对象、任务的创建者、能力暴露（新增调度能力与 `project_agent` 模式）、权限冒泡路径、System Context 新增来源、会话存储的父子关系。

## 关联

- `design/product/peer-product-alignment.md`（§3、§6、§8 已随本 ADR 修订）
- `design/product/peer-transformation-charter.md`（新增阶段 F）
- `design/product/project-agent-workbench.md`（产品动线与分期）
- `knowledge/architecture/project-agent-delegation-runtime.md`（运行时契约）
- `knowledge/architecture/project-agent-capability-layers.md`（七层模块拆分、并发模型、异常分类、建设顺序 M1–M9）
- `knowledge/decisions/81-project-agent-memory-system.md`（项目代理的记忆体系）
- `knowledge/decisions/82-project-objectives-and-watches.md`（项目目标与定时 / 事件驱动推进）
- `knowledge/decisions/83-model-routing-by-role.md`（模型分工：档位 + 角色）
- `design/product/muse-personal-agent-research.md`（Muse 调研；决策 9 与 ADR 82 的参考来源）
- `knowledge/decisions/84-bot-list-shell.md`（机器人列表壳：改写本 ADR 的壳层条款）
- `knowledge/decisions/67-task-shell-workbench-radar.md`（本 ADR 部分取代）
- `design/product/task-identity-conversation-carrier.md`（身份层：补父子关系，仍不建 Task 表）
- `design/product/goal-mode-multi-agent-orchestration-plan.md`（任务内 Explorer / Verifier，原样保留）
- `knowledge/decisions/35-mode-scoped-tool-projection.md`（模式在投影层强制）

## 背景

原型 A（ADR 67）把「任务」当成用户的家：用户自己新建任务、在任务里对话、切换任务、到工作台雷达看哪条线要自己处理。实际用下来有三个问题：

1. **用户仍在当项目经理。** 拆成几条任务、哪条先做、哪条卡住了，都要用户自己判断和切换。这和对齐文档「用户负责目标、边界与关键判断，Peer 负责持续推进」相反。
2. **工作台雷达是补丁。** 因为用户分散在多条任务里，才需要一个跨任务页面告诉他「现在谁该动」。入口越多，雷达越重要，界面越像工单台。
3. **多 Agent 能力被埋在单任务里。** Goal Runner 已经能派只读 Explorer、Verifier，但并行推进多件事只能靠用户手动开多个任务。

参照对象是 Grok Bot：一个常驻的总管负责和人交流，按需派专职执行者，只在需要判断时把人拉进来。以及 Grok Build 的子会话模型：`spawn_subagent` 开独立子会话，嵌套深度固定。

## 决策

1. **每个项目（Workspace）有且只有一个项目代理。** 项目代理是一条常驻对话，是用户在该项目里的唯一默认对话对象。不做「总管 + 多个专职代理」的团队结构；专职角色以后做成任务模板，不做成第二个常驻代理。
2. **主 Bot 全量工具与分流。** ~~原决策：项目代理只读 + 调度。它不能写文件、跑 Shell、调用有副作用的 MCP / 浏览器动作。这个限制在 Runtime Projection 层强制（`project_agent` 模式严格白名单），不靠 prompt。~~ 现行规则见 [ADR 145](./145-main-bot-full-tool-parity-and-autonomous-delegation.md) D1–D3：主 Bot 拥有与当前授权等级一致的全量工具；短活在真实回合直做；复杂、隔离或长时工作才 `spawn_session`。只读 Explorer / 只读 Worker 仍保持只读上限。它可以读文件、搜索、查看任务状态、向用户提问、开任务、给任务追加指令、取消任务。投影在 Runtime Projection 层按 ADR 145 执行，不靠 prompt 假装只读。
3. **任务由项目代理开出。** 代理调用 `spawn_session` 开出的子会话就是现有意义上的「任务」：一条 Conversation 载体 + 一份 GoalPlan + 可选任务分支 / worktree，由现有 Goal Runner 推进。验收、关闭闸门、Git 交回全部不变。
4. **用户可以直接进入某条任务介入。** 默认经过项目代理沟通；需要时可以点进任务，在任务里直接发消息。介入走任务自己的对话与 Goal 生命周期，不新开通道。
5. **嵌套深度固定为三层。** 项目代理 → 任务 → 任务内临时子 agent（Explorer / Verifier / 以后的 Implementer）。任务不能再开任务；临时子 agent 不能再开任何东西。项目代理自己开的临时子 agent 只能只读。
6. **仍不建 Project 表或 Task 表。** Workspace 就是项目；项目代理和任务都是 Conversation，用 `role` 和 `parentConversationId` 区分与关联。
7. **交互是锚定回复模式**（用户 2026-09-24 追加）。每条用户消息都被代理接住并有可见处置。要干活的消息，代理锚定这条消息开任务：任务带用户原话、代理写的任务说明、截至该消息的对话上下文快照。任务交回结构化的关键信息，代理重新整理后发一条引用原消息的回复。任务跑着时用户随时可以插话；代理自主决定回答、并入、取代（停旧开新）、并行、停止或排队，处置写在用户消息上，取代可以一键恢复原任务。用户引用某条消息再插话时，处置范围在执行层限定到该消息对应的任务。代理不能停止或取代已经待验收、已验收的任务。
8. **验证归代理，签收按策略，细节按需披露**（用户 2026-09-24 追加）。用户不再逐条走验收流程：
   - **代理决定验证到什么程度**：开任务时声明验证要求，结果出来后可以追加核验；运行时有不可下调的验证下限（按改动类型）。
   - **结论由运行时算，不由代理说**：任务的验证结论（`VerificationVerdict`）来自已有的验证闸门、Verifier、视觉验证与质量自检，代理不能改写。
   - **签收按策略**：结论通过且风险低时，由验证策略代签（`resultAcceptance.acceptedBy = 'policy'`），代理的回复就是交付；结论未过线、有人工标准、涉及外部副作用、用户要求过目等情况，才需要用户一键确认。合入源头分支默认仍需用户一句话确认，可按项目设置改为自动；推送远端永不自动。
   - **分层披露**：代理默认只用一两句话说结论、验证了什么、还有什么没验证；用户追问时再给细节（标准逐条、改动、测试结果），再追问才给证据本体（测试输出、截图、diff、验证报告）。
   - 这不是「模型说做完就算完」：代签的前提是运行时判定的结论与关闭闸门，代理的文字不能关闭任何东西；用户随时可以说「不对」重新打开。
9. **主动开口要过「值得打扰」评估，用户可调主动性档位**（用户 2026-09-24 选定，参考 Muse 调研）。代理每次准备主动告诉用户什么（任务汇报、目标信号、点子），先由纯函数 `SurfacingPolicy` 决定送达方式：`interrupt`（系统通知 + 对话消息）/ `message`（只进对话）/ `digest`（进每日小结）/ `silent`（只更新档案，ADR 84）。
   - **必达，不受档位影响**：需要你（权限、决策、计划批准）、需要你确认、需要决策的失败、临近截止的目标风险。
   - **你问的事要回**：用户发起的任务结束时至少 `message`；是否 `interrupt` 看档位。
   - **代理自己发起的**（目标触发、观察、点子）：先看是否有实质新内容（与上次送达的摘要比较），再按重要度与档位决定。
   - **档位**：关 / 少 / 标准（默认）/ 多，外加可选的免打扰时段；用户说「少打扰点」「这类别告诉我」由代理调用 `set_proactivity` 改设置（必须锚定用户消息），设置页可见可改。档位只影响打扰方式，不影响权限、签收与必达项。
   - **每日小结**：`digest` 项在用户设定的时间合并成一条「今日小结」，复用 ADR 82 的共享 Scheduler。
10. **四条治理不变量**（详见运行时文档）：
   - 委派副作用任务须先有 GoalPlan：`spawn_session` 必须带目标与成功标准；需要批准的计划照旧要用户批准。直接回合副作用由 [ADR 145](./145-main-bot-full-tool-parity-and-autonomous-delegation.md) D2、D4 的真实执行身份和准入保护。
   - 权限只降不升：任务的授权面不超过用户对该项目已授予的范围；任务的权限请求以结构化卡片冒泡到代理对话，由用户批准；代理不能替用户批。
   - 代理的汇报不是证据：代理说「做完了」不关闭任何东西；签收只由关闭闸门 + 验证结论 + 签收策略决定，无论代签还是人签。
   - 代理的对话不是状态真源：任务清单、状态、行动权来自 main 进程的 store 投影，不从代理文本里解析。

## 被取代与保留

| ADR 67 条目 | 本 ADR 之后 |
|---|---|
| 产品面只说任务 | **保留**。项目代理之外，用户看见的执行单位仍叫任务 |
| 主区默认当前任务 | **取代**：主区默认当前项目的项目代理对话 |
| 侧栏工作台常驻计数 + Workspace 下挂任务树 | **取代**：侧栏是项目列表，每个项目带「需要你 / 待验收」角标；任务清单移到项目代理旁的右栏（**已被 ADR 84 改写**：即时通讯式机器人列表 + 按需滑出的档案） |
| 工作台不是唯一入口、不是默认落地 | **保留并加强**：跨项目雷达降级为角标与全局收件箱，独立工作台页进入退场评估（**ADR 84 进一步取代**：工作台不再是页面） |
| 从雷达点进去落回原任务 / 验收对照 | **保留** |
| 点工作区只激活落点 | **改写**：点项目就是打开该项目的代理对话 |
| 轻量问答不进待验收 | **保留**：纯问答由代理直接回答，不开任务 |
| `result_ready` 先看依据，确认验收只出现在看过之后 | **取代**：验证通过且低风险的任务由策略代签，不进待验收；只有需要确认的任务出现「需要你确认」，依据按需展开 |
| 不做原型 B（工单台） | **保留** |

## 后果

- 用户的日常动作从「开任务、切任务、看雷达」变成「和项目代理说话、处理代理递过来的卡片」。
- 每句话多一跳模型调用，延迟和 token 成本上升；项目代理对话常驻，压缩与项目记忆从可选变成必需。
- 对齐文档里「子 Agent 不当产品主语」收窄为「任务内的临时子 agent 不当产品主语」；项目代理本身成为产品面主语。「不是多 Agent 角色扮演」保留：项目代理是委托层级，不是虚拟团队。
- Agent / Plan 模式切换器从项目代理的输入框退场：是否需要先批准计划，由代理在 `spawn_session` 时按复杂度决定并交给用户批准卡。任务内部仍保留 Plan / Goal 的执行语义。
- 旧会话迁移为该项目下的「历史任务」（`parentConversationId` 为空）。
- 「待验收」从日常主路径退为例外：工作台 / 角标里的待验收只剩需要确认的任务；验收抽屉改为按需打开的「验证详情」，复用已有的自动验收报告。
- 签收事实多了一种来源：`acceptedBy: 'policy'`。它与 `acceptedBy: 'user'` 一样必须过关闭闸门，且不允许 `userOverride`。
- 手机与远程入口（路线图中景 #4 / #4b）只需对接项目代理一条对话。

## 不做什么

- 不做多个常驻专职代理、代理之间互相发消息的群聊。
- 不让项目代理拥有任何写能力，哪怕是「很小的改动」。
- 不让代理改写验证结论、下调验证下限，或在结论未过线时代签。
- 不为项目代理另开执行通道：调度能力同样走 Capability Provider → Manifest → Runtime Projection → Tool Call → PermissionGrant → Evidence。
- 不把任务报告、代理摘要提升为系统指令。
- 不因为引入项目代理而新建 Task / Project 存储实体。

## B4-R 回复事实连续性（2026-10-01）

真实模型会对同一任务事实重复 post_reply。宿主沿已持久化的 agent_reply.meta 记录由任务状态 / 独立核验引用与目标真实观察 Evidence 产生的 reportFactKeys；同回合已成功工具结果也参与判重。仅自动唤醒或同一用户回合重复工具报告受限；新的用户输入始终可得到回答。无事实不做文本相似去重。重复调用返回真实成功 suppressed 回执，回合安静结束，不生成助手回复或不可用卡。沿既有能力链、对话追加存储；不新增执行路径和权限真值。实施与验证见 playbook/v0.1.0/b4-r-release.md。

B4-R 真实模型还复现了普通任务唤醒借旧输入改写标准后重开同名任务。spawn_session 在 Provider 强制需要当前 canonical 用户输入；目标自动动作仍沿 B4-06 的真实目标观察 / 冻结提议许可。普通唤醒只能核验、查询和报告，不从历史消息获得新的任务创建权限。
