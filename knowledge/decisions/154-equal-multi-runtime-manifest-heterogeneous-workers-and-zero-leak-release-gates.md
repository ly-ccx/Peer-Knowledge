# ADR 154 · 全平权多 Runtime、异构 Worker 与五道零泄漏发版防线

创建时间：2026-12-06

最后更新：2026-12-08（Item #263 修订 D2 随包目录和接入向导。ADR 159 同日修订 D4 交接包与 MCP 工具，Gate 1–5 不改号。前次 2026-12-07 Item #218）

状态：Accepted。项目主人于 2026-12-06 在 Item #191（`e2906`）批准 M1–M5 全局定案。本篇登记 D1–D6 与 M1–M3，[ADR 155](155-native-mobile-apps-shared-rust-client-core-and-zero-trust-multi-host-remote.md) 承接 M4–M5。实现、存量恢复、实机与发布验收随实际候选登记。

级别：A。涉及运行时发现与执行、权限、实例持久化、进程生命周期及发版准入。

项目主人于 2026-12-07 在 Item #218（`e3269`）批准方案 B 和 P0 修复。D1、D3、D4 的新条款取代原「对话中途切换目标」和单轮覆盖，明确线程与 Run 冻结及显式交接。

## 决策兼容面

| 既有决定 | 本篇承接的契约 |
|---|---|
| [ADR 150 · 多 Runtime Harness](150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md) | 在原 Host/Supervisor 驱动接缝上增加平权选路、声明式实例目录与异构分流。延续 rc.53 Codex 直聊准入、三端 CLI 发现、平台进程收容、冻结 Run 身份、四层计量及 Native CLI/TUI 同源。设置中的「执行引擎」由 D3 的一级入口承接。 |
| [ADR 151 · 跨 Bot 协调与宿主机租约](151-inter-bot-mail-targeted-broadcast-and-host-resource-lease.md) | 派发继续受宿主机租约、资源 Claim 和队列约束。受控 MCP 复用收件方准入、来源隔离、限流与防环。 |
| [ADR 152 · 运行时瘦身与 Bot 自治](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md) | 所有引擎共用按进展持续执行策略、真实 Stop 与所属会话及 Plan/Matter 的宿主执行事实。核验直接读取宿主事实。 |
| [ADR 153 · 多币种账本](153-unified-model-pricing-catalog-and-ledger.md) | 全部执行实例共用 Rust 计量和结算，继承来源、账号代次、去重、缺价和多币种分账规则。 |

## D1 · Peer 控制面与平权执行引擎

Peer Rust Core 持有 Bot、Workspace、会话、Matter、记忆、权限、调度、验收与结算。驱动只执行经 Core 准入的回合并上报结构化事实。用户的 Bot、历史与规则归属保持独立于引擎，群聊继续按成员实际绑定和发言权进入 Host，Routine 继续由 Core 调度。

- **内置即用。** `PeerNative` 只需接入一个模型服务商即可使用直聊、Worker、Matter、Memory 2.0、Browser Use 2.0 和 Routines，零外部 CLI 或 ACP 依赖。首启同时后台探测本机 CLI/ACP，展示实测安装、认证与握手结果。
- **外部平权。** Codex、Claude Code 等 CLI，以及 OpenCode、Gemini CLI、Qwen、Kimi、Kiro、Pi 等 ACP 实例，和 Peer 内置实例同为一等公民。已准入实例可配置为新对话默认引擎、由空线程显式选择或用于 Worker 指派，具体执行以作用域准入为准。内置全局 Peer Bot 只允许内置引擎，Core 在绑定 PATCH 任何字段落档前拒绝外部绑定。无 Peer 模型配置时，已准入的外部引擎可独立执行其支持的回合。
- **按能力准入。** 实际可用项取 Manifest 声明、具体版本探针、当前 Bot 权限及作用域的交集。引擎、模型、强度与账号按实例联动，禁止把旧引擎的模型或凭据带给不兼容的实例。实例失效时保留冻结身份并呈现原因，由用户修复实例或显式交接。已派发回合保留冻结身份和恢复点。

