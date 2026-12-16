# ADR 159 · Matter-First 协作总线、宿主文件化无损交接与五协作原语多引擎平权

创建时间：2026-12-08

最后更新：2026-12-16（Item #530 仅增演进交叉引用）。前次 2026-12-15（Item #523 补充核验受阻回执与状态投影）。前次 2026-12-13（Item #449）。前次 2026-12-13（Item #435 修订 ADR 159，隔离合回卡片动作与聊天输入）。前次 2026-12-12（Item #433 · rc.55 契约对齐）。前次 2026-12-11（Item #380：外部 Worker 规格读取、权限诊断与交卷）

状态：Accepted（含 Item #523 契约修订，架构方案已定案，Phase 1–3 代码实现、三端真包门禁与发布验收尚未完成，随候选版本登记）

> [ADR 163](./163-single-logical-conversation-unified-sqlite-kernel-and-worker-mailbox.md) 已 Accepted（Item #530），在线替换随 Wave 4 完成。ADR 163 替代 D2、Item #387/#523 的隐藏 matter_thread 收尾证明、root/handoff/M 链补投与 JSONL 相邻扫描。
> 保留六态视图、文件化 spec.md/report.md、宿主 diff、五引擎平权、先交付另行合入、NO_REPLY 禁冒名、同代回执唯一与四维独立。

级别：A

基线：Peer-Knowledge `origin/main` `43671cd2d9e0268bddc51a11c59dc8703cdb8724`。代码锚点为 Peer-Agent `c1d58f4ec2b6`。该树的 `crates/peer-runtime/src/harness/worker.rs` 第 123 行在 Codex `Open` 上把 `resume` 固定为 `None`。本篇只登记要解除的契约，不把该行写成已经修改。

本篇的五个动词称为**五个协作原语（Collaboration Primitives）**。它们不是 [ADR 148](./148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md) D1 的五个产品原语（Bots、Chats、Pages、Routines & Skills、Vault）。跨引擎接棒文件名为 `run-brief.md`。它不是 [ADR 151](./151-inter-bot-mail-targeted-broadcast-and-host-resource-lease.md) D2 的邮件种类 `handoff`，也不是 [ADR 144](./144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md) D4 的 Git 合回。

<a id="compat"></a>

## 决策兼容面

| 既有决定 | 本篇判定 |
|---|---|
| [ADR 126](./126-execution-resource-claim-closure-and-unknown-retention.md) / [ADR 127](./127-unknown-outcome-reconciliation-and-delegated-resolution.md) | **保持。** 第 1 类死占用（进程已死、无活句柄、`unknownCalls` 为空）仍由宿主自收口。第 2 类（`unknownCalls` 非空或无法排除活句柄）仍只走 `ask` / `bot_verified`。60 秒心跳不得释放第 2 类执行 Claim。`auto` 重放继续禁止。 |
| [ADR 134](./134-sidebar-tasks-fullwidth-workspace-and-composer-touchbar.md) | **保持壳层，修订阅读面。** Item #228 的侧栏与输入框减法不变。`report.md` / `diff.json` 在右侧工作现场的任务书详情里打开，富文本与 HTML 走 ADR 158。不恢复已退役的横条或常驻窄栏。 |
| [ADR 138](./138-project-bot-unified-scheduling-followup-and-natural-reply.md) | **修订决策二，更新决策三映射。** 唤醒信封仍守 32 KiB，内容改为短摘要、宿主文件相对路径与 SHA-256。完整正文在 `report.md`，不再用 `get_session(detail="report")` 当截断后的全文口。Worker 输出仍包在数据围栏里，不能升成系统指令。`answer` / `amend` / `followup` 按 D3 映射到协作原语。 |
| [ADR 141](./141-bot-matter-brief-work-panel-and-thread-architecture.md) | **修订 D1、D2、D6，保持 D3、D4、D5。** 设备级 `matters.sqlite` 仍是身份、状态、CAS 与事件序的唯一真源。无损正文由 Core 原子发布在宿主数据根，并登记 SHA-256。仍禁止向用户 Git 仓库自动落任何交接文件。D6 四工具在新路径由五个协作原语取代，旧名保留为兼容适配层，并继续执行同目标去重与空草稿取消。 |
| [ADR 143](./143-worker-parent-autonomous-escalation-and-coordination.md) | **修订 §2、D1、D4、D6、D7，保持 D2、D3、D5。** 外部 CLI/ACP 与内置引擎使用同一套协作原语。新路径废止 `notify_parent` / `request_parent_input` 的 1000/2000 字上限，以及 `MAX_PARENT_QA_ROUNDS = 6/12`。无进展改走 ADR 152 D2 的相同调用指纹。`coordination_log` 对历史只读，新事件写入 `matter_events`。宿主硬拦截、一张 `needs_you` 卡、不可变 `userDecisionReceipt`、不可信围栏与密钥拒写全部保持。 |
| [ADR 144](./144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md) | **保持隔离与 Claim，修订 D4/D5 的 diff 载体。** 受管 Worktree、冻结 `baseSha`、`PeerAgent/task/<slug>-<16hex>`、脏树不删、Item #229 默认起点基线保持。可核验 diff 改为宿主直采的 `runs/<runId>/diff.json`。 |
| [ADR 145](./145-main-bot-full-tool-parity-and-autonomous-delegation.md) | **保持全量工具、审批、Claim 与短直做，修订 D1/D3 的派单动词。** 单轮短直做仍留主聊天，不立任务书。独立委派与中途转交统一为 `matter_dispatch` 加完整 `spec.md`。 |
| [ADR 147](./147-unified-matter-dossier-default-intake-and-verified-closure.md) | **保持四阶段与缺证不关单，修订载体和工具名。** 短直做不立单。需要独立交付、跨回合或委派时仍先有 Matter 再有 Run，缺无单授权返回 `MATTER_REQUIRED`。`report.md` 是候选叙述，存在本身不是 `met`。文书缺漏返回可恢复错误或进入 `in_review` 并标缺失项，不把 Worker 判成失败。`TaskWorkspaceView` 只读打开 `report.md` 与 `diff.json`。 |
| [ADR 148](./148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md) | **保持 D1 五个产品原语、审批、群聊、Pages、Routines 与 Item #228/#230。** 本篇不复用「五个产品原语」这个名字。D2 的协同记录改为读取 `matter_events` 与文件指针。 |
| [ADR 150](./150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md) / [ADR 154](./154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md) / [ADR 155](./155-native-mobile-apps-shared-rust-client-core-and-zero-trust-multi-host-remote.md) / [ADR 158](./158-conversation-rendering-2-0-inline-sandbox-html-and-100x-streaming.md) | ~~**保持单线程与单 Run 的引擎冻结**~~ **2026-12-10 Item #327 澄清：仅保持单次后台子 Worker Run/Attempt 的引擎冻结，用户对话线程不再强锁死引擎（改为原地无缝切换 + 后台静默续接，见 [ADR 154 2026-12-10 修订](./154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md#item-327-seamless-runtime-switch-2026-12-10)）。三按钮审批、Gate 1–5 和沙箱红线保持。修订 Matter/Worker Run 交接包。** 面向 Matter 跨引擎 `matter_handoff_run` 的 `ContextHandoffPack` 仍 ≤ 8192 字节 UTF-8，仍排除密钥与旧 Grant，包内只放 `spec.md`、`report.md`、`diff.json`、`run-brief.md` 的安全相对路径与 SHA-256。`PeerControlMcpServer` 增挂 `matter_read` / `matter_post` / `matter_submit`。`report.md` 的 Markdown 走 ADR 158 Layer 0，可执行 HTML 走 Layer 2，拍板卡留在 Layer 1。 |
| [ADR 151](./151-inter-bot-mail-targeted-broadcast-and-host-resource-lease.md) | **保持邮箱、广播、64 KiB 信封与 6 轮/60 秒防环。** Run 活跃心跳租约表 `matter_run_leases` 复用 D5 的 fencing token 范式（30 秒续报，60 秒超时）。它只回收活跃运行态租约与 ADR 151 的 `HostResourceLease`，以及 ADR 126 第 1 类死进程空未知占用。 |
| [ADR 152](./152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md) | **保持 D1 与 D2 护栏 4，修订压缩与停滞协同。** 相同调用指纹的停滞检测取代 ADR 143 D4 的问答轮次硬顶。上下文约 85% 的自动压缩保留文件指针与 SHA-256，不把整份 `spec.md` 压进摘要。 |

