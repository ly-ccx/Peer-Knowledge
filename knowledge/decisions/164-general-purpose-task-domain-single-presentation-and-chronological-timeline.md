# ADR 164 · 7 层第一性原理闭环架构：通用任务域、单一投影真相源与主聊自然序

创建时间：2026-12-17
最后更新：2026-12-17
决策日期：2026-12-17（Item #530，`e9589`）
状态：Accepted（A 级，Item #530 `e9589`，2026-12-17 经主人正式拍板批准 7 层第一性原理闭环顶层架构、`v0.1.0-rc.55` 纳入 Wave A–D + E1 的一次性实施范围及既有草稿 `Peer-Agent#764` 吸收取代策略；代码实施、门禁验证与发布验收另记）
级别：A-level
关联与演进（Related / Extends）：[ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md)、[ADR 160](./160-autonomous-orchestration-waits-cli-worktree-workbench-and-decision-gates.md)、[ADR 161](./161-ten-year-storage-fail-open-accounting-layered-verification-and-immutable-contracts.md)、[ADR 163](./163-single-logical-conversation-unified-sqlite-kernel-and-worker-mailbox.md)（并衔接 [ADR 144](./144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md)、[ADR 146](./146-builtin-global-peer-bot-and-cross-project-concierge.md)、[ADR 154](./154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md)、[ADR 158](./158-conversation-rendering-2-0-inline-sandbox-html-and-100x-streaming.md)、[ADR 162](./162-quiet-orchestration-rail-silent-turns-and-inline-entity-links.md)）

> **与既有 ADR 的演进边界**：[ADR 163](./163-single-logical-conversation-unified-sqlite-kernel-and-worker-mailbox.md) 完成了底层存储与并发内核减法（单逻辑主聊 `L`、单 SQLite 真值库 `matters.sqlite` v10 与轻量 Worker 邮箱）。本篇在 **严守 `v10/schema.sql` 零字节改动、零用户重迁** 的前提下，向上完成 7 层通用任务域解耦、五引擎真平权、全端 12 表面单一投影真相源（`MatterPresentationV1`）与主聊自然时间轴的顶层架构闭环。

| 既有决定 | 本文演进与修订范围 | 完整保留与继承 |
|---|---|---|
| [ADR 144](./144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md) / [ADR 160](./160-autonomous-orchestration-waits-cli-worktree-workbench-and-decision-gates.md) | 取消「一切写任务与外部引擎必须绑定托管 Git Worktree」的前置强锁；非 `git_worktree` 任务不再调用全目录 `worktree::discover`；0 commit 不再阻断 Settle。 | 显式代码隔离时的托管 Worktree、停止围栏、`expectedTargetTip` 乐观锁合回、安全清理与多仓目标绑定。 |
| [ADR 154](./154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md) / [ADR 146](./146-builtin-global-peer-bot-and-cross-project-concierge.md) | 拆除 Codex / Claude Code / OpenCode / ACP 四重 Worktree 强锁；补齐外部引擎 `FullLocal` 工具证据与 Claude `AskBeforeLocal`/`SessionLocal` Bash 实时审批；Global Bot 获得通用原地写入与五引擎平权；Wave E1 补齐外部 4 引擎逐字流式与 `reattach`。 | 原地无缝切换引擎、单次 Worker Run 引擎冻结、Manifest 与隔离安全红线、Gate 1–5 零泄漏发版防线。 |
| [ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) / [ADR 161](./161-ten-year-storage-fail-open-accounting-layered-verification-and-immutable-contracts.md) | 扩展 `ExecutionContract` 与 `verification_json` 为四正交通用任务域；宿主统一采集不可伪造 `ExecutionEvidenceFact` 与 `attentionFlags`；升级多行 `error_envelope`；废除外部输出超限清空整份报告。 | 不可变执行契约、Validate-Before-Cancel、Fail-Open 记账、冷热分段 JSONL、L1/L2 正交四态、先交付另行合入、`effect_unknown` 禁自动重放。 |
| [ADR 162](./162-quiet-orchestration-rail-silent-turns-and-inline-entity-links.md) / [ADR 163](./163-single-logical-conversation-unified-sqlite-kernel-and-worker-mailbox.md) | 废除主聊「抽走 `acked` 气泡 + 钉底重画裸 `<p>` `<Receipt>`」及底部永驻 `> 已汇报的事件 (N)`；建立后端唯一 `MatterPresentationV1` 驱动全端 12 表面；修复调度器 `JoinSet` 连坐中断、`LiveDispatcher` 死代码、无界投影查询与迁移 `worktree_cleanup_state='unknown'` 60s 永动唤醒。 | ADR 163 十条硬不变量、单逻辑主聊 `L`、`matters.sqlite` v10 物理表与 DDL 签名不变性、轻量 `worker_mailbox`、`timeline_outbox` 幂等落轴与 `rc.55` §9.2「本地先测、定版再 CI」放行顺序。 |

**源码法医审计基线**：本文全部 `文件:行号` 锚点均基于对 `Peer-Agent` 分支 `PeerAgent/rc-55-train` 精确提交 `9eaabd985870a8880e5e72f2ba9c041c6b58035b`（Tree `bb3b5ed47514fc5c42214ac379f18b93d036ed59`）的 100% 只读全链路源码核验，严格遵循 [Coding Agent 工程总纲](../architecture/00-engineering-philosophy.md) 的事实与推断分离原则。

---

## §1 · 背景与 5 大系统性根因（源码法医实证）

ADR 163 成功把底层存储与并发内核收敛到单逻辑主聊 `L`、单 SQLite 真值库 `matters.sqlite` v10 与轻量 Worker 邮箱。但因为此前缺少**自上而下的通用任务域、全表现层投影真相源与主聊自然时间轴顶层重构**，Round 54–59 实机复测连续暴露出的并非孤立 Defect，而是全仓同时潜伏的 **5 个同源结构性根因**。

### 1.1 五大系统性根因与精确源码证据

| 编号 | 系统性根因 | 本质架构冲突 | 精确源码锚点（`Peer-Agent@9eaabd985870`） |
|---|---|---|---|
| **R1** | **四层 Coding / Git 硬编码死锁与 0 commit 误杀** | Peer 是通用本地多 Agent 平台（磁盘清理、系统运维、排障、调研、文档、脚本、多仓、无 Git 目录与写代码平权），但协议、契约、派发准入、外部引擎四重隔离校验与结算门禁四层把 `write == code_patch == 必须 git worktree == 0 commit 即 blocked` 写死，形成非 Git 目录 Catch-22 死循环并误杀 0 commit 排查/清理交付。 | `crates/peer-protocol/src/projection.rs:23-29`<br>`crates/peer-project-agent/src/matter/contract.rs:77-95,104-125,174,202`<br>`crates/peer-project-agent/src/matter/primitives.rs:1454-1457,1986,2052-2066`<br>`crates/peer-project-agent/src/matter/execution.rs:364-392,535-566`<br>`crates/peer-project-agent/src/matter/primitives/successor.rs:124-141,591-619`<br>`crates/peer-project-agent/src/worktree.rs:335-338,465-496,913,1058`<br>`crates/peer-project-agent/src/global_bot.rs:93-97`<br>`crates/peer-project-agent/src/supervisor/isolation.rs:23-28`<br>`crates/peer-project-agent/src/supervisor.rs:2869-2871,2924-2935`<br>`crates/peer-project-agent/src/supervisor/external_worker.rs:66-75,149,221,332`<br>`crates/peer-runtime/src/conversation_host/direct_turn/worker_checkout.rs:18-37`<br>`crates/peer-runtime/src/harness/checkout.rs:29-52`<br>`crates/peer-project-agent/src/supervisor/gate.rs:147-177,551-588`<br>`crates/peer-project-agent/src/supervisor/terminal.rs:285-286`<br>`crates/peer-store/src/matter/v10/compat.sql:52`<br>`crates/peer-project-agent/src/vnext/projection.rs:85-95` |
| **R2** | **12 表面并存 8 套状态翻译器 + 6 套耗时格式化器** | 底层虽合一到 `matters.sqlite`，但读链路并存新 `read_projection_v1` 与旧 `project.matter.get/list` + `project.agent.list_sessions` + `compat.sql` + `projectAgentListAttention`，前端与 CLI 各自猜状态、写私有中文映射表与耗时格式器，必然「修 3 处漏第 4 处」（如修完工作现场与底栏后，右侧 `MatterDetailView` 顶栏仍经 `projectionAnchoring.ts` 硬编码字典吐红点「核对未通过，已汇报」）。 | `crates/peer-project-agent/src/vnext/projection.rs:70-249,414`<br>`apps/desktop/renderer/src/project-agent/state/projectionAnchoring.ts:225-256`<br>`apps/desktop/renderer/src/project-agent/state/matterDisplayState.ts:41-273`<br>`apps/desktop/renderer/src/project-agent/state/drawerState.ts:265-403`<br>`apps/desktop/renderer/src/project-agent/state/workerStatus.ts:15-61`<br>`apps/desktop/renderer/src/project-agent/state/taskExecutionDuration.ts:17-27,72-90`<br>`apps/desktop/renderer/src/project-agent/matter/MatterDetailView.tsx:248,399-405,605,624`<br>`apps/desktop/renderer/src/project-agent/task-workspace/TaskWorkspaceView.tsx:433,628-631`<br>`apps/desktop/renderer/src/project-agent/matter/Finalization.tsx:24,28-50,68`<br>`apps/desktop/renderer/src/project-agent/matter/MatterVerification.tsx:30-39`<br>`apps/desktop/renderer/src/project-agent/state/verdictStrip.ts:10-16`<br>`apps/desktop/renderer/src/project-agent/state/matterFailurePresentation.ts:4-107`<br>`apps/desktop/renderer/src/project-agent/conversation/BotAttentionBadge.tsx:9-17`<br>`crates/peer-cli/src/terminal/bot_shell/matter.rs:237-321` |
| **R3** | **主聊时间轴被两套渲染体系劫持：抽气泡 + 钉底 `<Receipt>` + 裸 `<p>` Markdown + 永驻折叠轨** | `filterRowsForProjection` 把时间轴里原本自然排序、完整 Markdown 渲染的 `ReplyBubble`/`ContinuousReply` 直接删掉，`selectBottomReceipts` 再把它拎到整段聊天最底端用 `<p>` 裸吐 Markdown 源码墙；同时 `ProjectionRail` 永久把所有有 `result_id` 的旧 Matter 钉在聊天底部 `> 已汇报的事件 (N)`，导致旧 `#59` 永远压在最新用户提问与实时思考气泡下面，且存在空 `.projection-actions` 与空壳卡片框。 | `apps/desktop/renderer/src/project-agent/state/projectionAnchoring.ts:151-182,202-223`<br>`apps/desktop/renderer/src/project-agent/conversation/BotMessageList.tsx:282-290,339-344,416-418,471-475`<br>`apps/desktop/renderer/src/project-agent/conversation/ProjectionSurfaces.tsx:23-140`<br>`apps/desktop/renderer/src/project-agent/conversation/CardView.tsx:59,201,203`<br>`apps/desktop/renderer/src/project-agent/state/quietFeedGrouping.ts:3-17`<br>`apps/desktop/renderer/src/project-agent/matter/MatterDetailView.tsx:399-405`<br>`crates/peer-project-agent/src/vnext/projection.rs:414,652-674,687` |
| **R4** | **五引擎「名义平权、实质断层」** | Codex / Claude Code / OpenCode / ACP 在 4 个独立层被锁死在 `goal-plans/worktrees`（连 `read_only` 调研和 Global Bot 都不放过）；`FullLocal` 下零宿主 `ToolProvenance` 留痕；Claude Code 在 `AskBeforeLocal`/`SessionLocal` 下直接将 `Bash/PowerShell` 写入 `disallowed_tools` 禁用而非弹窗审批；外部输出超 `MAX_MATTER_ARTIFACT_BYTES` 时直接 `content.clear()` 清空整份报告；外部 4 引擎未接入 `ClassicStreamRegistry`，切页仅剩每 500ms 的 1KB 截断预览且直接丢弃 Thinking。 | `crates/peer-project-agent/src/supervisor/isolation.rs:23-28`<br>`crates/peer-runtime/src/harness/checkout.rs:29-52`<br>`crates/peer-runtime/src/harness/permissions.rs:82-131`<br>`crates/peer-runtime/src/harness/worker.rs:252-263,300-316,486-500`<br>`crates/peer-runtime/src/harness/codex_approval.rs:101-185`<br>`crates/peer-runtime/src/harness/claude/approval.rs:120-148`<br>`crates/peer-runtime/src/harness/acp_approval.rs:96-200`<br>`crates/peer-runtime/src/harness/transcript.rs:213-243`<br>`crates/peer-runtime/src/conversation_tool_provenance.rs:157-235`<br>`crates/peer-project-agent/src/supervisor/external_worker.rs:66-75,421-479,562-593`<br>`crates/peer-core-rpc/src/classic_streams.rs:175-248,419`<br>`apps/desktop/renderer/src/project-agent/drawer/ReadOnlyConversationView.tsx:101-104` |
| **R5** | **后台调度、维护循环与 v10 存储的 5 颗隐性定时炸弹** | ① `UnifiedScheduler::run` 单工作区 `commit?` 报错冒泡 Drop 全局 `JoinSet`，连坐中断全 App 全部正常 Bot 在途作业；② `LiveDispatcher` 未覆写 `bindings()`/`single_concurrency()`，熔断器与单并发抢占为死代码；③ 迁移 `runs.sql` 给全部旧 Run 写死 `worktree_cleanup_state='unknown'`，触发每 60s 永动维护唤醒并阻断工作区擦除；④ `read_bot_projection_snapshot` 无 `LIMIT` 扫全库历史且 `compat.sql` 含 N+1 关联子查询；⑤ `v10/upgrade.rs` 对全库 `sqlite_schema` 做 SHA-256 严格签名校验，任何未升版本的 1 字节 DDL 改动都会瞬间将现有用户库判为 `Error::Corrupt`。另 `ensure_concurrency` 仅检查单 Matter 内并发，跨 Matter 写同目录无锁。 | `crates/peer-project-agent/src/vnext/scheduler.rs:81-86,190-194`<br>`crates/peer-core-rpc/src/project_host/due.rs:11-31,74,103,125,139-149,185`<br>`crates/peer-store/src/matter/v10/runs.sql:26-27`<br>`crates/peer-store/src/matter/v10/heartbeat.rs:87,129-131`<br>`crates/peer-project-agent/src/host/maintenance.rs:27-44`<br>`crates/peer-store/src/matter/v10/maintenance.rs:211`<br>`crates/peer-store/src/matter/v10/projection.rs:361-372`<br>`crates/peer-store/src/matter/v10/compat.sql:36-75`<br>`crates/peer-store/src/matter/v10/upgrade.rs:22-33,105-124`<br>`crates/peer-project-agent/src/matter/execution.rs:287-308`<br>`crates/peer-project-agent/src/bot_bus/index.rs:26,90`<br>`apps/desktop/electron/main/provider-configuration-application-service.mjs:101-105`<br>`crates/peer-store/src/credentials/sibling.rs:117-250` |

### 1.2 非代码 Bot 场景端到端实证走查（Catch-22 死循环复盘）

1. **普通非 Git 目录（如 `~/Downloads` 或空文件夹）派发「磁盘清理大师」**：
   - `primitives.rs:1454-1457` 默认 `workspaceMode="worktree"`、`read_only=false` → `contract.rs:109` 强制生成 `DeliveryContract::CodePatch`。
   - 若目录超过 `4096` 项，`worktree.rs:335-338` 第一步即以 `git_discovery_limit` / `WORKTREE_ADMISSION_REJECTED` 报错中止。
   - 若少于 `4096` 项，`worktree.rs:485-496` 拒单 `WORKTREE_REQUIRES_GIT_REPO` 并提示改用 `shared_workspace`；改传后 `primitives.rs:1986` 将 `shared_workspace` 映射为 `isolation="none"`：
     - **Peer Core** 进入 `contract.rs:90-93` 立即触发 `delivery_requires_authorized_worktree` 死锁（唯一逃生口是谎报 `deliveryContract="research_report"` 利用 `contract.rs:88` 漏检 `!read_only`）；
     - **外部 4 引擎** 在 `isolation.rs:23-28`、`supervisor.rs:2869`、`external_worker.rs:66-75`、`harness/checkout.rs:29-52` 四层全遭 `runtime_worker_worktree_required` 硬拒。
