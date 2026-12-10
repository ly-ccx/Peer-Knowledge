# ADR 150 · 可插拔多 Runtime、外部 CLI / ACP Harness 与四层统一用量监控

> **2026-12-06 修订。** 项目主人于 Item #188（`e2889`）批准在 `v0.1.0-rc.53` 落地 Codex CLI 真实直聊。D1/D2 明确 Unix 实用进程树收容、审批桥及沙箱准入。D7 的回收与隔离门按相同作用域执行。

> **2026-12-05 修订。** [ADR 152 D2](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md#d2--默认按实际进展持续执行) 修订 D1 与 R01–R06，移除强制准入中的每轮采样硬上限 `pre_dispatch_round_limit`。Harness 统一接入停滞检测、实时 Stop、进程树收容、审批回调及真实用量归因。[ADR 152 D1](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md#d1--退役全局-evidence-账本) 将执行和产物核验来源下沉到当前会话、Plan/Matter。

创建时间：2026-12-03

最后更新：2026-12-10（Item #327 修订 D3/D5：废除对话级引擎强锁定与手动「交接上下文」拆分只读新线程，对齐 ADR 154 的原地无缝切换与后台静默上下文续接，保留单 Worker Run 冻结、新对话默认引擎与安全隔离红线。前次 2026-12-08 ADR 159、2026-12-07 Item #218）

状态：Accepted。项目主人于 Item #156（`e2150`）与 Item #157（`e2152`）批准方案及优先级。ADR 146–149 随 `v0.1.0-rc.51` 收尾发版后，`v0.1.0-rc.52` 优先交付 Phase R1。代码实施、数据恢复、实机互操作与发布验收随各自代码候选登记。

级别：A。涉及回合驱动、权限、子进程、持久绑定、账本与双宿主协议。

演进 [ADR 135 §4](135-editorial-cat-avatars-inline-worker-stream-and-pluggable-cli-executors.md) 的执行器边界，补齐 [ADR 76](76-peer-acp-agent.md) 的 ACP Client 对称角色。计量承接 [ADR 25](25-runtime-usage-ledger.md) 与 [ADR 142](142-channel-local-monthly-spend-budget-and-isolated-sync.md)。内核、记忆、工作树与授权分别依 [ADR 133 双宿主终局](133-unified-rust-core-and-dual-host-architecture.md)、[ADR 140](140-bot-layered-readable-memory-and-long-term-governance.md)、[ADR 144](144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md)、[ADR 145](145-main-bot-full-tool-parity-and-autonomous-delegation.md)。全局 Bot、Matter、同事工作台与浏览器依 [ADR 146](146-builtin-global-peer-bot-and-cross-project-concierge.md)、[ADR 147](147-unified-matter-dossier-default-intake-and-verified-closure.md)、[ADR 148](148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md)、[ADR 149](149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md)。

## 背景与现网源码基线

Peer-Agent 审计基线为 `PeerAgent/rc-51-train @ 694b1e4d6554d0edbe4fb8d9e31c84919947bb37`。ADR 135 Phase 1 的头像、执行器图标与调用点已经存在。原 Phase 2–4 的外部引擎调度尚未接入生产路径。此时 Bot 直聊与 Worker episode 由不同循环驱动，Matter 复用 Worker，群聊与 Routine 经 Host 准入。档案保存角色模型策略，图标可识别外部 kind，二者尚无持久绑定。

生产账本是带事务意图、去重与会话 lifetime 结算的 JSONL。已有输入、输出与缓存 token，缺少引擎、Bot、Matter、账号的显式归属。Rust 按尾窗统计，Desktop 仍有 JS 聚合回退。Rust 的 ChatGPT/Grok 订阅快照取单个窗口，Electron 另行编排配额、多厂商适配器和本地预算。Native CLI 的 `Command::Usage(message)` 是语法提示，TUI 可独立刷新单窗口。文末锚点给出这些入口。

同次本机审计只在隔离配置下执行版本与帮助探针。`codex-cli 0.173.0` 公开 experimental `app-server`、默认 stdio 和显式 `--stdio`，另有 `exec --json`。`opencode v2.4.4` 公开 `opencode acp`；软件版本不能推导 ACP wire 版本。审计未找到 `claude`，Gemini/Copilot/Goose/DSH 也无已验证 CLI 握手。本次记录没有真实推理、账户查询或协议回调实测。

## D1 · Peer 控制面与已准入回合的驱动边界

Peer Rust Core 永远是 Control Plane。Project Host / Supervisor 持有 Workspace、会话、Run、lease、Worktree、Resource Claim、CancellationToken、ApprovalStore、Verifier 及所属会话和 Plan/Matter 的宿主结算记录。Memory 提交与撤销、Matter 关单、Group 发言权、Routine 调度、Pages/Vault 对象与策略都由各自既有 Core 所有者控制。外部引擎只驱动获准回合，报告结构化观察和候选交付。全局 Peer 仍受跨项目只读及代建逐次审批约束。ADR 140 的原生 Worker 快照不自动交给外部 CLI；外部动作只能消费宿主明确投影的上下文，撤权后停止交付。内置 `kind: "peer"` 为默认，保有原生多模型自由路由、完整 Vault 规则、Browser Use 2.0，以及后续获准的 Computer Use 深度集成。

| 新 Rust 零 `unsafe` 的 `HarnessRuntime` 位于何处 | 宿主在驱动调用前后承担的工作 |
|---|---|
| Bot 直聊。Host 准入并进入 `ProjectAgentRunner::run_turn_with_verifier`，准备 direct-turn 工具宿主后选择驱动 | 消息、上下文、权限投影、唤醒、预算、恢复点和结算归 Host。群聊按 speaker 依次进入此处。Bot Routine 带 capability ceiling、Page revision 与 quiet 策略，群 Routine 仍按 speaker 准入。 |
| Worker episode。Supervisor 冻结契约并重验 lease、并发与资源，Worker 宿主成功取得 checkout claim 后选择驱动 | Matter 派发和子 Worker 共用此链。清理、独立核验、宿主工具与产物结算、终态转移在驱动返回后完成。Native Bot shell 与 RPC 使用相同 Host 入口。 |
| 旧计划恢复 | 已有 `coordinationBinding` 按原冻结模型和 `native_exec::execute_plan` 恢复。Verifier 保有独立角色选择与只读验收会话，Worker 改绑不会更换核验驱动。 |

契约接收冻结的 run/turn/attempt、工作目录与作用域、能力上限、宿主动作/审批端口、预算和取消令牌。输出有界增量、结构化工具请求、用量、候选结果和有类型的退出原因。进展通知不能提交终态。装配先解析实际绑定，仅为需要原生模型的角色加载 `NativeModel`；未配置 Peer 推理渠道也能进入已准入的外部驱动。

每个实例按二进制版本、协议与探针公布 `RuntimeCapabilities`。包括 `supports_direct_chat`、`supports_persistent_thread`、`supports_mid_turn_steer`、`supports_approval_bridge`（原生回调／受管沙箱映射／只读）、`supports_mcp_passthrough`、`supports_browser_native` 和 `quota_source`（订阅窗口／API 账本／日志／组合）。模型、强度、恢复与取消能力一并返回。直聊要求支持直聊及连续会话。按角色、运行时实测能力、当前授权和实际作用域取交集；无法落实硬预算或隔离的组合带原因禁用。

**现行运行时准入。** Peer、Codex CLI、Claude Code 和后续 Harness 无须实现 `pre_dispatch_round_limit` 或其他按轮数截断的钩子。宿主以可观察的真实结果驱动统一停滞策略，并通过适配器落实实时 Stop、进程树收容、权限审批回调与真实用量归因。能力无法证明安全覆盖时按实际作用域禁用并给出原因。R1 在 rc.53 的平台收容与 Codex CLI 直聊按本篇 D2 增补执行。见 [ADR 152 D2](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md#d2--默认按实际进展持续执行) 与 [2026-12-06 修订](#2026-12-06--unix-实用收容准入与-codex-cli-直聊执行边界)。

## D2 · 三类驱动与执行、审批及凭据所有权

| 驱动 | 协议与准入 |
|---|---|
| 内置 Peer Harness | 复用两个原生循环及原生工具、模型与证据链。外部 CLI 缺失时仍可独立运行。 |
| 原生协议 · Codex（R1） | 首选 `codex app-server --stdio` 持久 JSON-RPC 2.0。对照实际版本 schema 核对 thread/start、turn/start、steer、interrupt、审批、item 与 rate-limit 事件。仅探针确认旧版缺此入口时允许 `codex exec --json`，只启用已证能力，缺双向审批时禁用依赖回调的写动作。已派发回合断连或效果未知时保留原 attempt。 |
| 原生协议 · Claude Code（R1） | 双向 `stream-json` 与可恢复 session，私有 `PreToolUse` 回调从 Claude 经本次执行的 helper 回 Core。R1 须实测具体版本、输入/输出格式、是否需 `-p` / `--verbose`、resume、settings 与 permission mode 的实际 flag，以及 Hook 注册、输入、阻塞、拒绝和超时载荷。写能力逐工具核实。已有 Peer → 用户 Hook 的方向、退出码及 fail-open 策略不能给此桥授权。 |
| 通用 ACP Client（R2） | 以 `initialize` 协商为起点。目标 v2，仅对端明确版本不兼容且共同支持 v1 时回落。未知错误、认证失败或已执行的 prompt 禁止降级重放。依实测能力 new/load session、prompt、消费 update 与 diff、回答本次 `session/request_permission` 的 optionId、通知 cancel。复用已有有界 stdio 与错误语义，Client 持有对端请求关联、超时和断连清理。OpenCode、Gemini CLI、Copilot CLI、Goose、DSH 等按产品实例分别准入。 |
| 可选只读 PTY（R3） | 脱敏、限量观察诊断流。禁止发送按键、模拟批准或从屏幕文案推断执行成功。 |

Catalog 从获准 PATH 探测本机版本。用户选择安装时，从受信 ACP Registry 取得固定版本及 SHA-256，校验来源、包摘要、路径和解包边界后原子发布到 `<data_home>/runtimes/<id>/<version>/`。哈希不符或包不完整即拒绝激活，保留上次可用版本。安装权、登录态、握手成功与工具执行权各有独立回执。

**受管写入。** 直聊、群和 Routine 的现有目录不足以准入外部写操作。R1 Codex CLI 直聊的受控执行范围见本节增补。涉及代码仓多步自主改造和隔离验证时，转交受管 Worker，或由等效宿主完成同样的隔离准入。先按 ADR 144 核对仓库、基线和独立 Worktree，取得写范围 Claim，再以受控工具代理或可验证的沙箱限制路径、命令、网络和扩展。仅设置 cwd 不构成隔离。按 LocalAccessLevel 映射最小权限；严禁透传绕过审批或跳过沙箱的标志。无法证明拦截覆盖的动作禁用。

**审批与效果。** 每次调用沿 Provider → Manifest → Projection → Tool Call → PermissionGrant → 宿主执行结算。私有桥限当前进程、run、attempt、lease、scope、参数摘要和一次性请求 ID。三按钮沿 ADR 148 的 `allow_once`、合资格的 `allow_always`、`deny`。重放、过期、改参、超时、断连或撤权一律关闭准入。每个动作只有一个执行 owner：Peer 代理执行，或受约束的 CLI 在许可后执行。后一路须可独立确认效果，严禁两边各执行一次。反向 Peer CLI Skill / MCP 仅能提交已投影的进展、提问、产物引用或受管动作请求。

**凭据与回收。** BYOS 由 CLI 自行使用本机登录态。Peer 不读、复制或转发其 OAuth token、Cookie；子进程按环境允许清单启动，零无关 Peer Vault 密钥。先登记受管进程再开放会话。正常退出、取消、超时、断管或宿主崩溃时撤销待审请求，先协作中断，再按有界宽限执行平台进程树回收，R1 的收容范围见本节增补。恢复时复核真实停稳再释放 Claim；效果未知按原身份保全。受管写 Run 必经独立 Verifier，以实际 worktree diff、测试、产物和所属会话、Plan/Matter 的宿主权威引用核验。缺核验器则阻塞，退出码和模型自述都不能关单。

### 2026-12-06 · Unix 实用收容准入与 Codex CLI 直聊执行边界

**三端 CLI 发现与启动。** Rust Core 是 macOS、Linux、Windows 的唯一 CLI 解析所有者，按受信继承 `PATH`、确定性静态安装目录、Unix 上有界且短超时的登录 Shell 补充的顺序解析 `ResolvedLaunch`。版本、握手及 schema 探测复用解析结果，`ManagedCli` 将受检有序 `PATH` 透传给子进程。此路径解决 macOS Finder 和 Linux Desktop Entry 的极简 `PATH` 导致 npm/nvm 包装器 `#!/usr/bin/env node` 无法启动的问题。检测使用临时隔离的 `HOME`，零凭据读取。生产回合依最小环境白名单继承宿主 `HOME`、已配置的 `CODEX_HOME` 和获准代理变量，零无关 Peer Vault 密钥。CLI 发现和受管启动 `PATH` 已随 [Peer-Agent PR #528](https://github.com/ly-ccx/Peer-Agent/pull/528) 落地。

**R1 / rc.53 平台收容。** macOS 的非特权进程没有等同于 Windows Job Object 的内核强制终止原语。本机 macOS 27.2.1 实测记录了 `setsid + double-fork + env -i` 的边界，逃逸后代在清理前被 PID 1 接管，环境标记已丢失。R1 在 macOS/Linux 的准入采用协作中断（Codex 为 `turn/interrupt`）、终止独立进程组（`-pgid`）、按唯一 `PEER_RUNTIME_CONTAINMENT_ID` 标记扫尾及按祖先树递归回收。候选须实测自发出 Cancel 起 `<= 500 ms` 内主进程、普通子进程和经 `setsid` 脱组但仍带标记的孙进程全部停稳。此标准至少达到 Peer 原生 Shell 的实用收容基线，并显式覆盖带标记脱组后代。对抗性清空环境并脱离祖先树的内核强制容器归后续 OS 级执行沙箱（Item #158）专项；R1 的 Codex CLI 按本段实用收容标准准入。Windows 继续使用 Job Object（`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`）。

**R1 / rc.53 Codex CLI 直聊准入。** 具体版本通过版本检查、App Server 协议握手、`model/list` 与 schema 校验，以及对应平台的收容验证后，Core 返回 `admitted: true`。Bot 直聊和 Bot 默认绑定可使用该实例运行真实对话回合，并执行以下约束。

1. 按 `BotAccessPolicy` 映射最小权限沙箱与审批策略。`readonly` 强制锁定 `sandbox: "read-only"`；`workspace_write` 和 `full_access` 按授权档位映射沙箱，并显式使用 `approvalPolicy: "on-request"` 和 `approvalsReviewer: "user"`。严禁透传绕过审批或跳过沙箱的标志。
2. 所有服务端发起的命令执行与文件修改审批均经 Peer 既有三按钮审批桥交用户决定。超时、取消或断连默认拒绝。
3. 涉及代码仓多步自主改造和隔离验证的受管写入按 [ADR 144](144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md) 交由受管 Worker，使用独立 Worktree、写范围 Claim 和独立 Verifier。
4. 每轮通过 `thread/start` 或 `thread/resume` 保持对话连续。仅在上游明确报告 rollout 缺失时安全重建线程，沿原 attempt 保全已派发回合的未知效果。真实 token 用量写入统一 `UsageLedger`，归属 `codex` runtime，费用采用 [ADR 153](153-unified-model-pricing-catalog-and-ledger.md) 的订阅制参考计价。

`Claude Code` 与通用 `ACP Client` 在完成各自协议驱动及收容核验前均返回 `admitted: false`。

## D3 · BotProfile.runtimeBinding 与 Run 冻结身份

Rust 与 TS 的 `BotProfile.runtimeBinding` 为可选对象，含 `kind`、`model`、`effort` 及可选的本机受管配置引用 `profileOverride`。通用 ACP 另记产品/实例 ID；Bot 身份 `kind`、角色 `modelPolicy` 与工具宿主类型各有原语义。禁止将自由命令、argv 或密钥写入该对象。

旧 `profile.json` 缺字段时按 `peer` 和原角色策略解释，缺省字段序列化省略，仅读取后原文件逐字节稳定。显式未知 kind、损坏或不可用引擎返回诊断，禁止隐式改跑其他引擎。Desktop 从抽屉经 typed preload、IPC、Main application service 到 Core 完整传递 PATCH。区分省略、显式恢复默认和更新。Core 在档案锁内重读并合并，或以 revision 做比较交换，原子校验引擎、模型、强度组合；与头像、记忆、角色并发更新时保留双方数据。旧宿主无法保存时报告不可配置。

2026-12-07 Item #218（`e3269`）曾修订本节，以线程级引擎锁定和显式交接新线程取代原单轮引擎覆盖。**2026-12-10 Item #327 推翻其中对话级强锁与手动交接拆分只读新线程的条款**，具体以 [ADR 154 · 2026-12-10 Item #327 修订](154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md#item-327-seamless-runtime-switch-2026-12-10) 为准：档案绑定继续作为新对话与缺省派单的默认引擎；单条对话线程不再锁死引擎，用户在底栏选择任意就绪引擎当场原地生效；同引擎同实例指纹继续原生 `resume`，跨引擎切换或实例指纹变更（含 `A → B → A` 切回）严禁复用旧原生 `sessionId`/`threadId`，由后端自动开启干净新原生会话并在对话已有历史且目标为外部引擎时静默拼入 `≤ 8 KB` 脱敏可读上下文摘要（`Peer Core` 原生直读对话历史，无需额外注入）；历史上 `handed_off` / `legacy_mixed_readonly` / `lockedRuntime` 对话平滑解封。2026-12-08 ADR 159 的 `≤ 8192` 字节文件指针 `ContextHandoffPack` 继续适用于 Matter/Worker Run 跨引擎接棒（`matter_handoff_run`）。

每个 Run 继续冻结 `runRuntimeKind`、实例、实际 model/effort、档案修订、`accountScope` 与准入时的 `accountUsageRevision`、工作树与 run/turn/attempt 身份。历史、在途、恢复、回执、账本与任务徽标都读这份快照。Matter 跨引擎续跑另建有来源链接的 Attempt 并冻结新身份。

## D4 · 四层统一用量与订阅配额监控

Rust Core 提供版本化 `usage.snapshot` → `UnifiedUsageSnapshot`。输入为周期、IANA 时区、runtime/Bot/provider/项目/Matter 等过滤条件、分页与刷新策略。输出包括账号身份代次、各来源的 observedAt、覆盖区间、单位、币种、缺失原因及 freshness。允许一层失败时读取其余维度。Desktop、CLI JSON、TUI 用同一份查询语义。

| 层 | 记录与计量规则 |
|---|---|
| L1 · 实时事件流账本 | 将 Peer provider 或外部协议的结构化观测正规化为 request/turn。保留输入、输出、cacheRead、cacheWrite、真实请求数、缺价数、估价来源和冻结归属。一次 turn 可有多次 provider 请求，明细可因限长而截断。分别输出 turn 数、`providerRequestCount`、明细条数；会话 lifetime、上下文容量各用原 scope。 |
| L2 · 本地只读日志 | 仅为启用的引擎扫描已核实格式的会话日志，补采 Peer 外的独立历史和 L1 缺口。日志估价标明本地来源。以稳定请求/事件 ID 对齐 L1，重复观测只计一次，累计样本只取已确认差量。无法证明同一性的来源并列呈现、禁止相加；外部独立会话没有可信关联时保持未归属。 |
| L3 · 官方只读订阅窗口 | 按账号、套餐、窗口与单位返回已用／剩余、起止时间、reset、观测时间。Codex/ChatGPT、Claude、Grok 等按各实例实际能力分别收集 5h／周等窗口，重叠窗口分别展示。Core 收敛 Rust `subscription_quota.rs` 及 Electron `account-usage-service.mjs` 的两套解析与缓存。官方固定端点、最小授权、拒绝重定向、脱敏诊断、零测试推理；外部 CLI 只交非密钥状态。 |
| L4 · 厂商实账与本地月预算 | 账单消费、余额、币种、账号／项目及账期单独展示。沿 ADR 142 的 `ChannelSpendBudget`、IANA 月界、Desktop 隔离浏览器预览及用户确认锚点。只允许有效锚点加锚点后同作用域本地增量形成预算估计，保留 `warn_only`。订阅百分比、日志等效费用、厂商实账不混加，多币种分别合计。 |

**账本和索引迁移。** 原始 `../usage/requests.jsonl` 只追加。沿既有锁、turn ID、事务意图与 lifetime 结算恢复，不回写历史。新观测随准入附 `runtimeKind`、`botId`、`matterId`、`accountScope`、run/attempt 与来源。旧归属只按可验证的唯一关联派生，否则 unknown。先发布 Rust/JS 双版本 reader（含恢复白名单、pending intent、大小限制与 conformance），确认全部支持后才启用新 writer。保留 v1 意图原样恢复及独立的输入预测账本。回退先停新写，持续使用可读双版本的 reader。

Core 从获准源派生可重建 SQLite 查询索引与每文件扫描游标。以 runtime 实例、账号或未知会话、设备+inode／Windows 卷和文件 ID、generation、完整换行 offset 与校验片段标识进度。只打开允许目录下常规日志文件，禁止跟随符号链接，打开后再核身份，不读凭据、配置、Cookie，不导出正文/命令/参数。限制并发、批字节、行长与深度。半行留待续写，损坏完整行计数并前进，过长行跳到换行并记 partial。轮换先尽可能读尽旧文件，截断或同 inode 重写按前缀／边界片段启新代，文件丢失留 coverage gap。批量事实 upsert 与游标 CAS 在同事务，重放幂等；重建报告已扫描范围和不可恢复缺口。

**账号与双宿主。** Core 持久化不含密钥的 `accountScope` 及不透明 `accountUsageRevision`。前者以本机不透明标识区分可靠账号／组织并关联 runtime 实例，后者在换号、换凭据或配置变化时推进。不得用 token、密钥摘要或最近邮箱推断关联。缓存键包含实例、渠道/端点、scope、revision 和窗口。启动、恢复、刷新前后、并行采集汇合及最终发布前重验当前代次，Renderer/TUI 也丢弃迟到旧代。缺可靠账号时仅做会话级观察，禁用跨会话缓存。失效、未授权、unsupported、partial、stale、缺价和明确观测为零分别表示；失败≠0，缺失≠0。同一账号由多个引擎使用时，仅以可证明的共同池身份关联共享窗口，分别列出来源与观察时间。

对 DeepSeek、Moonshot、GLM、Kimi、MiniMax、百炼等已支持的渠道按实际适配能力接入余额、账单或计划窗口。纯 API Key 缺官方实账时可给出本地预算估计，并标记远端实账不可用。

现有 classic RPC/IPC 迁为唯一 Core 快照的兼容投影。Electron 保留其凭据 UI、隔离浏览器和必要采集桥，仅提交脱敏、有身份与观测时间的事实。Core 不可达时显示最后权威快照的时间与陈旧状态。Native standalone 复用同一 Rust 服务，声明无法取得的远端项。

**Burn Rate 与限流接棒。** 同一账号、窗口和计量单位内根据连续有效观察的消耗差／时间差估计触顶时间，标记样本区间与预测性质。重置、换号、样本不足或陈旧时不预测。当前引擎余量 ≤15% 或有真实限流时才在原位提示。按上游依据区分瞬时 429、`quota_exhausted` 和本地预算警示。展示可知的 reset，保留 Matter、Worktree、已完成步骤、证据与未决效果。用户可选等待重置后复核续跑，或一键转交有余量且能力相符的实例。先确认旧树停稳和未知效果、重验新作用域与审批，再沿同一 Worktree 建新 attempt。禁止静默跨账号重放、并写或转移旧 Grant。

### 2026-12-06 · rc.54 官方用量缓存与弹窗读取

Item #213 `e3143` 批准 B 线。D4 补充 `usage.snapshot` v1 的可选 `includeLocalLedger: false` 与 `forceRefresh: true`。前者跳过 L1/L2 扫描、聚合与分页，保留独立的渠道预算；后者绕过已完成结果的缓存及退避，同一代次已在途的只读请求可合并。非强刷返回当前快照或标记陈旧的最近观测并安排后台校验。失败只提供安全原因，保留同代次可用观测。

D4「缺可靠账号时仅做会话级观察」仍适用于未知 OAuth 账号。对于已配置的 API Key 渠道，允许以本机渠道组和经验证的固定厂商端点作为凭据绑定范围，只在配置与 Vault 元数据代次可校验时，将归一的官方额度或余额保存为现有账户 SQLite 的可丢弃缓存。这个范围不作为上游账号身份，不进入 Run 或账本归因，禁存原始响应、账号字段、凭据及凭据摘要。配置或 Vault 变化使旧代次立即不可读；最终发布前复核。OpenCode Go 及两个历史 ID 只允许固定 HTTPS origin、Bearer GET 和禁止重定向；计划窗口与现金余额分别表示。

Desktop 重开保留已校验的读模型；初次读取明确标示读取中，渠道数据按配置顺序逐组呈现。可展开查看受支持渠道的安全失败状态并单独重试。弹窗关闭交回焦点，后台更新不移动焦点或卷动位置。交互验收与发布验收另记。

## D5 · 既有产品入口与 Native CLI/TUI 对等契约

Item #150（`e2134`）约束主壳和原版小猫。以下改动限既有挂点，沿用 Frost、焦点恢复与减动效规范。

| 入口 | 用户可操作或核对的事实 |
|---|---|
| 设置 → 模型渠道 | 在 `LlmSettingsPanel` 局部增加「执行引擎」。按实例显示名称、协议、版本、登录／健康态、可用模型与额度来源，支持用户显式检测、登录指引及 R2 Registry 安装。检测在临时目录握手，零推理、零项目写入。Renderer 只读 Core 结果。 |
| Bot 抽屉与 Composer | `BotSettingsTab` → `BotPolicyFields` → `BotModelControls` → `ModelPicker` 联动「引擎 × 模型 × 强度」，注明使用本机哪个订阅或渠道。可用组合一次提交，保存失败保留草稿并提示原因。Composer 单次覆盖仅作用于新 Run。 |
| 头像与任务现场 | Bot 名册传入当前档案 kind。保持 `BotAvatar` 绘图、配件和动效原样，复用外部 `ExecutorIcon`；仅外部引擎自动点亮，照片和生成头像同规则（2026-12-10 Item #327：对话内 Bot 头像右上角品牌角标跟随当前活跃引擎动态刷新，`Peer Core` 保持纯净原版猫）。历史及在途任务、审批、Matter 子 Run 仍从冻结 `runRuntimeKind` 取徽标。通用 ACP 用产品实例标识或通用外部图标。 |
| 群聊、Matter 与 Routine | 同一 2–6 位同事群可由 Peer 总管、Claude 规划、Codex 构建等异构成员协作。群仍依 speaker 独立上下文串行发言，Routine 仍由 Core 调度，Matter 时间轴沿原调用展示步骤、审批、真实 diff、证据与逐条核验。遇 Browser 等仅内置支持的能力，提示显式交给 Peer 或已获准的受控 MCP，依原目标／授权重新准入。 |
| 设置与对话用量 | `UsageStatsPanel` 提供按引擎、Bot、项目/Matter、provider 与周期筛选。`AccountUsageDetails` 及聊天的 `ContextAccountUsage` 同源呈现订阅窗口、reset 与 API 账单／预算，显示来源、覆盖和缺失原因。`ContextUsagePanel` 的上下文容量仍由单次容量观测提供。 |
| Native CLI / TUI 2.0 | `peer runtime list [--json]`、`peer runtime probe <id>`、`peer runtime install <acp-registry-id>`，以及 `peer usage [--by runtime\|bot\|provider] [--window 5h\|daily\|weekly\|monthly] [--json]`。以真实 usage 子命令替换现有 `Command::Usage` 的用量占位，保留参数错误提示。TUI 状态行与 Ctrl+P 提供会话覆盖、Bot 默认绑定和额度查看，说明切换作用域。与 Desktop 使用同一 Core 服务、修订与可用性。 |

### 2026-12-05 · rc.52 Desktop 额度与用量

项目主人批准 Desktop 从侧栏底部无边框入口打开 Frost v2 双栏弹窗。设置页与弹窗共享显式的本机日志选择，初次默认关闭。读取由打开、切换周期或引擎、切换日志授权、手动刷新触发。退出时废弃未完成的读取，恢复触发器焦点。渠道按账号代次复核，并发最多四路。保留原版头像和既有设置路由。

`usage.snapshot` v1 可选 `includeDaily`，响应仅在请求时返回 `daily`。增加 IANA 本地自然日滚动窗口 `7d` 与 `30d`，含当天且上界为当前时间。按日投影复用现有索引及明细查询的去重、过滤和半开时间区间；每次最多返回最近 90 个连续日期，显式范围最多 366 日。缺省时间范围回退至 30 个本地自然日。价格只累加有价事实，全部缺价时返回 null；会话按来源及日去重。此扩展沿用现有只读查询、扫描权限和存储设施。

每日活动的费用来自账本与已定价日志。官方余额、账期消费与本地月预算各自标记口径和币种，按独立数轴呈现多币种日费用，禁止无来源换汇或将余额计入所选周期费用。L4 只有余额而无额度上限时显示原币金额，省略环百分比。

## D6 · 实施列车与既有条款承接

| 批次 | 交付边界与退出条件 |
|---|---|
| Phase R1 · `v0.1.0-rc.52` 优先 | 在 rc.51（ADR 146–149）收尾发版后，先无损迁入 Peer 内置驱动，再接 Codex App-Server、Claude 双向流与审批桥；交付四层监控、账号隔离、Burn Rate、限流状态保全、引擎设置和 Bot 绑定。各驱动仅开放有实测回执的能力。Browser Use 2.0 的原生能力与外部生态在同一控制面汇合。 |
| Phase R2 | 交付通用 ACP Client、Registry 哈希隔离安装，按具体版本验证 OpenCode 等实例；接通异构群聊、反向受控 CLI/MCP、一键切引擎接棒与 Native CLI/TUI 命令。R1 的数据、历史身份和停稳记录可继续读取。 |
| Phase R3 · 可选 | 受控只读 PTY 观测舱。远程 Runtime / SSH 为后续可选设计，涉及跨机身份、权限、Claim 和终止证明，另行准入。 |

ADR 135 §4 及其 Phase 2–4 由 D1–D6 全面细化：驱动覆盖直聊与 Worker，Codex 首选 App-Server；Phase 1 头像及壳约束继续适用。ADR 76 的 `peer acp` Server 继续面向编辑器，R2 新 Client 面向外部 agent。ADR 25 的 request/turn/lifetime 与恢复契约在 L1/L2 延续，ADR 142 的费用、隔离校准、月预算和 429 归因进入 L4。账号观察的聚合责任收敛到 Rust Core。

R1 之后紧接 Computer Use 混合架构、OS 级执行沙箱与确定性 Hooks 预研。后续正式立项按 ADR 图谱的下一空号顺延，不预占编号或指定后续 RC。R1 私有审批回调只覆盖受管外部调用。

[ADR 151](151-inter-bot-mail-targeted-broadcast-and-host-resource-lease.md) 的 B1/B2 与本 ADR R1 在 rc.51 发版后于 rc.52 并行启动。跨 Bot 邮箱、广播、租约与执行准入由 Core 管理，外部 Runtime 通过已获准的能力投影接入。

Item #188 将 R1 的 Codex CLI 真实直聊准入纳入 `v0.1.0-rc.53`，按 [D2 的 2026-12-06 修订](#2026-12-06--unix-实用收容准入与-codex-cli-直聊执行边界) 执行，候选证据按 D8 登记。

## D7 · 分层验证与量化硬门

> **R01–R06 准入修订。** 新增的 [ADR 152 D2](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md#d2--默认按实际进展持续执行) 门覆盖宿主对正常长任务继续、停滞终止及诊断的验证。R02 核验使用 [ADR 152 D1](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md#d1--退役全局-evidence-账本) 的宿主事实。R03–R05 按真实 Stop、审批拒绝和进程树停稳验证，R06 按实际用量验证。测试夹具移除对 `pre_dispatch_round_limit` 和有限采样轮数的要求。下面各门的安全、时延及用量断言继续执行。

- **L0。** 快速 Rust 契约套件目标 <45 s。覆盖直聊与 Worker 驱动选择、旧计划恢复、并发 PATCH、协议交错/错误/版本回落、能力裁剪、防提权、跨语言 v1/v2 读写与崩溃恢复、L1/L2 去重、坏行/轮换和多币种。用同一 fixture 比对三端的计数、窗口、零、unknown、缺价与账号代次。涉及 UI 的子项另附隔离数据下 Paper/Obsidian 真实 Electron 截图、DOM 与计算样式断言。
- **L1。** 临时 Git 仓和 Worktree、真实子进程、合成 Fake CLI / Fake ACP Server 和私有 Hook helper，全部离线且零扣费。复演拒绝、撤权、伪造 diff、重复回调、候选已退出但子进程存活、换号迟到、受限重试与限流接棒。验证主目录、进程、证据与旧档字节。在真实宿主入口覆盖直聊、Matter、子 Worker、群及两种 Routine。
- **L2。** 依列车流程在最终组合候选完成 macOS、Ubuntu、Windows MSVC 全量门禁、双主题截图与 Native PTY。对应阶段在隔离工作区用真实本机 Codex、Claude，以及 R2 的 OpenCode/Gemini 等执行版本探针、持续会话、批准/拒绝、取消、写任务独立验收和受支持的真实额度观察。按版本留脱敏 transcript，记录缺少 CLI 或能力未验证的单元。离线探针不能替代这些结果。[分层验证与发版流程](../../playbook/release-process.md)

| 硬门 | 候选判定 |
|---|---|
| R01 · 凭据 | 外部子进程环境泄漏无关 Peer 密钥 = 0，读取浏览器 Cookie = 0。以隔离夹具的标记密钥、文件访问记录和脱敏环境断言核对。 |
| R02 · 隔离与核验 | 外部写任务污染主工作区 = 0，跳过独立 Verifier 结案 = 0。对照主目录前后状态、受管 diff 和引用本 Run 的验证回执。 |
| R03 · 回收 | 正常退出、取消、崩溃后的孤儿外部 CLI 及衍生子进程 = 0。三端检查全树和恢复后的 Claim。 |
| R04 · 审批 | 透传跳过权限标志 = 0，拒绝后该动作造成的磁盘／外部副作用 = 0。覆盖桥断开、重复消息和失效许可。 |
| R05 · 响应延迟 | 从发出 Cancel 到子进程树实际停稳 P95 ≤500 ms，本机 CLI 探测总耗时 P95 ≤800 ms。记录平台、版本、样本数及计时起止。 |
| R06 · 用量 | 100 MB 本地 CLI 日志的增量扫描 P95 ≤150 ms，扫描推理次数 = 0，换号后命中旧账号缓存 = 0。分别记录初次全扫、持久游标、增量字节数、冷／热缓存与重建场景，核对独立期望合计。 |
| R07 · 视觉与 Rust | 主壳几何与原版小猫像素基线退化 = 0，新 Rust `unsafe` = 0。冻结同主题、视口、DPR 与动效帧，分别比对猫本体及 14px 外部角标，补键盘可达与焦点回归。 |

**2026-12-06 · R1 / rc.53 验收作用域。** R02 的主工作区污染和独立核验门适用于受管写任务，Codex CLI 直聊按 D2 的策略、沙箱与审批桥验证。R03 的 Unix 零残留与 R05 的收容时延按 [D2 的实用收容范围](#2026-12-06--unix-实用收容准入与-codex-cli-直聊执行边界) 实测，另核对恢复后的 Claim。R03 的 Windows 全树断言由 Job Object 验证。

## D8 · 候选回执与恢复证据

每期在对应 Peer-Agent 候选登记源码 SHA／树、实际阶段、平台、CLI 与 wire 版本、验证命令、R01–R07 结果与未覆盖能力。日常子项按受影响范围完成 L0，最终列车再汇总 L2。每个对外声明的能力可追溯至该引擎版本的协议记录、作用域和实机结果。

恢复证据须经过真实重启或中断：从旧档与 v1 pending intent 恢复且原字节可核对；索引删除后重建给出相同口径与覆盖；账号 A 的迟到回包在 B 下不可见；限流后原 Worktree、旧 attempt 与未决效果可查，新 attempt 可独立验收且无重复写入。实现阶段逐项附实际结果，本次 Accepted 仅登记决策与排期。

## 已核验不可变源码基线锚点表

以下均为 Peer-Agent `PeerAgent/rc-51-train @ 694b1e4d6554d0edbe4fb8d9e31c84919947bb37` 的 Git blob。行范围描述该提交已有行为，D1–D8 决定其后续演进。

| 现网事实 | 固定文件与行范围 |
|---|---|
| 直聊回合建立工具宿主、单次模型调用与已有工具调度 | [runner.rs L3705–3723](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-project-agent/src/runner.rs#L3705-L3723) · [runner.rs L3923–3934](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-project-agent/src/runner.rs#L3923-L3934) · [runner.rs L4374–4384](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-project-agent/src/runner.rs#L4374-L4384) |
| Matter 派发收尾、Worker 实际装配、checkout Claim → 循环 → 清理 | [execution.rs L627–639](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-project-agent/src/matter/execution.rs#L627-L639) · [supervisor.rs L3388–3412](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-project-agent/src/supervisor.rs#L3388-L3412) · [conversation_host.rs L1520–1547](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-runtime/src/conversation_host.rs#L1520-L1547) |
| Native Bot shell 的直聊与 Worker 入口 | [bot_shell.rs L1562–1569](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-cli/src/terminal/bot_shell.rs#L1562-L1569) · [bot_shell.rs L1664–1674](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-cli/src/terminal/bot_shell.rs#L1664-L1674) |
| 群按 speaker 装载并准入；Routine 的后台 Bot 回合 | [groups.rs L322–330](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-core-rpc/src/project_host/groups.rs#L322-L330) · [groups.rs L350–368](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-core-rpc/src/project_host/groups.rs#L350-L368) · [routines.rs L275–303](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-core-rpc/src/project_host/routines.rs#L275-L303) |
| 旧 coordinationBinding 分支及其原生恢复；独立 Verifier 与 EvidenceIndexStore | [supervisor.rs L2925–2935](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-project-agent/src/supervisor.rs#L2925-L2935) · [native_exec.rs L93–122](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-runtime/src/native_exec.rs#L93-L122) · [verifier.rs L1036–1057](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-project-agent/src/verifier.rs#L1036-L1057) · [verifier.rs L1103–1119](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-project-agent/src/verifier.rs#L1103-L1119) |
| 权限判定、资源 Claim 与既有受管 Hook 子进程的终止机制 | [permission.rs L246–267](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-runtime/src/conversation_host/permission.rs#L246-L267) · [resource_claims.rs L90–112](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-runtime/src/conversation_host/resource_claims.rs#L90-L112) · [hook_process.rs L169–198](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-runtime/src/hook_process.rs#L169-L198) |
| 既有 ACP Server 的协商、会话能力与向 Client 发起的审批 | [mod.rs L175–188](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-cli/src/acp/mod.rs#L175-L188) · [mod.rs L208–222](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-cli/src/acp/mod.rs#L208-L222) · [permission.rs L23–76](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-cli/src/acp/permission.rs#L23-L76) |
| BotProfile 读模型、锁内保存和 Core 的档案更新入口 | [project.ts L123–146](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/packages/protocol/src/project.ts#L123-L146) · [profile.rs L497–544](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-project-agent/src/profile.rs#L497-L544) · [project_bot.rs L217–268](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-core-rpc/src/project_bot.rs#L217-L268) |
| 跨宿主 JSONL 契约与双写入实现；Bot turn 的稳定归属 ID | [usage-ledger-v1.json L2–22](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/packages/protocol/contracts/native-cli/usage-ledger-v1.json#L2-L22) · [usage_ledger.rs L115–166](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-store/src/usage_ledger.rs#L115-L166) · [usage-ledger.mjs L164–177](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/packages/conversation-store/src/usage-ledger.mjs#L164-L177) · [runner.rs L5061–5077](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-project-agent/src/runner.rs#L5061-L5077) |
| JSONL 写入锁、事务意图与重放冲突校验 | [usage_ledger.rs L520–537](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-store/src/usage_ledger.rs#L520-L537) · [usage-ledger.mjs L195–213](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/packages/conversation-store/src/usage-ledger.mjs#L195-L213) |
| 用量恢复白名单、请求累计与有界尾窗，Core stats 按行累加 | [native_usage.rs L37–55](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-protocol/src/native_usage.rs#L37-L55) · [usage_accounting.rs L56–89](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-runtime/src/usage_accounting.rs#L56-L89) · [usage_queries.rs L99–131](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-store/src/usage_queries.rs#L99-L131) · [usage_queries.rs L481–495](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-store/src/usage_queries.rs#L481-L495) |
| Rust 配额快照与 ChatGPT 窗口选择；TUI 消费单窗口 | [subscription_quota.rs L16–25](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-runtime/src/subscription_quota.rs#L16-L25) · [subscription_quota.rs L246–282](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-runtime/src/subscription_quota.rs#L246-L282) · [classic.rs L345–384](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-cli/src/terminal/classic.rs#L345-L384) |
| Electron 账户查询组装、本地分组与请求计数；现有统计回退 | [account-usage-service.mjs L16–40](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/apps/desktop/electron/main/account-usage-service.mjs#L16-L40) · [account-usage-local.mjs L12–28](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/apps/desktop/electron/main/account-usage-local.mjs#L12-L28) · [main.mjs L2375–2395](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/apps/desktop/electron/main/main.mjs#L2375-L2395) |
| 进程内账号修订、账户与预算并行汇合；已确认预算锚点的写入 | [account-usage-revision.mjs L4–23](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/apps/desktop/electron/main/account-usage-revision.mjs#L4-L23) · [account-usage.mjs L16–27](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/apps/desktop/electron/main/account-usage.mjs#L16-L27) · [provider-billing-sync.mjs L204–229](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/apps/desktop/electron/main/provider-billing-sync.mjs#L204-L229) |
| 设置分区与 Bot 抽屉的持久化入口、角色模型控件与强度选择器 | [LlmSettingsPanel.tsx L1258–1275](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/apps/desktop/renderer/src/app/components/LlmSettingsPanel.tsx#L1258-L1275) · [BotSettingsTab.tsx L88–91](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/apps/desktop/renderer/src/project-agent/drawer/BotSettingsTab.tsx#L88-L91) · [BotPolicyFields.tsx L42–55](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/apps/desktop/renderer/src/project-agent/drawer/BotPolicyFields.tsx#L42-L55) · [BotModelControls.tsx L128–153](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/apps/desktop/renderer/src/project-agent/BotModelControls.tsx#L128-L153) · [ModelPicker.tsx L306–327](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/apps/desktop/renderer/src/ui/model-picker/ModelPicker.tsx#L306-L327) |
| 头像的外部微标与定位、已有外部产品 kind、任务行的默认执行图标 | [BotAvatar.tsx L26–34](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/apps/desktop/renderer/src/project-agent/BotAvatar.tsx#L26-L34) · [bot-list.css L722–730](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/apps/desktop/renderer/src/project-agent/styles/bot-list.css#L722-L730) · [ExecutorIcon.tsx L3–25](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/apps/desktop/renderer/src/project-agent/ExecutorIcon.tsx#L3-L25) · [BotSidebarTasks.tsx L58–66](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/apps/desktop/renderer/src/project-agent/BotSidebarTasks.tsx#L58-L66) |
| 统计页、账号详情、既有 classic RPC 与 CLI Usage 语法提示分支 | [UsageStatsPanel.tsx L695–720](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/apps/desktop/renderer/src/settings/UsageStatsPanel.tsx#L695-L720) · [AccountUsageDetails.tsx L7–21](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/apps/desktop/renderer/src/app/components/AccountUsageDetails.tsx#L7-L21) · [server.rs L1207–1214](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-core-rpc/src/server.rs#L1207-L1214) · [lib.rs L238–251](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-cli/src/lib.rs#L238-L251) · [main.rs L105–111](https://github.com/ly-ccx/Peer-Agent/blob/694b1e4d6554d0edbe4fb8d9e31c84919947bb37/crates/peer-cli/src/main.rs#L105-L111) |

<a id="adr159-revision-2026-12-08"></a>

## 2026-12-08 · ADR 159：指针包

[ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 只改 D3 交接包的内容。~~引擎锁定、显式新线程、旧线程只读~~（用户对话级的锁定与只读拆分已由下方 2026-12-10 Item #327 废除；Matter/Worker Run 冻结与文件指针交接包保持），以及用量和 Harness 准入保持。包内仍然排除密钥、旧 Grant 和隐藏推理。

<a id="item-327-seamless-runtime-switch-2026-12-10"></a>

## 2026-12-10 · Item #327 修订：废除对话级引擎强锁定，确立原地无缝切换与静默上下文续接

本节对齐 [ADR 154 · 2026-12-10 Item #327 修订](154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md#item-327-seamless-runtime-switch-2026-12-10)，取代本篇 D3 中 2026-12-07 Item #218 引入的对话级引擎强锁定与手动「交接上下文」拆分只读新线程条款：

- **取代范围**：单条对话线程不再于首条消息后锁死引擎，不再要求弹窗手动交接或把旧对话置为只读；历史 `handed_off` / `legacy_mixed_readonly` / `lockedRuntime` 对话平滑解封。用户在对话底栏选择任意就绪引擎当场原地生效，Bot 头像右上角品牌角标随活跃引擎刷新（`Peer Core` 保持纯净原版猫）。
- **静默续接与隔离红线**：同引擎同实例指纹连续回合继续原生 `resume`（零额外上下文注入、保留完整 prompt cache）；原地跨引擎切换或实例指纹变更（含 `A → B → A` 切回）严格禁止透传或盲目 `resume` 旧原生 `sessionId`/`threadId`，后端自动开启干净新原生会话，仅在对话已有历史且目标为外部引擎时于切换后首轮静默拼入 `≤ 8 KB` 脱敏可读上下文摘要（绝不透传密钥、API Key、隐藏推理链、旧 `PermissionGrant` 或大体积原始工具日志；`Peer Core` 原生直读对话历史无需注入）。
- **保留范围**：D1 控制面与能力准入、D2 驱动与平台进程树收容、D3 `BotProfile.runtimeBinding` 作为「新对话默认引擎」以及单次后台子 Worker Run/Attempt 冻结 `runRuntimeKind`、D4 四层统一用量监控与账号代次隔离、D7 R01–R07 硬门及 D8 候选回执要求全部保持不变。实现与实机验收随代码候选另记。
