# ADR 163 · 方案 B · 单逻辑主会话、单一 SQLite 任务真值与轻量 Worker 邮箱

创建时间：2026-12-16
最后更新：2026-12-17（Item #530 `e9589` 补充指向 Accepted ADR 164 演进交叉引用；同日早先 Item #530 `e9525` 修订 §6、§5.2 与 §9.1，落地子任务核验第一性原理大减法；同日 Round 54 修订 §3.1、§8.1、§8.3 与 §9，补充真实 v9 存量迁移、前向重迁与运行态校验）
决策日期：2026-12-16（Item #530，`e8959`）
状态：Accepted（A 级，Item #530，2026-12-16 主人拍板冻结三项产品边界与 1:1 Frost v2 交互原型；Wave 1–5 代码实施、迁移演练与发布验收另记）

**Supersedes（部分替代）**　即日起替代下表列明的旧机制，未列条款继续有效。在线替换随 Wave 4 唯一原子切流落地，历史记录按当时契约解释。

|原决定|已替代的旧机制|完整保留|
|---|---|---|
|[ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md)|D2、Item #387/#523 的隐藏 matter_thread 收尾证明、root/handoff/M 链补投与 JSONL 相邻扫描|六态视图、文件化 spec.md/report.md、宿主 diff、五引擎平权、先交付另行合入、NO_REPLY 禁冒名、同代回执唯一与四维独立|
|[ADR 160](./160-autonomous-orchestration-waits-cli-worktree-workbench-and-decision-gates.md)|D1、D5–D6 仅凭 user_version 判断数据进度及绑定事项的 wake_matter_thread、提交扫描|连续升库、事件驱动一次性 Wait、无 Matter 等待、peer CLI --json、abandon 停止围栏、托管 Worktree、decision_gates 和无主检测|
|[ADR 161](./161-ten-year-storage-fail-open-accounting-layered-verification-and-immutable-contracts.md)|D2–D4、D6 实现中从 goal-plans 推结果修订、从隔离方式推代码门禁，以及对调研/条件修复强加 JSON 清单与主仓脏树拦截、默认全量独立 L2 核验的口径|记账 Fail-Open、冷热分段 JSONL O(1) 尾读、不可变 ExecutionContract、Validate-Before-Cancel、外部引擎双重交付、L1/L2 正交四态建模与显式 opt-in 审阅、非破坏性主轮自修|
|[ADR 162](./162-quiet-orchestration-rail-silent-turns-and-inline-entity-links.md)|D1、D3–D5 与 Item #523 的保留 M 前提、物理尾段订阅资格、隐藏线程深链和前端猜配去重|四源静默编排轨、静默轮审计、守望钉选、分页、迟到丢弃、实体深链、底部单行「需要你 … 打开」与 Frost v2 工艺|

> **向上演进交叉引用（2026-12-17，Item #530 `e9589`）**：本篇解决底层单逻辑主聊 `L`、单一 SQLite 任务真值内核（`matters.sqlite` v10）与轻量 Worker 邮箱的大减法收敛；[ADR 164](./164-general-purpose-task-domain-single-presentation-and-chronological-timeline.md)（Accepted，经主人正式拍板批准）在**严守本篇 `v10/schema.sql` 零字节改动、零用户重迁**与十条硬不变量前提下，向上完成 7 层第一性原理闭环架构（L1–L7）、四正交通用任务域、五引擎平权与客观证据（含 Wave E1 外部 4 引擎 `ClassicStreamRegistry` 逐字流式与 `reattach`）、`MatterPresentationV1` 全端 12 表面单一投影真相源以及主聊自然时间轴的顶层架构闭环（`v0.1.0-rc.55` 一次性纳入 Wave A–D + E1，Wave B 吸收取代 `Peer-Agent#764`）。本篇 §9.2「本地先测、定版再 CI」放行纪律继续适用于合并后的完整候选树。

## 1 · Round 45–52 的结构性问题与业界对标

依据 Round 52 实机离线审计证据与 Peer-Agent `61a88f0f070ae28e557281fde07f3c527b00fc4d` 源码审计。以下区分持久化事实与代码推断。后文 P、S、C、T 分别指 crates 下 peer-project-agent、peer-store、peer-core-rpc、peer-runtime 的 src，D、E 分别指 apps/desktop 下 renderer/src/project-agent、electron/main。

1. **四套地址。** root 表示注册归属，handoff 尾段 H 处理当前输入，隐藏线程 M（matter_thread）持有编排，Worker 另有执行会话。H 调 `get_verification_detail` 有 Grant 和 Evidence，仍因不等于 M 得到 `out_of_scope`。CardView 重试后读 root，因缺席而撤掉 H 的失败卡，可留下空头像和详情。这条渲染路径由源码推断，未捕获当帧。
2. **五处等待状态。** coordination-v2 journal、读模型、goal-plans、matter_runs、matters.waiting 分别记录同一过程。维护写也会触发业务转换。#58 活动 18 已结算，19 留下收尾引用，outbox #246 已入 H。随后 `auto_gc` 改 `plan.updatedAt`，结果版本回退取此时钟，活动 20 和 outbox #247 再次结算，执行终点和核验修订未变。静默轨优先拼 phase，出现误导性的 `peer · completed`。
3. **十二次跨介质交接。** 含提问、拍板的路径依次经 H、Matter、计划、Worker、journal、读模型、计划、主聊、Matter、结算事务、M、H。P/matter/host/verification.rs 有 14 处 `return Ok(None)`，路由失败可被误标为已替代。#247 三次 `MODEL_UNAVAILABLE` 均无 turn，前台另有准备失败。只能定位到准备层，无法据此判定 helper、钥匙串或供应商故障。
4. **权限、隔离、交付捆绑。** #57 的一条取消记录和 #58 两代均有 `no_code_changes`。可写工作树令无改动调查也被补丁门禁挡住，重复派发同一契约无法解围。#57 的 24 条 epoch 不能一概归因于此。

### SOTA 对标矩阵