2. **多仓父目录（本身无 `.git`，下挂多个子仓库）派发「日志清理 / 跨仓调研」**：子仓超 16 触发 `git_discovery_limit`；子仓 2–16 未指定 `targetRepo` 即触发 `TARGET_REPO_REQUIRED`（`worktree.rs:465-484`），哪怕任务根本不改任何代码仓。
3. **Git 仓内跑只读复核（`#58`）或清理脚本**：默认可写模式强建 Worktree，0 commit 触发 `gate.rs:581` `NO_CODE_CHANGES` → `verification_status="blocked"` → `compat.sql:52` `verification_failed` → UI 报「核对未通过 / 本次未产生代码提交」；改 `read_only` + 外部引擎则被 `isolation.rs:25` 强拉进 Worktree，任何缓存落盘即触发 `dirty_worktree` / `unexpected_changes`（`gate.rs:148-154,559-563`）。
4. **系统提示词与呈现层 Git 语境渗透**：`contract.rs:202`（`REPORT_FORMAT`）、`system_context.rs:203,227-232`、`spec_files.rs:182,206`、`control_mcp/transport.rs:21`、`control_mcp/tools.rs:324,490-493` 把通用子任务引导向 `code_patch` + `git commit`；前端 `MatterHandoffDialog.tsx:16`、`HandoffCardView.tsx:18-53`、`TaskBranchLineage.tsx:23-38`、`MatterDossier.tsx:37,150` 与 CLI `peer-cli/src/terminal/bot_shell/matter.rs:311-321` 在非代码任务上强行渲染「工作树 / 分支 / 差异」。

---

## §2 · 全局 7 层闭环架构分布总图与设计原则

遵循 Peer 第一性原理宪法五分边界：

- **模型负责认知**：主 Bot 与子 Worker 专注意图理解、任务拆解、工具调用、报告撰写与开放域判断；
- **本地负责能力**：宿主提供五引擎平权执行、目录写租约、实时权限审批、进程树围栏与可选 Git Worktree；
- **界面负责表达**：全端 12 表面只做纯薄壳渲染与交互触发，严禁推导状态或各自拼装中文文案；
- **契约负责边界**：四正交执行契约与 v10 零 DDL 存储不变量冻结安全与并发底线；
- **证据负责治理**：宿主自动采集不可伪造的客观执行事实与 `attentionFlags`，用证据而非口头自证或强制 Commit 守护可信度。

### 2.1 全局 7 层闭环架构分布总图

```mermaid
flowchart TB
    Entry["用户与主 Bot 意图入口 (主聊 / 任务书 / CLI / Mobile)"]

    subgraph L1["L1 · 契约与执行环境准入层 (控制面入口)"]
        L1A["四正交契约解析: accessMode 与 workspaceBinding"]
        L1B["按需受限 Git 发现 (非 git_worktree 零调用)"]
        L1C["跨 Matter 规范路径读写租约 与 LocalAccessLevel 校验"]
    end

    subgraph L2["L2 · 五引擎统一执行与权限桥接层 (数据面执行)"]
        L2A["WorkerCheckout 二元抽象: InPlace 或 ManagedWorktree"]
        L2B["五引擎平权运行: Peer Core / Codex / Claude Code / OpenCode / ACP"]
        L2C["实时审批钩子 + 统一工具观察流 + 溢出附件保留 + 进程树围栏 + ClassicStreamRegistry"]
    end

    subgraph L3["L3 · 领域无关结算底线与客观证据层 (结算裁决门)"]
        L3A["确定终态判定 (未确认强制 effect_unknown 且 retryable 等于 0)"]
        L3B["报告完整校验 + 扩展多行 error_envelope 拦截 (废除 0 commit 阻断 Settle)"]
        L3C["宿主自动冻结不可伪造 ExecutionEvidenceFact 与 attentionFlags"]
    end

    subgraph L4["L4 · 可选代码合回守卫层 (仅 git_worktree 旁路)"]
        L4A["Settle 客观采集 worktreeFacts (0 commit 中性直通, 不弹合并卡)"]
        L4B["Merge 前置守卫: aheadCommits 至少 1 且 dirtyCount 等于 0 且乐观锁校验"]
    end

    subgraph L5["L5 · 事务真值内核与统一调度维护层 (持久化与调度中枢)"]
        L5A["matters.sqlite v10 零 DDL 变更内核 (contract_json v2 与 verification_json 扩展)"]
        L5B["worker_mailbox / timeline_outbox / turn_attempts 幂等状态机"]
        L5C["单区容错 UnifiedScheduler + LiveDispatcher 熔断器 + 迁移 unknown 维护自愈"]
    end

    subgraph L6["L6 · 单一读投影与展示真相层 (无锁读模型)"]
        L6A["有界快照 read_bot_projection_snapshot (活跃全量 + 历史游标分页)"]
        L6B["全仓唯一推导函数 build_matter_presentation 产出 MatterPresentationV1"]
        L6C["同步注入 read_projection_v1 与 project.matter.list 和 project.matter.get"]
    end

    subgraph L7["L7 · 主聊自然时间轴与 12 端表达层 (全端薄壳消费)"]
        L7A["主聊自然序 ContinuousReply + 未入轴异常 Receipt + 唯一底栏 ProjectionBar"]
        L7B["全端 12 表面 S1-S12 同源消费 MatterPresentationV1 与唯一 formatDuration"]
    end

    Entry -->|"1. 控制流: 派发 / 升级 / 续跑命令"| L1
    L1 -->|"1. 控制流: 冻结契约与已获批路径租约"| L2
    L2 -->|"1. 控制流: 进程终态 + 报告 + 工具观察流"| L3
    L3 -->|"2. 通用结算主干: 全部任务直回真值内核"| L5
    L3 -.->|"3. 可选 Git 旁路: 仅 git_worktree 采集工作树事实"| L4
    L4 -.->|"3. 冻结 worktreeFacts 与合回/补救写回"| L5
    L5 -->|"4. 无锁只读投影快照 (generation + snapshotSeq)"| L6
    L6 -->|"4. 单一展示真相源 MatterPresentationV1"| L7
    L7 -.->|"用户新指令 / 审批 / 重试 / 核对 / 关闭经宿主命令回流"| L1
    L7 -.->|"用户显式触发 Merge / 补提交 / 丢弃动作直达守卫"| L4
```

### 2.2 四类架构链路语义说明

| 链路类别 | 图示路径 | 架构约束与单向依赖边界 |
|---|---|---|
| **1. 控制与执行主链** | `Entry → L1 → L2 → L3` | 所有派发、提权、续跑必须经 L1 冻结契约与路径租约后方可进入 L2 启动执行；L2 严禁越权改写业务状态或直接向主聊发消息，只向 L3 交付确定终态、报告文件与原始工具观察流。 |
| **2. 通用结算回流主干** | `L3 → L5` | 磁盘清理、运维、调研、文档、0 commit 排查与代码补丁全部走同一条领域无关结算主干写入 L5；L3 冻结不可伪造 `ExecutionEvidenceFact` 与 `attentionFlags`，不以 Git Commit 数量拦截主干。 |
| **3. 可选 Git 旁路** | `L3 -.-> L4 -.-> L5` 与 `L7 -.-> L4` | **仅当 `workspaceBinding == git_worktree` 时激活**。Settle 阶段只采集客观 `worktreeFacts` 并落入 `verification_json`；合回守卫（`HandoffCard`）仅由用户显式动作触发，带 `expectedTargetTip` 乐观锁与脏改动拦阻。 |
| **4. 无锁读投影与操作闭环** | `L5 → L6 → L7 -.-> L1 / L4` | 读链路严格无写副作用，L6 是全仓唯一允许推导展示状态与文案的模块；L7 全端 12 表面只做薄壳呈现，所有用户写意图通过显式宿主 RPC（携带 `expectedVersion` / `operationId`）回流 L1/L4/L5。 |

---

## §3 · 七大架构分层逐块详尽定义

本章严格按照 **L1 → L7** 顺序，对每一架构层统一给出 **① 全局架构位置、② 唯一职责定位与非职责红线、③ 与上下游的契约衔接、④ 修正的结构性问题与源码锚点、⑤ 精简与重构带来的可观测系统结果、⑥ 精简后引出的新边界风险与架构级配套兜底** 六个维度的权威规格。

---

### §3.1 L1 · 契约与执行环境准入层（控制面入口）

1. **全局架构位置**：
   - 位于用户/主 Bot 派发入口（`Entry`）之后、五引擎执行桥接层（L2）之前，是**控制面最前端准入闸口**；与 L5 共同完成 Run 预约落库（`reserved`），是唯一能决定一个子任务「能否启动、用何权限、绑何路径」的守门人。
2. **唯一职责定位与非职责红线**：
   - **唯一职责**：将上层意图解析为正交冻结契约（`accessMode × workspaceBinding`）；按需执行受限 Git 仓库发现；核验 Bot `LocalAccessLevel` 与授权边界；在 `in_place + workspace_write` 场景下申请跨 Matter 规范路径读写租约；对升级（`upgrade_contract`）与续跑（`successor`）执行先检后切与合法推导。
   - **非职责红线**：绝不预设「可写任务必然是写代码」；绝不对非 `git_worktree` 请求扫描目录树或触发 Git 发现；绝不直接启动子进程、不执行业务工具、不裁决交付质量、不改写展示层文案。
3. **与上下游的契约衔接**：
   - **上游输入**：来自主聊工具 `matter_dispatch` / Control MCP / CLI / 任务书续跑与升级命令的结构化请求 `{ workspaceId, botId, matterId?, taskKind?, accessMode, workspaceBinding?, targetRepo?, runtimeIdentity, operationId }`，以及 L5 当前 Bot 授权策略（`LocalAccessLevel`）与既有 Matter 历史态。
   - **下游输出**：向 L5 提交不可变冻结 Run 预约与 `contract_json` v2（附带 v10 兼容物理列映射与 `contract_digest`）；向 L2 移交经过规范化校验的 `AdmittedExecutionContext { runId, accessMode, checkoutSpec (InPlace | ManagedWorktree), pathLeaseToken?, runtimeIdentity, permissionPolicy }`；准入拒绝时返回结构化拒绝码（如 `RESTRICTED_LOCAL_READ_ONLY`、`WORKSPACE_WRITE_LOCKED`、`WORKTREE_REQUIRES_GIT_REPO`），绝不陷入互指死循环。
4. **修正的结构性问题与源码锚点**：
   - 解除 `crates/peer-project-agent/src/matter/contract.rs:77-95,104-125,174` 中 `read_only=false → CodePatch`、只认 `"research"|"code"` 与非只读强绑 worktree 的 `delivery_requires_authorized_worktree` 死锁（并堵住 `contract.rs:88` `research_report` 漏检 `!read_only` 漏洞）；
   - 修正 `crates/peer-project-agent/src/matter/primitives.rs:1454-1457,1986,2052-2066` 默认硬填 `workspaceMode="worktree"` 及 `shared_workspace → "none"` 触发的 Catch-22；
   - 修正 `crates/peer-project-agent/src/matter/execution.rs:364-392,535-566` 与 `crates/peer-project-agent/src/matter/primitives/successor.rs:124-141,591-619` 启动/升级/续跑硬编码 `"worktree"`；
   - 根治 `crates/peer-project-agent/src/worktree.rs:335-338,465-496` 对普通目录全量扫描触发 `>4096` 项 / `>16` 子仓 `git_discovery_limit` 与多仓父目录 `TARGET_REPO_REQUIRED` 阻断；
   - 解除 `crates/peer-project-agent/src/global_bot.rs:93-97` + `worktree.rs:913,1058` 导致的 Global Bot 写任务与外引擎不可用死锁；
   - 补齐 `crates/peer-project-agent/src/matter/execution.rs:287-308` 仅限单 Matter 并发检查、缺少跨 Matter 写目录锁（`bot_bus/index.rs:26,90` 仅为广播标签）的竞态漏洞；
   - 同步清理 `system_context.rs:203,227-232`、`contract.rs:202`、`spec_files.rs:182,206`、`control_mcp/transport.rs:21`、`control_mcp/tools.rs:324,490-493` 中的 Coding/Worktree 默认偏置提示词。
5. **精简与重构带来的可观测系统结果**：
   - 在 `~/Downloads`（即使含 50,000+ 文件）、普通空目录、多仓父目录、内置 Global Bot 上，用户用任意 5 种引擎派发磁盘清理、运维脚本、调研或文档整理均可一次通过准入并直接启动；
   - 只读调研/复核无论选用 Peer Core 还是外部 4 引擎，均零 Worktree 创建开销、零 Git 发现扫描；
   - `RestrictedLocal` 模式仍 100% 拦截任何写/清理/提权请求，并返回统一可理解的人话拒绝原因与设置直达动作。
6. **精简后引出的新边界风险与架构级配套兜底**：
   - **风险 1（非 Git 并发写撞车）**：放开 `in_place + workspace_write` 后，两个并行 Matter 可能同时删改同一目录（如 `~/Downloads`）造成数据破坏（场景 #8）。
     - **配套兜底**：引入宿主级**跨 Matter 规范路径作用域读写租约**（基于 `canonicalize` 后的目录根路径）：支持多读并发、单写独占；写请求若发现相同规范路径、祖先路径或子孙路径已被另一活跃写 Run 持有，则按契约自动排队或明确返回 `WORKSPACE_WRITE_LOCKED` 提示排队，绝不裸奔竞态。
   - **风险 2（无契约老任务续跑误提权）**：v9 迁移老任务 `contract_json='{}'` 放宽续跑限制后可能绕过当前 Bot 访问策略。
     - **配套兜底**：续跑与 `upgrade_contract` 必须按「先检后切 + 重验当前 Bot `LocalAccessLevel` + 验证旧进程已停稳」三步准入，老任务仅按当前目录是否 Git 与本次用户授权重新推导，绝不自动提权。
   - **风险 3（Git 发现误扫慢盘或巨型 `node_modules`）**：显式选择 `git_worktree` 时若仍递归扫全树会再次卡死。
     - **配套兜底**：非 `git_worktree` 任务**零调用** `worktree::discover`；仅显式 `git_worktree` 时先检查根目录自身 `.git`，必要时仅做有界浅探测（`depth <= 2`）并硬跳过 `.git`、`node_modules`、`target`、`.venv`、常见缓存目录。

---

### §3.2 L2 · 五引擎统一执行与权限桥接层（数据面执行）

1. **全局架构位置**：
   - 位于控制面准入层（L1）与结算裁决层（L3）之间，是**数据面核心执行层**，承载 Peer Core、Codex（`app-server`）、Claude Code、OpenCode、ACP 全部 5 类运行时的启动、目录封装、权限审批、进程树管控、实时流式与工具观测采集。
2. **唯一职责定位与非职责红线**：
   - **唯一职责**：按 L1 冻结的 `AdmittedExecutionContext` 实例化 `WorkerCheckout`（`InPlace` 或 `ManagedWorktree`）；拉起对应 Runtime 进程并套用进程树围栏；将 `LocalAccessLevel` 统一桥接为各引擎的实时权限审批回调；把全部 5 类引擎的命令、文件变更、退出码与输出摘要桥接为统一的宿主工具观察流；保护大体积输出不丢失；向前端/CLI/Mobile 暴露统一的逐字流式与切页 `reattach` 视图（Wave E1 纳入 `rc.55`）。
   - **非职责红线**：绝不自行修改冻结契约或切换执行引擎；绝不直接向主聊写入业务消息或越过 L3 直接宣告任务「核验通过」；绝不因输出超体积上限静默清空 Worker 已产出的报告；绝不绕过 `LocalAccessLevel` 放行未授权破坏性操作。