<a id="d1"></a>

## D1 · 双层真源：设备级 `matters.sqlite` v3 与宿主托管文件仓

Rust Core 独占设备级 `project-runtime/matters.sqlite`（SQLite WAL）。`peer-store` 持有连接，并以 `PRAGMA user_version` 管理 schema。身份、`#N`、存储五态、`revision`、`briefRevision`、活动序号与幂等回执只写在这个库里。无损正文与 diff 不进用户 Git 仓库，也不把库文件复制进仓库。

当 `user_version < 3` 时，在同一 `IMMEDIATE` 事务中执行增量脚本 `collaboration_bus.sql`，成功后执行 `PRAGMA user_version = 3`。高于 3 的未知版本只读打开，拒绝写入。v1/v2 已有任务书保持可读；没有对应文件时显示缺源，不从模型记忆补造正文。

### 1.1 增量 DDL

```sql
CREATE TABLE matter_events (
  matter_id TEXT NOT NULL,
  seq INTEGER NOT NULL,
  kind TEXT NOT NULL CHECK (kind IN (
    'opened', 'dispatched', 'progress', 'question', 'reply',
    'needs_you', 'revision_request', 'submission', 'handoff', 'resolved'
  )),
  author_role TEXT NOT NULL CHECK (author_role IN ('owner', 'main_bot', 'worker', 'host')),
  run_id TEXT,
  reply_to_event_id TEXT,
  blocking INTEGER NOT NULL DEFAULT 0 CHECK (blocking IN (0, 1)),
  body TEXT,
  payload_json TEXT,
  artifact_path TEXT,
  artifact_sha256 TEXT,
  created_at TEXT NOT NULL,
  PRIMARY KEY (matter_id, seq)
) STRICT;

CREATE INDEX matter_events_run ON matter_events (matter_id, run_id, seq);

CREATE TABLE matter_artifacts (
  matter_id TEXT NOT NULL,
  relative_path TEXT NOT NULL,
  kind TEXT NOT NULL CHECK (kind IN ('spec', 'report', 'diff', 'run_brief', 'context')),
  version INTEGER NOT NULL,
  sha256 TEXT NOT NULL,
  bytes INTEGER NOT NULL CHECK (bytes >= 0),
  run_id TEXT,
  PRIMARY KEY (matter_id, relative_path, version)
) STRICT;

CREATE INDEX matter_artifacts_run ON matter_artifacts (matter_id, run_id, version);

CREATE TABLE matter_run_leases (
  run_id TEXT NOT NULL PRIMARY KEY,
  matter_id TEXT NOT NULL,
  fencing_token INTEGER NOT NULL,
  heartbeat_at TEXT NOT NULL,
  ttl_ms INTEGER NOT NULL CHECK (ttl_ms > 0),
  state TEXT NOT NULL CHECK (state IN ('active', 'expired', 'released'))
) STRICT;

CREATE INDEX matter_run_leases_matter ON matter_run_leases (matter_id, state);
```

`matter_events.seq` 在单个 `matter_id` 内严格递增，重试与合并不重新编号。`reply_to_event_id` 保存同一事项内已提交的 `seq` 十进制文本。十种 `kind` 是新事件的全部合法值。`body` 只放短摘要；超过摘要预算的正文必须先落在 `artifact_path` 指向的文件里。`thread.jsonl` 是由已提交事件重建的只读镜像，没有第二写者。

### 1.2 宿主目录

全部交接文件位于宿主数据根：

`<data_home>/project-runtime/matters/<matterId>/`

`<matterId>` 只允许已分配的不透明标识。目录在 Unix 上为 `0o700`，文件为 `0o600`。布局固定为：

| 路径 | 职责 |
|---|---|
| `spec.md` | 当前任务书全文 |
| `spec/v<n>.md` | 已发布约定的历史版本，`n` 从 1 起 |
| `context/<id>.md` | 超限时拆出的附材，由 `spec.md` 或 `report.md` 以相对路径引用 |
| `thread.jsonl` | `matter_events` 的只读镜像 |
| `runs/<runId>/meta.json` | Run 身份、冻结引擎、`baseSha`、`externalSessionRef` |
| `runs/<runId>/report.md` | 当前候选报告 |
| `runs/<runId>/report.v<n>.md` | 报告历史版本 |
| `runs/<runId>/diff.json` | 宿主直采的 diff，模型不能冒充此文件 |
| `runs/<runId>/run-brief.md` | 跨引擎接棒摘要与文件指针 |
| `runs/<runId>/artifacts/` | 报告引用的附材 |

相对路径只用 `/` 分隔，不以 `/` 开头，不含 `..` 与空段。Windows 存盘前先把分隔符规范成 `/`，再做真实路径检查。

### 1.3 发布顺序

发布顺序固定为 **先写文件，再算 SHA-256，再在 SQLite `IMMEDIATE` 事务里登记**。读者只相信已经提交的 `matter_artifacts` 行。磁盘上没有对应行的文件不得被当作当前正文。

1. 在目标文件的同一目录写临时文件。临时名含随机后缀，不使用目标名。
2. 写入前扫描密钥与凭据。命中则删除临时文件，返回 `secret_rejected`，不留正文。
3. 将临时文件刷到稳定存储。Unix 使用 `fsync`。Windows 使用 `FlushFileBuffers`。
4. 对即将发布的字节计算 SHA-256。
5. 原子覆盖目标文件。Unix 在同一目录 `rename` 覆盖。Windows 使用 `MoveFileExW`，标志为 `MOVEFILE_REPLACE_EXISTING | MOVEFILE_WRITE_THROUGH`。遇到共享冲突返回 `windows_lock_conflict`，最多重试 20 次。禁止使用不能覆盖已有文件的 `atomic_write::persist`。
6. 覆盖前后各做一次 `realpath`。两次结果都必须落在该 `matterId` 目录之内。任一端越界则删除临时文件并返回 `path_rejected`，不提交数据库。
7. 开启 `BEGIN IMMEDIATE`。插入 `matter_artifacts` 与对应 `matter_events`，推进 `revision`。提交失败时已覆盖的文件仍不是当前版本，恢复时按 E09 对账。

`spec.md` 与 `report.md` 的单文件上限是 256 KiB（262144 字节，按 UTF-8 计）。超限返回 `file_too_large`，提示拆到 `context/<id>.md`。宿主不截断、不改写超限正文。`diff.json` 的有界规则见 D4，与这两份正文分开。

<a id="d2"></a>

## D2 · 统一 6 态生命周期视图与状态跃迁契约