|参照与可借鉴机制|Peer 取舍及反例|
|---|---|
|[OpenAI Codex codex-rs App Server](https://github.com/openai/codex/tree/main/codex-rs/app-server) 的 thread 与 turn|持久主地址与有限执行轮分开，换段、重试均不换主地址。|
|[Anthropic Claude Code 团队](https://code.claude.com/docs/en/agent-teams) 的独立上下文与邮箱（AgentTool + SendMessage）|吸取两点教训。恢复主会话不能假定队友已恢复，须核租约和进程。消息送达不能证明任务完成，须独立结算并对账。|
|[OpenCode 的 opencode.db 迁移问题](https://github.com/anomalyco/opencode/issues/13654)|采用 SQLite 单一任务真值，独立记录导入进度。库文件存在不能证明迁完，独立标记是该案例的改进建议。|
|[LangGraph 持久执行](https://docs.langchain.com/oss/python/langgraph/durable-execution) 与 [OpenHands 轨迹](https://docs.openhands.dev/api-reference/get-trajectory)|借鉴检查点与可回放事件。Peer 以 ACID 状态机和幂等 Outbox 实现，不假设上游具备跨介质原子提交。|

## 2 · 十条硬不变量（Hard Invariants）

1. 每个 workspace 和注册 Bot 唯一可写逻辑主聊 L，换段、换引擎不改变 L。
2. 新建、补建、唤醒、续写 M 次数均为零，历史 M 仅由 legacy_archive 定位。
3. 每次 Task-Scoped Orchestration Turn 冻结任务身份、授权与上下文。外部引擎一次一会话，前台原生会话复用次数为零。
4. 任务命令只经 matters.sqlite v10 宿主写入口。触发器冻结身份，Authorizer 拒绝维护连接写业务。
5. 每 run 至多一个不可变 result_id。执行、核验、收尾、主聊落盘、阅读五维独立，维护不能生成新代。
6. worker_mailbox 每问题至多一答，每 run 至多一次 settled。连续无进展 3 轮或总计 6 轮后拦截下一次自主重派。
7. turn_attempts 逐次留痕，失败持有脱敏 FailureV1。签名包中 peer-credential-helper 同胞验证失败即拒绝取钥。
8. timeline_outbox 以确定性 SHA256 消息 ID 对账，崩溃重启后每锚至多一条可见回执。
9. 宿主仅一个到期调度器，空队列零轮询，空闲单核 CPU 目标 < 0.2%。
10. 四面只消费同版投影。delivery_contract 与能力、隔离正交，同一输入在五引擎适用同一门禁。

## 3 · 单一逻辑主会话与 Task-Scoped Orchestration Turn

### 3.1 logical_conversation_id 与 conversation_segments

宿主为稳定 workspace + Bot 注册 ID 分配随机 L，删除重建 Bot 不复用。缺稳定 Bot 身份先在迁移映射中分配并绑定受信注册记录，不能拿标题或路径推。root、各 H 按受信边和段 manifest 排序，旧段封存，新写段只持 L 与递增 segment_no。切段锁住该 L 的追加器，封存、同步 manifest、CAS 更新唯一 active；恢复按段哈希及序号核验，分叉停写。换模型只换前台 native session generation，换段不换 L。旧 ID 仅精确读原历史或经兼容入口验证当前主聊后转 L，历史查询不得自动获得最新数据。M 永远只由 legacy_archive 通过已验证 workspace、Bot、Matter、message 定位，不启动、不修复、不恢复输入。旧点击若缺源显示“历史原文不可用”，保留引用和摘要。

迁移时，宿主根据注册记录、直聊类型、来源绑定与物理段校验结果，逐段验证旧独立直聊 `sibling` 与主链属于同一 `(workspace_id, bot_id)`。仅验证通过的独立直聊与 root/H 历史按 §8.1 合并，统一按 `(message_created_at_utc_ms, source_legacy_conversation_id, original_ordinal)` 升序写入 L 的历史索引。切流后只有一个逻辑主聊，旧地址仅用于定位，新增消息继续按 L 的提交序追加。

隐藏 `matter_thread`（M）、`worker`、`group_chat`、detached、跨项目或跨 Bot 的段一律排除。M 只进只读 `legacy_archive`。归属无法证明、段损坏或排序依据不完整时隔离为 `unknown`，禁止用标题、文件时间或跨文件导入顺序猜测。仅 §8.1 列明的 v9 内部记录可在已验证的同一物理段内继承时间。整段无显式时间戳、普通对话消息缺时间戳、JSON 损坏、缺 `id`、序号非单调或 `conversationId` 不匹配，均隔离为 `unknown`。

### 3.2 有界 Context Selector 与资源授权

**Task-Scoped Orchestration Turn** 是一次受租约的工作单元，不建会话、不写 M。认领 mailbox 的 question/settled 或已答 gate，冻结 workspace、Bot、L、Matter、brief_revision、run、session、epoch、attempt、result（若有）、mail seq、writer generation、runtime identity、权限版本。按同一 SQLite 读快照构造清单，按摘要校验外部内容，提交前再验版本。先取该问题和未完成事实、brief 与验收标准，再取 spec/report 的授权片段、VerificationV2、绑定的 Evidence 引用、该 run 有界问答，最后最多一份与任务相关的主聊摘要。同优先级按稳定 seq、实体 ID 排序。预算保留输出 25%，历史问答最多 8 对，摘要至多 1k tokens，超限按逆序截断并保留哈希和可重取游标。关键材料缺失返回 context_incomplete，不假判通过。System Context Source 只放宿主规则与工具投影；所有正文、文件、摘要、外部输出均按不可信事实准入。前台只加载被用户引用的任务及已公开结论。

Provider → Manifest → Runtime Projection → Tool Call → PermissionGrant → Evidence 不变。用宿主构造的作用域替换旧的 `M == current_thread` 判断。按 workspace + session + epoch + attempt 反查唯一 run，连接 Matter.owner_bot_id 和 L，验 active principal、grant 的 capability/资源/时效、撤销、BotAccessPolicy。前台显式查本 Bot 的 matter_read或 get_verification_detail 可读已授权历史，后台仅限冻结目标。answer_worker、emit_decision_gate 为语义操作，映射现有工具或受控命令，另验问题未答、当前代、claim、操作键和写授权。Worker 只见自己的任务资源，跨项目、跨 Bot、伪造父 ID、过期 epoch、无 grant 硬拒并留脱敏 Evidence，不泄漏对象存在性。授权失败、来源缺失、暂不可读、待迁移、已替代分型，只有明确 successor 可 supersede。

### 3.3 调度与外部引擎

每 Bot 保留一个前台执行位、一个隔离后台位。前台先持久排队并立即通知，独立取消令牌与模型准备预算；后台每 Matter 最多一轮，按最早到期、轮转 Bot/Matter、seq 防饿，三件并发任务只并行 Worker。单并发引擎在安全工具边界抢占后台，限制生成片长和准备超时，不能终止的外部效果移入待对账，不占前台队列锁。无法隔离或预留前台时暂停后台并显示受阻，不能承诺上游可用性。前台输入不等后台模型完成。共享写资源继续受 Claim 串行。结论完成后短事务 CAS 分配 L 内单调 seq，用户输入与可见输出按实际提交顺序、replyTo 排列，流式草稿用 attempt 归位，不预占永久缺口。回答 Worker 只写 mailbox；确需拍板、用户可见故障、最终结论才入时间轴。每结果一个 receipt 锚，先有 host 受阻事实时用同一锚的投影补结论，NO_REPLY 仅有宿主事实。拍板与同代回执共用展示锚，动作有独立 gate ID。

Peer Core 用独立上下文实例。Codex、Claude Code、ACP 各适配器及其余注册引擎一律用一次性新 native 会话，禁 resume 主 session，禁向前台 transcript 自动导入或让引擎直接发主聊。只接结构化候选并由宿主提交。保存请求关联和安全终态，未知效果先查证，隔离不支持则报能力不可用，禁止静默换引擎。Worker 继续独立逐字流、工具、授权目录、重连与执行租约，D/drawer/ReadOnlyConversationView.tsx:103 → C/classic.rs:621–629 → C/classic_streams.rs:419,519。任务摘要不能替代原流。

## 4 · matters.sqlite v10 单一事务内核

SQLite 是任务状态唯一写入点。JSONL 持有时间轴正文，宿主文件仓持有交付物，Evidence 保留授权与执行证据。读取投影不能推进业务。

### 4.1 共享库保留关系与非任务域隔离

S/matter.rs:26–57,150–178,203–272,279–386,425–459 为 MatterStore 的路径/请求读、连接、read、mutate、write 与 WAL/版本检查。版本 9，5–9 连续，busy_timeout 5 秒，foreign_keys 开，trusted_schema 关，写侧 secure_delete、WAL、IMMEDIATE 与版本复读。:958,1321,1344 是 outbox、link_run、enqueue。旧模型是 document + generated columns。下列 SQL 均在 S/matter/：

|文件与范围|事实和去向|
|---|---|
|schema.sql:1–52,53–75,76–110|号码、matters 与 status/delivery 索引、session owners、按 matter/session/follow_up_epoch 主键的 runs、active_runs、activities、idempotency、outbox/state、memory refs。维持号码和历史，换主表和 run，拆出资源，撤旧任务 wake|
|collaboration_bus.sql:1–43，dossier.sql:3|events/reply、artifacts、run leases、activity admissions。保留用户事件、版本化文件和执行围栏，问答正文只存 mailbox，旧 event 做引用|
|control_ops.sql:1，event_waits.sql:1–43|控制幂等、event_waits 的 due/matter/source、wait_deliveries、bot_wait_outbox/pending 保留|
|worktree_fences.sql:1–37，decision_gates.sql:1–34|managed_worktrees、refs、worker_fences/tree/run 与租约触发器、decision_gates 单开及历史、orphan_epochs 单代与 due 保留|
|execution.sql:1–17，S/matter.rs:269–271|successors、dispatch_slots、reply_repairs、delivery_candidates、contracts，及等待和活动时钟。保留先检后切、候选、契约，修复转有界 attempt，不再推断新结果|

|域和直接消费者（按绑定关系分流）|Matter 退役点|保留域与接口|
|---|---|---|
|S/coordination/write.rs:244–254, S/coordination/read_model.rs:27，P/supervisor/parent_coordination.rs:444–479,562–627,823,952,1188–1300|journal → 读库 → plan → waiting 双写、扫描、补 M、投递回推|非 Matter session 的协调、CLI/TUI 查询、恢复和擦除仍走原仓。P/coordination_recovery.rs:98–150，crates/peer-cli/src/bots/session.rs:16。coordination-v2 按注册 run 分类，关联不明隔离，禁止双投|
|P/supervisor.rs:1772,2999–3014，P/supervisor/verification.rs:46，P/supervisor/followup.rs:446,546，C/classic_goal.rs:17|绑定任务的 goal-plans 文件写、读改存、从 updatedAt 恢复状态|Classic goal、独立会话保留原 plan；任务 Worker 需要的运行参数由冻结 contract 和资源表生成只读执行快照，授权与工具目录检查继续用真实主体，禁止回写导出文件|
|P/inbox.rs:265,343–389,644，P/matter/host.rs:939，C/project_host.rs:1540–1550|已绑定 session_ended 不再二次结算；兼容迟到仅记收据|P/objectives/watches.rs:1–2,90–101，P/event_waits/recovery.rs:95–151,181–218 无 Matter event_waits 及外部事件保留。绑定等待的 CAS 终态同事务只生成一次 notice|
|P/bot_bus/mod.rs:197，P/bot_bus/mail.rs:5，C/project_host/bot_bus.rs:3，C/control/mail.rs:57–63，P/quiet_feed/sources.rs:283|零整库删除。任务内问答禁走跨 Bot mail。P/matter/execution.rs:549 引用 validate_tags 不等于投递|bot-bus.sqlite 继续跨 Bot 消息、路由、租约和收据，mail_inbox 与 ProjectInbox 分开。P/group_chat.rs:28–68,118–146 独立群事件和操作回放，routines/cron 由 P/routines.rs:789、P/routine_schedule.rs:119 保留调度与失败预算|
|P/supervisor/worktree_lifecycle/gc.rs:115–162, claims.rs:195–207（同目录），P/supervisor/worker_fence.rs:323|移除资源写对任务状态的影响|保留物理清理、引用、停止证明、未知占用保护。无任务计划照旧。事件驱动 watcher 不能被删成轮询|

### 4.2 STRICT 目标表契约

保留表 matter_session_owners 须有与子表同序的 UNIQUE(scope,session_id,matter_id)，并保证每个 scope/session 只属一个 Matter。每连接开启 foreign_keys，禁用 trusted_schema，要求支持内置 JSON 校验的 SQLite。以下为目标约束，实施时与保留表一起重建。

目标态建表片段，供 v10 rebuild 使用，非直接在 v9 同名表上 CREATE。沿用 scope 作为 workspace_id 的兼容键。保留表用原 DDL 重建受影响外键、索引、触发器，并回填同一事务内的关联。所有 ID 非空且宿主生成，时间 INTEGER 为 UTC 毫秒，RPC RFC3339，计数限制 JS 安全整数，JSON 另做协议验证。新增 run ID 是本次执行尝试的全局 ID，旧 run 标识经映射保留。scope 在子表从复合 FK 继承，不信任调用者传值。

```sql
CREATE TABLE schema_migrations(version INTEGER PRIMARY KEY, checksum TEXT NOT NULL, applied_at INTEGER NOT NULL) STRICT;
CREATE TABLE data_migration_markers(
 workspace_id TEXT NOT NULL, migration INTEGER NOT NULL, source TEXT NOT NULL,
 snapshot_id TEXT NOT NULL, cursor_json TEXT NOT NULL CHECK(json_valid(cursor_json)),
 digest TEXT NOT NULL, state TEXT NOT NULL CHECK(state IN ('copying','verified','active','quarantined')),
 revision INTEGER NOT NULL DEFAULT 1, updated_at INTEGER NOT NULL,
 PRIMARY KEY(workspace_id,migration,source)) STRICT;
CREATE TABLE legacy_map(
 workspace_id TEXT NOT NULL, kind TEXT NOT NULL, old_key TEXT NOT NULL,
 new_id TEXT, source_digest TEXT NOT NULL, proof_json TEXT NOT NULL CHECK(json_valid(proof_json)),
 disposition TEXT NOT NULL CHECK(disposition IN ('mapped','alias','unknown','archive')),
 PRIMARY KEY(workspace_id,kind,old_key)) STRICT;
CREATE INDEX legacy_reverse ON legacy_map(workspace_id,new_id,kind);
CREATE TABLE workspace_writer(
 workspace_id TEXT PRIMARY KEY, generation INTEGER NOT NULL CHECK(generation>0),
 owner TEXT NOT NULL, lease_until INTEGER NOT NULL, mode TEXT NOT NULL CHECK(mode IN ('paused','active')),
 projection_seq INTEGER NOT NULL DEFAULT 0) STRICT;
CREATE TABLE logical_conversations(
 logical_conversation_id TEXT PRIMARY KEY, workspace_id TEXT NOT NULL REFERENCES workspace_writer,
 bot_id TEXT NOT NULL, next_seq INTEGER NOT NULL DEFAULT 1 CHECK(next_seq>0),
 revision INTEGER NOT NULL DEFAULT 1, UNIQUE(workspace_id,bot_id),
 UNIQUE(workspace_id,bot_id,logical_conversation_id)) STRICT;
CREATE TABLE conversation_segments(
 logical_conversation_id TEXT NOT NULL REFERENCES logical_conversations, segment_no INTEGER NOT NULL CHECK(segment_no>=0),
 segment_id TEXT NOT NULL UNIQUE, legacy_conversation_id TEXT, manifest_ref TEXT NOT NULL,
 first_seq INTEGER NOT NULL, last_seq INTEGER, digest TEXT, revision INTEGER NOT NULL DEFAULT 1,
 state TEXT NOT NULL CHECK(state IN ('sealed','active','quarantined')),
 PRIMARY KEY(logical_conversation_id,segment_no), CHECK(last_seq IS NULL OR last_seq>=first_seq)) STRICT;
CREATE UNIQUE INDEX one_tail ON conversation_segments(logical_conversation_id) WHERE state='active';
CREATE INDEX segment_lookup ON conversation_segments(logical_conversation_id,legacy_conversation_id,segment_no);
CREATE TABLE matters(
 matter_id TEXT PRIMARY KEY, scope TEXT NOT NULL, owner_bot_id TEXT NOT NULL,
 logical_conversation_id TEXT NOT NULL, number INTEGER NOT NULL CHECK(number>0),
 brief_revision INTEGER NOT NULL CHECK(brief_revision>0), brief_json TEXT NOT NULL CHECK(json_valid(brief_json)),
 status TEXT NOT NULL CHECK(status IN ('pending','in_progress','waiting','delivered','cancelled')),
 delivery_contract TEXT NOT NULL CHECK(delivery_contract IN ('research_report','conditional_fix','code_patch')),
 retry_total INTEGER NOT NULL DEFAULT 0 CHECK(retry_total>=0), retry_idle INTEGER NOT NULL DEFAULT 0 CHECK(retry_idle>=0),
 revision INTEGER NOT NULL DEFAULT 1, changed_at INTEGER NOT NULL,
 created_at INTEGER NOT NULL, activity_seq INTEGER NOT NULL DEFAULT 0,
 waiting_json TEXT CHECK(json_valid(waiting_json)), delivery_json TEXT CHECK(json_valid(delivery_json)),
 cancel_json TEXT CHECK(json_valid(cancel_json)), active_run_id TEXT,
 CHECK((status='waiting')=(waiting_json IS NOT NULL)),
 CHECK(status!='delivered' OR delivery_json IS NOT NULL),
 FOREIGN KEY(matter_id,active_run_id) REFERENCES matter_runs(matter_id,run_id) DEFERRABLE INITIALLY DEFERRED,
 UNIQUE(scope,number), UNIQUE(scope,matter_id),
 FOREIGN KEY(scope,owner_bot_id,logical_conversation_id) REFERENCES logical_conversations(workspace_id,bot_id,logical_conversation_id)) STRICT;
CREATE INDEX matter_lane ON matters(scope,owner_bot_id,status,changed_at DESC,number DESC);
CREATE TABLE matter_runs(
 run_id TEXT PRIMARY KEY, scope TEXT NOT NULL, matter_id TEXT NOT NULL, brief_revision INTEGER NOT NULL,
 session_id TEXT NOT NULL, epoch INTEGER NOT NULL CHECK(epoch>=0), attempt_no INTEGER NOT NULL CHECK(attempt_no>0),
 execution_mode TEXT NOT NULL CHECK(execution_mode IN ('read_only','write')),
 isolation TEXT NOT NULL CHECK(isolation IN ('none','worktree')),
 delivery_contract TEXT NOT NULL CHECK(delivery_contract IN ('research_report','conditional_fix','code_patch')),
 contract_json TEXT NOT NULL CHECK(json_valid(contract_json)), contract_digest TEXT NOT NULL,
 state TEXT NOT NULL CHECK(state IN ('reserved','running','waiting','stopping','settled','effect_unknown')),
 version INTEGER NOT NULL DEFAULT 1, started_at INTEGER, ended_at INTEGER,
 UNIQUE(scope,session_id,epoch,attempt_no), UNIQUE(matter_id,run_id), UNIQUE(matter_id,run_id,epoch),
 UNIQUE(scope,matter_id,brief_revision,run_id,session_id,epoch,attempt_no),
 FOREIGN KEY(scope,matter_id) REFERENCES matters(scope,matter_id),
 FOREIGN KEY(scope,session_id,matter_id) REFERENCES matter_session_owners(scope,session_id,matter_id)) STRICT;
CREATE INDEX active_run ON matter_runs(matter_id,state,epoch,attempt_no);
CREATE TABLE run_resources(
 run_id TEXT PRIMARY KEY REFERENCES matter_runs, resource_revision INTEGER NOT NULL DEFAULT 1,
 worktree_cleanup_state TEXT NOT NULL CHECK(worktree_cleanup_state IN ('none','live','claimed','cleaned','blocked','unknown')),
 receipt_ref TEXT, resource_json TEXT NOT NULL CHECK(json_valid(resource_json))) STRICT;
CREATE TABLE matter_view_meta(matter_id TEXT PRIMARY KEY REFERENCES matters,
 title TEXT NOT NULL, read_cursor INTEGER NOT NULL DEFAULT 0, revision INTEGER NOT NULL DEFAULT 1) STRICT;
CREATE TABLE matter_results(
 result_id TEXT PRIMARY KEY, workspace_id TEXT NOT NULL, matter_id TEXT NOT NULL, brief_revision INTEGER NOT NULL,
 run_id TEXT NOT NULL UNIQUE, session_id TEXT NOT NULL, epoch INTEGER NOT NULL, attempt_no INTEGER NOT NULL,
 evidence_digest TEXT NOT NULL, ended_at INTEGER NOT NULL,
 execution_outcome TEXT NOT NULL CHECK(execution_outcome IN ('completed','failed','cancelled','interrupted','unknown')),
 verification_status TEXT NOT NULL CHECK(verification_status IN ('pending','blocked','passed','rejected','infra_unavailable','skipped','unknown')),
 verification_json TEXT NOT NULL CHECK(json_valid(verification_json)), review_revision INTEGER NOT NULL DEFAULT 1,
 finalization_status TEXT NOT NULL CHECK(finalization_status IN ('pending','running','completed','no_reply','failed','unknown','superseded')),
 finalization_reply_message_id TEXT, finalization_summary TEXT,
 finalization_error_json TEXT CHECK(json_valid(finalization_error_json)),
 timeline_delivery_status TEXT NOT NULL CHECK(timeline_delivery_status IN ('none','pending','acked','dead_letter','unknown')),
 timeline_message_id TEXT, needs_user_action_kind TEXT, needs_user_action_json TEXT CHECK(json_valid(needs_user_action_json)),
 version INTEGER NOT NULL DEFAULT 1,
 CHECK((needs_user_action_kind IS NULL)=(needs_user_action_json IS NULL)),
 CHECK(finalization_status!='completed' OR finalization_reply_message_id IS NOT NULL),
 CHECK(timeline_delivery_status!='acked' OR timeline_message_id IS NOT NULL),
 FOREIGN KEY(workspace_id,matter_id,brief_revision,run_id,session_id,epoch,attempt_no)
 REFERENCES matter_runs(scope,matter_id,brief_revision,run_id,session_id,epoch,attempt_no)) STRICT;
CREATE INDEX result_history ON matter_results(workspace_id,matter_id,brief_revision,ended_at DESC,result_id);
CREATE INDEX action_lane ON matter_results(workspace_id,needs_user_action_kind,matter_id,result_id) WHERE needs_user_action_kind IS NOT NULL;
CREATE TRIGGER frozen_result BEFORE UPDATE OF result_id,workspace_id,matter_id,brief_revision,run_id,session_id,epoch,attempt_no,evidence_digest,ended_at,execution_outcome ON matter_results
 BEGIN SELECT RAISE(ABORT,'immutable_result'); END;
CREATE TRIGGER frozen_run BEFORE UPDATE OF run_id,scope,matter_id,brief_revision,session_id,epoch,attempt_no,execution_mode,isolation,delivery_contract,contract_json,contract_digest ON matter_runs
 BEGIN SELECT RAISE(ABORT,'immutable_run'); END;
CREATE TABLE worker_mailbox(
 matter_id TEXT NOT NULL, run_id TEXT NOT NULL, epoch INTEGER NOT NULL, seq INTEGER NOT NULL CHECK(seq>0),
 kind TEXT NOT NULL CHECK(kind IN ('question','answer','notice','escalation','settled')),
 reply_to_seq INTEGER, idempotency_key TEXT NOT NULL UNIQUE, fingerprint TEXT NOT NULL,
 state TEXT NOT NULL CHECK(state IN ('pending','leased','acked','cancelled','unknown','dead_letter')),
 lease_owner TEXT, lease_until INTEGER, lease_generation INTEGER NOT NULL DEFAULT 0, ack_at INTEGER,
 next_due_at INTEGER NOT NULL, attempts INTEGER NOT NULL DEFAULT 0, version INTEGER NOT NULL DEFAULT 1,
 payload_json TEXT NOT NULL CHECK(json_valid(payload_json)), created_at INTEGER NOT NULL,
 PRIMARY KEY(run_id,epoch,seq), FOREIGN KEY(matter_id,run_id,epoch) REFERENCES matter_runs(matter_id,run_id,epoch),
 FOREIGN KEY(run_id,epoch,reply_to_seq) REFERENCES worker_mailbox(run_id,epoch,seq),
 CHECK(reply_to_seq IS NULL OR reply_to_seq<seq), CHECK(kind!='answer' OR reply_to_seq IS NOT NULL),
 CHECK(state!='leased' OR (lease_owner IS NOT NULL AND lease_until IS NOT NULL)),
 CHECK(state!='acked' OR ack_at IS NOT NULL)) STRICT;
CREATE UNIQUE INDEX one_answer ON worker_mailbox(run_id,epoch,reply_to_seq) WHERE kind='answer';
CREATE UNIQUE INDEX one_settlement ON worker_mailbox(run_id) WHERE kind='settled';
CREATE INDEX mail_due ON worker_mailbox(state,next_due_at,run_id,epoch,seq);
CREATE INDEX mail_expiry ON worker_mailbox(state,lease_until,run_id);
CREATE TABLE turn_attempts(
 attempt_id TEXT PRIMARY KEY, logical_conversation_id TEXT NOT NULL REFERENCES logical_conversations,
 input_id TEXT NOT NULL, input_ref TEXT NOT NULL, idempotency_key TEXT NOT NULL UNIQUE, fingerprint TEXT NOT NULL,
 parent_attempt_id TEXT UNIQUE, superseded_by_attempt_id TEXT UNIQUE,
 state TEXT NOT NULL CHECK(state IN ('queued','preparing','running','answered','failed','cancelled','effect_unknown')),
 failure_stage TEXT, failure_cause_code TEXT, diagnostic_json TEXT CHECK(json_valid(diagnostic_json)),
 user_safe_message TEXT, retryable INTEGER NOT NULL DEFAULT 0 CHECK(retryable IN (0,1)),
 timeline_message_id TEXT, created_at INTEGER NOT NULL, updated_at INTEGER NOT NULL,
 version INTEGER NOT NULL DEFAULT 1, lease_owner TEXT, lease_until INTEGER, lease_generation INTEGER NOT NULL DEFAULT 0,
 UNIQUE(logical_conversation_id,input_id,attempt_id),
 FOREIGN KEY(logical_conversation_id,input_id,parent_attempt_id) REFERENCES turn_attempts(logical_conversation_id,input_id,attempt_id),
 FOREIGN KEY(logical_conversation_id,input_id,superseded_by_attempt_id) REFERENCES turn_attempts(logical_conversation_id,input_id,attempt_id),
 CHECK(state!='failed' OR (failure_stage IS NOT NULL AND failure_cause_code IS NOT NULL AND user_safe_message IS NOT NULL)),
 CHECK(state!='effect_unknown' OR retryable=0)) STRICT;
CREATE UNIQUE INDEX one_input ON turn_attempts(logical_conversation_id,input_id) WHERE parent_attempt_id IS NULL;
CREATE INDEX input_due ON turn_attempts(state,created_at,logical_conversation_id,attempt_id);
CREATE INDEX input_lease ON turn_attempts(state,lease_until,attempt_id);
CREATE TABLE timeline_outbox(
 deterministic_message_id TEXT PRIMARY KEY, entity_kind TEXT NOT NULL, entity_id TEXT NOT NULL, purpose TEXT NOT NULL,
 target_logical_conversation_id TEXT NOT NULL REFERENCES logical_conversations, seq INTEGER NOT NULL,
 payload_json TEXT NOT NULL CHECK(json_valid(payload_json)), payload_digest TEXT NOT NULL,
 state TEXT NOT NULL CHECK(state IN ('pending','committed','acked','dead_letter')),
 attempts INTEGER NOT NULL DEFAULT 0, next_due_at INTEGER NOT NULL, last_error_json TEXT CHECK(json_valid(last_error_json)),
 lease_owner TEXT, lease_until INTEGER, lease_generation INTEGER NOT NULL DEFAULT 0, version INTEGER NOT NULL DEFAULT 1,
 UNIQUE(entity_kind,entity_id,purpose), UNIQUE(target_logical_conversation_id,seq)) STRICT;
CREATE INDEX timeline_due ON timeline_outbox(state,next_due_at,target_logical_conversation_id,seq);
CREATE INDEX timeline_expiry ON timeline_outbox(state,lease_until);
CREATE TABLE model_breakers(scope TEXT NOT NULL, provider_ref TEXT NOT NULL, cause_code TEXT NOT NULL,
 generation INTEGER NOT NULL, failures INTEGER NOT NULL, probe_at INTEGER, revision INTEGER NOT NULL,
 PRIMARY KEY(scope,provider_ref,cause_code,generation)) STRICT;
CREATE INDEX probe_due ON model_breakers(probe_at) WHERE probe_at IS NOT NULL;
```

**补充约束**　S/matter/schema.sql:23–42 的 deliveryHistory、cancelSettling、waiting 来源与原因、原时钟及业务扩展字段按上述 envelope 和不可变活动无损搬迁，待办按规范来源生成。主 run 指针由同事项 FK 约束，不能用最近时间代替。S/matter/execution.sql:17–20 的旧 matter_contracts 迁成只读兼容视图，唯一可写副本为 run 的 contract_json + digest。旧版可空 JSON 列的 SQL NULL 在 SQLite CHECK 中放行，业务层仍必须逐项验证结构。新建 run 校验所属 brief 与当前指针，历史 run 保留旧 brief。主表重建需整组建新关系、先父后子装载、延迟检查环形 FK、重建保留表依赖及索引、检查 foreign_key_check / integrity_check，不能只改表名。保留原版本升级脚本供离线读取。

### 4.3 写入口、状态机与崩溃协议

1. 仅宿主持有写连接。运行时拒绝对冻结行 DELETE 或 REPLACE，擦除走单独授权流程。BEGIN IMMEDIATE，验证 `workspace_writer.mode = 'active'`、owner、generation、lease、当前 grant 和 fencing token。规范参数摘要含主体、方法、目标、预期版本、合同和内容摘要，同键同参回放原收据，同键异参冲突，之后才 UPDATE … WHERE version=? AND state=?，影响非一行回滚。事务末写原 activity/idempotency、递增 projection_seq，COMMIT 后 notify。活动只留类型和引用。模型、Git、文件、网络均在事务外。新表加删除工作区和擦除顺序测试，不能用 cascade 顺手删 unknown。
2. reserved → running ↔ waiting → stopping / settled，启动、停止不确定进入 effect_unknown 并保留围栏。宿主校验终态、证据、报告版本、运行租约，在同一事务固定 ended_at、evidence_digest（规范化报告/提交/证据清单摘要，不含 updatedAt、清理、标题、路径可用性）、铸造 result_id、写 settled 邮件和一次活动。run_id 唯一约束阻止重铸，重复相同回放，不同 digest 隔离冲突。新执行证据需要显式新 attempt/run，复审同事实只增 review_revision、留旧判定活动，不改 execution_outcome。L1 阻断不调用 L2。晚到旧代只审计。结果、核验、收尾、入轴、阅读五件事独立。
3. run_resources 与 matter_view_meta 在逻辑 run 视图 JOIN。维护连接用 SQLite authorizer + 窄 Rust 接口仅允许指定列更新，禁止写业务、事件和 outbox，禁止触发器回调，禁用通用 revision hook 推 wake。物理清理由单独资源 claim 和 worker fence 管理。标题、游标仅刷新展示，清理后原提交不可读显示恢复提示，不推翻核验。GC、idle、统计、用量补账不进入调度源。
4. seq 在事务内每 run/epoch 递增。question 插入与 waiting 一起提交；answer 须同代、指向未关闭 question，唯一应答，写 answer 并 ack 原问题，Worker 接收后以原 seq 确认，恢复运行另有进度事实。notice 不隐含应答。升级写 escalation + 唯一 open gate + 投递，回答以 gate/version CAS，迟到回执不可复活。问答防空转沿用 ADR 159，不恢复旧固定轮数上限。P/matter/primitives/successor.rs:782–838,843–862,913–937 计父 revision_request / handoff_run，排 stale，主人介入重置，连续无代码进展 3 或总 6 时事务内拦截下一轮，发一次拍板。跨 epoch、重启、切引擎、升级不绕过，邮件重投不增计数。不能把普通 notice 计入。
5. 前台提交输入事务同时写 queued、输入引用、输入 outbox，引用指向可恢复受控正文（未追加时由 outbox 暂持，ack 后可换成定位引用）。queued → preparing → running → answered，各非终态可失败、取消或未知。只有真实运行才给 turn ID。用户每次重试新操作键、同 input、新 attempt，parent 唯一约束防双击。只有同一输入的接替进入 running/answered 或明确取消才写显式替代并带新可见状态，准备再次失败则保留上一错误历史、原地显示最新失败和动作。effect_unknown 必须先按 operation/Evidence 对账。失败和动作可直接从 SQLite 读，即使 JSONL 阻塞。
6. settled 的处理租约与 finalization.running 同取；提交结论用 result/version + mail lease CAS，写摘要、回复 ID、收尾状态、动作、ack 和 outbox 同事务。确定 ID = SHA256(版本化长度编码 [workspace,Bot,L,entityKind,全局实体ID,purpose])，不含尾段或时间。输入实体使用 L 限定的 input 键，失败用 attempt，结论用 result。若锚已存在，正文补充以同锚的版本化引用事件持久化（purpose 为 amendment/版本，独立物理事件 ID，不新增可见消息），逻辑 reply ID 始终指向锚，正文 hash 与引用一同查验。禁止引擎绕过 outbox 直接追加。
7. 单 L 排序追加器按 seq 取最早未确认项，持跨进程追加锁并重验 generation。先查持久 message 索引及未索引尾，遇换段连 sealed/alias 和 manifest 水位一起查，索引落后补扫缺口。相同 ID、目标、摘要已有完整提交则直接补 ack。不存在且确认检查完整才写 JSONL、同步、持久化索引，再置 committed，复核后 ack 与 delivery 状态同事务。半行隔离并按最后完整提交修复，不可读、同 ID 异摘要、未知效果均禁止盲写。dead_letter 保留序号和恢复动作，阻塞后续有序落盘时前台仍可读待投影和故障，恢复原键重放。账本中的 sent、ack 均不代表已读。SQLite 与 JSONL 绝无跨介质事务。

### 4.4 单一到期调度（Unified Due-Event Scheduler）

收回 P/host.rs:775–799,2304–2473,3353–3388、P/matter/host.rs:418–518,571–705、P/supervisor/parent_coordination.rs:1188–1317,1449–1560、C/project_host.rs:1336–1485,1505–1550 的任务唤醒决定权。单宿主循环，非每 workspace 一个轮询。各源以等值 state + 索引 ORDER BY due LIMIT 1 取最早，含待输入、过期租约、mail、outbox、wait_due、orphan_due、到期探针。使用 model_breakers(probe_at) 部分索引。只把可运行队首纳入候选，忙 Bot、未到前序、熔断对象等释放通知或下次有效期限，禁止拿过去的 due 连续自唤醒。启动、重连、系统唤醒重算，先注册通知再查序列再 sleep_until，墙钟换算单调时间，空集合无限 park。所有命令走宿主，外部来源可靠交接后通知。每轮限 32，短事务领取、租约世代递增、执行出锁、提交再验；到期先查效果，确定未执行才指数退避加抖动，超预算转人工。业务 lease 只在在途时续，空闲以独占 OS 锁持写者资格，过期 DB lease 在新命令前原子续领。空闲目标单核 <0.2%，按 §9 实测，不能从设计推定。

## 5 · FailureV1、打包与四面单一投影

### 5.1 失败诊断与签名同胞

协议 `FailureV1 {attempt_id 或 result_id + mail_seq, failure_stage, cause_code, provider_ref?, helper_lookup_source:bundle_sibling|verified_override|native_sibling|none, helper_exists:bool|null, helper_exit_kind:missing|denied|timeout|signal|nonzero|invalid_reply|empty|cancelled|ok|null, duration_ms, retryable, user_safe_message, diagnostic_id}`。failure_stage 按 profile/frozen/admission/selection/config/oauth/helper_lookup/helper_spawn/helper_get/model_load/verification/timeline 分，cause_code 仅允许 PROFILE_MISSING、BINDING_INVALID、ADMISSION_DENIED、OAUTH_FAILED、MODEL_LOAD_FAILED、VERIFIER_UNAVAILABLE、TIMELINE_FAILED、HELPER_INVALID_REPLY、HELPER_EXIT_FAILED、CONFIG_READ_FAILED、MODEL_MISMATCH、HELPER_NOT_FOUND、HELPER_DENIED、HELPER_TIMEOUT、CREDENTIAL_MISSING、PREPARATION_TIMEOUT、UNKNOWN。只有子协议明确拒绝才写拒绝，不能从任意非零退出推 Keychain。provider_ref 为本地不透明引用。边界即结构化，未知归类，严禁透传 e.message、路径、命令、环境值、原始凭据、stderr、HTTP body 到卡片、DB、Evidence 摘要、日志或上下文。

外部引擎按契约无需加载 Peer 模型时不记失败。冻结身份失配禁止回退，指定核验器不可用记 infra_unavailable。

前台每次失败立即原位显示“未能读取模型配置，消息已保留”等安全文案、重试与详情。后台首败立即呈现“收尾暂不可用”，不改 Worker 结果；确定配置/权限问题等配置世代变化或人工重试，暂时故障同 provider+cause+generation 合并，至少 60 秒后仅一个半开探针，再败开路至变更或人工动作，禁止三连。手动尝试独立计数，成功解闸、同键去重。历史 #523 仅知准备层，不能定案为移动或 Keychain 故障。

E/peer-core-client.mjs:48，E/peer-core-daemon-handoff.mjs:81–91，apps/desktop/electron-builder.yml:59–62，scripts/prepare-macos-cli-helper.mjs:27–36,68–77，apps/desktop/scripts/verify-packaged-runtime.cjs:120 为启动、身份、打包和验证接缝。签名版由已验证启动宿主传当前 bundle 身份，每次取钥从真实映像/受信 bundle 解析 Resources/bin 同胞，校验 regular file、目录归属、签名、Team、Identifier、架构和版本，防符号链接及换包竞态，失败至多重解析一次。移动后经已认证 IPC 与新位置的签名主程序重握手，无法证明同候选则提示重启更新绑定，不沿 PATH 搜、不接受任意 env。开发测试保留明确受控 override，CLI 用已验证 sibling。构建必须同卷隐藏 mkdtemp、权限 0700，签名公证验证后原子 rename 再启动，仅同卷才用 /private/tmp。既有 CLI 脚本已用隐藏目录，未据此认定 Round 52 的 .staging 出自该脚本。

### 5.2 RPC 与视觉清单

新增 `project.bot.readProjectionV1({workspaceId,botId,logicalConversationId,afterSeq?,cursor?,limit,locale}) → {schemaVersion:1,generation,snapshotSeq,logicalConversationId,segmentNo,items,attempts,rail,actions,tombstones,nextCursor?,resetRequired}`。P/quiet_feed/mod.rs:60–65 与 P/quiet_feed/sources.rs:49–120,282–381 的非任务三源保留独立 source watermarks（响应附 sourceWatermarks），Matter 部分同一读事务，不能声称跨库快照。订阅只通知失效，按 generation+seq 一次替换四面，旧响应丢弃，断档全刷，游标绑定 snapshot 与 scope。实体更新须带 expectedVersion、operationId、actionId，宿主重验授权。旧读 RPC 经同一投影降维，未知枚举报兼容错误。

|DTO（拟增 peer-protocol 与 packages/protocol 对应 schema）|字段及规则|
|---|---|
|MatterProjectionV2|matterId, number, briefRevision, runId?, epoch?, resultId?, version, executionOutcome, verification{status,deliveryValidity,l1,l2,reasonCodes}, finalization{status,replyRef?,summary?,failure?}, timeline{status,messageId?,readAt?}, resourceAvailability, actionIds, semanticCode, display{zh,en}。无结果允许活动任务和拍板|
|TurnAttemptProjection|inputId, attemptId, parentAttemptId?, supersededByAttemptId?, replacementState?, state, version, failure?, retryable, messageId?, actionIds。零正文也提供安全内容|
|QuietRailProjection|eventId, source, sortKey, resultId?/attemptId?, semanticCode, display, actorLabel, foldedIntoMessageId?, deepLink, pinned。时间只排序；按相同 result 且 receipt 已 ack 折叠，底层仍可展开|
|NeedsYouActionProjection|actionId, subject{gateId 或 resultId 或 attemptId}, version, kind, display, target, enabled, blockedReason?, priority。唯一 open gate 优先，再未知对账、失败恢复、候选验收。动作来自事务事实，禁止从列表缺席撤销|

仅当前授权 L 可订阅 `quiet_feed` 聚合轨。已并入的 sibling 消息按 L 的历史序分页，旧任务引用和深链经鉴权、查 legacy_map 后直达 L 内对应锚点。旧地址不单独订阅，detached、群聊、Worker 与 M 禁止聚合。M 深链只读定位归档。静默轮、Bot Bus、Matter/Session、Wait 依半开时间窗分页，活体守望仅尾页钉选。NO_REPLY 落审计摘要，不画气泡。深链重新鉴权。

P/quiet_feed/sources.rs:127–165,210–231,418–460,503–516 的 executor 和 phase fallback 改为语义矩阵。例 completed + blocked → “#58 执行结束，核对未通过” / “#58 Run finished, verification blocked”，不拼 peer · completed。按 §6（2026-12-17 `e9525` 修订），L1 确定性 worktree 事实阻断时 UI 直接诚实展示具体工作树事实与后续动作，不再展示无意义的「重新核验 (1/3)」按钮；`research_report` 与干净 0 改动 `conditional_fix` 直接交付主 Bot 汇总，不出现「核对未通过 / 重新核验 (1/3)」。显示名用运行身份映射。最终回复引用到 L 或已核验历史 M，ack 前显示待送达。

* 切流前协商协议版本，旧读以相同内核降维，不能表达的写返回 UPGRADE_REQUIRED。crates/peer-cli/src/bots/matter.rs:153–163,231–234,304 的 list/show/comment/send/answer/report/diff/events 和 terminal/bot_shell/workspace.rs:1141（同 src）保持 --json、分页、错误码、operationId。send 改绑定任务命令，拒绝 M 直发。E/classic-core-bridge.mjs:398–402,1426–1447 的 changed 和白名单补新读接口，禁止 renderer 直读文件。实际目录为 electron/main。
* crates/peer-client-core/src/d3.rs:52–85,131–143,197–206,247 与 mirror.rs:527,612–616（同 src）已有同名 MatterProjection 和物理 conversation/message key。新增 MatterProjectionV2，按 host/workspace/L 命名空间迁缓存、旧 ID 查对照、重建游标、去重离线 mutation。crates/peer-mobile-ffi/src/d3.rs:134–181,198–215,261–269,327–379 的来源、回执、消息和 Matter 结构同步生成 Swift/Kotlin，保留旧 record ABI，新结构另开版本。iOS/Android 做旧缓存、推送深链、断网重复答复、跨 host 同 ID 回放。群聊、bus、cron、watchers 和非任务 CLI 逐项按 §4.1 做不变性比对，不能全局替换 conversationId。

## 6 · 正交三轴交付契约与核验第一性原理大减法

**2026-12-17 主人拍板（Item #530 `e9525`，Round 57 实机复测 `#59`）**　Round 57 实机复测纯只读调研 `#59` 时，子 Worker 已完整交付 21 KB 报告，却被宿主 `worktree::report_checkout()` 以用户主仓库存在未提交改动为由判 `dirty_worktree` →「核对未通过」，且强迫所有调研报告末尾输出 5 字段 JSON manifest 既丑又脆。主人正式拍板执行**子任务核验体系第一性原理大减法**：「调研类废除强迫吐 JSON 与主仓脏树拦截、直接交主 Bot 汇报；代码类仅留托管 worktree 客观事实检查，验收收口给主 Bot 与主人」。

**唯一规则**　新增 deliveryContract 枚举，内部 delivery_contract。主 Bot 明示，宿主验证并填入操作 fingerprint、brief、spec 清单、冻结 ExecutionContract 和 run，子引擎只能报告发现，不能改约。read_only/write 是能力上限，none/worktree 是实际隔离，auto 落地前解析，shared_workspace 归 none。review/research 子模式仍保留在 contract_json。交付契约不授权写。保留目录、合理工具和托管报告提交能力。只读允许通过受控交卷写报告，不能借此写源码。

|契约|L1（先核协议终态、基础交付有效性与防错误壳）|后继与验收权|
|---|---|---|
|research_report（只读调研/核查）|废除强制末尾 JSON manifest（`scope/method/evidence/counterexamples/uncovered`）与对用户主仓库的 `report_checkout` / `dirty_worktree` / `base_ref` 拦截。仅保留最底线交付有效性校验：`report.md` 存在、非空、摘要有效且非错误壳（`error_envelope`）。两种权限和隔离均可，无 Git diff 与主仓洁净要求；发现越权写入单独阻断并保全|完成后直接交付主 Bot 阅读汇总并汇报给主人，默认不触发独立 Verifier 拦截（`independent_verifier_not_required`），不出现无意义的「核对未通过 / 重新核验 (1/3)」，不自动合入|
|conditional_fix（按条件排查修复）|废除强制刚性 JSON manifest，改为清晰自然 Markdown 说明复现、结论与是否改码；若可选声明 `commit`，仍须与真实 `HEAD` 一致。仅在托管隔离 `worktree` 内有写入/改动意图时校验托管 worktree 客观事实；严禁对未隔离的用户主仓库做 `dirty_worktree` 阻断|确认无需改码（干净 0 改动）时直接作为有效交付交回主 Bot 与主人；存在改动则通过托管 worktree 客观事实检查后交主 Bot 与主人验收，默认免独立 Verifier（显式 opt-in 除外）；需写但当前只读则申请隔离升级|
|code_patch（代码补丁交付）|要求 `write`、授权仓库与托管隔离 `worktree`，仅保留托管隔离 `worktree` 客观事实门禁：隔离 worktree 绑定有效、工作树无未提交遗留（索引和工作区干净、无遗漏未跟踪文件）、存在相对基线的有效 commit（`HEAD` 为基线后继、非空有效树差异）、宿主 diff 可读且与 `HEAD` 一致、有效 `report.md` 且非错误壳；若声明 `commit` 须匹配 `HEAD`。严禁对未隔离的用户主仓库做 `dirty_worktree` 阻断；`none` 无托管隔离时不得在未隔离主仓做脏树拦截，派前须走托管 worktree 或受控授权路径|验收裁决权收口给「主 Bot + 主人」，`independent_verifier_not_required` 默认成立，仅在显式 opt-in（`requireIndependentVerifier: true`）或浏览器交互证据复核时调用独立只读 Verifier。L1 确定性 worktree 事实阻断时 L2 调用数为 0，UI 直接诚实展示具体工作树事实与后续动作，不再展示无意义的「重新核验 (1/3)」按钮；合入另验|

**验收权收口与可选 L2**　三类契约默认遵循 `independent_verifier_not_required`：交付质量与业务验收收口给「主 Bot + 主人」，仅在显式 opt-in（`requireIndependentVerifier: true`）或浏览器交互证据复核时才调用独立只读 Verifier。L2 仍保持 ADR 161 D3 正交四态（`Passed / Rejected / InfraUnavailable / Skipped`，未运行 `null`），绝不把网络或环境故障写成不合格。L1 属于确定性客观事实阻断，重跑 L2 无法改变事实，故 UI 直接诚实展示具体 worktree 事实与后续动作（如提交遗留改动、清理未跟踪文件或重派），严禁展示无意义的「重新核验 (1/3)」按钮。P/matter/primitives/successor.rs:60–103,202–287,315–323 保留先检后切和 upgradeToWrite（FullLocal/SessionLocal + 授权目标 + 新 worktree + 停止旧进程证明），不得用 narrow、换引擎或新默认松绑。旧调用优先继承冻结值，其次已有明确只读 research/review 无补丁义务才映射 research_report，其余 write、可能有代码义务一律 code_patch。歧义且无法执行的旧任务标 unknown 待确认，不自动重跑。conditional_fix 仅显式。新范围必须新 brief_revision 和新 run，经授权再生效。历史 #58 原 verification_failed 不动。

P/system_context.rs:203–205,228–229、T/control_mcp/transport.rs:21 更新工具说明，crates/peer-protocol/src/orchestration/catalog.rs:412,476、T/control_mcp/tools.rs:174–179、T/control_mcp/broker.rs:147,261,335–340、P/matter/tools.rs:157–196 对齐结构化透传和 unknown-field 校验。P/supervisor/external_worker.rs:41,603,673、P/matter/primitives.rs:709,868,3211–3222 维持双门。早交仅暂存，Codex 完成无 error、Claude 成功 result、ACP end_turn 等由 Adapter 验明协议终态，再核产物。截断、拒绝、错误、传输中断、CLI 非零或未知终态禁止自动发布。五引擎复用同一测试向量，覆盖 Peer Core、Codex、Claude Code 及两个不同的已准入 ACP 实例，记录实际 Manifest 和版本。

## 7 · 架构大减法与退役清单（Subtraction Mandate）

Wave 4 一次退役下列九组在线路径，禁止双在线写者与热切回写开关。

下表行数为目标生产代码删除预算，不把整文件含测试行都算作收益。旧入口必须消失，保留行为由新接口实现。

|基线文件和符号范围|处理|估删行|
|---|---|---:|
|P/matter/thread.rs:1–180，P/host.rs:5369–5399，P/matter/execution.rs:329–340,545–581|删 ensure_thread、补建和绑定，归属核验迁 archive 和任务 scope|180|
|P/matter/finalization.rs:1–402，P/matter/host/verification.rs:1–240，S/matter/verification.rs:6–86|删 receipt 相邻扫描、verification_route、按 wake 投影和 notice 标记，保留 gate 谓词|630|
|P/matter/host/delivery_reply.rs:29–206，P/matter/host/failure_receipt.rs:30–189，P/matter/candidate_review.rs:275,418|删成果、失败、候选三种独立路由，统一 receipt|320|
|P/matter/host.rs:418–508,571–816,883–1309,1362–1556,1557–1907，P/matter/review.rs:20–24|删 pump_pass、plan 对账推结算、时间戳兜底、wake 认领/补偿。转移租约、取消与真实操作对账|1100|
|P/host.rs:775–799,2304–2523,2685–2979,3100–3112,3289–3290,5639–5770，C/project_host.rs:1336–1550,1635–1693,1845–1853|删 M wake 分流、失败锚跨线程搜索、任务早退重扫和重复 loader 归类|650|
|P/supervisor/parent_coordination.rs:262–339,444–627,823–1066,1188–1560，P/matter/orphan.rs:235|绑定任务不再 materialize_coordination、scan_wakes、重放 journal 或补孤线程，保留非任务和业务 orphan 判定|480|
|P/host/conversation_runtime.rs:504–642,702–724,954–1092，P/runtime_binding.rs:229–299，P/directory.rs:1356–1444,1878–1890,2514–2558，P/input_queue.rs:449–563,874–906,1240–1304,1387–1473|删物理换址、重复选尾和旧输入游标裁决，保留冻结准入、草稿、历史读|450|
|D 的 CardView、ContinuousReply、ReplyDetails、QuietEventRow、quietFeedGrouping、needsYouSummary、BotWorkPanel、MatterDetailView、VerificationReceipt、Finalization与 P/quiet_feed/sources.rs:127–165,418–460,503–516|删缺席 retire、摘要反推、跨卡猜配和枚举拼文|260|
|S/matter.rs:958,1321–1344，S/matter/schema.sql:99–109，P/matter/host.rs:1362–1544|删除旧 wake 种类、读写及到期扫描，其他 intent 分流到 control_operations 或现有专属表，核清全部 kind 后才 drop 旧 outbox。重叠行不重计|60|

可定位预算约 −4,130 行。新增生产预算约 +3,800（事务/SQL 1,100、调度/邮箱 650、作用域/适配 500、投影/诊断 650、迁移/归档 900），目标净 −330，区间可能跨零。测试另增约 2,000–3,500，不能承诺全仓净负。每 PR 用按生产、迁移、测试分桶的 numstat 复核，禁止靠删测试兑现。P/matter/host.rs 3,178 行其中 :1929 起大量测试，C/project_host.rs 3,886 行亦含测试。目标前者只编排命令，后者只装配宿主、准入和通知。验收以零在线 M 写、零 plan 决策、一个任务写入口、一个到期循环、一个投影生产者为准。

legacy_archive 独立只读，输入为已授权快照和范围，输出为历史页、精确定位或 typed error。收纳 root/H 链解析、M 原文、旧 wake/notice、coordination-v2 任务日志、plan、旧队列和游标。不依赖写连接、启动器、repair、订阅或模型。旧表原始副本留归档，禁止在线 fallback 写。非任务域仍由原模块持有，不能把整个共享目录 chmod 只读。

## 8 · 无损迁移、影子验证、单写者切流与回退

### 8.1 数据与 ID

在授权的复制快照上运行。SQLite 用一致备份含已提交 WAL，JSONL 按完整记录边界、manifest generation、长度和分块哈希截取；对 plan/profile 等可变文件做前后摘要复验。跨文件无原子承诺。每源以 workspace、迁移版、源类型登记 marker 和 stable snapshot，批量事务同时写映射和游标。增量只在已验证前缀上追加，改写/轮转则重新比对受影响段并按旧键幂等。空库、半迁移、跳号、校验和变化均不得以文件存在跳过。旧 user_version 连续升到 9 再 10，schema_migrations 登记本次版本和前置基线摘要，不虚构旧执行时间。

|旧键|映射与拒绝条件|
|---|---|
|workspace + 注册 Bot + root|首次分配 L 后复用 legacy_map。核 P/runtime_binding.rs:229–252 的所有权与合法直连链，检测回环、断链、分叉、重复 ID、跨项目，无法证明归属的段隔离。按 §3.1 验证 sibling 后归入同一 L，异常段标 unknown|
|root/H/sibling + manifest seal + ordinal + messageId|S/segments.rs:1–41,89,169–177,270,377 支持 legacy alias。H.jsonl 与 manifest alias 按同一物理段标识、长度、边界和 digest 仅计一次，保留两个定位。不同段同文不能合并。66,668+ 节点一次流式建索引，冷热分页，日常尾读不遍历旧段|
|scope + matterId + number + briefRevision|保留原 ID 和号码、状态、事件 seq、候选、拍板及已答收据、权限/Evidence/产物引用、取消和停止证明。M.jsonl 只关联 archive locator，不并入 L|
|session + followUpEpoch + attempt + 旧 run/lease|对齐 owners、run、计划、worker transcript、结束证据和 contract，分配稳定新 run。缺 attempt 仅在确证唯一执行时映射 1。#57 的多 session 和 epoch 不得按任务压成一条|
|run + ended_at + evidence_digest|按真实执行生成 result，存原核验 JSON 和旧 revision 对照。未终止不铸造，缺证据不改判，保留来源。下述缺合约或证据的 ADR 161 前已结束旧 run 只归档，其余证据不足保留 unknown|
|journal sourceSeq + work/event ID + epoch|交叉验问题、答复、已送、观察进度与 gate，重排连续 seq 并映射 reply_to，已答未恢复拆开，已结不重投。inbox 只补来源，绝不再派一次|
|inputId + cursor + failure card + retry token + turn/intake|导入已答、未答、已取消、失败和未知尝试。旧卡有失败无 turn 则阶段按可证事实，cause 未知保留旧码；explicitRetries 只证明重排，不推成功。未执行的前台输入保留用户续试入口，禁止自动重放。未完成 M 输入保留原文和待核，不转普通前台命令|

**段内时间。** 先以段身份与摘要消除物理别名。显式时间戳依次读取 `message_created_at_utc_ms`、`createdAt`（RFC3339）、`timestamp`（整数毫秒或 RFC3339），统一为 UTC 毫秒。同一已验证物理段内至少有一条显式时间戳时，仅 v9 写入的 `kind = direct_tool_step`、`kind = system_card` 或 `id` 以 `lifecycle-` 开头的引导记录可在缺时间时继承紧邻前驱已解析的时间。位于首条显式时间之前的此类记录取同段首条显式时间。按段内原序解析完再跨段归并，重复或乱序导入结果一致。

同一来源的 `original_ordinal` 为跨段原始序号。按 `(message_created_at_utc_ms, source_legacy_conversation_id, original_ordinal)` 升序归并，时间与序号按整数比较，来源 ID 按 UTF-8 字节比较。冲突键指向不同事实时隔离为 unknown。冻结末水位后确定历史序号，后续追加从历史最大序号之后开始。

每条并入消息在 `legacy_map` 和只读历史段元数据中同时保留 `source_legacy_conversation_id`、`original_message_id`、物理段摘要、原始序号与消息时间。以工作区、Bot、来源会话、原消息 ID 与序号构造旧键，映射至稳定的 L 消息锚点，保留所有别名定位。旧任务引用与深链按来源解析，禁止仅凭消息 ID 跨来源匹配。原始 sibling 文件完整只读备份至少 90 天且跨两次稳定发布，取较晚者，用户删除和依法擦除优先。

**v9 只读归档与待核验。** 先核归属。以下 `legacy_map` 中的 `archive` 只保留历史，不触发工作区隔离，不授权重放。活动中未知效果仍按 §10 隔离。

* **旧 run。** ADR 161 前已结束（`ended_at IS NOT NULL`）的历史 run 缺 `matter_contracts` 行或 `ExecutionEvidence` 文件时，`matter_runs` 记 `settled`，旧键记 `archive`，不虚构 `matter_results`。未结束（`ended_at IS NULL`）且缺合约或状态异常的 run 保持 `effect_unknown`。显式活跃或需核验维护别名的 run 仍隔离待核，不能仅凭结束时间跳过 §8.2。
* **历史输入。** 对照 `input-queue.jsonl`、`input-cursor.json` 与同一受证对话链的 `user_input` 锚点。游标不能单独证明投递。无历史佐证（`h.is_none()`）、隐藏线程未执行输入（`n > through`）均为 `unknown`。对有锚点且 `n <= through` 的同一 `inputId`，按 `seq` 追踪失败重试和同轮多条回复，识别 `agent_turn` 的 `outcome`（`done`、`error`、`yielded` 等）与 `system_card`（`agent_stopped`、`matter_delivery`、`matter_candidate_review`），取最新可证终态。
* **输入归档与重试。** 除下述显式重试外，上述已消费输入中仅有早期锚点而无 `replyTo` 的行及 `threadTarget.kind = matter` 的行只记 `archive`，不建 `turn_attempts`，不重放。`explicitRetries` 仅在 `n <= through` 且有明确历史终态回执时按真实终态落库，否则记 `unknown`，不得据此自动重放。
* **旧唤醒与协调日志。** `wake_matter_thread` 出箱行已耗尽重试（`wakeRetry.exhausted = true`）或所属 Matter 已终态（`delivered` / `cancelled`），以及归属已结束历史 run 或终态 Matter 的旧 `coordination-v2` 日志，均记 `archive`。其余在途或活跃 Matter 的未知状态行仍记 `unknown`。

### 8.2 #58 维护别名判据

按 workspace、Bot、matter、brief、session、epoch、attempt 分桶，比较 ended_at、started_at、执行终态、核验 revision、报告/提交与 Evidence 清单摘要。只允许 updatedAt、由其派生的 resultRevision、可由清理证明的 deliveryBinding 资源字段和 liveIsolationLost 有差异。必须有位于两活动之间的匹配工作树 GC 收据，核 taskHead/base、无代码变化、非 discard、无新 Worker 启动/结束、无新用户决定、无新提交或复审。未执行且未改变任务的前台输入单独保留。时间相近或相同标题均不足。缺任何必要证据、矛盾或存在两个有效正文则 unknown、禁自动收尾、人工核对。

Round 52 离线审计 样例应重放 18 → 19 → 20。验证 18 的 wake 与 M 的同 turn reply、246 和 H 旧段 12868 的 card、replyMessageId、summary 一致，才将 18/246 设 canonical、20/247 设 maintenance alias。保留 247 三次 MODEL_UNAVAILABLE、空壳、unknown 和 notice.sent 的原始审计，只撤销伪 retry 和重复轨，引用 246 的已交付正文；execution completed、verification_failed、收尾已完成、主聊已落盘，阅读未知。旧活动 9/11 的已答拍板和 59/60 问答照录。禁止给历史补签成功或把最近一条 M 回复移借新代。报告不足以代替迁移时重新验源。

### 8.3 影子与单写者

* Shadow Verifier 仅使用复制快照、只读源、隔离目标、固定时钟、无网络/模型/工具/通知/派单适配器。比较每 workspace 的号码和 ID 集、各终态直方图、每代结果、活动与映射覆盖率、未答、已答未观察、未交付、待恢复输入、未决 gate、未知操作、引用可达性、原文摘要、Grant/Evidence 与 alias 去重计数。逐键差异清单，旧总数 = 映射 + 别名 + 归档 + 隔离，每行唯一归类。第二次导入业务 diff=0，缺引用不能比源多，未解释差异阻断该工作区切流。已登记且证据不足的活动中 unknown 按 §10 局部暂停新派单，开放只读对账。
* matters.sqlite 是共享库。先由所有入口都理解的版本守卫停旧 daemon/CLI 直写，取得全库独占升级锁，校验无旧写者，再短停全局完成一次结构激活。不能在同一物理文件边升 pragma 边让旧进程写其他 workspace。大表预建在隔离候选库，冻结期间追平所有域（含 waits、gates、fences 和非任务数据），关连接、checkpoint、验证并同步后同卷原子换库（无活跃 WAL，切换清单与目录同步落盘），保留一致备份。未启用 workspace 暂停或只读，不交还旧泵。
* 每 workspace 排空或冻结在途，已启 Worker 必须能按原 token 重新附着或先停止证明；不明外部效果隔离。截末水位、补变更、重跑差异，事务切 marker active、writer generation+1、owner、租约，旧 token 禁写且新宿主先对账后发。停机中断按切换清单和哈希识别整套库，绝不混配 WAL。未切流可无条件丢候选恢复原写者。切后停派、冻结全部受影响 workspace，核对新增事件/文件/外部效果，零新增或经验证完全无损反投才整套恢复，不降 pragma；否则保持新版只读并前向修复。原件只读至少 90 天且跨两次稳定发布，二者取晚，回退期后单独批准清理，依法擦除和用户删除优先。
* **切流后前向重迁。** 修正迁移规则后，在离线双锁下执行 `peer doctor migrate-v10 --confirm-offline-isolation --reimport-from-v9-backup`。须核实 `v9.backup` 摘要与 `cutover-manifest.json` 的 `source` 一致，且当前 v10 库自切流以来零新增用户或业务写入。任一条件不满足或无法证明即拒绝覆盖，保留现库。通过后从原始只读 `v9.backup` 向隔离候选库重新全量导入，影子验证通过后按上述单写者协议同卷原子换库，原备份继续按上述至少 90 天的规则归档。

## 9 · Wave 1–5 与混沌验收门禁

每波基于上一波已合入的列车提交，记录 HEAD、Tree 与差异。按[发版流程](../../playbook/release-process.md)执行 L0，含受影响 crate 编译、fmt、clippy、单测、零 unsafe、相关包测试、定向冒烟、architecture:check 与 ui:check。交互改动附隔离 Electron 双主题截图、DOM 和计算样式断言。前三波生产仍由旧宿主独写，新写者只可在测试宿主和隔离副本构造。

|波次与依赖|修改面、可删除范围、生产量估算|L0 与注入（以下均待跑）|
|---|---|---|
|1 契约冻结，依赖正式 ADR|crates/peer-protocol、packages/protocol、P/matter/contract.rs、tools.rs、P/supervisor/gate.rs、T/model_config.rs、T/control_mcp、C/project_host.rs。先加 DTO、纯门禁和错误分类，不提前宣告新能力。删重复错误映射。+500/−150|相关 crate check、协议双向 fixture、旧字段缺省、冲突操作键、L1/L2、五类 loader 故障和脱敏快照|
|2 事务内核，依赖 1|S/matter.rs、S/matter/*.sql、S/segments.rs、P/matter/execution.rs、P/supervisor/parent_coordination.rs。测试工厂接 v10，生产仍 v9，不在普通 open 提前升库。+1,050/−100|v1–9 逐级副本、损坏和未来版本、FK/唯一索引、并发 CAS、问答乱序、3/6、lease 过期、GC 禁写、落轴中断|
|3 隔离宿主和迁移演练，依赖 2|P/host.rs、P/runtime_binding.rs、P/provider.rs、P/matter/host.rs、P/quiet_feed、C/project_host.rs、C/project_bot_read.rs、S 导入器与 legacy_archive。新调度、selector、投影、影子验证只接隔离实例。+1,300/−250|复刻 #58 和长历史，隔离探针、外部 session 断连、重启、尾段别名、重复导入、停写/回滚演练。此波末必须完成 §10 原型复核|
|4 **唯一切换点**，依赖 3 和原型|一笔合入逻辑主聊 + v10 单写入口 + 宿主调度 + 投影 + 旧协议降维，P/S/C/T、D §5、E 白名单、CLI、client-core、FFI 同步。删 §7 在线创建、扫描、补偿与 UI 反推，不保留可热切回的写开关。+750/−3,200|全相关 crate check/test、TS typecheck、原子切流、旧二进制拒写、跨端兼容、隐藏 Electron 四面、真逐字流、群聊/总线/Wait/cron 回归|
|5 收尾和发版门禁，依赖 4|移除余下不可达旧写 API、过时脚本期待值与旧 schema 生成捷径，保留旧格式读取 fixture。scripts/prepare-macos-cli-helper.mjs、apps/desktop/scripts/verify-packaged-runtime.cjs、apps/desktop/scripts/bot-shell-electron-smoke.mjs:170–172,591，scripts/live-golden-path/scenarios-matters.mjs:130–149。+200/−430|故障矩阵全回放、发行候选签名与移动测试、性能、擦除、回退、源码负向检索。按 §9.2 本地先测、定版再 CI|

第四波风险最大。可在临时集成分支拆成只可编译的内部提交，但列车仅接收完整原子切换。每波留候选 hash 和结果。旧 outbox 删前核 P/matter/host.rs:446–450,600–690 的 dispatch_run/stop_run → 受围栏控制操作，emit_decision_gate、emit_delivery_light_card、emit_run_failure_receipt、emit_candidate_review_receipt:* → timeline，memory_delivery_candidate 保留记忆专属处理和同源幂等，不得唤醒 Bot。新 kind 无映射则阻断迁移。P/matter/host/verification.rs:10–185 静态核实共 14 个 return Ok(None)，逐项覆盖 profile 不活跃、M 归属、active 归属、非法/环、沿途越权、断链、过长、无库、无 run、当前性综合条件、外层空、origin 不符、route 空、卡 ID 不符。旧链错误仅迁移时出现，生产区分拒绝、过期、缺源、冲突和可重试，不沿用空值批量 supersede。

`open_live()` 热路径只做 O(1) 的结构、版本与 WAL 只读轻验，缓存 `(dev, ino, schema_version)` 指纹，全库 O(N) 的 `PRAGMA integrity_check` 与 `PRAGMA foreign_key_check` 仅在离线迁移、恢复与 `doctor` 路径执行。R08 验收覆盖 70 MB 以上老库秒级冷启动，含历史终态 Matter 的静默工作区空闲单核 CPU 须低于 0.2%。

### 9.1 十二组故障注入规格

测试名均为拟建规格。Rust 使用临时独立 home、真实 SQLite WAL 和分段文件、可控时钟与子进程 failpoint；隐藏 Electron 接真实测试宿主及确定性引擎 Adapter，禁改用户数据。每次输出候选 SHA、随机种子、脱敏事件顺序、行数和关键关联 ID，失败保留最小可重放快照。

|测试组|注入与可判定断言|
|---|---|
|R01 gc_replay|从 18/19 和当前 active run 出发，重放 auto_gc、标题、读游标、idle 各 100 次，另测后继等待。result、review、收尾引用、mail、outbox、待办均不变，仅资源/视图增版。新 epoch 真执行仅 1 settled，重复回调 0 新行。覆盖 P/matter/host.rs:2455 原测试未覆盖的当前代|
|R02 alias_proof|18/20 + 246/247 正例只呈现 246，247 三失败可查。分别去掉收据、改 epoch、report hash、ended_at、补改变该任务的用户决定或第二提交，均不猜合并。alias 计数、原始行 hash 不变|
|R03 loader|同 H 首次成功，第二次注入 helper 缺失、明确拒绝、内部超时、配置读取失败、模型不匹配。各重复同码两次，换段、重启、切视图、分页缺项；五种 code 正确，attempt 各自可查，未启动无 turn。另测外层超时、取消、OAuth、空记录、verifier 故障。后台同因一探针，前台独立，敏感 canary 在 DB/日志/UI/模型输入零命中|
|R04 race|屏障同时释放 GC、前台输入、3 Matter 的 question/settled、重复 Wait 与旧 lease。预留前台位先准备，不等后台完成。不同 matter 的唯一哨兵文本不可串入其他上下文，旧 token 无提交，队列无忙循环，顺序和回复目标可重建|
|R05 kill/reopen|① result+mail 提交后、认领前杀进程；② 收尾响应已获、结论事务提交前及提交后各杀一次；③ JSONL 完整同步后、索引/ack 前杀。另测半行、磁盘满、切段、索引缺失。重启两次每 run 一结果、每锚一可见行、无重复外部效果；模型未知不盲重做，未交付可见可修复|
|R06 permission/mail|本 Bot 主聊读 #58 有 grant 与 Evidence；异 Bot、异 workspace、伪造 source、撤权、取消后迟答、跨 epoch、错 reply_to、同键异参拒绝。重复认领/答复只一次。无进展第 3 轮、总第 6 轮后禁止下一次自主重派，重启不清零，owner 真介入才重置。升级无权、旧进程未停均拒绝|
|R07 contracts|参数化 3 契约 × 2 权限 × 2 隔离 × 5 引擎，按 §6 预期接受或派前拒绝。调研类覆盖主仓脏树不阻断、无末尾 JSON manifest 的自然 Markdown 有效报告直通主 Bot、空/错误壳阻断；条件修复覆盖无改动干净直通、主仓脏树不阻断、托管 worktree 改动校验与可选 commit 对齐；补丁类覆盖托管 worktree 绑定/脏树/未跟踪/空提交/diff 与 HEAD 一致/可选 commit 对齐。默认 `independent_verifier_not_required`（仅显式 `requireIndependentVerifier: true` 或浏览器交互证据复核才走 L2），L1 blocked 时 verifier 调用 0 且 UI 仅展示具体工作树事实与后续动作（无「重新核验 (1/3)」），L2 四态独立，外部早交再断流、ACP refusal、CLI 非零均不发布。升级后重验契约|
|E01 失败卡恢复|真实 Electron 回放 R03 五类错误，重试双击、再败、取消、换段、缺页与重启后仍按同一输入展示最新动作。无正文可读原因和详情，无空头像。仅明确接替或取消可退卡。|
|R08 migration/perf|66,668+ 与十倍历史，含 H alias、多 H、WAL 未 checkpoint、半个 marker、同源变化、旧写者抢锁，逐批中断再导入，前后差集零。打乱多条 sibling 与主链同毫秒消息的导入顺序，重复导入后按 §8.1 三元键逐条比对，序号与锚点稳定、两份来源元数据齐全、物理别名只计一次、原文件摘要不变。跨项目、跨 Bot、M、Worker、群聊、detached 零混入，损坏及归属不明段均为 unknown。固定尾页读段数不随总量增，报告冷暖 p50/p95 和字节，建议暖尾 p95 <50ms。空闲预热后 10 分钟进程 CPU 时间差/墙时 <0.002，零空轮询、无定期任务唤醒；有到期计时器单列|
|E02 single_projection|同一 snapshot 在主卡、详情/右栏、静默轨、底部断言同 resultId/attemptId、动作与语义，ack 前后各截图，迟到旧响应和丢页不能退卡。无空头像裸详情、原始英文枚举、重复收尾；切中英、暗亮、键盘 Enter/焦点、无权限历史、NO_REPLY。令两个 sibling 使用相同消息 ID，验证旧任务引用与深链各自命中 L 内正确锚点，同毫秒跨页无重漏。只有当前授权 L 有聚合轨，旧 M 深链只读归档，其他排除域无聚合权限。|
|E03 stream/compat|逐字中文、emoji、工具边界中途断连 reattach，已见文本无重复无缺字。CLI --json、iOS/Android 旧镜像、Electron 老协议、群聊、bus、无 Matter wait、cron、清理和拒绝擦除 unknown 全回放。用量库阻塞不阻执行|
|P01 同候选真包|隔离测试账号和合成凭据，记录签名 Team、Identifier、构建号、映像 UUID/哈希及主程序、daemon、helper 的对应关系。Finder 极简 PATH 启动，取钥成功，运行中移动/重命名、旧目录消失，再取钥并完成主聊和后台回执。冷重启重测，旧 daemon、替换 helper、错误签名、无执行权限必须明确拒绝。不能以原目录文件 SHA 代替已加载映像证明，无法认证重定位则记受阻，不签收无缝移动|

### 9.2 rc.55 放行 · 本地先测、定版再 CI

按 2026-12-15 主人拍板，rc.55 的执行顺序以本节为准，覆盖[发版流程](../../playbook/release-process.md)中先跑三端 L2 再交主人实测的旧顺序。门禁内容与证据要求不变。

1. R01–R08、E01–E03、P01 十二组全部通过，迁移无未解释差异，九组旧入口已退役且负向检索通过。
2. 锁定最终组合候选的提交 SHA 与 Tree SHA。本地完成五道零泄漏真包门禁、标准双主题隐藏 Electron 视觉验收及黄金路径 10/10，立即交付同树本地签名真包（macOS arm64 `.app`、`.dmg` 与原生 CLI）给主人实机测试。
3. 主人对该精确树实测后明确回复「测试通过」或「批准发布」并拍板定版，再对同一精确 SHA 集中运行三端全量 L2 CI（macOS、Ubuntu、Windows MSVC）。三端全绿且预合流树与批准树一致后方可合流。复核实际合流树仍一致，才可推送附注 Tag `v0.1.0-rc.55` 发布。

任一步文件树变化，旧批准失效，按新候选从第一步重验并重新交付实测。ADR 定案不授权发布。

## 10 · 已冻结的三项产品边界（2026-12-16 主人拍板）

Item #530（`e8959`）已定案。Wave 4 切换前逐项核对实现与定标原型，偏离则暂停切换。

1. **Frost v2 1:1 交互原型已定标。** 主聊原位保留无正文失败卡、重试和安全详情。后台受阻与署名结论共锚，静默轨同代折叠，底部单行「需要你 … 打开」。验收覆盖明暗、窄宽、键盘焦点、进行中、失败、空态与恢复。单层纸面，复用共享 SVG 和焦点 token，禁框套框、中性蓝焦点和字符图标。
2. **独立直聊 sibling。** 经严格归属验证的同工作区、同 Bot 历史独立直聊按 §8.1 确定性时间顺序直接并入唯一逻辑主聊 L。旧 M 仍只读归档，绝不并入。
3. **活动中 unknown。** 迁移期存在证据不足的活动中 unknown 时，仅暂停该工作区新派单，显示原因并开放只读对账。共享库安全升级后，其余通过校验的工作区照常放行。

## 修订记录

- **2026-12-16（Item #530，`e8959`）**：初版 Accepted，冻结方案 B 架构、三项产品边界与 Frost v2 1:1 交互原型。
- **2026-12-17（Round 54）**：修订 §3.1、§8.1、§8.3 与 §9，补充 v9 同段时间继承、只读归档与未知效果隔离、离线前向重迁与 `open_live()` O(1) 轻验。
- **2026-12-17（Item #530，`e9525`，Round 57 实机复测 `#59`）**：修订 §6、§5.2 与 §9.1，落地子任务核验第一性原理大减法——`research_report` 与 `conditional_fix` 废除强制末尾 JSON manifest 与对用户主仓的 `report_checkout` / `dirty_worktree` / `base_ref` 拦截；`code_patch` 仅留托管隔离 `worktree` 客观事实门禁；验收裁决权收口给主 Bot 与主人（默认 `independent_verifier_not_required`，仅显式 `requireIndependentVerifier: true` 或浏览器交互证据复核时调用独立只读 Verifier）；L1 确定性 worktree 事实阻断时 UI 直接诚实展示具体工作树事实与后续动作，不再展示无意义的「重新核验 (1/3)」按钮。
- **2026-12-17（Item #530，`e9589`）**：补充指向 [ADR 164](./164-general-purpose-task-domain-single-presentation-and-chronological-timeline.md)（Accepted）的向上演进交叉引用，明确本篇单逻辑主聊与 `v10/schema.sql` 零 DDL 存储内核与 ADR 164 七层通用任务域、12 表面单一投影真相源及主聊自然序之间的上下衔接关系。