3. **与上下游的契约衔接**：
   - **上游输入**：L1 交付的 `AdmittedExecutionContext`（含 `WorkerCheckout` 规格、权限等级、冻结引擎/模型配置、取消令牌与路径写租约句柄）及 L5 的 `worker_mailbox` 应答消息。
   - **下游输出**：向 L3 交付确定性进程终态（`completed | failed | cancelled | interrupted | effect_unknown`）、完整或头尾截断+溢出附件引用的 `report.md` 产物、以及五引擎同构的客观工具观察流（`ToolProvenance` 兼容事实序列）；向流式订阅者推送 `ClassicStreamRegistry` 事件（文本增量、Thinking 增量、工具阶段事件，支持 `reattach`）；阻塞提问通过 L5 `worker_mailbox`（`kind='question'`）上送。
4. **修正的结构性问题与源码锚点**：
   - 拆除外部 4 引擎的四层 Worktree 强锁：`crates/peer-project-agent/src/supervisor/isolation.rs:23-28`（消除连 `read_only=true` 也强升 `worktree`）、`crates/peer-project-agent/src/supervisor.rs:2869-2871,2924-2935`、`crates/peer-project-agent/src/supervisor/external_worker.rs:66-75,149,221,332`、`crates/peer-runtime/src/conversation_host/direct_turn/worker_checkout.rs:18-37`、`crates/peer-runtime/src/harness/checkout.rs:29-52`；
   - 终结外部引擎 `FullLocal` 证据黑盒：打通 `crates/peer-runtime/src/harness/worker.rs:252-263`（Codex `item/completed`）、`harness/worker.rs:300-316` + `claude/approval.rs:120-139` + `harness/transcript.rs:213-243`（Claude Code 工具参数/命令/退出码）、`harness/worker.rs:486-500` + `acp_approval.rs:96-100`（OpenCode/ACP `tool_call_update`），对齐 Peer Core `conversation_tool_provenance.rs:157-235` 的客观留痕粒度；
   - 修复 Claude Code 审批失权：`crates/peer-runtime/src/harness/permissions.rs:112-131` 在 `AskBeforeLocal`/`SessionLocal` 下不再将 `"NotebookEdit,Bash,PowerShell"` 写入 `disallowed_tools`，改为接入实时权限审批钩子；同时校正 Codex `harness/permissions.rs:82-94` 权限映射与沙箱说明；
   - 修复超限静默清空灾难：`crates/peer-project-agent/src/supervisor/external_worker.rs:422-430,586-593` 超 `MAX_MATTER_ARTIFACT_BYTES` 不再 `content.clear()`，改为头尾有界保留 + 完整原始输出落盘溢出附件引用；
   - 补齐外部 4 引擎流式平权（Wave E1 纳入 `rc.55`）：替换 `external_worker.rs:421-479` 每 500ms 1024B 截断预览与第 478 行直接丢弃 Thinking 的降级路径，统一接入 `crates/peer-core-rpc/src/classic_streams.rs:175-248,419`，与 `ReadOnlyConversationView.tsx:101-104` 实现切页 `reattach` 零丢字。
5. **精简与重构带来的可观测系统结果**：
   - 五类引擎在非 Git 目录、Global Bot、多仓父目录与 Git 仓库四类环境下均能一致运行，真正兑现 ADR 154「五引擎平权」；
   - 用 Codex / Claude Code / OpenCode / ACP 在 `FullLocal` 下清理磁盘或跑运维命令后，主 Bot 与主人都能看到真实执行的命令、路径、退出码与截断输出摘要；
   - 用 Claude Code 在默认 `AskBeforeLocal`/`SessionLocal` 下执行 Shell 命令会像 Peer Core / Codex 一样弹出审批卡，不再一刀切禁用工具；
   - 五引擎长任务切进切出任务工作台均能逐字流式观看正文与 Thinking，且超长输出永不再被静默清空。
6. **精简后引出的新边界风险与架构级配套兜底**：
   - **风险 1（外部引擎 `in_place` 路径穿越与符号链接逃逸）**：脱离 `goal-plans/worktrees` 目录前缀校验后，恶意外参或 symlink 可能把写操作导向非授权目录。
     - **配套兜底**：`WorkerCheckout::InPlace(canonical_path)` 在启动与每次可拦截路径访问前强制执行 `canonicalize` 前缀校验与 symlink 边界解析，并强制绑定 L1 授予的规范路径读写租约（`pathLeaseToken`）；`FullLocal` 越界访问继续遵循 Bot 授权边界与 OS 沙箱约束（ADR 156）。
   - **风险 2（外部引擎进程崩溃、失联或停止未确认）**：外部子进程可能已发出不可逆删除命令后断联或被强杀，造成未知副作用（场景 #3）。
     - **配套兜底**：保持 `harness/process_tree.rs:148` 进程树清理与 `external_worker.rs:562-578` 的终态确认门；凡未获得协议明确终态（如 Codex turn completed 无 error、Claude result、ACP `end_turn`）或停机未确认者，一律硬转 `effect_unknown` + `retryable=0` 禁止自动重放，且崩溃前已刷盘的客观工具观察流永久保留供人工对账。
   - **风险 3（外部引擎大输出或高频事件撑爆内存与 IPC）**：接入 `ClassicStreamRegistry` 与工具观测采集后，大日志命令可能产生数十 MB 流数据。
     - **配套兜底**：单条工具观察流仅持久化有界摘要（命令 argv、cwd、exitCode、首尾截断输出），超过 `MAX_MATTER_ARTIFACT_BYTES` 的完整正文写入受管溢出附件文件（只读引用 + SHA-256），正文区保留有界头尾片段并附加 `report_truncated` 标记。
   - **风险 4（外部审批断联与 macOS 休眠租约误杀）**：`external_protocol_approvals` 受 `schema.sql:481-505`（`external_only_park`）约束不能持久挂起，休眠超 15s 易触发 `heartbeat.rs:87` `lease_lost`。
     - **配套兜底**：审批断联保持保守转 `effect_unknown` 不盲放行；`rc.55` 之后的 Wave E2 进一步引入休眠时钟跳变检测与本地子进程 PID/generation 活体探测宽限续租。

---

### §3.3 L3 · 领域无关结算底线与客观证据层（结算裁决门）

1. **全局架构位置**：
   - 位于数据面执行层（L2）之后、事务真值内核（L5）之前（并按需向可选 Git 旁路 L4 委托采集 `worktreeFacts`），是**所有子任务完成时的统一最小确定性裁决门**。
2. **唯一职责定位与非职责红线**：
   - **唯一职责**：执行**领域无关、零 LLM 参与**的最小确定性底线校验（协议终态确认 + 报告非空合法 UTF-8 + 扩展多行 `error_envelope` 拦截）；汇总宿主不可伪造的客观证据包 `ExecutionEvidenceFact`；基于客观事实计算防假完成警示标记 `attentionFlags`；仅在显式 `requireIndependentVerifier: true` 或浏览器交互证据复核时触发可选 L2 独立 Verifier；随后把确定事实与报告一并交给 L5 进入主 Bot 收尾（Finalization）。
   - **非职责红线**：绝不以「未产生 Git Commit（`NO_CODE_CHANGES`）」阻断 Settle；绝不强迫任务报告末尾拼接刚性 JSON manifest；绝不以用户主仓库存在未提交脏文件拦截非托管隔离任务；绝不越权代替主 Bot 与主人对开放域业务质量判「核对未通过」。
3. **与上下游的契约衔接**：
   - **上游输入**：L2 交付的进程终态、`report.md`（及可选溢出附件元数据）、统一工具观察流，以及（仅当 `workspaceBinding == git_worktree` 时）L4 采集的只读 `worktreeFacts`。
   - **下游输出**：向 L5 `matter_results` 写入唯一不可变结算事实：`execution_outcome`、`verification_status`（仅因协议/空报告/错误壳等真底线失败落 `blocked`，通用正常交付与 0 commit 均落 `passed`）及扩展 `verification_json { evidenceFacts, worktreeFacts?, attentionFlags }`；同时写入 `worker_mailbox(kind='settled')` 驱动主 Bot 后台收尾，强制将 `ExecutionEvidenceFact` 与 `attentionFlags` 注入主 Bot 收尾上下文。
4. **修正的结构性问题与源码锚点**：
   - 彻底删除 `crates/peer-project-agent/src/supervisor/gate.rs:551-588`（特别是 line 581 `NO_CODE_CHANGES → Err("no_code_changes")`）作为任务结算阻断门禁，消除 `supervisor/terminal.rs:285-286` → `v10/compat.sql:52` → `vnext/projection.rs:85-95` 的连锁「核对未通过」误杀；
   - 升级 `crates/peer-project-agent/src/supervisor/gate.rs:5-29` 的 `error_envelope` 检测器：补齐此前漏检的多行 Provider/CLI 错误文本（如 `HTTP 429/400/500/502/503`、`rate_limit_exceeded`、`insufficient_quota`、`invalid_api_key` 且 `toolCallCount == 0`）；
   - 补齐 `crates/peer-project-agent/src/supervisor/gate.rs:147-177,452-468` 中对脏 Worktree 简单判死刑的粗暴逻辑（改为事实采集 + `uncommitted_worktree_changes` 标记并交给 L4 拦 Merge）；
   - 填补此前 `gate.rs` 对 0 工具调用口头自证「已完成清理 12GB」与部分命令被拒绝审批后状态失真的盲区。
5. **精简与重构带来的可观测系统结果**：
   - 磁盘清理、运维脚本、文档整理、以及 Git 仓内「排查完确认无需改码（0 commit）」的任务全部干净通过 Settle，不再出现刺眼的「本次未产生代码提交 / 核对未通过」；
   - 主 Bot 收尾时不再只能盲信 Worker 自述的 `report.md`，而是天然拿到宿主采集的客观工具执行账单，汇报客观诚实；
   - 真正的 Provider 多行 429/400/5xx 报错壳 100% 被拦截在 L3，不再污染主聊为假成功回复。
6. **精简后引出的新边界风险与架构级配套兜底**：
   - **风险 1（取消 Commit 门禁后的模型「空口自证」假完成）**：通用可写任务不再要求 Git Commit 后，能力较弱的模型可能一次工具都没调就输出「已帮你清理 12GB 缓存」（场景 #9）。
     - **配套兜底**：宿主自动冻结不可伪造的 `ExecutionEvidenceFact { toolCallCount, failedToolCount, deniedToolCount, commandSamples, touchedPathCount }`；当 `accessMode == workspace_write && toolCallCount == 0` 时强制写入 `attentionFlags: ["zero_tool_execution"]`，在主 Bot 收尾 Prompt 与详情页显眼警示「未观测到实际本地工具执行，谨防口头自证」，严禁主 Bot 装作已实际执行。
   - **风险 2（部分不可逆副作用已落地但后续命令被拒或失败）**：如前 3 条 `rm` 已执行成功，第 4 条被用户拒绝审批或报错退出（场景 #2）。
     - **配套兜底**：当 `deniedToolCount > 0` 或（`failedToolCount > 0` 且已有成功写/命令调用）时，强制写入 `attentionFlags: ["partial_execution_with_denials"]`，将已执行与被拒/失败命令样本如实呈报主 Bot 与主人，**严禁系统自动全量重跑**。
   - **风险 3（多行报错壳逃逸）**：CLI 或上游代理经常返回带堆栈或换行的 `Error: 429 Too Many Requests\n...`，旧单行正则直接漏放。
     - **配套兜底**：`error_envelope` 升级为多行结构化识别器，结合 `toolCallCount == 0` 信号精准识别 4xx/5xx、限流、配额耗尽、鉴权失效等报错壳并归类为 `DeliveryValidity::ErrorStubRejected`。
   - **风险 4（崩溃 `effect_unknown` 人工无据对账）**：进程强杀后 `retryable=0` 防住了自动重放，但用户不知道删到哪一步（场景 #3）。
     - **配套兜底**：L3 在写入 `effect_unknown` 时同步快照崩溃前已落盘的 `ExecutionEvidenceFact`（最后命令样本、成功步数、未确认在途步），直接供 L6/L7 对账卡片展示。

---

### §3.4 L4 · 可选代码合回守卫层（仅 `git_worktree` 旁路）

1. **全局架构位置**：
   - 位于结算层（L3）与表达层（L7）之间的**纯可选 Git 旁路域**，**当且仅当 Run 绑定了 `workspaceBinding == git_worktree` 时参与工作**；对一切 `in_place` 任务（含非 Git 目录、Global Bot、只读调研、Git 仓内非代码运维脚本）完全透明静默。
2. **唯一职责定位与非职责红线**：
   - **唯一职责**：两项独立职责——① **Settle 侧只读事实采集**：在托管 Worktree 上客观读取 `worktreeFacts`（`baseCommit`, `headCommit`, `aheadCommits`, `dirtyCount`, `untrackedCount`, `unfinishedGitOp`, `changedFiles`, `diffStat`）交由 L3 落盘；② **Merge 侧前置守卫与合回执行**：严格把关用户显式触发的分支合回（`HandoffCard`）及脏工作树补救动作（查看未提交差异 / 交由 Worker 补提交 / 丢弃工作树）。
   - **非职责红线**：绝不把 `aheadCommits == 0` 判为任务失败或验证阻断；绝不自动静默把代码合回用户主分支；绝不在非 `git_worktree` 任务上注入工作树分支血缘、空白差异页或「共享工作树变更」错误提示。
3. **与上下游的契约衔接**：
   - **上游输入**：① 来自 L3 的只读采集请求（`ManagedWorktree` 路径与基线提交）；② 来自 L7 用户显式点击的合回/补救命令 `{ matterId, runId, action: merge | inspect_dirty | ask_worker_commit | discard_worktree, expectedTargetTip, operationId }`。
   - **下游输出**：① 向 L3 返回纯客观 `WorktreeFacts`（零阻断裁决权）；② 向 L5 写入合回结果、冲突文件快照、或工作树清理状态（`run_resources.worktree_cleanup_state`），并由 L6 派生 `HandoffCard` 与脏改动动作可用性。
4. **修正的结构性问题与源码锚点**：
   - 解除 `crates/peer-project-agent/src/supervisor/gate.rs:155-177,452-468,551-588` 把 `aheadCommits == 0` 和 `dirty_worktree` 混在任务结算失败里的耦合；
   - 清理非代码任务上的 Git 语境溢出：`apps/desktop/renderer/src/project-agent/matter/MatterHandoffDialog.tsx:16`（硬编码「先核对共享工作树上的变更」）、`conversation/HandoffCardView.tsx:18-53`、`task-workspace/TaskBranchLineage.tsx:23-38`（把 `isolation="none"` 画成主分支血缘条）、`matter/MatterDossier.tsx:37,150`（无 Git 仍强显差异 Tab）、`crates/peer-cli/src/terminal/bot_shell/matter.rs:311-321`（无 Git 固定画 `lineage —`）；
   - 保留并加固 `HandoffCardView.tsx:55-73,110-166` 已有的冲突文件列表、`expectedTargetTip` 乐观锁与 `askLeadBot` 解冲突导流。
5. **精简与重构带来的可观测系统结果**：
   - Git 仓内排查确认无需改码（`aheadCommits == 0`）时，详情页仅柔和呈现中性信息「工作树无新增提交」，**零警告、零弹出合并卡**；
   - 改完代码忘了 `git commit`（`dirtyCount > 0`）时，主聊正常如实呈报工作成果与未提交文件数，详情页直接禁用 Merge 按钮并给出清晰三选一补救动作，不再冰冷报错迫使用户盲目重跑；
   - 非代码任务全程干净无 Git/Worktree/Diff 噪音术语。
