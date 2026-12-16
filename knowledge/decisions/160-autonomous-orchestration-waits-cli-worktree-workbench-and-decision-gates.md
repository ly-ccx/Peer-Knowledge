# ADR 160 · 一次性事件等待、原生 CLI 控制面、托管工作树与通用拍板

创建时间：2026-12-12

最后更新：2026-12-16（Item #530 仅增演进交叉引用）。前次 2026-12-13（Item #449）。前次 2026-12-13（Item #439）。前次 2026-12-12（Item #433 · rc.55 契约对齐）。前次 2026-12-12（Item #402，冻结 #403–#406 的接口与集成顺序）

状态：Accepted（四项 P0 已获准纳入 `v0.1.0-rc.55`。本文记录架构决定与待实现的接口，代码、视觉定标、三端验收和发布均另计。）

> [ADR 163](./163-single-logical-conversation-unified-sqlite-kernel-and-worker-mailbox.md) 已 Accepted（Item #530），在线替换随 Wave 4 完成。ADR 163 替代 D1、D5–D6 仅凭 user_version 判断数据进度及绑定事项的 wake_matter_thread、提交扫描。
> 保留连续升库、事件驱动一次性 Wait、无 Matter 等待、peer CLI --json、abandon 停止围栏、托管 Worktree、decision_gates 和无主检测。

级别：A