**L1 全局默认与 L2 Bot 默认**统一称为「新对话默认引擎」。只在初始化新建对话或派单缺省解析时应用，已有线程及 Run 的冻结身份保持原值。新建对话选路为显式选择、Bot 默认、全局 `defaultInstanceId`，全局初始值为 `peer-builtin`。D4 单独约定旧派单缺省行为。项目仍由一位长期 Bot 服务，Workspace、`SOUL.md`、记忆、Matter 与群成员身份归该 Bot。

**L3 对话线程（Conversation / Thread）**在新建和空线程时可选择已准入实例。Core 首次持久接收有效输入时，在同一受锁事务或 CAS 中写入输入及冻结的 `(kind, instanceId, instanceGeneration / accountScope)`。冻结对该线程永久有效。同驱动、同实例及兼容账号代次内可按能力换模型和推理强度，每轮重新校验。废除会话中途在原线程上使用 `runtimeOverride` 的单轮路由。旧客户端向冻结线程请求异引擎时，Core 返回结构化拒绝码和显式交接指引。

**L4 Run / Attempt**继续冻结实际模型、强度、实例、账号代次、授权、执行及资源身份。实例更换账号时须重新准入，旧线程无法在新账号下静默恢复。

**存量迁移。** 单运行时且可证唯一账号归属的旧线程可惰性补锁，继续沿原身份恢复。混用、多账号或证据不足的旧线程保留原 ID 和完整可读历史，转为只读并经 D4 显式交接新开线程。已入队输入及未结算 Run 沿原记录核对，保留原角色模型策略与冻结的 `coordinationBinding`。

## D2 · 统一 RuntimeManifest、多实例与四个协议驱动

`packages/runtime-manifest/` 维护单一权威 `manifests/*.json`、TS 类型、JSON Schema 和静态校验，Rust `crates/peer-runtime/src/manifest/` 编译期嵌入同一目录。`pnpm ipc:check` 与 Rust `cargo test` 双向核对 Schema、枚举和默认值。UI 从 Schema 通用渲染设置、目录、状态和能力提示。新增 ACP Agent 只增加 Manifest 或配置自定义 stdio 实例，前端代码零改动。

| 声明 | 字段和用途 |
|---|---|
| 目录与发现 | `manifestVersion`、`id`、`displayName`、`icon`、`category`、`transport`。发现配置包括二进制候选、各平台静态目录、版本探针、兼容范围和安装/登录指引。Rust `cli_resolve` 产出唯一 `ResolvedLaunch`，依 ADR 150 按受信 PATH、静态目录、Unix 短超时登录 Shell 顺序解析，探针与受管启动复用结果。 |
| 协议与认证 | `authModes` 描述本机订阅（BYOS）、配置目录、兼容网关协议及所需认证状态。进程自行使用其原生登录态。Peer 只观察非密钥状态。版本或 Schema 握手失败给出实例级诊断。 |
| 权限与能力 | `permissionMapping` 与 `capabilities` 声明权限投影、直聊、Worker、持久线程、取消、实时审批、模型目录、计量、MCP 和原生浏览器能力。声明只作为上限，最终准入以探针和 Core 策略为准。 |
| 设置表单 | `settingsSchema` 声明字段类型、所属详情页签、默认值与热生效属性，例如 `binaryPath`、`configDir`、`launchArgs`、`idleReleaseMinutes`。命令、环境和参数进 Core 前按现行允许清单校验，实例引用与档案均禁存密钥。 |

Rust Core 在 `<data_home>/runtime-instances.json` 保存实例（默认数据根为 `~/.peer-agent`），通过进程锁、原子写和 `revision` CAS 提交。预置 `peer-builtin`，可登记实测发现的 CLI/ACP，为同一驱动克隆隔离账号及配置目录，并设 `defaultInstanceId`。`runtime.instances.upsert` 及其他实例变更即时提交，下一会话或下一回合准入读取新代次，正在执行的回合保留原快照。并发冲突返回当前修订以供重试。旧 `profile.json` 读取不重写，缺省字段省略，显式不可用的绑定返回原因。运行时安装依 ADR 150 的受信 Registry、固定版本与 SHA-256 核验，安装、登录、协议和执行分别回执。

零 `unsafe` 的 `RuntimeDriver` 在原 Harness 接缝提供 `manifest_id`、`probe`、`list_models` 与 `start_or_resume_session`，会话句柄负责流式更新、协议审批和取消。四个薄驱动以外的直聊、Worker 和业务治理复用 Core。