6. **精简后引出的新边界风险与架构级配套兜底**：
   - **风险 1（脏工作树跳过旧 Settle 阻断后被误合并或无声遗弃）**：若放行 Settle 却未严格锁死 Merge，可能遗漏未提交修改（场景 #6）。
     - **配套兜底**：L4 Merge 前置守卫强制要求三条件同时成立：`aheadCommits > 0 && dirtyCount == 0 && unfinishedGitOp == None`。任一不满足时 Merge 动作硬禁用；`dirtyCount > 0 || untrackedCount > 0` 时 L3 自动附加 `attentionFlags: ["uncommitted_worktree_changes"]`，且工作树受引用计数与清理围栏保护，禁止 GC 自动静默删除含未提交改动的脏工作树。
   - **风险 2（主仓前进或合并冲突覆盖用户未保存工作）**：Worker 提交期间主仓 HEAD 推进或主仓存在冲突（场景 #7）。
     - **配套兜底**：合回必须校验 `expectedTargetTip` 乐观锁与主仓冲突预检；一旦冲突或 HEAD 漂移立即拒绝破坏性写入，返回完整冲突路径清单与「交由主 Bot / 新尝试在工作树内解冲突」入口。
   - **风险 3（已清理工作树的历史任务再点查看差异报错）**：长期归档任务工作树已被合法回收。
     - **配套兜底**：L4 区分 `resourceAvailability`（`live | cleaned | missing`），已清理时展示归档 `diff.json` 快照或温和恢复提示，不反推核验失败。

---

### §3.5 L5 · 事务真值内核与统一调度维护层（持久化与调度中枢）

1. **全局架构位置**：
   - 位于结算层（L3）/ 可选旁路（L4）与无锁读投影层（L6）之间，是**全系统唯一持久化写入中枢与唯一后台事件调度循环**，守护 `matters.sqlite` v10 ACID 状态机、逻辑主聊 `L` 的 `timeline_outbox`、轻量 `worker_mailbox`、`turn_attempts`、调度容错与离线/后台维护自愈。
2. **唯一职责定位与非职责红线**：
   - **唯一职责**：作为全仓唯一任务状态写入点，执行 CAS 事务提交、冻结历史 Run/Result、驱动 `worker_mailbox` 与 `timeline_outbox` 幂等落轴；运行全局唯一的 `UnifiedScheduler`（带按工作区错误隔离、模型熔断器与单并发保护）；运行受 SQLite Authorizer 严格限权的维护例程（含迁移遗留 `worktree_cleanup_state='unknown'` 自动收口）；坚守 `v10/schema.sql` 零字节改动铁律。
   - **非职责红线**：在 `rc.55` 期间**严禁修改 `crates/peer-store/src/matter/v10/schema.sql` 任何 1 字节**；严禁单工作区错误通过 `?` 冒泡退出调度循环或 Drop 全局 `JoinSet`；严禁维护连接写任何业务表、触发器回调或唤醒主 Bot；严禁在读投影事务内偷推业务状态转换。
3. **与上下游的契约衔接**：
   - **上游输入**：L1 的预约写事务、L2 的 `worker_mailbox` 提问/心跳、L3 的不可变结算与 `verification_json`、L4 的 `worktreeFacts`/合回回执、以及 L7 用户显式命令（重试、核对、拍板、关闭、擦除）。
   - **下游输出**：提交事务后递增 `workspace_writer.projection_seq` 并触发失效通知，向 L6 提供一致的 SQLite 只读快照；通过 `timeline_outbox` 单排序追加器向逻辑主聊 `L` 的 JSONL 尾段幂等落盘。
4. **修正的结构性问题与源码锚点**：
   - **消除调度器全局雪崩**：修复 `crates/peer-project-agent/src/vnext/scheduler.rs:190-194` 中 `commit(k, clock.wall_ms())?;` 直接冒泡退出 `UnifiedScheduler::run` 导致局部变量 `flight.jobs`（`JoinSet`）被 Drop、瞬间 abort 全部其他正常 Bot 在途任务并靠 `crates/peer-core-rpc/src/project_host/due.rs:185` 1 秒重启的严重缺陷（关联 `due.rs:74,103,125,139-149`）；
   - **唤醒生产熔断器与单并发保护**：在 `crates/peer-core-rpc/src/project_host/due.rs:11-31` 的 `LiveDispatcher` 完整覆写 `scheduler.rs:81-86` 的 `bindings()` 与 `single_concurrency()`，使 `open_breakers` 与单并发队列抢占在生产真正生效；
   - **消灭每 60s 永动空维护与工作区擦除阻断**：针对 `crates/peer-store/src/matter/v10/runs.sql:26-27` 为迁移旧 Run 写死 `worktree_cleanup_state='unknown'` 导致 `v10/heartbeat.rs:129-131` 永久返回 `needs_matter_maintenance=true`、`host/maintenance.rs:27-44` 每 60s 永动空转及 `v10/maintenance.rs:211` 阻止工作区擦除的隐患，在维护例程中增加安全自愈收口；
   - **严格避开 v10 DDL 签名铁闸**：依据 `crates/peer-store/src/matter/v10/upgrade.rs:22-33,105-124` 的全库 `sqlite_schema` SHA-256 校验机制，锁定 `v10/schema.sql` 零字节变动，改用物理列兼容槽位 + `contract_json` v2 / `verification_json` 扩展承载通用任务域（详见 §4.3）。
5. **精简与重构带来的可观测系统结果**：
   - 现有全部已升级用户的 `~/.peer-agent/project-runtime/matters.sqlite` **零重建、零迁移、零丢失直接打开**；
   - 单个异常工作区（如只读盘、局部锁冲突）仅局部退避告警，零影响同一应用内其他正常 Bot 的并发执行与流式回复；
   - 模型连续故障与单并发引擎真正按 ADR 163 契约触发熔断探针与安全点抢占；
   - 重度迁移老用户热空闲 10 分钟单核 CPU 占比稳定 `< 0.002`（无 60s 永动维护唤醒），已结束的历史工作区恢复可正常擦除。
6. **精简后引出的新边界风险与架构级配套兜底**：
   - **风险 1（误触 `v10/schema.sql` 导致全量老用户库判 `Corrupt`）**：开发或重构过程中哪怕修改一个注释或枚举值，都会破坏 `EXPECTED` DDL SHA-256。
     - **配套兜底**：在 Wave A 验真门禁中锁死 **`v10/schema.sql` 字节 SHA-256 零变动自动化负向测试**；所有物理 DDL 演进统一登记到 `rc.55` 之后的 Wave E3（正式 bump `user_version=11` 在线迁移）。
   - **风险 2（单区错误局部捕获后产生热点忙循环）**：去掉 `commit?` 冒泡后，若坏工作区 `next_due_at` 仍停留在过去，调度器会持续空转重查该工作区。
     - **配套兜底**：单工作区 `commit` 失败后在调度器内存中写入按 `(workspace_id, source)` 维度的指数退避窗口（1s → 2s → 4s … 上限 60s 带抖动），退避期内将该工作区移出最早候选队首并记录脱敏诊断日志。
   - **风险 3（自动收口迁移遗留 `worktree_cleanup_state='unknown'` 误删真实活体或脏目录）**：若把磁盘上仍存在且未核实的真实脏工作树错误改为 `'cleaned'`，会造成孤儿目录泄漏或数据丢失。
     - **配套兜底**：维护自愈必须同时满足四项严格条件：① Run 处于已终结状态（`settled` 或所属 Matter 已 `delivered`/`cancelled`）；② 不存在活跃执行 Claim 或未决 `effect_unknown` 围栏；③ 磁盘校验对应受管工作树路径**已确认不存在**（或 `isolation == 'none'`）；④ 仅通过受 SQLite Authorizer 限权的 `MaintenanceWriter::update_run_resource` 写入 `'none'`（非 worktree）或 `'cleaned'`（路径已不存在），绝不触碰业务表，也不自动收口磁盘仍存在的脏目录。

---

### §3.6 L6 · 单一读投影与展示真相层（无锁读模型）

1. **全局架构位置**：
   - 位于事务真值内核（L5）之上、全端 12 表面表达层（L7）之下，是**全仓唯一的无锁只读投影与展示语义计算中心**，横跨 Desktop、CLI 与 Mobile 全部读取路径。
2. **唯一职责定位与非职责红线**：
   - **唯一职责**：以有界查询从 L5 构建 Bot 投影快照（`read_bot_projection_snapshot`）；通过全仓唯一推导函数 `build_matter_presentation(...) -> MatterPresentationV1` 产出权威 8 态 `phase`、5 档 `tone`、双语 `badgeLabel`/`detailLine`、`attentionFlags`、`durationMs` 与可执行 `actions`；将同一份 `MatterPresentationV1` 同时注入新 `read_projection_v1` 与旧兼容 `project.matter.list/get` 响应；统一待办动作源（`snapshot.actions`）；向历史列表提供独立只读游标分页。
   - **非职责红线**：读链路绝不写库、不推进状态机、不伪造缺失耗时（绝不再硬写 `durationMs: 0`）；绝不允许前端、CLI 或 Mobile 绕过 `MatterPresentationV1` 自行拼装状态中文表或重新推断按钮可见性；绝不把已折叠入主聊（`folded_into_message_id`）的旧 Matter 永久塞入主聊底部 `rail`。
3. **与上下游的契约衔接**：
   - **上游输入**：L5 同一 SQLite 读事务快照（活跃/未闭环全量 + 最近终态窗口 + `projection_seq`），以及非任务三源（静默轮、Bot Bus、Wait）的独立 `sourceWatermarks`。
   - **下游输出**：向 L7 全端 12 表面输出含 `presentation: MatterPresentationV1` 的统一投影 DTO（`read_projection_v1` + 兼容 `project.matter.list/get` + `peer-client-core` / `peer-mobile-ffi`），以及带 `nextCursor` 的历史终态分页接口。
4. **修正的结构性问题与源码锚点**：
   - 统一 `crates/peer-project-agent/src/vnext/projection.rs:70-249` 与旧兼容读接口之间的双轨语义分裂，彻底消除前端/CLI 8 套竞争状态翻译器存在的土壤；
   - 修复 `crates/peer-store/src/matter/v10/projection.rs:361-372` 无 `LIMIT` 扫全库所有历史 `matters / matter_runs / matter_results / run_resources / matter_view_meta / turn_attempts` 导致的重度老用户切 Bot/刷新卡顿与内存暴涨（同步优化 `matterState.ts:51-70` 预拉行为）；
   - 修复 `crates/peer-project-agent/src/vnext/projection.rs:652-674` 只要 `result_id` 非空就塞入 `rail` 导致的底部永久 `> 已汇报的事件 (N)`；
   - 修复 `crates/peer-project-agent/src/vnext/projection.rs:414,687` 历史失败尝试硬写 `durationMs: 0` 且漏过滤非 `archive:` 旧失败卡堆积问题。
5. **精简与重构带来的可观测系统结果**：
   - 任何任务在主聊内联行、右侧工作现场列表、右侧任务书详情顶栏与交付卡、左侧栏子任务树、任务工作台、待办红点、底栏、CLI 面板与移动端上 **100% 展示同一 `badgeLabel`、同一颜色语义、同一耗时数值与同一动作集合**，「修 3 处漏第 4 处」从根源消亡；
   - 含 150+ 历史任务、180MB SQLite 的重度迁移库投影冷/暖响应降至 `< 50ms`；
   - 耗时不存在时诚实隐藏而非显示荒谬的 `0 ms`。
6. **精简后引出的新边界风险与架构级配套兜底**：
   - **风险 1（有界快照截断导致活跃任务或待拍板项「隐身」）**：若对 `matters` 简单加 `ORDER BY changed_at DESC LIMIT 30`，长时间挂在 `waiting` / `effect_unknown` 或待拍板的早期任务可能掉出窗口，导致待办计数漏算。
     - **配套兜底**：实行**双分区有界快照铁律**——分区一「全部活跃/未闭环任务（`status IN ('pending','in_progress','waiting')` 或最新 Run 未终结、或 `finalization_status` 未闭环、或 `timeline_delivery_status` 未 `acked`、或 `needs_user_action_kind IS NOT NULL`、或 `effect_unknown`）」**永不截断、100% 全量返回**；分区二仅对已彻底闭环终态历史施加最近窗口 `LIMIT`（如 30 条），更早历史通过独立游标接口 `list_archived_matters(cursor, limit)` 按需翻页。
   - **风险 2（新旧读 RPC 过渡期口径再次漂移）**：`GroupThread`、`MatterDetailView`、CLI 等在 Wave B 仍可能调用 `project.matter.list/get`。
     - **配套兜底**：所有兼容旧读 RPC 在后端直接复用同一 `build_matter_presentation` 注入 `presentation: MatterPresentationV1`，前端与 CLI 全面读取该字段；`compat.sql:36-75` 的 N+1 关联子查询及 `GroupThread` N+1 轮询在热路径先降压，并于 Wave E3 彻底下线。
   - **风险 3（迟到旧快照响应覆盖新状态导致卡片闪退或倒流）**：并发刷新时旧版本响应晚到。
     - **配套兜底**：严格沿用 ADR 163 §5.2 `generation + snapshotSeq` 单调版本闸门，旧响应静默丢弃、断档触发整页重拉，动作禁止凭列表缺席推断撤销。

---

### §3.7 L7 · 主聊自然时间轴与 12 端表达层（全端薄壳消费）

1. **全局架构位置**：
   - 位于系统最顶层（L6 之上），涵盖 Desktop（7 个主/侧/详情/工作台表面 + 待办 + 群聊 + 归档）、Native CLI Frost 终端与 Mobile FFI 原生端共 **12 个用户可见表面（S1–S12）**。
2. **唯一职责定位与非职责红线**：
   - **唯一职责**：以自然时间顺序渲染逻辑主聊 `L` 的真实对话流（完整 `MarkdownMessage` + 内联任务胶囊 + 统一操作条）；将 `<Receipt>` 严格收敛为「未入轴异常恢复卡」；将 `<FailureCard>` 严格原地锚定于对应用户消息；以唯一底栏 `<ProjectionBar>` 承接全 Bot 未决「需要你」提醒并与红点角标同源；全端 12 表面纯薄壳消费 L6 `MatterPresentationV1` 与唯一 `formatDuration(ms, locale)`。
   - **非职责红线**：**严禁从主聊时间轴中抽取删除已 `acked` 的真实回复气泡并拎到底部重画**；严禁用 `<p>` 裸文本渲染 Markdown 摘要；严禁在聊天最底部渲染永久 `> 已汇报的事件 (N)`；严禁让旧后台任务回执压在正在流式思考的新回复下面或顶飞光标；严禁任何前端组件、CLI 或 Mobile 自行推导任务状态或维护私有中文状态字典；严禁渲染空 `.projection-actions` 容器或空壳头像/圆角框。
3. **与上下游的契约衔接**：
   - **上游输入**：L6 产出的 `read_projection_v1`（含 `MatterPresentationV1`、`TurnAttemptProjection`、`NeedsYouActionProjection`、仅含活跃/未折叠非 Matter 事件的轻量化 `rail`）、`conversation_window` 自然序消息流、以及 L2 `ClassicStreamRegistry` 五引擎统一逐字流。
   - **下游输出**：纯展示像素与用户显式交互命令（发送输入、审批允拒、回复提问、重试收尾、核对 `effect_unknown`、触发 L4 合回/补救、关闭/归档），全部通过带 `expectedVersion` 与 `operationId` 的宿主 RPC 回流 L1 / L4 / L5。