`matters.status` 继续只存现有五态，不改现有 SQL `CHECK`：`pending`、`in_progress`、`waiting`、`delivered`、`cancelled`。Core 从存储五态、最新 Run 与最新事件派生统一 6 态 `lifecycleState`，外加 `waitingOn`。Desktop 的 `MatterDisplayState`、Mobile 的 `MatterProjection`、CLI 与 TUI 只读这一份派生，不再各自折叠成「等待中」。

| 存储五态与最新事实 | `lifecycleState` | `waitingOn` |
|---|---|---|
| `cancelled` | `cancelled` | `null` |
| `delivered` | `done` | `null` |
| `pending` 且没有已启动 Run | `queued` | `null` |
| `waiting`，阻塞对象是主 Bot | `waiting_input` | `parent_bot` |
| `waiting`，阻塞对象是用户决定或审批 | `waiting_input` | `owner` |
| `waiting`，阻塞对象是 PR、CI、定时器或其他外部源 | `waiting_input` | `external` |
| `in_progress`，最新 Run 有未消费的 `submission` | `in_review` | `parent_bot` |
| `in_progress` 的其余情况 | `working` | `null` |

Item #230 的可见文案继续从这一派生读取：`waiting_input` 且 `waitingOn = owner` 为「待你拍板」，`working` 为「推进中」，`in_review` 为「待验收」，失败或受阻为「执行受阻」，仅 `waitingOn = external` 为「等待中」，`queued` 为「未启动」。存储五态本身不新增第六个 CHECK 值。

| 跃迁 | 条件与效果 |
|---|---|
| `queued → working` | `matter_dispatch` 或兼容派发已创建 Run，Worktree 准备已核实或该任务不需要写隔离 |
| `working → in_review` | 有效 `matter_submit`，或 D4 的自动交卷已落盘 `report.md` 并写 `submission` |
| `in_review → done` | 主 Bot 经 `matter_resolve(done)` 通过 ADR 147 的四阶段核对。`report.md` 单独存在不能完成这一步 |
| `in_review → working` | `revision_request`。同一任务书、同一 Worktree 续改，不另切用户仓库 |
| `working → waiting_input` | `question` 或 `needs_you` 被接受。`waitingOn` 按上表 |
| `waiting_input → working` | 对应 `reply` 或用户回执已提交，且没有其他未决阻塞 |
| `working ↺ working` | 柔性自愈、同引擎 resume，或 `matter_handoff_run` 换引擎后续跑。旧 Run 的事实保留 |
| 任意非 `done` → `cancelled` | 有取消权的 `matter_resolve(cancelled)` 或用户取消。进入停稳与租约回收，不构造交付 |

`done` 与 `cancelled` 不再接受新的写 Run。迟到交卷按 E12 留档，不把终态改回 `working`。

<a id="d3"></a>

## D3 · 五个协作原语（Collaboration Primitives）与旧工具对照表

五个协作原语是 `matter_dispatch`、`matter_read`、`matter_post`、`matter_submit`、`matter_resolve`。`matter_handoff_run` 是配套的显式换引擎动作，不计入这五个名字。内置引擎与已准入的外部 CLI/ACP 调用同一组语义。外部引擎经 `PeerControlMcpServer` 只看见 D4 列出的三个工具，宿主补齐 `matter_id` 与 `run_id`。模型参数里的事项标识如果与绑定冲突，以宿主绑定为准。

协作与文书的入参错误返回 `recoverable_tool_error`，载荷为 `InputDiagnostic`：`code`、`field`、`message`、`retryable`。这类错误不抛致命 `HostError`，不把 Run 记成失败。权限、沙箱、第 2 类未知效果与外部副作用拍板仍走 D5 的硬边界，不能改成可恢复入参错误。

| 原语 | 调用者 | 入参 | 出参 | 幂等键 |
|---|---|---|---|---|
| `matter_dispatch` | 主 Bot | `operationId`、目标指纹、标题、目标、约束、`doneMeans`、完整 `specBody`、可选 `runtimeSpec` | `matterId`、`revision`、`briefRevision`、`runId`、`specPath`、`specSha256`、`deduped` | `(workspaceId, operationId)` |
| `matter_read` | 双方 | `matterId`、`afterSeq` | `lifecycleState`、`waitingOn`、存储五态、`revision`、事件页、文件指针与 SHA-256 | 只读，无写键 |
| `matter_post` | 双方 | `matterId`、`expectedRevision`、`kind`、`body` 或附材、`blocking`、`operationId` | `seq`、新 `revision` | `(runId, operationId)` |
| `matter_submit` | Worker | `operationId`、完整 `reportBody`、可选附材 | `seq`、`reportSha256`、`diffStatus`、`lifecycleState=in_review` | `(runId, operationId)` |
| `matter_resolve` | 主 Bot | `matterId`、`expectedRevision`、`outcome=done\|cancelled`、`operationId`、可选 `cleanupWorktree` | 终态、清理回执或拒绝码 | `(matterId, operationId)` |

`matter_post.kind` 只允许 `progress`、`question`、`reply`、`needs_you`、`revision_request`。`question` 与 `needs_you` 使 `blocking = 1`。同一 Run 同时只展示一张 `needs_you`。用户决定仍写 ADR 143 D3 的不可变 `userDecisionReceipt`。自由聊天文本不能关闭这张卡。

`matter_dispatch` 在一个事务里完成四件事：按 Item #230 复用同项目、同已确认目标的未关闭任务书，不另分配 `#N`；把完整 `spec.md` 按 D1 发布；创建 Run；按 ADR 144 准备受管 Worktree 并冻结 `baseSha`。四项安全前置同时成立时，主 Bot 仍可取消自己误建的未启动、零 Run、无外部状态的空重复草稿。已启动 Run 或含外部状态的任务书仍只按用户取消边界处理。准备失败保持 `blocked`，不降级到用户主工作区。

`matter_submit` 先发布 `report.md`，再由宿主采集 `diff.json`，然后写 `submission` 并把派生状态变为 `in_review`，唤醒主 Bot。采集失败时 `diffStatus = "unavailable"`，报告仍然进入验收，不把 Worker 判失败。

`matter_resolve(done)` 只有在 ADR 147 四阶段的核对、签收与在途效果都满足时成功。缺证返回可诊断事实，事项留在 `in_review`。`cleanupWorktree` 仅在 ADR 144 的清理条件全部满足时执行。

`matter_handoff_run` 的入参是 `matterId`、来源 `runId`、目标 `runtimeSpec`、`operationId`。宿主确认旧进程树已停稳且没有 `unknown_outcome` 后，在同一 Matter 下新建 Run，重新准入并重新取得 Claim，发布 `run-brief.md`，并提交不超过 8192 字节的指针包。原 Run 保留执行事实并停止接收新写。

### 3.1 旧工具到新原语

过渡期内旧工具名仍可被已发出的提示词调用。宿主把它们适配到下表，不再执行旧的字符上限和问答轮次硬顶。Phase 3 移除这些投影之前，适配层必须与新原语返回同一类回执。

