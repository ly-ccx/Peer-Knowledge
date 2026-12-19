# ADR 154 · 全平权多 Runtime、异构 Worker 与五道零泄漏发版防线

创建时间：2026-12-06

最后更新：2026-12-20（Item #593 `e10438` 补充指向 Accepted ADR 166 交叉引用：Gate 1–5 零泄漏发版防线迁至纯 Rust NSH `v0.2.0-rc.1` 三端 L1–L3 全静默测试与真包门禁体系，多 Runtime 平权、原地无缝切引擎与 `Peer Core` 徽章留白保持不变）。前次 2026-12-12（Item #433 · rc.55 契约对齐）。更早 2026-12-12（Item #397 账号模型目录）、2026-12-11（Item #380：外部 Worker 规格读取、权限诊断与交卷）

状态：Accepted。项目主人于 2026-12-06 在 Item #191（`e2906`）批准 M1–M5 全局定案。本篇登记 D1–D6 与 M1–M3，[ADR 155](155-native-mobile-apps-shared-rust-client-core-and-zero-trust-multi-host-remote.md) 承接 M4–M5。实现、存量恢复、实机与发布验收随实际候选登记。

级别：A。涉及运行时发现与执行、权限、实例持久化、进程生命周期及发版准入。

项目主人于 2026-12-07 在 Item #218（`e3269`）曾批准方案 B（线程与 Run 冻结及显式交接）和 P0 探针修复。**2026-12-10 Item #327 局部推翻并取代上述方案 B 中「对话发首条消息即强锁引擎 + 手动『交接上下文』弹窗拆出只读新线程」的对话级锁定条款**，确立「原地无缝切换引擎 + 后台静默上下文续接 + 旧锁定态平滑解封」；同时保留 P0 探针可靠性修复、单次后台子 Worker Run/Attempt 引擎冻结、新对话默认引擎语义、Matter 跨引擎 `matter_handoff_run` 及全部安全隔离红线。详见文末 [2026-12-10 · Item #327 修订](#item-327-seamless-runtime-switch-2026-12-10)。实现、存量解封与发布验收随实际代码候选另行登记。

> **2026-12-20 · 纯 Rust NSH 发版防线演进交叉引用（Item #593 `e10438`）**：[ADR 166](./166-pure-rust-nsh-desktop-electron-retirement-and-cross-shell-upgrade.md) 在 `v0.2.0-rc.1` 彻底移除 Electron 后，将本篇 Gate 1–5 五道零泄漏发版防线完整迁至三端纯 Rust NSH 流水线（以 L1 `nsh_testing::Headless` + L2 三端全静默离屏 2x Retina 像素/WCAG/IME/零私有 API + L3 真包/确定性 SBOM/三端跨壳更新回环替代 Playwright-Electron 验收）；本篇多 Runtime 平权、原地无缝切引擎、单次 Worker Run 冻结、`Peer Core` 徽章留白与主人本地真包 UAT 闸口全部保持不变。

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

**L3 对话线程（Conversation / Thread）**~~在新建和空线程时可选择已准入实例。Core 首次持久接收有效输入时，在同一受锁事务或 CAS 中写入输入及冻结的 `(kind, instanceId, instanceGeneration / accountScope)`。冻结对该线程永久有效。同驱动、同实例及兼容账号代次内可按能力换模型和推理强度，每轮重新校验。废除会话中途在原线程上使用 `runtimeOverride` 的单轮路由。旧客户端向冻结线程请求异引擎时，Core 返回结构化拒绝码和显式交接指引。~~ **2026-12-10 Item #327 取代本段**：单条对话线程不再强锁死执行引擎，允许在任意阶段（空对话或已有历史对话）原地切换至任意已准入就绪引擎，并在后台自动完成会话隔离与静默上下文续接；详见 [2026-12-10 · Item #327 修订](#item-327-seamless-runtime-switch-2026-12-10)。

**L4 Run / Attempt**继续冻结实际模型、强度、实例、账号代次、授权、执行及资源身份。单次后台子 Worker Run/Attempt 在执行生命周期内仍固定由派发时选定的单个引擎跑完，不中途热切子进程。实例更换账号或实例指纹变更时须重新准入，禁止静默复用不兼容旧原生会话。