4. **修正的结构性问题与源码锚点**：
   - **彻底废除抽气泡与钉底重画**：删除 `apps/desktop/renderer/src/project-agent/state/projectionAnchoring.ts:151-182,202-223` 对 `acked` Matter 的 `filterRowsForProjection` 替换与 `selectBottomReceipts` 提权；修复 `BotMessageList.tsx:417-418` 在 `visibleRows` 末尾堆叠旧 `<Receipt>` 与永驻 `<ProjectionRail>`；
   - **消灭裸 `<p>` Markdown 与双组件分叉**：废除 `ProjectionSurfaces.tsx:80` 的 `<p>{item.finalization.summary}</p>`，异常 `<Receipt>` 正文统一走 `MarkdownMessage`；统一 `MatterDetailView.tsx:399-405` 与 `TaskWorkspaceView.tsx:433,628-631` 交付区渲染组件，不再因 `projection` 有无切换两套截然不同的 UI；
   - **删除 8 套状态翻译器与 6 套耗时格式化器**：删除 `projectionAnchoring.ts:225-256`（`projectionStatusLabel`），薄化 `matterDisplayState.ts:41-273`、`drawerState.ts:265-403`、`workerStatus.ts:15-61`（解决 `ReplyTaskReferences.tsx:128` 与 `BotSidebarTasks.tsx:50` 漏传 `matterGit`）、`Finalization.tsx:28-50`、`MatterVerification.tsx:30-39`、`verdictStrip.ts:10-16`、`matterFailurePresentation.ts:4-107`、`crates/peer-cli/src/terminal/bot_shell/matter.rs:237-321`；合并 6 套耗时格式化器（`taskExecutionDuration.ts:17-27,72-90`、`Finalization.tsx:24,68`、`quietFeedGrouping.ts:12-17`、`ProjectionSurfaces.tsx:51,63`）为唯一 `formatDuration(ms, locale)`，并为 `BotWorkSessionRow.tsx:100` 补齐统一耗时显示；
   - **消灭空白占位与永驻折叠轨**：修复 `ProjectionSurfaces.tsx:81-82` 空 `.projection-actions`、`ProjectionSurfaces.tsx:87-100` 底部永久 `> 已汇报的事件 (N)`、`BotMessageList.tsx:282-290,339-344,416,471-475` + `CardView.tsx:59,201,203` 返回 `null` 留空壳与 `emptyThreadFailures` 历史堆积；
   - **待办源合一**：将 `BotAttentionBadge.tsx:9-17` / `AttentionSheet.tsx:81-88` 与 `ProjectionBar`（`ProjectionSurfaces.tsx:102-140`）统一收口到同一 `snapshot.actions` 真源。
5. **精简与重构带来的可观测系统结果**：
   - 主聊回归干净、可预期的自然时间顺序：旧 `#59` 永远安静留在其真实汇报位置并以完整 Markdown 表格/标题/内联胶囊呈现，绝不再压在最新用户提问与实时思考气泡下面；
   - 全产品 12 表面在浅色/深色双主题、中英文切换、窄宽窗口下保持 100% 语义同源、耗时同源、零裸 Markdown、零空壳框、零原始英文枚举；
   - 前台流式思考与后台并发汇报互不干扰，用户注意力完全归用户掌控（符合产品体验规范硬约束）。
6. **精简后引出的新边界风险与架构级配套兜底**：
   - **风险 1（取消 `acked` `<Receipt>` 后，未入轴异常任务失去恢复入口）**：当后台收尾失败（`finalization_status IN ('failed','unknown')`）、入轴死信（`timeline_delivery_status IN ('dead_letter','unknown')`）或进程未知（`execution_outcome == 'unknown'`）时，主聊时间轴里根本不存在对应的 `ContinuousReply` 气泡。
     - **配套兜底**：`<Receipt>` 精确收敛为**「未入轴异常恢复卡」**，仅在上述未入轴异常态渲染，正文强制走 `MarkdownMessage`，携带「重试收尾 / 核对效果 / 查看详情」操作按钮（空按钮集不渲染 `.projection-actions`）；一旦恢复成功并入轴（`timeline.status == acked`），该异常卡立即退场让位给自然时间轴气泡。
   - **风险 2（后台旧任务完成恰好撞上前台正在流式打字）**：用户发了新消息 A、主 Bot 正在流式生成 A 的回复时，后台 `#59` 突然完成写入 `timeline_outbox`（场景 #10）。
     - **配套兜底**：严格执行**「前台流式不抢占 + 自然序追加」**——流式草稿通过 `attemptId` 锚定在当前回复槽，后台完成汇报按其真实 `seq` 排队或落位在自然时间序中，**绝不插入流式气泡内部、绝不钉在流式气泡下方替代旧行、绝不劫持用户阅读滚动位置**；需拍板/失败仅无侵入点亮底栏单行 `<ProjectionBar>`。
   - **风险 3（已解决/已关闭卡片留空壳行或孤立头像）**：`CardView`/`SystemCard` 返回 `null` 但外层容器已绘制头像或边框。
     - **配套兜底**：在 `BotMessageList` 渲染前做显式可渲染性预过滤，无可见正文与无可见动作的条目不生成任何 DOM 包裹壳。
   - **风险 4（历史迁移老任务缺少 `spec.md` 致详情页空白）**：v9/rc.54 迁移老任务无 `matter_artifacts`。
     - **配套兜底**：`MatterDossier` 对 `legacyCompat && !hasSpec` 默认直落 `timeline` 归档标签，自动隐藏空的「任务书 / 差异」Tab，并提供清晰一键「核对并关闭 / 在主聊引用继续」入口。

---

## §4 · 通用任务领域模型、SOTA 行业对标与 `v10/schema.sql` 零 DDL 演进契约

### 4.1 SOTA 行业对标矩阵

| 维度 | **Orca**（多 Agent 编排 IDE） | **Claude Code Subagents / Background Tasks** | **OpenAI Codex（`codex-rs` App Server）** | **OpenHands / LangGraph** | **对 Peer（ADR 164）的第一性原理启示** |
|---|---|---|---|---|---|
| **通用任务完成判定** | Worker 通过确定性信号 `worker_done --outcome succeeded\|failed` + 3 句结构化摘要 + `--report-path` 回报协调者；`succeeded` 仅代表「工作完成并产出结论」，不强绑 Git Commit。 | Subagent 在独立上下文返回结构化文本/产物；Background Task 追踪进程退出码与输出日志，完成不绑定 Git Commit，由主 Agent 结合输出裁决。 | `thread`（持久地址）与 `turn`（有限执行轮）解耦，`turn` 以 `item/started`/`item/completed` 上报命令与变更；非 Git 目录凭显式 `cwd` 运行，结算看 `turn` 终态。 | OpenHands 用显式 `FinishAction` 区分「任务真正结束」与普通对话 `MessageEvent`；LangGraph 以状态图终点节点收敛。 | **Peer L3 宿主门禁必须是领域无关的最小确定性底线**，绝不越权判定「没写代码 = 失败」，明确区分「协议终结信号」与「主 Bot + 主人业务验收」。 |
| **可信证据与防假完成** | 区分声明与事实：协调者审阅报告文件、命令退出码、`git status` 与测试结果，不凭口头「已修复」放行。 | 行业明确警惕 *self-attested completion*（口头自证完成），要求工具调用轨迹、命令退出码、文件清单或日志随报告呈给评审者。 | `app-server` 将每次命令执行（argv、cwd、exitCode、输出）与文件变更作为一等 `item` 持久化并推送宿主。 | Action-Observation 日志严格由运行时宿主产生，Agent 无法伪造 `Observation`。 | **防假完成不靠强迫 Worker 写 JSON manifest，而靠宿主自动冻结 `ExecutionEvidenceFact` + `attentionFlags`**（特别是 `zero_tool_execution` 与 `partial_execution_with_denials`）。 |
| **不可逆副作用与崩溃围栏** | 未确认结果（中断/断联）禁止自动重放；子任务审批与主机控制清晰分离。 | 破坏性命令经 `PreToolUse`/权限回调实时审批；后台异常退出暴露非零退出码而非静默重跑。 | 区分 `sandbox`（`read-only`/`workspace-write`/`danger-full-access`）与 `approval_policy`（`on-request`/`never`）；中断态不隐式重放已发命令。 | LangGraph 明确警示 `interrupt()` 恢复会重放节点前缀代码，要求把不可逆副作用严格隔离在审批点之后或加幂等键。 | 坚守 Peer 已有 `effect_unknown` + `retryable=0` 围栏，并补齐**崩溃前最后命令流快照 + 部分执行/拒绝事实清单 + Claude 实时 Bash 审批**。 |
| **Git Worktree 角色** | Worktree 是可选的并行代码隔离工作区（`worktree: current \| new`），只读/调研/审计直接走当前目录，合回由独立 Merge 门禁把关。 | 仅在并发改代码防冲突时启用隔离 Worktree，合回前再做 diff/test 门禁。 | Worktree 是客户端可选沙箱封装，核心 `codex-rs` 协议只认 `cwd` 与 `sandbox`。 | 工作区与 Git 提交解耦，交付可为 PR、补丁或任意本地产物。 | **Git Worktree 彻底降格为可选隔离手段 + L4 Merge 前置守卫**：0 commit 正常直通不弹合并卡；脏工作树如实呈报并拦 Merge；非 Git 目录 100% 原地平权运行。 |

### 4.2 四正交层通用任务领域模型与五引擎平权契约

彻底废除旧版互相纠缠的 6 个冗余维度（`executionMode`、`workspaceMode`、`isolation`、`deliveryContract`、`read_only`、`kind`），收口为 **4 个严格正交层**：

1. **`accessMode`（执行权限上限）**：`read_only`（只读探索/调研/代码复核） | `workspace_write`（允许在 Bot `LocalAccessLevel` 与实时审批边界内执行本地写文件、命令、清理与运维副作用）。
2. **`workspaceBinding`（工作区绑定方式）**：`in_place`（直接作用于绑定目录、非 Git 目录、多仓父目录或 Global Bot 沙箱目录，可写态强制叠加跨 Matter 规范路径写租约） | `git_worktree`（**仅当目标是 Git 仓库且显式请求并行分支代码隔离时可选启用**）。
3. **`Settlement & Evidence`（领域无关通用结算与客观证据）**：所有任务统一走 L3 最小确定性底线（确定终态 + 非空非多行错误壳报告 + 宿主冻结不可伪造 `ExecutionEvidenceFact` + `attentionFlags`），质量验收归主 Bot 与主人。
4. **`Optional Git Merge`（可选代码合回守卫）**：仅 `workspaceBinding == git_worktree` 激活 L4；Settle 只采集 `worktreeFacts`，Merge 前置校验 `aheadCommits > 0 && dirtyCount == 0 && unfinishedGitOp == None` 与 `expectedTargetTip` 乐观锁。

| `accessMode` | `workspaceBinding` | 典型通用任务场景 | Git 发现 | 跨 Matter 路径租约 | L3 Settle 门禁 | L4 Merge 守卫 |
|---|---|---|---|---|---|---|
| `read_only` | `in_place` | 调研、日志排查、代码复核（含主仓脏树与外部 4 引擎） | **零调用** | 共享读锁（多读并发） | 终态 + 报告 + 多行错误壳 + 证据 | 不激活 |
| `workspace_write` | `in_place` | 磁盘清理（`~/Downloads`）、运维脚本、文档批处理、多仓清理、Global Bot 写任务 | **零调用** | **规范路径独占写租约**（祖先/子孙互斥） | 终态 + 报告 + 多行错误壳 + 证据 + `zero_tool`/`partial_denial` 标记 | 不激活 |
| `workspace_write` | `git_worktree` | Git 仓并行改代码、Bug 修复、特性开发 | 受限浅探测（`depth <= 2`） | 托管 Worktree 独占隔离 | 同上 + 客观采集 `worktreeFacts`（**0 commit 不阻断 Settle**） | 仅 `aheadCommits > 0 && dirtyCount == 0` 启用 `HandoffCard` |
| `read_only` | `git_worktree` | **禁止隐式强制升级**（修复 `isolation.rs:25` 把外部引擎只读调研强拉进 Worktree 的错误行为） | — | — | — | — |

**五引擎平权落地契约（Wave A + Wave C + Wave E1 纳入 `rc.55`）**：

| 能力维度 | Peer Core | Codex（`app-server`） | Claude Code | OpenCode | ACP |
|---|---|---|---|---|---|
| **非 Git / Global Bot / 多仓 `in_place`** | 原生支持 | 拆除 4 层 Worktree 锁，走 `WorkerCheckout::InPlace` | 同左 | 同左 | 同左 |
| **只读任务** | 直接 `in_place` | 直接 `in_place`，严禁强建 Worktree | 同左 | 同左 | 同左 |
| **实时权限审批（`AskBeforeLocal`/`SessionLocal`）** | 原生 `foreground_approvals` | 保持 `on-request` 审批回调 | **废除 `disallowed_tools` 禁用 Bash/PowerShell**，改走实时审批钩子 | 走 `acp_approval` | 走 `acp_approval` |
| **宿主客观工具证据（含 `FullLocal`）** | `ToolProvenance` JSONL + 补零工具警示 | `harness/worker.rs` 采集 `item/completed` 命令/路径/退出码/截断输出入宿主事实流 | 采集 `tool_use`/hook 参数、命令、退出码与输出摘要入宿主事实流 | 采集 `tool_call_update` 命令/路径/退出码入宿主事实流 | 同左 |
| **超限输出保护** | 头尾截断 + 溢出附件 | 废除 `content.clear()`，头尾截断 + 完整溢出附件引用 + `report_truncated` | 同左 | 同左 | 同左 |
| **逐字流式 + Thinking + 切页 `reattach`** | `ClassicStreamRegistry` | **Wave E1（`rc.55` 纳车）**全量接入 `ClassicStreamRegistry`，废除 500ms 1KB 截断与丢 Thinking | 同左 | 同左 | 同左 |

### 4.3 `crates/peer-store/src/matter/v10/schema.sql` 零字节改动铁律与 JSON 兼容契约

**绝对存储铁闸（法医核实）**：`crates/peer-store/src/matter/v10/upgrade.rs:22-33,105-124` 的 `validate_live()` 在每次 live 打开 `matters.sqlite` 时，会对全库 `sqlite_schema` 排序计算 SHA-256，并与编译期从 `v10/schema.sql` 动态建库算出的 `EXPECTED` 签名及 `schema_migrations(version=10, checksum)` 严格比对。**任何未经版本升级的 1 字节 DDL 改动都会瞬间将现有用户 `~/.peer-agent/project-runtime/matters.sqlite` 判为 `Error::Corrupt`！**

核验现有 `v10/schema.sql` 约束确认其天然支持**零 DDL 改动**承接全部四正交模型：
- `matter_runs.execution_mode`（`schema.sql:51`）：`CHECK(execution_mode IN ('read_only','write'))` —— 已完全通用；
- `matter_runs.isolation`（`schema.sql:52`）：`CHECK(isolation IN ('none','worktree'))` —— 已完全通用；
- `matter_runs.state`（`schema.sql:55`）：`('reserved','running','waiting','stopping','settled','effect_unknown')` —— 已完全通用；
- `matters.brief_json`（`schema.sql:34`）、`matter_runs.contract_json`（`schema.sql:54`）、`run_resources.resource_json`（`schema.sql:65`）、`matter_results.verification_json`（`schema.sql:74`）—— 仅约束 `json_valid(...)`，无字段白名单限制；
- `frozen_result`（`schema.sql:88`）与 `frozen_run`（`schema.sql:90`）锁定历史冻结列不变；`validate_review_pair`（`schema.sql:241-251`）仅约束代码双审配对，不影响非代码任务。

**`rc.55` 物理列兼容映射铁律（`v10/schema.sql` 0 字节改动、`user_version = 10` 不变）**：

| 新正交契约意图 | `matter_runs.execution_mode` | `matter_runs.isolation` | `matters/matter_runs.delivery_contract`（v10 兼容槽位） | 说明 |
|---|---|---|---|---|
| 只读探索 / 调研 / 复核 | `'read_only'` | `'none'` | `'research_report'` | 零 Git 发现，零 Worktree，主仓脏树不阻断 |
| 通用可写任务（磁盘清理、运维、脚本、文档、Global Bot、不强制补丁的排查） | `'write'` | `'none'` | `'conditional_fix'` | 天然允许 0 commit 直通 Settle；配 L1 跨 Matter 路径写租约 |
| Git 仓按条件排查修复（托管 Worktree） | `'write'` | `'worktree'` | `'conditional_fix'` | 0 commit 正常 Settle 不弹合并卡；有 commit 走 L4 Merge 守卫 |
| Git 仓显式代码补丁交付（托管 Worktree） | `'write'` | `'worktree'` | `'code_patch'` | **0 commit 同样不再阻断 Settle**，仅作为 `worktreeFacts.aheadCommits == 0` 中性事实 |

**无限制 JSON 列向后兼容扩展契约**：

