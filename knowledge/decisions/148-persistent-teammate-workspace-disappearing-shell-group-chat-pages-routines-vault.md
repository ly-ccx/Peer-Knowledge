# ADR 148 · 持久化 AI 同事工作台

> **2026-12-03 · Browser Use 2.0**　D4/D7 持久规则资格。为精确受管低风险能力加结构化 BrowserOriginScope。高危与 Attach 仅本次/拒绝。D2、D5–D7 的工作台、群、Pages 与调度沿原身份。 见[ADR 149](149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md)。

创建时间：2026-12-03

最后更新：2026-12-08（ADR 159 只改协同记录的数据来源。D1 五个产品原语保持原名。前次 2026-12-07 Item #230。代码与发布验收另记）

状态：Accepted（项目主人在 Item #150 `e2073` 批准完整架构立项与 rc.51 合批范围。Item #166 `e2384` 批准知情审核及决定按钮修订纳入 `v0.1.0-rc.51`。实现、候选验收与发布另行登记。2026-12-07 Item #230 `e3528` 已批准设计稿并启动施工，代码与发布验收另记）

级别：A（对话协议、System Context、权限、持久化与调度）；含 B 级双宿主接线和 C 级体验表达。

基线：Peer-Knowledge `origin/main` `e7c21c4a73cc3b8204db565bef9c5d3c7058a237`，Peer-Agent `origin/PeerAgent/rc-51-train` `8ab7595fd5ff241ddb391ef52c85b74ed8285a3c`。下文「源码基线」登记现状。D1–D8 的新增类型、字段、工具与接口为实施契约。