**存量迁移。** ~~单运行时且可证唯一账号归属的旧线程可惰性补锁，继续沿原身份恢复。混用、多账号或证据不足的旧线程保留原 ID 和完整可读历史，转为只读并经 D4 显式交接新开线程。~~ **2026-12-10 Item #327 取代本段**：磁盘上历史上曾标记为 `handed_off`、`legacy_mixed_readonly` 或带有旧 `lockedRuntime` 指纹的对话均平滑解封，允许用户直接继续选引擎、发消息，不再因历史锁定态变为只读死胡同。已入队输入及未结算 Run 仍沿原记录核对，保留原角色模型策略与冻结的 `coordinationBinding`。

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

## D3 · Agent 运行时管理中心与 RuntimePool

桌面「设置 → Agent 运行时」为独立一级入口。参照 T3 Code 的实例管理、Orca 的引擎接入和 Paseo 的进程观察，沿用 [Frost v2](../specifications/peer-product-experience-standard.md) 单层纸面、发丝分隔、朴素去框、双主题和渐进披露。设置与 Bot 抽屉统一呈现「新对话默认引擎」。~~对话底栏在空线程提供引擎选择，首个有效输入持久接收后显示固定引擎及同引擎模型/强度选择，并提供显式「交接上下文…」。~~ **2026-12-10 Item #327 修订**：对话底栏引擎/模型弹窗在任意阶段直接原地切换就绪引擎并当场生效，彻底废除锁标（`本对话已绑定`）、手动「交接上下文…」与新开空白对话两行动作、底部切换确认卡及 8 KB 交接预览弹窗；Bot 头像右上角品牌角标跟随当前活跃引擎动态刷新（`Peer Core` 保持纯净原版猫），详见 [文末修订](#item-327-seamless-runtime-switch-2026-12-10)。持续复用原版 19° 小猫和外部 `ExecutorIcon`。选择器复用既有模型选择、焦点恢复和减动效规则。内置、已安装和 ACP 扩展目录同屏可达，呈现实测认证态、能力和失败原因。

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
3. **显式交接上下文（2026-12-10 Item #327 修订范围）。** ~~跨引擎续聊统一经版本化 Core RPC `project.conversation.handoff.preview` 和 `project.conversation.handoff.commit`。预览核验来源读取权限、来源修订与目标准入，列出会携带及省略的信息。提交携带幂等 `operationId` 与待核对的来源/目标修订，重新核对权限、旧进程树和已派发动作已停稳且无 `unknown_outcome`，目标首次执行前持久记录结果并返回宿主回执。成功后在同一 Bot 下新开线程，持久化可双向访问的来源链接，原线程保留完整记录并转为只读。~~ **2026-12-10 Item #327 废除面向用户对话线程的强制显式交接 RPC 仪式、交接预览弹窗与拆分只读新线程机制**，改为原地无缝切换 + 后端静默自动上下文续接（见 [文末修订](#item-327-seamless-runtime-switch-2026-12-10)）。Matter 跨引擎续跑仍保留在同一 Matter 下创建重新准入、重新 Claim 的 Attempt（[ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) `matter_handoff_run`），并保留旧 Attempt 的执行事实。未知效果继续保持原身份、Claim 和 Worktree，按 [ADR 126](126-execution-resource-claim-closure-and-unknown-retention.md) / [ADR 127](127-unknown-outcome-reconciliation-and-delegated-resolution.md) 对账。

   ~~Core 将获准的 `currentGoal`、`decisions`、`touchedFiles`（工作区相对引用与实际 revision）、`recentTurnsSummary`、`openQuestions` 序列化为最多 8 KB UTF-8 的 `ContextHandoffPack`，标明来源和截断情况。~~ 2026-12-08 ADR 159：针对 Matter/Worker Run 跨引擎接棒，Core 把 `spec.md`、`report.md`、`diff.json`、`run-brief.md` 的安全相对路径与 SHA-256 序列化为最多 8192 字节 UTF-8 的 `ContextHandoffPack`，目标首轮沿当前权限按哈希读回文件并重读项目规则与记忆。2026-12-10 Item #327：针对用户对话线程的原地切引擎，当对话已有历史且目标为外部引擎时，后端在切引擎后的首轮静默拼入 `≤ 8 KB` 脱敏可读上下文摘要（`Peer Core` 原生直读对话历史，无需额外注入）。两类路径共同遵守安全红线：排除密钥、API Key、凭据、旧 Grant 长期授权、审批票、隐藏推理链、原生工具/会话快照与大体积原始工具日志。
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

### Item #372 · ACP 凭据判断与拒绝诊断