```ts
// 写入 matter_runs.contract_json（老记录为 '{}' 时自动按 legacyCompat=true 无损降级读取）
type ExecutionContractV2Json = {
  schemaVersion: 2;
  taskKind: "general" | "research" | "code" | "ops";
  accessMode: "read_only" | "workspace_write";
  workspaceBinding: "in_place" | "git_worktree";
  // 保留既有冻结字段（targetRepo / baseRef / requireIndependentVerifier 等）
  legacyCompat?: boolean;
};

// 写入 matter_results.verification_json（在 ADR 161 VerificationV2 四维正交字段旁无损扩展）
type VerificationEvidenceExtensionV1 = {
  evidenceFacts: {
    toolCallCount: number;
    failedToolCount: number;
    deniedToolCount: number;
    touchedPathCount: number;
    commandSamples: Array<{
      tool: string;
      summary: string;       // 脱敏有界命令/路径摘要
      exitCode: number | null;
      outcome: "ok" | "failed" | "denied" | "unknown";
    }>;
    overflowArtifactRef?: {
      path: string;
      sha256: string;
      totalBytes: number;
    };
  };
  worktreeFacts?: {
    baseCommit: string;
    headCommit: string;
    aheadCommits: number;
    dirtyCount: number;
    untrackedCount: number;
    unfinishedGitOp: string | null;
    changedFiles: string[];
    diffStat: { files: number; insertions: number; deletions: number };
  };
  attentionFlags: Array<
    | "zero_tool_execution"
    | "partial_execution_with_denials"
    | "uncommitted_worktree_changes"
    | "report_truncated"
  >;
};
```

> 未来如需放宽 `delivery_contract` 物理列枚举或彻底重构视图，统一在 `rc.55` 之后的 **Wave E3** 通过正式在线迁移（`user_version = 11`）完成，严禁破坏 v10 签名铁闸。

### 4.4 6 类存量 v9 / rc.54 残缺老数据零重迁兼容矩阵

| # | 存量残缺形态 | 迁移后真实落库事实（源码依据） | 现有缺陷 | ADR 164 零重迁兼容兜底 |
|---|---|---|---|---|
| **1** | **无 `ExecutionContract` 的老任务** | `v10/runs.sql:16-17` 写 `contract_json='{}'`，未结束标 `effect_unknown`；`import.sql:10-18` 将无契约写任务统标 `delivery_contract='code_patch'`。 | `successor.rs:591-619` 续跑硬塞 `"worktree"` 致非 Git 老任务彻底续不动；详情页误当代码补丁。 | 读到 `contract_json == '{}'` 时标记 `legacyCompat = true`；续跑按当前目录是否 Git 与用户授权重新合法推导，不再硬绑 `worktree`。 |
| **2** | **无 `spec.md` / `report.md` 的老任务** | `matter_artifacts` 无记录；`MatterDossier.tsx:151` `hasSpec=false`。 | 详情页与工作台出现空白区域或「制品不可用」报错。 | `legacyCompat && !hasSpec` 默认直落 `timeline`（原任务对话/归档），隐藏空的「任务书 / 差异」Tab。 |
| **3** | **旧 `verification_failed`（含历史 `no_code_changes`）** | `compat.sql:52-55` 从 `matter_results`/`legacy_map` 映射 `verification_failed`；`vnext/projection.rs` 标 `verification_failed_delivered` 或 `verification_blocked`。 | 7 处 UI 同屏出现相互矛盾的红字失败与「未产生代码提交」。 | `MatterPresentationV1` 统一按历史事实温和呈现（如「已完成 · 未产生代码提交」或「历史核验未通过」），直接提供一键「关闭 / 归档」与「重新执行」。 |
| **4** | **旧 `handoff-*` 与历史只读线程 `M`** | `offline.rs:127-138` 收入 `conversation_segments` 与 `legacy_archive`；`schema.sql:406-421` `historical_session_claims` 触发器锁定只读。 | 用户不理解旧只读归档线程为何不能直接发消息。 | 归档页清晰标注「迁移自旧版 · 只读归档」并给出「在主聊引用继续」快捷按钮。 |
| **5** | **迁移后停在 `waiting` / `pending` / `effect_unknown` 的老任务** | `runs.sql:17-18,47-51` 将未决 outbox 转为 `control_operations(state='unknown')` 与 `run.state='effect_unknown'`。 | 长期霸占「需要你」或右侧进行中列表，缺少低摩擦结案出口。 | 详情页与工作现场提供明确低摩擦「核对并关闭 / 标记已处理」动作，一键安全结算遗留 `effect_unknown`。 |
| **6** | **迁移写死的 `run_resources.worktree_cleanup_state='unknown'`** | `runs.sql:26-27` 为全部迁移旧 Run 写死 `'unknown'`。 | 触发 `heartbeat.rs:129-131` 每 60s 永久维护唤醒并导致 `v10/maintenance.rs:211` 阻断工作区擦除。 | 维护例程经限权 `MaintenanceWriter::update_run_resource` 自动将「已终结且无活跃 Claim 且磁盘上已无对应 worktree 目录」的旧 Run 收口为 `'none'` / `'cleaned'`，零改 DDL 消灭永动空转。 |

---

## §5 · 全生命周期状态机与全产品 12 表面单一投影真相源（`MatterPresentationV1`）

### 5.1 新架构全生命周期状态机

```mermaid
stateDiagram-v2
    [*] --> Created: matter_dispatch 接收任务请求
    Created --> Preparing: L1 四正交契约解析与路径租约准入
    Preparing --> BlockedPreflight: 权限不足或跨 Matter 写租约冲突拒绝
    Preparing --> Reserved: L5 事务写入冻结 Run 与 contract_json v2
    Reserved --> Running: L2 五引擎平权启动 (InPlace 或 ManagedWorktree)
    Running --> WaitingApproval: 实时工具审批挂起 (含 Claude Bash)
    Running --> WaitingQuestion: worker_mailbox 阻塞问询上送主 Bot 或主人
    WaitingApproval --> Running: 用户允许或拒绝后继续执行
    WaitingQuestion --> Running: worker_mailbox 唯一应答后恢复
    Running --> Stopping: 用户主动点停止
    Stopping --> Cancelled: 进程树确认退出 (execution_outcome=cancelled)
    Running --> EffectUnknown: 进程崩溃或失联或租约失活未确认
    Stopping --> EffectUnknown: 停机未确认 (retryable=0 禁止自动重放)
    EffectUnknown --> Reconciled: 人工查看崩溃前工具证据流并对账
    Running --> Settled: 退出并落盘 report.md 与工具观察流 (含溢出保护)
    Settled --> GateRejected: L3 底线拦截 (空报告或多行错误壳或非法终态)
    Settled --> EvidenceFrozen: L3 冻结 ExecutionEvidenceFact 与 attentionFlags 及可选 worktreeFacts
    GateRejected --> Finalizing: 主 Bot 后台异常收尾
    EvidenceFrozen --> Finalizing: 主 Bot 后台基于客观事实收尾 (0 commit 正常直通)
    Finalizing --> FinalizationFailed: 主 Bot 收尾失败或超时 (展示未入轴异常 Receipt)
    FinalizationFailed --> Finalizing: 用户或半开探针重试收尾
    Finalizing --> AckedInMainChat: timeline_outbox 确认入轴 (自然序 ContinuousReply)
    AckedInMainChat --> MergeHandoff: 可选 L4 旁路 (仅 git_worktree 且有新提交且工作树干净)
    AckedInMainChat --> Closed: 关闭或归档或派发新 successor run
    MergeHandoff --> Closed: 乐观锁合回完成或弃置工作树
    Reconciled --> Closed: 对账收口或派发复核
```

### 5.2 `MatterPresentationV1` 单一权威协议契约

**全仓铁律**：在 `crates/peer-project-agent/src/vnext/projection.rs` 建立**唯一展示推导入口** `build_matter_presentation(...) -> MatterPresentationV1`，同步注入 `read_projection_v1` 与 `project.matter.list` / `project.matter.get`（并映射至 `peer-client-core` / `peer-mobile-ffi`）。任何前端、CLI 或 Mobile 组件严禁再自行组合 `status + lifecycleState + hostStatus + verificationStatus + candidateReview` 猜状态或维护私有文案映射表。

```ts
type LocalizedText = { zh: string; en: string };

type MatterPresentationPhase =
  | "queued"
  | "running"
  | "needs_user"
  | "settling"
  | "done"
  | "failed"
  | "cancelled"
  | "effect_unknown";

type MatterPresentationTone = "neutral" | "active" | "good" | "warn" | "danger";

type AttentionFlag =
  | "zero_tool_execution"
  | "partial_execution_with_denials"
  | "uncommitted_worktree_changes"
  | "report_truncated";

type AvailableAction = {
  actionId: string;
  kind:
    | "merge_worktree"
    | "inspect_dirty_worktree"
    | "ask_worker_commit"
    | "discard_worktree"
    | "retry_finalization"
    | "reconcile_unknown"
    | "answer_gate"
    | "rerun_matter"
    | "close_matter"
    | "open_detail"
    | "open_permissions";
  label: LocalizedText;
  enabled: boolean;
  blockedReason?: LocalizedText;
  priority: number;
};

type MatterPresentationV1 = {
  phase: MatterPresentationPhase;        // 仅 8 个规范视觉态
  tone: MatterPresentationTone;          // 仅 5 档唯一语义色
  badgeLabel: LocalizedText;             // 全端 12 表面唯一短胶囊文案
  detailLine?: LocalizedText;            // 可选单行客观事实说明
  attentionFlags: AttentionFlag[];       // 宿主不可伪造防假完成/脏树/溢出提示
  durationMs?: number;                   // 真实正整数毫秒，缺省为 undefined（禁填 0）
  actions: AvailableAction[];            // 唯一决定各表面按钮可见性与禁用原因
};
```

**5 种典型关键态的 `MatterPresentationV1` 标准输出对照表（作为 E02-v2 门禁断言基准）**：

| 典型场景态 | `phase` | `tone` | `badgeLabel.zh` | `detailLine.zh` 示例 | `attentionFlags` | 典型 `actions` |
|---|---|---|---|---|---|---|
| **0 commit 正常汇报（如 `#58`）** | `done` | `good`（通用）/ `neutral`（仅代码排查无提交） | `已完成` / `已汇报 · 无新增提交` | `工作树无新增提交`（仅 `git_worktree`） | `[]` | `open_detail`, `rerun_matter`, `close_matter`（**无 `merge_worktree`**） |
| **托管 Worktree 脏改动忘 commit** | `needs_user` | `warn` | `有未提交改动` | `工作树有 2 处未提交改动，暂不能合回` | `["uncommitted_worktree_changes"]` | `inspect_dirty_worktree`, `ask_worker_commit`, `discard_worktree`, `merge_worktree(enabled=false)` |
| **部分命令执行成功、部分审批被拒** | `done` | `warn` | `部分已执行` | `已执行 3 项，1 项审批被拒` | `["partial_execution_with_denials"]` | `open_detail`, `close_matter`（**无自动全量重跑**） |
| **崩溃 / 停机未确认（`effect_unknown`）** | `effect_unknown` | `warn` | `待对账` | `执行中途失联，已保留崩溃前 4 条命令记录` | `[]` | `reconcile_unknown`, `open_detail`, `close_matter` |
| **L3 拦截错误壳或执行失败** | `failed` | `danger` | `执行失败` | `模型服务返回 HTTP 429，未产生有效交付` | `[]` | `rerun_matter`, `open_detail`, `close_matter` |

### 5.3 全产品 12 表面（S1–S12）统一消费映射与精确删减清单

| 表面 # | 表面名称与核心组件 | 旧数据源与旧分裂缺陷 | ADR 164 单一真相源消费契约 |
|---|---|---|---|
| **S1** | **主聊时间轴回复气泡**（`ContinuousReply.tsx`） | 被 `projectionAnchoring.ts:151-182` `filterRowsForProjection` 抽走删除。 | **永久留在真实自然时间序位置**，完整 `MarkdownMessage` 渲染，零抽走、零钉底替换。 |
| **S2** | **主聊内联任务行**（`ReplyTaskReferences.tsx:128`） | 读旧 `list_sessions` + `workerStatus.ts:15-61` 且漏传 `matterGit`。 | 直接渲染 `presentation.badgeLabel`、`presentation.tone` 与唯一 `formatDuration(presentation.durationMs)`。 |
| **S3** | **主聊投影组件**（`ProjectionSurfaces.tsx:23-140`） | 钉底 `<Receipt>` 裸 `<p>` 吐 Markdown、空 `.projection-actions`、`ProjectionRail` 永驻 `> 已汇报的事件 (N)`。 | `<Receipt>` 仅作未入轴异常恢复卡且正文走 `MarkdownMessage`；删底部已折叠旧 Matter 轨；`<FailureCard>` 原地锚定；`<ProjectionBar>` 为唯一底栏。 |
| **S4** | **右侧「工作现场」列表行**（`BotWorkSessionRow.tsx:57-105` / `BotWorkPanel.tsx`） | 同时混用 `matterDisplayState.ts` 与 `drawerState.ts`；第 100 行 Matter 行无耗时显示。 | 统一消费 `presentation`，并按唯一 `formatDuration(presentation.durationMs)` 补齐耗时显示。 |
| **S5** | **右侧「任务书详情页」**（`MatterDetailView.tsx:248,399-405,605,624`） | 同页 3 套打架：顶栏走 `projectionStatusLabel` 吐「核对未通过，已汇报」，交付区随 `projection` 有无在裸 `<Receipt>` 与 `<Finalization>` 间分叉。 | 顶栏、状态条与交付区全部消费同一 `presentation`；交付区统一为单组件且完整 Markdown 渲染；非 `git_worktree` 隐藏 Diff Tab；无 `spec.md` 老任务直落 `timeline`。 |
| **S6** | **左侧 Bot 列表子任务树**（`BotSidebarTasks.tsx:50` / `PinnedSidebarSubtasks.tsx:8-55`） | 走旧 `list_sessions` + `workerStatus.ts` 且漏传 `matterGit`。 | 直接消费 `presentation.phase` / `presentation.tone` / `presentation.badgeLabel`。 |
| **S7** | **任务工作台舞台 / 底栏 / 核验条**（`TaskWorkspaceView.tsx:433,628-631` / `ComposerTouchBar.tsx` / `Finalization.tsx` / `MatterVerification.tsx` / `verdictStrip.ts` / `TaskVerification.tsx`） | 5 套独立状态翻译器并存 + 2 套耗时格式同屏混用；与详情页组件不一致。 | 全部薄化为 `presentation` + `verification_json.evidenceFacts` + `worktreeFacts` 纯渲染壳；外部 4 引擎同步接入 `ClassicStreamRegistry`（Wave E1）。 |
| **S8** | **待办通知与红点角标**（`BotAttentionBadge.tsx:9-17` / `AttentionSheet.tsx:81-88`） | 独立轮询 `projectAgentListAttention`，与底栏 `ProjectionBar` 计数及动作脱节。 | 与底栏 `ProjectionBar` 合源至 `read_projection_v1` `snapshot.actions`（同一计数与同一动作列表）。 |
| **S9** | **群聊任务引用行**（`GroupThread.tsx:51-88`） | 每行独立 N+1 调 `project.matter.get` 且无任何状态标识。 | 渲染 `presentation.badgeLabel` 与 `tone` 状态胶囊；Wave E3 升级为批量投影读取消除 N+1。 |
| **S10** | **历史归档 / 历史会话弹层**（`MatterSplit.tsx:147-154` / `HistorySheet.tsx:43-160`） | 只读归档缺少统一状态摘要与老任务低摩擦处置入口。 | 消费 `presentation`，标注「迁移自旧版 · 只读归档」并提供「在主聊引用继续 / 一键核对关闭」动作。 |
| **S11** | **CLI Frost 终端工作面板**（`crates/peer-cli/src/terminal/bot_shell/matter.rs:237-321`） | 裸露后端英文枚举 `verification_failed` 且将其归入 `Closed`，无 Git 硬画 `lineage —`。 | 直接消费 `presentation.badgeLabel` / `phase` / `durationMs`，非 Git 隐藏分支列。 |
| **S12** | **Mobile FFI 投影层**（`crates/peer-mobile-ffi/src/view.rs:188-204`） | `peer-client-core` 另拼简化 `{ id, title, detail }`。 | 经 `peer-client-core` 直接透传协议层 `MatterPresentationV1` 字段，保证三端零偏差。 |

