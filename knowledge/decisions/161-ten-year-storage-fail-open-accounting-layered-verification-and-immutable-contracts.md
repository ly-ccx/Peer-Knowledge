# ADR 161 · 十年双层存储、Fail-Open 记账、分层核验与不可变执行契约

创建时间：2026-12-14
最后更新：2026-12-17（Item #530 `e9525` 仅在 D3 补充 ADR 163 核验大减法交叉引用）。前次 2026-12-16（Item #530 仅增演进交叉引用）；2026-12-14
决策日期：2026-12-14
状态：Accepted（A 级，Item #475 实机取证，Item #476 主人拍板。实现、迁移与发布验收待完成）

> [ADR 163](./163-single-logical-conversation-unified-sqlite-kernel-and-worker-mailbox.md) 已 Accepted（Item #530），在线替换随 Wave 4 完成。ADR 163 替代 D2–D4、D6 实现中从 goal-plans 推结果修订、从隔离方式推代码门禁的口径。
> 保留记账 Fail-Open、冷热分段 JSONL O(1) 尾读、不可变 ExecutionContract、Validate-Before-Cancel、外部引擎双重交付、L1/L2 正交审阅、非破坏性主轮自修。

[D1 执行与记账](#d1) · [D2 存储](#d2) · [D3 核验](#d3) · [D4 重派](#d4) · [D5 外部交付](#d5) · [D6 回复](#d6) · [D7 实施门禁](#d7)

## 适用范围与证据

本文是下列七项变更的实施依据。源码坐标固定到 [Peer-Agent 46bf19fb3692ea0e79a5767739078de84cb5ec84](https://github.com/ly-ccx/Peer-Agent/tree/46bf19fb3692ea0e79a5767739078de84cb5ec84/crates)，下文 S、P、R、C 分别代表 `crates/peer-store/src`、`crates/peer-project-agent/src`、`crates/peer-runtime/src`、`crates/peer-core-rpc/src`。新增类型、路径与指标均为目标契约。

取证运行包为 Round 35（`e1a1413`），Round 36 未改涉事路径。580 行、1,940,430 字节的会话索引共有 66,668 节点，第 561 行越界。#54/#55 在首次模型请求前 94–98 ms 失败，#30/#46/#47/#49/#50 和后续 #51 未产生独立裁决。主轮连续八次结算失败。样本不构成全产品故障率，缺账不能单独证明未调用模型。

| 既有决定 | 本文改变与保留 |
|---|---|
| [ADR 25](25-runtime-usage-ledger.md)、[ADR 150](150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md)、[ADR 153](153-unified-model-pricing-catalog-and-ledger.md) | D1/D2 取代同步双写、单文件布局与可变累计值。保留四层归因、获准来源、上游去重、冻结价格与分币种口径。 |
| [ADR 152](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md)、[ADR 137](137-web-research-verifier-floor-and-preparation-recovery.md) | D3 只引用所属会话和 Plan/Matter 证据，不复活全局 Evidence 账本。只读免审须显式配置，既有更严核验下限优先。 |
| [ADR 154](154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md)、[ADR 159](159-matter-first-collaboration-bus-and-file-backed-handoff.md)、[ADR 160](160-autonomous-orchestration-waits-cli-worktree-workbench-and-decision-gates.md) | D3–D6 收紧自动交卷、重派和合回资格，延续单 Run/Attempt 引擎冻结、线程原地切换、五原语、`matter_handoff_run`、≤8192 字节文件指针包与 SHA-256、基线交付和另行合入、事件等待、拍板、停止与工作树围栏。活跃租约到期不释放执行 Claim。 |

<a id="d1"></a>

## D1 · 执行与记账隔离

**现状与原则。** R/conversation_host.rs 的 `execute_owned`（1157、1280）、`execute_prepared_interactive`（1778）、`drive_goal_plan`（2237）同步调用 `recover_runtime_usage(None)?`。S/usage_ledger.rs `UsageFiles::open/load`（617–640）依次锁 index、intent、ledger 并读全表。借鉴 [Codex App-Server](https://developers.openai.com/codex/app-server/) 的轮次事件边界，执行完成与用量投影分别出回执。

**契约。** 删除上述启动调用，迁走 P/runner.rs:3476 和 R/session_host/billing.rs:356 的同步恢复依赖。S/conversation_execution.rs:1038、P/runner.rs:6151、R/harness/launch_resources.rs:675、R/harness/transcript.rs:207、301 与 R/session_host/billing.rs:383 的 `record_runtime_turn_usage` 调用全部转入终结事件路径。主轮、内置 Worker、外部 ACP/CLI Worker、Verifier 共用以下流程，均不等待账本锁、SQLite、后台恢复或网络。用量失败不得改变执行、核验、Stop 或重试决策，不得回滚、杀进程、补跑模型或工具。权限、预算策略、执行事实与未知副作用仍独立受控。

1. 宿主在原有轮终结事实中保留可重建的 `UsageReady{conversation_id,turn_id,ended_at_ms,ledger_row}`（非空字符串键、UTC 毫秒、冻结的原账本行，禁止正文与凭据）。轮内多请求先按原口径归并，零用量与未知分开。可选字段序列化失败保留轮身份及缺口码，不能让终结写失败。结束后仅 `try_send` 有界通知，独立消费者在 `usage/outbox/<sha256>.jsonl` 追加 ready/ack，文件名散列长度前缀编码的键，内容核原键。单轮常数次追加。通知满、进程崩溃或 Outbox 写失败由后台按每源已提交游标追赶终结事实，持久化 ready 前不得推进游标。未确认源禁止物理回收。
2. 状态 `ready → appending → projected → ack`。唯一消费者持分片写租约，先追齐分片已提交 LF 末端，再按 `(conversation_id, turn_id)` 点查。缺失才追加并同步事实行。单个 SQLite 事务插入 dedup、仅首次插入时累加 totals、推进分片游标，提交后才 ack。宕在追加与事务之间先补扫尾差。相同键和规范行摘要重放为空操作，不同摘要隔离冲突供人工核实，禁止覆盖。缺索引或迁移未齐时只积压，禁止盲追加。`lifetimeUsage` 与 `runtimeTurnCount` 仅从 totals 读，落后显示水位和待结算，不回写 `conversations/index.jsonl`，废止跨文件三锁 2PC。
3. **故障与验收。** 失败发脱敏 `{key_hash,stage,code,attempt,next_retry_ms,oldest_pending_ms}` 和积压计数，独立告警通道兜底。指数退避 1 秒起，上限 5 分钟加抖动，连续十次转人工可见队列仍低频追偿。人工按轮对照终结、Outbox、分片、dedup 与 totals，复用同一消费者，记录操作者及差异。全盘不可写且原始事实也丢失时显式标记覆盖缺口，不能假造金额或声称已恢复。逐点注入锁超时、磁盘满、崩溃、重复通知，断言四类执行不受影响，有事实的每键最终恰好一次，缺失必告警。

<a id="d2"></a>

## D2 · 会话事实与全局投影

**现状与原则。** S/durable_jsonl.rs:193、229 的 `read/encode` 共用文件级 8 MiB、4096 行及节点预算。S/usage_ledger.rs `scan`（435、452、698）重算前缀。S/history.rs:458、759、813 的 `fold_committed` 被精确恢复及按类型尾读复用，P/host.rs:1539 `settled_user_inputs` 也遍历历史。实机一条线程已达 12,740 行、11.65 MB。借鉴 Codex CLI 分会话 rollout、[OpenCode 本地存储](https://opencode.ai/docs/troubleshooting/) 与 Claude Code 会话日志的职责划分。Peer 自行规定追加事实、SQLite WAL 投影和无全局会话写锁，外部实现细节不构成兼容承诺。

### D2.1 · 单条限额

删除两个 API，复用 `scan_records` 和逐行有界编码。`RECORD_LIMITS` 保持每条 8 MiB、65,536 nodes、深度 64，逐行重置。禁止任何整表累计字节、节点或行数硬顶。保留取消、身份复核、非对象拒绝、半行拦写、原子替换与目录同步。Wave 1 必需的旧快照改写流入同目录临时文件，不能攒全表。

| S 下调用点 | 迁移语义 |
|---|---|
| usage_ledger.rs:582、637 | 旧 intent 只在后台按前后值、行及前缀校验恢复，保留不确定项 |
| session_delete.rs:158–159、241–246、513 | 流式过滤并保留原删除事务恢复，切换后发墓碑，删除会话不删账 |
| goal.rs:240、389 与 goal/{explorer,mirror,ordinary_create,runner,task_update,tool_view,approval}.rs | 逐行折叠，保留计划版本、变更通知和测试夹具 |
| approvals.rs:682、707–708 | 按工作区与审批身份折叠，只编码增量，另移除跨行 encoded_budget 累扣，保留单条验证 |
| presentation.rs:104、133，context_accounting.rs:141、163，legacy_evidence_fixture.rs:431 | 同步迁移别名调用、展示、上下文与旧夹具 |

`architecture:check` 检查定义和导入别名，Rust 测试覆盖每条路径的大文件、单条越界及末行截断。禁止换名恢复累计限制。

### D2.2 · 可重建库与迁移

新库固定为数据根 `store-index.sqlite`，独立版本 1。S/matter.rs:54–55 与 matter/decision_gates.rs:276 对应 `project-runtime/matters.sqlite` v8，S/bot_bus_store.rs:124、161 与 bot_bus_schema.sql:63 对应 `coordination/bot-bus.sqlite` user_version 2。S/usage_index.rs:25、248–258 实为 `usage/runtime-usage.sqlite`，`PROJECTION_VERSION=3` 是投影版本。没有另建 `usage_index.sqlite` 或 `bot_bus.sqlite`。不跨库 ATTACH、联锁或改变这些库的迁移序。

每连接设置下列 PRAGMA 并核对返回，建表仅在新代执行。时间为 UTC 毫秒，offset 从零起算，长度含 LF，摘要为小写 SHA-256 hex。payload 保存经原类型校验的完整 JSON。会话删除保留墓碑，账本不依赖会话外键。

```sql
PRAGMA journal_mode=WAL;
PRAGMA synchronous=NORMAL;
PRAGMA busy_timeout=5000;
PRAGMA foreign_keys=ON;
PRAGMA wal_autocheckpoint=0;
BEGIN IMMEDIATE;
CREATE TABLE schema_meta(
 id INTEGER PRIMARY KEY CHECK(id=1), version INTEGER NOT NULL CHECK(version=1),
 generation INTEGER NOT NULL CHECK(generation>0),
 state TEXT NOT NULL CHECK(state IN ('building','ready','degraded')));
INSERT INTO schema_meta VALUES(1,1,1,'building');
CREATE TABLE migration_markers(
 source_kind TEXT NOT NULL, relative_path TEXT NOT NULL, file_id TEXT NOT NULL,
 generation INTEGER NOT NULL, committed_offset INTEGER NOT NULL CHECK(committed_offset>=0),
 rows_seen INTEGER NOT NULL CHECK(rows_seen>=0), sha256 TEXT NOT NULL CHECK(length(sha256)=64),
 complete INTEGER NOT NULL CHECK(complete IN (0,1)),
 PRIMARY KEY(source_kind,relative_path,generation)) WITHOUT ROWID;
CREATE TABLE conversations_index(
 conversation_id TEXT PRIMARY KEY NOT NULL, workspace TEXT NOT NULL,
 updated_at INTEGER NOT NULL, active INTEGER NOT NULL CHECK(active IN (0,1)),
 revision INTEGER NOT NULL, deleted INTEGER NOT NULL CHECK(deleted IN (0,1)),
 payload TEXT NOT NULL CHECK(json_valid(payload)));
CREATE INDEX conv_recent ON conversations_index(workspace,deleted,updated_at DESC,conversation_id);
CREATE INDEX conv_active ON conversations_index(workspace,active,deleted,updated_at DESC,conversation_id);
CREATE TABLE goals_index(
 workspace TEXT NOT NULL, goal_id TEXT NOT NULL, revision INTEGER NOT NULL,
 status TEXT NOT NULL, updated_at INTEGER NOT NULL, payload TEXT NOT NULL CHECK(json_valid(payload)),
 PRIMARY KEY(workspace,goal_id)) WITHOUT ROWID;
CREATE INDEX goals_recent ON goals_index(workspace,status,updated_at DESC,goal_id);
CREATE TABLE approvals_index(
 workspace TEXT NOT NULL, approval_id TEXT NOT NULL, revision INTEGER NOT NULL,
 status TEXT NOT NULL, updated_at INTEGER NOT NULL, payload TEXT NOT NULL CHECK(json_valid(payload)),
 PRIMARY KEY(workspace,approval_id)) WITHOUT ROWID;
CREATE INDEX approvals_pending ON approvals_index(workspace,status,updated_at,approval_id);
CREATE TABLE usage_dedup(
 conversation_id TEXT NOT NULL, turn_id TEXT NOT NULL, shard TEXT NOT NULL,
 byte_offset INTEGER NOT NULL CHECK(byte_offset>=0), sha256 TEXT NOT NULL CHECK(length(sha256)=64),
 PRIMARY KEY(conversation_id,turn_id)) WITHOUT ROWID;
CREATE TABLE conversation_usage_totals(
 conversation_id TEXT PRIMARY KEY NOT NULL, runtime_turn_count INTEGER NOT NULL CHECK(runtime_turn_count>=0),
 lifetime_usage TEXT NOT NULL CHECK(json_valid(lifetime_usage)), last_event_ms INTEGER NOT NULL);
CREATE TABLE conversation_segments(
 conversation_id TEXT NOT NULL REFERENCES conversations_index(conversation_id),
 segment INTEGER NOT NULL CHECK(segment>=0), relative_path TEXT NOT NULL UNIQUE,
 sealed INTEGER NOT NULL CHECK(sealed IN (0,1)), committed_bytes INTEGER NOT NULL CHECK(committed_bytes>=0),
 message_count INTEGER NOT NULL CHECK(message_count>=0), generation INTEGER NOT NULL,
 PRIMARY KEY(conversation_id,segment)) WITHOUT ROWID;
CREATE UNIQUE INDEX hot_segment ON conversation_segments(conversation_id) WHERE sealed=0;
CREATE TABLE conversation_tail_index(
 conversation_id TEXT NOT NULL, seq INTEGER NOT NULL CHECK(seq>0), segment INTEGER NOT NULL,
 message_id TEXT NOT NULL, kind TEXT NOT NULL, byte_offset INTEGER NOT NULL CHECK(byte_offset>=0),
 byte_len INTEGER NOT NULL CHECK(byte_len>0), sha256 TEXT NOT NULL CHECK(length(sha256)=64),
 PRIMARY KEY(conversation_id,seq),
 FOREIGN KEY(conversation_id,segment) REFERENCES conversation_segments(conversation_id,segment)) WITHOUT ROWID;
CREATE INDEX tail_kind ON conversation_tail_index(conversation_id,kind,seq DESC);
CREATE INDEX tail_id ON conversation_tail_index(conversation_id,message_id);
CREATE TABLE input_settlement(
 conversation_id TEXT NOT NULL, input_id TEXT NOT NULL, attempt_turn_id TEXT NOT NULL,
 terminal_seq INTEGER NOT NULL, outcome TEXT NOT NULL,
 PRIMARY KEY(conversation_id,input_id,attempt_turn_id),
 FOREIGN KEY(conversation_id,terminal_seq) REFERENCES conversation_tail_index(conversation_id,seq)) WITHOUT ROWID;
COMMIT;
```

**事实来源与代际切换。**

1. 单宿主获取数据格式写者租约，拒绝不识别该格式的旧写者并存。按源短锁钉住只读基线和已提交长度，旧可替换快照用同卷快照或锁内复制，写入转向每实体追加日志 `store-events/{conversation,goal}/<key_hash>.jsonl`。每条含 `{workspace,id,revision,op:upsert|delete,payload,committed_bytes}`，revision 从基线 0 单调加一，删除保留墓碑。先同步正文再发布提交边界，未提交尾部不可见。审批仍以原作用域追加日志为准。读写单实体时按基线加后续版本折叠，跨实体删除保留事务提交标记，仅已提交组可见。没有独立事实源就禁止切换。
2. 清单逐一登记 `conversations/index.jsonl`、`conversations/<id>.jsonl`、`goal-plans/index.jsonl`（S/goal.rs:209、236，不能只找 `goals/index.jsonl`，后者仅作存在且验证同格式的别名）、`project-runtime/<workspace或_unscoped>/approvals.jsonl`（S/approvals.rs:426–438）、旧 ledger、Outbox、各分片、各段及事件日志。禁止跟随链接，校验打开后身份、工作区和提交边界。旧 intent 先按 D1 恢复到独立增量，原文件保持只读。历史累计与可重放行逐模型核账，确有无明细期初量时冻结有凭据的差额为独立基线，仅应用一次，歧义展示差异并待对账，禁止旧总量再加全本。
3. **建空库绝不等于已导入。** 无 marker、complete=0、身份或边界不符均继续导入。后台逐批事务提交行、计数与 LF offset，摘要为该次快照原字节 SHA-256，流式计算，完成才写真实摘要（未完成用 64 个零）。增量热写另按已消费偏移和末行摘要校验，禁止每笔重算快照。崩溃续跑校验已导入前缀，换代或缩短重建该源映射，移除旧贡献再重放。清单、摘要、计数、外键、逐键内容与聚合均核对，短暂围住发布水位，追齐增量后同事务置 complete 与 ready。缺源与空文件分开报告，坏行保存位置与原件，不能跳过后宣告完整。
4. **故障。** 启动仅打开并校验版本及元数据，后台执行 `quick_check`、长度和水位核对。`SQLITE_CORRUPT`、`SQLITE_NOTADB`、截断（含零长重开丢失 meta）触发单飞重建。停该代连接、撤销读租约，独占维护锁下先持久化隔离清单，再将主文件及 WAL/SHM 分别同卷原子改名为各自 `*.corrupt-<ts>`，同步目录，崩溃按清单补齐，禁止混代打开。新代在临时库全量重放，关闭并确保 WAL 已落主库后原子发布，保留坏库。BUSY 退避，磁盘满告警，更高版本只读拒写，均不得误判坏库。
5. **降级与验收。** 导入或重建不占启动屏障。点读可用核过的旧代加增量或按源流式兼容，列表返回覆盖水位、`partial` 和继续游标，无法证明完整则 `index_rebuilding` 可重试，禁止空表冒充无历史。权限、审批和恢复必须回源核实，否则暂停该动作，记账继续排队。写入仍按事实源提交。逐批断电、仅空库、旧库置零、损坏 WAL、并发追加后核验逐源摘要、逐键值、删除及审批状态完全一致。回退只能切回能读新日志的上一代或离线验证后导出兼容快照，禁止直接启旧写者。

### D2.3 · 分月用量

以终结时间 UTC 选 `usage/requests-YYYY-MM.jsonl`，当月正常追加，迟到重试回原月。旧 `usage/requests.jsonl` 永久只读导入。S/usage_ledger_contract.generated.rs:4 的 SCHEMA_VERSION 常量为 1，不能当作所有历史行的版本。保留 v1 读取与 ADR 153 v2 费率、目录版本、费用性质、币种和 USD 兼容字段。totals 复用 S/usage_ledger.rs:354–386 的 byModel、计数及 token 算法，按币种和性质分桶，未知不填零。D1 的增量游标记录每分片已处理 LF 水位，最后一条 dedup 位置仅辅助定位，不能越过未核实的重复行。重启仅核文件身份、长度及边界片段，缺口转后台处理。

```sql
CREATE INDEX usage_position ON usage_dedup(shard,byte_offset DESC);
CREATE TABLE usage_cursor(
 shard TEXT PRIMARY KEY NOT NULL, file_id TEXT NOT NULL,
 next_offset INTEGER NOT NULL CHECK(next_offset>=0), boundary_sha256 TEXT NOT NULL CHECK(length(boundary_sha256)=64));
```

`usage_cursor` 每批与 D1 事务同写，优先于位置推导。S/usage_index/source.rs:34 从固定单文件扩展到旧文件及严格合法月份的常规文件，首次枚举、分片发布通知和周期补发现。S/usage_index.rs:398 `scan` 沿 ADR 150 独立增量游标读取，按同轮去重后再执行原 upstream key 跨层消重。该库独占跨 Runtime 来源、成本查询和目录重算，store-index 只管轮幂等及会话累计。验收跨年、迟到、重复、半行、同 inode 截断和重定价，原行字节保持不变。

### D2.4 · 分段与恢复

- 每会话独立写锁。`conversations/<id>/active.jsonl` 达 **2,000 条已提交消息或 8 MiB** 时在当前完整提交边界封存，禁止拆行拆事务。先同步文件和含段号、范围、摘要的轮转意图，再同卷 rename 到 `seg-000001.jsonl`（递增，最少六位），创建新热段，目录同步后追加 manifest 提交事件，再投影，清意图。恢复按文件身份、摘要和阶段继续，冲突隔离，不覆盖冷段。旧读者固定已开句柄或重取 manifest。
- 老 `conversations/<id>.jsonl` 先作为逻辑段 0 原位读，后台建偏移，阈值前沿用原路径。已达阈值则在下一提交前将已提交前缀封为第一冷段（可超阈值，优先同卷不可变硬链接，否则校验复制），旧路径保留只读，manifest 声明别名只导入一次。未提交尾部先按原恢复规则处理。新写只入 active。
- 每提交维护递增 seq、字节区间、行摘要和类型。`before` 为宿主签名的 `(conversation_id,history_epoch,exclusive_seq)`，epoch 在破坏性改写时变，轮转不变。首次取快照末序加一，按 `seq < ? ORDER BY seq DESC LIMIT ?` 查 1–100 条，按段合并 Seek，核已提交界限与摘要后按正序输出，下一页取最小 seq。单次最多热段和两个相邻冷段，超出返回短页和游标。按 kind 使用覆盖前缀直接定位相关段，稀疏时不逐段探测。过期或跨域游标拒绝，工具调用与结果保持关联，禁止孤立结果进入模型上下文。
- `read_committed_message` 按 ID 至多查两行，重复不授权。`read_recent_committed_by_kind` 用 tail_kind。`settled_user_inputs` 将原折叠器按提交增量运行，按输入和显式 retry turn 查 input_settlement（旧无 attempt 用空串），回查 terminal_seq。保留 user done/stopped、旧卡、wake 排除、429、认证失败、held 与失败重试判据，迟到旧 attempt 不结算新输入。缺水位先补增量，未知不得重跑。全量 `fold_committed` 只用于离线校验、重建或确需全历史的显式操作。
- **复杂度与验收。** O(1) 指固定页和固定待恢复输入下的文件打开与定位次数。B-tree 实际 O(log n + k)，另计返回字节与 k 个输入。冷启动未建索引显式降级。与旧折叠逐条比对，跨段并发翻页无重漏，100 MB 以上历史记录读取偏移证明不扫前缀。

### D2.5 · 长寿运维与容量

后台每 60 秒或 WAL 达 64 MiB 触发 `PRAGMA wal_checkpoint(PASSIVE)`，长读钉页时退避并报告滞后，前台禁止 TRUNCATE。可用空间低于 15% 提示并暂停非必要重建，低于 5% 告警、收缩缓存，协调 ADR 160 工作树 GC，仅回收已授权且围栏通过的对象，禁止删除事实、待补偿项、未知 Claim 或脏树。以下为 5–10 年目标，按 D7 口径验收。

| 数据量 | 热路径 p95 |
|---|---|
| 500 万及 1,000 万会话 | 主键点读、单行更新分别 < 3 ms |
| 5,000 万轮 | 去重 < 1 ms，正常热键点查 < 0.5 ms |
| 单会话 50 万及 100 万条 | 尾读、翻页、恢复各 < 5 ms |

<a id="d3"></a>

## D3 · 分层核验与四维状态

> **演进交叉引用（2026-12-17，Item #530 `e9525`）**：[ADR 163 §6](./163-single-logical-conversation-unified-sqlite-kernel-and-worker-mailbox.md#6--正交三轴交付契约与核验第一性原理大减法) 已将 `research_report` 与 `conditional_fix` 从强制末尾 JSON manifest 与用户主仓脏树检查中彻底解耦，并把 `code_patch` 的验收裁决权收口至主 Bot 与主人（仅保留托管隔离 `worktree` 客观事实门禁，默认 `independent_verifier_not_required`，显式 opt-in 或浏览器交互证据复核才调独立 Verifier）。本节历史上下文与 `VerificationV2` 正交四态不变量保持不变。

**现状与原则。** P/supervisor/verification.rs:353–367 将 Err 写为 `passed:false` 并归入 failed。采用自动化检查先于独立审阅的两级流水线，区别于发版 CI 分层与用量层级。禁止用单一布尔值驱动界面或授权。

```rust
enum ExecutionStatus { Queued, Running, Completed, Failed, Cancelled, Interrupted }
enum DeliveryValidity { Valid, Incomplete, ErrorStubRejected, Missing }
enum DeterministicGate { Pending, Passed, Blocked { codes: Vec<String> } }
enum SemanticVerification {
    Passed,
    Rejected { failed_criteria: Vec<String>, missing_evidence: Vec<String>,
               summary: String, risks: Vec<String> },
    InfraUnavailable { stage: String, error_code: String, retryable: bool, sanitized_detail: String },
    Skipped { reason: String },
}
struct VerificationV2 {
    revision: String, execution_status: ExecutionStatus, delivery_validity: DeliveryValidity,
    deterministic_gate: DeterministicGate, semantic_verification: Option<SemanticVerification>,
}
```

**JSON 契约。** 四维字段与 revision 必填，禁止额外字段。以下 TypeScript 精确描述 JSON 形状。前两维为 snake_case 字符串，后两维使用 serde 内部标签 `state`，键和值同样 snake_case。null 表示尚无裁决，禁止映成跳过。

```ts
type VerificationV2 = {
  revision: string
  execution_status: "queued"|"running"|"completed"|"failed"|"cancelled"|"interrupted"
  delivery_validity: "valid"|"incomplete"|"error_stub_rejected"|"missing"
  deterministic_gate: {state:"pending"|"passed"} | {state:"blocked",codes:string[]}
  semantic_verification: null | {state:"passed"}
    | {state:"rejected",failed_criteria:string[],missing_evidence:string[],summary:string,risks:string[]}
    | {state:"infra_unavailable",stage:string,error_code:string,retryable:boolean,sanitized_detail:string}
    | {state:"skipped",reason:string}
}
```

1. 执行态依次显示排队、执行中、已结束、执行失败、已取消、中断。交付态显示有效、待补全、疑似错误存根、未交卷。仅 Completed + Valid 可进 L1。待检、通过、待修复分别对应 Pending、Passed、Blocked，阻断码非空。L1 本地毫秒级、零 LLM，核对身份和版本、报告非空且符合任务必填段、文件摘要和必要 Evidence 可解析、D5 非存根。写任务还要验证目标与基线、HEAD 为基线上新增有效 commit、diff 范围符合授权、含未跟踪文件的工作树洁净。无改动说明可收件，无有效 commit 不给写合回资格。任一失败停在待修复，L2 调用数为零。
2. L1 通过才创建独立核验 Attempt，绑定 revision（Run、交付代次、目标、基线、HEAD、报告与证据摘要的规范元组散列）。Passed 显示「核对通过」。Rejected 显示「核对未通过」及明确判据、缺证、意见，至少有一条失败判据或缺证且摘要非空。InfraUnavailable 显示「核对未执行（系统异常）」和脱敏原因，可重试时「一键重验」调用 P/supervisor/verification.rs:543 `reverify_session`（C/project_host.rs:2185），只重验当前版本，进行中合并重复点击。Skipped 显示「免审/跳过」与策略依据，仅允许有显式免审配置且符合下限的只读任务。
3. **边界与验收。** 唯一写合回候选为当前 revision 的 Completed + Valid + L1 Passed + L2 Passed，仍须原授权、目标、停止围栏及独立合入动作。变化清空旧资格，迟到裁决只留历史。旧 `error=BACKGROUND_HISTORY_LIMIT`、超时、启动失败优先映 InfraUnavailable，缺裁决或无法识别也不得判拒收或放行。旧 true 仅供历史显示，须按当前版本补验。拒收、异常、存根、跳过、缺交付和旧版本逐一断言不能合回，核验解析错误不能计入模型拒收。L1 对固定小型候选（1 个新增 commit、10 个文件、64 KiB 报告）本地预热 p95 < 100 ms，另报大仓成本。

<a id="d4"></a>

## D4 · 不可变执行契约与先检后切

**现状与原则。** P/matter/primitives.rs `dispatch_supervised`:1878、`handoff_supervised`:2231 分流，2313–2326 先取消、关闭并释放，2357–2358、2385 固写 code、false、write。采用最小能力委托和事务式移交，重派只继承或收窄。

```rust
enum ExecutionMode { ReadOnlyResearch, Write }
enum Isolation { None, Auto, Worktree }
struct ExecutionContract {
    execution_mode: ExecutionMode, read_only: bool, kind: String,
    isolation: Isolation, target_repo: Option<String>, base_ref: Option<String>,
    capability_ceiling: std::collections::BTreeSet<String>, grant_origin: String,
}
struct ValidatedContract(ExecutionContract);
enum ContractRequest {
    Dispatch(ExecutionContract),
    Inherit,
    Narrow { drop_capabilities: Vec<String>, force_read_only: bool },
}
```

```json
{"execution_mode":"read_only_research","read_only":true,"kind":"research","isolation":"none","target_repo":null,"base_ref":null,"capability_ceiling":[],"grant_origin":"policy:rev-7"}
```

**真源。** 字段全部必填，Option 用 null，枚举仅 `read_only_research|write` 和 `none|auto|worktree`。kind 必须为现有注册任务种类，示例仅说明序列化形状。ceiling 为按字典序唯一的宿主能力 ID 数组，grant_origin 为可回查授权来源 ID，禁止携带令牌。拒绝未知字段、重复能力及 `read_only != (execution_mode == ReadOnlyResearch)`。只读再剔除全部变更能力。target_repo 为已解析 repo_key，base_ref 冻结为解析后的 commit，auto 同时记录实际隔离结果，不得重算成更弱等级。

- 两入口只调用同一 `build_contract(parent, request, policy) -> Result<ValidatedContract, ContractError>`。私有构造、只读访问器、禁止从 wire 直接反序列化为已验证类型。首次 dispatch 仅无 parent 可用。Matter 创建事件保存初始契约，各 Run 创建事件保存有效契约、父摘要和规范 JSON SHA-256，run meta 为镜像，Attempt 固定引用。handoff 只从当前持久化 Run 取 parent，缺失时仅可由可验证的原始 Matter 和派发回执无歧义回填，否则阻断。Inherit 逐字段继承，Narrow 仅减集合或降只读并重新核对策略。独立 `upgrade_request` 显示差异，重新解析目标、隔离、Runtime 与授权，批准后另立新根契约关联原 Run，禁止修改旧记录或转授旧 Grant。
- **预检。** `requested → prepared → stopping_old → activated`。先在候选上校验契约、运行时就绪与能力、授权有效期、目标和基线、隔离与可准备性。P/worktree.rs `bind`:988–999 对需要仓库的多仓歧义返回 `needs-target`、候选 repo_key 和原因，禁止猜测。无需仓库的只读任务不强加写绑定。预检不改旧 Run、meta、lease、Claim 或工作树，失败仅清候选。
- **切换。** 在 Matter 写事务按 operationId、原 Run、generation、lease 和策略版本 CAS 预留唯一 successor，持久化 prepared。发 Stop 前重验全套条件，失败撤预留。持久化 stopping_old 后幂等停止，确认旧执行已终结且安全围栏满足，才在同事务关闭旧逻辑运行、转活跃租约、发布新 Run 和启动意图。文件镜像按事件补写。新执行仅凭新代租约启动。停止未知时挂起恢复，绝不双跑或释放未知 Claim。已停后再失败记录可恢复中断，不假装旧进程仍活着。重启按操作记录继续，迟到回执不得越代。
- **同轮防重与验收。** 同作用域 operationId 同参数回原收据，异参冲突。其后在同一事务检查 `(turn_id,anchor_message_id,target_repo,intent_bucket)`，null 目标规范成保留值，intent_bucket 由宿主按任务类型与稳定子目标 ID 生成，禁止用随机调用 ID。作用域内活动预留和 Run 共享唯一约束，直到终态。命中返回已有回执和防重说明。仅显式 `parallel_split:true` 或独立子目标声明可追加分支键，仍受精确幂等和写冲突围栏约束。重放 #53/#54、#51/#52，双并发只开一单。只读重派 100% 保持只读，多仓失败前后旧三项完全一致，每个切换阶段杀进程验证单活。

<a id="d5"></a>

## D5 · 外部 Runtime 双重交付

**现状与原则。** P/supervisor/external_worker.rs:594–607 以 completed 和 Matter 存在进入 `auto_submit_external_bound`，#49/#51 的 59 字节孤立 404 成卷。对齐 [Zed ACP prompt turn](https://agentclientprotocol.com/protocol/v1/prompt-turn)、Codex App-Server 的 turn 终态和 Claude SDK 结果事件。适配器先证明协议完成，再判断产物有效。

| 状态与输入 | 唯一允许的后继 |
|---|---|
| streaming 收到显式 `matter_submit`（P/matter/primitives.rs:680） | 校验身份并暂存候选及摘要，返回待确认收据，禁止终态文本覆盖 |
| JSON-RPC transport/error、异常非零退出、结构化 error、流中断、终态缺失或冲突 | transport_failed，拒收自动交付，保留诊断与已暂存候选 |
| ACP `stopReason` 为 `max_tokens`、`max_turn_requests`、`refusal`、`cancelled` 或未知 | 分别归入不完整、拒绝、取消或未知，均不发布 |
| ACP `end_turn`、Codex 已完成且无 error、Claude 成功 result 且非 is_error | 无任何上列错误才进入 protocol_ok。一次性 CLI 另须退出码 0，常驻服务核请求 ID 和完整终态 |
| protocol_ok | 优先显式候选，无显式候选才检终态文本。空白或缺件为 Missing/Incomplete。提问沿原 WaitingForReply，不自动收卷 |
| 候选通过内容与执行身份检查 | 按 Run、episode、revision 幂等发布 `report.md`，显式和兜底共用提交器，随后进 D3 |

**边界与验收。** 自动兜底要求无错误事件、有完整成果段落与证据引用，写任务另需有效变更/commit 或逐条对应任务的无改动理由与检查依据。无改动仍受 D3 限制。仅当去空白后全文 ≤512 UTF-8 字节、没有有效工具轨迹且无新增 commit、整个文本能解析为标准错误信封（如单行 `⚠ … (code 404)` 或仅有 error/code/message 的上游错误对象）才判孤立存根。禁止全文搜索 “404” 或按长度单判。可疑冲突不自动放行，置 `delivery_error_suspected` 待确认，孤立存根为 ErrorStubRejected。原文逐字节留在受控 Run 隔离区，仅授权主体可查，公开诊断脱敏，主 Bot 或用户可要求重交，不得改名直通。复核 episode、lease、停止状态和文件摘要后才原子发布。测试 59B 错误、讨论 HTTP 404 的正常修复报告、先成功后报错、重复提交、无改动和晚到旧代，断言报告内容和发布次数。

<a id="d6"></a>

## D6 · 权威投影与主轮回复自修

**现状与原则。** P/reply.rs `compose_reply`:414、453–503 核项目来源和 `SessionStatusFact`，sources 与 statusClaims 缺少一一对应时返回 `status_claim_required`，一次约 42 秒主轮因此失去有效回复。沿用事件驱动 UI，Bot、Matter、Run、Verifier 状态由 Runtime 根据所属权威事件、租约和已确认回执生成带 revision 的 SQLite 读模型，UI 直接订阅。Matter 身份和事件序仍归 matters.sqlite，Bot 按所属宿主事实更新，禁止从聊天文本或可丢弃 store-index 推导权限和完成状态。

**契约。** `validate → accepted | repair_once → accepted | host_summary`。宿主先保存执行回执，校验失败返回 `{code,source_id?,field,expected_state?,actual_state?,revision,retryable}` 列表，区分 missing_source、missing_claim、invalid_state、fact_mismatch、forged_source。只显示项目内安全 ID，伪造来源仅给序号。按原主轮 ID 持久化一次性修复额度，CAS 消耗后以脱敏允许事实和原文本进行一次纯文本结构修复，`tools=[]`，关闭工具执行器、委派、审批与写入口。只接受文本、sources 和 statusClaims，重新校验最新事实、归属和一一对应，禁止重放整轮。

**故障与验收。** 超时、Stop、越权、第二次错误或版本漂移立即收口。宿主按已确认回执列出已执行动作、可见产物、实际阻碍和未知项，附「回复中的状态引用未能核实，以下为已确认记录」。无回执明确暂无可确认结果。保留安全正文与结果链接，滤去未证实断言，不输出空白或「代理暂时不可用：status_claim_required」。注入缺字段、伪造、状态竞态与断线恢复，验收修复调用 ≤1、额外工具和副作用为零，状态卡不随解释改变。

<a id="d7"></a>

## D7 · 分波实施与硬门禁

**现状与原则。** R/conversation_host.rs:1280、S/history.rs:458、P/supervisor/verification.rs:353 和 `apps/desktop/renderer/src/project-agent/matter/MatterPrimitives.tsx` 跨越执行、事实、判定与展示。采用生产系统常用的先兼容读取、再迁写者、最后收紧消费协议。下表每行一项可独立回归的原子 PR，按序依赖，禁止反向依赖。Wave 1 即执行最终隔离契约，禁止临时调大阈值。

| 波次 | 代码边界 | 可独立验收与回退 |
|---|---|---|
| Wave 1 | R/conversation_host.rs、session_host/billing.rs、harness/{launch_resources,transcript}.rs，P/runner.rs，S/conversation_execution.rs、durable_jsonl.rs、usage_ledger.rs 及 D2.1 全表。Desktop 无改动 | 终结事实与 Outbox 先上线，旧账本冻结，D2 索引未就绪前只积压并展示待结算。兼容读取旧累计快照，禁止新同步写。测试四类执行、别名编译、删除恢复、审批、旧 intent 及队列重启。回退可暂停消费者，不能丢队列或恢复启动锁 |
| Wave 2 | S/history.rs、conversation_records.rs、usage_index.rs、usage_index/source.rs、usage_ledger.rs、goal.rs、approvals.rs、session_delete.rs、新增 S/store_index.rs 与分段模块，P/host.rs、R/conversation_host.rs。Desktop 无直接库访问 | 先影子导入比对，再按代切换、排空 Wave 1 和启用分月写。跑迁移、灾损、容量、并发和恢复差分。失败按 D2.2 回退 |
| Wave 3 | P/supervisor/{verification,external_worker}.rs、matter/primitives.rs、worktree.rs、reply.rs、runner.rs、provider.rs，S/matter.rs 与 matter/control_ops.rs，C/project_host.rs，`crates/peer-protocol/src` 新增 verification.rs，Desktop 上述 MatterPrimitives.tsx 与 `apps/desktop/scripts/matter25-electron.test.mjs` | 双读旧记录、单写 v2，先宿主再 UI。沿 Matter 既有版本迁移器追加 v9 存储契约、预留与裁决，禁止改写 v8，旧端无法安全解释则只读。跑 D3–D6 全部负例、协议往返和双主题。失败关闭新派发或自动收件，不回退权限与合回判定 |

**量化矩阵。** 隔离数据根、同一候选 release 构建、本机 arm64 SSD，记录硬件、系统、SQLite 版本、文件树、随机种子、缓存和并发。每档预热 100 次，随机键 1,000 次，单项分别报 p50/p95/p99 和最坏值，冷启动另报。耗时从存储 API 入到返回，含解码、写事务提交，不含造数。固定每消息 1 KiB、每页 50 条、恢复 10 待处理输入。禁止均值掩盖失败，任何正确性失败直接阻断。

| 场景 | 必过断言 |
|---|---|
| 实机等价升级 | 580 行、66,668 节点及第 561 行越界，保留 12,740 行旧线程。内置 Worker 与 Verifier 首次请求直达受控模型端点并有请求回执，不能只看用量。另测八轮补账 |
| 每次存储候选 | 5,000 行、500,000+ 节点且 >16 MiB 全局索引点读写各 p95 < 3 ms。50,000 条跨月去重 p95 < 1 ms，热查 < 0.5 ms。100,000 消息尾读、翻页、恢复各 p95 < 5 ms。Wave 2 合入前另跑 D2.5 全档 |
| 灾损及竞争 | 人工截断、随机损页、空库、轮转断电后自动隔离并重建，与事实逐键、摘要、总量 100% 一致。10 并发 Worker 同键与异键写，零 SQLITE_BUSY 崩溃、零重复计费、零静默缺口 |
| 控制面 | L1 失败零 LLM、L2 异常可重验且不可合回、只读继承和旧 Run 完好、防双开、孤立 404 拦截及合法报告放行、自修一次无工具。逐项记录反例与正例 |
| Desktop | 隔离数据，隐藏无焦点真实 Electron，Paper / Obsidian 各截图异常、重验中及完成。Frost v2 现有 token 和共享动效，正文「核对未执行（系统异常）」与「一键重验」可见，DOM 和计算样式断言对比度 ≥4.5:1、零框里套框、零蓝焦点，保留键盘可见焦点、阅读位置与减少动效。同步交互矩阵、动效矩阵和改造任务 |

各波按当前列车 L0 执行受影响 crate 编译、fmt、clippy、单测、零 unsafe、相关包和定向冒烟、`architecture:check`、`ui:check`。上述基准属于定向门禁。失败保留输入与候选身份，修复后重跑，不得以计划代替证据。汇总 L2、真包五门和主人实机批准仍按[发版流程](../../playbook/release-process.md)独立执行。