| 旧工具 | 新路径 |
|---|---|
| `create_matter` | `matter_dispatch` 的立书半段。同目标去重与 `operationId` 重放保持 |
| `update_matter` | 改约定时发布新 `spec.md` 并推进 `briefRevision`。放宽完成标准仍要用户原回执。状态跃迁改走 `matter_post` 或 `matter_resolve` |
| `comment_matter` | `matter_post(kind=progress)`，不授予执行 |
| `dispatch_matter_run` | `matter_dispatch` 的派发半段。必须消费已持久的 Matter 与冻结目标 |
| `cancel_empty_draft_matter` | 仅四项安全前置成立时 `matter_resolve(cancelled)` |
| `spawn_session` | 显式「无需立单」与已接受的非 Matter 入口保持原工具。普通新委派没有该授权时仍返回 `MATTER_REQUIRED`，并引导 `matter_dispatch` |
| `message_session(intent=answer)` | `matter_post(kind=reply)` |
| `message_session(intent=amend)` | `matter_post(kind=revision_request)`，或对非阻塞纠偏使用 `reply` |
| `message_session(intent=followup)` | 同一 Run 的续作优先 resume；需要新范围时复用原 Matter 再 `matter_dispatch` |
| `notify_parent` | `matter_post(kind=progress)`。不再截到 300/2000 字符 |
| `request_parent_input` | `matter_post(kind=question)`。不再截到 1000/2000 字符 |
| `escalate_worker_question` | `matter_post(kind=needs_you)`。仍是一张卡、一个 `requestId`、一份用户回执 |
| `get_session(detail=report)` | `matter_read` 返回 `report.md` 的路径与 SHA-256。唤醒包里的摘要不能代替这个文件 |

<a id="item-352-read-contract"></a>

### 3.2 Item #352 读取与续页契约（2026-12-10）

本节细化 D3 的读取出参，并取代 Peer Control 超限工作区文件只返回截断正文的行为。原生和 MCP 的 `matter_read` 均回显报告与规格实际页首字节位置。请求落在 UTF-8 续字节时前进到下一个字符边界。到达或越过文件末尾时，回显该文件字节长度，正文为空，截断为 false，下一页游标为 null。继续沿已有 Matter 产物指针和版本读取。超出权限参数摘要安全整数范围的偏移，在能力准备阶段收敛到安全整数上限。该上限高于受管产物文件大小，仍由实际 EOF 决定回显。

`matter_read` 以运行记录的轻量摘要表示 `latestRun`，无运行记录时返回 null。只有活动标识与运行的会话或 Run 标识精确匹配时才返回 `activeRun`。事项结束时活动标识与活动摘要均为 null，历史仍通过 `latestRun` 可见。读取投影适用于仍有遗留活动标识的终态记录。

已准入的 `workspace_read` 可选 `start_line`、`end_line`，沿 [ADR 51](./51-unified-desktop-cli-file-tools.md) 使用原生 `read_file` 的从 1 开始的闭区间。缺省沿既有读取行为，显式零、null、非整数和反向区间在 MCP 入参校验中拒绝。超出 48 KiB 响应预算时，优先在完整行边界截断并给出 `readHint` 和可继续的 `nextStartLine`。单行超过预算时返回该行的有界前缀，并指出行翻页无法读取该行剩余内容。路径限制、敏感资源防护、授权和 Evidence 沿同一能力链。

<a id="d4"></a>

## D4 · 宿主直采 `diff.json` 与外部引擎无损续跑 / 自动兜底

`diff.json` 只由宿主在 Run 已绑定的执行根上采集。模型写下的同名文件没有交付效力。采集命令为：

```text
git -c core.quotePath=false diff --numstat -z <baseSha>..HEAD
git -c core.quotePath=false status --porcelain=v1 -z -uall
```

`<baseSha>` 是 ADR 144 冻结的基线，不是采集当时主工作区的 `HEAD`。`-z` 以 NUL 分隔，避免空格、换行和中文路径的八进制转义。重命名与复制使用 porcelain 的两段路径，旧路径与新路径都保留。结果写入：

```json
{
  "baseSha": "<40 hex>",
  "headSha": "<40 hex or null>",
  "collectedAt": "<utc>",
  "diffStatus": "ok",
  "truncated": false,
  "truncateReason": null,
  "files": [
    {"path": "docs/a.md", "oldPath": null, "additions": 3, "deletions": 1, "status": "M"}
  ]
}
```

文件数超过 500，或序列化结果超过 256 KiB 时，`truncated` 为 `true`，`truncateReason` 写明哪一条上限先命中，已纳入的条目保留。Git 失败、不是仓库或基线缺失时，`diffStatus` 为 `"unavailable"`，`files` 为空，并记录可诊断原因。两种情况都不静默变成空 diff，也不把 Run 判失败。

`PeerControlMcpServer` 只给支持 MCP 的受管实例按需挂载。`McpScopeSpec` 增加 `session_id`、`spec_path`、`report_target_path`。本篇新增的工具是 `matter_read`、`matter_post`、`matter_submit`。`matter_id` 与 `run_id` 由宿主从执行绑定注入，不接受工具参数改写。调用仍走 Core 的权限、审批、来源隔离与 ADR 140 的外部内容规则。外部内容不能改 `SOUL.md`，不能自批，不能绕过 Vault。撤权立即撤下这三个工具。

`runs/<runId>/meta.json` 与 `MatterRun` 持久化 `externalSessionRef`。它记录驱动种类、实例、外部线程或会话标识、以及该标识的代次。`reply` 与 `revision_request` 优先用该标识做原生 resume，例如 Codex 的 `thread/resume`。基线树把 `resume` 固定为 `None` 的路径必须改为读取这份已持久化的引用。引用缺失、被上游拒绝或代次不符时，在同一 Worktree 上新开一轮，把 `spec.md` 的指针、SHA-256 和 `afterSeq` 之后的事件摘要注入新会话，并写明降级原因。未知效果未对账时不新开一轮。

外部引擎以成功状态退出、且没有调用 `matter_submit` 时，宿主把它的完整最终输出发布为 `runs/<runId>/report.md`，采集 `diff.json`，写入 `submission`，`payload_json` 含 `autoSynthesized: true`，派生状态进入 `in_review`，并唤醒主 Bot。没有可保存的最终输出时不编造报告，Run 保持可诊断的未交卷状态。

<a id="d5"></a>

## D5 · 错因分级铁律、三道物理护栏与 60s 心跳租约边界

新路径只保留三道硬边界：

1. **权限、OS 沙箱与零明文网关。** 沿 ADR 145、ADR 154 D5、ADR 156 与 ADR 151 的收件方重新审批。协作原语的回执不是 `PermissionGrant`。
2. **Worktree 隔离与第 2 类未知效果。** 写任务仍按 ADR 144 占用执行 Claim。`unknown_outcome` 未对账时不重放、不标成功，闭包只走 ADR 126 / 127。
3. **外部副作用的 `needs_you`。** 不可逆动作、豁免完成标准、push、PR 与发布仍要用户原回执。模型文本不能代替这张原生卡。

除此以外，协作与文书错误都是 `recoverable_tool_error`。去程 3000 字节指令上限、4000 字 brief 截断、回程 6000 字与 3800 字截断、以及 6/12 轮问答硬熔断，在新路径全部废止。有界的是文件上限、diff 上限、32 KiB 唤醒信封和 8192 字节指针包，不是正文被悄悄裁短。无进展由 ADR 152 D2 判断：相同工具与相同结果先给一次软提醒，仍无进展则以 `execution_stalled` 结束该执行分支，并保留卡点与执行身份。

`matter_run_leases` 的持有者每 30 秒从仍有效的执行上下文续报。`ttl_ms` 缺省为 60000。自末次有效心跳起 60 秒未续报，Core 只把该行改为 `expired`，并用新的 fencing token 拒绝旧心跳。随后可以回收 ADR 151 的 `HostResourceLease`，并按 ADR 126 收口第 1 类死进程、无活句柄、`unknownCalls` 为空的占用。第 2 类执行 Claim 保持原保护，直到 `ask` 或 `bot_verified` 写出 `RetainedUnknown`。时间到本身不是放行条件。ADR 154 D3 的 60 分钟空闲进程回收、D6 Gate 3 的 60 秒热空闲性能门、ADR 148 D3 的完成态展示 60 秒，都不是这张租约表。