**精确删减与合一清单（Wave B 必须逐项验收清除）**：
1. **彻底删除 / 薄化 8 套竞争状态翻译器**：
   - 删除 `apps/desktop/renderer/src/project-agent/state/projectionAnchoring.ts:225-256`（`projectionStatusLabel`）；
   - 删除/薄化 `matterDisplayState.ts:41-273` 状态推断分支、`drawerState.ts:265-403`（`formatDrawerSessionStatus` Matter 分支）、`workerStatus.ts:15-61`（私有 7 档 tone 推断）、`Finalization.tsx:28-50`、`MatterVerification.tsx:30-39`、`verdictStrip.ts:10-16`、`matterFailurePresentation.ts:4-107` 及 `crates/peer-cli/src/terminal/bot_shell/matter.rs:237-309` 的私有状态映射，统一退化为纯读取 `presentation`；
2. **6 套耗时格式化器合一为全端唯一 `formatDuration(ms, locale)`**：
   - 替换 `taskExecutionDuration.ts:17-27`（`5s`/`1m05s`）、`taskExecutionDuration.ts:78-82`（`<1m`/`2m`）、`taskExecutionDuration.ts:72-76,90`（`01:05`/`1分5秒`）、`Finalization.tsx:24,68`（`125s`）、`quietFeedGrouping.ts:12-17`（`1m 5s`）、`ProjectionSurfaces.tsx:51,63`（`350 ms`）全部 6 处分叉；`durationMs === undefined || durationMs <= 0` 一律不渲染耗时胶囊；
3. **待办角标与底栏合源**：`BotAttentionBadge` / `AttentionSheet` 与 `ProjectionBar` 共用 `snapshot.actions`。

### 5.4 主聊时间轴自然序交互规范

1. **已入轴汇报（`timeline.status == acked`）永不挪动、永不双画**：彻底删除 `projectionAnchoring.ts:151-157,171,182,202-223` 的 `replaced` 过滤与 `selectBottomReceipts` 钉底逻辑。每条汇报永远在其真实 `timeline_outbox.seq` 所在自然位置，由唯一标准 `ContinuousReply`（完整 `MarkdownMessage` + 内联 `ReplyTaskReferences` 胶囊 + 统一操作条）呈现。
2. **`<Receipt>` 仅作未入轴异常恢复卡**：仅在 `finalization.status IN ('failed','unknown')` 或 `timeline.status IN ('dead_letter','unknown')` 或 `execution_outcome == 'unknown'`（主聊时间轴尚未出现回复气泡）时渲染，正文强制走 `MarkdownMessage`（彻底消灭 `<p>` 裸源码），空 `actions` 不渲染 `.projection-actions`，一旦入轴成功立即退场。
3. **前台流式与后台并发互不抢占**：用户发新消息 A 且主 Bot 正在流式思考时，旧后台任务 `#59` 完成按真实 `seq` 自然追加，**绝不插入正在打字的流式气泡内部、绝不钉在流式气泡下方压住新回复、绝不抢夺用户阅读滚动位置**；需拍板或失败仅点亮底部单行 `<ProjectionBar>`。
4. **砍掉底部永驻 `> 已汇报的事件 (N)`**：凡已 `folded_into_message_id`（已并入主聊）的 Matter 禁止再由 `vnext/projection.rs:652-674` 送入底部 `ProjectionRail`（历史总账唯一归属右侧工作现场）；主聊底部仅允许临时展示尚在进行中、未折叠的非 Matter 外部静默事件，折叠或完结立即退出。
5. **`<FailureCard>` 严格原地锚定**：永远锚定在对应 `input_ref` 用户消息正下方，仅展示当前最新未接替、且确属可重试或 `effect_unknown` 的活跃失败；禁止历史失败或 `0 ms` 失败卡经 `emptyThreadFailures` 堆积在聊天底端。
6. **零空壳容器**：在列表层预过滤所有无正文、无有效动作、或已退场的 `<SystemCard>` / `<CardView>`，消除空白圆角框与孤立头像。

---

## §6 · 20 类突发异常与长尾场景全景压测矩阵

下表完整覆盖审计发现的 **#1–#20 全量 20 类真实突发异常与长尾场景**（含原始 16 类必查场景与源码审计额外揪出的 4 类高危暗雷 #17–#20），每项均绑定现状源码锚点、暴露风险、ADR 164 闭环目标行为及责任分层。

| 编号 | 突发 / 长尾场景 | 现状源码锚点与真实行为 | 暴露的结构性风险 | ADR 164 目标闭环行为（责任层） |
|---|---|---|---|---|
| **#1** | 非 Git 目录（如 `~/Downloads`）派发「清理磁盘」子任务 | `primitives.rs:1454` 默认 `"worktree"`；`>4096` 项触发 `worktree.rs:335-338` `git_discovery_limit`；否则 `worktree.rs:485-496` 叫改 `shared_workspace`，映射 `none`（`primitives.rs:1986`）后 Peer Core 被 `contract.rs:90-93` 拒 `delivery_requires_authorized_worktree`，外部 4 引擎被 `isolation.rs:23-28` / `harness/checkout.rs:29-52` 拒 `runtime_worker_worktree_required`。 | **Catch-22 完全死锁**：通用非 Git 目录写/运维任务彻底无法运行。 | **L1 + L2 + L3**：非 `git_worktree` 零调用 `worktree::discover`；非 Git 默认 `in_place + workspace_write` + 跨 Matter 规范路径写租约，五引擎平权执行并正常 Settle。 |
| **#2** | 磁盘清理中途某条删除命令被用户拒绝审批或报错退出，但前面已删部分文件 | Peer Core 无结构化部分副作用+拒绝计数摘要；Claude `AskBeforeLocal`/`SessionLocal` 禁 Bash（`harness/permissions.rs:112-131`）；Codex/ACP `FullLocal` 零 `ToolProvenance`（`harness/worker.rs:252,486`）。 | **状态失真**：不可逆操作已部分落地却缺客观账单，易诱导误判或重复删除。 | **L2 + L3 + L6**：五引擎统一采集客观命令/拒绝事实；宿主冻结 `ExecutionEvidenceFact` + `partial_execution_with_denials`，强制如实呈报已执行与被拒清单，禁止自动全量重跑。 |
| **#3** | 磁盘清理 / 运维命令执行中途进程崩溃或被强杀（不可逆副作用 `effect_unknown`） | 进程树清理（`harness/process_tree.rs:148`）与 `effect_unknown`（`external_worker.rs:562-578`、`schema.sql:55,129` `retryable=0`）阻止自动重放，但 UI 仅示笼统「待对账」，缺崩溃前已落盘工具清单。 | 防重放围栏存在，但**人工对账缺事实依据**，不知删到哪一步。 | **L2 + L3 + L6 + L7**：坚守 `effect_unknown` + `retryable=0` 零自动重放；对账视图直显崩溃前已持久化工具事实流（最后命令、成功步数、未确认步），给「标记完成 / 派发复核」二选一。 |
| **#4** | 碰巧在 Git 仓库里派发只读调研 / 复核 / 清理脚本（主仓有未提交脏文件 + 本地分支） | 外部 4 引擎只读调研仍被 `isolation.rs:25` 强拉进 `worktree`，落缓存即触发 `gate.rs:150,559-563` `dirty_worktree`/`unexpected_changes`；可写清理脚本默认 `code_patch` 进 worktree，0 commit 被 `gate.rs:581` 判 `no_code_changes` 阻断。 | 外部只读复核被强建 Worktree 误伤；非代码脚本被硬套补丁门禁。 | **L1 + L2 + L3**：只读任务五引擎一律 `in_place`（零 Worktree、不查主仓脏树）；Git 仓内非代码运维脚本走 `in_place + workspace_write` + 路径写租约，不建 Worktree 不要求 Commit。 |
| **#5** | 托管 Worktree 代码任务排查完确认「无需改码」（0 commit 交付） | `gate.rs:581` 触发 `NO_CODE_CHANGES` → `terminal.rs:285` `blocked` → `compat.sql:52` `verification_failed` → 8 套 UI 分别吐「核对未通过，已汇报」「本次未产生代码提交」「核验未通过」。 | **第一性原理最典型冲突**：合法「无需改码」交付被判验证失败。 | **L3 + L4 + L6 + L7**：`worktreeFacts.aheadCommits == 0` 降格为中性事实，Settle 正常 `passed`；主聊自然序 `ContinuousReply` 汇报；详情页示中性标签且**不弹**合并卡。 |
| **#6** | 托管 Worktree 代码任务改完代码但忘了 `git commit`（留未提交脏改动） | `gate.rs:155-177,452-468` 返回 `dirty_worktree` → `verification_status="blocked"`，前端仅冷冰冰示「核对未通过」，无脏文件数与补救动作。 | 用户无法区分代码错误与忘了 commit，被迫盲目重跑整轮。 | **L3 + L4 + L6 + L7**：Settle 冻结 `worktreeFacts { dirtyCount, untrackedCount, changedFiles }` 与 `uncommitted_worktree_changes` 正常呈报；**禁用 Merge 按钮**，直给「查看未提交差异 / 让 Worker 补提交 / 丢弃工作树」。 |
| **#7** | 托管 Worktree 代码任务已提交新 commit，但主仓已前进或有冲突，用户点击合回 | `HandoffCardView.tsx:55-73,110-166` 已有冲突列表、`expectedTargetTip` 乐观锁与 `askLeadBot` 导流，但结算状态分裂导致入口不一致，且非代码任务误现工作树文案（`MatterHandoffDialog.tsx:16`）。 | 合回与结算状态解耦不彻底，术语溢出非代码域。 | **L4 + L6 + L7**：`HandoffCard` 纯作 L4 旁路（仅 `aheadCommits > 0 && dirtyCount == 0` 启用）；保留乐观锁与冲突文件预览，一键导流主 Bot 或开新尝试在工作树内解冲突。 |
| **#8** | 两个并行子任务同时写入同一个非 Git 目录（或同一共享目录）产生竞争冲突 | `matter/execution.rs:287-308`（`ensure_concurrency`）仅查单 `matter_id` 内并发；`resource_tags` 仅作 `bot_bus/index.rs:26,90` 广播标签，跨 Matter 写同目录完全无锁。 | **高危数据破坏漏洞**：放开非 Git 原地写后并行清理/批处理必然撞车。 | **L1**：引入宿主级**跨 Matter 规范路径作用域读写租约**（canonical path + 祖先/子孙目录互斥，多读并发、单写独占），冲突自动排队或报 `WORKSPACE_WRITE_LOCKED`。 |
| **#9** | 子 Agent 什么都没做就输出「已完成」或吐出多行 `HTTP 429 / 400` 报错文本 | `supervisor/gate.rs:5-29` `error_envelope` 仅拦截单行 `⚠ ... (code 4xx/5xx)` 或纯 `{error,code,message}` JSON；多行报错文本与 0 工具调用幻觉文本全部逃逸通过。 | **假完成与报错透传漏洞**：取消强制 Commit 后幻觉完成会被放行。 | **L3 + L6**：升级多行 `error_envelope` 拦截 4xx/5xx/限流/配额/鉴权错误壳；`workspace_write && toolCallCount == 0` 强制打标 `zero_tool_execution` 显眼警示谨防口头自证。 |
| **#10** | 主人发了新消息 A、主 Bot 正在流式回复 A 时，旧后台任务 `#59` 突然完成 / 失败 / 需拍板 | `BotMessageList.tsx:417-418` + `projectionAnchoring.ts:151-182,202-223` 抽走 `#59` 并钉在正在流式回复 A 的下方裸吐 Markdown，且 `ProjectionRail` 弹出 `> 已汇报的事件 (1)`。 | **前台体验严重撕裂**：旧任务压住正在生成的当前流式回复。 | **L6 + L7**：严格「前台流式不抢占 + 自然序追加」——完成汇报按真实 `seq` 作为 `ContinuousReply` 自然落位，绝不压在流式气泡下方；需拍板/失败仅点亮底栏单行 `<ProjectionBar>`。 |
| **#11** | 主人连续快速发送 2–3 条消息，或中途点「停止」，前台与后台如何隔离不互锁 | 前台 `foreground_active_slot`（`schema.sql:403-404`）与 `foreground_user_stops`（`schema.sql:371-377`）已隔离，但 `vnext/scheduler.rs:190-194` `commit?` 冒泡会连坐 abort 全局 `JoinSet`。 | 调度异常冒泡破坏前后台及跨 Bot 隔离性。 | **L5**：`scheduler.rs:190-194` 局部捕获单区 `commit` 错误并按区退避（严禁 Drop 全局 `JoinSet`）；`LiveDispatcher` 完整接通 `bindings()` 与 `single_concurrency()`。 |
| **#12** | 长任务跑 20 分钟期间：切换 Bot、切进/切出任务工作台、macOS 休眠唤醒、App 移动/改名重绑 | 切 Bot 触发无界 `read_bot_projection_snapshot`（`v10/projection.rs:361-372`）；外部 4 引擎无 `ClassicStreamRegistry`（`external_worker.rs:438-447` 仅 500ms 1KB 截断且丢 Thinking）；休眠 >15s 触发 `heartbeat.rs:87` `lease_lost` 落 `effect_unknown`；移动 App `sibling.rs:117-250` 串行拉起 5+ 子进程。 | 外部引擎切页盲飞、休眠误杀活体 Worker、重度 Bot 切换卡顿。 | **L2 + L5 + L6**：`rc.55` Wave E1 外部 4 引擎全量接入 `ClassicStreamRegistry` 逐字流式与 `reattach`；Wave D 有界快照消除切 Bot 卡顿；Wave E2/E4 补齐休眠 PID 活体探测与凭据校验缓存。 |
| **#13** | 迁移自 rc.54 / v9 的各类残缺老任务被续跑、查看或关闭 | `import.sql:10-18` 误标 `code_patch`；`runs.sql:16-18,26-27` 写空契约 `'{}'`、`effect_unknown` 与全量 `worktree_cleanup_state='unknown'`；`successor.rs:591-619` 硬写 `"worktree"`；`heartbeat.rs:130-131` 60s 永动维护。 | 迁移老用户遭遇「关不掉、续不动、每分钟空转维护、无法擦除工作区」四重困扰。 | **L1 + L5 + L6 + L7**：`schema.sql` 零改动；`legacyCompat` 按当前目录合法推导续跑；无 `spec.md` 直落 `timeline` 并给一键核对关闭；维护自动收口已终结无目录的 `unknown` 清理态。 |
| **#14** | 5 种执行引擎（Peer Core / Codex / Claude Code / OpenCode / ACP）分别跑非代码任务与代码任务 | 仅 Peer Core 在受限条件可跑非代码；外部 4 引擎全被锁死在 Git Worktree + 无客观命令证据 + 无逐字流式 + Claude 非 `FullLocal` 禁用 Bash。 | 违背 ADR 154「五引擎平权」承诺，切外部引擎跑日常任务必撞墙。 | **L1 + L2 + L3**：解除 4 层外部 Worktree 强锁；统一事件桥落盘客观 `ExecutionEvidenceFact`；Claude `AskBeforeLocal`/`SessionLocal` 改走实时 Bash 审批；Wave E1 统一接入 `ClassicStreamRegistry`。 |
| **#15** | 低权限模式（`RestrictedLocal`）下尝试派发写入 / 清理 / 提权任务 | `access_policy.rs:52-63`、`permission.rs:679`、`primitives/successor.rs:179,574`、`harness/permissions.rs:51` 已严守只读拒提权，但前端错误码分散且缺直达权限设置引导。 | 安全底线守住，但错误提示偏内部码，用户不知如何授权。 | **L1 + L6 + L7**：坚守 `RestrictedLocal` 绝对只读铁律；通过 `MatterPresentationV1` 返回清晰人话说明与 `open_permissions` 一键跳转入口。 |
| **#16** | 重度老用户（150+ 历史任务、180MB SQLite、多个过期 OAuth 渠道）的冷启、翻页、统计与内存/CPU 表现 | `v10/projection.rs:361-372` 无 `LIMIT` 全表查全部 JSON；`compat.sql:36-75` 每行 Run 做 6 关联子查询；`runs.sql:27` + `heartbeat.rs:130` 60s 永动空转；`matterState.ts:51-70` 切 Bot 预拉 100 条；`llm:list` 每次调价格补全（`provider-configuration-application-service.mjs:101-105`）。 | 切 Bot 与刷新引发大体积序列化与 IPC 拷贝，叠加 60s 空转致 CPU/内存爬升。 | **L5 + L6**：有界投影快照（活跃全量 + 历史窗口 + 独立分页）；维护自愈消 60s 永动唤醒；冷/暖投影 `<50ms`、空闲 CPU `<0.002`；Wave E3/E4 下线 `compat.sql` N+1 与 `llm:list` 抖动。 |
| **#17** | **【审计新增】** 主目录 / 下载目录文件数 `>= 4096` 或多仓父目录子仓 `> 16` | `worktree.rs:335-338` 对任意工作区全量遍历目录树，触及 4096 项或 16 子仓即硬报错 `git_discovery_limit` / `WORKTREE_ADMISSION_REJECTED`。 | 真实用户 `~/Downloads`、`~/Documents`、`node_modules` 或多项目根目录直接瘫痪。 | **L1**：非 `git_worktree` 任务**零调用** `worktree::discover`；显式 `git_worktree` 仅查根目录 `.git` 与受限深度（`depth <= 2`）并跳过无关大目录。 |
| **#18** | **【审计新增】** 内置 Global Bot 派发日常清理 / 整理任务或切换外部引擎 | `global_bot.rs:93-97` + `worktree.rs:913,1058` 锁死 `non_git_sandbox`（`in_place_binding("none")`），与 `contract.rs:90` 和外部引擎四重 Worktree 强锁正面对撞。 | 产品首页默认入口 Global Bot 无法跑通用可写任务，也无法切换 Codex/Claude Code。 | **L1 + L2**：通用 `in_place + workspace_write` 落地后，Global Bot 天然获得五引擎平权与受沙箱/访问级别约束的通用写能力。 |
| **#19** | **【审计新增】** 单工作区调度提交异常连坐中断全部其他 Bot 的在途任务 | `vnext/scheduler.rs:190-194` 的 `commit(k, clock.wall_ms())?;` 冒泡退出 `run()`，Drop 全局 `JoinSet` 打断全部正常 Bot 在途作业，且 `LiveDispatcher`（`due.rs:11-31`）未接熔断器与单并发。 | 单个异常工作区触发全 App 级连坐雪崩与 1 秒周期重启风暴。 | **L5**：单工作区错误局部捕获并按区指数退避，严禁 Drop 全局 `JoinSet`；`LiveDispatcher` 完整接线 `bindings()` 与 `single_concurrency()`。 |
| **#20** | **【审计新增】** 外部引擎输出超 `MAX_MATTER_ARTIFACT_BYTES` 导致整份报告被静默清空 | `supervisor/external_worker.rs:422-430,586-593` 流式累计超限时直接 `content.clear()`，随后结算触发 `invalid_report`，整轮长任务成果清零。 | 长调研 / 大日志分析跑到终点因字节超限瞬间功亏一篑。 | **L2 + L3**：改为有界头尾保留截断 + 完整原始输出落盘溢出附件（SHA-256 引用）+ `attentionFlags: ["report_truncated"]`，零成果丢失。 |