| 驱动 | 协议与实现边界 |
|---|---|
| `PeerNative` | 包装现有原生模型循环和原生工具宿主。 |
| `CodexAppServer` | 首选 App Server JSON-RPC stdio，支持线程启动和恢复、模型查询、审批、增量和中断。复用 `ManagedCli`、`CODEX_HOME` 隔离。rc.53 的直聊与旧版有限兼容继续依 ADR 150。 |
| `ClaudeCode` | 双向 `stream-json`，实测 `claude -p --input-format stream-json --output-format stream-json --verbose` 与 `--resume`。私有一次性 token 绑定本次执行，用 Unix socket 或回环 `PreToolUse` Hook 进入 Core 审批。禁复用用户侧 fail-open Hook。支持 `CLAUDE_CONFIG_DIR` 隔离和真实 token 入账。 |
| `GenericAcpClient` | `initialize` 优先协商 v2，仅在对端明确版本不兼容且共同支持 v1 时回落。未知错误、认证失败和已提交 prompt 禁止降级重放。接入 `session/new`、`session/load`、`session/prompt`、`session/update`（文本、思考、工具、diff）、`session/request_permission`（回传当次 `optionId`）、`session/cancel` 与受支持的用量。首批目录含 OpenCode、Gemini CLI、Qwen Code、Kimi CLI、Pi、Kiro、Cursor Agent 和自定义 stdio 命令。 |

### 2026-12-08 · Item #263 离线目录与接入

本节修订 D2 仅从 `manifests/*.json` 装载目录的表述。Rust 和 TypeScript 共享 `packages/runtime-manifest/` 的手写 Manifest 和固定的官方 ACP Registry 快照。手写入口优先，官方别名去重，剩余条目按同一规则投影，最后保留自定义 ACP。rc.55 候选的快照含 47 条，合并后共 48 项。共享摘要校验有序完整目录。启动和探测只读随包快照。维护者按需同步官方元数据并重新核对双端摘要。

Core 继续负责本地可执行文件解析、实例 CAS、握手和准入。包管理器和启动器可显示为可复制的官方命令，`npx` / `uvx` 不作为引擎二进制候选。受管安装、外部进程参数、配置目录、审批和默认实例仍遵循 ADR 150 与现行实例契约。向导以实际回执区分配置已保存与探测通过，仅对已准入实例提供设为新对话默认引擎的快捷操作。

## D3 · Agent 运行时管理中心与 RuntimePool

桌面「设置 → Agent 运行时」为独立一级入口。参照 T3 Code 的实例管理、Orca 的引擎接入和 Paseo 的进程观察，沿用 [Frost v2](../specifications/peer-product-experience-standard.md) 单层纸面、发丝分隔、朴素去框、双主题和渐进披露。设置与 Bot 抽屉统一呈现「新对话默认引擎」。对话底栏在空线程提供引擎选择，首个有效输入持久接收后显示固定引擎及同引擎模型/强度选择，并提供显式「交接上下文…」。持续复用原版 19° 小猫和外部 `ExecutorIcon`。选择器复用既有模型选择、焦点恢复和减动效规则。内置、已安装和 ACP 扩展目录同屏可达，呈现实测认证态、能力和失败原因。

| 详情页签 | 设置与可观察事实 |
|---|---|
| 总览与模型 | 版本、认证和健康态、实例与账号、新对话默认引擎、可用模型/强度及额度来源。 |
| 权限与目录 | 实例目录、作用域及实测权限档位，精确展示需要审批或已禁用的能力。 |
| 协议与诊断 | 精确阶段与诊断码、安装/登录指引、受检启动配置和脱敏回执。 |

`RuntimePool` 在 Rust daemon 按实例管理受管子进程和并发，与 ADR 151 的宿主机资源租约共同准入。`runtime.pool.status` 提供活跃实例、PID、RSS 与最近活跃时间，供实时 daemon 状态条及「释放空闲进程」使用。仅有受管子进程时启动空闲计时，零子进程零唤醒。默认空闲 60 分钟后优雅回收，保留 `external_thread_id` / `session_id`，下次发送透明冷启动并 `resume`。执行、待审和未决效果按原生命周期保护。释放前核对真实停稳，Unix 按 ADR 150 的进程组、标记和祖先树实用收容，Windows 用 Job Object。

