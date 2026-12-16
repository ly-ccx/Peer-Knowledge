# ADR 162 · 主会话静默编排时间轨、NO_REPLY 静默轮、活体守望行与内联实体深链

创建时间：2026-12-15
最后更新：2026-12-16（Item #530 仅增演进交叉引用）。前次 2026-12-15（Item #523 补充活动主聊归属与收尾去重）
决策日期：2026-12-15
状态：Accepted（A 级，Item #504 主人拍板，纳入 v0.1.0-rc.55 实施。Item #523 修订的实现与验收另记）

> [ADR 163](./163-single-logical-conversation-unified-sqlite-kernel-and-worker-mailbox.md) 已 Accepted（Item #530），在线替换随 Wave 4 完成。ADR 163 替代 D1、D3–D5 与 Item #523 的保留 M 前提、物理尾段订阅资格、隐藏线程深链和前端猜配去重。
> 保留四源静默编排轨、静默轮审计、守望钉选、分页、迟到丢弃、实体深链、底部单行「需要你 … 打开」与 Frost v2 工艺。

[D1 双通道与不变量](#d1) · [D2 线协议](#d2) · [D3 投影与鉴权](#d3) · [D4 发声与深链](#d4) · [D5 Desktop](#d5) · [D6 兼容与跨端](#d6) · [D7 实施门禁](#d7)

## 适用范围与源码坐标

本决定适用于主 Bot 主会话、Rust Core、共享协议和 Desktop，供原生移动端与 TUI 复用。源码坐标固定到 [Peer-Agent 487b794860cb7aa20aaa0415ec6306c789a874fc](https://github.com/ly-ccx/Peer-Agent/tree/487b794860cb7aa20aaa0415ec6306c789a874fc)（`PeerAgent/rc-55-train`）。双主题 1:1 标尺为 `peer-rc55-quiet-orchestration-rail-v1.html`。下文新增接口、路径、性能和验收指标均为目标契约，实施与发布验收另记。

| 既有决定 | 本文改变与保留 |
|---|---|
| [ADR 140](140-bot-layered-readable-memory-and-long-term-governance.md) | 延续记忆来源隔离。展示来信不提升可信度，不自动写入长期记忆。 |
| [ADR 147](147-unified-matter-dossier-default-intake-and-verified-closure.md) | 主线只引用任务与回执。Matter 线程、逐条核验与关闭仍由原任务手册管理。 |
| [ADR 150](150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md) | 展示实际 Runtime 身份，保留原地切换、实例隔离与用量归因。 |
| [ADR 151](151-inter-bot-mail-targeted-broadcast-and-host-resource-lease.md) | 只读邮箱投递与租约事实，保留发信授权、作用域和不可信来源标记。 |
| [ADR 152](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md) | 展示后台进展，沿用进展驱动执行，不恢复全局 Evidence 账本。 |
| [ADR 154](154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md) | 保留异构 Worker 单 Run/Attempt 冻结、平权 Manifest 与五道真包门禁。 |
| [ADR 158](158-conversation-rendering-2-0-inline-sandbox-html-and-100x-streaming.md) | 仅扩展结构化 Markdown 链接和时间轨。HTML 沙箱不获宿主能力，审批与拍板保留原生入口。 |
| [ADR 159](159-matter-first-collaboration-bus-and-file-backed-handoff.md) | 只读 Matter 事件与会话引用。五原语、换引擎交接包、Claim 与合回授权不变。 |
| [ADR 160](160-autonomous-orchestration-waits-cli-worktree-workbench-and-decision-gates.md) | 投影一次性等待。终态竞争、到期优先、取消与续跑由宿主裁决，用户拍板不可静默吞掉。 |
| [ADR 161](161-ten-year-storage-fail-open-accounting-layered-verification-and-immutable-contracts.md) | 复用分段读取与有界投影。展示降级不改变执行、记账、分层核验或不可变交付契约。 |

<a id="d1"></a>

## D1 · 双通道分离与七条架构不变量

### 1.1 双通道分离范式（Human Narrative vs. Machine Orchestration）
长程自治 Agent 的主会话天然同时承载两类信息：
1. **人类叙事通道（Foreground · 人话主线）**：用户提问、主 Bot 的结论与汇总、需要主人拍板的 `needs-you` 决策/审批门、不可自动恢复的阻塞告知。
2. **机器编排通道（Background · 静默时间轨）**：跨 Bot 协同邮件（`bot-bus`）、主 Bot 执行完后台协调后的 `NO_REPLY` 静默轮、向异构子 Worker（Peer Core / Codex / Claude / Antigravity / ACP）的派单与状态/交付回执、外部异步事件守望（GitHub CI / PR / Webhook / 定时 / 进程退出）的等待与触发。

当前 Peer 已经具备上述全部底层原语（`quiet_reply.rs`、`agent_turn`、`bot-bus.sqlite`、`matters.sqlite`、`event_waits`），但尚未建立**统一的时间线只读投影与连续折叠规则**，导致主会话要么“过度安静（后台发生的事看不到）”，要么“卡片刷屏（中间过程淹没人类结论）”。

主会话保留人类叙事，连续后台事件默认折叠，活跃守望常驻，实体详情按需打开。Matter 线程、原版小猫头像与 Frost v2 三浮卡壳层不变。

### 1.2 七条架构不变量（Architectural Invariants）
| # | 不变量 | 硬性工程约束 |
|---|---|---|
| **I1** | **单一事实源，零双写投影表** | 绝不新建冗余的 `quiet_feed_events` 持久化副本表。所有编排事实继续由各自权威存储写入（`ConversationStore`、`bot-bus.sqlite`、`matters.sqlite`/`event_waits`、`SessionSupervisor`），时间轨完全由纯只读投影器 `QuietFeedProjector` 按时间窗实时聚合。 |
| **I2** | **有界时间窗与 O(window) 复杂度** | 严格对齐 ADR 161：每次 `project.bot.readConversation` 只扫描当前消息分页覆盖的时间窗 `[window_start_ms, window_end_ms)`（见 D3），单源硬上限 `128` 条、单页合计硬上限 `256` 条，禁止全表扫描；冷读 p95 目标 `< 8ms`。 |
| **I3** | **按源 Fail-Open 降级** | 四个数据源（`turns` / `bus` / `matters` / `waits`）彼此独立捕获错误。任一辅源（如 `bot-bus.sqlite` 短暂锁争用或索引重建中）不可用时，主对话正文 100% 正常渲染，仅在 `quietFeed.degradedSources` 标注降级源，绝不阻塞或抛错。 |
| **I4** | **纯事件驱动，零空轮询** | 复用现有 Core 推送信号（`project.bot.conversationChanged`、`bot_bus.onChange`、`matter.changed`、`event_wait.changed`）与 `150ms` 合并防抖 + `feedVersion` 条件返回（未变化返回 `quietFeedStatus: "unchanged"`）。禁止新增 `setInterval` 轮询。 |
| **I5** | **确定性全序与稳定 Identity** | 所有异构事件统一按四元组 `QuietFeedSortKey = (occurredAtMs, sourceRank, sourceSeq, stableId)` 严格全序排列；相同事件跨刷新、跨分页、跨设备拥有完全相同的 `id`，零 React Key 抖动与重复项。 |
| **I6** | **安全脱敏与不可信数据隔离** | ① `BotBus` 内容按 ADR 151 属于 `UntrustedInterBotData`，全链路纯文本渲染（严禁 Markdown/HTML 注入）；② 静默轮命令/工具预览落盘前强制过 `redact_quiet_preview` 脱敏器（剥离 Token/Key/Cookie/密码参数）；③ 内联实体深链仅开放白名单 Scheme 并做严格 `workspaceId` 作用域鉴权。 |
| **I7** | **诚实状态机与 Frost v2 审美红线** | 活体 `LiveWaitRow` 仅用静态状态圆点 + 精确截止时间，严禁假脉动光标、假转圈 Spinner、假 `0ms`；全组件单层纸面零套框（严禁“框里套框”）、中性零蓝焦点环、零 Unicode/Emoji 图标、双主题对比度 `>= 4.5:1`。 |

### 1.3 数据流

```mermaid
flowchart LR
    subgraph AuthoritativeStores["权威持久化层（Single Source of Truth · 零双写）"]
        S1["ConversationStore JSONL<br/>(user_input / agent_reply / agent_turn + quietSummary)"]
        S2["bot-bus.sqlite<br/>(bus_audit / bus_messages / bus_deliveries)"]
        S3["matters.sqlite<br/>(matters / matter_events / coordination_v2)"]
        S4["matters.sqlite :: event_waits<br/>(armed / fired / expired / cancelled / failed)"]
        S5["SessionSupervisor<br/>(WorkSession / delegation_handoff)"]
    end

    subgraph RustCore["Rust Core 领域与投影层 (peer-project-agent + peer-core-rpc)"]
        R1["runner.rs<br/>NO_REPLY 捕获 QuietTurnSummary<br/>+ redact_quiet_preview 脱敏"]
        R2["quiet_feed/mod.rs :: QuietFeedProjector<br/>时间窗裁剪 + 4 源 fail-open 聚合<br/>+ QuietFeedSortKey 全序 + feedVersion"]
        R3["system_context.rs + reply.rs<br/>双通道静默准则 & 内联实体引用规范"]
        R4["project_bot_read.rs<br/>readConversation(includeQuietFeed=true)<br/>readQuietItemDetail(workspaceId, target)"]
    end

    subgraph Protocol["标准跨端协议层 (ADR 162 v1)"]
        P1["crates/peer-protocol/src/quiet_feed.rs<br/>↔ packages/protocol/src/quiet-feed.ts<br/>↔ contracts/native-cli/quiet-feed.json"]
    end

    subgraph DesktopUI["Desktop Renderer 模块层 (apps/desktop/renderer/src/project-agent)"]
        U1["state/quietFeedGrouping.ts<br/>纯函数连续静默聚合 + Live Wait 钉选"]
        U2["conversation/<br/>QuietOrchestrationDigest · SilentTurnRow<br/>QuietEventRow · LiveWaitRow"]
        U3["chat/components/markdown/EntityLinkContext.tsx<br/>InlineMarkdown 白名单深链拦截"]
        U4["BotWorkPanel :: QuietInspectorView<br/>右浮卡统一钻取详情与安全操作"]
    end

    S1 --> R2
    S2 --> R2
    S3 --> R2
    S4 --> R2
    S5 --> R2
    R1 --> S1
    R2 --> R4
    R4 -.-> P1
    P1 -.-> U1
    U1 --> U2
    U2 -- "点击任一行" --> U4
    U3 -- "点击 matter:/session:/mail:/wait:" --> U4
    U4 -- "按需拉取详情 (readQuietItemDetail)" --> R4
```

<a id="d2"></a>

## D2 · 跨端标准化线协议（ADR 162 v1）

所有线协议类型在 Rust (`crates/peer-protocol/src/quiet_feed.rs`) 与 TypeScript (`packages/protocol/src/quiet-feed.ts`) 间 **1:1 字段对齐**，使用 `#[serde(rename_all = "camelCase")]` 与 `#[serde(tag = "kind", rename_all = "snake_case", rename_all_fields = "camelCase")]`，并通过共享黄金夹具 `packages/protocol/contracts/native-cli/quiet-feed.json` 做双端序列化/反序列化锁定测试。

### 2.1 确定性排序键（`QuietFeedSortKey`）

```rust
/// crates/peer-protocol/src/quiet_feed.rs
pub const QUIET_FEED_SCHEMA_VERSION: u32 = 1;

#[derive(Debug, Clone, PartialEq, Eq, PartialOrd, Ord, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct QuietFeedSortKey {
    /// 事件真实发生时间（UTC Unix 毫秒）
    pub occurred_at_ms: i64,
    /// 同毫秒下的确定性来源优先级（值越小越靠前）
    pub source_rank: u8,
    /// 源内单调序号（如 SQLite rowid / bus_audit.seq / turn 顺序号）
    pub source_seq: u64,
    /// 全局稳定唯一 ID（最后一道防平局键）
    pub stable_id: String,
}
```

`source_rank` 固定枚举表：
| Rank | 来源类别 | 说明 |
|---|---|---|
| `10` | `cross_bot_mail` (inbound) | 收到的跨 Bot 协同邮件，因果上早于被其唤醒的静默轮 |
| `20` | `silent_turn` | 主 Bot 处理完唤醒后的 `NO_REPLY` 静默轮 |
| `30` | `worker_handoff` | 主 Bot 向子 Worker 派单 / 追加指令 |
| `40` | `worker_status` | 子 Worker 中间进度 / 状态回执 |
| `50` | `worker_delivery` | 子 Worker 阶段或最终交付回执（含 PR/报告摘要） |
| `60` | `cross_bot_mail` (outbound) | 主 Bot 发出或回复的跨 Bot 协同邮件 |
| `70` | `event_wait_settled` | 已触发/过期/取消/失败的外部守望归档事件 |
| `80` | `coordination_event` | 宿主租约、静载协调或 Matter 协调状态变更 |

> 注：前端在与可见消息 `messages[]` 归并时，将 `user_input` 视为 `rank = 5`、`agent_reply` / `system_card` 视为 `rank = 90`、活跃 `LiveWait` 钉选在末尾，同毫秒内按“先来信 → 再静默思考 → 再派单 → 再回执 → 再总结发言 → 末尾挂活体守望”排序，跨毫秒以真实时间为准。

### 2.2 `QuietTurnSummary`（写入 `agent_turn` 的增量只读摘要）

```rust
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum QuietTurnDisposition {
    /// 明确以 NO_REPLY 静默收口
    QuietSettled,
    /// 本轮仅做了后台缓冲/延后，不向用户发言
    Deferred,
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct QuietStepPreview {
    /// 步骤类别: "command" | "tool" | "mail" | "handoff" | "wait" | "read"
    pub category: String,
    /// 脱敏、截断（<= 120 chars）后的单行可读描述
    pub label: String,
    /// 状态: "ok" | "error" | "skipped"
    pub status: String,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub duration_ms: Option<u64>,
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct QuietTurnSummary {
    pub schema_version: u32,            // = 1
    pub disposition: QuietTurnDisposition,
    pub duration_ms: u64,
    pub command_count: u32,
    pub tool_count: u32,
    /// 触发本静默轮的原因: "bot_bus_mail" | "worker_report" | "event_wait" | "routine" | "coordination"
    pub trigger_kind: String,
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub trigger_refs: Vec<String>,      // 如 ["mail:del_xxx", "matter:m_500"]
    /// 最多保留前 8 条脱敏摘要步骤，完整明细按需从 traceRef 读取
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub steps_preview: Vec<QuietStepPreview>,
}
```

### 2.3 `QuietTimelineItem`（统一判别联合体）

```rust
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum QuietFeedSource {
    Turns,
    Bus,
    Matters,
    Waits,
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct QuietActorRef {
    /// "bot" | "executor" | "provider" | "system"
    pub kind: String,
    /// botId / executorId ("peer" | "codex" | "claude" | "antigravity" | "opencode" | "gemini" | "acp") / provider ("github" | "webhook" | "timer" | "process")
    pub id: String,
    pub display_name: String,
    /// 仅 kind == "bot" 时可选携带，前端直接复用 BotAvatar 原版猫猫渲染
    #[serde(skip_serializing_if = "Option::is_none")]
    pub avatar_seed: Option<String>,
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[serde(tag = "kind", rename_all = "snake_case", rename_all_fields = "camelCase")]
pub enum QuietTimelinePayload {
    CrossBotMail {
        direction: String,              // "inbound" | "outbound"
        message_id: String,
        #[serde(skip_serializing_if = "Option::is_none")]
        delivery_id: Option<String>,
        peer_bot: QuietActorRef,
        subject: String,                // <= 140 chars, 纯文本
        #[serde(skip_serializing_if = "Option::is_none")]
        preview: Option<String>,        // <= 180 chars, 纯文本
        mail_kind: String,              // "question" | "handoff" | "reply" | "broadcast"
        #[serde(skip_serializing_if = "Option::is_none")]
        correlation_id: Option<String>,
        delivery_state: String,         // "delivered" | "acked" | "pending" | "expired"
    },
    SilentTurn {
        turn_id: String,
        turn_kind: String,              // "wake" | "user"
        summary: QuietTurnSummary,
        #[serde(skip_serializing_if = "Option::is_none")]
        causal_mail_id: Option<String>, // 若由单封来信直接唤醒，供前端建立因果配对
    },
    WorkerHandoff {
        #[serde(skip_serializing_if = "Option::is_none")]
        matter_id: Option<String>,
        #[serde(skip_serializing_if = "Option::is_none")]
        matter_number: Option<u64>,
        #[serde(skip_serializing_if = "Option::is_none")]
        session_id: Option<String>,
        executor: QuietActorRef,
        target_title: String,           // <= 120 chars
        instruction_preview: String,    // <= 180 chars
        action: String,                 // "dispatch" | "followup" | "cancel"
    },
    WorkerStatus {
        #[serde(skip_serializing_if = "Option::is_none")]
        matter_id: Option<String>,
        #[serde(skip_serializing_if = "Option::is_none")]
        matter_number: Option<u64>,
        #[serde(skip_serializing_if = "Option::is_none")]
        session_id: Option<String>,
        executor: QuietActorRef,
        target_title: String,
        status_text: String,            // <= 180 chars
        phase: String,                  // "running" | "waiting_input" | "paused" | "resumed"
    },
    WorkerDelivery {
        #[serde(skip_serializing_if = "Option::is_none")]
        matter_id: Option<String>,
        #[serde(skip_serializing_if = "Option::is_none")]
        matter_number: Option<u64>,
        #[serde(skip_serializing_if = "Option::is_none")]
        session_id: Option<String>,
        executor: QuietActorRef,
        target_title: String,
        outcome: String,                // "succeeded" | "partial" | "failed" | "needs_review"
        summary: String,                // <= 200 chars
        #[serde(skip_serializing_if = "Option::is_none")]
        pr_number: Option<u64>,
    },
    EventWaitSettled {
        wait_id: String,
        provider: QuietActorRef,        // github / webhook / timer / process
        wait_kind: String,              // "pr" | "workflow_run" | "webhook" | "process_exit" | "timer_once"
        title: String,
        final_status: String,           // "fired" | "expired" | "cancelled" | "failed"
        #[serde(skip_serializing_if = "Option::is_none")]
        outcome_summary: Option<String>,
        #[serde(skip_serializing_if = "Option::is_none")]
        matter_id: Option<String>,
        #[serde(skip_serializing_if = "Option::is_none")]
        external_url: Option<String>,
    },
    CoordinationEvent {
        event_kind: String,             // "lease_acquired" | "lease_released" | "matter_state_changed"
        actor: QuietActorRef,
        title: String,
        #[serde(skip_serializing_if = "Option::is_none")]
        detail: Option<String>,
        #[serde(skip_serializing_if = "Option::is_none")]
        matter_id: Option<String>,
    },
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct QuietTimelineItem {
    /// 全局稳定 ID，格式 `<source>:<unique_key>`，如 `turn:t_123` / `bus:del_456` / `wait:w_789:fired`
    pub id: String,
    pub occurred_at: String,            // RFC3339 UTC
    pub sort_key: QuietFeedSortKey,
    pub payload: QuietTimelinePayload,
    /// 可钻取的实体目标（用于右侧 QuietInspectorView 统一路由）
    pub inspect_target: QuietInspectTarget,
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[serde(tag = "kind", rename_all = "snake_case", rename_all_fields = "camelCase")]
pub enum QuietInspectTarget {
    SilentTurn { turn_id: String },
    CrossBotMail {
        message_id: String,
        #[serde(skip_serializing_if = "Option::is_none")]
        delivery_id: Option<String>,
    },
    Matter {
        matter_id: String,
        #[serde(skip_serializing_if = "Option::is_none")]
        session_id: Option<String>,
    },
    WorkSession { session_id: String },
    EventWait { wait_id: String },
}
```

### 2.4 `LiveWaitItem`（活跃守望投影）与 `QuietFeedPage`

```rust
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct LiveWaitItem {
    pub wait_id: String,
    pub wait_kind: String,              // "pr" | "workflow_run" | "webhook" | "process_exit" | "timer_once"
    pub provider: QuietActorRef,        // e.g. { kind: "provider", id: "github", displayName: "GitHub" }
    pub title: String,                  // e.g. "Run 49441374869" / "PR #727"
    pub status: String,                 // 严格仅 "armed"
    pub created_at: String,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub deadline_at: Option<String>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub matter_id: Option<String>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub external_url: Option<String>,   // 仅通过白名单校验的 https://github.com/... URL
    pub version: u64,
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct QuietFeedPage {
    pub schema_version: u32,            // = 1
    /// 当前窗口对应的确定性内容指纹（BLAKE3/SHA-256 截断 16 hex），用于增量短路
    pub feed_version: String,
    pub items: Vec<QuietTimelineItem>,
    /// 仅尾页（before == None）返回当前 workspace 下全部 status == "armed" 的活跃守望
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub active_waits: Vec<LiveWaitItem>,
    /// 是否触及单页 256 条保护上限
    pub truncated: bool,
    /// Fail-Open 降级记录（全部正常时为空）
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub degraded_sources: Vec<QuietFeedSource>,
}
```

### 2.5 详情与字段约定

`QuietItemDetail` 按 `QuietInspectTarget.kind` 区分五类只读详情。身份与请求目标一致，具体展示字段见 [D5](#d5)，授权和响应上限见 [D3](#d3)。`kind` 和枚举值用 snake_case，结构及联合体内部字段均用 camelCase（如 `turnId`、`causalMailId`）。黄金夹具覆盖所有变体、可选字段省略、空集合默认值、同毫秒排序与详情往返。源序号按整数比较，禁止因 JS 精度丢失改变全序。

<a id="d3"></a>

## D3 · 只读聚合投影、分页半开时间窗与安全脱敏

### 3.1 `runner.rs` — 静默轮完整落盘（零幽灵气泡）
- **现有基础**：`crates/peer-project-agent/src/runner.rs:2086` 已识别 `parse_quiet_reply` 并设置 `state.reply_committed_id = Some("silent".into())`，并在 `:6387` 落盘 `kind: "agent_turn"`。
- **改造要点**：
  1. 在 Turn 启动时记录 `turn_started_at: Instant`，在 `TurnEndKind::ReplyCommitted` 且 `reply_committed_id.as_deref() == Some("silent")` 时，组装 `QuietTurnSummary`：
     - `disposition = QuietTurnDisposition::QuietSettled`
     - `duration_ms = turn_started_at.elapsed().as_millis() as u64`
     - 从本轮 `rounds` 提取 `command_count`（shell/cli/git 命令工具计数）、`tool_count`（总工具调用数）与最多 8 条 `steps_preview`（全部先经 `redact_quiet_preview()` 脱敏并截断 `<= 120` 字符）。
     - 从 `meta["wakeEventIds"]` / `meta["busDeliveryIds"]` / `meta["matterWakeEventIds"]` 自动推导 `trigger_kind` 与 `causal_mail_id`。
  2. 将 `quietSummary` 写入 `agent_turn` JSON 记录的顶层字段（完全增量兼容老读取端）。
  3. 保证 `dispose_activity()` 正常清除进行中活动状态，绝不补写空白 `agent_reply`。
  4. 当某轮静默执行**零工具调用且纯跳过**（例如重复唤醒去重），依然可记录 `command_count = 0, tool_count = 0`，前端分组器自动将其折叠进摘要轨而不单独占位刷屏。

### 3.2 `crates/peer-project-agent/src/quiet_feed/mod.rs`（新建独立纯只读投影模块）
模块化拆分，职责单一，无写副作用：
```text
crates/peer-project-agent/src/quiet_feed/
├── mod.rs            # QuietFeedProjector 入口、时间窗计算、4 源并归、feedVersion 计算
├── redaction.rs      # redact_quiet_preview()：脱敏 Bearer / sk-* / ghp_* / query token / 私钥片段
├── sources.rs        # 4 个只读 Adapter：from_turns / from_bot_bus / from_matters_and_sessions / from_event_waits
└── detail.rs         # read_quiet_item_detail()：作用域鉴权 + 64 KiB 上限详情装配
```

#### 时间窗计算与分页边界
设当前 `readConversation` 返回的可见消息页为 `messages[0..k]`：
- 若为**尾页**（`before.is_none()`）：
  - `window_start_ms` = `messages` 中最早一条消息的 `created_at_ms`（若页为空则取 `now - 7 days`；若 `has_more == false` 则下界放宽到 `0`，完整覆盖开篇事件）。
  - `window_end_ms` = `i64::MAX`（包含最后一条人类消息之后直到此刻的所有最新后台编排事件 + 全部 `armed` 活体 Wait）。
- 若为**历史翻页**（`before.is_some()`）：
  - `window_start_ms` = 本页最早一条消息的 `created_at_ms`（若 `has_more == false` 则为 `0`）。
  - `window_end_ms` = `before` 游标对应消息的 `created_at_ms`（严格半开区间 `[window_start_ms, window_end_ms)`，**数学上保证相邻两页的静默事件既不重叠也不遗漏**）。

#### 各权威存储的索引与查询上限
| 源 | 底层表 / 存储 | 索引保证 | 硬上限 | Fail-Open 行为 |
|---|---|---|---|---|
| `Turns` | `ConversationStore` 当前页窗口内的 `agent_turn`（已有内存切片，**零额外磁盘读**） | 直接复用 `read_conversation` 已读取的段 | 128 | 旧记录按 D6 推导，异常标记 Turns |
| `Bus` | `bot-bus.sqlite` (`bus_audit` JOIN `bus_messages` / `bus_deliveries`) | `CREATE INDEX IF NOT EXISTS audit_bot_at ON bus_audit(bot, at DESC, seq DESC)`（纯增量索引，零表结构破坏） | 128 | 锁/异常时标记 `degradedSources += Bus` |
| `Matters` | `matters.sqlite` (`matter_events` / `matters`) + `SessionSupervisor` 摘要 | 复用现有 `scope + updated_at` 索引 | 128 | 异常时标记 `degradedSources += Matters` |
| `Waits` | `matters.sqlite` (`event_waits`) | 复用现有 `scope + status` 索引；活跃 `armed` 上限 32，已终结窗口内上限 64 | 96 | 异常时标记 `degradedSources += Waits` |

> **关键性能保障**：`Turns` 直接复用同一 `readConversation` 调用已解码的段记录（零二次 I/O）；`Bus` / `Matters` / `Waits` 均为单次带 `LIMIT` 的索引点查，冷读 p95 目标 `< 8ms`，按 D7 实测。

相邻老页与新页若共用边界 b，则 [a,b) 与 [b,c) 交集为空，并集为 [a,c)。同毫秒事件全部归新页，页内再按四元组排序。该保证针对窗口划分。任一来源或整页达到保护限额而裁剪时必须标记 `truncated`，不得把裁剪或降级结果宣称为完整历史。合计预算包含活体行，尾页为活体行预留容量。`feedVersion` 覆盖条目、活体版本、截断与降级状态，恢复后不能沿用失效缓存。

### 3.3 安全边界

`redact_quiet_preview` 在落盘前和输出前分别处理 Authorization/Bearer、`sk-`、`ghp_`、API Key、Cookie、密码参数、URL query token 与私钥头及内容。先脱敏，再单行化和截断。无法安全展示时省略敏感内容。详情、提示与错误也不得回显原值。`traceRef` 只作受控引用。跨 Bot 的主题、正文、摘要、附注始终按 `UntrustedInterBotData` 输出纯文本，不解析 Markdown、HTML、实体链接或指令。

### 3.4 RPC 契约扩展（100% 向后兼容）

#### (1) `project.bot.readConversation`（增量可选参数）
- **新增请求字段**（仅 `view == "interactions"` 且 `matterId == null` 时生效）：
  - `includeQuietFeed?: boolean`（默认 `false`，老客户端/TUI 零感知变化）
  - `quietFeedVersion?: string`（配合增量刷新，若仅静默轨未变更则直接标记 `quietFeedStatus: "unchanged"`，省去序列化开销）
- **新增响应字段**（增量附加在顶层 JSON 对象，不改原有 `messages` / `sourceVersion` / `pendingInputs`）：
  - `quietFeed?: QuietFeedPage`
  - `quietFeedStatus?: "full" | "unchanged"`
- **绝对边界**：当 `matterId != null`（子任务 Matter 线程）或 `conversationId != mainAgentConversationId`（独立直聊支线）时，**不投影主 Bot 的全局静默编排轨**（避免把其他 Matter 的噪音串进子任务线程）。

#### (2) `project.bot.readQuietItemDetail`（新增统一只读钻取 RPC）
- **请求**：
  ```json
  {
    "workspaceId": "<ws>",
    "target": { "kind": "silent_turn", "turnId": "turn-xxx" }
  }
  ```
- **授权与边界**：
  - 严格校验 `workspaceId` 存在且激活，校验 `target` 归属于当前 `workspaceId`（跨 workspace 的 `turnId`/`matterId`/`waitId`/`deliveryId` 一律返回 `{ "ok": false, "code": "NOT_FOUND" }`，防止跨 Bot 信息越权泄露）。
  - 返回结构化、大小受控（`<= 64 KiB`）的 `QuietItemDetail`（分别对应 `silent_turn`、`cross_bot_mail`、`event_wait`、`matter`、`work_session`），所有文本字段已完成脱敏与截断。

<a id="d4"></a>

## D4 · 主 Bot 双通道静默编排准则与内联实体深链语法

### 4.1 `system_context.rs` — 主 Bot 静默编排提示词准则（`L1_AGENT` + `L5_TOOL_RULES`）
在 `crates/peer-project-agent/src/system_context.rs` 中固化清晰、克制、不僵化的「双通道发声纪律」：
1. **默认静默（输出纯 `NO_REPLY`）场景**：
   - 跨 Bot 协商/错峰通知/收到其他 Bot 的礼貌释放回执，且无需主人介入；
   - 刚派发子 Worker 或向在跑子 Worker 追加内部纠偏指令（当本轮是后台唤醒驱动而非用户直接追问时）；
   - 多步流水线中的中间子 PR 交付或中间构建收据（下一步还要继续推进，尚未到交付/拍板节点）；
   - 挂起外部 `event_wait`（CI / PR / Webhook / 定时守望）后等待唤醒。
2. **必须打破静默（输出可见人话回复）场景**：
   - 用户直接发来消息并期待确认/答案/进展；
   - 多步编排达到阶段里程碑或最终交付（例如所有子单合齐、本地签名真包与云端 CI 全绿）；
   - 遇到需要主人决策的 `needs-you` 拍板点、权限边界确认或重试耗尽后的真实阻塞；
   - 外部守望触发了主人关心的终态结果（CI 失败需拍板、PR 收到关键评审或全部检查通过待验收）。
3. **正文内联实体引用习惯**：
   - 在可见回复中提及具体任务（Matter）或守望（Wait）时，直接用 `[简洁任务标题](matter:<matterId>)` 或 `[Run 标题](wait:<waitId>)` 形式引用**当前上下文中真实存在的 ID**，绝不编造 ID，也不在回复末尾堆叠重复的机械状态列表。

| 同轮条件 | 默认处理 | 必须打破静默的例外 |
|---|---|---|
| 协商或派单 | 纯 `NO_REPLY` | 用户直接追问 |
| 中间交付或回执 | 继续推进 | 阶段完成、最终交付或需拍板 |
| 外部等待 | 登记后静默 | 关键终态或重试耗尽 |

可见回复条件优先。静默不替代原生审批、停止、授权或结果回执。

### 4.2 内联实体深链语法标准（`InlineEntityRef`）
允许在可见 `agent_reply` Markdown 中使用标准 Markdown 链接语法表达可点击站内实体：
```markdown
已完成 [PR #727 唤醒修复与状态投影](matter:matter-500)，正在持续守望 [CI Run 49441374869](wait:wait-49441374869)。
```
白名单 Scheme 严格限定为 4 种（正则：`^(matter|session|mail|wait):([A-Za-z0-9._-]{1,96})$`）：
| Scheme | 合法 ID 格式 | 点击行为 | 缺失/越权兜底 |
|---|---|---|---|
| `matter:<id>` | Matter ID 或 `#<number>` 规范化后的 ID | 打开右侧 `BotWorkPanel` 并聚焦 `MatterDetailView(id)` | 静默降级为无点击态普通文本或提示「该任务已归档」 |
| `session:<id>` | WorkSession ID | 调用 `onOpenWork(id)` 打开右侧任务会话视图 | 静默降级 / 提示「该执行会话不存在」 |
| `mail:<id>` | BotBus `deliveryId` 或 `messageId` | 打开右侧 `BotWorkPanel` 的 `QuietInspectorView(CrossBotMail)` | 提示「该协同信件已过期清理」 |
| `wait:<id>` | `EventWait.waitId` | 打开右侧 `BotWorkPanel` 的 `QuietInspectorView(EventWait)` | 提示「该守望记录不存在」 |

> 安全红线：严禁解析 `javascript:`、`data:`、`file:`（由现有 `parseLocalFileHref` 管辖）、`sidecar:` 或任何未在 4 项白名单内的自定义 Scheme；解析全部走结构化 `InlineMarkdown` 链接节点，不引入任何 `dangerouslySetInnerHTML`。

编号须先解析成真实 ID，裸 `#` 不通过正则。非法、缺少路由上下文或未授权的实体只显示普通文本，不转交系统外链。详情端复核消息、投递、会话及其组合归属，越权与不存在不可区分。

<a id="d5"></a>

## D5 · Desktop 纯函数连续聚合、活体守望钉选与 Frost v2 交互

### 5.1 精确模块拓扑（高内聚、低耦合、全纯函数可测）

```text
apps/desktop/renderer/src/
├── chat/components/markdown/
│   ├── EntityLinkContext.tsx            # [新增] 极简 Context：提供 allowlisted 实体深链回调（不耦合 project-agent）
│   └── InlineMarkdown.tsx               # [微创 +18 行] 链接分支优先检查 parseInlineEntityHref()
└── project-agent/
    ├── state/
    │   ├── quietFeedGrouping.ts         # [新增 · 纯函数] 归并 messages + quietItems + activeWaits → TimelineSegment[]
    │   ├── quietFeedGrouping.test.ts    # [新增] 单元测试 + 边界/翻页/突发风暴/配对属性测试
    │   ├── quietFeedInspectorState.ts   # [新增 · 纯函数] 钻取选中态、历史展开记忆 Map、无障碍焦点回返
    │   ├── botConversationState.ts      # [微创] BotChatMessage / ConversationRow 接入 QuietTimelineSegment
    │   └── useBotConversation.ts        # [微创] readConversation 传 includeQuietFeed:true + 事件合并防抖刷新
    ├── conversation/
    │   ├── QuietOrchestrationDigest.tsx # [新增] `N 条更新` 折叠/展开轨 + 3-Icon 叠簇 + 1px 纵轨 + 长轨中间折叠
    │   ├── SilentTurnRow.tsx            # [新增] 原版 20px 小猫 + `工作了 25s ∨` + 二级 `已运行 N 条命令 ✓`
    │   ├── QuietEventRow.tsx            # [新增] 统一 28px 单行事件（来信/派单/Worker回执/已终结守望），严格截断
    │   ├── LiveWaitRow.tsx              # [新增] 冷静静态圆点 + Provider SVG + `等待中 · 标题 · 截至 HH:MM`
    │   ├── QuietInspectorView.tsx       # [新增] 嵌入右侧 BotWorkPanel 的统一详情视图（含返回、外链与安全取消守望）
    │   ├── ReplyBubble.tsx              # [微创] 包裹 EntityLinkContext.Provider，将 matter:/session:/mail:/wait: 路由到右栏
    │   ├── BotMessageList.tsx           # [微创] 渲染 QuietTimelineSegment，兼容 useConversationWindow 窗口化
    │   └── BotWorkPanel.tsx             # [微创] 当存在 activeQuietInspect 时平滑切入 QuietInspectorView
    └── styles/
        └── quiet-orchestration-rail.css # [新增] 100% 语义 Token、零硬编码蓝焦点、零套框、双主题 >= 4.5:1
```

### 5.2 连续静默聚合算法（`state/quietFeedGrouping.ts` · 确定性状态机）

输入：`visibleMessages: BotChatMessage[]`、`quietItems: QuietTimelineItem[]`、`activeWaits: LiveWaitItem[]`、`hasMoreHistory: boolean`。
输出：`TimelineSegment[]`，包含四类不可变段：
- `{ kind: 'message', message }`（人类提问 / 可见回复 / 阻塞审批卡）
- `{ kind: 'standalone_mail_turn_pair', mail, silentTurn? }`（开篇因果触发对）
- `{ kind: 'quiet_digest', digestId, items, latestHeadline, iconCluster, count, isTail, defaultExpanded: false }`
- `{ kind: 'pinned_live_waits', waits, anchorDigestId? }`

#### 核心分组规则（精确边界，杜绝视觉碎片化）
1. **稳定归并**：将 `visibleMessages`（含时间分割线）与 `quietItems` 按 `QuietFeedSortKey` 做稳定归并排序，切分为若干个夹在两条可见消息之间的**静默区间（Quiet Run）**。
2. **因果配对提取（Lead Pair Rule）**：
   - 若某静默区间以 **1 条入站 `cross_bot_mail`** 开头，且紧随其后的第 2 条恰好是引用该信件（`causalMailId == mail.messageId`）的 `silent_turn`：
     - 将这两条提炼为清晰可读的开篇对：**单行来信** (`落潮 【本机静载窗口协调】... >`) + **单行静默轮** (`[小猫] 工作了 25s ∨`)；
     - 区间内剩余事件若 `>= 2` 条，聚合为紧随其后的 `QuietOrchestrationDigest`（`N 条更新`）；若剩余恰好 `1` 条，也按单行紧凑事件（无须包一层“1 条更新”的冗余头）展示。
   - 若某静默区间**不是**以入站信件开头：
     - 仅含 `1` 条 `silent_turn` → 直接渲染 `SilentTurnRow`；
     - 含 `>= 2` 条任意后台事件 → 聚合为 1 个 `QuietOrchestrationDigest`（`N 条更新`）。
3. **稳定 `digestId` 生成**：
   - `digest:<firstItemId>`，即 `digestId = "digest:" + firstItem.id`（而非基于数组下标或末尾 item ID）。
   - 当尾区间从 `3 条更新` 实时增长到 `10 条更新` 时，`firstItem.id` 恒定不变。因此用户的手动展开/收起状态 `expandedMap.get(digestId)` 100% 稳定保留，绝不会因为新来一条回执就突然自动合上或弹开。
4. **3-Icon 叠簇选型算法（`pickIconCluster(items)`）**：
   - 按倒序扫描 `items`，提取去重后的前 3 个最具辨识度的视觉符号：
     - 派单 (`worker_handoff`) → 纸飞机 `send` SVG
     - 异构引擎回执 (`worker_status` / `worker_delivery`) → 对应真实官方品牌 SVG（`codex` / `claude` / `antigravity` / `peer` 猫猫剪影 / `acp`）
     - 跨 Bot 邮件 (`cross_bot_mail`) → 对方 Bot 真实 `14px` `BotAvatar`
     - 外部守望 (`event_wait_*`) → Provider SVG（`github` / `webhook` / `clock` / `terminal`）
   - 数量在 `1..3` 个之间，按「派单 → 引擎/Bot → 守望」固定审美顺序排列，零外圈底框。
5. **活体 Wait 钉选与无缝归档**：
   - 所有 `status === "armed"` 的 `activeWaits`：
     - 当尾部 `QuietOrchestrationDigest` 处于**展开态**时，Live Wait 直接作为纵轨末尾的活体行参与统一对齐；
     - 当尾部 `QuietOrchestrationDigest` 处于**收起态**（或尚无聚合轨）时，Live Wait **自动钉选在摘要头下方**，保持一眼可见。
   - 一旦 Wait 在后端变为 `fired` / `expired` / `cancelled` / `failed`：它自动从 `activeWaits` 消失，并以 `event_wait_settled` 形态落入 `quietItems` 归档进时间轨，零残留幽灵行。
6. **超长突发轨分段保护（Burst Protection）**：
   - 单条展开的 `QuietOrchestrationDigest` 若 `items.length > 30`：默认渲染「首 3 条 + 中间可点折叠条 `展开中间 N 条记录` + 最新 20 条」，以 200 条回执下展开达到 60fps 为目标。
7. **历史翻页边界无撕裂**：
   - 因为后端按 `[window_start_ms, window_end_ms)` 半开区间返回 `quietItems`，前端 `mergeConversationPage` 将新翻出的老页 `quietItems` 与既有 `quietItems` 按 `item.id` 做 `Map` 去重并重跑 `groupQuietTimeline()`，跨页边界处的连续静默区间自动无缝合流为同一条 `QuietOrchestrationDigest`。

### 5.3 交互细节、视觉规格与无障碍标准（100% 对齐 Frost v2）

#### (1) 像素与 Token 规格表（Paper / Obsidian 双主题）
| 元素 | 精确尺寸与间距 | Paper（浅色）Token | Obsidian（深色）Token | 禁止项 |
|---|---|---|---|---|
| **单行高度** (`QuietEventRow` / `LiveWaitRow` / `DigestHeader`) | `min-height: 28px`, `padding: 3px 6px`, `gap: 8px`, `border-radius: 7px` | Hover: `var(--control-fill)` (`rgba(15,23,42,0.04)`)；Selected: `var(--surface-selected)` | Hover: `rgba(255,255,255,0.05)`；Selected: `rgba(255,255,255,0.08)` | 严禁默认静态边框（无框无底色） |
| **1px 纵轨线** | `margin-left: 11px`, `padding-left: 14px`, `border-left: 1px solid var(--border-subtle)` | `rgba(15,23,42,0.09)` | `rgba(255,255,255,0.10)` | 严禁粗线、虚线或卡片包裹 |
| **静默轮小猫与文案** | `BotAvatar` `20px` + `工作了 25s` (`12.5px`, `500`) + `12px` chevron；二级 `已运行 2 条命令 ✓` (`12px`, `var(--text-secondary)`) | 主文 `#18181b` / 次文 `#52525b`（对比度 `>= 7.0:1`） | 主文 `#f4f4f5` / 次文 `#a1a1aa`（对比度 `>= 6.5:1`） | 严禁空内容气泡、严禁伪 `0ms` |
| **聚合轨标题行** | `[14px × 1..3 icons]` + **`10 条更新`** (`12.5px`, `600`) + `最新一条单行摘要` (`12.5px`, `var(--text-secondary)`, `ellipsis`) + 末尾 `12px` chevron | 标题 `#18181b` / 摘要 `#52525b` | 标题 `#f4f4f5` / 摘要 `#a1a1aa` | 严禁给数字套彩色徽章/胶囊框 |
| **活体 Wait 行** | `6px` 静态圆点（无闪烁动画。）+ `14px` Provider SVG + **`等待中`** + `· Run 49441374869 · 截至 12:00` (`tabular-nums`) + `>` | 圆点 `#b45309`（暖琥珀，对比度达标） | 圆点 `#f59e0b` | 严禁脉冲动画、转圈 Spinner、蓝色光标 |
| **正文内联实体深链** | 跟随正文 `14px`，仅文本色区分，Hover 显示 `1px` 下划线（`text-underline-offset: 3px`） | `#1d4ed8`（Paper 对比度 `6.7:1`） | `#7ab3ff`（Obsidian 对比度 `7.8:1`） | 严禁加胶囊边框/底色块 |
| **键盘焦点环** | `:focus-visible { outline: 1.5px solid var(--focus-ring-neutral); outline-offset: 1px; }` | 石墨灰 `rgba(24,24,27,0.42)` | 柔白 `rgba(244,244,245,0.48)` | **绝对零蓝色焦点环**（`pnpm ui:check` 严卡） |

#### (2) 交互行为与微体验矩阵
- **二级渐进披露（`SilentTurnRow`）**：
  - Level 0（默认）：`[小猫] 工作了 25s ∨`
  - Level 1（点击展开）：下方显示单行轻量摘要 `[terminal icon] 已运行 2 条命令 ✓`（或 `已完成 3 项检查 ✓`）+ 末尾 `查看明细 >`
  - Level 2（点击 `已运行 2 条命令` 或 `>`）：在右侧 `BotWorkPanel` 滑入 `QuietInspectorView` 展示脱敏后的命令/工具时间序清单与触发来源，不把主会话撑成瀑布流。
- **单行严苛截断 + 原生 Title 兜底**：
  - 所有 `QuietEventRow` 强制单行 `flex-nowrap`；标题区 `flex: 0 1 auto; min-width: 0; truncate`，附注区 `flex: 1 1 0; min-width: 0; truncate`，右箭头 `flex: none` 永不被挤出；鼠标悬停 `title` 提供完整无截断纯文本。
- **零滚动跳动（Scroll Stability）**：
  - 展开/收起聚合轨或静默轮前调用与 `DirectProcess` 相同的 `beforeProcessToggle()` 锚点锁定回调，确保阅读老消息时展开折叠绝不把视口弹飞。
- **右侧 `BotWorkPanel` 钻取闭环（`QuietInspectorView`）**：
  - 点击任意时间轨行或正文内联深链：
    - 若右侧 `BotWorkPanel` 当前折叠 → 自动平滑打开右浮卡并聚焦对应详情；
    - 若已打开 → 直接切换详情视图，顶部提供 `← 工作现场` 返回列表；
    - 针对不同实体提供精准克制的操作：
      - `CrossBotMail`：展示已校验发件 Bot（原版猫猫）、主题、纯文本正文、关联号、投递回执状态；
      - `SilentTurn`：展示触发来源、耗时、脱敏步骤列表、关联 `traceRef`；
      - `EventWait`：展示守望类型/规则、创建时间、截止倒计时、白名单外链（如「在 GitHub 查看 Run ↗」）、以及需要确认的「取消守望」按钮（调用现有 `event_wait.cancel` RPC）；
      - `Matter` / `WorkSession`：无缝复用现有 `MatterDetailView` / 任务会话视图，不重复实现。
- **完整键盘无障碍**：
  - 聚合轨内支持 `Tab` / `ArrowUp` / `ArrowDown` 穿梭，`Enter`/`Space` 展开或打开右栏详情，`Escape` 关闭右栏详情并将焦点准确归还给原触发行。

未匹配因果对的来信照普通区间处理，单项直接呈现，多项合并。单项沿用紧凑行，不强造配对。无截止时间时省略截止文案。用户主动钻取才移动焦点，后台更新保持草稿、阅读锚点和选择。使用共享 SVG、Frost 语义 Token 和可中断过渡，遵循减少动效设置。表中文字旁的箭头和勾仅示意图标位置，颜色为视觉校对值。

<a id="d6"></a>

## D6 · 跨端演进与向后兼容

| 场景 | 处理策略 |
|---|---|
| **老用户 66,668 节点 / 2,000+ 消息巨型历史仓** | `QuietFeedProjector` 仅扫描当前分页 50 条可见消息对应的时间窗 + `LIMIT 128/源`，零全表扫描；与 ADR 161 分段读取与内存上限完全兼容。 |
| **冷启动 / 低磁盘空间 / 索引重建中** | `bot-bus.sqlite` 或 `matters.sqlite` 任一短暂不可用时按源 Fail-Open，主聊正文零延迟首屏呈现；后台恢复后经事件通知自动补齐静默轨。 |
| **高频突发事件风暴（2 秒内 50 条回执）** | 前端推送监听做 `150ms` 节流合并；同一静默区间内 50 条事件收口为 1 条 `50 条更新` 聚合轨（展开时自动启用 `首3 + 折叠中间 + 尾20` 分段渲染）。 |
| **历史无 `quietSummary` 的旧 `agent_turn`** | 后端向后兼容推导：若旧 `agent_turn` 的 `meta.replyCommittedId == "silent"` 但无 `quietSummary`，从已有 `rounds` 轻量推导只读摘要（无时长则显示「已静默处理」而非假 `0ms`）。 |
| **应用崩溃/强杀重启后恢复** | 权威源均已事务持久化（SQLite WAL / JSONL 原子落盘），重启后 `readConversation(includeQuietFeed: true)` 直接重建 与权威记录一致的静默轨与活体 `armed` 守望行。 |
| **跨 Bot 恶意文本 / 密钥泄漏防护** | `BotBus` 全字段强制纯文本（不进 `MarkdownMessage`）；`QuietTurnSummary` 落盘前和输出前双重过 `redact_quiet_preview`；内联深链白名单 + `workspaceId` 强鉴权。 |
| **Native iOS / Android & TUI 演进** | 协议定义于 `peer-protocol`、投影逻辑在 `peer-project-agent`、`readConversation` 统一出数；后续 `peer-client-core`（UniFFI）与 `peer-tui` 仅需加一层薄 UI 渲染即可直接享有完全一致的静默编排时间轨。 |

<a id="d7"></a>

## D7 · 分波次施工与发版验收门禁

严格遵循「小步原子 PR + 本地 L0 严验 + 零冲突串行/并行合入 `PeerAgent/rc-55-train` + 末班统一 Round 43 真包与三端全量 CI」：

### Wave 0：`Peer-Knowledge` 正式决策落盘（1 个独立 PR）
- **仓库/分支**：`ly-ccx/Peer-Knowledge` → `main`
- **交付物**：
  - 落盘正式 Accepted `knowledge/decisions/162-quiet-orchestration-rail-silent-turns-and-inline-entity-links.md` 并更新 ADR 索引；
- **验收门禁**：知识仓索引校验与 Markdown 链接检查全绿。

### Wave 1：标准协议 + Rust Core 静默轮与只读聚合投影（`Peer-Agent` 第一单）
- **核心改动**：
  1. `crates/peer-protocol/src/quiet_feed.rs` + `packages/protocol/src/quiet-feed.ts` + `packages/protocol/contracts/native-cli/quiet-feed.json`（双端黄金契约锁死）；
  2. `crates/peer-store/src/bot_bus_store.rs`（新增 `CREATE INDEX IF NOT EXISTS audit_bot_at` 与时间窗只读查询 `list_bot_window_events`）；
  3. `crates/peer-project-agent/src/runner.rs`（`NO_REPLY` 静默轮写入脱敏 `QuietTurnSummary` + `causalMailId`）；
  4. `crates/peer-project-agent/src/quiet_feed/`（`QuietFeedProjector`、`redaction.rs`、`sources.rs`、`detail.rs`）；
  5. `crates/peer-core-rpc/src/project_bot_read.rs`（`readConversation` 增量 `includeQuietFeed` + 新增 `project.bot.readQuietItemDetail`）；
  6. `crates/peer-project-agent/src/system_context.rs`（固化双通道静默编排准则与内联实体深链规范）。
- **L0 验收清单**：
  - `cargo fmt --check` + `cargo clippy --workspace --all-targets -- -D warnings`；
  - `peer-protocol` / `peer-store` / `peer-project-agent` / `peer-core-rpc` 全量单测与新增集成测试：
    - 12 种 `NO_REPLY` + `QuietTurnSummary` 落盘与旧记录兼容；
    - 四源全序、分页半开区间无重无漏、Fail-Open 单源损坏降级；
    - 密钥脱敏 10+ 样本（Bearer / `sk-` / `ghp_` / URL query / 私钥头）；
    - 跨 workspace 越权钻取拒绝（`NOT_FOUND`）；
    - 合成 66,668 节点旧仓窗口投影延迟 `< 15ms` 基准验证；
  - `packages/protocol` Vitest 黄金契约测试 + `pnpm ipc:check` + `pnpm architecture:check`。

### Wave 2：Desktop 纯函数分组引擎 + Frost v2 静默轨组件 + 内联深链 + 右栏钻取（`Peer-Agent` 第二单）
- **核心改动**：
  1. `apps/desktop/main` IPC 透传 + `renderer/src/clientApi.ts` 接入 `includeQuietFeed` 与 `projectBotReadQuietItemDetail`；
  2. `state/quietFeedGrouping.ts` + `state/quietFeedInspectorState.ts` + 完整单元测试与属性测试（因果配对、折叠稳定性、Live Wait 钉选与归档、30+ 突发分段、翻页合流）；
  3. `chat/components/markdown/EntityLinkContext.tsx` + `InlineMarkdown.tsx`（4 种白名单 Scheme 深链 + 越权/非法降级测试）；
  4. 5 个 Frost v2 组件 + `quiet-orchestration-rail.css`（1:1 像素还原定稿设计稿）+ `BotWorkPanel.tsx` 接入 `QuietInspectorView`；
  5. `useBotConversation.ts` 零轮询事件订阅（`150ms` 合并防抖 + `feedVersion` 条件短路）；
  6. i18n 中英双语词条补全（`packages/i18n`）。
- **L0 与视觉像素级验收清单**：
  - `pnpm ui:check`（0 豁免：零蓝焦点、零套框、零 Unicode 图标、双主题对比度门禁）；
  - `pnpm architecture:check` + `pnpm check:packaged-main` + Desktop Vitest 全绿；
  - **隐藏无焦点 Electron 双主题 1:1 实拍验收（6 张全覆盖截图）**：
    - Paper + Obsidian × 场景 A（展开态 `10 条更新` + 静默轮 + 活体 Wait 行 + 右栏钻取）
    - Paper + Obsidian × 场景 B（收起态 `10 条更新` + 钉选在摘要头下的活体 Wait 行）
    - Paper + Obsidian × 场景 C（Wait 触发归档 + 打破静默回复 + 可点击内联 `matter:` 深链 + 右栏打开 Matter 详情）
  - 量化 DOM 断言：零 `0ms`、零脉冲光标、单行零溢出、无蓝色焦点环。

### Wave 3：端到端真机闭环 + Round 43 签名真包 + 4/4 云端全量 CI（`Peer-Agent` 最终汇总）
- **核心验证**：
  1. 新增 1 条端到端真实 Core 集成用例：模拟「跨 Bot 来信 → 主 Bot 静默轮 `NO_REPLY` → 派单子 Worker 并收回执 → 挂起 `event_wait` → Wait 触发 → 主 Bot 打破静默输出带内联 `matter:` 深链的总结回复」，验证 `readConversation(includeQuietFeed: true)` 全链路状态流转与重启后一致性；
  2. 在 `pompano` 热构建 **Round 43** 精确树 macOS arm64 Developer ID 签名真包（6/6 验签 + 318×3 清单 + `app.asar` 新特征验证 + Core 8/8 + PTY 6/6 + ADR 161 + 隐藏冷启 3/3）；
  3. 同步触发并守望 `PR #592` 四项云端全量 CI（3-OS L2 CI + Android + iOS + Mobile native libraries）4/4 全绿；
  4. 交付主人实机 UAT，获主人最终拍板后再合入 `PeerAgent/dev/0.1.0` 并正式发布 **`v0.1.0-rc.55`**。

各代码子 PR 按影响范围补齐编译、零 `unsafe`、定向冒烟、架构与 UI 检查。Wave 2 同步体验矩阵与改造任务，六图绑定隔离数据、精确树、DOM 与计算样式证据。Wave 3 仍须按[发版流程](../../playbook/release-process.md)完成标准视觉验收、三端 L2、五道真包门禁和主人本地精确树验收。只有主人对该树明确回复「测试通过」或「批准发布」后才允许合流与打附注 tag。树变更须重新验证。

<a id="item-523-quiet-rail"></a>

## 2026-12-15 · Item #523 · 活动直连 Handoff 尾会话的静默轨归属与失败收尾去重契约

- **D3 查询资格。** 前后端统一按宿主 `runtime_binding::resolve_active_direct_conversation_id` 的解析结果和同 Bot 直连归属判定。主聊查询目标可为空、根会话 `agentConversationId`，或当前活动直连 handoff 尾会话。尾会话须同时满足目标等于 `activeConversationId` 且 `directConversationRoot == agentConversationId`。仅同根不足以取得资格。
- **D3 隔离与 D5 换代。** 历史非活跃 sibling 会话、Matter 线程、跨 Bot 会话及 detached 视图一律不得读取或展示工作区聚合静默轨。活动主聊发生 handoff 时，前端取消旧订阅，清除旧 `feedVersion` 和旧轨条目，按新会话重新订阅并加载，丢弃旧代迟到响应。
- **D3 来源与 D5 分组。** Matter 来源可依据已验证归属和结果代次的 `finalization` 引用生成核验失败收尾深链。主聊已有[同代结果回执](159-matter-first-collaboration-bus-and-file-backed-handoff.md#item-523-receipt)时，`groupQuietTimeline()` 在分组层去掉重复收尾展示，保留主聊回执和底层事件。静默轨不代替主聊送达凭据。
