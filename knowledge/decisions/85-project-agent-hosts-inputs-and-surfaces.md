# 85. 项目代理的宿主、输入与多入口（0.1.0 落地边界）

> **2026-12-03 · Browser Use 2.0**　决策 5 的 Browser 专项投影。前台与 work_session 依据角色、目标、真实宿主和用户要求投影。后台默认 managed，纯 HTTP 路径、工作区及权限隔离仍适用。 见[ADR 149](149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md)。

> **2026-11-29 ADR 140 契约对齐。** 决策 6–8 的注册表、档案及远程范围继续适用。Bot 记忆目录改用 ADR 140 v2 的 Markdown 真源、派生索引和设备治理分类，统一合并全局设置与项目档案的有效策略。决策 11 在记忆档案范围以 RC.46 无损接纳、单根单写者和隔离兼容导出为准。经典会话 JSONL 与远程范围沿现有契约。[ADR 140 §3.1](./140-bot-layered-readable-memory-and-long-term-governance.md#31-数据根职责与单一真源) · [§5.1](./140-bot-layered-readable-memory-and-long-term-governance.md#51-rc46-零损接纳与回退保护)

创建时间：2026-09-26
最后更新：2026-12-07（决策 5 改按 ADR 149 Rust CDP；决策 3 与「不做什么」由 ADR 155 修订原生移动端远程批准。原记录 2026-12-06 Item #187 桌面经典壳层退役）

**内置全局 Bot。** [ADR 146](./146-builtin-global-peer-bot-and-cross-project-concierge.md) D1–D2 / D6 补充同一 Core 的引导、生命周期保护、共享设置与 Desktop/Native TUI 入口，沿本 ADR 的宿主租约、审批与恢复边界。

## 状态

Accepted（2026-09-26，P0-2。2026-12-01 项目主人确认 Item #92，退役范围见[修订决议](#2026-12-01-退役快速会话)，代码实施与发布验收另记）。局部修订范围：决策 3 与「不做什么」由 [ADR 155](155-native-mobile-apps-shared-rust-client-core-and-zero-trust-multi-host-remote.md) 修订，已配对的原生 iOS / Android 可远程查看、派发、审批与停止，最终 CAS 授权仍在宿主机 Daemon；决策 5 的浏览器执行面改按 [ADR 149](149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md)。~~批准只在电脑上。~~ 未配对的旧远程网页仍不能批准。宿主租约、输入队列和其余入口仍以本文为准。四项选择中仍然维持的是：受管文件夹 `~/Peer/<名字>/`；桌面与 TUI 用宿主租约；未归属旧会话进「我 → 历史对话」。

时限按本文执行，不另开一轮：租约心跳 5 秒、20 秒未心跳视为失效；同一项目的事件 2 秒合并成一次唤醒；`stale` 批准不自动重放，用户点「批准并继续」后只对同一 `capabilityId + argsDigest` 放行一次，30 分钟内有效。

## 级别

A 级。新增跨进程运行边界（宿主租约、持久输入队列、持久待批准），改变系统通知的来源、后台任务的工具投影与远程入口的能力范围，并修订 ADR 80 / 81 / 84 中与代码现状不符的落地条款。

## 关联

- `knowledge/decisions/80-project-agent-delegation-model.md`（项目代理、任务、签收、送达）
- `knowledge/decisions/81-project-agent-memory-system.md`（`workspaceId`、记忆存储）
- `knowledge/decisions/84-bot-list-shell.md`（机器人列表壳、受管文件夹）
- `knowledge/decisions/74-deployment-surfaces-and-local-storage.md`（部署面与本机存储）
- `knowledge/decisions/75-remote-read-preflight.md`（远程只读预检，已按代码补记）
- `knowledge/decisions/71-l2-playwright-external-browser.md`、`70-l1-browser-action-surface.md`
- `knowledge/decisions/73-goal-interruption-suspension-vs-failure.md`
- `design/product/v0.1.0-release-plan.md`（0.1.0 版本计划）

## 背景（2026-09-26 在 `main` a087988c 上核对的代码事实）

| 事实 | 位置 |
|---|---|
| 桌面与 TUI 共用 `~/.peer-agent/goal-plans`，各自有 Goal Runner，没有任何跨进程锁或租约 | `packages/runtime-node/src/goal-plan-store.mjs`、`apps/tui/src/goal-runner-adapter.ts` |
| 待处理权限只存在主进程内存里（`pendingPermissionRequests`），请求只发给发起回合的那个 `webContents`；重启即丢；`reattach()` 快照不含待处理权限 | `apps/desktop/electron/main/chat-runtime/permission-gate.mjs`、`llm-chat-service.mjs` |
| Automation 的权限策略从不询问：未预授权的一律拒绝 | `permission-gate.mjs` `automationCapabilityDecision` |
| Explorer / Verifier 用内存收集器当 `webContents`；遇到需要询问的权限时，请求发进收集器、无人应答，回合会挂住 | `main.mjs` `createCollectingWebContents()` |
| 内嵌浏览器操控（L1）驱动的是用户眼前 Workbench 面板里的 `<webview>`，依赖渲染进程上报 `webContentsId` | `runtime-gateway/local-browser-control-provider.mjs` |
| 任务完成系统通知按 GoalPlan 状态跃迁触发（completed / failed / waiting_user / interrupted） | `task-notification-policy.mjs`、`task-notification-broker.mjs` |
| 工作区以绝对路径为主键，条目只有 `{ path, name, addedAt, linkedFolders }`；任何写回都会按这四个字段重新规范化，丢掉未知字段 | `workspace-application-service.mjs` |
| 远程访问里已经有 `workspaceId`：手工配置的字符串，作为远程委托白名单 | `remote-access-controller.mjs`、`packages/protocol/src/remote-access.ts` |
| 远程能力只有只读的 `task.read`（读 GoalPlan） | `apps/gateway/src/remote-task-router.mjs`、`runtime-gateway/remote-goal-read.mjs` |
| 首启会自动创建 `~/PeerAgent` 并注册为默认工作区 | `main.mjs` `getDefaultWorkspacePath`、`workspace-application-service.mjs` |
| 设置没有 schema 版本与迁移机制，只有顶层浅合并 | `settings-store.mjs` |
| Electron 41 自带 Node 24.15，`node:sqlite` 可用且支持 FTS5 trigram（中文子串检索通过）；Bun 1.4.2 同样支持 `node:sqlite` + FTS5 | 本机实测 |

## 决策

1. **每个项目一个宿主租约。** 租约文件 `project-runtime/<workspaceId>/host.lease`（`DATA_STORE_ENTRIES.projectRuntime`，scope：device），内容 `{ hostId, surface: 'desktop' | 'tui', pid, appVersion, acquiredAt, heartbeatAt }`。
   - 获取：独占创建临时文件后原子改名；已有租约且心跳未过期（默认 20 秒）则获取失败。持有方每 5 秒刷新心跳。
   - 只有持有租约的一方运行该项目的 `ProjectAgentRunner`、`SessionSupervisor`、`ExecutionScheduler`、`WatchRunner`，以及属于该项目任务（`role: work_session`）的 Goal Runner 推进。普通会话（非任务）的 Goal 不受影响。
   - 两端的 Goal Runner 都通过 `canRunPlan` 检查：任务计划只在持有租约时推进。
   - 不抢占：持有方正常退出时释放；心跳过期视为失效，另一方可以接手，并按「重启恢复」顺序（分层文档 §7.6）恢复。用户可以在非持有端执行显式「接管」，持有方在下一次心跳时让出。
   - 同一有效 `host.lease` 下，启动恢复屏障通过后才能消费。其他宿主活跃持有时，当前客户端仍可从 Core 读取权威队列及持有方状态，通过既有显式接管动作请求移交。
2. **所有入口的用户输入走持久输入队列。** 桌面界面、TUI、远程入口提交给机器人的消息，一律写成 `ProjectInput { inputId, workspaceId, surface, text, anchorRefs, quoteRefs, attachmentRefs, createdAt }`，追加到 `project-runtime/<workspaceId>/input-queue.jsonl`。
   - 只有宿主消费。按队列顺序把合法用户输入以原 `inputId` 幂等写入目标规范会话，持久化成功后推进交付游标，再做模型装载、worker/verifier 装配与同步 Matter 调停。已落盘未推进时重试核对原消息，已推进未执行时从持久输入身份与原结算事实恢复。交付游标只确认落盘，执行完成仍以独立的结算事实为准。模型及下游不可用时保留耐久回显与待执行事实，依决策 13 报告阻塞。
   - 待办探针显式返回 `empty`、`pending`、`blocked/error`，分别表示权威检查确认无待办、存在可消费或待执行输入、读取或校验受阻。队列或游标的 I/O、解析、校验错误不可折叠成 `false` 或空队列。交付按队列顺序确认，后续的执行等待按 [ADR 138 D5](./138-project-bot-unified-scheduling-followup-and-natural-reply.md#决策五d5主-bot-轻量化派发增量上下文指纹与失败暂挂failure-hold) 隔离到目标线程。
   - 桌面界面也走这条路（IPC → main → 输入队列），不另开「界面直接写对话」的通道。
   - 升级验收须覆盖旧预算导致积压的完整工作区。实现版首次启动获得租约并通过恢复屏障后，自动以原 `inputId` 逐条落盘、推进游标并调度全部积压。恢复既有回合仍基于工具结算、回执及检查点，未知副作用按 [ADR 126](./126-execution-resource-claim-closure-and-unknown-retention.md) / [ADR 127](./127-unknown-outcome-reconciliation-and-delegated-resolution.md) 核验。无需手工删历史或游标，已结算及结果未知的旧工具不得盲目重放。
3. **待批准项持久化。** 任务里需要用户批准的请求写成 `PendingApproval { approvalId, workspaceId, sessionId, planId, toolCallId, streamId, capabilityId, summary, riskLevel, argsDigest, createdAt, state }`，存 `project-runtime/<workspaceId>/approvals.jsonl`。
   - 执行仍由内存中的 permission-gate 负责；持久记录是事实与展示来源。
   - 回合所在的流已经不在（重启、崩溃、中断）时，记录转为 `stale`；用户批准 `stale` 项时，按 ADR 73 恢复该任务，并附带只对同一 `capabilityId + argsDigest` 生效一次的授权。
   - ~~0.1.0 只接受本机决策：桌面主进程与作为宿主的本机 TUI。远程入口只显示「需要在电脑上批准」。~~ **Amended by ADR 155。** 未配对的旧远程网页仍只显示「需要在电脑上批准」。已配对的原生 iOS / Android 可以查看、派发、审批和停止；最终 CAS 授权仍在宿主机 Daemon，不把移动端写成第二套授权真源。
   - Explorer / Verifier 等没有审批人的临时回合：遇到需要询问的权限时立即拒绝，原因 `ephemeral_no_approver`，不再挂起。
   - **2026-12-02 直接回合补充。** [ADR 145](./145-main-bot-full-tool-parity-and-autonomous-delegation.md) D2 扩展同一 `ApprovalStore` 权威记录和本机决定入口。主聊天与 Matter 审批按 `workspaceId + conversationId + turnId + toolCallId` 归属，`planId/sessionId` 为 `null`。按真实 turn/run 与 `argsDigest` 恢复未派发调用，已派发或未知结果对账。沿决策 1–2 在有效租约下复核并让出切片，其他线程可继续。
4. **系统通知只来自送达策略。** 机器人模式下，任务的 GoalPlan 状态跃迁不再直接触发系统通知（`task-notification-broker` 跳过 `role: work_session` 的计划）；系统通知只在 `decideSurfacing` 判定为 `interrupt` 时发出。托盘角标等于所有机器人「需要你」之和。
5. **浏览器投影以 ADR 149 为准。** 主 Bot 可调用当前获准并实际投影的 Web 与浏览器能力（[ADR 145](./145-main-bot-full-tool-parity-and-autonomous-delegation.md) D1，准入按 [ADR 149](149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md)）。~~`work_session` 需要网页读取或浏览器自动化时使用 L2 Playwright 外部浏览器（`browser_external_*`）+ `web_fetch`。~~ 执行面是 Rust 受限 CDP，按前台可见、后台受管、用户点选 Attach 分目标，不固定 L1 webview，也不固定 L2 Playwright。`web_fetch` 仍是纯 HTTP 路径。桌面预览截图与视觉复核在主进程执行，保留。用户显式打开的资源窗口可以承载可见目标（[ADR 109](109-resource-reference-preview-and-artifact-collaboration.md) / [ADR 125](125-resource-window-directory-tabs.md)），但不是另一套默认引擎。
6. **`workspaceId` 是唯一的项目身份，本机与远程共用。**
   - 真源是 `projects/registry.json`（`DATA_STORE_ENTRIES.projects`，scope：portable）：`[{ workspaceId, path, createdAt, previousPaths[] }]`。`settings.workspaces[].id` 只是缓存。
   - 读取时缺 id：先按 path 在注册表里找，找不到才生成。这样旧版本写回设置丢掉 id 之后，再升级也能拿回原来的 id。
   - 远程委托的 `workspaceIds` 就是本机 `workspaceId`。旧的手工远程 `workspaceId` 字符串保留为该工作区的 `remoteAlias`，远程请求同时接受 id 与 alias，新配置只写 id。
7. **机器人数据不写进 `settings.workspaces`。** 机器人档案存 `projects/<workspaceId>/profile.json`：`{ displayName, avatar, managed, agentConversationId, proactivity, modelPolicy, createdAt, updatedAt }`。修订 ADR 84「后果」中「工作区条目增加 `displayName` / `avatar` / `managed`」的表述，原因是决策 6 所述的写回丢字段。
8. **远程入口（0.1.0 范围）。** 在 ADR 75 的预检链上新增四种操作：`project.list`、`project.conversation.read`（分页）、`project.session.read`、`project.input.submit`（纯文本，≤ 4000 字，不带附件）。
   - 委托新增能力位 `allowProjectRead`、`allowProjectMessage`，默认关闭，在桌面「远程」设置里按机器人勾选。
   - 远程消息进入决策 2 的输入队列，`surface: 'remote'`，并写入由此派生任务的 `DelegationOrigin.surface`，便于追溯。
   - 网关仍然只中转：不持有事实、不排队、不重放；设备离线时直接返回 `DEVICE_OFFLINE`。
9. **TUI 入口。** 在已绑定机器人的文件夹里运行 `peer`，默认打开该机器人的对话；`peer bots` 与 `/bots` 列出机器人；当前目录没有机器人时提示绑定。租约空闲时 TUI 作为宿主运行，否则作为客户端。
10. **首启与迁移（修订 ADR 84）。**
    - 受管文件夹根目录保持 `~/Peer/`（可配置）。
    - 机器人模式下首启不再自动创建 `~/PeerAgent`。已存在的 `~/PeerAgent` 工作区按普通「绑定已有文件夹」迁移为机器人。
    - 有工作区的旧会话进入对应机器人档案 → 任务 → 历史对话；没有工作区的旧会话进入「我 → 历史对话」。历史对话只读，原文件不改写。
    - 「交给机器人继续」：以该历史对话为背景快照（复用划词子会话的继承背景机制），由选定机器人开一条任务。
    - 历史兼容期曾保留「经典界面」开关。退役与存量兼容由 [Item #187 修订](#2026-12-06-退役桌面经典壳层) 决定。
11. **降级兼容。** 0.1.0 只新增字段与文件，不改写旧会话 jsonl；设置迁移前备份；0.0.18 读取 0.1.0 写过的数据不能崩溃（有测试证明）。降级后再升级，项目身份、记忆与目标不丢（依赖决策 6）。
12. **自定义头像图片只通过受限的展示接口进入渲染层。** 档案仍只持有相对图片引用 `avatar.<ext>`，不保存绝对路径或数据 URL。桌面主进程按已登记的 `workspaceId` 查档案，并从该项目目录读取其头像；只接受已保存的 PNG、JPEG、WebP，大小不超过 1 MiB。渲染层通过专用只读 IPC 取得有界的 `data:` URL，用于显示图片，不传入文件路径，也不能借这个接口读取任意本机文件。更换头像仍走现有的本机文件选择与档案更新通道；头像身份不改变代理能力、权限或 Evidence。
13. **展示只读宿主事实。** 头像继续从实际 runner 读取 `idle / thinking / waiting_provider / error`，没有可用 runner 时为未知。`needsYou` 来自卡片、批准和任务投影，表情动画不产生运行事实或 Evidence。Renderer 不直接读盘，Rust Core 经既有本机 Bot 会话读取与宿主状态接口提供以下投影：
    - 按当前工作区和目标线程返回有界的已签收未落盘列表，只包含 `input-queue.jsonl` 当前交付游标之后、尚未进入规范历史的有效条目，提供 `inputId`、`createdAt`、可公开展示的文本或摘要及线程目标。按 `workspaceId + thread + inputId` 与本地乐观消息及规范历史合并，规范消息出现后按同一身份接替。分页或截断须有明确边界，列表读取失败保留已知状态并标明不可用。
    - 消费、规范提交或错误卡回写失败时，将受阻事实写入独立于会话正文提交的宿主管控诊断状态。对外字段限于 `stage`、固定 `errorCode`、`pendingCount`（无法确认时为未知）、`leaseOwnerSurface`／是否由其他宿主持有、`updatedAt` 和建议恢复动作标识。禁止携带正文、provider 原文、密钥或磁盘绝对路径。状态提交及解除后主动走现有变更通知（Desktop 为 `project-agent:changed`），含非持有端可读的租约变化。首读、重连和在途刷新按来源版本复核并补读变化，避免快照与广播交错漏推或迟到值覆盖新状态。
    - Desktop 与 TUI 主对话在已排队或已交付待执行输入受其他租约、启动恢复、队列／存储写入或模型故障阻塞时，显示原因与可用恢复动作，例如「由终端持有执行权」和「在桌面接管」、重试或诊断。即使错误卡无法落盘，阻塞仍独立可见。动作继续经宿主核验，不改变远程准入、权限或 Evidence。

## 2026-12-01 退役快速会话

项目主人已接受 Item #92。Peer Desktop 移除「快速会话 / Quick Chat」全局浮窗及其独立 Popover，精简客户端窗口面。释放 macOS 的 `Cmd+Shift+N` 和其他平台的 `Ctrl+Shift+N`（Electron `CommandOrControl+Shift+N`）。Desktop 在启动、设置保存及恢复默认时均停止注册 Quick Chat 的全局热键，包括用户曾自定义的绑定，并移除菜单与快捷键设置中的对应动作。

旧 `settings.json` 中的 Quick Chat 字段允许随旧设置读入，运行时忽略其值。升级无需清空或专门改写旧设置，历史字段不触发窗口创建、按键注册或设置项显示。已经持久化的会话和输入保留原记录，`quick_chat` 可作为历史来源读取。

本修订取代 [ADR 60](60-quick-chat-independent-popover-window.md) 及下文 2026-10-02 窗口准入与 2026-10-07 快捷入口模型选择中 Quick Chat 专用窗口角色、准入和交互。决策 2 约束现存的输入入口。

验收覆盖干净启动与含历史字段的升级启动、无 Quick Chat 菜单或设置项、无默认或自定义 Quick Chat 全局热键注册，以及既有会话的正常读取。

## 被修订的条款

| 原条款 | 修订 |
|---|---|
| ADR 84 后果：工作区条目增加 `displayName`、`avatar`、`managed` | 改为 `projects/<workspaceId>/profile.json`（决策 7） |
| ADR 84 决策 6：受管文件夹 `~/Peer/<名字>/` | 保留；补充首启不再自动建 `~/PeerAgent`（决策 10） |
| ADR 81 决策 12：稳定 `workspaceId` | 保留；真源为注册表，与远程委托共用（决策 6） |
| ADR 81：记忆索引用 SQLite FTS5 | 保留；确定用运行时自带的 `node:sqlite`（Electron 与 Bun 均可用），不新增原生依赖，中文检索用 trigram 分词 |
| ADR 80：需要你冒泡（运行时契约 §6） | 补充持久待批准与 `stale` 恢复（决策 3） |
| ADR 80 决策 9：送达策略 | 补充系统通知的唯一来源（决策 4） |
| 旧落地计划第 5 阶段：TUI 与远程入口接入 | 纳入 0.1.0，范围按决策 8、9 |
| ADR 60 与本 ADR 的 Quick Chat 窗口准入、模型选择 | 2026-12-01 Item #92 退役浮窗、Popover 和 Quick Chat 全局热键。旧设置只做读入兼容，历史输入来源保留 |

## 后果

- 新增存储：`projects/`（portable）、`project-runtime/`（device）；都要登记 `DATA_STORE_ENTRIES`。
- Goal Runner 的 `canRunPlan` 成为租约检查点；桌面与 TUI 都要接。
- 输入队列让「谁在运行」与「从哪里说话」解耦：Desktop、TUI 和远程入口复用同一条路径。
- 持久待批准让「需要你」在重启后仍然存在，代价是批准 `stale` 项要走一次任务恢复。
- 远程入口第一次有写操作（发消息），但写的只是「说一句话」；执行、授权、证据仍在本机。

## 不做什么

- ~~不做远程批准。~~ **Amended by ADR 155。** 未配对的旧远程网页仍不做批准。已配对的原生 iOS / Android 可以远程查看、派发、审批和停止，最终 CAS 授权仍在宿主机 Daemon。仍不做旧远程网页附件与网关离线排队。
- 不做两端同时运行同一项目，也不静默抢占租约（心跳过期除外）。
- 不把机器人档案或记忆写进 `settings.json`。
- 不在后台任务里驱动用户眼前的内嵌浏览器。

## RC-03 诊断导出边界（2026-10-02，Accepted）

负责人已授权自主完成所有 RC 修复和自测。本节在代码实现前确定新的 IPC/元数据边界（A级）；装配与投影实现为 B级。诊断是用户发起的本机可观测性操作，不能改变租约、输入消费、批准、调度或探测状态，也不向模型投影工具。

- `project-agent:diagnostics`只授予已登记 main 窗口顶层 frame 与精确本地 origin；Quick Chat、Popover、远程均拒绝。协议请求只选择读取/导出，不能提供文件路径、工作区路径或任意文件名；scope 来自当前已登记机器人。
- 可移植诊断 Module 投影每个机器人的租约持有方、输入深度与游标、收件箱游标/最近 200 事件、待批准、调度槽位与排队、目标/Watch 状态、最近 20 次代理回合耗时/结果。深投影只允许固定枚举/数字/经校验时间，标识与文本以长度+SHA256 表示；绝对路径、正文、工具参数/结果、凭据、原错误文本永不进入导出。工作区自身路径投影为`.`，范围内的引用仅保留相对路径；范围外路径不导出。
- 诊断导出只读取决策 13 的脱敏阻塞字段，未消费列表的文本与摘要仅供已获准的会话展示。会话状态订阅和显式诊断导出各沿原有入口准入。
- 数据来自既有 store/host 的只读快照，不调用 consume、commit、recover、reconcile、reserve 或模型。没有宿主/旧记录缺少时间字段时返回明确 unknown/null，不能估算或冒充已测量。损坏来源以固定错误码标注，不能返回携带路径/正文的异常 message。
- 从本版开始，既有`agent_turn`消息的 meta 追加可选`diagnosticTiming`：startedAt/finishedAt/durationMs/outcome。在同一代理作业内实测，包含该作业中的模型重试，结果限 done/error/preempted；不改写已有历史，不把回合完成当用户签收/Evidence。已处置且没有可写消息的作业不会生成虚假的持久完成事实。
- 桌面 Adapter 由 main 原生保存对话框选择目标，先脱敏投影后原子写单个 JSON；取消不写，失败保留原目标，不返回原始错误。renderer 仅显示脱敏投影/结果，不使用 fs 或权限真值。输出不是新的自动存储目录；现有数据登记不变。

验证：真实来源含密钥模式/绝对路径/原文的恶意夹具、损坏源、旧回合缺字段、200/20 边界、原状态文件与游标校验和不变；IPC 合法 main 与外来窗口/frame 拒绝；保存取消/失败/原子写；真实 Electron 导出脱敏样本。


## RC03 只读注册表补充（2026-10-02，Accepted）

诊断自审发现 Registry.get/list 在注册表损坏时会备份并修复，这不符合诊断只读合同。新增 Registry.diagnosticSnapshot：每次读取及完整验证原文件，缺失返回空数组，损坏抛出固定 CORRUPT_REGISTRY；不备份、不修复、不创建目录、不更新内存身份。返回条目副本。原 get/list/sync 的恢复行为保持。Desktop 诊断只从该快照与只读 active profile ID 交集读取项目；注册表损坏投影 PROJECTS_UNAVAILABLE，导出本身不得触发修复。原 resolveConversationId 已有只读 profile 查询可沿用。

## RC 验证补齐：快捷聊天窗口准入（2026-10-02，Accepted）

> 本节及其模型选择补充为历史记录。Quick Chat 窗口准入按 [2026-12-01 修订](#2026-12-01-退役快速会话)退役。

真实Electron验证发现B3-11机器人快捷聊天已调用project-agent:list和project-agent:submit-input，但catalog未授予quick-chat角色，导致列表与发送被拒绝。按既有产品入口补齐这两个通道的quick-chat角色；这属于A级窗口准入修复，负责人已授权自主收口全部RC，未引入新能力/工具/IPC。主进程仍以已注册窗口、顶层frame和精确本地origin为准，renderer的URL或role字符串不构成授权真源。

快捷窗口只获机器人目录及输入提交权限；档案修改/删除、任务批准、证据读取、诊断仍为主窗口专属（下文模型选择窄接口补充除外）。settings:get仍不开放，沿已有settings:get-sync获取最新只读设置，公开getSettings保持Promise契约。quick-chat-popover角色不继承机器人通道。输入surface为quick_chat，经原inputQueue→租约宿主→Capability/PermissionGrant/Evidence链，成功回执仅代表持久化。

验证必须覆盖合法QuickChat列表/实际输入消费、陌生窗口/子frame/错误origin拒绝、Popover拒绝、批准等通道拒绝，并在真实Electron smoke中不出现角色拒绝日志。

### 2026-10-07：Bot 快捷入口的模型选择（A 级补充）

用户要求快捷入口只选择 Bot、模型及思考强度。Bot 模式不再展示工作区、Agent 模式和权限策略选择；项目归属来自所选 Bot。经典壳保留既有入口。

- 已登记 Quick Chat 顶层窗口可调用既有 `project-agent:get`，只读所选 Bot 的档案和宿主模型选项、角色资格投影。沿用精确本地 origin、顶层 frame 与窗口登记授权。
- 新增协议化 `project-agent:update-model-selection`，仅接收 `workspaceId`、`modelProviderId` 和可选 `reasoningEffort`。宿主校验 Bot 存在且未归档、模型可用且属于该 Bot 的 `project_agent` 资格集合、强度属于模型支持集合。额外字段、非法值一律拒绝。
- 宿主合并当前档案，只更新 `modelPolicy.overrides.project_agent` 的固定选择，经既有档案验证及保存路径提交；保留范围约束、其他角色、权限、主动性和签收策略。Quick Chat 不获得通用 `update-profile`、删除、批准、任务处置、证据读取或诊断权限。Popover 不获得 Bot 读取或设置权限。
- 快捷窗口的显示以持久化成功回执为准，保存过程中禁止发送和切 Bot；失败保留已提交配置并说明。提交仍是 `surface=quick_chat` 的既有持久输入队列，不透传本次临时模型、不另建执行路径；配置用于后续回复，已运行的回合不改模型。
- 验证包含登记/顶层/origin 准入和 Popover 拒绝、额外字段及越界选择拒绝、其他策略保留、保存失败恢复、不同 Bot 的配置隔离、真实窗口快捷输入的规范落点，以及深浅主题截图自审。受控模型、原生菜单回调替身不能宣称覆盖真实 Provider 质量或操作系统菜单完整键盘行为。

## RC 对话流式投影与停止边界（2026-10-04，Accepted）

负责人明确要求恢复真实流式、精细参照 ChatGPT 的整个交互，沿既有全部 RC 修复自主推进授权。本节在实现前确定 A 级协议与停止语义，实施卡为 `rc-chat-streaming.md`。

- ProjectAgentRunner 在本机持有有界、短暂的 ProjectAgentActivity。身份包含 workspaceId、conversationId、turnId、单调 revision、输入锚点；阶段、可见文本草稿、实际工具调用的名称/进行或结束状态来自同一 TurnSink。内部 reasoning 不进入正文；工具参数、结果、路径、权限与 Evidence 不进入这个摘要。只对用户回合展示正文草稿；静默/小结/自动唤醒仍按原送达策略。
- 普通文本使用真实 delta；post_reply 的 text 使用提供方已有工具参数进度 seam 解码完整 JSON 字符串前缀。它是生成中的预览，不是 Tool Result、签收或任务成功。失败校验或 suppressed 立即撤掉对应草稿。正式回复继续通过 ReplyComposer 和既有能力/权限/Evidence 链；不改变提示、校验或重复事实治理。没有流式参数的提供方仍可展示真实等待/工具状态，不能对完整回复做假的逐字动画。
- `project-agent:activity` 推送有界快照，最多每 50ms 一次，开始/终态立即刷新。`read-conversation` 返回可选活动快照供窗口重开/机器人切换接续；推送与分页以 revision 合并，终态与持久 turn 交接后去掉预览，避免重复。逐片事件不触发目录、任务、记忆或历史文件重读，不向旧 chat 流式监听器暴露完整代理工具参数。宿主丢失/关闭立即清理，不持久化进行中草稿。
- `project-agent:stop-response` 是主窗口专属命令，精确匹配 workspaceId + turnId 和本机有效租约，只 abort 当前用户回复。重复或过期停止不得影响下一回合、其他机器人、子任务、批准或能力权限。停止保存实际 agent_turn（含已经发生的工具结果）及明确的 agent_stopped 系统卡；部分文字标作未完成，不附任务成功/验收标记。停止不是提供方错误，不触发熔断；输入执行游标完成，重启不自动重放。用户可显式重新生成，沿已有 retry 入口，只允许最新停止/失败回合，新的回合用新的 turnId。
- Renderer 只表达这些事实：发送/收件回执在正文下方；生成中的段落与 SVG 工具提示在消息流内；正文到达就替代初始等待；输入框保留草稿且支持 IME/换行；生成时可停止。靠近底部才跟随，回看时保持位置并提供 SVG 回到最新入口，主动发送可回到底部。引用无左侧强调线、消息无光晕。工具进行中不得称已完成，正式过程/Evidence 控件在正式回复后出现。

[ADR 145](./145-main-bot-full-tool-parity-and-autonomous-delegation.md) D2–D5 将直接工具、即时审批、停稳与重启对账接入同一 turn。正在等待审批的回复即时提供可操作卡片；Stop 关闭该回合新准入并收尾自有句柄，已独立派发的 Worker 保持自己的取消域。锁定本机有权决定者，继续以持久输入、真实工具结算和停止回执确认事实。

验证覆盖首片早于完成、增量 JSON/转义/分片 unicode、校验失败/抑制、空文本/重试、停止竞态/租约/新输入/重启游标、切换和重连乱序、完成交接无重复、回看位置、真实窗口等待/流式/工具/停止/失败/长 Markdown。不能只用完整回复截图宣布流式已验证。


## RC 实时过程展示补充（2026-10-05 / 2026-11-15 同步 ADR 87）

负责人要求进行中的动作可展开到参数与返回内容。流式摘要中“参数、结果、路径不进入”的限制由 [ADR 87](87-user-turn-live-process-presentation.md) 的有界脱敏展示预览取代；进一步按 [ADR 87](87-user-turn-live-process-presentation.md)（2026-11-09 D1–D11）实时过程展示与正式回复交接契约，正式回复落盘后须平滑交接 live 过程态（不闪烁退回泛状态卡或空等待），而 thinking 内部内容仍不展示，执行、PermissionGrant、Evidence 与持久历史继续由原链路负责。

## 2026-12-06 退役桌面经典壳层

Item #172 `e2483` 与 Item #187 `e2826` 批准在 rc.54 退役 Desktop Classic Shell。本节替代决策 10 的「开关至少保留至 0.2.0」条款与 ADR 84 对该开关的引用。Item #197 `e2946` 将 Classic 专属样式的移除纳入同一候选。ADR 154 M3 提及的退役验收沿 Item #187 自身候选执行。

- Desktop 主窗口始终进入 Bot 壳。移除旧壳路由、开发者设置中的切换项、旧壳入门提示及相应托盘分支。权限、租约、Core RPC 与数据边界继续按现行契约运行。
- Desktop 启动忽略存量 `projectAgent.shell`、旧壳提示标记和其他旧壳偏好。保留旧设置值及无关数据，无需新增迁移或覆盖设置文件。旧会话沿 Bot 壳的历史与资源入口呈现。CLI/TUI 的 Classic 入口与共用 Core 能力继续按 ADR 80 与 ADR 133 运行。
- 候选须以隔离的旧设置通过真实 Desktop 启动与 Bot 列表读取，在隐藏生产窗口核对 Paper 与 Obsidian 主界面及设置，记录 CSS 装载、错误与图像尺寸。