**Item #374（2026-12-11）· 确定失败与回执。** 已确认启动前失败记为确定的 Run 失败；已知终态立即释放对应 Matter 租约并清理已失败或取消的 active Run 指针。历史 Run、工作树和冻结的文书仍可查阅，旧记录的陈旧指针在读模型中过滤。执行效果未知保留停稳、对账和写保护，不能由失败投影或租约关闭释放 Claim。

Matter 线程继续接收完整的执行诊断和既有 wake。由主对话派发的 Run 首次失败、受阻或确认效果未知时，Core 另记精简的宿主回执，包含 Matter 编号、标题、跳转及安全阶段和原因。目标使用持久派发来源并核验同工作区和同 Bot 的直连归属；同一终态只选一个合法原对话或其 successor。幂等身份绑定工作区、Matter、Run、epoch、终态跃迁和目标对话。回执可独立于模型文本显示，不进入用户输入队列、兼容 Inbox 泛转发或 Item #357 自动重试链。成功与用户主动取消不发失败回执。

<a id="d6"></a>

## D6 · 全栈 RPC、Mobile/CLI 投影与桌面 1:1 Frost v2 交付卡

产品读模型继续走 `peer-core-rpc` 的 `project.matter.*`，`version` 保持 `1`。新增或扩展的方法与 Rust 登记、`classic-core-bridge.mjs` 白名单在同一次实现里出现。Renderer、TUI 与移动客户端不得直接读这些文件的宿主路径。

| 方法 | 作用 |
|---|---|
| `project.matter.get` | 在原详情上增加 `lifecycleState`、`waitingOn`、当前 `spec` / 最新 `report` / `diff` 的相对路径、版本与 SHA-256 |
| `project.matter.events` | 按 `matterId` 与 `afterSeq` 返回已提交事件。游标绑定 scope 与快照水位 |
| `project.matter.read_artifact` | 按事项、相对路径与期望 SHA-256 返回已发布字节。路径再做一次 D1 禁锢 |
| `project.matter.request_revision` | 用户或主 Bot 的同帖追改。写 `revision_request`，不另开用户仓库 |

桌面交付卡放在右侧工作现场的任务书详情里，三段依次出现：

1. 主 Bot 的短结论，绑定真实 `submission` 或验收事件。
2. 可打开的 `report.md`。Markdown 使用 ADR 158 Layer 0。需要运行的 HTML/SVG 使用 Layer 2，沙箱只有 `allow-scripts`，遵守 512 KiB、禁网、禁 `file://`、禁 `allow-same-origin`。
3. 默认折叠的 Git 清单。行统计只来自 `diff.json` 的 `additions` 与 `deletions`，展示为 `+add -del`。`truncated` 或 `unavailable` 必须可见。

同一张卡上的「验收」调用关单核对，「同帖追改」调用 `project.matter.request_revision`。审批、提问、停止和拍板仍是 ADR 158 Layer 1 的原生控件，不画进报告 HTML。动效沿用 Item #230：宽度 240ms，层级 slide + fade 220ms，曲线 `cubic-bezier(0.2, 0.8, 0.2, 1)`，并尊重减少动效。1:1 视觉稿签收之前不把这张卡写成已经像素验收。

Mobile FFI、Native CLI 与 TUI 读取同一 `lifecycleState`、同一文件指针与同一 SHA-256。移动端用原生半屏或全屏呈现 Matter 与 Diff，HTML 预览只作单文档离线沙箱。CLI 的 JSON 与 TUI 的详情页不得另造一套状态词。

<a id="d7"></a>

## D7 · 18 类异常与边界兜底矩阵（E01–E18）与 14 道专属验收硬门（159-G01 ~ 159-G14）

本篇的门号只属于 ADR 159。它们不改写 ADR 143 的 G01–G08、ADR 148 的 G01–G14，也不改写 ADR 154 的 Gate 1–5。

### 7.1 异常矩阵

| 编号 | 场景 | 确定性处理 |
|---|---|---|
| E01 | 进程崩溃、休眠或宿主重启 | 从已提交的 `revision`、事件与租约恢复。未提交的临时文件丢弃。过期租约按 D5 只回收运行态。第 2 类 Claim 原样保护 |
| E02 | 同一目标重复派单 | `(workspaceId, operationId)` 同内容返回原回执。同目标未关闭任务书返回既有 `matterId` 且 `deduped=true`。同键异内容返回 `idempotency_conflict` |
| E03 | 外部引擎正常退出但未调用 `matter_submit` | 按 D4 自动发布报告与 diff，标记 `autoSynthesized: true`，进入 `in_review`。没有最终输出则保持未交卷，不编造成功 |
| E04 | `externalSessionRef` 的 resume 失效 | 同一 Worktree 新开一轮，注入 `spec.md` 指针与增量事件。存在 `unknown_outcome` 时不新开 |
| E05 | Windows 覆盖遇到锁 | `MoveFileExW` 带替换与写穿标志，`windows_lock_conflict` 最多 20 次。耗尽返回可恢复错误，不调用不能覆盖的 `persist` |
| E06 | 中文路径、重命名或大仓库 diff | 只用 D4 的 `-z` 与 `core.quotePath=false`。超过 500 个文件或 256 KiB 时 `truncated=true`。Git 失败时 `diffStatus=unavailable` |
| E07 | 路径穿越或符号链接逃出事项目录 | 双 `realpath` 失败即 `path_rejected`。不创建文件，不提交事件 |
| E08 | 正文含密钥或凭据 | 写盘前拒绝，删除临时文件，返回 `secret_rejected`。日志、事件与错误串不回显命中值 |
| E09 | 文件已覆盖但数据库事务未提交，或相反 | 读者只认已提交的 artifact 行。恢复时重算磁盘哈希：与未提交意图一致则补登记，不一致则保留现场并标 `unpublished`，不把半份文件当成当前 `spec.md` |
| E10 | v1/v2 老库，或比 3 更新的库 | 低于 3 时在 `IMMEDIATE` 事务中升到 3。更高版本只读打开。旧任务没有文件时显示缺源 |
| E11 | `spec.md` 或 `report.md` 超过 256 KiB | 返回 `file_too_large`，提示拆到 `context/<id>.md`。不截断，不把超限正文送进模型上下文 |
| E12 | `cancelSettling` 期间迟到交卷 | 文件与 `submission` 可留档并标 `late`。不重新打开事项，不写成 `done`，不释放第 2 类 Claim |
| E13 | 同仓另一个写者持有 Claim | 按 ADR 144 / 145 排队或返回结构化冲突。禁止降级写到主工作区。旧 fencing token 不能释放新持有者 |
| E14 | 非法 `kind`、缺字段、错误 SHA 或修订冲突 | `recoverable_tool_error`。Run 保持原 `lifecycleState`。调用方按 `InputDiagnostic` 修正后用原幂等键重试 |
| E15 | 多轮没有新的工具结果或文件变更 | 按 ADR 152 D2 记相同指纹。一次软提醒后仍无进展则 `execution_stalled`。不再使用 6/12 轮问答熔断 |
| E16 | Windows 反斜杠、盘符或混合分隔符 | 拒绝绝对路径与盘符。相对路径规范为 `/` 后再禁锢。对外 JSON 只出现规范相对路径 |
| E17 | 取消或交卷时 Worktree 仍脏 | 不删除树，不 `reset` 用户主目录。清理回执写明剩余未提交内容。历史报告与 diff 保留 |
| E18 | `report.md` 含恶意 HTML 或脚本 | 预览只走 ADR 158 Layer 2。禁止 `allow-same-origin`、外网、宿主 IPC 与 `file://`。决策按钮保持原生。超限或隔离失败时显示源码，不截断后执行 |