---

## §7 · 分波次落地路线、`Peer-Agent#764` 处置与硬验真门禁矩阵

经主人 **2026-12-17（Item #530，`e9589`）** 正式拍板锁定：在 `v0.1.0-rc.55` 发版前一次性清净顶层架构主干与外部引擎流式平权（**Wave A + Wave B + Wave C + Wave D + Wave E1** 全部纳入 `v0.1.0-rc.55`），杜绝带病发版与零碎打补丁；**Wave E2–E4** 明确留作 `rc.55` 之后的后续演进。

### 7.1 `v0.1.0-rc.55` 发版前一次性落地波次（Wave 0 + Wave A–D + Wave E1）

| 波次 | 主题与核心目标 | 精确涉及文件范围 | 硬验真门禁（在 ADR 163 R01–R08 / E01–E03 / P01 上增量锁定） |
|---|---|---|---|
| **Wave 0 · 架构冻结** | 本 ADR 164 落盘（Accepted）并同步更新 [00-adr-map.md](./00-adr-map.md) 与 [ADR 163](./163-single-logical-conversation-unified-sqlite-kernel-and-worker-mailbox.md) 交叉引用。 | `knowledge/decisions/164-general-purpose-task-domain-single-presentation-and-chronological-timeline.md`<br>`knowledge/decisions/00-adr-map.md`<br>`knowledge/decisions/163-single-logical-conversation-unified-sqlite-kernel-and-worker-mailbox.md` | 文档内容、0 断链、表格列数、`git diff --check`、Mermaid 语法全通，Draft PR 经主理人逐行终审合入 `Peer-Knowledge` `main`。 |
| **Wave A · 通用任务域 & 调度韧性** | L1/L3/L4/L5 核心解耦：四正交契约、解锁非 Git / `>4096` 目录 / 多仓父目录 / Global Bot / 外部 4 引擎 `in_place`、跨 Matter 规范路径读写租约、0 commit 不阻断 Settle、多行 `error_envelope` 拦截、调度器单区容错隔离（禁 Drop `JoinSet`）与 `LiveDispatcher` 熔断/单并发接线。 | `crates/peer-project-agent/src/matter/contract.rs`<br>`crates/peer-project-agent/src/matter/primitives.rs`<br>`crates/peer-project-agent/src/matter/primitives/successor.rs`<br>`crates/peer-project-agent/src/matter/execution.rs`<br>`crates/peer-project-agent/src/worktree.rs`<br>`crates/peer-project-agent/src/supervisor/isolation.rs`<br>`crates/peer-project-agent/src/supervisor.rs`<br>`crates/peer-project-agent/src/supervisor/external_worker.rs`<br>`crates/peer-project-agent/src/supervisor/gate.rs`<br>`crates/peer-project-agent/src/supervisor/terminal.rs`<br>`crates/peer-project-agent/src/system_context.rs`<br>`crates/peer-runtime/src/harness/checkout.rs`<br>`crates/peer-runtime/src/conversation_host/direct_turn/worker_checkout.rs`<br>`crates/peer-project-agent/src/vnext/scheduler.rs`<br>`crates/peer-core-rpc/src/project_host/due.rs` | **R07-v2**：参数化矩阵覆盖非 Git 目录（含 `>4096` 项、多仓父目录、Global Bot）× 五引擎 × `in_place`/`git_worktree`；0 commit 代码任务正常 Settle 且不出合并卡；脏工作树打 `uncommitted_worktree_changes` 且拦 Merge；多行 429/400 报错壳拦截；双 Matter 写同非 Git 目录互斥排队；调度器单区报错不打断其他 Bot `JoinSet`；**负向守卫 `crates/peer-store/src/matter/v10/schema.sql` 字节 SHA-256 零变动**。 |
| **Wave B · 单一投影真相源 & 主聊自然序** | L6/L7 交互治本：后端唯一 `MatterPresentationV1` 贯穿 12 表面，删除 8 套私有状态推导与 6 套耗时格式化器合一为 `formatDuration`，合源待办角标与底栏 `ProjectionBar`，彻底废除抽气泡 + 钉底 `<Receipt>` / 裸 `<p>` Markdown / 永驻 `> 已汇报的事件 (N)` / 空壳框。**处置结论**：既有前端草稿 **`Peer-Agent#764`（主聊不钉底 + Markdown Receipt + `MatterDetailView` 顶栏）暂不单独合入**，由本波次完整吸收其验证成果与测试并彻底删除旧路径一次取代。 | `crates/peer-protocol/src/projection.rs`<br>`crates/peer-project-agent/src/vnext/projection.rs`<br>`apps/desktop/renderer/src/project-agent/state/projectionAnchoring.ts`<br>`apps/desktop/renderer/src/project-agent/conversation/BotMessageList.tsx`<br>`apps/desktop/renderer/src/project-agent/conversation/ProjectionSurfaces.tsx`<br>`apps/desktop/renderer/src/project-agent/matter/MatterDetailView.tsx`<br>`apps/desktop/renderer/src/project-agent/conversation/BotWorkSessionRow.tsx`<br>`apps/desktop/renderer/src/project-agent/conversation/ReplyTaskReferences.tsx`<br>`apps/desktop/renderer/src/project-agent/BotSidebarTasks.tsx`<br>`apps/desktop/renderer/src/project-agent/task-workspace/TaskWorkspaceView.tsx`<br>`apps/desktop/renderer/src/project-agent/state/{matterDisplayState,drawerState,workerStatus,taskExecutionDuration}.ts`<br>`apps/desktop/renderer/src/project-agent/conversation/BotAttentionBadge.tsx`<br>`crates/peer-cli/src/terminal/bot_shell/matter.rs`<br>`crates/peer-mobile-ffi/src/view.rs` | **E02-v2（12 表面同源一致性门禁）**：对「0 commit 正常汇报」「脏工作树」「部分审批被拒」「`effect_unknown`」「执行失败」5 态，在隐藏真实 Electron 双主题截屏并 DOM 断言 S1–S8 + CLI + Mobile 展示 100% 同源 `badgeLabel`/颜色/耗时/动作；断言旧 `#59` 留在自然位置以完整 Markdown 渲染，新消息与流式思考气泡下方**零旧回执卡、零 `> 已汇报的事件`、零空白圆角框、零裸 Markdown `<p>`**。 |
| **Wave C · 五引擎证据与审批平权** | L2/L3 平权收口：Codex / Claude Code / OpenCode / ACP 工具客观证据落盘（终结 `FullLocal` 黑盒）、Claude `AskBeforeLocal`/`SessionLocal` Bash 实时审批、超限保留头尾 + 完整溢出附件引用（废除 `content.clear()`）与 `zero_tool_execution` / `partial_execution_with_denials` 警示。 | `crates/peer-runtime/src/harness/permissions.rs`<br>`crates/peer-runtime/src/harness/worker.rs`<br>`crates/peer-runtime/src/harness/codex_approval.rs`<br>`crates/peer-runtime/src/harness/claude/approval.rs`<br>`crates/peer-runtime/src/harness/acp_approval.rs`<br>`crates/peer-runtime/src/harness/transcript.rs`<br>`crates/peer-project-agent/src/supervisor/external_worker.rs` | **R07-E（五引擎证据平权门禁）**：五引擎分别在非 Git 目录执行 `df -h` / 写入文件 / 模拟拒绝审批，断言均产出非空客观 `ExecutionEvidenceFact`；Claude Code 在 `AskBeforeLocal` 下可弹 Bash 实时审批而非禁工具；超限报告保留头尾 + 完整溢出附件引用而非清空。 |
| **Wave D · 重度老用户与存量自愈** | L5/L6/L7 存量收口：双分区有界投影快照（活跃全量 + 历史窗口 + 独立分页）、迁移遗留 `worktree_cleanup_state='unknown'` 维护自愈、无契约/无 `spec.md` 老任务平滑查看、非 Git 安全续跑与一键核对关闭。 | `crates/peer-store/src/matter/v10/projection.rs`<br>`crates/peer-store/src/matter/v10/heartbeat.rs`<br>`crates/peer-project-agent/src/host/maintenance.rs`<br>`crates/peer-project-agent/src/matter/primitives/successor.rs`<br>`apps/desktop/renderer/src/project-agent/matter/MatterDossier.tsx` | **R08-v2（重度老用户压测）**：用含 150+ 历史任务、180MB SQLite、遗留 `unknown` 资源行与无契约老任务的真实迁移库样本，断言冷/暖投影 `<50ms`、10 分钟空闲单核 CPU `<0.002`（无 60s 永动唤醒）、老任务可一键关闭或非 Git 安全续跑，**且对现有用户库零重建/零丢数据**。 |
| **Wave E1 · 外部 4 引擎真实逐字流式与 `reattach`（已锁定纳入 `rc.55`）** | L2/L7 体验平权：Codex / Claude Code / OpenCode / ACP 的 `WorkerObservation::Text / Thinking / Tool` 全量接入 `ClassicStreamRegistry`，废除每 500ms 1KB 截断预览与丢弃 Thinking，与 Peer Core 实现 100% 逐字流式与任务工作台切页 `reattach` 零丢字。 | `crates/peer-project-agent/src/supervisor/external_worker.rs`<br>`crates/peer-core-rpc/src/classic_streams.rs`<br>`apps/desktop/renderer/src/project-agent/drawer/ReadOnlyConversationView.tsx` | **E03-E1（外部 4 引擎流式重连实测）**：在 Codex / Claude Code / OpenCode / ACP 长任务输出中文、emoji、Thinking 与工具边界期间反复切换 Bot 与切进/切出任务工作台，断言逐字流式可见、Thinking 完整保留、`reattach` 零重复零缺字。 |

### 7.2 `v0.1.0-rc.55` 之后的后续演进波次（Wave E2–E4）

| 演进波次 | 目标与收益 | 涉及模块 | 排期定位 |
|---|---|---|---|
| **Wave E2 · 休眠唤醒宽限续租与 PID 活体探测** | macOS 合盖休眠超 15s 唤醒时，增加时钟跳变检测并先探测本地 Worker 子进程 PID 与 generation 存活再决定是否转 `effect_unknown`，降低长任务误中断率。 | `supervisor/external_worker.rs`、`v10/heartbeat.rs` | `rc.55` 之后（不阻断 `rc.55` 放行） |
| **Wave E3 · `schema v11` 温和在线 DDL 演进与读链路彻底去冗余** | 通过正式在线迁移（bump `user_version = 11`）放宽 `delivery_contract` 物理列枚举、下线 `compat.sql` 残余 N+1 关联子查询，并将 `AttentionSheet` 与 `GroupThread` `MatterLink` 全量迁至 `read_projection_v1` 批量读取。 | `crates/peer-store/src/matter/v11/`、`AttentionSheet.tsx`、`GroupThread.tsx` | `rc.55` 之后 |
| **Wave E4 · 凭据校验子进程缓存与 `llm:list` 去噪** | 缓存同映像 UUID 的 `codesign`/`lipo`/`PlistBuddy` 校验结果降低冷启延迟；仅在价格表缺失标记为脏时才调度 `scheduleMissingPricingBackfill`。 | `crates/peer-store/src/credentials/sibling.rs`、`provider-configuration-application-service.mjs` | `rc.55` 之后 |

### 7.3 `rc.55` 最终放行纪律

1. **零 DDL 守卫**：Wave A–D + E1 全部合并进入 `PeerAgent/rc-55-train` 期间及最终汇总候选树中，`crates/peer-store/src/matter/v10/schema.sql` 的字节 SHA-256 必须与基线完全一致。
2. **门禁全绿**：ADR 163 既有十二组门禁（R01–R08、E01–E03、P01）与本篇增量门禁（**R07-v2、E02-v2、R07-E、R08-v2、E03-E1**）全部通过。
3. **遵循 ADR 163 §9.2「本地先测、定版再 CI」与发版流程**：完成五道零泄漏真包门禁（Gate 1–5）、双主题视觉验收与黄金路径 10/10 后，交付同树本地签名真包给主人实机测试；仅在主人对精确提交树明确回复「测试通过」或「批准发布」后，再跑三端全量 L2 CI 并合流打 `v0.1.0-rc.55` 附注 Tag（详见 [发版流程](../../playbook/release-process.md)）。ADR 164 获批定案不替代后续代码实现与实机发布验收。

---

## 修订记录

- **2026-12-17（Item #530，`e9589`）**：初版 Accepted。基于 `Peer-Agent` `9eaabd985870a8880e5e72f2ba9c041c6b58035b` 全链路只读源码法医审计，冻结 7 层第一性原理闭环顶层架构（L1–L7）、四正交通用任务域模型、`v10/schema.sql` 零 DDL 演进契约、`MatterPresentationV1` 全端 12 表面单一投影真相源、主聊自然时间轴交互规范、20 类突发/长尾场景压测矩阵，以及 `v0.1.0-rc.55` 一次性纳入 Wave A–D + E1 并由 Wave B 完整吸收取代 `Peer-Agent#764` 的落地路线。