**P0 探针可靠性。** Core 合并同一实例、同一配置指纹的在途探针。结束即释放，显式重新检测重新取证。准入和拒绝回执保留原有顶层兼容码、精确失败阶段、底层诊断码及能力阻断项。仅发布脱敏诊断，排除标准输出、标准错误、凭据与敏感工作目录。探针预算独立于执行 Stop，只有确认旧树已停稳且尚未派发任何回合时，才允许最多一次有界重试。

**`LoopbackGatewayBridge`。** 用户显式选择「复用 Peer 模型网关」后，Core 在 `127.0.0.1:<ephemeral_port>` 提供 OpenAI/Anthropic 兼容代理。按外部驱动实际协议注入 `OPENAI_BASE_URL` / `ANTHROPIC_BASE_URL` 和该次受管启动专属的随机 bearer token。真 API Key 只由 Core 从 Vault 读取并对上游使用，子进程参数、环境、协议和诊断零明文 Key。代理按当前实例、执行和已获准模型校验范围，随执行结束或撤权回收，并统一执行限流、脱敏日志与准确计量。

## D4 · 异构 Worker、对话接棒与 Peer 控制面 MCP

1. **派发。** `DelegatedTaskContract` 增加可选 `runtime_spec: Option<WorkerRuntimeSpec>`（`instance_id`、可选 `model` / `effort`）。`dispatch_worker` 可选 Peer 内置及指定模型、外部 CLI 或任意已准入 ACP。缺省使用目标 Bot 的新对话默认 `runtimeBinding`，再按 D1 解析全局默认；旧派单契约缺省仍沿 `peer-builtin`，保留旧数据与冻结 Run 的读取和恢复语义。
2. **执行与核验。** `SessionSupervisor` 统一冻结身份与实际仓库基线，按 [ADR 144](144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md) 建独立 Git Worktree 并取得写范围 Claim，复核宿主机租约。外部驱动的文本、工具进展及审批经同一 `WorkerEvent` 进入 [Matter 2.0](147-unified-matter-dossier-default-intake-and-verified-closure.md)，执行器标识来自冻结的 `runRuntimeKind`。独立 Verifier 使用实际 diff、定向测试及宿主结算事实逐项核验，退出码、自述和候选产物只供核对。真实用量按 `bot_id + matter_id + runtime_instance_id`、Run/attempt 与账号归因到 `UsageLedger`，保留原币种、来源与费用性质，订阅参考、预算和厂商实账分别呈现。经网关及驱动重复观察同一调用须可证去重。进展、显式预算、权限和停滞决定执行边界，禁对子 Agent 设置累计回合、步数或工具调用硬顶。
3. **显式交接上下文。** 跨引擎续聊统一经版本化 Core RPC `project.conversation.handoff.preview` 和 `project.conversation.handoff.commit`。预览核验来源读取权限、来源修订与目标准入，列出会携带及省略的信息。提交携带幂等 `operationId` 与待核对的来源/目标修订，重新核对权限、旧进程树和已派发动作已停稳且无 `unknown_outcome`，目标首次执行前持久记录结果并返回宿主回执。成功后在同一 Bot 下新开线程，持久化可双向访问的来源链接，原线程保留完整记录并转为只读。Matter 跨引擎续跑在同一 Matter 下创建重新准入、重新 Claim 的 Attempt，并保留旧 Attempt 的执行事实。断连后按 `operationId` 查询或重放同一提交；未知效果保持原身份、Claim 和 Worktree，按 [ADR 126](126-execution-resource-claim-closure-and-unknown-retention.md) / [ADR 127](127-unknown-outcome-reconciliation-and-delegated-resolution.md) 对账。

   ~~Core 将获准的 `currentGoal`、`decisions`、`touchedFiles`（工作区相对引用与实际 revision）、`recentTurnsSummary`、`openQuestions` 序列化为最多 8 KB UTF-8 的 `ContextHandoffPack`，标明来源和截断情况。~~ 2026-12-08 ADR 159：Core 把 `spec.md`、`report.md`、`diff.json`、`run-brief.md` 的安全相对路径与 SHA-256 序列化为最多 8192 字节 UTF-8 的 `ContextHandoffPack`。目标首轮将包作为带来源的上下文，沿当前权限按哈希读回文件，并重读项目规则与记忆。包排除密钥、凭据、旧 Grant、审批票、隐藏推理、原生工具/会话快照、未获准内容和文件正文。回执展示真实目标线程及其来源，后台结果保留当前焦点、草稿和阅读位置。