### 7.2 验收硬门

| 门禁 | 可观察动作与验证 | 通过标准 |
|---|---|---|
| 159-G01 | 用 v1 或 v2 隔离库启动 Core，创建一份事项并发布 `spec.md` | `user_version = 3`，三张新表存在，旧行仍可读，文件 SHA-256 与 `matter_artifacts` 一致 |
| 159-G02 | 在临时用户 Git 仓库中派发写任务 | 仓库工作树与主目录不出现 `spec.md`、`report.md`、`diff.json`、`run-brief.md`。这些文件只在宿主数据根的事项目录内 |
| 159-G03 | Windows 共享冲突夹具下覆盖已有 `report.md` | 使用带替换标志的移动，锁冲突重试不超过 20 次，成功后读者读到新 SHA-256。不使用不能覆盖的 `persist` |
| 159-G04 | 向 `spec.md` 与 `report.md` 注入凭据样本 | 返回 `secret_rejected`，目标路径字节不变，诊断与日志不含样本明文 |
| 159-G05 | 提交 256 KiB 加 1 字节的 `spec.md` | 返回 `file_too_large`，库中当前版本仍指向旧的完整文件，磁盘不留截断版 |
| 159-G06 | 走一遍派发、提问、交卷、追改、关单、取消 | 存储 `status` 仍只有五态。两端读到的 `lifecycleState` 与 `waitingOn` 同这一次 Core 投影 |
| 159-G07 | 对同一目标连发两次 `matter_dispatch`，并重放同一 `operationId` | 第二次 `deduped=true` 且 `#N` 不变。同键同内容返回原 `runId`，同键异内容被拒绝 |
| 159-G08 | 用旧工具名送出超过旧上限的提问，并连续提问超过 6 次且每次都有新文件变更 | 全文出现在事件或文件中。不返回旧的长度拒绝，也不因轮次到达 6 或 12 而强制升级 |
| 159-G09 | 仓库含中文路径、空格与一次重命名 | `diff.json` 的 `path` 与 `oldPath` 是原文，不是八进制转义。`baseSha` 等于冻结基线 |
| 159-G10 | 受管外部引擎写完最终输出后直接退出，不调用 `matter_submit` | 宿主写出 `report.md` 与 diff 记录，`autoSynthesized=true`，派生状态为 `in_review`，主 Bot 收到一次唤醒 |
| 159-G11 | 先用有效 `externalSessionRef` resume，再让该引用失效 | 第一次进入原外部线程。第二次在同一 Worktree 新开一轮并带有 `spec.md` 的 SHA-256。有未知效果时第二次不发生 |
| 159-G12 | 停掉心跳，同时留下一条非空 `unknownCalls` 的执行 Claim | 60 秒后 `matter_run_leases.state=expired`。该执行 Claim 仍未释放，界面不出现成功或已回滚 |
| 159-G13 | 对含长 `spec.md` 的 Run 执行 `matter_handoff_run` | 指针包 UTF-8 不超过 8192 字节，含四类文件的相对路径与 SHA-256，不含正文、密钥与旧 Grant。目标 Run 能按哈希读回原文件 |
| 159-G14 | 打开含脚本的 `report.md`，并同时显示验收按钮 | HTML 只在 `allow-scripts` 沙箱中，网络、`file://` 与 `allow-same-origin` 为 0。验收按钮是原生控件，不在 iframe 内 |

<a id="not-yet"></a>

## 尚未发生的事

截至本篇写入：Phase 1 的 `collaboration_bus.sql`、五个协作原语、原子发布与租约表没有作为已验收代码合入。Phase 2 的 `PeerControlMcpServer` 新工具、外部 resume、自动交卷、桌面三段交付卡与主人签收的 1:1 交互稿没有实现记录。Phase 3 的 Mobile FFI、Native CLI/TUI 同源投影，以及旧工具投影的移除，没有候选回执。159-G01 至 159-G14 是今后候选必须满足的标准，不是本知识库提交已经测得的结果。后续代码 PR 必须把证据绑定到当时的代码树，不能用本篇的 Accepted 代替真包验收或发布批准。

<a id="item-327-seamless-runtime-switch-2026-12-10"></a>

## 2026-12-10 · Item #327 修订：区分用户对话原地切换与后台 Worker Run 交接

