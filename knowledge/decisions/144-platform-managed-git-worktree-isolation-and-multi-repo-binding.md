# ADR 144：平台托管的默认 Git Worktree 隔离与多仓目标绑定

创建时间：2026-12-02

最后更新：2026-12-15（Item #497 任务分支提交）。前次 2026-12-11（Item #374：Worker 派发准入与失败回执）

状态：Accepted（2026-12-02 项目主人在 Item #120 `e1586` 批准 D1–D5。Item #166 `e2384` 批准工作树 Shell 放行与审批镜像修订纳入 `v0.1.0-rc.51`。2026-12-07 Item #229 `e3513` 批准聊天输入框「工作树与基线」弹窗设计并启动施工。实现、合流和发布验收另记）

级别：A（原生派发与持久绑定、写权限作用域、资源准入及恢复）。包含 B 级宿主接线与 C 级诊断表达。

基线：Peer-Knowledge `origin/main` `ab5c31f`。Peer-Agent 固定源码 `dc3fc494dd28ecd19043d5b58c8c1b8d69459652`（rc.49），故障时活跃 Core 为 rc.48，两版都存在普通派发静默降级。 [Peer-Agent 固定源码树](https://github.com/ly-ccx/Peer-Agent/tree/dc3fc494dd28ecd19043d5b58c8c1b8d69459652) · [ADR 图谱](./00-adr-map.md)

## 1. 背景与源码事实

Item #120 的 Bot 注册在含七个一级仓库或 linked worktree 的聚合目录。主 Bot 通过普通 `spawn_session` 显式传入 `readOnly: false, isolation: "worktree"`，实际意图指向其中的 `Peer-Agent`。宿主把注册目录交给 Git 向上查找，准备失败后以 `executionIsolation: "none"` 绑定并启动。Worker 对同一父目录的结构化 Git 查询返回 `git_not_repository`，Shell 的 `pwd` 也确认初始目录是该父目录。现场记录只证实读取和探查，未发现该 Worker 写入仓库。该任务属于普通委托，无 `matterId`。同一事件中的 Evidence 结算竞态另行处理。

| 原生路径 | 审计基线行为 |
|---|---|
| 派发与准备 | `spawn_session` 支持 `auto / none / worktree`，缺省 `auto`，schema 无 `targetRepo` 和 `baseRef`。普通派发的 Adapter `Err(_)` 直接落 `none`。特定 retry、fresh follow-up 和 Matter 的准备错误会返回，但 Matter `auto` 也可能因 Git 预检为假而根本未进入准备。 [派发参数](https://github.com/ly-ccx/Peer-Agent/blob/dc3fc494dd28ecd19043d5b58c8c1b8d69459652/crates/peer-project-agent/src/provider.rs#L156-L206) · [准备与降级](https://github.com/ly-ccx/Peer-Agent/blob/dc3fc494dd28ecd19043d5b58c8c1b8d69459652/crates/peer-project-agent/src/supervisor.rs#L2187-L2277) |
| Worktree 身份 | Adapter 解析 checkout 根与当前 `HEAD`，detached 时把 SHA 填作旧目标分支值。任务分支为 `PeerAgent/task/<title-slug>`，同名可能复用已有分支。普通准备的目录复用快路只查 `.git` 是否存在。没有按聚合目录绑定子仓或解析显式命名基线。 [Adapter 准备](https://github.com/ly-ccx/Peer-Agent/blob/dc3fc494dd28ecd19043d5b58c8c1b8d69459652/crates/peer-project-agent/src/worktree.rs#L114-L191) |
| 运行与调度 | Native Worker 收到宿主选择的执行根，Shell 另有显式及会话 `cwd`。Rust 原生调度含全局配额和 `workspaceId` 槽位，槽位不能覆盖跨注册根的同仓资源冲突。Matter 另有真实 worktree 与冻结 SHA 的并发准入。 [执行根](https://github.com/ly-ccx/Peer-Agent/blob/dc3fc494dd28ecd19043d5b58c8c1b8d69459652/crates/peer-project-agent/src/supervisor.rs#L2437-L2453) · [Shell](https://github.com/ly-ccx/Peer-Agent/blob/dc3fc494dd28ecd19043d5b58c8c1b8d69459652/crates/peer-runtime/src/providers/shell.rs#L116-L161) · [Rust 调度](https://github.com/ly-ccx/Peer-Agent/blob/dc3fc494dd28ecd19043d5b58c8c1b8d69459652/crates/peer-project-agent/src/scheduler.rs#L258-L369) · [Matter 派发](https://github.com/ly-ccx/Peer-Agent/blob/dc3fc494dd28ecd19043d5b58c8c1b8d69459652/crates/peer-project-agent/src/matter/execution.rs#L468-L522) |

## 2. 核心决策

### D1 · 默认 Git Worktree 与结构化目标绑定

普通 `spawn_session` 与 `dispatch_matter_run` 的受管写任务走同一 Rust 目标解析和隔离准入。对可信 Git 目标，缺省 `auto` 准备独立 Git worktree，干净仓库也适用。显式 `worktree` 或宿主策略、并发及外部 CLI 写执行要求隔离时，严格执行 D2。显式 `none` 仅可用于既有明确获准的原地写路径，仍需确定目标、取得原地写授权并串行准入。隔离硬门优先。

- **单仓注册根。** 注册目录向上由 `git rev-parse --show-toplevel` 解析到唯一合法仓库且通过授权时，默认绑定该 checkout。调用方未传 `baseRef`、且该仓没有 Item #229 的持久默认起点基线时，以其当前已提交 `HEAD` 为基线。路径规范化覆盖 Git 返回的 repo root、gitdir 和 common-dir。祖先仓发现及持有注册路径本身均不授予额外读取或写入权。
- **多仓聚合目录。** 允许注册聚合父目录。宿主沿 Bot 工作区 Git 控件的目标语义有界枚举获准的一级子仓和 linked worktree，保留各 checkout 的路径身份。同一 common-dir 下的两个 checkout 仍可能有不同 `HEAD` 和合回目标。原生派发接受可选结构化 `targetRepo`（宿主验证的仓库目标引用）及 `baseRef`。只有候选集合唯一，或所传引用唯一匹配当前获准候选时，才可自动绑定。拒绝任意路径、越界链接、过期引用或无授权候选。候选发现失败、权限拒绝与已核实无 Git 候选分别处理。
- **基线。** 未指定时解析绑定 checkout 的 `HEAD`。2026-12-07 Item #229 修订该缺省：调用方未传 `baseRef`、且该绑定仓库已有聊天输入框持久化的默认起点基线时，自动创建托管 Worktree 优先采纳这份基线。明确指定命名 `baseRef` 时，宿主沿现有 ref、网络和凭证授权核对所请求的 ref。确需 fetch 且已获准时由宿主在 D3 的元数据锁下获取，解析为提交后冻结 `baseSha`。brief、聊天、Worker 输出中提及的目录、仓名或 `origin/PeerAgent/dev/0.1.0` 只作提示，不能自动授予路径、ref、网络或 fetch 权限。排队后 ref 移动不改变已冻结的 SHA。基线与合回分支分别绑定。选择或保存默认起点基线不改动主工作区当前分支。弹窗与触发器见文末 Item #229 修订。
- **Detached 与 unborn。** Detached checkout 有已提交 `HEAD` 时可建树，未绑定合法的命名合回分支则记录 `targetBranch = null`。其结果仍可审阅，合回之前须经现有授权路径取得明确目标并复核。Unborn checkout 的默认 `HEAD` 无法解析时阻塞，只有经授权且可解析到提交的显式基线才可继续。两者均不得把 SHA 当作目标分支名。

宿主在现有任务交付绑定及其版本内持久化下列字段。Matter Run 引用该绑定的已核实 Git 血统，Desktop、Native CLI/TUI 和主 Bot 消费同一份 Core 投影。

| 字段 | 契约 |
|---|---|
| `requestedIsolation` | 保留请求 `auto / none / worktree`，省略时记录 `auto`。旧任务没有可信请求事实时保留缺失。 |
| `effectiveIsolation` | 只有宿主核实真实 worktree 后才写 `worktree`。`none` 表示已准入的无 Git worktree 执行。等待目标、验证或恢复时尚未核实的结果保持缺失，不能填 `none`。 |
| `repoCommonDir`、`repoRoot` | canonical Git common-dir 资源身份与被绑定目标 checkout 的 canonical 根。只在相应事实通过宿主校验后保存。 |
| `baseRef`、`baseSha` | 宿主核准的基线引用（缺省为 `HEAD`）与实际解析到的完整、不可变提交 SHA。恢复和 Evidence 沿用冻结 SHA。 |
| `targetBranch`、`taskBranch` | 经宿主核对的命名合回分支或 `null`，及实际任务分支。冻结只读审阅可没有任务分支。 |
| `executionRoot` | 已准入并规范化后的实际执行根。它可能是受管树或已授权的原地根。未绑定时不提供可启动路径。 |

结构化目标绑定提供身份，实际动作仍走 capability 与权限准入。复用原只读 Git 的身份、脱敏和行动权约束。 [ADR 106](./106-readonly-git-and-delegation-capability-admission.md) · [ADR 92](./92-scoped-permission-inheritance.md) · [ADR 101](./101-bot-owned-access-policy.md)

### D2 · 隔离准备失败的可重试阻塞态

显式 `worktree`、可信 Git 目标的默认 `auto`，以及其他必须隔离的情况，准备或执行前复核失败时保持任务 `blocked`。目标缺失或歧义时投影为待绑定目标（`needs-target`）。`git_not_repository`、未授权或失效目标、无有效基线、unborn `HEAD`、分支冲突、磁盘及权限错误都禁止降级原地写。宿主先落阻塞事实与回执，再继续接收输入。此时无 Worker 写执行、无成功隔离标记。若准备已有部分 Git 或文件系统副作用，原操作身份和保护由 D4 对账。

`auto` 仅在宿主确认注册目录为合法纯非 Git 工作区（自身非 Git，且有效发现范围内无子 Git 候选）时，可按既有授权走原地串行写，显式展示 `effectiveIsolation: "none"`。多仓有歧义、发现不完整或不可证明无候选时保持阻塞。显式 `worktree` 在纯非 Git 工作区也受阻。

沿用宿主阶段化诊断和同源任务投影，提供 `stage`、`reasonCode`、脱敏后的输入路径或仓库引用、`requestedIsolation`、`effectiveIsolation`，以及当前支持的恢复动作。区分发现、基线解析、准备、核实、资源等待及合回阶段。候选与路径详情仅在读者已获准的范围内返回，过滤凭证、原始 Git stderr 中的敏感参数及未获准路径。Desktop 与 TUI 在既有任务详情或 Matter Run 显示相同事实，阻塞摘要说明原因和下一步归属。主 Bot 可在当前授权内从已验证候选纠正结构化参数，真实仓库取舍或新增授权才沿原问题或审批入口请用户决定。收到参数或决定回执后复核当前任务版本和权限并重排，协同记录分别反映接收、核实和生效。仅实际待用户决定的事项叠加 `needs-you`。 [ADR 85](./85-project-agent-hosts-inputs-and-surfaces.md) · [ADR 143](./143-worker-parent-autonomous-escalation-and-coordination.md) · [Peer 人机交互契约](../specifications/peer-human-agent-interaction-contract.md)

目标 checkout dirty（含暂存、未暂存或未跟踪变动）时，照常从已提交 `HEAD` 或已核实的 `baseSha` 创建干净新树。任务元信息和界面标明「主目录未提交本地修改未纳入本次隔离树」。状态探查不完整时显式保留未知。平台禁止为准备或清理私自对用户主树执行 `git stash`、`git checkout`、`git reset` 或覆盖未提交内容。若以后纳入未提交修改，须另立明确由用户确认的快照流程。只读审阅继续走 ADR 141 已实现的冻结 SHA 路径，相关读权限仍须逐次准入。 [ADR 141 D3](./141-bot-matter-brief-work-panel-and-thread-architecture.md#d3--以真实-worktree-隔离决定并发)

### D3 · Rust 控制面、实际写作用域与共享资源

`peer-project-agent` 的 Worktree Adapter 与 `SessionSupervisor` 统一负责目标校验、准备、实物核验、资源占用、恢复、handoff 和清理。`peer-runtime` 以同一份已核验绑定和当前授权构造 `Capability Projection`、`PermissionGrant` 的实际写作用域（effective write scope）。Native Worker 与外部 CLI 的执行根及准入从该绑定产生。外部 CLI 写执行继续遵守 ADR 135 §4.2 的强制隔离、审批桥接和取消域。 [ADR 135](./135-editorial-cat-avatars-inline-worker-stream-and-pluggable-cli-executors.md)

- **工具边界。** 所有路径访问先按当前能力与读写授权检查，包括绝对路径、相对路径、父目录穿越、symlink 指向与替换、Shell 显式或持久 `cwd`、命令内 `cd`、外部 CLI 与其子进程。写入只可落在已批准且受相应保护的写作用域。附加获准的任务资源也须绑定执行身份及资源 Claim。注册父目录、相邻仓库、主 checkout 和 Git 元数据不因选择了一个目标而自动进入 Worker 的写作用域。
- **执行约束。** 初始 `cwd` 只定位进程入口。沙箱或同等机制实际强制范围后，界面才可报告该保护。平台无法硬性约束任意 Shell 或外部进程时，沿现有权限门与审计处理可准入能力，并明确其约束；若策略要求可强制的跨根写隔离，限制为可核验的受控工具，或阻塞不满足条件的能力。禁止用启动目录或审计记录代替硬隔离证明。
- **Git 元数据。** 共享 common-dir 下的 refs/objects、worktree 增删、分支管理和主树合回由 Rust 控制面统一执行，在对应资源 Claim 与 common-dir 锁内更新。Worker 需要提交到任务分支等写动作时走宿主受控路径，权限限于已绑定目标、分支及获准操作。
- **构建与运行资源。** 只读内容寻址缓存可以共享。可写 `target/`、`node_modules`、临时产物与状态目录按任务隔离，或使用显式资源键做互斥与配额分配。dev 端口也须按任务分配或互斥。核对实际解析路径、监听目录和子进程传播，防止并行构建互踩或任务写入触发主 checkout 上的 dev server 意外重载。

[ADR 145](./145-main-bot-full-tool-parity-and-autonomous-delegation.md) D4 将主 Bot 直接写及新旧 Worker 接入同一原子 Claim 域，沿用本篇的 `repoCommonDir`、`repoRoot`、`executionRoot` 与实际写作用域。共享 Git 元数据由 Rust 控制面按本节准入，通用 Shell 和不透明本机写 MCP 按可达受管资源保守占用。

**Item #374（2026-12-11）· 派发来源准入。** 外部 Worker 的授权主体保持工作区 Bot 的稳定 `agentConversationId`，工作会话保留实际派发对话和因果锚点。Core 在启动前读取持久父会话，核验其是授权根、共享同一授权根且同工作区的合法直连 handoff，或同一 Bot 的受管 Matter 线程且与当前 Matter / Session / epoch 的 Run 绑定一致。缺失或越界的父会话必须拒绝。继续验证受管 checkout、linked Git 元数据、设备和 inode、作用域、Plan / attempt、租约与 Claim，再进入既有权限和 Evidence 链。

#### 工作树 Shell 放行与逐次审批

Item #166 `e2384` 修订 rc.51 审计基线中无 OS 文件系统沙箱即要求工作树非 `echo` 命令逐次审批的规则。范围为已绑定并核实独立工作树的可写 Worker，包括普通委派与 Matter 写 Run。

- **所有档位先执行硬拒绝与风险分类。** `cwd` 越出 `deliveryBinding.executionRoot` 时以 `cwd_outside_execution_scope` 直接失败。保留 `scoped.rs` 和风险分类器的原有检查与分类结果。裸 Git（含 `git reset --hard`）、`sudo` 等特权命令、`rm` 等破坏性命令、嵌套 Shell、后台模式、不可核查语法，以及未分配的共享构建或开发服务路径、端口等均在审批前直接拒绝。Pre-tool Hook `Deny`、资源 Claim 冲突和只读模式（含 `read_only_research`）继续按原边界拦截。`direct_background`（如 Routine）的既有约束继续适用。
- **完全访问。** 用户明确选择 `FullLocal` 后，合规的 `local.shell.exec` 通过全部前置检查、未命中 Hook `Ask`、也未被重签时的作用域复查或既有后台规则拦下，Host 即按主 Bot 前台 `FullLocal` 语义为该调用自动签发本次 Grant。适用示例包括 `pwd`、`cargo test`、`pnpm build`，构建仍须满足本节资源分配要求。Grant 审计用 `local_access_level_full_worktree_unboxed` 或等价的明确标记，记录工作树执行范围及当前缺少 OS 级强制隔离的事实。执行前仍须按当前策略和实际调用复核 Grant。
- **逐次审批。** 在启用 OS 文件系统沙箱前，`AskBeforeLocal` / `WorkspaceAuto` 下工作树内的 Shell 调用除纯无害 `echo` 外均须逐次人工审批。纯无害 `echo` 仅免除无沙箱子进程审批门。Hook `Ask` 在任何档位触发时都须人工决定。上述需逐次决定的工作树 Shell 调用仅支持 `allow_once` / `deny`，不得签发 `session_key`。Direct 与 Worker 审批镜像的详情和选项按 [ADR 148 D4](./148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md#审批详情与可用决定) 由 Host 提供。
- **约束披露。** 底栏「完全访问」提示须说明自动放行限于已准入调用，硬拒绝、Hook 询问、重签复查与后台例外仍适用，并反映当前工作树 Shell 缺少 OS 级强制隔离。后续独立的 OS 级执行沙箱 ADR（按 ADR 图谱顺延）落地时，为自动放行叠加内核级文件系统与进程隔离。

#### Item #497 · 托管任务提交（2026-12-15）

仅已核实独立工作树的本机可写委派 Worker，在 FullLocal 下可按调用签发一次 `local.git.commit_task` Grant，原因记为 `local_access_level_full_task_commit_unboxed`。要求 FileWrite、进程复核标志和已绑定的 Git 共用目录资源，排除额外单次、范围或破坏性复核。其他档位仍逐次审批。远程、重签、后台 Routine、只读探索者和未知进程能力均不适用。所有档位禁止会话复用与永久允许。

Vault 按宿主绑定的源仓库 RepoIdentity 匹配该能力的 AskFirst 或 Deny。PreToolUse 询问与拒绝仍优先。执行前及执行中继续校验策略、仓库、工作树、私有索引、候选树扫描、Hook 与任务分支条件更新。合回独立决策。工作树 Shell 继续遵守 ADR 156。

### D4 · 稳定身份、跨工作区 Claim、合回与清理

**准备与恢复。** 继续使用 `<DATA>/goal-plans/worktrees/...`。为新任务保存稳定分支 `PeerAgent/task/<slug>-<durable-id>`，后缀来自任务的短耐久唯一标识，宿主检查名称冲突后方可创建。标题变更不重算分支，独立派发或 fresh supersedes 使用新身份。同一准备重试或原任务恢复以原身份对账并幂等复用。复用前检查 canonical `executionRoot`、`git rev-parse --git-common-dir` 及 Git 的 linked worktree 登记、目标 common-dir、预期 `taskBranch` 与冻结 `baseSha`。初建核对树以指定提交为起点，恢复核对创建记录及可证实的提交血统，允许同一任务已有提交。仅存在 `.git`、同名分支或某个可读取目录不足以复用。核验失败保持阻塞，保留现场。旧绑定按原记录读取及验证，已在运行中的 in-place 任务绝不热切执行根。新绑定的启用受单写者与 writer floor 控制，旧数据缺字段不得补造执行或权限事实。 [ADR 88](./88-project-agent-execution-continuity.md) · [ADR 131](./131-native-cli-contract-storage-and-recovery.md) · [ADR 138](./138-project-bot-unified-scheduling-followup-and-natural-reply.md)

**资源 Claim。** 复用设备级资源账本和宿主准入。以 canonical Git common-dir、checkout 路径、目标分支及共享资源键表达冲突域，以执行 generation 及其归属约束占用、更新与释放。不同 `workspaceId`、Bot 或路径别名指向同仓时仍冲突。启动前原子取得所需 Claim，晚到的旧 generation 回执不能释放新写者占用。common-dir 管理操作锁与任务树写 Claim 各保护对应资源，因此不同隔离树上不存在冲突的执行仍可按全局及任务配额并行。handoff 另取主 checkout 及目标分支写 Claim，并在实际更新 Git 元数据时持相应 common-dir 锁。进程中断、部分准备或合回效果未知时先按已持久化的操作身份对账，遵循既有停稳、保护与受控闭包规则。 [ADR 116](./116-session-control-and-resource-settlement.md) · [ADR 126](./126-execution-resource-claim-closure-and-unknown-retention.md) · [ADR 127](./127-unknown-outcome-reconciliation-and-delegated-resolution.md)

**直接回合争用。** 直接写先占时，原地 Worker 保持排队并复验后继续。Worker 先占时，主 Bot 收到结构化资源冲突，可答复或显式请求独立 worktree。后者按 D2 记录 `requestedIsolation` 和已核实的 `effectiveIsolation`，准备受阻时禁止原地回退。未知结果沿本节及 ADR 126 / 127 保护原作用域。 [ADR 145 D4](./145-main-bot-full-tool-parity-and-autonomous-delegation.md#d4--写操作对称-claim-与-adr-144-worktree-协同)

**合回。** ~~先为实际任务提交和冻结基准保存可核验的 diff 与测试 Evidence，再依既有 policy 或用户确认执行 handoff。~~ 2026-12-08 ADR 159：交卷时由宿主按冻结 `baseSha` 直采 `runs/<runId>/diff.json`。合回本身仍依既有 policy 或用户确认，关单交易不自动 merge、push 或删除 Worktree。持 Claim 复核目标 checkout 和命名分支、预期目标 tip、任务血统、权限和双方干净状态。分支或预期 tip 漂移、主树 dirty、出现 merge 冲突均停止本次合回，保留任务树和具体的脱敏原因。在本次操作开启 merge 并失败时安全 abort，核实主 checkout 恢复到操作前状态后才发出已回滚回执。无法证实 abort 或操作结果时进入原资源对账，保留保护和现场。禁止 force、覆盖主树、私自切换分支或将本地 handoff 当作 push 授权。结果可审阅、签收与已合回各有回执。 [ADR 141 D4](./141-bot-matter-brief-work-panel-and-thread-architecture.md#d4--有据交付与-needs-you-快捷决策)

**生命周期。** 仅在执行已停稳、产物可审阅或已交付（或有明确弃置回执）、树中无未保存或未提交内容、且无需恢复时，才在宿主锁下执行清理。取消、流程终态或进程退出本身不足以证明可删除。脏树、清理结果未知或恢复待决保留现场。清理完整保留原 Evidence、交付回执与历史恢复记录。重启按原操作身份复核，避免重复建树、合回或清理。

**Matter 取消与清理。** 显式请求 `matter_cancel(cleanup_worktree: true)` 时，宿主先停稳当前 Run，再按活跃 Run、已记录取消目标、关联 Run 从新到旧的顺序检查托管工作树。相同会话只检查一次。无强制授权时遇到脏工作树即停止清理，后续使用新的幂等键重试。只有显式 `force: true` 才授权弃置已停稳、绑定及 Git 身份均已核验的隔离工作树内的未决写入。历史 `write_scope_changed` 失败留下的未知标记，须由同一原生 Worker Run 和 attempt 的持久停稳证明消歧，且无待决工具、未知用量或资源 Claim。对账随持久清理操作记录，保留历史失败、交付和 Evidence。无强制授权时保留现场，回执说明确认后以新幂等键重试。运行未停稳、确有未知效果、主 checkout 的 Git 操作未收尾，或同仓仍有待对账的持久 Git 操作时，继续保护原资源。历史 Run、交付与 Evidence 保留，重复清理返回既有资源的已清理状态。

**临时分支。** 在同一宿主管理锁、资源 Claim 和持久清理操作下，工作树目录及其 Git 登记清理后，才处理该计划创建的本地任务分支。宿主核对授权仓库、规范路径、Git ref、分支血统及由计划耐久标识生成的分支名，并保护任何 checkout 正在使用的分支。比较分支 tip 与冻结基线，零新增提交的任务分支可删除。有新增提交时保留分支，除非当前调用通过显式强制弃置授权。手动移除目录后的重试也走原绑定和上述检查。保留兼容的 `worktreeCleanup` 与 `worktree` 字段，追加 `branch`、`branchDeleted`、可选 `branchReason`，多个目标的分项回执放在 `targets` 中。

**Matter 上限。** 保持 ADR 141 Phase 2 单 Matter 最多 **1 写 + 1 冻结审阅/补测**，后者使用 ADR 141 的独立冻结路径且不能读写 Run 的活工作树。缺实物隔离按 ADR 141 串行运行依赖变动的审阅与写 Run，纯调研仍受原限制。跨 Matter/普通任务继续按各自配额与资源冲突准入。ADR 141 Phase 3 的不重叠树多写是后续方向，开放单 Matter 多写须独立 Accepted ADR。 [ADR 141 D3](./141-bot-matter-brief-work-panel-and-thread-architecture.md#d3--以真实-worktree-隔离决定并发)

### D5 · 实施分期与验收

| Peer-Agent 分期 | 范围与交付门禁 |
|---|---|
| Phase 1 · 绑定与显式准入 | 接通原生普通及 Matter 派发、`targetRepo / baseRef`、持久绑定、稳定任务分支、执行前验证及可恢复的非静默阻塞。沿 Desktop/TUI 既有详情投影目标、基线、隔离、dirty 提示与恢复动作。Phase 1 仅投影实际已验证的保护，保留已知冲突的串行准入。 |
| Phase 2 · 作用域与生命周期闭环 | Runtime 从绑定构造实际写作用域、按执行器落实约束，补齐跨 `workspaceId` 的 common-dir Claim、可写产物与 dev 资源治理、handoff 复核及清理和重启对账。跨根强制保护及新增并发只在对应路径通过验收后启用。优先沿现有投影、控制、资源账本和恢复入口接线。 |

验收使用真实临时 Git 仓与 linked worktree，经 Rust Supervisor、Runtime、Desktop/Core 和 Native TUI 正常入口。对并发和中断用可控交错核对真实 Git 状态、资源账本、权限回执和 Evidence。实现时按已有体验矩阵登记受影响的任务和 Matter 详情，使用现有 Frost 与披露、焦点、滚动和减少动效接缝。 [Frost 体验规范](../specifications/peer-product-experience-standard.md) · [产品体验开发规程](../../playbook/product-experience-development.md)

| 场景 | 必须观察到的结果 |
|---|---|
| 单仓 clean / dirty | 普通与 Matter 写任务缺省 `auto` 均建新树。没有 Item #229 默认起点、且调用方未传 `baseRef` 时，用注册 checkout 的提交作基线。主目录、HEAD、index、暂存及未跟踪内容全部保留。dirty 提示在两端读到同一事实。 |
| 输入框默认起点基线 | 已保存的每仓默认起点在调用方未传 `baseRef` 时成为自动开树基线。主工作区当前分支、HEAD、index 与未提交内容保持不变。有活跃工作树时底栏显示工作树数量；空闲单仓显示基线简称；空闲多仓显示仓库数量。 |
| 聚合目录 | 单一获准候选和显式唯一结构化目标可绑定。多个候选、无权、过期、越界链接或同 common-dir 的两个 checkout 未消歧时阻塞。复现 Item #120 的显式 `worktree` 参数，确认从不在聚合目录启动 Worker。 |
| 纯非 Git 与发现异常 | 已核实非 Git 的 `auto` 经授权原地串行并显示 `none`。显式 `worktree`、策略强制隔离或发现范围不完整时阻塞。 |
| Unborn / detached HEAD | 无有效提交的默认基线阻塞。Detached 已提交基线能建树，未获命名合回分支时无法执行 handoff，允许在获准后复核目标。 |
| 命名、非 HEAD 或远端基线 | 本地 HEAD 与目标 ref 不同，树实际以冻结 SHA 开始。ref 后续移动不漂移基线。缺 ref、未授权 fetch 或文本中的引用均无法触发无权动作或原地执行。 |
| 同名并发与回放 | 同标题的独立任务各有唯一分支与路径。相同操作重放沿用原身份，外部同名分支或伪造 `.git` 目录受阻。 |
| 准备错误与重试 | 注入分支冲突、磁盘、权限、撤权及部分创建故障。落结构化阻塞并保全原因，纠正后经重检只启动一次，未取得的实际隔离一直留空。 |
| 同仓双 `workspaceId` | 路径别名与 linked worktree 解析到同 common-dir。冲突元数据及 handoff 串行，不相关任务树可按配额执行，旧 generation 回执不能释放新占用。 |
| 跨根访问与实际保护 | 受控文件和 Shell 测试绝对/相对越界、symlink、显式/持久 `cwd`、`cd`、外部 CLI 和子进程。受限执行拦截越界写，缺强制保护时按权限门限制能力并如实投影。 |
| rc.51 工作树 Shell 与审批 | 普通可写 Worker 与 Matter 写 Run 在 `FullLocal` 下连续运行合规 Shell，各次取得带工作树范围与无 OS 沙箱标记的 Grant。`AskBeforeLocal` / `WorkspaceAuto` 下非纯无害 `echo` 及各档位命中 Hook `Ask` 的调用均逐次审批，无会话复用。按 D3 核验各档位的硬拒绝、风险分类、重签复查和后台限制，硬拒绝的调用无审批、无派发。待批时改档使旧请求失效。镜像详情与按钮按 [ADR 148 D4](./148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md#审批详情与可用决定) 验收。 |
| 构建、临时目录与 dev 端口 | 同仓并行构建的可写目录经校验相互独立，或按已登记键互斥。端口占用有明确回执，任务写入不意外重载主 checkout 上的 dev server。 |
| 重启、停止与存量 | 在准备前后、写入后、合回及清理交界重启。经实物、基线、权限及 generation 核验才恢复，保留未知效果及历史，已有 in-place 执行根不变。 |
| Handoff 成功与冲突 | diff/测试 Evidence 早于获准合回。目标分支或预期 tip 漂移、dirty、merge 冲突时保留任务树，abort 后验证主树恢复。abort 失败保留原 Claim 并进入对账。 |
| 清理 | 停稳、可审阅或明确弃置且无待恢复或未保存内容时可清理。无明确授权时保留脏树和未决隔离写入。Matter 强制弃置须核验原 Run 停稳、工作树身份和资源 Claim。主 checkout 上的未完成 Git 操作与未确认的执行效果继续受保护，删除后仍可追溯 Evidence、交付和恢复。 |
| Matter 并发上限 | 真实隔离可同时运行 1 写与 1 冻结审阅，审阅绑定冻结 SHA，不能读取活写树。第二个写 Run 或第二个冻结审阅不能同时启动。 |
| Desktop / TUI 同源 | 同一阻塞版本显示相同 `stage / reasonCode`、请求与实际隔离、已授权目标及可行恢复动作。验证目标选择、纠正、重连、迟到投影和权限撤销。协同记录仅呈现有回执的事实。 |

单 PR 按变更执行 L0 定向验证与 L1 检查，最终组合候选执行 L2，记录真实宿主的恢复证据及发布回执。

## 2026-12-03 · 统一任务手册衔接

[ADR 147](./147-unified-matter-dossier-default-intake-and-verified-closure.md) D1、D2、D4、D5 将本 ADR 的真实隔离与 Git 血统用于任务书默认写 Run、可读诊断和交付物。并发、Claim、未知保护、合回与清理仍适用本 ADR 的原生门。

## 2026-12-03 · 持久化同事工作台衔接

群来源和 Page 挂载的底层写入继续校验受管工作树、实际仓库身份、Claim 与合回边界。 [ADR 148](./148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md)

## 2026-12-07 · Item #229 工作树与基线弹窗

Item #229（`e3513`）已批准设计稿并启动施工，代码与发布验收另记。聊天输入框底栏的 Git 入口收口为两段式「工作树与基线」弹窗。本段修订 D1「基线」在调用方未传 `baseRef` 时的缺省，以及底栏对主工作区分支的呈现。

1. **正在运行的工作树。** 实时展示当前 Bot 的托管隔离 Worktree，包含仓库、分支、基线与改动数。点击后定位右侧工作现场。没有活跃工作树时用一句诚实说明，不编造空列表。
2. **默认起点基线。** 每个绑定仓库一行。行内选择远端主线或列车基线，持久化为该仓后续自动创建托管 Worktree 的默认 `baseRef`，并优先于未指定时的 checkout `HEAD`。调用方显式传入的 `baseRef` 仍优先。两者都没有时，仍按 D1 解析绑定 checkout 的已提交 `HEAD`。选择或保存这份基线只更新默认起点，绝不改动用户主工作区的当前分支，不在主目录执行 `git checkout`，也不新建并切换分支。

弹窗移除本地废弃分支大列表、手工「新分支名 + 新建并切换」，以及主目录 `↑/↓` 脏状态。

底栏触发器随事实切换文案。有活跃工作树时显示 `{N} 个工作树`。空闲且只绑定一个仓库时显示该仓基线简称。空闲且绑定多个仓库时显示 `{N} 个仓库`。

这份默认起点不授予 fetch、合回或主树写权限。确需解析远端 ref 时，仍走 D1 的现有 ref、网络和凭证授权。只读仓库身份继续沿用 [ADR 106](./106-readonly-git-and-delegation-capability-admission.md) 的 `local.git.query`。

<a id="adr159-revision-2026-12-08"></a>

## 2026-12-08 · ADR 159：diff 载体

[ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 修订 D4 的可核验 diff 与 D5 里依赖该 diff 的验收观察。受管 Worktree、冻结 `baseSha`、稳定任务分支、脏树不删、Item #229 默认起点和执行 Claim 保持。模型不能作者冒充 `diff.json`。采集失败记 `diffStatus: unavailable`，不把 Run 判成失败。

### Item #376 · Worktree 启动与回收边界（2026-12-11）

受监督 Run 排队时只登记工作树绑定和当前 episode。外部 Worker 在获得执行槽位并通过基础校验后取得短执行租约，心跳覆盖启动准备、工具准入和运行。核对 workspace、Matter、session 和 epoch 后才允许执行。启动前确定失败释放租约；有未知执行效果时保留 Worktree/Claim 和 Evidence，由已有资源对账路径解决。租约回收和晚到终结不得覆盖另一个 episode。详见 [ADR 159 的 Item #376 修订](159-matter-first-collaboration-bus-and-file-backed-handoff.md#item-376-worker-lease)。