4. **受控反哺。** `PeerControlMcpServer` 仅为支持 MCP 的受管实例按需挂载，按 Bot、回合、能力上限与资源范围裁剪 `memory_read/propose`、`matter_update`、`inter_bot_mail`、`browser_use`、`routine_manage`。2026-12-08 ADR 159 另增 `matter_read`、`matter_post`、`matter_submit`。`matter_id` 与 `run_id` 由宿主绑定，不接受工具参数改写。外部 Agent 可获准协作、读有限状态或调用宿主能力。所有动作走各自的 Core 权限、准入和验收入口。按 [ADR 140](140-bot-layered-readable-memory-and-long-term-governance.md) 隔离外部进程、网页、工具输出和同伴正文来源，禁止外部内容改写 `SOUL.md`、自动进入长期记忆、自批权限或绕过 Vault。撤权立即撤去相应能力。

## D5 · 全驱动权限透传与三按钮审批桥

`RuntimePermissionTranslator` 以 Core 的 `BotAccessPolicy`、工作区作用域和有效 `PermissionGrant` 为真值。下表用 `ask` / `auto_workspace` 表示统一语义，既有 `approve_edits` / `workspace_write` 在适配接缝映射，历史序列化及 rc.53 Codex 审批合同继续可读。档位只有在具体驱动版本能证明完整约束时才开放。

| 统一档位 | `PeerNative` | `CodexAppServer` | `ClaudeCode` | `GenericAcpClient` |
|---|---|---|---|---|
| `readonly` | 仅只读工具 | `sandbox: read-only`，保持 `on-request` 协议设置，拒绝写能力 | 禁写与 Bash，Hook 拒写 | 实测只读工具集，审批桥拒绝写调用 |
| `ask` | 写入与命令走审批卡 | 受检 `workspace-write`、`on-request`、`approvalsReviewer: user`，向 Core 桥接 | 私有 `PreToolUse` 拦截写入与命令并进审批卡 | `session/request_permission` 桥接审批卡 |
| `auto_workspace` | 命中工作区 Grant 放行，越界复核 | 受检工作区沙箱内按有效 Grant 映射，危险命令及越界复核；保留 rc.53 直聊回调约束 | Hook 核对同一 Grant，未授权触发审批 | 回调核对同一 Grant，未授权触发审批 |
| `full_access` | 仅显式开通，Vault 禁区与高危门生效 | 保持受检沙箱、`on-request` 和 Peer 策略，禁透传 `--dangerously-bypass` 或等效参数 | 维持私有 Hook、Vault 禁区及高危门 | 维持 Core 审批桥、Vault 禁区及高危门 |