[ADR 154 · 2026-12-10 Item #327 修订](./154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md#item-327-seamless-runtime-switch-2026-12-10) 废除了 2026-12-07 Item #218 方案 B 的「用户对话级引擎强锁定 + 手动『交接上下文』拆分只读新线程」交互模型，并明确两条职责边界，避免与本篇 Matter 协作总线混淆：

1. **用户对话线程（Conversation / Thread）**：不再强锁死引擎，不再要求弹窗手动交接或把原对话置为只读；用户原地切引擎当场生效，后端自动保证原生会话隔离（严禁跨引擎传递或对 `A → B → A` 过期原生会话盲目 `resume`），并在对话已有历史且目标为外部引擎时于切换后首轮静默拼入 `≤ 8 KB` 脱敏可读上下文摘要（零密钥、零旧 Grant、零隐藏推理链、零大体积原始工具日志；`Peer Core` 原生直读历史无需注入）。
2. **后台 Matter / Worker Run（本篇范围，全部保留）**：单次后台子 Worker Run / Attempt 在单次执行生命周期内仍固定由派发时选定的单个引擎跑完，不中途热切子进程。Matter 跨引擎续跑继续走本篇 D3 的 `matter_handoff_run`（确认旧树停稳且无 `unknown_outcome` → 在同一 Matter 下新建重新准入与 Claim 的 Run → 发布 `run-brief.md` 与 `≤ 8192` 字节文件指针 `ContextHandoffPack`）。本篇 D1–D7 及 159-G01–159-G14 均不因用户对话级解锁而弱化。

<a id="item-376-worker-lease"></a>

### Item #376 · Worker 执行租约与主对话回执（2026-12-11）

受监督的 Matter 派发、同引擎或跨引擎接棒、详情重派与 follow-up 先登记计划、当前 epoch 和 Run；排队和资源等待不消耗执行租约 TTL。执行槽位获得后、外部探测和启动准备前，Worker 按 Matter、session 和 epoch 取得执行租约并运行心跳，覆盖准备和执行；失去 fence 时停止接受工具效果并取消本次执行。旧预签租约只有在没有执行证据时才允许安全处置；兼容的非受监督原语保留并同步自己的租约 token。

未进入外部执行且有确定启动失败证据时，将当前 episode 终结为启动失败。执行证据或未知资源效果使 Run 进入待确认时，保留 worktree、资源权属及证据，迟到错误无法把该 episode 改为确定失败。已结算 episode 不再被回收改写。终结校验当前 session、epoch 与执行代际。同一 workspace/Matter/session/epoch 在原主对话只追加一条权威失败回执；真正的新 Run 或下一 epoch 有独立回执。适用 Item #357 的用户输入优先、作用域、幂等和可见性边界。

Bot 目录用最新可见消息决定未读和活动时间；正文、附件或已知结构化卡提供摘要，未知空卡向前回退。用户可见回执、Matter 和查看现场共享同一失败分类和双语文案；只含旧错误码的记录以已知事实降级展示。

### Item #380 · 外部 Worker 规格读取与交卷（2026-12-11）

每个 Matter Worker 以当前执行绑定的 Matter、规格修订、SHA-256 和字节数取规格。首次派发、重跑、追改、跨引擎接棒和原生会话恢复使用同一宿主入口。已投影 Peer Control 的外部引擎通过 `matter_read(include_spec=true)` 获取正文，按 `specNextOffset` 用 `spec_offset` 接续，并按公布的哈希核验。同一 Matter 的原生 `mount_matter_reads` 保留。外部工具不能把相对名或宿主数据目录用作直接文件访问。当前会话无可用 MCP 读口时，宿主只可在既有授权的任务上下文内提供可完整容纳、按哈希核验的规格。规模超出预算时显式阻塞，保留精确原因。

每个运行代次的显式 `matter_submit` 与成功结束后非空正文的自动交卷共用提交身份和校验。宿主从已授权的工作区、Matter、Run、代次及执行权威确定范围，兼容既有 Plan 内的嵌套工作区。提交保留一份权威报告、哈希和提交事件，同一身份重放或结算只产生一次父 Bot 唤醒。持久化或登记错误显式收口并支持同身份重试。只有 diff 时保留宿主采集的事实，缺少正文及正式提交时记录未交卷。验收仍关联真实报告、改动和验证证据。明确拒绝导致无交付时保留结构化拒绝原因。其余空交付使用 `artifact_invalid`。

## 2026-12-11 · Item #381：外部运行交接、阻塞与交付

受管外部 Run 的交接与续跑只投影可读任务简报和有界结构化引用。引用只含 Matter 相对路径、版本、字节数和摘要，经已绑定的 `matter_read` 读取。宿主绝对路径和指针包原始 JSON 不进入外部 prompt 或用户消息。原生文件解析保留原有授权。历史消息以只读展示投影提供简报，原始记录保留。

当前 Run 和 epoch 尚有未决的阻塞问题、且缺少正式提交回执时，正常终止的外部回合释放执行租约并等待回复。解释性终稿不能变成交付或启动验收。协作问题由明确关联的答复或结算处理。最近 Run 的真实失败与有效等待对象可以并存展示，普通对话消息不结算协作问题。

159-G13 同时验收从失败 Run 交接到已认证的外部 Worker，经真实签名包、受控 MCP 和发布版 hook 读回有哈希的规格，使用托管工作树完成修改、提交并独立核验，校验主 Bot 唤醒和验收事实。覆盖显式提交及最终正文兜底，并保留独立的阻塞回合用例。

<a id="item-386-run-scoped-blocking"></a>

## 2026-12-11 · Item #386：Run 接棒与阻塞事件归属

有 Run 归属的阻塞 `question` / `revision_request` 随新 Run 接手失效。同一 Matter 内更晚的 `handoff_run`、不同 Run 的 `run_started`，或存量 Run 登记中的接棒关系及更晚启动事实，都可证明取代。Core 保留原事件，在读时将其排除出开放阻塞集合，并清理对应的旧 Worker 等待。Matter 级 `needs_you` 与主人拍板继续独立结算。同一 Run 的 follow-up epoch 变化或最新 Run 自身失败，均不结清其仍开放的问题。

`matter_post` 的 `reply` / `revision_request` 关联 Run 级事件时，投递目标受该事件的 Run 身份约束。旧 Run 已被取代或已结束且无法续跑时，回复仍持久化供审计，事件标记 `resume: false`、`staleRunReply: true`，回执返回 `resumed: false`、`staleRunReply: true`。当前 Run 不接收这条消息，也不因该回复改变运行状态。关联当前可续跑 Run 的回复照常投递。

<a id="item-387-candidate-review-closure"></a>

## 2026-12-11 · Item #387：候选验收处置闭环、主对话回执与统一结案门禁

- Core 分别记录唤醒送达和验收处置。处置绑定事项、Run、续作代次、结果版本和任务书版本。普通回复可以确认唤醒已送达。若 Lead 已回复且尚无结构化处置，当前候选进入待确认，宿主向派单对话投递一次候选回执。
- 候选回执携带只读事项及候选引用、核验摘要和可用下一动作。宿主按候选版本与处置去重，重启时可从已提交的唤醒回复对账历史待确认事项。已结案的候选走交付回执。
- 内置和受管外部 Lead 共享 Core 验收证据、候选版本及结案检查。验收和合并分支各自受权。宿主不因验收操作合并候选分支。
- 客户端按 Core 投影区分已交卷收尾、独立核验、待验收、验收进行中、待确认及待用户决策。独立核验结果可单独展示。完成标准的验收状态来自候选绑定的结构化审阅。

## 2026-12-12 · Item #433 · rc.55 契约对齐

- Worker 的阻塞提问绑定 Run 及问题事件。父侧以匹配的 `replyTo` 回答后，宿主清空对应等待，在同一 session 续跑，`followUpEpoch` 随新一轮递增（如 0 → 1）。迟到的旧轮结果不能覆盖当前轮，重复回复不能重复推进。
- `matter_submit` 交付并经 `matter_resolve(outcome=done)` 结案后，`matter_cancel(cleanupWorktree=true, force=false)` 仅补清托管树，保留 `done`。宿主按持久化的执行、核验和资源事实对账，重启前后规则一致。已确认终结且干净的交付树可移除，保留未合入分支和提交。结案本身不证明停机。仍有活跃执行、租约或 Claim 冲突、未决写入、`stop_uncertain` 或 abandoned 围栏时依 ADR 160 G04 拒清，脏树不可无确认丢弃。
- `spec.md` 及版本快照在 Unix 使用 `0600`。不可由 Worker 改写的约束由宿主写守卫和版本校验执行。宿主仍需发布、替换和恢复文件，Unix 只读位无法跨 Windows 表达角色权限，也不能区分同一用户下的宿主和 Worker。

<a id="item-435-handoff-card"></a>

## 2026-12-13 · Item #435 · 合回卡片授权与回执（A 级）

一次点击曾同时触发本地合回和前台对话，导致本地预检停止后模型仍可另找工作树推送。卡片只授权当前任务的一次受控动作。沿用 [ADR 144](./144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md) 的托管树、目标绑定、复核、资源锁和未知效果对账。

- 桌面通过 `project-agent:act-handoff-card` → `project.bot.actHandoffCard` 发送 workspaceId、sessionId、questionId、cardId、operationId 和枚举 action，可附 expectedTargetBranch、expectedTargetTip 和 confirmDiscard。宿主复核租约、当前计划和卡片版本、目标及合法操作，按操作身份持久化并重放回执。并发、重启或结果未知时禁止重复执行 Git。按钮文案仅用于显示。
- `submitInput` 在入队前拒绝 session 级 handoff / handoff_conflict 的 answerTo。包括旧卡、无租约、已处理和失败在内，均不得进入聊天、离线 steer 或前台模型消费。保留历史，阻断旧队列中此类待执行项。无此引用的手打同文仍按聊天处理。
- `merge_now` 仅合入已绑定并复核的本地目标。任何动作均不授权改绑或推送。`recheck_target` 只读预检，恢复后等用户再次点击确认。`defer` 延后处理。只有 `merge_conflict` 提供 `resolve_conflict_in_task`（限托管任务树、重新核验签收）、`handle_manually`（保留现场）和 `discard_changes`（卡内二次确认且服务端要求 confirmDiscard 为 true）。
- `deliveryHandoff` 持久化 repoId、targetBranch、targetTip、baseRef、baseCommit、状态及时间。历史缺值依次读尝试快照和 deliveryBinding，仍缺失则显示「未确认目标分支」。基线与目标分列，不能凭分支名推断落后。保留原始原因码，前端只显示受控说明。

| 停止原因 | 证据与投影 |
| --- | --- |
| target_workspace_dirty、旧 target_checkout_dirty | 预检暂停。dirtySummary 只记 modifiedCount、untrackedCount 和 unfinishedGitOp，旧记录不猜计数。 |
| merge_conflict | 确认本次合并归属后、abort 前取未合并相对路径，去重排序，conflictFiles 最多 20 条，另记 conflictFilesTotal 与 conflictFilesTruncated。采集失败标未知，仍执行恢复并验证，失败进入对账。 |
| target_branch_changed、target_tip_changed、target_branch_moved | 分支或提交发生变化，重新核对绑定。 |
| worktree_dirty、candidate_evidence_missing / handoff_evidence_required、git_merge_failed、未知码 | 分别说明任务树未就绪、缺少候选证据、Git 合并失败或未确认原因。保留错误码，不投射原始 stderr。 |

验收覆盖零聊天入队、零前台请求、重复操作、跨工作区拒绝、手打同文正向对照、脏仓清理后重新检查、真实冲突恢复及无目标快照的旧计划。

<a id="item-440-handoff-target"></a>

## 2026-12-13 · Item #440 · 基线交付与另行合入（A 级）

本节修订 #435 的动作集合、推送限制与放弃入口。九个动作仅走原结构化卡片 IPC 与 RPC，保持租约、计划锁、资源互斥、持久 operationId、参数摘要、未决效果对账和零聊天输入。模型没有推送入口。失败可用新操作重试，未知效果禁止自动重放。重新检查和读会话只读本地 Git 事实，不 fetch、不 stash。

- Core 从 baseRef 还原 expectedBaseBranch，裸提交没有分支。受管任务在 baseCommit 之后有提交时，依次检查基线引用、本地对应分支和主目录当前分支。记录首个包含任务头的 ancestor，或从 baseCommit 限界的 cherry 全部为负且非空的 patch_equivalent。alreadyLandedOn 保存 ref、commit 与 matchKind。already_landed 优先于暂停，仅提示用户确认，不能自动结清。branchMismatch、canMergeToBaseBranch 与 dirtySummary 可并存，保留旧计数并提供 trackedModified 和 untrackedFiles。错配或分离时 merge_now 不得写错分支，错配卡允许二次确认放弃。
- merge_to_base_branch 只授权本地基线。主目录已检出时沿用原预检。其他脏树占用返回 base_branch_checked_out_dirty 和路径，缺少可用基线返回 base_branch_missing。未检出时用一次性 linked worktree，必要时从远端跟踪引用建本地分支。冲突先记录路径再中止和回收，修复绑定实际基线。成功 delivered 记录 deliveredTargetBranch、deliveredCommit 和 deliveryMode，隔离路径为 isolated_base_worktree。禁止推送。
- publish_branch_for_pr 仅显式点击时将已核验的 PeerAgent/task/<id> 同名非强推至 origin。成功 published_branch 保存 publishedRemote、publishedBranch、publishedCommit，可附标准 GitHub 或 GitLab compareUrl。无远端或推送失败保留卡片。发布不证明合入，允许后续显式收尾。
- mark_already_landed 可人工确认，重新探测，命中才记录 landedRef、landedCommit 和 matchKind。cleanupWorktree 默认 false，显式 true 仅移除已停机且无未提交源码的受管树，允许忽略缓存，保留提交。脏树返回 worktree_has_uncommitted_changes，用户仍可只结清。closed_external 与 discarded 分离，记录 worktreeCleaned。终态只展示回执，不再形成待办。
- **2026-12-13 · Item #452 澄清上条的终态回执。** Core 在读取活跃合回卡片时排除 `closed_external` 和 `discarded`，既有计划同样生效，无需迁移。桌面仅在当前视图收到本次 `mark_already_landed` 成功结清的结构化结果时原地显示紧凑回执。用户可关闭，下一条消息、切换 Bot 或重载后撤下。卡片快照不得重建该回执。持久记录仍归计划的 `deliveryHandoff`，可在工作现场的任务详情追溯。工作树诊断保留结清状态，不再提供可执行动作。
- Frost 卡片使用无分隔线的紧凑布局、语义圆点、可折行按钮与无框菜单。原因码仅作诊断。验收覆盖两主题隐藏窗口、键盘焦点、窄栏、真实 Git 冲突及回收、脏目录字节一致、远端引用不越权和九动作隔离。

### Item #449 · 2026-12-13 · 两步派单与受控收口

补充原 matter_dispatch 派单入口。Lead 在用户请求中调用 matter_create 时可给 spec_body，缺省由 brief 渲染。登记 spec.md 与不可变版本，返回 matterId、revision、specRef 和 specRevision。需要修订时调用 matter_spec_write(matter_id, spec_body, expected_revision?, operation_id?)。复用正文卫生与大小门禁，在所属项目写租约下拒绝终态及过期版本，版本不符返回 VERSION_CONFLICT。成功返回当前 revision、specRef 和 bytes。worker_start 绑定最新 revision 与 spec_ref，继续核验已登记文件与 SHA，旧 Run 的冻结约束不变。

matter_dispatch 与 worker_start 的 runtime_spec 和 matter_handoff_run 的 target_runtime 对外统一 instance_id、model、effort，保留历史 instanceId 输入，歧义双传拒绝。ADR 160 的 worktree_handoff_resolve 仅复用宿主卡片动作，继承 Item #435 的前台消息隔离。

<a id="item-523-receipt"></a>

## 2026-12-15 · Item #523 · 核验受阻终态主聊回执与四维状态投影一致契约

本节补充 D2 与 Item #387。执行（execution）看 Run 是否完成，核验（verification）看门禁与报告，收尾（finalization）看主 Bot 在 `matter_thread` 的处理记录，主聊送达（main-chat delivery）看目标主聊实际落盘的回执。四维独立，执行完成可以同时核验受阻，线程收尾完成也不能证明主聊已收到结论。

- `matter/execution` 与 `session_projection` 必须复用同一核验失败判定。独立核验状态为 `failed`、`infra_unavailable`、`blocked` 或核验报告未通过，均判为 `verification_failed`。例如确定性门禁因 `no_code_changes` 受阻时，即使唤醒携带 `result_ready` 与 `failureStage=verification`，也不得回落到 `awaiting_acceptance_technical`，或把已受阻、已收尾的任务显示为「等待主机器人汇报结果」。
- 对 `verification_failed` 或核验 `blocked` 终态，宿主复用 `matter_outbox` 投递幂等主聊结果回执，无需 `payload.status=failed` 或有效交付候选。以 `workspaceId / matterId / sessionId / followUpEpoch / resultRevision / briefRevision / originConversationId` 绑定同代结果。投递和补写前均校验原会话与目标的同 Bot 直连归属及合法 handoff 链，校验失败禁止投递。重放不得重复发出，旧代不得覆盖新代。
- 宿主先如实呈现受阻事实和原因。主 Bot 在 `matter_thread` 提交真实收尾回复后，核对同代引用，在原回执补齐署名结论与深链。若为 `NO_REPLY`，仅保留宿主事实，禁止伪造 Bot 发言。同代结果已有 `decision_gate` 决策卡或已交付回执时去重，不另发。上一轮的「已拍板」不抑制续作新一轮的回执。回执不代表已验收或已交付，不放宽验收门禁，也不触发自动重跑。