ACP 宿主在档位判断前检查新写入的内容、显式命令和资源目标。凭据硬拒要求明确的凭据值、服务商密钥格式或私钥结构。普通授权术语、类型声明和占位符继续走既有准入。旧 diff 内容仅用于变更校验和预览脱敏，旧内容中待删除的凭据不触发准入拒绝。配置、日志和预览保留保守脱敏策略。Vault、受保护路径、托管工作树和有风险的命令仍由现有宿主规则约束。

Core 将同一次拒绝的工具类别、原因码、安全工具名和目标类别投影到失败卡与过程步骤。仅能确认是工作区内普通文件时可提供校验后的工作区相对路径。原始参数、命令、diff、凭据与宿主绝对路径不得进入诊断投影。渲染器将原因码本地化。缺少可选字段的历史记录按已有类别或通用文案显示。审批与中断沿用当前 ACP 回调和 Core 结算。

### Item #374 · 外部 Worker 启动诊断

外部 Worker 及外部核验器采用同一 Core 准入边界，沿 ADR 144 区分稳定授权主体和实际派发父会话。兼容公共 `runtime_checkout_unverified`，另外投影可选的失败阶段、受控原因码和简短安全摘要。原始路径、驱动日志和凭据不进入摘要。仅已确认打开外部会话的 Run 可以标记进程会话存活。诊断与展示可使用已持久选型，启动后优先使用冻结的运行身份。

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

[ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 修订 D4 第 3、4 点。~~预览/提交 RPC、`operationId`、停稳后才提交、新线程、旧线程只读和新 Attempt 重新 Claim 保持。~~（2026-12-10 Item #327 废除其中用户对话线程的手动交接 RPC、拆分新线程与旧线程只读；Matter/Worker Run 的 `matter_handoff_run`、停稳后才提交、文件指针包与新 Attempt 重新 Claim 保持。）D6 的 Gate 1–5 编号、含义和通过标准不变。60 分钟空闲回收与 Gate 3 的 60 秒热空闲不是 Run 心跳租约。

<a id="item-327-seamless-runtime-switch-2026-12-10"></a>

## 2026-12-10 · Item #327 修订：废除对话级引擎强锁定与手动交接弹窗，确立原地无缝切换与后台静默上下文续接

项目主人于 2026-12-10 在 Item #327 明确拍板推翻 2026-12-07 方案 B（Item #218 `e3269`）中「对话发首条消息即强锁引擎 + 必须走手动『交接上下文』弹窗拆出只读新线程」的交互模型。该仪式过度暴露底层 session 隔离细节、显著增加用户心智负担并引发锁死副作用。本修订节自 2026-12-10 起生效，为对话级引擎切换的现行权威；代码实现、存量解封与真包验收随实际代码候选登记。

### 1. 前端零负担原地直接切换执行引擎

- **Bot 归属与默认配置保持**：保留「一个项目一位长期 Bot（Workspace / `SOUL.md` / 记忆 / Matter / 群身份归 Bot）」。桌面「设置 → Agent 运行时」与机器人设置抽屉的引擎配置继续作为「新对话默认引擎」（用于新建对话及派单缺省解析）。
- **彻底废除对话级锁定与手动交接仪式**：单条对话线程不再在首条消息后强锁死执行引擎。彻底废除：
  1. 锁标与锁定提示（`本对话已绑定`）；
  2. 引擎弹窗内的「交接上下文到其他引擎…」「使用其他引擎新开空白对话…」两行动作；
  3. 底部切换确认卡与手写 8 KB 交接预览弹窗；
  4. 因切换引擎而拆出新线程并把旧对话置为只读残片的机制。
- **原地即点即生效与动态头像角标**：用户在对话输入框底栏引擎/模型弹窗中点击任意已准入就绪引擎（`Peer Core` / `Codex CLI` / `Claude Code` / `Google Antigravity` / `Cursor Agent` / `OpenCode` / 其他 ACP），**当场原地生效**，下一条消息直接在当前对话内由新引擎响应。Bot 头像右上角品牌角标跟随当前活跃引擎动态刷新；切换回 `Peer Core` 时不叠加外部角标，保持纯净原版猫。模型与推理强度随当前所选引擎实例联动校验，保留当前输入框草稿、焦点与阅读位置。

### 2. 后端静默自动上下文续接与安全隔离红线

后端在隐藏 session 隔离细节的同时，100% 保留多引擎安全边界：

| 场景 | 后端会话与上下文处理 | 安全与隔离铁律 |
|---|---|---|
| **同引擎、同实例指纹连续回合** | 继续原生 `resume` 该引擎自己的 `sessionId` / `threadId`，零额外上下文注入、保留完整 prompt cache。 | 仅在引擎种类、实例 ID 与二进制/配置/账号指纹一致，且中间未插入其他引擎回合时允许原生 `resume`。 |
| **原地跨引擎切换（如 `Peer Core ↔ Codex ↔ Antigravity`）或同引擎二进制/配置指纹变更（如 `par → agy`）** | 后端自动为目标引擎开启干净的新原生会话。若对话已有历史内容且目标为外部引擎，则在切换后的首轮静默拼入 `≤ 8 KB`（≤ 8192 字节 UTF-8）脱敏可读上下文摘要（复原当前目标、关键决定、涉及文件、最近几轮可读对话摘要）。目标为 `Peer Core` 时直接原生读取对话历史，无需额外注入摘要。 | **严格禁止**把旧引擎原生 `sessionId` / `threadId` 传给新引擎；**严格禁止**在切回旧引擎（如 `A → B → A` 中间已插入 `B` 的回合）时盲目 `resume` 已过时的旧原生会话。摘要与续接载荷**绝不透传**密钥、API Key、凭据、隐藏推理链、旧 `PermissionGrant` 长期授权、审批票或大体积原始工具日志。切引擎后所有工具与写入仍按 Core `BotAccessPolicy`、作用域和有效 `PermissionGrant` 重新核对。 |
| **单次后台子 Worker Run / Attempt** | 单次执行生命周期内固定由派发时选定的单个引擎跑完，不中途热切子进程。 | 保留冻结的 `runRuntimeKind`、实例、模型/强度、账号代次、独立 Worktree、资源 Claim 与独立 Verifier。Matter 跨引擎续跑继续沿 [ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 的 `matter_handoff_run` 新建重新准入与 Claim 的 Run/Attempt，并保留旧 Run 事实。 |

### 3. 旧数据平滑兼容与解封

- 磁盘上历史上曾被标记为 `handed_off`、`legacy_mixed_readonly` 或带有旧 `lockedRuntime` 指纹的对话均**平滑解封**：
  - 保留原有对话 ID、完整历史消息及可追溯来源元数据（不删毁历史事实）；
  - 解除只读与引擎强锁拦截，允许用户在原对话中直接继续选择就绪引擎并发送消息；
  - 首次由新引擎或指纹变更后的实例接续时，按上表第 2 行的干净新原生会话 + 静默脱敏摘要（外部引擎）规则处理，不再因历史锁定态形成死胡同。
- 已入队的输入、在途 Run、未结算副作用及第 2 类未知效果（`unknownCalls`）仍按原记录与 [ADR 126](./126-execution-resource-claim-closure-and-unknown-retention.md) / [ADR 127](./127-unknown-outcome-reconciliation-and-delegated-resolution.md) 保护与对账，不因解封而重放或丢失保护。

### 4. 取代与保留边界对照

| 范围 | 2026-12-10 判定 |
|---|---|
| 2026-12-07 Item #218 方案 B 的对话线程首条消息强锁、`本对话已绑定` 锁标、手动「交接上下文」弹窗与两行动作、底部切换确认卡、拆分只读新线程、旧混用对话强制转只读 | **废除并取代**（以本节第 1–3 点为准）。 |
| D1 控制面归属、一个项目一位长期 Bot、L1/L2「新对话默认引擎」、内置全局 Peer Bot 仅内置引擎、L4 单次后台子 Worker Run/Attempt 冻结 | **保留**。 |
| D2 统一 RuntimeManifest、多实例 CAS 与四驱动；D3 设置一级入口、`RuntimePool` 60 分钟空闲回收、P0 探针可靠性与 `LoopbackGatewayBridge` | **保留**。 |
| D4 异构 Worker 派发/核验、`PeerControlMcpServer` 与 ADR 159 Matter 跨引擎 `matter_handoff_run` 文件化交接 | **保留**（明确限定于后台 Matter/Worker Run，不强加于用户对话线程）。 |
| D5 全驱动权限透传、三按钮审批桥与零密钥/零旧 Grant 透传红线；D6 五道零泄漏发版防线（Gate 1–5） | **保留**（M2 及后续候选的对话切引擎验收改按本节原地无缝切换、静默续接、防 `A → B → A` 过期 resume 与旧锁定态解封核对）。 |

### Item #376 · 异构 Worker 准入与终结（2026-12-11）

同引擎与跨引擎 Matter Worker 共用 [ADR 159 的执行租约与回执契约](159-matter-first-collaboration-bus-and-file-backed-handoff.md#item-376-worker-lease)。外部启动准备前获取当前 episode 的执行租约并立刻守卫心跳；心跳失败时取消 Worker 和新工具效果。确定的启动失败与执行结果未知按本 episode 证据收敛，保留未知效果的资源 Claim。一段执行只给原主对话一条权威失败回执，并让查看现场复用诊断。

### Item #380 · ACP Worker 的权限诊断与 MCP schema（2026-12-11）

受管 ACP Worker 持久化脱敏后的拒绝事实，保留工具身份、类别、原因、可公开目标、后续观察到的取消步骤和协议终止原因。协议完成与交付完成分别判定。阻塞拒绝导致零产出时，Matter 对同一 Run 展示该原因；没有观察到的路径、批次状态和权限投票不从空产出补造。

Antigravity 按需读取自身 MCP schema。仅当本会话挂载宿主的 scoped Peer Control 时，宿主才允许该进程读取已知 CLI 数据根 `mcp/peer_control/` 的直接普通 schema 文件或 `instructions.md`。文件须与当前投影的工具名一致，所有已上报目标须归一到同一个文件。保留符号链接、越界、凭据、其他 server 和写操作的拒绝规则。引擎回报的路径不能扩大目录授权。此规则不授权直接读取 `.peer-agent`、修改 Worktree 隔离或调用 MCP 工具；MCP 调用仍受自身 scope、Grant 和 Evidence 约束。

## 2026-12-11 · Item #381：受控 MCP 输出与安全拒绝

D4.4 的 Tool Result 记录真实 effect 结果，PostToolUse 独立审计输出准入。已知安全拒绝按稳定原因码和安全的 Evidence 引用投影到受控 MCP。被拦截的正文留在宿主受保护范围。断连或不可达才归为宿主不可用。凭据短前缀检测按 ASCII 标识符左边界识别独立凭据，保留常见分隔符上的凭据检测。D6 真包验收引用 ADR 159-G13 的失败 Run 接手及验收闭环。

### Item #397 · 账号目录与隔离探针（2026-12-12）

A 级，已接受（e6216）。补充 D1–D3。版本与协议 Schema 校验使用隔离临时 HOME。静默发现或按 kind 查询不得让未授权任意程序接触原生账号；缺少授权时提示“账号目录未验证”。用户启用并保存的 BYOS 实例才可按本机授权查询账号目录。保留临时 cwd、受控环境白名单、进程树回收和截止时间。网关与 BYOS 隔离。

账号查询与执行共用同一程序和原生配置解析，显式 configDir 校验并规范化后优先，其次允许继承的 CODEX_HOME 或对应引擎变量，最后原生默认目录。不得注入临时空 engine-config。登录态由引擎自行使用，Peer 不读、不复制凭据文件。设置、直聊与 Worker 再准入采用同一口径，权限桥和 Worker 限制不变。

以账号返回的可见模型为准，按游标有界翻页，循环、超限、超时、拒绝与错误帧给出可区分诊断，不当成成功或空目录。不得以离线定价表补型号、开放隐藏项。每模型保留真实档位及默认值，共同档位取交集。手动重检合并同源在途请求，成功整表替换，失败可保留旧值但明确标记不可依赖。

## 2026-12-12 · Item #433 · rc.55 契约对齐

- Peer → External 与 External → Peer 都按目标引擎重新准入历史。切换首轮只桥接有界、脱敏的可读历史，剔除推理片段、凭据、旧授权和原生会话身份。历史仅作上下文，不能授予权限或充当 Evidence。本轮用户明确提交的输入独立处理。私有会话和输入队列保留本地原始记录，历史过滤不回写原文。
- Shell Provider 在写入 `shell-artifacts/` 前对两路输出及元数据内的命令、预览与摘要复用送模的高置信度凭据脱敏规则。跨读取块先拼接再脱敏，预览在脱敏后截取。Unix 下 `stdout.txt`、`stderr.txt`、`metadata.json` 及 `project-runtime/<workspaceId>/input-queue.jsonl` 新建和替换均用 `0600`。
- 直接回合通过 `project.bot.decideApproval` 结算。显式批准用 `decision=approve, duration=once`，授权仅限一次。拒绝不支持的有效期（含 `session`、`always`、`task`），禁止静默降级。普通直接卡的 `deny` 接受 `duration=null` 或 `"denied"`，均无授权、无执行。专用能力可另有更严格的校验。