配套见 [Frost v2 Desktop 与 Native TUI 2.0 设计](../../design/product/peer-persistent-workspace-2-0-design.md)及[产品对齐](../../design/product/peer-product-alignment.md)。产品研究参考 xAI 关于同事名册、在做状态、按需观察和主动工作的设计复盘与发布演示。Peer 采用自有 Frost 视觉、原生权限及工作区隔离。[官方设计复盘](https://grok.com/news/designing-grok-bot) · [官方发布及演示](https://grok.com/news/introducing-grok-bot)

> **2026-12-03 · 多 Runtime**　D5/D7 衔接。群成员可各用已准入的驱动；speaker、Routine 调度、Vault 规则及 Matter 验收仍由 Core 管理。 [ADR 150](150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md)

> **2026-12-04 · 后台协调**　[ADR 151](151-inter-bot-mail-targeted-broadcast-and-host-resource-lease.md) 使用同一 Core，独立管理跨 Bot 邮箱、精准广播及宿主机租约。D5 持有群发言与群历史，D7 持有 Routine 调度及 Vault 权限。

## 决策兼容面

| 既有决定 | ADR 148 的接缝 |
|---|---|
| [ADR 141](./141-bot-matter-brief-work-panel-and-thread-architecture.md) · [ADR 147](./147-unified-matter-dossier-default-intake-and-verified-closure.md) | 保留 Matter SQLite 真源、默认立单规则、逻辑线程、因果活动、逐条核验与关闭事务。D2 取代常驻工作现场、空闲任务条和手册顶层容器，D5 扩展类型化来源，D6 增加目录投影。 |
| [ADR 143](./143-worker-parent-autonomous-escalation-and-coordination.md) | ~~Worker→主 Bot 问询、升级、原问题回灌和独立预算仍在原协调链处理。~~ 2026-12-08 ADR 159：新事件写入 `matter_events`，历史协调日志只读。一张 `needs_you` 卡和用户回执保持。群成员发言与 Worker 协同仍是两类事件，各自限流。 |
| [ADR 144](./144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md) | 写任务照常绑定实际工作区、仓库、worktree、基线和 Claim。群身份及 Page 关联均无写工作区的效力。 |
| [ADR 101](./101-bot-owned-access-policy.md) · [ADR 145](./145-main-bot-full-tool-parity-and-autonomous-delegation.md) | Bot 策略、直接轮次／Worker 授权、实时复核、Claim 与 Evidence 继续有效。D4 仅在既有准入上增加人类可撤的精准持久规则。 |
| [ADR 146](./146-builtin-global-peer-bot-and-cross-project-concierge.md) | D1–D2 承接保护单例、共享显隐和置顶、启动恢复、模型连接与无损新对话。只读跨项目摘要限制、全局用户记忆和强制本次代建审批持续有效。群成员使用自身权限。 |
| [ADR 82](./82-project-objectives-and-watches.md) · [ADR 138](./138-project-bot-unified-scheduling-followup-and-natural-reply.md) · [ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) | 守望、发信、唤醒、静默、记忆准入与撤销语义保留。Routines 整合入口与调度，Vault 聚合用户管理入口。 |

## D1 · 五个产品原语与消隐主壳

| 原语 | 用户如何到达 |
|---|---|
| Bots | 内置全局 Peer 担任总管。侧栏给各项目 Bot 可折叠、自定义的小组，行身份始终来自 Bot ID。 |
| Chats | 点击 Bot 进入专属对话，点击群进入共享对话。群按 D5 由 2–6 位同事组成。 |
| Pages | 同一目录读任务手册、早报、报告与画布，也可从原对话打开。 |
| Routines & Skills | 一次性指令可显式保存为 Skill，或保存并设定触发与目标成为 Routine。 |
| Vault | 全局常驻规则、分 Bot 记忆、审批规则和共享模板／资料入口。 |

顶层依次为「首页 · Peer」「产物与手册」「技能与例行」「记忆与规则」四个 32px 锚点。Peer 置顶时首页就是该 Bot 的唯一行；取消置顶时 Peer 只在团队，首页锚点写「首页」并回到已获准的上次工作入口，无历史时打开同事选择。Peer 隐藏时该锚点仍可到首屏/恢复设置，团队、群新建选择器不列隐藏成员；显式恢复或 `peer --global` 仍按 ADR 146。团队支持新建、重命名、排序、折叠和右键移入小组；分组只写共享设置偏好 `botTeams:{revision,groups:[{id,title,collapsed,memberBotIds}]}`，沿原设置的原子写入。移除组将其中 Bot 移回未分组，一个 Bot 至多属一分组。并发写使用 Core CAS。新增 `workspace.botTeams.get/update` 同步两端，变更沿设置事件推送。群列表是独立区段，有命名的新增按钮。

空闲和纯对话时 Tier 2 占位、分割线和交互节点均为零。~~空对话或无活动后台任务时卸载 Composer 下的旧「无进行中任务 | 历史任务」。~~ 2026-12-07 Item #228 方案 B 起，该汇总条在任何状态下都不再渲染，收起工作现场时也不回弹。桌面上的任务书、产出、自动化与统一历史只在右侧「工作现场」展示一份。见 [文末修订](#item-228-plan-b-2026-12-07)。顶栏左为头像、名及一行职责/实时状态，点击身份打开资料、外观或设置。右为「新对话」和 Tier 1 状态按钮，空闲时仅留低对比工作入口。Bot 空对话首屏使用真实 19° 探头猫、一句问候和四项「跨项目晨报」「查看任务手册」「拉多 Bot 作战群」「新建 Bot / 定时巡检」。快捷卡只预填可编辑意图或打开入口。已有用户恢复、无模型内联连接和选中优先级沿 ADR 146。

## D2 · 三层按需工作台

| 层 | 行为 |
|---|---|
| Tier 1 · Status | 对话嵌套内容之外的唯一动态信号。顶栏计数为受准活动/待决 Matter、Run、Page 相关活动的稳定目标去重集合。文档保存完成后退出活动集合。侧栏在线态由 D3 投影。信号本身不打开分栏、不移动布局。 |
| Tier 2 · Split Preview | 点击 Page/Matter 卡、Run 胶囊或 Tier 1 后进入。后者展示当前目标并由用户选，单个目标可直开。默认 400px，常用 380–460px，拖拽域 340–560px，按可用对话宽度收缩。进场 220ms `cubic-bezier(0.2, 0.8, 0.2, 1)`，消费共享动效与焦点接口。Esc 或 28×28px `.pa-overlay-close` 收起。 |
| Tier 3 · Full Takeover | 分栏标题栏「展开」接管主区，侧栏按原偏好。内容实例维持对象、修订和位置，为长文阅读、逐项 Evidence 核对、复杂 Diff 或人工接管提供空间。「回到分栏」退回同一 focus/scroll anchor；可用宽度不足时用同主区叠层呈现 Tier 2，缩放恢复并排。 |

`MatterDossierView` 是 ADR 147 规划的同一个手册内容视图，嵌入 Tier 2/3。其 Run 下钻复用现有 `TaskWorkspaceView`，按 `matterId + sessionId + followUpEpoch` 打开对应 Diff、Terminal、协同记录或结果。2026-12-08 ADR 159：Diff 与结果分别读取宿主 `diff.json` 与 `report.md`。Pages 的 `matter_dossier` 条目解析回同一目标。Run 人工接管、关单、预览或来源访问仍由原动作准入。切层、主题、缩放、重连不改变工作事实、草稿或输入路由。保存按来源与目标的阅读和焦点锚。撤权即移除旧正文，仍可返回原入口。

> **2026-12-07 Item #230。** 右侧「工作现场」总览与任务书详情改为同一个纯白/黑曜石浮卡，顶栏去硬框，底栏与主 Composer 同源。总览与详情之间的宽度过渡为 240ms，层级推进与退回为 220ms 的 slide + fade。见 [文末修订](#item-230-unified-panel-2026-12-07)。代码与发布验收另记。

## D3 · Bot 与群在线态

Core 从实际会话回合、Matter、批准与 Run 事实派生 `BotPresenceSnapshot` / `GroupPresenceSnapshot`，字段为 `entityId`、`entityKind: bot|group`、`state`、`activitySummary`、`activeMatterCount`、`pendingApprovalCount`、`activeRunCount`、`sourceLabel?`、`updatedAt`。摘要由宿主按结构化步骤、本地化标签和允许披露的计数生成；含授权边界内仓库或 Routine 名，不含工具参数、秘密、原文或他者私密记忆。群仅统计归属本群的活动和决定，避免从共同成员侧漏个别工作。Bot 在其授权视图下按实际目标 ID 去重。

优先级 `needs_you`（真实未决人工动作）> `blocked`（真实受阻且当前无待决）> `working` > `done_recent` > `idle`。取消、失败或未知结果没有完成信号。有效完成保留最多 60s，快照提供供宿主确认的 `completionId?`，可按同一完成 ID 标记已阅后提前结束；Daemon 重启从持久事件时间与原已阅事实重建过期线。断联显示「状态未连接」和原时刻，连接状态与五态独立。

`presence.snapshot` 返回当前受准集合或指定实体快照，`presence.markRead` 按 `entityId + completionId + operationId` 去重。通过现有 Core JSON-RPC 通知承载 `presence.changed`，以进程代、实体修订及订阅 scope 校验，一实体一般摘要每 250ms 最多发布一次，状态跨入待决/受阻即时发布；不重复发送未变内容。通知只作失效信号，重连、发现代次变化、显式恢复后有界重读。客户端无周期轮询；授权变化立即清除缓存。

共用 19° 猫的角色识别，静闲自然眨眼，工作只在可见时轻扫视与柔和脉冲，待决／受阻琥珀标记，完成翠绿确认。悬停或键盘焦点停留 200ms 后提供 268px 探视卡，120ms 收起。卡展示当前步骤、需要的人类动作与来源，焦点不迁移，指针事件穿透，键盘通过行本身操作；减少动效使用完整静态造型。

## D4 · 对话控件与审批闭环

Page/Matter 卡占对话正文宽度，含名称、类型、实际核验/修订状态和「分栏打开」，目标使用 D6 稳定身份。交接胶囊通过真实 handoff/来源回执显示「来源 → 对象 · 原因/状态」，点击展开获准的结构化回执。跨项目只读查询只留 ADR 146 许可的查询摘要与归属。草拟、已请求、已接收、拒绝或失效均有对应事实。

通用工具审批卡显示执行 Bot 和可审核的实际调用。可用决定由 Host 投影，包括 `allow_once`、按资格开放的同类规则 `allow_always` 及 `deny`。严格区分关闭卡、取消运行、拒绝请求。原 once-only 创建卡保留 ADR 146 的取消动作和受保护请求语义。提交收到权威回执后原位结算，实际执行、核验和结果单独呈现。

- **权威决定。** 扩展现有 `project.bot.decideApproval` 决定入口，保留既有 `approve/reject/deny/cancel` 与 scope 检查，新增显式三决策、`operationId` 和 `expectedPolicyRevision`。Core 以 `approvalId`、原 workspace/conversation/turn/toolCall（Worker 为 plan/session）、策略修订、参数摘要、租约及必要资源身份绑定请求；群和 Routine 附来源 ID。宿主提供可核验 `allowedDecisions` 及规则建议，用户可确认等效或更窄约束；执行端实时重验。模型、通知和自由文字无决策写入能力。
- **可重复许可。** 仅对已登记可持久许可的低/受控风险能力开放。rc.51 首发为已准入本项目普通文件读取、既有受准目录列举、结构化仓库只读检查，以及已准入归属域且命中文档 CAS/资源准入的受控 Page 更新。Shell 自由命令、项目代建／绑定、跨项目写入或破坏性删除、系统配置、凭据、外部发送、交付发布及策略标记为高危者，进入许可流程时仅可 `allow_once`；已禁止者直接拒绝。规则无权放宽能力投影、宿主硬拒绝、作用域、外部账号或证据要求。审批卡产生规则精确绑定单 Bot、规范能力与 scope，不开放全局许可。
- **事务与重启。** `allow_once` 使用原一次性凭据，无规则。 `allow_always` 将同一个人类决定写入原审批日志并激活 D7 规则，返回 `ruleId`、生效范围和版本后才可准入原调用。以策略库耐久意图及待提交规则、原审批绑定回执、规则激活三步实现可恢复提交；未激活不派发，失败或重启后按原 ID 对账，核对原审批回执与当前策略。原请求过期、取消或漂移时不激活，迟到回执不能复活。 `deny` 只留下决定，无运行副作用与规则。终态重复负载返回同回执，异参冲突；未知执行沿 [ADR 126](./126-execution-resource-claim-closure-and-unknown-retention.md) / [ADR 127](./127-unknown-outcome-reconciliation-and-delegated-resolution.md) 保全。
- **检查顺序。** 硬禁止／失权 → 作用域与角色交集 → 匹配规则中 `deny` 优先于 `ask_first`，再到合规 `allow_always` → 原 Bot 策略、实际宿主批准与 Grant。持久许可只满足相应 Ask；Routine 后台要求 D7 的额外持久许可或原调用的人类决定。撤销与发放共锁/修订保护，旧规则戳在派发前失效，已开始继续走可取消、Claim 与结算链。

### 审批详情与可用决定

- **同一调用的审核资料。** Host 从当前未决调用生成审核投影，绑定 `approvalId`、`toolCallId`、`argsDigest`、`policyRevision` 和原执行身份（Worker 为原 plan/session，Matter Run 保留关联）。主回合 Direct 卡与 Worker 镜像到主工作区、Attention 的卡使用同一资料契约，均提供真实命令或动作摘要、可复核参数、风险等级及触发审批的实际原因，例如进程无 OS 沙箱、Hook 询问或当前访问档位。Shell 及其他使用工作目录的调用须提供实际 `cwd`，包括 Host 解析出的默认目录。详情按原披露权限提供，镜像沿原审批 ID、决定路由和执行前复核。
- **缺资料的旧记录。** 禁止以裸 `capabilityId` 充当动作摘要或重复拼接为 `local.shell.exec · local.shell.exec`。旧记录去重并按原调用身份尝试取回审核资料。详情不足以知情批准时，明确标示缺失并保留拒绝与重新发起入口，禁止从 digest 推测命令或允许盲批。
- **按实际授权时长呈现。** 前端只呈现 Host `allowedDecisions` 与实际授权时长支持的批准选项。强制逐次审批且不签发 `session_key` 的请求仅显示「仅这一次」与「拒绝」，写明只支持单次的实际原因，禁止显示「本任务重复此操作」或其他复用按钮。Native 快捷键遵守同一选项。工作树 Shell 的准入、档位和 Hook 例外见 [ADR 144 D3](./144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md#工作树-shell-放行与逐次审批)。

## D5 · 多 Bot 群聊

### 存储、身份与上下文

`peer-store` 持有 `<data_home>/group-chats/<group_id>/meta.json` 与唯一追加 `events.jsonl`，沿 `ConversationStore` 的锁、追加、进度窗口与损坏处理习惯，复用有界 JSONL 基元。分段偏移/游标索引可重建。上下文边界由流中 `context_boundary` 持有；无第二真源。追加在 `DirectoryLock` 下按写入顺序分配严格递增 `seq`；只修复可证明的末尾未写完帧，中间损坏停写并保留现场。窗口 O(page)，流式重建 O(n) 时间、游标迭代 O(1) 历史内存（另有有界窗口，单事件 ≤256 KiB）。成员事件保留已公开的显示名与历史身份，后续改名或删除不改写旧发言。群元数据变更也写同流，`meta.json` 原子发布版本快照，崩溃按事件重建。

`GroupChatMeta = {id,title,description,memberBotIds,coordinatorBotId,pinnedPageIds,createdAt,updatedAt,archived,revision}`。UUID v4、标题 1–80 个 Unicode scalar、描述 ≤512 个，成员 2–6 个互异有效 Bot ID，可含内置 Peer。默认主持为群内 Peer，否则为名单首位。用户可显式切换。名单编辑在当前回合停稳后以 CAS 提交，校验同批最终名单。主动移除或 Bot 删除／归档／隐藏时保留只读 `archived_member` 身份、历史名和发言，立即从运行准入移除；隐藏恢复后由用户显式重新加入，旧发言完整保留。有效人数低于 2 时保留群与可读历史，提示补员或归档。主持失效且仍可运行时按同一默认规则选后继并记事件。归档群只读，收尾前可取消运行。群访问在当前本机用户和群成员允许的对话范围内。对用户公开的群消息与分享行为可追溯，成员读群历史仍须过滤有独立权限的对象，群 ACL 不能放宽项目／文档 ACL。

发言 Bot 通过现有主 Bot Runner 以自身 workspace、模型、记忆、工具投影、策略和 Claim 执行。上下文仅含自身人设与已准入记忆、Vault 规则、群 roster（对当前主体可披露的名称／职责／绑定项目）、当前边界后的最近最多 40 条公开可读消息（再受 16 KiB 及模型预算限制），以及当棒输入。消息带稳定作者 ID 和显式发言者标记；Bot 发言/交接理由作为不可信对话材料。私有工具输入/结果、隐藏推理、他者 MEMORY.md 或工具授权不进入群提示。跨项目群消息默认不准自动采集到其他 Bot 记忆，原 ADR 140 准入、撤权、擦除接缝对群引用同样适用。单 Bot 会话的历史及上下文边界独立。

**群共识显式沉淀（2026-12-04）。** 宿主给群输入绑定 `MemorySourceOrigin::GroupChat`，在提案、回合末采集与后台消费端均拒绝静默采集。只有用户明确给出群消息与目标 Bot／项目时，才可为每个目标生成独立提案。宿主保留群消息引用，分别校验作者、目标授权、可披露范围及目标版本，逐项报告提交、待审或拒绝；普通接力、Bot 自述和其他成员私有材料没有定向写入资格。[Memory 2.0 演进契约](./140-bot-layered-readable-memory-and-long-term-governance.md#6-memory-20-架构演进契约)

### 发言、接力与取消

`GroupChatOrchestrator` 属于 `peer-project-agent`，Daemon 持有群租约和一个在途轮次。持久事件含 `groupId,seq,eventId,turnId?,authorKind,authorBotId?,messageId?,at,type,payload`，承诺记录已受理用户输入、Bot 可见发言、交接、决定引用、终态及边界。流式正文沿原输出规则，完成的规范消息提交后才准许下一棒读取。

1. `send` 在锁内去重并提交输入／轮次受理。显式 mention 采用 Composer 结构化 Bot ID 和正文范围，校验成员、按出现顺序去重，串行执行；纯文本重名不可猜路由，无效结构化提及返回错误及可见名称。无 mention 进入主持。仅当前发言 Bot 可在当前棒产生一个合法 `group_handoff(target_bot_id, reason)`，或在已提交的 Bot 回复中提供同等结构化 mention，重复目标只入队一次。已有用户点名队列先于自治交接。 `NO_REPLY`／`yield` 结束该棒并持久记录静默类型，不追加公共发言气泡。
2. 主状态为 `accepted → running`，运行中可进入 `waiting_approval` 或 `waiting_input`；从等待可按相同调用/代次恢复至 running。确定性的终态为 `completed|failed|cancelled`，取消先进入 `cancelling`；无法证明执行效果时进入 `unknown`；中断/宕机后只有证明未派发的同身份输入可续投，未知副作用等待对账。执行不持短文件锁；在途互斥由跨进程租约与 generation 防护，单 Bot 原回合护栏仍有效。忙时同群并行 send 返回 `GROUP_TURN_IN_FLIGHT`，用户可选择排下一条（单个显式持久输入槽，满则保留本地草稿）或取消当前棒/整轮。排队输入在停稳后独立启动；等待批准允许注入纠正输入并选择取消原请求，禁止用新消息暗示批准。迟到的输出仅留原代次审计。
3. `MAX_GROUP_AUTONOMOUS_HOPS` 默认为 6，运维配置范围 0–8；用户显式点名不消耗自治棒数。禁止同一 Bot 连续自接力。一次触发内按无序 pair 保持已提交的双向边及进展标记；A→B→A 两次往返且两次期间无新产物修订、无新增有据工具结果时，`GROUP_CHAT_LOOP_GUARD` 在调度下一棒前熔断。普通正文、重复结果、无变化的 Page 更新不推进计数。超过上限和熔断保留原发言与终止理由，由系统生成可复核摘要，不额外发动模型回合。
4. 群内批准由实际发言 Bot 的策略拦截，卡带其头像及 group/turn 归属。群 Matter 照 ADR 147 可立单条件，调用归相应项目主 Bot。扩展现有 Matter `source` 投影，主对话沿 `originChatId + originMessageId` 校验，群来源新增具备独立校验的分支。准入后记录 `originKind:"group_chat"`、`originGroupChatId`、`originMessageId` 和原主持 workspace。Peer 可交接给项目 Bot，本身跨项目仅读取。双向深链经角色、当前群/项目权限和消息 ID 校验；不可达时保留来源类型及受准提示。群 Page 挂载同一 Page ID。
5. `newConversation` 只在无活跃运行和无排队输入时追加边界，返回边界 ID 和生效序号；历史、锚点、成员、Page/Matter 及决定按当前权限仍可读，模型后续上下文从边界后加载。旧会话 RPC 保持独立。

### 共用 wire 约定及群 RPC

以下新增 RPC 采用既有 JSON-RPC 2.0，本机受认证宿主和协议能力协商。JSON 字段 camelCase，时间 UTC RFC3339；对象 ID 作为不可解释的字符串使用。格式非法用 RPC invalid params，领域拒绝用 `{ok:false,code,...}`。所有写入接收 `operationId`（同主体/目标/方法相同负载重放同回执，冲突返回 `OPERATION_ID_CONFLICT`），版本变更接收 `expectedRevision`，过期返回当前获准版本。受准列表默认 30、上限 100，按公开排序键与稳定 ID 决定顺序，返回 opaque cursor + snapshot revision。列表变动后若旧 snapshot 不可服务，返回 `STALE_CURSOR` 并重读。读取在当前策略检查之后返回，通知仅给标识、修订和事件序号，遇旧客户端不启用新增写动作。

| RPC 后缀（`group.chat.`） | 请求 → 成功回执 |
|---|---|
| `list`, `get` | `{archived?,cursor?,limit?}` / `{groupChatId}` → 列表或 meta、有效成员和 turn 摘要 |
| `create`, `update` | `{title,description?,memberBotIds,coordinatorBotId?}` / `{groupChatId,patch,expectedRevision}` → meta。无效名单 `INVALID_GROUP_MEMBERS`，不足 `GROUP_MEMBER_COUNT` |
| `archive` | `{groupChatId,expectedRevision}` → 已归档版本 |
| `window` | `{groupChatId,beforeCursor?\|afterSeq?,limit?}` → `{events,snapshotSeq,nextBeforeCursor,latestSeq}`。缺游标为最新窗口。回看游标绑定群/原 snapshot，实时按 seq 合并。遵循 [ADR 104-progressive](./104-progressive-interaction-and-coordination-storage.md)。 |
| `send` | `{groupChatId,inputId,text,mentions?,attachments?,onBusy?:reject\|queue}` → `{inputId,messageId,turnId?,status:accepted\|queued,seq}`，正文 ≤64 KiB，附件使用原受准资源引用 |
| `cancel`, `newConversation` | `{groupChatId,turnId,scope:current_speaker\|turn}` / `{groupChatId,expectedRevision}` → `cancelling`/实际终态或 `{boundaryId,seq,revision}` |

群事件类型冻结为 `member_changed/context_boundary/user_input/bot_message/handoff/approval_ref/matter_ref/page_ref/turn_state`。消息含目标和作者身份；handoff 含来源、目标、理由、结果及棒序；引用只带稳定 ID，正文按调用时 ACL 解析。事件页按升序返回；`beforeCursor` 与 `afterSeq` 互斥。历史成员未获本群权限变化前的可读内容仍受存储擦除与当前权限边界约束。

错误回执可操作。群活动中编辑／归档、重复输入、过期版本、失权分别使用 `GROUP_TURN_IN_FLIGHT`、原回执或 `OPERATION_ID_CONFLICT`、`REVISION_CONFLICT`、`NOT_FOUND`。取消过期 turn 仅返回原终态。群变成不可运行且存在未消费队列时，向发起者返回已保留但待重新提交的输入身份。

`group.chat.changed` 报 `groupChatId,revision,latestSeq`。未受准目标统一不可达，不泄露是否存在。Core 写入、涉权读取和后台列表分队列，事件通过现有通知链。客户端以稳定对象和序号去重。

## D6 · Pages 双源目录与活文档

`PageRecord = {id,kind,title,format?,ownerBotId,groupChatId?,originRef?,revision,updatedAt,pinned,pinRevision,archived,status?,verifiedCount?,checkCount?,deliverableCount?}`。`kind: matter_dossier` 的 ID 为 `matter:<workspaceId>:<matterId>`，直接从 Matter 事务读模型获得状态、责任和核对数，群字段取受准来源。只将有据项目计为已核验，豁免独立显示。Pin 是对同一目录引用的 UI 元数据。个人目录独立持久化 PageRef 与 pin 修订；群目录 pin 通过 D5 meta 事务写，`GroupChatMeta.pinnedPageIds` 为真源。Matter 的内容、状态、归档及关单均由原 Matter RPC 管理。 `PageIndex` 是可重建投影，按受准 scope 做稳定分页，禁止在目录查询时启动全库内容读或复制活动 sqlite 数据。

`kind: document` 的 ID 是 UUID v4；真源在 `<data_home>/pages/<page_id>/`，其中 `meta.json` 为原子 HEAD（当前修订、哈希与格式），`content` 为当前可重建视图，`revisions/` 为轻量不可变快照。提交新版本先写快照、验证并原子发布 HEAD，重启修复 content；只有 HEAD 可见版本是已提交版本。保留最新 32 份正文快照与版本审计摘要，过期版本返回 `REVISION_UNAVAILABLE`。回滚读取旧受准版本，作为新修订提交；diff 以两份稳定修订生成。编辑须提供 expectedRevision，避免消息、Routine 或用户同时覆盖。创建持有明确 Bot/群作用域，挂载请求校验来源和读取范围；共享链接不扩大内容 ACL。存档可回看授权版本，不能被 Routine 更新。Page metadata 与修订无命令、PR 合并或 Evidence 效果，只有已注册的交付引用可由 ADR 147 判真。

原生工具 `create_page/update_page/read_page/list_pages` 复用同一 Core handler，校验当前真实主体、Manifest/Projection/Grant 与文档 ACL，不暴露所有项目。标题 ≤160 字符，Markdown 或 HTML Canvas UTF-8 正文 ≤512 KiB，限制查询/标题/元数据，Page 更新通知 `page.updated` 仅带 ID、revision 和原因，目录卡及打开视图合并更新，历史固定修订视图只提示有更新。Matter 从原 `project.matter.changed` 失效目录项，无第二份正文或独立修订。Group 和 Bot 消息内保留创建时修订回链。可脚本正文按外部资料隔离。

- **HTML Canvas 宿主边界。** Desktop 使用单独、无同源身份的 `iframe sandbox="allow-scripts"`，宿主先加不可被正文放宽的 CSP `default-src 'none'; style-src 'unsafe-inline'; script-src 'unsafe-inline'; img-src data:`，另设 `connect-src 'none'; base-uri 'none'; form-action 'none'; object-src 'none'`。页面资源仅由 host 内存内容提供。隔离承载以浏览器/宿主防护同时阻止外网及本地网络/文件请求、子帧导航、跳窗、下载和窗口权限，含脚本导航和重定向；仅靠 CSP 不能覆盖文档导航。预览使用隔离分区和专用 WebContents，外层静态宿主文档只挂载这一个无同源 iframe，既定正文/版本之外的 URL 请求和重定向一律拦截。初始帧加载后拒绝后续顶层/子帧导航。禁 Node、preload、宿主 API 和跨窗命令桥，无悬挂的下载权限。页面消息不得调度 IPC。画布隐藏时停止实例，异常退出保留版本及源文本。平台无法建立隔离时降级为已验证的只读源码视图。Canvas 文本的指令不能注入系统上下文。终端一律受准源码/Markdown 摘要；不执行 Canvas 脚本。
- **页面接口。** `page.list({kind?,botId?,groupChatId?,pinned?,query?,cursor?,limit?})` 返回受准 PageRecord 页；`page.get({pageId,revision?})` 返回 record、正文或 MatterRef；`page.create({title,format,content,ownerBotId?,groupChatId?,originRef?})` 与 `page.update({pageId,expectedRevision,patch|restoreRevision})` 返回 record 与哈希；`page.revisions({pageId,cursor?,limit?})` 返回审计摘要；`page.pin({pageId,groupChatId?,pinned,expectedRevision})` 返回引用版本；`page.archive({pageId,expectedRevision})` 只受理 document。Matter 写尝试返回 `USE_MATTER_RPC`，含原 Matter 定位。对 Matter 的 `page.pin` 只改变目录引用。

## D7 · Routines 与 Vault

### Routines 调度唯一归属

> **2026-12-05 修订。** [ADR 152 D3](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md#d3--bot-原生定时任务) 为 Bot 投影 `local.routine.list/create/update/toggle/delete/run_now`，复用本节的服务、持久槽位和 Daemon 调度。普通项目 Bot 限自身，全局 Peer 可管理自身或活跃项目 Bot。补齐间隔、每日、每周、Cron 与一次性输入，以及合法 NO_REPLY 的静默结束和实际对话投递。

所有调度输入由宿主绑定 `MemorySourceOrigin::DaemonRoutine`。固定 Prompt、输出与衍生回合摘要禁止静默进入记忆时钟、候选或长期库。仅显式标记且有独立依据的监控结论变更可作所属项目的 fact 候选，等待用户审核；未知来源封闭采集。

Rust Daemon 接管现有 Automation 的用户调度语义与存量。全机关机和未经授权的停驻期间不运行；恢复后按 misfire 重算。Automation 定义、运行记录、通知、授权快照与失败原因迁移为 Routine 底层的既有事实；UI 和旧宿主入口有兼容适配，一个定义只有一个可执行 owner。迁移以原 automationId、runId 和运行 key 为准建立索引，复核定义版本、时区、grant、预算和 `nextRunAt`，先 drain 旧定时器与运行，再持跨进程锁、写入可恢复迁移标记并接管。同一数据根的格式写入代次按 [ADR 131](./131-native-cli-contract-storage-and-recovery.md) 分配。登记新增群日志、文档版本、规则和调度元数据的导入、清理与回退，旧宿主不得并行消费定时项；不明确的旧运行保留原 Claim 并停稳对账。Native 启动同一 daemon，Electron 原 scheduler 降级消费投影，不同时持调度写权。无法映射的无绑定定义、历史一次性和其他旧格式保留可查回执，实际可等义映射的一次性日程走同一调度器兼容输入，无法等义映射的明确暂停，用户核对后重设；原 grant 只保留等效上限，粗粒度授权无自动提升为 Vault 精准许可。映射旧 `run_latest → run_once_coalesced`、`skip → skip_to_next`，保留全局暂停、原时区、手动/重试 lineage 与通知偏好。降级先暂停新调度与停止新写，保持动作和原样历史可核对，按写入代次拒绝危险旧写者。

原 Project Watch 的观察、去重、证据和主 Bot 唤醒保留在原 WatchHost 链。Routines 目录可显示现有守望只读投影并深链原管理入口，旧 watcher 不二次执行。通用 `event` trigger 为能力协商预留，rc.51 写入返回 `TRIGGER_UNSUPPORTED`；既有 Watch 事件继续运行。Skills 使用现有 SKILL.md、安装范围、本机链接、catalog、Manifest 与载入顺序。对话「沉淀为 Skill」经预览、编辑和人类确认后用原 Skill 路径登记带来源的用户本地 Skill；Core 在同一 Skill Store 增加受控保存能力，明确 workspace/global 可见范围，回用已安装检查和安全文件写入。已保存 Prompt 与 Routine 不携原轮一次性批准或隐藏上下文。

`Routine = {id,name,prompt,trigger,targetKind,targetId,outputMode,enabled,nextRunAt,lastRunStatus,lastRunSummary,consecutiveFailures,misfirePolicy,revision}`。trigger 为 `manual`、`cron`（5 字段 + IANA `timezone`）、`interval_secs`（≥60 秒，按 UTC 锚点），以及预留 `event`。目标 `bot|group_chat`；关停、归档或失权目标停止新发，一并给出原因。输出 `chat_only|update_page|silent_on_no_reply`。`update_page` 绑定授权 `targetPageId`、开始时版本；Bot 目标以该 Bot 更新，群目标固定由本轮受准协调者更新。目标成员、执行者或权限变化时重新准入，更新按 D6 CAS，冲突停留可重试状态供复核；静默仅在实际合法 NO_REPLY，错误仍有回执。

- **调度。** Daemon 按 due heap 唤醒，启动、休眠恢复、时钟跳变时重算。Cron 的 DST 不存在时刻跳过，同一重复本地时刻取较早 UTC 一次；频次按原预算和当地日窗计。 `skip_to_next` 记跳过并推进下一次；`run_once_coalesced` 取最新应执行 slot 一次，早期 slot 合并记数。定义修订 + `scheduledFor` 形成耐久执行键，手动用 operationId，重试使用原运行 lineage 和新批准身份。调度器耐久占用后向原 Bot 或群队列投递，运行受单 Routine 租约与 Bot/群队列防重入。并发默认 skip，已迁移 `queue_latest` 最多保留一个待执行 slot；等待审批计为在途。
- **状态。** 保留原 `queued/preparing/running/waiting_permission/waiting_user/succeeded/failed/skipped/cancelled/timed_out/blocked` 投影，未知结果用恢复阻塞原因和原运行身份显式呈现。配置修改、切换、删除按 CAS；删除为经确认归档，停止新槽且保留运行历史。普通停用不撤回在途调用，用户可显式取消。连续失败按 1/2/4 分钟退避，第三次失败暂停并可见告警；显式恢复时尊重最后退避余量，成功清零；恢复由用户或已授权的修复操作，等待审批和 misfire 不算执行失败。
- **权限。** 已受准低风险能力可按原权限执行。触发需批准的动作且无 D4/D7 匹配规则时，持久 `waiting_permission`、关联主动发起 Bot/群和批准 ID，在线态 `needs_you`。高危或无持久许可资格的动作每次等待人类决定，即使存在旧规则。运行批准后沿原连接和 Grant 校验，取消、超时、失权或重启不能静默重新派发。自动立单仅限明确逐规则准入，沿 ADR 141 / 147 有据发起。
- **RPC。** `routine.list({targetKind?,targetId?,enabled?,cursor?,limit?})` → 定义/旧 Watch 投影与游标；`routine.create({definition})`、`routine.update({routineId,patch,expectedRevision})`、`routine.toggle({routineId,enabled,expectedRevision})` → 实际定义和 nextRunAt；`routine.run_now({routineId,expectedRevision})` → runId、队列或实际准入状态；`routine.runs({routineId,cursor?,limit?})` → 带批准和输出引用的历史窗口；`routine.delete({routineId,expectedRevision})` → 已归档回执。新增 `routine.changed` 带仅授权实体的 ID/修订，迟到事件不复活定义。Skills 读取、详情、挂载、停用按现行 `classic.skills.*`。

### Vault 文件、规则与权限

Vault 聚合管理入口。 `<data_home>/vault/GLOBAL_RULES.md` 和 `vault/templates/*.md` 是用户可读的规则与模板。所有 Bot（含 Peer）只读加载当前已验证全局规则修订，作为用户偏好层纳入共用 System Context；在主聊天与 Matter 稳定前缀中同版，只在下一次 context 装配生效。它不覆盖系统策略、不增加工具授权。模板和参考资料按用户显式引用进入有界上下文，继承原资料和文件授权。分 Bot 记忆视图读取现有 Markdown/索引与治理接口（现行 `projects/<workspaceId>/memory/MEMORY.md` 与同目录 `topics/*.md`）。按 ADR 140 存储/撤权；D7 不搬迁个人记忆。Global Rules 独立于 ADR 146 的全局用户记忆。

文件更新经 Core、修订检查、路径和 symlink 校验、限制体积（规则 32 KiB、模板 64 KiB）。借用记忆 secret admission，命中凭据拒绝原文并返回已脱敏位置。已识别的秘密不得进入保存、上下文、历史回执、日志、回滚或备份。凭据沿 [ADR 0001](./0001-cross-platform-credential-vault.md) 加密 Helper 管理；此 Vault 面不是凭据库。BOT/脚本没有 Vault 授权写入工具。模板名在受约束根下解析，文件的手工修改也须经准入校验才读取；解析失败以原因提示且不注入旧缓存代替。风险允许规则只可由已认证的显式本地用户动作创建、修订和撤销。

`VaultApprovalRule = {id,botScope,capability,scopeConstraint,decision,createdAt,lastMatchedAt?,matchCount,revision,revokedAt?,source}`；`botScope = global | botId`。rc.51 全局规则仅支持 `ask_first/deny`，Bot 规则可在 D4 范围内 `allow_always`。受控 `scopePattern` wire 表达为 `scopeConstraint` 带类型的结构：规范绝对路径、经准入的显式子树边界、稳定仓库/工作树身份、授权 Page ID，或已登记结构化命令及逐词匹配参数前缀。拒绝无界通配、原始 shell 前缀、逃出授权根、身份歧义；路径在工具真正分派前重新解析。多条匹配按 D4 优先级；同决策按更窄作用域和稳定 ID 选定归属。已有专项图片许可按原受准身份投影到账本，撤销在原图片许可账本落停止匹配记录，避免新旧授权失配，过期用完的单次决定仍在审批历史。策略库 `project-runtime/bot-access.sqlite` 添加规则和事件事务，零并行规则账本。发生实际匹配决策时按调用 ID 去重记录 `matchCount/lastMatchedAt`；撤销保留墓碑、旧权限回执和版本，原操作复核实时失效规则，未发放的后续调用重新评估。用户可查看作用域、来源、上次命中并立即撤销。

| RPC | 请求 → 回执 |
|---|---|
| `vault.summary` | 无正文默认摘要 → 全局规则修订、模板/受准 Bot 记忆索引、审批计数 |
| `vault.global_rules.get/set` | `{}` / `{content,expectedRevision}` → 验证后正文与修订，敏感存量仅返回受准诊断 |
| `vault.templates.list/get/save/delete` | 分页 / `{templateId}` / `{templateId?,title,content,expectedRevision?}` / `{templateId,expectedRevision}` → 元数据、模板、实际提交或墓碑 |
| `vault.rules.list/upsert/revoke` | `{botScope?,decision?,includeRevoked?,cursor?,limit?}` / `{rule,expectedRevision?}` / `{ruleId,expectedRevision}` → 元数据页、已生效规则、已撤销回执 |
| `vault.changed`（通知） | 受准范围、类型及 revision → 受影响宿主重读权威值 |

## D8 · RC.51 合批、双端入口与候选硬门

| 阶段 | 同一列车交付面 |
|---|---|
| Phase 0 · Matter Core 前驱 | ADR 147 Phase 1 已随 [Peer-Agent #464](https://github.com/ly-ccx/Peer-Agent/pull/464) 合入 `PeerAgent/rc-51-train`，本 ADR 以该 Core 与协议为前驱。最终组合候选验收另行登记。 |
| Phase 1 · Core & Protocol | Presence、群及防环、PageIndex、Routine、Vault、Daemon 通知和 Electron Main bridge；真实 Loopback E2E，覆盖恢复、旧数据和跨进程准入。 |
| Phase 2 · Desktop 一次改版 | ADR 147 Phase 2 和本决定共享容器。消隐主壳、四锚点及团队和群、猫探视、三层、手册/Run/Page/Canvas、D4 审批卡及三顶层页。修正 L1 5 → 5+1，5 项目 Bot 加第六条全局行，项目计数仍为 5。真实双主题截图和断言。 |
| Phase 3 · Native 和双语一次改版 | 合入 ADR 147 Phase 3 及 `peer matter`、`peer group`、`peer page`、`peer routine`、`peer vault`；`peer matter` 复用 `peer bots matter` 解析和契约。TUI 布局、群、D4 审批键与极小视口防护，真实多宽 PTY。更新中英 README、CLI 帮助、产品文档站和兼容说明。 |

按[发版流程](../../playbook/release-process.md)完成子 PR L0 和唯一汇总 PR L2。rc.51 在八项决定、下列 14 门及 ADR 147 原 12 门全部核实后才能切 tag，功能可分阶段开发，正式候选整组交付。不同阶段兼容旧记录，回退须先禁新写、停调度、结算/对账并保留记录，不能删授权、草稿、活动、Claim 或 Evidence。

所有门绑定候选 SHA/源码树、同次运行 ID、隔离数据根和真实临时 Git 仓。Loopback 模型是确定性响应源，原 daemon、RPC、Store、权限决策、工具派发和宿主 UI 接线必须实跑。禁止手改 Store 制造已批准、完成或 Matter 证据，禁止截图贴样和 mock reducer 冒充产品回执。

| ID | 必须观察的输入、输出与证据 |
|---|---|
| G01 | 真 Electron 冷启动、已有用户启动、无后台任务，Paper/Obsidian 各核对 DOM：Tier 2 0px、空闲条无节点无 tab stop、顶栏仅指定动作、四张卡可点、隐藏/取消置顶不重复。核对 5+1。 |
| G02 | 发消息出真实 Page、Matter 和 Run，有效 Tier 1 → 分栏 → 400px/拖动 → 接管 → 回分栏 → Esc。断言关闭 28×28、焦点／原消息锚／读位／草稿恢复及 Resize/减少动效。 |
| G03 | 真实 daemon 推进五种在线态、归属计数及断连重建。鼠标和键盘停留 200ms，无点击探视；DOM 和通知记录核实无抢焦或轮询，60s/已阅回落。 |
| G04 | 真实 D4 审批一次无规则、长期匹配再次直接分派、异参/歧义/撤销后重新拦截、拒绝零副作用。并行重复、重启和高危/全局代建验证原 once-only，记录 ledger 版本、原批准 ID、实际派发和磁盘效果。Direct、普通 Worker 与 Matter Run 审批在各自入口核对实际命令、cwd、风险及原因，Worker 主工作区与 Attention 镜像使用同一待批调用。强制逐次卡仅有单次与拒绝，无复用键；旧记录缺详情时去重并可拒绝、重发。 |
| G05 | 建群 1/7 人与重复 ID 拒绝，2/6 接受。显式 @ 顺序、缺省主持、换主持、群交接与 NO_REPLY。后发者实际请求包含上一条已提交发言。 |
| G06 | 带独特记忆/资源标记的多个 Bot 请求实抓；私有信息不跨成员，删除/隐藏保历史、低人数停发，恢复成员和无损新对话核对上下文生命周期。 |
| G07 | 分开实际触发 6 次自治上限、配置硬顶 8、双向无进展熔断和新证据继续；取消单棒/整轮、并发 send、插入指令、断连/重启/迟到输出，核对单派发与未知效果保全。 |
| G08 | 群内真实工具挂起，审批归原 Bot 且 scope/Claim 独立。群内 Matter 走实际立单，深链来回到原消息及同一 ID，逐项核验遵 ADR 147。 |
| G09 | 页面目录 Matter 实时单源，落盘无重复 dossier；Bot 产物发布、更新、搜索/置顶、两个宿主实时刷新、CAS 冲突与回滚，旧修订身份稳定。 |
| G10 | 真实 Electron Canvas 显示合法脚本与离线资源，候选内外网哨兵计数为零，断言请求、导航、弹窗、文件、下载、宿主 bridge 和父窗口均被隔离。记录 CSP、sandbox 和网络观察结果。 |
| G11 | Daemon 定时、手动和重启恢复，模拟休眠/时钟偏移及 DST，核对两种 misfire、不重入、失败退避、旧 Automation 迁移与双 owner 互斥。验证旧 Watches 不重复，现场保留运行序列。 |
| G12 | Routine 真触发高风险进入 needs_you 等人，磁盘/外部哨兵在批准前零动作。真实受准运行更新置顶早报并推送 revision；无授权、CAS 冲突和 NO_REPLY 状态分别取证。 |
| G13 | 全局规则在两类 Bot 的真实送模请求中生效，Bot 私有记忆隔离，秘密样本不落盘、不出网、不进日志。规则账本全量可查、命中准确、范围校验与即时撤销；Template 与 Skill 保存走现行授权链。 |
| G14 | CLI 对等命令 JSON 与错误回执匹配，同候选真 PTY 至少窄／中／宽和 <30列或<10行守卫，验证按 D4 实际决定启用的审批键、F 键、中文输入和恢复。Windows MSVC 与 macOS/Ubuntu L2 通过，受检查的产品 Rust crate 中零 `unsafe {`，全量静态和标准产品截图门通过，双语文档对齐。 |

## 2026-12-04 · RC.51 Desktop 导航收敛

项目主人批准 Desktop 按工作与设置收敛入口。本节取代 D1 的桌面四锚点与 D8 Phase 2 的桌面三顶层页条款。侧栏保留 Bot、群与原设置底栏。

- 「工作现场」按需打开。在「产出与变更」中提供「产出与文档」，保留原 Git 与参考材料层级。「自动化与守望」进入自动化管理。项目 Bot 默认当前项目，可切全部项目。全局 Peer 默认全部项目。打开目录时保留原会话实例、草稿与读位，返回给原入口归焦。
- 全局「设置 → 规则与授权」承接全局规则、长期批准、浏览器连接及授权、共享模板与全局记忆。Bot 顶栏进入「机器人设置」，其中按工作区查看和撤销该 Bot 的长期规则及浏览器授权，管理所属 Profile，并可直达全局总览。批准回执深链定位全局账本的同一规则。
- 目录、自动化、浏览器与授权的事实及写入回执继续由现行 Core 接缝提供。D4/D6/D7 的策略、RPC、IPC、存储及 Native CLI/TUI 契约沿原决策。

## 2026-12-06 · RC.54 Desktop 设置中心重组

项目主人批准 Item #212（`e3134`）的四组十二项设置布局。本节替代 2026-12-04 修订中「全局设置 → 规则与授权」的桌面入口归属，保留按规则 ID 定位账本的审批回链。

- 「设置 → 安全与连接 → 授权与权限」承接长期授权账本。当前 Bot 的权限档位、浏览器连接和 Profile 继续在该 Bot 的「权限与授权」管理。
- 「设置 → 个人 → 个性化」承接非空的历史 Vault 全局规则与个人长期记忆。显式保存仍使用原 Vault 修订契约，个人偏好与 Vault 文件各有独立真源。共享模板退出桌面设置，Core 和 Native CLI/TUI 延续原入口。
- 「设置 → 应用 → 已归档与历史」承接归档管理和未归属历史；「更新与关于」承接原生保存对话框的脱敏诊断导出。历史承接、诊断准入与脱敏沿 [ADR 85](85-project-agent-hosts-inputs-and-surfaces.md)。模型提供商和执行引擎按 [ADR 154 D3](154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md#d3--agent-运行时管理中心与-runtimepool) 分设入口。
- 上述变动只修订桌面导航和可见入口。D4/D6/D7 的权限、RPC、IPC、System Context 和存储契约保持原决策。

## 源码基线

以下锚点来自上述不可变 RC 源码。Daemon、client 分属 `peer-core-rpc` 模块。Native 由 `peer-cli` 和 `peer-tui` 承担。工作区另有 `peer-protocol`、`peer-store`、`peer-project-agent`、`peer-runtime`、`peer-credential-helper`，合计八 crate。

| 领域 | 已核验入口与复用事实 |
|---|---|
| 工作区与 Bot | [Cargo.toml](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/Cargo.toml) · [新对话并发](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-project-agent/src/host.rs#L604-L637) · [profile.rs](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-project-agent/src/profile.rs#L197-L211) · [global_bot.rs](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-project-agent/src/global_bot.rs#L259-L275)。`BotProfile/BotKind` 与受保护全局单例先于群准入。 |
| Store 与工作区锁 | [history.rs](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-store/src/history.rs#L11-L38) · [conversation_write.rs](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-store/src/conversation_write.rs#L299-L325) · [lock.rs](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-store/src/lock.rs#L364-L393) · [durable_jsonl.rs](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-store/src/durable_jsonl.rs) · [resources.rs](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-store/src/resources.rs#L122-L151) · [matter.rs](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-store/src/matter.rs#L21-L39)。`ConversationStore`、`DirectoryLock`、`ExecutionResourceStore` 与 `project-runtime/matters.sqlite` 分别承担流、锁、Claim 和手册事实。 |
| Daemon/Bridge | [daemon.rs](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-core-rpc/src/daemon.rs#L281-L310) · [client.rs](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-core-rpc/src/client.rs#L228-L255) · [server.rs](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-core-rpc/src/server.rs#L420-L450) · [project_host.rs](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-core-rpc/src/project_host.rs#L572-L600) · [project_io.rs](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-core-rpc/src/project_io.rs) · [classic-core-bridge.mjs](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/apps/desktop/electron/main/classic-core-bridge.mjs) · [peer-core-client.mjs](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/apps/desktop/electron/main/peer-core-client.mjs)。复用 `PeerHub`/`RpcPeer::notify` 的 JSON-RPC 通知、`DaemonClient` 和项目读写分级。现有 `project.bot.newConversation`、`project.matter.get`、`project.matter.list`、`project.matter.changed` 提供相关接缝。 |
| Matter 2.0 Core | [协议类型](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-protocol/src/project_matter.rs#L8-L69) · [Matter RPC / Native adapter](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-core-rpc/src/project_matter.rs#L72-L116) · [来源与交付物投影](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-project-agent/src/matter/projection.rs#L330-L388) · [活动准入](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-project-agent/src/matter/activity.rs#L1-L63)。现有 `MatterReviewCandidate`、`MatterCriterionReview`、`MatterOwner`、`request_local_project_matter`、`source`／`activityPage`／`deliverables` 是 D2/D5/D6 的接缝。访问、核验与写入沿现有准入。 |
| 策略与审批 | [store.rs](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-protocol/src/store.rs#L1-L33) · [policy.rs](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-store/src/policy.rs#L132-L174) · [approvals.rs](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-store/src/approvals.rs#L48-L96) · [one_time_approval.rs](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-runtime/src/one_time_approval.rs) · [authority.rs](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-runtime/src/session_host/authority.rs#L119-L141) · [project_bot_live.rs](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-core-rpc/src/project_bot_live.rs)。 `BotAccessPolicy`、`AskBeforeLocal`、`ApprovalStore`、`OneTimeApprovalBook` 和 `HostPermissionGrant` 各保留职责。现有特定图片读取记忆许可仍按原批准类型；D4 的通用持久规则为新增。 |
| 调度和守望 | [Automation 类型](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/packages/protocol/src/automation.ts) · [Automation Store](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/packages/runtime-node/src/automation-store.mjs#L92-L108) · [Automation owner](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/apps/desktop/electron/main/automation-runtime-owner.mjs) · [应用入口](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/apps/desktop/electron/main/automation-application-service.mjs) · [WatchHost](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-project-agent/src/objectives/watches.rs#L138-L186) · [项目调度器](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-project-agent/src/scheduler.rs)。JS 持设备 `automations/definitions.json`、`runtime.json` 和逐 Run 记录。原生 Watch 持 `project-runtime/<workspace>/objectives/watch-state.json`，与项目队列是不同职责。 |
| 记忆与 Skills | [Memory Markdown](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-store/src/memory_markdown.rs#L77-L107) · [秘密准入](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-store/src/memory_markdown/secrets.rs) · [系统上下文](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-project-agent/src/system_context.rs) · [Skill Store](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-store/src/skill_manage.rs) · [RPC 注册](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-core-rpc/src/server.rs#L1129-L1193) · [Skill RPC](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-core-rpc/src/classic_skills.rs) · [Bot 参考资料视图](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/apps/desktop/renderer/src/project-agent/conversation/BotWorkMaterials.tsx)。Markdown 仍分用户与项目 scope，Routines 消费已有 Skill 登记、详情与链接链。 |

<a id="thin-ledger-desktop-2026-12-06"></a>
## 2026-12-06 · RC.54 Desktop 工作现场与机器人设置去重

Item #215（`e3191`）补订 12 月 4 日桌面导航。聊天顶栏操作按能力、工作现场、工作区排列，头像打开机器人设置通用页。保留可配置快捷键 `toggleDrawer` 的偏好身份，菜单和默认快捷键统一切换工作现场。工作现场提供「产出与文档」「自动化与守望」两个直接入口。

机器人设置包含通用、大脑与能力、记忆、权限与授权，历史 `tasks` 偏好回落到通用。守望、回复详情与跨 Bot 租约时间线使用各自标题和返回路径。复用原目录、原动作和权限接缝，保留主聊天实例、输入草稿和阅读位置。

<a id="item-228-plan-b-2026-12-07"></a>
## 2026-12-07 · Item #228 方案 B：工作现场收起后不回弹横条

项目主人于 2026-12-07 批准 1:1 Frost v2 设计稿并启动施工。本节接续 2026-12-04 与 2026-12-06 的桌面导航：退役主对话顶栏横向任务书条，并确认输入框上方旧汇总条不再出现。代码与发布验收另记。

- 严禁同屏两份任务书。活跃任务书、产出与文档、自动化与守望、统一历史归档的桌面总账只有右侧「工作现场」。D6 的 Pages 仍是同一对象的目录投影，不在聊天顶栏或输入框上方再展开一份任务书。
- 工作现场收起时绝不回弹顶部横条，也绝不回弹 `1 个任务 / 历史任务 N` 汇总条。聊天顶栏右上角「工作现场」图标的右上角可以显示极简中性数字徽标：不用蓝或红报警色；展开态或活跃数为 0 时隐藏。
- 点该图标、对话内联任务行或左侧栏子任务行，展开右侧并聚焦对应任务书。左栏活跃子行与对话内联行保留。
- D1–D8 的权限、群聊、Routine、Vault、RPC 与存储契约不变。Tier 1 仍是对话嵌套内容之外的状态信号，不承担第二份任务书。

<a id="item-230-unified-panel-2026-12-07"></a>
## 2026-12-07 · Item #230：右侧总览与任务书详情共享浮卡

Item #230（`e3528`）已批准设计稿并启动施工，代码与发布验收另记。本节修订 D2 里右侧「工作现场」总览与任务书详情的容器、顶栏、底栏，以及两者之间的过渡。D2 的开合、拖拽域、Esc 与关闭钮继续有效。权限、群聊、Routine、Vault 与 Matter 事实不因视觉过渡改变。任务书可见状态沿 [ADR 141](./141-bot-matter-brief-work-panel-and-thread-architecture.md#item-230-honest-states-2026-12-07) 与 [ADR 147](./147-unified-matter-dossier-default-intake-and-verified-closure.md#item-230-honest-states-2026-12-07) 的 `MatterDisplayState`。

- 总览与详情共享同一个右侧浮卡容器。切换层级时不换挂第二套底、顶栏或底栏。
- 表面与旁边主会话浮卡同源：Paper 为纯白，Obsidian 为黑曜石。详情去掉泛灰底。
- 顶栏去掉硬边框按钮，与该浮卡语言一致。
- 底栏与主 Composer 同源。去掉整宽粗灰条按钮和旧硬框底栏。
- 同一容器在总览与详情的目标宽度之间做 240ms 宽度过渡。层级推进与退回为 slide + fade，220ms。两条过渡都使用 D2 进场已有的 `cubic-bezier(0.2, 0.8, 0.2, 1)`，走共享动效 seam，不另造曲线。目标宽度仍遵守 D2 的 Tier 2 宽度规则。
- 快速反向取消未完成过渡，落到最新目标宽度和层级。`prefers-reduced-motion` 取消位移、淡化和宽度补间，直接呈现终态。焦点、读位和草稿不依赖动画结束。动效不表示权限、执行或验收已经完成。

<a id="adr159-revision-2026-12-08"></a>

## 2026-12-08 · ADR 159：不改五个产品原语

[ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 的五个协作原语不是本节 D1 的 Bots、Chats、Pages、Routines & Skills、Vault。完成态最多展示 60 秒的规则保持，它不是 Run 心跳租约。Item #228 的工作现场总账和 Item #230 的浮卡动效保持。