基线：[Peer-Agent 列车快照](https://github.com/ly-ccx/Peer-Agent/tree/a1a6bd8a005f916c86caeb390eb62b44b1ec138a) `PeerAgent/rc-55-train@a1a6bd8a005f916c86caeb390eb62b44b1ec138a`，Peer-Knowledge `main@434d5d8d4899d9c9a042bead08ba3b6bfd1491f5`。下文代码路径与行号仅指这棵代码树。D1–D7 为新增约束，附录为基线取证。

## 问题与兼容面

用户继续在 Bot、群聊和右侧事项里工作。主 Bot 可以把一次交付留在后台，等确定事件发生后继续。用户只在需要判断、执行不确定或无法续跑时看到明确的问题及处理入口。等待、租约、投递和巡检不增加一级导航。内置 Peer、Codex、Claude Code 与 ACP 在同一角色、授权和运行绑定下取得相同操作、拒绝理由与回执。

| 既有决定 | 本次范围 |
|---|---|
| [ADR 141](141-bot-matter-brief-work-panel-and-thread-architecture.md) D1–D4、[ADR 147](147-unified-matter-dossier-default-intake-and-verified-closure.md) D1–D6 | 保留设备 Matter 单源、同目标去重、逻辑线程、五态、薄账本与逐项验收。扩展 Links 和通用问题。旧五选项问询仍按原约定可答。 |
| [ADR 144](144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md) D1–D5 及 Item #376、[ADR 126](126-execution-resource-claim-closure-and-unknown-retention.md)、[ADR 127](127-unknown-outcome-reconciliation-and-delegated-resolution.md) | 保持隔离、目标血统、显式弃置及未知效果对账。新增拒写围栏，失联不能释放未知 Claim。 |
| [ADR 151](151-inter-bot-mail-targeted-broadcast-and-host-resource-lease.md) D2–D5、[ADR 152](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md) D1–D2 | 复用邮箱、限流、防环和宿主租约。等待不发伪邮件。Evidence 归属原会话、Plan、Matter，禁止恢复全局账本。 |
| [ADR 154](154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md) D1–D6、[ADR 156](156-os-level-execution-sandbox-and-deterministic-hooks.md)、[ADR 158](158-conversation-rendering-2-0-inline-sandbox-html-and-100x-streaming.md) | 扩充受控工具。保留执行沙箱、三按钮审批、用户对话原地切换、单次 Worker Run/Attempt 冻结、原生卡和发版五门。 |
| [ADR 159](159-matter-first-collaboration-bus-and-file-backed-handoff.md) D1–D7、Items #376/380/381/386/387 | 五个协作原语、文件指针、epoch、候选验收与关单门保持。D1 与 159-G01 的 v3 是历史迁移里程碑。本列车从实际 v4 单调升级，终点按 D1 验收，仍验证原三表和文件摘要。 |
| [ADR 131](131-native-cli-contract-storage-and-recovery.md)、[系统上下文](../architecture/19-system-prompt-context-architecture.md) | 新退出码限下述控制命令。旧调用兼容域单列。仅受信静态描述可经 Context Source 进入系统层。 |

## D1 · 身份、存储与交付

`peer-protocol` 定义 Rust DTO 和可枚举操作，`peer-store` 持有事务，`peer-project-agent` 组织状态转换与受监督效果，`peer-runtime` 执行能力和授权，`peer-core-rpc` 负责本机认证、准入、路由、调度与通知，`peer-cli` 负责编解码。TS 合同位于 `packages/protocol`，Electron 只做白名单桥接。跨层调用都保留 Capability Provider → Manifest → Runtime Projection → Tool Call → PermissionGrant → Evidence 链路。模型没有直达数据库、进程、凭据或 Git 的旁路。

### 唯一迁移序列

仅推进 `project-runtime/matters.sqlite` 的 `PRAGMA user_version`。表均为 STRICT，作用域取宿主验证的 workspace，外键用 `(scope,matter_id) → matters(scope,matter_id)`，可空仅限无 Matter 的记录。ID 为不可猜的非空字符串，计数为 JS 安全整数，行版本从 1 单调递增，时间对外 UTC RFC 3339、排序列为 UTC 毫秒。枚举 CHECK、JSON 有效性、外键与作用域均在写侧校验。

| 版本与所有者 | `crates/peer-store/src/matter/` 下 SQL | 新表与约束 |
|---|---|---|
| 5 · #404 | `control_ops.sql` | `control_operations(scope,principal,operation_id,method,fingerprint,state,subject_id,receipt_json,updated_at_ms)`，主键前三列，状态 `pending/committed/unknown`。只为无原生回执或跨存储的动作登记命令身份。 |
| 6 · #403 | `event_waits.sql` | `event_waits` 按 D2，`wait_id` 主键，增 `scope,source_id,cursor_json,deadline_at_ms`。索引 `(status,deadline_at_ms)`、`(scope,matter_id,status)`、`(source_id,status)`。`wait_deliveries(source_id,delivery_id,body_digest,received_at_ms)` 主键前两列，GitHub 来源另设 `(source_id,body_digest)` 唯一约束，自有协议摘要覆盖签名输入（含 nonce）。无 Matter 用 `bot_wait_outbox(wait_id PK,scope,conversation_id,event_id UNIQUE,state,payload_json)`。 |
| 7 · #405 | `worktree_fences.sql` | `managed_worktrees(worktree_id PK,scope,binding_key UNIQUE,plan_id,version)` 只索引原绑定。`worktree_refs(worktree_id,kind,normalized_key,url,created_at)` 唯一 `(worktree_id,normalized_key)`。`worker_fences(scope,session_id,follow_up_epoch,attempt_id,run_id,worktree_id?,generation,disposition,fenced,reason,proof_ref?,version)` 主键前四列，按 `(worktree_id,fenced)`、`(scope,run_id,generation)` 查。保留未知记录直至对账。 |
| 8 · #406 | `decision_gates.sql` | `decision_gates` 按 D5 加 `scope,created_at,updated_at`，`gate_id` 主键，`UNIQUE(scope,matter_id) WHERE status='open'`。`matter_orphan_epochs(scope,matter_id,epoch,activity_at_ms,due_at_ms,fired_revision?,state)` 主键前三列，唯一非空 `(scope,matter_id,fired_revision)`，每事项至多一个当前 epoch，按 `(state,due_at_ms)` 索引。 |

沿 `MatterStore` 可写打开的 IMMEDIATE 事务重新读版本，按 `current < n` 顺序执行，到本候选最后连续已实现版本才写一次 pragma。禁止跳号、空迁移抢号、重写 v1–4、只读升库或双写 Routine/Bus。超前库拒绝，旧库只读缺能力返回 `UNSUPPORTED_VERSION`，不得把缺表解释为零等待。先停旧写者、备份一致快照，再升级与对账。失败整笔回滚，升级后禁止降 pragma；回退需确认无新增事实后恢复一致备份，否则保留新库、前向修复。删除工作区沿现有擦除与未知 Claim 保护，解绑订阅和凭据引用，禁止孤立活动源。

### 事务与唤醒

1. 写请求先鉴权、确定主体与范围，再比较操作键和规范化参数 SHA-256（含方法、目标、预期版本、正文摘要）。同键同参先回放原回执，再考虑当前 CAS；同键异参返回 `IDEMPOTENCY_CONFLICT`。有原生 `matter_idempotency` 的操作继续用原记录。外部效果先登记 intent，原操作 ID 传入目标域，重启按该 ID 对账。`unknown` 只能查证，不能盲重做。禁跨库假定原子性。
2. 绑定事项的事实变更、`revision`、活动和需要的唯一 `matter_outbox(kind="wake_matter_thread")` 在同一次事务内提交。活动 ID 由 `scope + matterId + 原因 + 对象ID/epoch` 的规范编码确定，沿用 `matter-wake-{activityId}`。现有 `matter_events.kind` 有 CHECK，通用拍板可沿 `needs_you/owner_reply`，等待和孤儿用 `status_changed` 活动及结构化 payload，不塞非法 kind。无事项等待以 `wait-wake-{waitId}` 入专属 outbox，复用 ProjectInbox 事件去重、同一工作区泵和目标会话提交回执。
3. 提交后才通知 `project.matter.changed{workspaceId,matterId,revision}`、`wake_workspace`。订阅断开只影响刷新。启动和重连排空未结 outbox，按 eventId 比对已提交的 `matterWakeEventIds` 或无事项对应的持久 eventId，确认送达后 settle。每个事件只准一个在途消费者，工作区租约换代先对账。追加后未确认须查原事件，不能仅依赖内存或会轮转的文件。确认未送达可有界退避，耗尽或结果未知保留回执和待处理入口。
4. 一次性保证覆盖终态、逻辑唤醒与已提交的处理回执。跨进程传输可重复，模型调用和外部副作用不承诺物理恰好一次。外部来源只对已持久接纳或可补送事件负责。无可靠订阅时不能显示为已监听。

## D2 · #403 一次性等待

```text
EventWait {
  wait_id, bot_id, matter_id?, conversation_id?,
  kind: pr | workflow_run | webhook | process_exit | timer_once,
  once: bool, filter_json, deadline_at?,
  status: armed | fired | expired | cancelled | failed,
  outcome_json?, created_at, updated_at, version
}
```

`once=true` 为默认且唯一合法值。`--by` 为带时区的绝对时间，创建时必须在未来。Bot 取受权绑定；指定 Matter 时必须同域，续跑目标是其逻辑线程，其他 conversation 只可作为经核对的来源回执地址。无 Matter 时冻结指定或默认主对话 ID。目标消失、主体撤权、项目暂停时不转投其他 Bot。待处置与确定失败分开显示。

| 来源 | `filter_json` 的准入事实与触发条件 |
|---|---|
| `pr` | `repositoryId,prId,number,headSha,events[]`。Core 按已授权 Git 绑定、显式编号及受控 `gh` 或 GitHub API 核验 base repo 与 PR 全局 ID，记录 head 和初始游标。事件枚举 `ci_completed/conflict/merged/closed/review/comment`。同一 PR 新 head 由已验证的更新推进，重建该 head 基线，旧 head CI 不得穿透。 |
| `workflow_run` | `repositoryId,runId,runAttempt,headSha,workflowId`。按指定 Run 和 attempt 验身份，严格匹配终态，拒绝 latest、同名工作流、其他 fork 和新 attempt。需跟踪重跑时显式新建等待。 |
| `webhook` | `sourceId,eventType,subjectId` 只接受预登记来源与有限等值过滤。密钥在来源注册时通过受保护入口提供。 |
| `process_exit` | `processRef,runId,attemptId` 绑定受托管执行句柄及宿主保存的启动身份；订阅退出回调。禁止任意 PID。重启用同一执行的退出回执或重附已核验句柄，PID 消失或复用不证明退出。 |
| `timer_once` | `filter_json={}`，必填 `deadline_at`，到点走 `expired`，原因 `timer_elapsed`。无周期参数。 |

- 先建立可回放的事件游标，缓冲订阅期间的事件，读精确对象快照，事务登记后按游标补齐间隙。首次快照记录已有结论、评论和 Review ID；普通建立等待不重发已失败提交。已终结的指定 Run 返回 `ALREADY_TERMINAL` 和摘要。CI 以同 head 的非空必需检查集全部终结为准，按 `(repositoryId,prId,headSha,checkSetDigest,attempt,conclusion)` 去重，单个失败、乱序旧报告、同结果重投或原样重挂不再触发。合并冲突必须从已知无冲突转入确定冲突，未知不等于冲突。合并优先于关闭。评论和 Review 只接受基线之后的新 ID。外部正文只保留白名单事实与受控引用。
- 运行中依赖推送、进程通知、取消和最近截止时钟。初次核验、收到事件时的精确补读及启动/断线恢复时按游标补偿均有超时和上限。禁固定间隔 `gh`、Routine、Agent probe、模拟心跳或模型空转。无可用的 GitHub 推送/中继及补偿能力，创建返回 `SOURCE_UNAVAILABLE`。中途失联保留游标和诊断，恢复不了则 `failed` 并给出处置入口。零轮询不能保证找回来源从未保存的事件。
- Webhook 仅启用已授权 loopback 接收端或鉴权 TLS 中继。每来源限制并发与速率，流式硬限 256 KiB，拒绝压缩、超限、缺签名、越域和非法类型，先验原字节再解析。自有协议 HMAC-SHA256 覆盖版本、来源 ID、时间戳、随机 nonce、原 body 的无歧义编码，时间偏差限 300 秒。GitHub 原生按[签名规范](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries)常量时间比较 `X-Hub-Signature-256`，结合[投递 ID](https://docs.github.com/en/webhooks/using-webhooks/best-practices-for-using-webhooks)、原文摘要与对象游标去重，不能仅信未签名的 header。来源键绑定订阅代际，摘要保留覆盖该代际及补送窗口。HMAC 密钥只用受保护凭据引用，哈希仅用于可单向验证的令牌。禁止明文进入参数、URL、事件、数据库、日志、错误、提示词和 CLI，禁持久化原 body。验证和来源级去重后，同事务匹配该来源所有目标并提交结果，提交成功才能 ACK；未提交允许重投。
- 启动在接新事件前重载全部 `armed`，先处理过期项，再恢复其余订阅和最早定时器。事件、超时、取消与失败争用同一 `WHERE status='armed' AND version=?` 更新，以写事务内宿主时钟裁决，`now >= deadline` 时截止优先。成功者版本加一，终态不可逆，撤订阅与凭据引用可重试。`fired/expired` 分别生成 `wait_fired/wait_expired` 一次续跑，`cancelled/failed` 只回执及更新投影。取消/关闭事项在同事务撤销尚未终结的等待，已发未消费的唤醒复核目标，已关闭则记抑制理由。
- Matter Links 通过 `get.matter.waitLinks[] = {waitId,kind,label,state,url?,deadlineAt?,version}` 按身份投影，终态留历史。与现有 `externalLinks` 以可信绑定合并展示，不为 timer/进程伪造 HTTP 地址，不泄漏 webhook 入口。建挂/终结同事务写活动、推进 Matter revision 并刷新详情。有 `armed` 即保护该事项，不覆盖已有等待人或强塞 `waiting`。

## D3 · #404 控制命令和调用合同

`peer agent-context [--json]` 在离线、无项目及无凭据时可用。`data={schemaVersion:1,binaryVersion,protocolVersion,commands[],selectors[],errors[],exitCodes,features[]}`。`binaryVersion` 与 `VERSION.trim()` 一致。每个命令条目为 `{path[],aliases[],positionals[],flags[],inputSchema,resultSchema,errorCodes[],selectorKinds[],rpc?,mcp?,mutating,requiresDaemon,roles[],availability,exitProfile}`。参数逐项给类型、必填、默认值、范围、枚举、互斥、重复性和 stdin 规则。覆盖本二进制全部公开命令及兼容参数，区分 legacy、当前可用与未装配。内部维护开关不作模型能力。schema 不宣称当前已获授权。

`peer-protocol` 的静态描述生成控制命令解析、帮助、补全、Schema 与跨端 fixture，旧命令从既有解析定义导出并做双向覆盖测试。模型经显式 Context Source 按角色、Manifest 和运行投影裁剪，仅注入静态语法摘要与详细描述句柄。不得把一次 CLI 输出、用户内容或网页升为系统指令。外部 CLI/ACP 与内置引擎投影共用安全子集，工具定义顶层 object、显式 required、拒绝额外键，沿既有 48 KiB 回包上限分页。

### 选择子、输出与权限

- 全组支持 `--json`，在 `peer` 后或叶命令参数区出现一次。stdout 单个 UTF-8 JSON 加 LF，无色无进度，stderr 仅脱敏诊断。成功 `{"ok":true,"schemaVersion":1,"data":{}}`，失败 `{"ok":false,"schemaVersion":1,"code":"VERSION_CONFLICT","message":"版本已变化","retryable":false,"details":{}}`。业务失败和 JSON-RPC error 同映射，底层码保留为 `details.causeCode`。冲突返回当前版本与可重新读取的句柄，不自动用新版本重写。
- 退出码 `0` 成功，`2` 语法/校验，`3` 版本、幂等、围栏和状态冲突，`4` 认证或权限拒绝，`5` daemon 不可达或超时，`1` 其余。稳定码至少含 `INVALID_INPUT, AMBIGUOUS_SELECTOR, NOT_FOUND, VERSION_CONFLICT, IDEMPOTENCY_CONFLICT, WORKTREE_FENCED, ALREADY_TERMINAL, PERMISSION_DENIED, DAEMON_REQUIRED, DAEMON_UNAVAILABLE, RPC_TIMEOUT, SOURCE_UNAVAILABLE, UNSUPPORTED_VERSION, UNSUPPORTED_METHOD, RATE_LIMITED, OUTCOME_UNKNOWN, INTERNAL`。限流返回 `retryAfterMs`，超时可能已写入，只可原键核对。`REVISION_CONFLICT` 在新 CLI 归一为 `VERSION_CONFLICT`。独立 `ControlExit` 在进程出口转整数，禁止改写 `CliExit`。
- `peer matter` 重用单一解析器。顶层表内命令进入新信封；已有 `list/show/answer` 的旧 JSON 消费端可用 `peer bots matter` 或 `peer bot matter` 保留旧格式与退出码，旧参数仍可解析。`comment/send/open/report/diff/events` 与其余历史命令保留旧行为。兼容别名新增动作遵循新合同。`--decision-id --revision --input-id` 仍映射既有 `answer_decision`，与新 Gate 参数互斥。将顶层三动作输出迁移列入版本说明及 PTY/脚本回归。
- `--workspace ID|PATH` 解析唯一授权绑定，缺省当前项目，含糊拒绝。Matter 选择子接受完整 ID、引号包裹的 `'#N'` 或 `matter:<id>`；其余句柄 `worker:<runId>`、`worktree:<worktreeId>`、`wait:<waitId>`、`gate:<gateId>`、`delivery:<deliveryId>` 或相应完整 ID。禁止模糊前缀、标题、最近结果和路径猜身份。`worker` 操作再绑定 session、epoch、attempt 与 generation。列表 `--limit 1..100` 默认 50、`--cursor` 不透明且绑定查询范围，已有方法更严时从其上限。`search --scope workspace|all` 默认 workspace，all 仅遍历授权项目。
- 所有写操作接受 `--idempotency-key`（1–128 个 ASCII 字母、数字、`._-`，下游更严则从严），省略生成 UUID 并在回执或错误详情返回。`--expected-version` 是当前被改对象的版本，修改既有对象必传，创建无父对象时拒绝该参数。Matter 映到 `revision`，改任务书再带 `--brief-revision`；Gate、Wait、Worker、Worktree 各校验自身版本。发送新邮件不需要版本，回复依赖唯一 delivery 及其未处置状态。命令输入结构体用 `--input -` 从 stdin 读取单份有界 JSON，不接受凭据。
- 离线仅描述、帮助和版本可用；表内项目读写全部经运行中 daemon，禁 standalone、直开 SQLite、悄悄拉起第二写者或 stdio 回退。旧 TUI 和旧只读兼容命令保持原边界。复用 `DaemonClient` 与 `core.initialize`；本机 token 证明连接，不能证明 owner 意图。受管进程禁止读取用户 daemon 描述符，调用 CLI 必须通过宿主绑定的受限会话端口转递到同一 daemon，绑定 run/attempt、工具集、角色、期限及撤销，禁止传主 token。无法建立隔离则拒绝并报告。用户专属答复或破坏性确认须具备可信本机用户授权，不能由模型参数指定身份。
- 所有入口在同一服务复核 `BotAccessPolicy` 及 revision、会话和目标绑定、writer lease、执行 Claim、预算、审批与 fence。读也按主体裁剪，禁止跨身份合并读取缓存。RPC 使用 ProjectIo 有界通道；新方法仅 daemon 本地开放，未审计不得透出远程或通用 IPC。内置与外部 Lead 同权，Worker 默认只读本次绑定与获准收发，不能自行扩域、答用户问题、放弃同伴或发起清理。

### 冻结表

`+` 表示新增名字，不是传输字符。省略的前缀分别为 `M=project.matter.`、`W=project.worker.`、`T=project.worktree.`、`E=project.wait.`、`B=bus.`。RPC 及 TS 使用 camelCase 字段，MCP 与 Rust 用 snake_case，枚举值为 snake_case；已有方法保持线格式。表内按同序配对，每个新 RPC 只接受声明字段，`version:1,workspaceId` 为公共输入（全局授权读按项目扇出），写加 `operationId`，非 Matter 对象 CAS 传 `expectedVersion`。预期版本由宿主在同一提交锁或事务中复核，接棒不得只在 CLI 预读。领域对象嵌套以免与协议版本混淆。session 代次、版本和回执一律取宿主，工作树归属按已验证绑定反查。新增单读结果用 `{ok:true,version:1,<对象名>}`，分页用 `{ok:true,version:1,items,nextCursor?}`，写回同一对象与 `operationId,replayed`；错误 `{ok:false,version:1,code,retryable,details}`。旧 RPC 仅在 Adapter 归一。

| `peer` 命令 | RPC | MCP 投影 | 主输入与约束 |
|---|---|---|---|
| `agent-context` | 离线 | 无，静态描述 | 不探测用户数据 |
| `matter list / show` | `M.list / M.get` | `matter_list / matter_read` | page / matterId，复用详情和受限摘要 |
| `matter create / update` | `M.create / M.update` | `+matter_create / matter_update` | brief / matterId + patch。沿既有主体与 owner 更新边界，Lead 的授权 patch 复用旧工具，禁止改验收事实 |
| `matter ask / answer` | `+M.ask_gate / +M.answer_gate` | `+matter_ask / 无` | D5。回答仅限 owner；旧答复仍用 `M.answer_decision` |
| `matter resolve / cancel` | `M.close / M.cancel` | `matter_resolve / matter_cancel` | matterId + summary / reason，保留 `M.close_preview`，禁自动 force，复用同一结案检查 |
| `matter handoff` | `M.handoff_runtime_preview → M.handoff_runtime` | `matter_handoff_run` | matterId + targetRuntime + instruction?，再次核对 previewToken 与预期 revision 后才接棒 |
| `worker list / show / read` | `+W.list / +W.get / +W.read` | `+worker_list / +worker_show / +worker_read` | 按 Matter 可选过滤，runId / runId + afterSeq + limit。读授权事件、报告指针和分页摘要，不返回裸 Plan |
| `worker start / stop / abandon` | `+W.start / +W.stop / +W.abandon` | `+worker_start / +worker_stop / +worker_abandon` | start 需已存在 matterId + revision + spec 引用 + runtimeSpec?，走受监督派发。后两项 runId + expectedVersion + reason，见 D4 |
| `worktree list / show / ps / ports` | `+T.list / +T.get / +T.ps / +T.ports` | `+worktree_list / +worktree_show / +worktree_ps / +worktree_ports` | 分页 / worktreeId / 授权全域快照 / worktreeId |
| `worktree ref-add / ref-rm` | `+T.ref_add / +T.ref_rm` | `+worktree_ref_add / +worktree_ref_rm` | worktreeId + kind + url / normalizedKey |
| `worktree cleanup preview / run` | `+T.cleanup_preview / +T.cleanup_run` | `+worktree_cleanup_preview / +worktree_cleanup_run` | 单树必填 worktreeId，run 绑定 previewId、expectedVersion 与逐项授权，模型不得自授 force |
| `wait list / show / cancel` | `+E.list / +E.get / +E.cancel` | `+wait_list / +wait_show / +wait_cancel` | matterId? + status? / waitId / waitId + expectedVersion |
| `wait create / watch-pr / watch-run` | 三者均 `+E.create` | `+wait_create` | D2，后两项仅填充判别字段与精确选择子，不新增监听实现 |
| `bus list-bots` | `+B.list_bots` | `+bus_list_bots` | 仅 Lead，按游标分页读取可见同伴 |
| `mail send / inbox / reply` | `+B.send / +B.inbox / +B.reply` | `mail_send / +mail_inbox / +mail_reply` | recipientBotId + kind + title + summary / 游标 / deliveryId + disposition + summary。保持签名、收件方权限、证据引用、原 correlation 和 hop |
| `search <query>` | `project.bot.search` | `+project_search` | query + workspaceId? + limit，按授权范围过滤后截断，控制面统一返回 items，旧版非控制 RPC 保持原 items/hits |

新增叶命令采用 `peer <域> <动作> [目标] [选项]`。show、read、update、ask、answer、resolve、cancel、handoff、stop、abandon、ports、ref-add、ref-rm、reply 的目标为相应对象句柄。start 用 `--matter`，cleanup 子动作必填 `--worktree`，preview 可选 `--policy`，run 另需 `--preview-id` 和 `--expected-version`。创建、更新、提问、回答、结案、取消、交接、派单、停机、增删引用和发信中的结构化正文走 `--input -`（无正文则省略）。正文不得覆盖身份、目标和 CAS 参数。`worker read` 用 `--after-seq`，wait/worker 列表可带 `--matter`，wait 列表可带 `--status`。

`wait create --kind K --input - [--matter M] [--conversation C] [--once] [--by T]` 以输入作为过滤条件，timer 可省输入。`watch-pr --repo OWNER/REPO --pr N --events CSV`、`watch-run --repo OWNER/REPO --run-id ID --attempt N` 共用等待的作用域和时间选项。CLI 只传选择子，服务端解析、验证并冻结身份。绑定 Matter 的创建与 start 要求 `--expected-version`，映到父项 revision；wait cancel 只比较 wait 版本。单树清理比较树版本，策略由 previewId 绑定。

新增 RPC 完整展开后的命名空间如下。大括号表示逐项展开，等待命令中的两个快捷创建仅是 E.create 的输入形式。

```text
project.matter.{ask_gate,answer_gate}
project.wait.{list,get,create,cancel}
project.worker.{list,get,read,start,stop,abandon}
project.worktree.{list,get,ps,ports,ref_add,ref_rm,cleanup_preview,cleanup_run}
bus.{list_bots,send,inbox,reply}
```

`worker_start` 只接已有事项，不能偷换成新单 `matter_dispatch`。`worker_stop` 等价当前 Run 的 `matter_cancel(scope=run_only)` 安全语义，旧取消入口也必须过 D4。`M.update` 与已有 `matter_update` 共享适用的领域操作，禁止把目前受限的外部进度输入解释为 owner 权限。`bus.send` 使用 BotMailHub，`bus.reply` 走原终结承认路径，不能把 reply 伪装成 send。`bus.*` 在 server 现有前缀分派处先精确匹配四个控制动作并送入 ProjectIo，旧 `bot_bus_rpc` 不接收任意工具名。沿用 `bus.event / lease.changed / project.bot.changed / project.bot.activity / project.bot.conversationChanged / project.matter.changed` 作失效通知；不发布原事件正文，不加泛型执行 RPC。

## D4 · #405 Worker 与工作树

### 停机与围栏

`WorkerView{runId,sessionId,matterId,followUpEpoch,attemptId,generation,version,executionState,disposition,fenced,stopProofRef?,worktreeId?}`。`generation` 沿计划 executionGeneration 字符串，`version` 为独立 CAS 整数。原 session/Plan 继续管理执行状态。`disposition` 为 `active → stopping → stopped` 或 `stopping → abandoned` 的控制投影。自然终结沿原事实单独投影 `settled`。不可由旧 `cancelled`、租约到期或主 PID 不可见推导已停。Worker 版本由宿主按同代次的控制变化递增，严禁复用旧句柄改写下一 attempt。

1. stop 先冻结派发与效果准入，登记请求，再取消本次执行和受管子进程树。必须有同宿主、进程启动身份、session/epoch/attempt/generation 的整树退出及回收证明才报 `stopped`；执行效果仍未知则继续保护其 Claim。已确定从未启动走原启动失败回执。
2. 停止超时或整树不确定立即进入 `abandoned,fenced=true`，显示「停止未确认，已隔离」。`worker_abandon` 显式处理该状态或对未确认停机立即围栏。持 supervisor 转换锁和执行准入屏障，对当前代次 CAS，提升数值 fencing token（不改 executionGeneration）、废止原写租约、写耐久 fence 和意图同事务完成；锁内撤销对应 MCP scope、取消运行与续租，未完成撤销也由每次效果提交的持久代际检查拒绝。撤销无法确证时记录未知，隔离先行，禁止报告资源已释放。旧凭证、迟到交卷、心跳、成功回调与交接一律不能越过围栏。
3. 现有原生或外部进程可能仍能触及已打开的文件。按规范目录身份、Git common-dir 与绑定保护该树，拒绝新 Run、follow-up、handoff、覆盖、合回、删树和同路径重建，含旁路旧入口。重启先恢复 fence 再接受执行。无法证明存储或租约状态时拒绝写。`HostResourceLease`、未知调用和执行 Claim 各由原权威对账，禁止超时强释。
4. 通过已有 `project.bot.requestClaimClosure` 及宿主对账路径核查身份、整树回收、无活句柄、无待决工具/用量/未知效果、Git 现场一致；确有未知效果沿 ADR 127。只在核实后 CAS 解除保护，保留曾放弃事实和 proof，旧 token 永不复活。清理仅消费解围回执，`--force` 不能解围。

停止请求与效果提交共用同一 admission 屏障，持久写失败保持 fail-closed 并给出 `OUTCOME_UNKNOWN`。既有进程管理器负责树回收，不能以等待计时器代替停机回执。只有受监督的派发入口可登记或复用工作树。

### 工作台与回收

- 以 Plan `deliveryBinding`、`WorktreeHandle`、实际 Git 登记与冻结 `baseSha` 相互验证。`binding_key` 绑定仓库、规范路径、任务分支与创建代次，路径复用分配新 ID。迁移后首次加载在锁内幂等索引旧绑定，缺事实标 `unknown`。`WorktreeRef{worktreeId,kind:pr|issue|url,url,normalizedKey,createdAt}`。只接受无凭据和敏感参数的 HTTPS，统一 host、默认端口、点段和末尾斜杠，移除 fragment，保留有意义查询。GitHub PR/Issue 解析到同一 repo ID、类型及编号，同地址以 url 加入也先归类。泛 URL 用规范地址摘要。重复添加返回原记录，删除仅解除本地引用，不改远端。
- `ps` 每项返回 `worktreeId,repo,branch,baseSha,matterIds,workers[],refs[],ports[],portDiagnostic?,dirty:clean|dirty|unknown,lastActiveAt,version`。只列授权的托管树，逐项报告缺权限或未知。`ports` 是 TCP LISTEN 快照，仅关联经 PID + 启动时间 + 受管进程树/Job 证明的进程，禁止根据端口、名字或 cwd 猜归属。Linux 限定该进程 fd socket inode 与同网络命名空间的 tcp/tcp6 交集；macOS 受限 `lsof -nP -a -p <已核验PID列表> -iTCP -sTCP:LISTEN -Fpn`；Windows 用受审安全依赖读取系统 TCP owner-PID 表。三端复核进程代次，禁止提权、端口扫描、shell 拼接、全机命令行采集与新增 unsafe。每次请求总预算 1500 ms，批量共享快照，有界输出、取消、超时杀掉并回收探针。无工具/无权限/超时/身份不清返回 `{ports:[],diagnostic:"unavailable|denied|timeout|unattributed"}` 中单一原因。空集不是释放证明。
- `cleanup preview` 只读返回 `previewId,expiresAt,targets[{worktreeId,version,head,decision,reasons[],ignoredFilesCount,willRemoveIgnoredFiles,suggestedPolicy?}]`。用宿主签名或不透明快照绑定主体、策略、分支 tip、dirty、基线、fence 与授权；5 分钟失效。`run` 在现有 common-dir 锁、权限及 Claim 下逐项重验，漂移返回冲突，按目标记录 removed/skipped/blocked/unknown 及分支保留原因。原操作重试沿 `WorktreeOperation` 恢复，部分完成不回报整批成功。
- 自动策略默认关闭。启用后以已核准范围、终态、保留期到点为触发，使用同一 preview/run，限干净、无新增提交、已停稳且无占用的托管树。主 checkout、受保护或目标分支、任一 checkout 在用分支、活跃/核验/未解围、未决 Git 操作、异常路径/符号链接、绑定或血统不明永远拒绝。脏树默认拒绝，只有 owner 明确 `--force`、逐项弃置确认、新幂等键且符合 ADR 144 全部条件才允许弃置。新增提交默认留分支。禁止隐式 stash/reset/merge/push、递归删目录或擦除历史。

## D5 · #406 需要你拍板

```text
DecisionGate {
  gate_id, matter_id, expected_matter_version, context_md,
  questions: [{question_id, prompt, options:[{id,label,recommended}], allow_free_text}],
  status: open | answered | superseded | cancelled,
  answers: [{question_id, option_id?, text?}], created_by_run_id?, version
}
```

- `ask_gate` 入参 `{workspaceId,version:1,operationId,matterId,revision,contextMd,questions}`。1–8 个问题，prompt 去空白后 1–140 个 Unicode 标量。每题 2–4 个 ID 唯一、标签可辨的选项，恰有一项推荐，默认允许自由文本。问题 ID 在门内唯一，推荐仅作提示。上下文限 4 KiB、答案每题限 2 KiB，拒绝秘密和控制字符，Markdown 只走安全静态渲染。宿主从已验证的发起身份派生 `created_by_run_id`。
- 在一个事务内验证事项 active 和 revision，旧 open 门先标 superseded 并加版本，再建新门，写 `decision_asked` 活动与 `needs_you` 协作事实，设置待决投影并将 Matter revision 从 r 变为 r+1。新门 `version=1,expected_matter_version=r+1`。冲突整笔回滚。门表为答案和状态单源，Matter 文档只留必要索引/兼容标识，主聊天卡片只存 `workspaceId,matterId,gateId`，列表和详情从相同投影读取 `openGate?`。旧卡只能回读历史或显示“已更新”。取消事项同事务取消 open 门，交付有未答门时拒绝，重开不复活旧门。
- `answer_gate` 入参 `{workspaceId,version:1,operationId,matterId,gateId,expectedVersion,expectedMatterVersion,answers}`。按 D1 查重后验证 owner、当前门 open、门版本、Matter revision 和门的 expectedMatterVersion 四者关系。全题各答一次，选项 ID 与非空自由文本二选一，后者须允许。新门必须同时比较两个版本。无关活动使 Matter 版本前进时，同事务同步 open 门预期值并递增门版本，刷新后方可答；问题依据发生实质变化则 supersede 并要求重提。旧门、双提交或过期页面返回 `VERSION_CONFLICT{gateId,currentVersion,currentMatterVersion,status}`，保留本地输入并重读，不静默覆盖。
- 一次提交写 `answered`、答案、不可变用户回执、`decision_answered`、关联 `owner_reply` 与唯一 `decision_gate_answered` 唤醒，清除该门自己的阻塞并推进 Matter revision。提交后立即通知负责 Bot，主对话与右侧详情同步失效。接棒不改 Matter 级问题的归属，禁止向已失效 Worker 回灌。无论 Lead 使用哪种引擎均由同一续跑路径处理。
- 旧 `needsYouDecision/requestId/decisionRevision`、协作问询和已有五项答案沿旧 API，不强行缩成四项。互斥的旧通用问询尚未结算时拒绝创建新门并定位原问题，反向同理。确认审批、候选验收与 Gate 可独立展示，分别通过 `decideApproval`、原候选处置及 `answer_gate`，互不解锁，普通回答不能授予权限、改验收结论或合并代码。

### Desktop 冻结点

复用 `project-agent:matter` invoke，在 `MatterRequests`、主进程 `projectMatter` 白名单和 `project_io` 同批增加 `ask_gate / answer_gate`，`get` 扩展 `openGate,waitLinks,attention`。通知沿 `project-agent:matter-changed`，卡片进入原对话消息流后沿 `project-agent:conversation-changed`。等待、Worker、工作树和邮箱此轮由 CLI/MCP 操作，关联事实通过既有 Matter 详情、Bot 活动及 `bot-bus:changed` 投影。新增 Electron 通道数 **0**。禁止 renderer 传任意 RPC 名或新增直连 daemon。

主对话 `BotMessageList` 与 `MatterDetailView` 共用 `DecisionGateCard({gate,surface,busy,conflict,onAnswer,onFreeText,onRefresh})` 和同一个按 gateId 索引的提交控制器。单题可一键选择，多题逐题选择后整组提交。点自由回复或在已明确指向该门的输入框打字时，展示可取消的答复目标，绑定问题与两版本；不明确时只作普通消息，禁止按文本猜拍板。`peer matter answer <matter> --gate <gate> --expected-version N --expected-matter-version R --input -` 同一路径。答复不再发送第二条普通输入。失败可恢复、焦点回到原问题、键盘可操作，中英与 reduced-motion 同测。Frost v2 Paper / Obsidian 使用共享语义 token、图标和动效，卡留原生 Layer 1。主理人另发 1:1 视觉标准，本文不定色值、尺寸或动效曲线。实现时同步产品体验矩阵。

## D6 · #406 无主进行中事项

```text
eligible = matter.status == in_progress
        && waiting_on == none
        && active_or_verifying_runs == 0
        && armed_waits == 0
        && open_decision_gates == 0
        && elapsed_since_last_activity >= grace_window
```

以持有 workspace 写租约的宿主为唯一裁判。`waiting_on` 取结构化等待、审批、旧问询、协作阻塞和派生生命周期合并后的等待责任，候选验收或处置待确认归入等待方。计数涵盖已登记排队、准备、执行、收尾和核验中的有效代次，不靠心跳缺失推断为零。未知停机、未对账效果、事实源不可读或暂停时禁止自动派发并展示具体原因。等待或拍板刚结算已有在途唤醒时先让原唤醒收口。

1. 订阅 Matter 提交、Run 变化、等待和门变更。启动只重建未结候选及最近到期时钟，其他时候按变化的 matterId 重算，无每秒全表扫描。第一个缺少所有者的时刻建立 epoch。`last_activity` 取用户有效输入、实质进度、Run 结算、等待/拍板变更与本次失主时刻的最大值。缺时间先给完整宽限，默认 45 秒，可注入 Clock 和窗口。展示刷新、心跳、唤醒本身和审计不延长或重置。
2. 到点取转换锁并在 IMMEDIATE 事务内重读六项及 revision，CAS `pending → fired`，以 `(scope,matter_id,epoch)` 和 `(scope,matter_id,fired_revision)` 双重去重。写 `matter_orphaned_in_progress` 唯一意图并推进投影，活动用受支持的 `status_changed` 加结构化原因，不改五态。提交后唤醒一次主 Bot。投递前再次核验，若已接手则抑制并记原因。
3. 唤醒后已开始 Run、有实质性等待、明确改态或收到新的用户任务才关闭 epoch。普通回复、NO_REPLY、仅 revision 改变、重启、重复事件和时钟跳变均不能重建同一孤儿纪元。首轮没有处置或结果不明则 `attention={reason:"orphan_unhandled",needsAttention:true}`，提示“仍在进行，暂无执行者”，不伪报等待/完成，不自动重开模型回合。新 epoch 需真实接手后再次失主或明确的用户重新驱动，且必须有新 revision。

## D7 · 四路施工与验收

所有实现 PR 只向 `PeerAgent/rc-55-train`。#404 首先提交可编译合同、共用路由与 v5，独占索引与生成物。其余三路可按同一 fixture 并行开发。顺序 **#404 → #403 → #405 → #406** 仅约束合入和启用，#405 业务不依赖事件源，#406 必须读到 v6 活跃等待与 v7 未决围栏。不得在没有实现的候选暴露成功空集或模型工具。

| PR | 独占域（以下新增路径相对各 crate 的 src） | 公共接缝 |
|---|---|---|
| #404 | `peer-protocol/orchestration/` DTO、描述与金样，`peer-cli/control/` 全部命令、兼容与帮助，`peer-store/matter/control_ops.sql`，`peer-core-rpc/control/` 注册、授权与 mail/search，`peer-runtime/control_mcp/` 枚举、schema、scope，`peer-project-agent/runner/external_control.rs` 与 Context Source | 唯一编辑各 crate 根、`matter.rs` 迁移入口、`project_io.rs`、`server.rs`、共享投影挂点、CLI 补全和依赖锁文件。按 crate 为三个域各预留独立装配文件，缺席时版本不推进、方法不可用、投影隐藏。 |
| #403 | `peer-store/matter/event_waits.sql` 与 `matter/event_waits.rs`，`peer-project-agent/event_waits/`，`peer-core-rpc/control/waits/`，TS `event-wait.ts` 和 `MatterWaitLinks.tsx` | 仅接管 waits 装配槽。提供同事务活动等待查询、终态撤销和链接投影。 |
| #405 | `peer-store/matter/worktree_fences.sql` 与 `matter/worktree_fences.rs`，`peer-project-agent/worktree/workbench/`、`supervisor/worker_fence.rs`、`supervisor/worktree_lifecycle.rs`、`supervisor/external_worker.rs`，`peer-core-rpc/control/workbench/` | 仅接管 workbench 装配槽，负责旧停止、接棒、租约及清理入口的统一防护。 |
| #406 | `peer-store/matter/decision_gates.sql` 与 `matter/decision_gates.rs`，`peer-project-agent/matter/decision_gate.rs`、`matter/orphan.rs`，`peer-core-rpc/control/gates/`，`packages/protocol/src/project-matter.ts`、`decision-gate.ts`、Desktop 卡片、详情、输入与桥白名单 | 仅接管 gates 装配槽并在详情挂载 #403 的 Links。使用同事务读口，不再次维护 Wait 或 Worker 状态。 |

共享文件只由 #404 一次性接入静态路由、能力投影与迁移序列。各槽按域分文件，Store 挂迁移和事务读写，Project Agent 挂业务与投影，RPC 挂 handler 和调度，禁止动态加载任意路径。候选仅装配连续前缀，跳号在 CI 拒绝。并行分支基于 #404 合同提交，独立域测试直接建隔离 fixture，集成前按前序实际 squash SHA 重放和全量重测。冻结后若增删接口，先改本文与金样，由唯一文件所有者更新注册，禁止各路复制枚举。

| 硬门 | 在隔离数据中必须观察到的结果 |
|---|---|
| 160-G01 | v0–4、每个中间版本、新库、只读、未来版本、并发升级及中途断电。逐表/索引/外键/旧行/摘要核查，旧 episode 与未知 Claim 不丢。 |
| 160-G02 | 真 daemon 跑全部叶命令与双向 schema 快照，覆盖别名、TTY、无 daemon、坏 token、越权/撤权、跨域、未知字段、六种退出码、同键冲突和超时后重试。内置与外部同角色逐项比对授权、结果及 Evidence。 |
| 160-G03 | 双源错仓/同名 Run、旧 head、CI 部分失败和重挂、恶意重放/超限、无订阅、PID 复用、截止与取消竞态。入库前后及唤醒确认前后断电，终态一条、逻辑唤醒至多一次，正常命中及过期各一次。无事件时 probe 与模型调用均为零。 |
| 160-G04 | 真受管临时 Git 多仓及子进程验证整树回收、未知拒写、旧 token、晚到回调、重启保护、端口降级和总超时。主树/受保护/脏树/漂移/未知/联接路径均有拒绝断言，清理中断按原 ID 恢复。 |
| 160-G05 | 双窗口 + CLI 并发选项/自由输入只有一份答案与一次续跑，替换和取消无旧按钮。审批与候选处置不串门。假钟 44,999/45,000 ms、各保护条件、两宿主接力、无处置、重启及新 epoch，分别断言唤醒 0/1 次。 |
| 160-G06 | 子 PR 执行受影响 Rust fmt、clippy、测试、零新增 unsafe、协议与桌面测试、`pnpm ipc:check`、`pnpm architecture:check`、`pnpm ui:check`，真 Electron 两主题和 DOM/计算样式对照。列车唯一汇总 PR 在同一文件树过 macOS、Ubuntu、Windows MSVC 全量 L2、`qa:product:capture`、ADR 154 五道真包门和[主人实机验收](../../playbook/release-process.md)。源码核对不代表这些门已通过。 |

## 附录 A · 基线实证

以下路径前缀 `S=crates/peer-store/src/`、`P=crates/peer-project-agent/src/`、`R=crates/peer-core-rpc/src/`、`C=crates/peer-cli/src/`、`Q=crates/peer-protocol/src/`、`H=crates/peer-runtime/src/`、`E=apps/desktop/electron/`、`U=apps/desktop/renderer/src/project-agent/`。行号取自页头固定提交。

### 数据与宿主

| 位置 | 已核实的行为 |
|---|---|
| `S/matter.rs:26–27,55,88,199–225,282–329,354–363,1028–1067` | `MatterStore` 的 `SCHEMA_VERSION=4`。v1 schema、v2 dossier、v3 collaboration_bus、v4 `matter_run_leases.follow_up_epoch`。`MatterVersions{revision,brief_revision}`、`MatterWrite::verify` 与条件替换。`version:1` 是 RPC 协议。 |
| `S/matter/schema.sql:5–41,53–109`，`S/matter/collaboration_bus.sql:1–43`，`S/matter/collaboration.rs:269–292,367–433,900–917` | `matters.document` 生成列、`matter_runs`、活动种类 CHECK、操作指纹、outbox 与活动的复合外键。协作事件有独立序号、artifact 与 Run fencing token，TTL 60000 ms。 |
| `Q/project_matter.rs:123–156,274–303,354–425`，`P/matter.rs:241–290,305–334,457,1034–1125,1234–1331`，`P/matter/projection.rs:208–269,679–761` | `MatterService` 持久状态 pending/in_progress/waiting/delivered/cancelled。`MatterLifecycleState` 投影 queued/working/waiting_input/in_review/done/cancelled。`DecisionDraft` 单问题，`Answer` 可用 decisionRevision。`MatterExternalLinkKind` 已有 Wait。 |
| `P/matter/ledger.rs:8–94,100–151,214–227,313`，`P/matter/pull_requests.rs:89–123,162–191` | set_waiting、link_external、close 检查，外链必需 HTTP(S) 并拒敏感参数。已有 PR 证据复核，不能凭一条 URL 推导持续订阅。 |
| `P/matter/host.rs:231–258,1024–1087,1141,1309,1402–1455`，`P/objectives/watches.rs:1–2,90–101`，`P/inbox.rs:265,343–389,644` | `wake_matter_thread` 与提交回执对账。`WakeKind` 现含 pr_ci_watch、timer、objective_watch、user_decision、host_approval、worker_coordination、external；旧 PR 来源走 Objective，入口接 timer 与 objective_signal。`ProjectInbox::append` 按 eventId 去重。 |
| `S/routine.rs:14–18,45–54,122–168`，`P/routines.rs:47,557`，`R/project_host/routines.rs:146–201` | `RoutineStore` 的 `routines/routines.sqlite` 写者版本 2，表 routine/run/operation/settings。`RoutineService::claim_due`、claim_queued、recover、Notify + sleep。 |
| `S/bot_bus_store.rs:124–125,161–210`，`S/bot_bus_store/lifecycle.rs:160–200`，`Q/bot_bus.rs:52–57,216–220`，`P/bot_bus/mod.rs:38–45,72–75,115`，`P/bot_bus/mail.rs:168,216,240,284,294`，`R/project_host/bot_bus.rs:73–111` | `bot-bus.sqlite` v2。`EnvelopeKind` 为 DirectMail/Broadcast/LeaseSystemNotice，`MailKind` 为 Question/Handoff/Reply/Status，Status 静默。`BotBus` 取目标并通知 `bus.event / lease.changed`。邮件桶容量 10、每 3 秒补一枚，唤醒广播容量 2、每 600 秒补一枚且间隔至少 15 秒，双向 6 轮/60 秒防环。 |
| `P/worktree.rs:35–42,422,512–551,873`，`P/worktree/lifecycle.rs:126,160,445–508`，`P/supervisor/worktree_lifecycle.rs:29,75–172,380,519–563,789–858` | `WorktreeHandle`、`GoalWorktreeAdapter` 复核 Git 登记、deliveryBinding、公共目录锁，`WorktreeOperation` 处理合回、弃置、清理、恢复。 |
| `P/supervisor.rs:691,4993–5054,5498–5520,5721–5758`，`P/supervisor/external_worker.rs:654–683,698–766,802–810`，`P/supervisor/runtime_identity.rs:299–300,347–376` | `SessionSupervisor` 区分结算、取消与执行代次。控制分支能写 cancelled/completed，`retain_external_unknown` 检查代际后保留 awaiting_outcome，不能将前者当进程证明。 |
| `P/matter/execution.rs:400–424,689`，`P/matter/primitives.rs:133–138,243,399,675,922,1105`，`P/matter/candidate_review.rs:92,212,265,402`，`P/watchdog.rs:276,467` | 受监督 Run 并发检查、五原语与交接、候选处置投影及回执。裸 matter_dispatch 拒绝 worktree。旧 assess_stall 评估会话进展。 |

### RPC、安全与工具

- `R/server.rs:90–108,532–540,880–895,1089–1118,1229–1233,1472–1511,1550–1752,1757–1784`、`R/project_io.rs:27–235`。初始化域 core、classic.chat/goal/conversations/usage/skills/mcp/llm、routine、group.chat、project.memory/objectives/profile/access/bot/matter。真实路由还含 classic.permission/access、project.session、workspace、vault、page 相关方法、bus、lease、runtime、usage、remoteAccess、sandbox 等，以分派表为准。daemon 启动 Bus/Group/Routine；`RpcPeer::notify` 推送，`R/project_host.rs:679,1331–1373` 发 Matter 变更、按 workspace 合并唤醒。
- `R/daemon.rs:26–55,81–153,317–348`、`R/client.rs:35–59,235–294,346–369`、`R/protocol.rs:5–8`、`R/transport.rs:11–12`。`DaemonDescriptor` 从 `core-daemon.json` 发现 Unix socket 或 Windows named pipe，Unix 描述符 0600，`core.initialize` 校验实例 authToken。stdio 使用自己的 reader/writer。协议 1，帧 64 MiB，外部能力 128，待处理反向调用 256，写队列 512、写超时 30 秒。`R/project_io.rs:262–265,290–316` 三通道并发 8/6/4、准入容量 32/32/64、按 workspace 串行写。这些是容量限制，不能当作全域 QPS 限流。
- `R/project_matter.rs:73–113,134–163,209–236,278–370` 与 `R/project_io.rs:142–159,192–235`。`project.matter.` 下现有 `list,get,read_artifact,events,resolve_deliverable,export_markdown,create,update,comment,request_revision,answer_decision,reopen,cancel,set_waiting,link_external,close_preview,handoff_runtime_preview,close,force_close,handoff_runtime,claim_session`。校验 active workspace、拒绝自报 role/actorKind、写租约、提交后刷新。`project.bot.listSessions/getSession/search/cancelSession/resumeSession/verifySession/requestClaimClosure` 见 `R/project_io.rs:75,104–107`、`R/server.rs:1724–1735`。`R/bot_bus_rpc.rs:26–105` 仅有 `bus.trace/message/delivery/set_mute` 和 `lease.list/force_release`，`R/routines.rs:14–75` 包括 `routine.list/get_run/runs/create/update/toggle/delete/create_compatibility/update_compatibility/run_now/cancel/set_runtime_paused/cutover_legacy`。
- `Q/store.rs:25–32`、`H/session_host/authority.rs:43,154`、`H/harness/permissions.rs:69` 是 BotAccessPolicy 权威与映射。`H/control_mcp/mod.rs:14,35–54,158,222–232` 的 `McpScopeSpec`、`PeerControlMcpServer::revoke_scope` 与 `H/control_mcp/tools.rs:15–108,387,765–797` 的 `ControlTool/ControlCall` 约束外部调用。`P/runner/external_control.rs:69–118,260–285,395–430,830` 是 `ExternalControlProvider`。`P/matter/tools.rs:63,215,375`、`P/bot_bus/tools.rs:3–25` 是内置投影入口。
- 现有 18 个 MCP wire name 为 `workspace_read, memory_read, memory_propose, matter_update, inter_bot_mail, browser_use, routine_manage, global_bots_list, global_bot_inspect, global_bot_create, matter_list, matter_read, matter_dispatch, matter_post, matter_submit, matter_cancel, matter_resolve, matter_handoff_run`。实际可见集取角色和 scope 交集，`inter_bot_mail` 现拒绝 Reply。

### CLI 与桌面

- `C/lib.rs:29,108–194,214–278,297–334`、`C/root-help.txt:1–34`、`C/shell_args.rs:8–82`、`C/daemon_pair.rs:8–16`。顶层默认/global/classic、bots（session show/decide、memory-policy）、update、sessions list/resume/delete、models auth/logout/status/reconcile/catalog、doctor、completions bash/zsh/fish、export、exec、acp、core --stdio/--daemon/status/stop、daemon pair/devices/revoke、result、result-cleanup-receipt、recover、mcp auth/refresh、version/help。内部维护开关另列于解析器。
- `C/workspace/mod.rs:38–86` 及同目录 `C/workspace/browser.rs:3–19`、`C/workspace/group.rs:3–33`、`C/workspace/page.rs:2–29`、`C/workspace/routine.rs:3–20`、`C/workspace/vault.rs:2–29`。browser status/sessions/profiles/create-profile/select-profile/delete-profile/discover/attach/detach/revoke；group list/create/get/update/archive/window/send/cancel/new-conversation；page list/get/create/update/revisions/pin/archive；routine list/create/update/toggle/run-now/runs/delete/cutover-legacy；vault summary、global-rules get/set、templates list/get/set/delete、rules list/update/revoke；skills/skill save-from-prompt。
- `C/bots/matter.rs:153–163,225–334` 已支持 matter、bot matter、bots matter 的 list/show/comment/send/answer/open/report/diff/events。`C/workspace_rpc.rs:12–46` 通过 DaemonClient，常规超时 10 秒；`C/core_rpc.rs:39,49–75` 是两种宿主入口。`--json` 按命令解析。`Q/lib.rs:119–129` 的旧 3/4/5 分别 Auth/Cancelled/MaxTurns，`C/main.rs:30–41` 直接转退出码。
- `packages/protocol/src/project-matter.ts:30–36,202–214,238–239,309–381` 定义 MatterDecision、MatterDetail、MatterRequests 和 CAS。`E/preload/preload.source.cjs:390,456–459` → `E/main/ipc/register-project-agent-ipc.mjs:105` → `E/main/project-agent/project-agent-application-service.mjs:431–435` → `E/main/classic-core-bridge.mjs:1412–1424`，反向变更见 `383–387`，routine 见 `374,1540–1552`。
- `E/ipc/channels.mjs:90–113,284–340,482–483,511–523`。相关 invoke 为 `project-agent:matter, persistent-workspace, submit-input, decide-approval, submit-coordination-decision, list-sessions, get-session, cancel-session, resume-session, verify-session, request-claim-closure, search, read-git-status, git-overview, git-branches, git-switch-branch, git-create-branch, git-set-default-base`（同前缀），`bot-bus:list/force-release/set-mute/trace/message/delivery`、`automations:bootstrap/create/get/list/proposal:act/run-now/runs:cancel/runs:get/runs:list/runs:retry/runtime:set-paused/update`。事件 `project-agent:changed/matter-changed/conversation-changed/activity/routine-changed`、`bot-bus:changed`、`automations:changed/open-run`。
- `U/BotListShell.tsx:1124,1196`、`U/workspace/MatterSplit.tsx:104`、`U/conversation/BotConversation.tsx:360,453` 分接 MatterDetailView、TaskWorkspaceView、BotWorkPanel 与 DirectToolApprovalCards。`U/matter/MatterDetailView.tsx:184,353–370`、`U/matter/MatterLedgerDecision.tsx:5–28,43–52` 为旧拍板和详情，`U/conversation/BotMessageList.tsx:293` 与 `U/matter/MatterCandidateReviewCard.tsx:6` 为候选卡。`apps/desktop/renderer/src/automations/AutomationCenter.tsx:41,143–144,181–199` 走原自动化 API。
- `apps/desktop/package.json:22–23`、`apps/desktop/scripts/sync-ipc-catalog.mjs:42–121` 检查 catalog、preload 源、生成物、注册及 runtime-manifest。`scripts/check-architecture-governance.mjs:107,681–723` 检查 renderer IPC 和主进程启动边界。`.github/workflows/ci.yml:91–109,142–244,273–348`、`.github/workflows/ci-platform.yml:61–78,240–248,330–355` 为三端门禁来源。

## 2026-12-12 · Item #433 · rc.55 契约对齐

- D2 的本地受信来源只从 `$PEER_AGENT_HOME/project-runtime/webhook-sources.json` 加载。Unix 要求当前有效用户持有的单链接普通文件、模式 `0600`，拒绝符号链接，仅监听 `127.0.0.1` 环回。Windows 无此受信入口时关闭来源（fail-closed）。禁止从请求指定路径、凭据或监听地址。
- D4 的 `worktree cleanup preview` 在每个 `targets[]` 同时给出目录决策及分支预期。存在任务提交时 `branchWillBeRetained=true`、`branchReason="branch_has_commits"`，否则为 `false` 和 `null`。保留分支只在提交已合入或交付后允许移除干净目录。执行时仍复核身份、版本、HEAD、占用、写入与停机围栏，遵守 G04。
- D3 控制命令失败保留 `details.causeCode`。状态冲突不能按内部异常退出。

| 原因或结果 | 对外 code | 退出码 |
|---|---|---|
| 成功 | 成功信封 | 0 |
| 参数或选择器错误 | `INVALID_INPUT` / `AMBIGUOUS_SELECTOR` | 2 |
| `REVISION_CONFLICT` / `NO_ACTIVE_EXECUTION` / `MATTER_CLOSED` | `VERSION_CONFLICT` | 3 |
| 幂等冲突、围栏、已终结 | `IDEMPOTENCY_CONFLICT` / `WORKTREE_FENCED` / `ALREADY_TERMINAL` | 3 |
| `LEASE_HELD_BY_OTHER` / `PERMISSION_DENIED` | `PERMISSION_DENIED` | 4 |
| daemon 缺失、不可用、超时 | `DAEMON_REQUIRED` / `DAEMON_UNAVAILABLE` / `RPC_TIMEOUT` | 5 |
| 其他错误 | 对应稳定码，未知异常归入 `INTERNAL` | 1 |

## Item #439 · Round 27 控制面收口

- Round 27 的 Matter Lead 编排清单由 22 扩至 24（直接用户请求另含 matter_create，早期工具单独计算），新增 Lead 专用目录和发信两项，放在 ADR 145 共享前缀之后。实际挂载数依角色、Matter 上下文和权限过滤，不能以固定总数截断其它工具。协议层按 wire name 提供唯一工具输入 Schema，供 Native、HTTP MCP 与 agent-context 命令的 mcpInputSchema 共用。CLI 的 inputSchema 专指 stdin JSON。受限字段枚举及计时、Matter 版本、回执 ETA 等条件约束随工具发布。
- owner 的 CLI 仍可用原有 status 和 replyDeadlineMs。`mail_send` 必填 to_bot_id、kind（question 或 handoff）、subject、body，可选 idempotency_key、matter_id、reply_to。仅投递，回复沿原投递。遵守 ADR 151 D6，保留既有 inter_bot_mail 兼容面。
- `project_search` 的版本化结果使用 items 分页，已发布的 v1 resultSchema 要求保留 hits，因此仅在分页后将同页 items 完整镜像到 hits，保留授权的会话命中和目录匹配。单项目文件匹配经已有文件搜索 Provider 和读取授权，返回相对路径、行号和文本片段。跨项目聚合不扩展文件读取。
- `worktree_cleanup_preview` 每次绑定一树。默认 safe，strict_no_ignored 额外拒绝忽略文件，且仅在切换策略可以解锁时提示 suggestedPolicy。已合入、已交付或已明确放弃且安全的树可清理忽略产物，透明返回 ignoredFilesCount 和 willRemoveIgnoredFiles。非忽略未跟踪文件、已跟踪脏改、未交付且未合入的提交、活动占用、未知状态、身份漂移均阻断默认执行。目录删除前重验 git 状态、版本、授权、Claim、围栏、忽略清单，不能由模型自授 force。show、list、ps 和 preview 同源读取 HEAD，detached 只读可见，物理缺失才取交付记录。

### Item #449 · 2026-12-13 · Round 28 后控制面修订

以 rc.55 代码基线 bd85f2a3 为准，替代 Round 27 工具计数与单项目搜索条款。Matter Lead 编排项从 24 增至 30，直接用户请求另含 matter_create。早期工具仍单独计数。新增六项只追加在 ADR 145 共享前缀之后，Worker 直接调用返回 FORBIDDEN。Native、外部 MCP 和 CLI agent-context 共用协议 Schema，Core 绑定主体、授权、执行并保留回执。单次响应不超过 48 KiB，禁止回读工具泄露。Matter SQLite 保持 v8，邮件关联授权与多审屏障另案。

| MCP | CLI | 契约 |
| --- | --- | --- |
| matter_spec_write | matter spec-write | 按 ADR 159 在写租约下修订，支持 expected_revision 与 operation_id |
| worktree_handoff_resolve | worktree handoff-resolve | matter_id、action、可选 operation_id，按下文收口 |
| host_lease_request / host_lease_release / host_lease_status | host lease request / release / status | 复用 ADR 151 的持有者与 fencing |
| bus_broadcast | bus broadcast | 复用 ADR 151 的筛选、来源与速率限制 |

project_search 的 scope 默认为 all。conversations 仅查授权对话，文件统计为零。files 仅查已授权工作区文件。all 保留两域，收集触顶只停止枚举并检索已收集子集。回传 scope、filesScanned、filesTruncated、fileCollectionLimit。忽略重目录、Git 忽略项和受保护路径，仍逐批复核读取准入。items 与 hits 镜像同页，游标绑定检索域。保留原 CLI 跨项目目录查询的授权范围。

worktree_show 投影 handoff 的 status、targetBranch、baseBranch、branchMismatch、alreadyLanded、reasonCode、availableActions。recheck 重读事实，merge_to_base_branch 只经已有隔离临时工作树，publish_branch_for_pr 仅非强推 PeerAgent/task/* 至通过校验的 remote，mark_already_landed 记 closed_external。仅最后一项可显式选择 cleanup_worktree，默认关闭，沿用源码脏保护。动作须通过原有授权、Claim 与卡片状态检查。禁止向前台入队及唤醒模型。