审批卡为「允许一次 / 本工作区长期允许 / 拒绝」。按 [ADR 148 D4](148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md#d4--对话控件与审批闭环) 仅对合资格动作提供长期允许，授予可撤销的工作区 `PermissionGrant`，更换引擎后仍按同一规则重新核对。动作有唯一执行 owner，由 Peer 代理或经可验证约束的驱动执行一次。一次性 `ticket_id` 至少绑定 `run_id`、`attempt_id`、`lease_id`、`param_hash`，且校验进程、作用域与授权代次。改参、重放、拒绝、取消、超时、断连或撤权均 fail-closed 并回传 `deny/decline` 或对应协议拒绝。

无实时回调的实例必须自动降到可证明的只读能力，或由 Core 在动作前强制审批并通过受控代理或可验证沙箱落实。覆盖不到的路径、网络、命令或扩展能力直接禁用并说明原因。仅靠 cwd、Manifest、自述或模拟审批均不能证明隔离。

## D6 · 五道零泄漏发版防线

自 `v0.1.0-rc.53` 起，RC 和正式版的最终组合候选须同时通过既有三端 L2、标准视觉验收和以下五道真包门。任一门失败、未执行或证据与候选文件树不一致，阻断合流和推 tag。执行细则与十项断言见[发版流程](../../playbook/release-process.md#五道零泄漏发版防线)。

| 门禁 | rc.52 漏网事实与新准入要求 |
|---|---|
| Gate 1 · No-Mock-For-Ship | #188 的引擎验收 mock 了 IPC，跳过真实 daemon。候选须启动 `electron-builder --dir` 的真实 Electron 与 `peer-native core --daemon`，走生产 IPC、启动和握手；离线协议夹具保留其开发验证用途。 |
| Gate 2 · Finder 极简 PATH | 终端 PATH 掩盖 #188 的 CLI/npm wrapper 启动故障。清空继承环境并使用 Finder 同等 PATH，验证实际发现、`#!/usr/bin/env node` 启动、协议握手与真实引擎回合。 |
| Gate 3 · 重度老用户压力与 60 秒热空闲 | #190 的卡顿与近 1 GB RSS 来自此前未覆盖的老用户数据量。使用可重复的重度合成数据，硬卡主进程与 200 次键入 P95 各 `< 16 ms`、无 `>= 100 ms` 卡顿；60 秒热空闲单核 CPU `< 1%`、RSS `< 200 MiB`、协调重放 `0 B`，空诊断日志新增 `0` 行。 |
| Gate 4 · 非空数据双主题像素验收 | #189 仅验弹窗、空表和合并 CSS，漏出设置页 271.5 px 异常行高。使用非空真实形态数据、真实生产 Vite CSS 分块和 Paper/Obsidian，覆盖折叠、展开、弹窗和窄视口，核对量化断言和逐张像素终审。 |
| Gate 5 · 10 项黄金路径 | 合流前执行 `pnpm release:precheck:realworld`，入口为 `scripts/release/pre-release-realworld-gate.mjs`。真实打包目录、极简 PATH、重度夹具与十项黄金路径全绿，才可请求发版。 |

| 里程碑 | 交付顺序与放行回执 |
|---|---|
| M1 · `rc.53` | 收口 #188/#189/#190 与真实 Codex 直聊；五道门禁及统一脚本先于合流与打 tag。记录 Finder 环境、非空用量开合、60 秒空闲以及本机 Codex 0.174.0 真实对话。 |
| M2 · `rc.54` | 先交付 Manifest 与实例 CAS，再接 `RuntimePool`、通用 ACP、Claude 和权限矩阵，最后接设置中心、ACP 目录及平权选择入口。Item #218 在 rc.54 落地 P0、线程锁定与显式对话交接。验证 Rust/TS 契约互通、克隆/编辑/删除不打断旧回合、旧档无损、回收后透明 resume、全驱动四档与审批失败路径。首个 ACP 实机用本机 OpenCode v2.4.4 在极简 PATH 下完成对话、中断及零孤儿回执；Claude 以实测版本完成真实回合。前端新增 ACP Manifest 零改代码，管理中心三页签及操作双主题像素终审。 |
| M3 · `rc.55` | 交付异构 Worker、Matter 跨引擎接棒、`PeerControlMcpServer` 和 `LoopbackGatewayBridge` 闭环。在隔离 Worktree 实证派单→独立 Verifier→多币种账本，实测切换后续写及撤权，审计子进程环境零明文 Key。旧 Classic Shell 退役（#187）及 [ADR 113](113-checkpoint-content-addressed-storage-and-retention.md) 磁盘治理沿各自候选验收。 |

Computer Use（#155）、OS 级沙箱（#158）及后续 Hooks 按各自 ADR 实施。各阶段保留实际候选 SHA/文件树、平台、驱动和 wire 版本、数据夹具及版本、检查输出、阈值、截图和恢复证据，沿 ADR 150 的候选回执要求登记。

<a id="adr159-revision-2026-12-08"></a>

## 2026-12-08 · ADR 159：交接包与控制面

[ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 修订 D4 第 3、4 点。预览/提交 RPC、`operationId`、停稳后才提交、新线程、旧线程只读和新 Attempt 重新 Claim 保持。D6 的 Gate 1–5 编号、含义和通过标准不变。60 分钟空闲回收与 Gate 3 的 60 秒热空闲不是 Run 心跳租约。
