# ADR 152 · 运行时瘦身、进展驱动执行与 Bot 自治

创建时间：2026-12-05

最后更新：2026-12-08（ADR 159 确认相同调用指纹取代问答轮次硬顶，压缩保留文件指针。D1 与护栏 4 保持。前次 2026-12-07）

状态：Accepted。项目主人于 2026-12-05 在 Item #181（`e2738`，方案 B）批准退役全局 Evidence 账本，并在 Item #182（`e2745`）批准框架核心可用性改进。D1–D5 纳入 `v0.1.0-rc.52`。代码实施、存量恢复和发布验收随实际候选登记。

级别：A。涉及宿主执行事实的存储归属、运行时准入、Bot 调度授权与跨项目上下文。

关联 [ADR 88](88-project-agent-execution-continuity.md)、[ADR 95](95-progress-driven-execution-policy.md)、[ADR 146](146-builtin-global-peer-bot-and-cross-project-concierge.md)、[ADR 147](147-unified-matter-dossier-default-intake-and-verified-closure.md)、[ADR 148](148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md)、[ADR 150](150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md) 和 [ADR 151](151-inter-bot-mail-targeted-broadcast-and-host-resource-lease.md)。

## 1. 实机问题与源码基线

Peer-Agent 源码基线固定为 `PeerAgent/rc-52-train @ fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927`。生产数据及用户可见症状来自两项 Item 的实机记录。文末源码锚点记录该提交中的具体路径和行为。

| 问题 | 实机观察与对应源码 |
|---|---|
| 全局账本随普通对话增长 | 生产环境 `~/.peer-agent/goal-plans/evidence-index.jsonl` 三个月增至 **80.60 MiB、93,146 行**。39% 为无 `planId` 的普通 `read_file`、`list_files`、`bash` 流水，只有 2.8% 含真实 `userArtifacts`。工具结算路径调用 `EvidenceIndexStore::register`，验收等读取路径经 `find_snapshot`。固定基线中，注册持锁从文件头线性查找并复核文件版本。查找线性扫描时累计全范围 SHA-256，在 Windows 或扫描期间有追加时由 `verify_bytes` 复读全范围。后续快照复核 `verify_proofs` 另外按命中记录的字节范围验哈希。实机归因将反复扫描与 Daemon 高 CPU、**1.13 GB 常驻内存**膨胀关联。 |
| 运行中被硬截断 | 主 Bot 用户回合默认 14 轮、28 次工具，Wake 8 轮、16 次工具。Worker 默认 64 轮。委派 Verifier 有累计 128 次工具的硬顶。实机中主 Bot 排查代码遇到第 28 次额度截断，只能报告「读取和核对的操作额度用完了」。长任务 Worker 也会在 64 轮时被截断。 |
| Bot 无法给自己排程 | `RoutineService`、`RoutineStore`、Core RPC、Daemon 定时唤醒和 Desktop `WorkspaceRoutines` 已有。`ProjectCapabilityProvider` 的 manifest、prepare 与分派缺少全部 `local.routine.*`，用户会收到「我没法定时醒来」。 |
| 全局 Peer 失去列表和连续性 | `runner.rs` 在观察跨项目后跳过 `remember_calls`，`use_memory == false` 的无记忆直接请求或 PolicyGate 重试再经 `safe_history` 丢掉本轮真实配对。实机连续 14 次 `list_project_bots` 后仍报告看不到列表。`runner/history.rs` 裁掉带 `crossProjectObservation` 的历史回复。`global_tools.rs` 的 `public_text` 命中反引号、花括号、分号或缩进便丢弃整条摘要。列表虽已有实体状态和活动条目，仍缺各 Bot 的当前执行阶段与摘要。 |

## D1 · 退役全局 Evidence 账本

撤下 `goal-plans/evidence-index.jsonl`、`EvidenceIndexStore` 及其快照、全文件 SHA-256 和记录证明链，移除所有实时写者、读取者及派生全局索引。独立 Evidence 概念退出新增执行契约，现有验收、产物与截图只依赖下列两个宿主不变量。

1. **宿主权威执行记录与产物归属（Local Tool & Artifact Provenance）。** 宿主结算执行时把真实 `toolCallId`、`toolName`、`status`、`artifactRefs` 与 `userArtifacts` 随所属 `conversations/<id>.jsonl` 写入。Plan/Matter 状态记录以现有结算和交易 seam 持有已绑定的执行身份、结果版本和产物引用。模型自报、自由路径、任意 URL 和伪造字段均没有写入或授权效力。验收、Matter 交付物展示和 ADR 151 `bot_bus` 按宿主解析出的当前会话或获准关联 Plan/Matter 直接查证，以既有稳定键 O(1) 查找或只读该对象的有界记录。发送 mail、reply、broadcast 时验证每个 `artifactRefs` 的归属，未知引用按原拒绝语义处理，收件方读取继续独立核对权限。现有独立 Verifier 直接核对冻结候选、实际结算和产物。
2. **截图时效回执（Visual Epoch Receipt）。** 浏览器及桌面预览的 `local-web-ui-artifact://` 必须经 `PolicyStore::verified_goal_image` 直接核对会话、调用、Grant、产物及其宿主回执所绑定的 `plan_id`、`document_epoch` 和 `target_generation`，并和当前验收目标比对。导航、目标重建、代次漂移、复用其他 Plan 或伪造引用均拒绝。沿 [ADR 149](149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md) 的目标和截图权限链读取产物。

**升级与恢复。** 新版启动后一次性安全归档或清理遗留账本。收束旧写者并按现有数据根写入代次排除并行旧宿主。归档操作仅移动经核对的本地常规文件，禁止跟随符号链接、覆盖已有归档或读取其记录。原路径缺失、已归档或中断后的重试均须幂等。从切换起，包括归档失败和恢复时，禁止向该文件追加或扫描，不准把归档接回运行时。记录迁移收据与具体失败。旧引用仅在对应会话或 Plan/Matter 的权威事实可验证时解析，无法确认的引用保留历史原值与未知/缺失状态，沿现有补核或合法豁免恢复。历史签收、原执行记录和授权义务不得被清除或重放。回退须使用认识新记录并遵守写入代次的版本。

**适用修订。** ADR 88 的持久执行引用、ADR 95 的分片结算引用、ADR 147 D2/D3/D5 的验收和交付来源、ADR 150 的 Harness 回执、ADR 151 的 `artifactRefs` 校验，均改用上述记录。四层用量账本、显式预算、PermissionGrant、Claim、未决副作用、独立核验和 Matter 逐项关单规则继续生效。

## D2 · 默认按实际进展持续执行

主 Bot 直聊（含 Matter）、Worker、Verifier 和后台 Wake 去除框架默认的累计步数、工具调用次数及回合硬顶。生产默认 `max_rounds = None`、`max_tool_calls = None`、`max_turns = None`，删除 Verifier 按 16 次单批或 128 次累计工具调用提前拒绝的默认计数门，输入和资源仍走现有有界校验。保留真实调用计量与安全让出所需的可续接检查点。工具结果被动截断的补读 `read_tool_result` 永不计入执行次数限制或停滞判罚，且重复补读自身不能作为新进展。

| 护栏 | 宿主契约 |
|---|---|
| 1 · 停滞与死循环检测 | 各驱动消费同一宿主进展策略。按 Run/attempt 记录有界窗口，规范化 `(tool, canonical_args)`，比对实际返回对象身份、结果或错误指纹。读取新文件、产生可验证的代码变更或推进真实状态可续跑。连续相同调用且相同错误或结果（例如 3 次），或同类失败且连续多轮零有效进展（例如 5 轮），先给一次结构化软提醒，引导转换方法或基于现有结果收尾。提醒后仍无进展，以 `execution_stalled` 终止出问题的执行分支，持久记录卡点、最后进展和可核对的执行身份，并向用户或父 Bot 如实报告。随机 ID、时间、重启、换叙述、换执行者和重复结果不重置窗口。 |
| 2 · 自动无损上下文压缩 | 沿用并完善上下文容量 **85%** 阈值的自动压缩，在长链路中可反复触发。摘要与窗口管理保持用户意图、未决事项、当前目标版本、Grant、已结算工具配对及可续接引用。2026-12-08 ADR 159：压缩保留 `spec.md`、`report.md`、`diff.json`、`run-brief.md` 的路径与 SHA-256，不把整份任务书压进摘要。原始会话记录和真实用量保持可读。撤销或禁止发送的内容不得因压缩重新取得准入。 |
| 3 · 用户花费主权与无人值守保险丝 | 用户显式配置的月度/单次 Spend Budget 和上游 Provider 限额严格执行。无人值守的 Routine/Wake 叠加宽松的墙钟保险丝，以单次 30 分钟为实施参考。墙钟到限走原超时、停稳及结果对账，用户交互回合不套用该后台时限。没有显式预算时继续记真实用量，未知用量仍按原预算准入契约处理。 |
| 4 · 真实物理和安全边界 | 权限审批、单条 Shell 超时、子任务递归深度上限和 ADR 151 同一关联线程 60 秒内同一对 Bot 往返超过 6 轮的熔断均保持。用户 Stop 优先，正常等待输入、审批、队列或推进中的子任务沿各自既有生命周期，排除于执行空转判断。效果未知继续按 [ADR 126](126-execution-resource-claim-closure-and-unknown-retention.md) / [ADR 127](127-unknown-outcome-reconciliation-and-delegated-resolution.md) 对账。无活句柄且 `unknownCalls` 为空的 legacy / unproven 僵尸占用由宿主自收口，不另设 `user_panel` 默认门；含未知副作用或无法排除活句柄的占用才走受控闭包。`auto` 重放仍禁止。 |

**ADR 150 准入修订。** D1 和 R01–R06 禁止以 `pre_dispatch_round_limit`（每次采样前的硬轮数钩子）作为 Peer、Codex CLI、Claude Code 或后续外部 Harness 的强制准入条件。Harness 在宿主能观察的边界接入统一停滞检测、实时 Stop、进程树收容、权限审批回调和真实用量归因。可观察性、取消、审批或预算无法覆盖的能力按 ADR 150 的原作用域裁剪；无硬步数接口不构成拒绝。R01–R06 的原安全、回收和计量验收继续执行。

**旧停止。** 已因宿主遗留默认次数停止的工作，只在停止来源可证、原身份可核、检查点可靠且当前准入仍批准时接续。保留已结算操作和计量，显式用户预算、人工等待、停止、权限拒绝及未知副作用仍按原义处理。[ADR 95 旧任务迁移与恢复](95-progress-driven-execution-policy.md#4-旧任务迁移与恢复)

## D3 · Bot 原生定时任务

在 `ProjectCapabilityProvider` 的 Manifest、Projection、prepare、执行及结算接缝投影下列六项工具，统一调用既有 `RoutineService` / `RoutineStore`。使用真实 Bot `workspace_id` 与 Core 目录身份做授权，逐次核对目标和策略。普通项目 Bot 的读写、手动运行都限自身，内置全局 `Peer` 可读取当前本机范围并管理自己或任一活跃项目 Bot 的 Routine。Bot 工具不投影群 Routine 管理。L2 走现有授权门，调度执行按目标 Bot 的实际能力上限和有效审批重新准入。

| 工具 | 能力与等级 | 调用效果及回执 |
|---|---|---|
| `list_routines` | `local.routine.list` · L1 只读 | 返回获准目标的日程、最近运行状态及分页。 |
| `create_routine` | `local.routine.create` · L2 | 支持间隔、每日、每周、Cron、一次性。每日与每周沿现有带 IANA 时区的 Cron 语义，一次性复用 Routine 的单次调度和持久槽位。通过宿主操作身份幂等创建，返回定义修订及 `nextRunAt`。 |
| `update_routine` | `local.routine.update` · L2 | 用 `expectedRevision` 提交补丁。目标、作用域和权限在写入时复核。 |
| `toggle_routine` | `local.routine.toggle` · L2 | 按定义修订启用或暂停，回执反映下次调度及在途状态。 |
| `delete_routine` | `local.routine.delete` · L2 | 沿原确认和 CAS 归档，保留运行历史。 |
| `run_routine_now` | `local.routine.run_now` · L2 | 使用原幂等身份和修订创建运行，返回 `runId` 与真实准入或排队状态。 |

**调度闭环。** 成功写入后立即通知同一个 Daemon 调度定时器刷新，重启从耐久定义和运行键恢复。Routine 到期唤醒目标 Bot 检查条件。条件未满足时，合法的 `NO_REPLY` 在 `silent_on_no_reply` 下静默结束并保留运行结果。条件满足时将提醒真实投递到目标 Bot 当前对话。审批等待、失败、取消和未知执行照既有规则记录，和正常静默有独立状态。系统提示词按实际投影告知 Bot 原生定时能力及用法，禁止在此流程中引导用户手写 `LaunchAgents` 或 `crontab`。沿 ADR 148 保留唯一调度所有者、防重复、权限、页面修订和 Routine 来源的记忆准入。

## D4 · 全局 Peer 的跨项目观察与对话连续性

- **本轮真实工具结果。** 修复 `MemorySendContext::remember_calls` 和 `safe_history`，使 `list_project_bots`、`inspect_project_bot`、`local.bus.list_bots` 的已准入有界只读输出按调用 ID 保留本轮调用和结果配对。关记忆及 PolicyGate 无记忆重试均可读同一配对。重新检查主体、作用域和真实来源，记忆专属工具仍按记忆策略裁剪。
- **下轮可继续对话。** 全局 Peer 自己主对话中已脱敏、已发送的总结在该对话历史保留，即使带 `meta.crossProjectObservation == true`，记忆关闭和无记忆重试的历史投影也应保留该回复。Core 保留来源标记，用于阻断跨项目原始工具输出、仓库正文、凭据及观察派生内容进入自动捕获与长期 Memory。对话连续性与长期学习分别经过原宿主准入，其他项目不能读取原观察或总管私有对话。
- **能看清实况。** `public_text` 对普通技术术语、行内反引号和常规标点做脱敏的有界裁剪，允许安全的开发摘要通过。真正的密钥、凭据、原始仓库正文和不能安全摘要的块仍拦截。`list_project_bots` 从当前 Core 活动态投影每个 Bot 的实时阶段与有界摘要，无可信现场时明确缺失。沿用 ADR 146 的范围、分页、输出限长及 `activeItems`，复用 ADR 151 的运行态及协作入口。全局 Peer 可按既有总线权限向项目 Bot 发信，发信或代建均服从各自批准边界。

## D5 · 文件检索、Git 诊断与桌面渲染

- `local.file.search` 和 `batch_search` 复用 `crates/peer-runtime/src/providers/file/scan.rs` 的授权遍历，默认在下潜前跳过 `target/`、`dist/`、`out/`、`build/`、`.next/`、`.cache/`、`__pycache__/` 等编译产物和缓存目录。同一获准扫描范围的多个 lane 复用同一次文件遍历，保留各 lane 的查询、顺序、限长和取消语义。不同授权范围独立准入。
- `local.git.query` 对获准的多仓父目录返回 `git_not_repository` 时，附结构化 `candidateRepositories`，引导显式选择已核实的候选仓库。沿 ADR 144 校验作用域和绑定，保留全局 Peer 专用非 Git 根的 ADR 146 规则。
- Desktop Renderer 执行「活跃态轻渲染、空闲态 0% CPU」。用可见窗口和数据变更驱动长列表更新，仅在前台且展示确需变化时调度计时和渲染。禁止长列表、计时器或高频变化的 CSS `backdrop-filter` 导致每秒持续全量字体度量及 GPU 重绘。沿产品体验、动效和切换规范保留焦点、读位、浅深主题和减少动效行为。[产品体验规范](../specifications/peer-product-experience-standard.md) · [动效规范](../specifications/motion-system.md) · [切换规范](../specifications/transition-system.md)

## 2. Module 与 Interface

| Module | Interface 与所有者 | 不变量与失败处理 |
|---|---|---|
| 会话及 Plan/Matter 结算 | 现有宿主 Tool Result/结算写口和按会话、版本的产物读口 | 稳定调用身份、Grant、效果、产物关联及幂等结算。只承认拥有者本地可证的事实。 |
| PolicyStore | `verified_goal_image` 与目标当前代次校验 | 越权、过期、来源或版本不一致时封闭验收。 |
| 运行时进展策略 | Direct Runner、Worker、Verifier 与 Harness 向既有进展策略提交有界宿主事实 | 同一阈值语义、可续接、一次软提醒及分支终止诊断。用户 Stop 和真实权限/费用边界独立。 |
| RoutineService、RoutineStore、Daemon | 六个能力走现有授权、CAS、幂等操作与 Daemon 通知 | 单 owner 调度、修订内复核目标，执行与投递分别结算。 |
| 全局 Peer 只读与历史投影 | 既有总控工具和总线观察、当轮配对以及同一主对话的公开回复 | 保留来源、脱敏和版本，阻断跨项目自动学习，字段缺失可诊断。 |
| File/Git Provider、Desktop Renderer | 授权搜索、Git 查询与界面现有增量订阅 | 有界遍历与候选范围，空闲测量可重复，界面不能代替执行事实。 |

## 3. 验收硬门与实施顺序

| 硬门 | 候选验收条件 |
|---|---|
| G01 · 账本退役与恢复 | 用 93,146 行、约 80.60 MiB 的隔离遗留夹具，覆盖首次启动、归档中断、重启、旧宿主并发和缺失文件。旧账本内容读取及新增字节均为 **0**。对照同一工具与多会话夹具记录扫描字节、结算耗时、Daemon CPU 和 RSS，单会话操作成本不随其他会话规模增长。会话原记录、原产物及原结算保持可核。 |
| G02 · 产物和截图不变量 | Direct/Worker 结算、独立核验、Matter 交付展示及 bot_bus 发送均用有权记录通过；模型伪造、跨 scope、错 Plan/epoch/generation、找不到的旧引用、未决动作及接收端无权读取全部按契约处置。 |
| G03 · 正常长任务与停滞 | 真实宿主路径跨越 14/28、8/16、64、128 及可续接检查点仍可完成。相同调用/结果和无进展失败分别触发一次软提醒及 `execution_stalled`。重复补读、随机 ID、重启、换执行者和等待状态按 D2 验证。压缩、停止及恢复后工具配对和真实累计用量可核对。 |
| G04 · 运行时安全 | 原生及受管外部驱动均验证 Stop、全进程树停稳、授权拒绝、显式花费预算、Provider 额度及未知效果。无人值守墙钟到限须有超时回执，交互长回合仍按进展继续。Shell 超时、递归深度与跨 Bot 防环分别复演。按 ADR 150 记录引擎版本及 R01–R06 结果。 |
| G05 · Bot 自建与静默调度 | 在真实 Bot 回合验证六工具投影、自身/全局范围及越权拒绝。覆盖五类日程、重启/重复通知零重跑、禁用、CAS 冲突、运行中失权及手动运行。未满足条件时可见提醒数为 **0** 且有运行结算，满足条件时提醒投递 **1** 次到目标对话。 |
| G06 · 全局 Peer 连续性 | 记忆关闭和 PolicyGate 无记忆重试均保留三个只读工具的当轮已配对结果。后续回合能接续自己的脱敏总结。普通技术摘要和实时阶段可见，注入的凭据、仓库正文及不合资格派生内容进入长期库的条数为 **0**。 |
| G07 · 检索与多仓诊断 | 含七类构建/缓存目录的深树夹具下默认进入这些目录的次数为 **0**，同范围 N 个搜索 lane 的目录遍历数为 **1**。验证取消、限长和路径授权。多仓父目录返回 `git_not_repository` 与准确的 `candidateRepositories`，范围外仓库不列出。 |
| G08 · 桌面性能 | 真实 Electron 浅深两套隔离数据验收，同长列表视口与输入，记录活跃和空闲 Renderer CPU、字体度量、布局及 GPU 重绘。空闲期持续全量字体度量及 GPU 重绘次数为 **0**，空闲 CPU 观测为 **0%**，记录采样窗口与工具精度。保留截图、DOM 与计算样式断言。 |

rc.52 先迁移宿主结算读写者并绑定各依赖面的回归，再停用并归档全局账本。进展策略先接原生三处生产路径，再作为 R1 Harness 准入的一部分验证。Routine 与全局对话沿既有宿主接口落地，文件检索及桌面性能在同列车验证。各子项执行受影响 Rust/包的 L0；在最终组合候选跑三端 L2 和标准视觉验收，绑定候选源码及隔离恢复证据。[发版流程](../../playbook/release-process.md)

## 4. 已核验的 Peer-Agent 源码锚点

以下链接固定于 `fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927` 的 Git blob。范围描述现有代码和应改接缝。

| 基线行为 | 固定文件与行范围 |
|---|---|
| D1 · 全局路径、写锁内线性扫描及无界追加 | [evidence.rs L286–294](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-store/src/evidence.rs#L286-L294) · [evidence.rs L473–538](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-store/src/evidence.rs#L473-L538) · [evidence.rs L608–617](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-store/src/evidence.rs#L608-L617) |
| D1 · 查找扫描、全范围摘要及命中记录复核 | [evidence.rs L227–268](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-store/src/evidence.rs#L227-L268) · [evidence.rs L418–471](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-store/src/evidence.rs#L418-L471) · [snapshot.rs L96–143](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-store/src/evidence/snapshot.rs#L96-L143) |
| D1 · 宿主结算路径与总线产物引用检查 | [tool.rs L725–758](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-runtime/src/conversation_host/tool.rs#L725-L758) · [tool.rs L776–787](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-runtime/src/conversation_host/tool.rs#L776-L787) · [tools.rs L64–89](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-project-agent/src/bot_bus/tools.rs#L64-L89) |
| D1 · PolicyStore 真正入口与现有调用方的 Plan/epoch/generation 比对 | [browser.rs L679–762](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-store/src/policy/vault_rules/browser.rs#L679-L762) · [evidence.rs L539–580](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-store/src/evidence.rs#L539-L580) |
| D2 · 用户/Wake 默认值、预算选择及工具停止 | [runner.rs L79–87](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-project-agent/src/runner.rs#L79-L87) · [runner.rs L3011–3015](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-project-agent/src/runner.rs#L3011-L3015) · [runner.rs L4499–4505](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-project-agent/src/runner.rs#L4499-L4505) |
| D2 · Worker 默认值、调用者与实际续跑扣减 | [supervisor.rs L530–535](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-project-agent/src/supervisor.rs#L530-L535) · [bot_shell.rs L1670–1685](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-cli/src/terminal/bot_shell.rs#L1670-L1685) · [supervisor.rs L3205–3214](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-project-agent/src/supervisor.rs#L3205-L3214) · [supervisor.rs L3627–3634](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-project-agent/src/supervisor.rs#L3627-L3634) |
| D2 · Verifier 批次及累计次数拒绝，Runner 自动压缩阈值 | [turn_loop.rs L145–188](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-runtime/src/turn_loop.rs#L145-L188) · [runner.rs L4074–4090](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-project-agent/src/runner.rs#L4074-L4090) |
| D3 · Provider manifest 与 prepare 缺少 Routine 投影 | [provider.rs L958–979](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-project-agent/src/provider.rs#L958-L979) · [provider.rs L1051–1081](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-project-agent/src/provider.rs#L1051-L1081) |
| D3 · Routine 服务、存储、现行调度及一次性兼容入口 | [routines.rs L28–54](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-project-agent/src/routines.rs#L28-L54) · [routine.rs L18–52](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-store/src/routine.rs#L18-L52) · [routine_schedule.rs L105–142](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-project-agent/src/routine_schedule.rs#L105-L142) · [routine_migration.rs L311–319](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-project-agent/src/routine_migration.rs#L311-L319) |
| D3 · RPC 分发、Daemon 刷新及运行结算 | [routines.rs L14–56](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-core-rpc/src/routines.rs#L14-L56) · [server.rs L812–823](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-core-rpc/src/server.rs#L812-L823) · [server.rs L1309–1337](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-core-rpc/src/server.rs#L1309-L1337) · [routines.rs L115–165](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-core-rpc/src/project_host/routines.rs#L115-L165) · [routines.rs L326–351](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-core-rpc/src/project_host/routines.rs#L326-L351) |
| D3 · Desktop 已有 Routine 读取与管理入口 | [WorkspaceRoutines.tsx L86–130](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/apps/desktop/renderer/src/project-agent/workspace/WorkspaceRoutines.tsx#L86-L130) |
| D4 · 已配对调用的无记忆筛选、跳过登记与历史过滤 | [runner.rs L1975–1988](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-project-agent/src/runner.rs#L1975-L1988) · [runner.rs L2035–2051](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-project-agent/src/runner.rs#L2035-L2051) · [runner.rs L2096–2131](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-project-agent/src/runner.rs#L2096-L2131) · [runner.rs L4991–5006](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-project-agent/src/runner.rs#L4991-L5006) · [history.rs L36–44](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-project-agent/src/runner/history.rs#L36-L44) · [history.rs L115–135](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-project-agent/src/runner/history.rs#L115-L135) |
| D4 · 技术文本误杀、当前列表摘要与总线列表 | [global_tools.rs L455–491](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-project-agent/src/runner/global_tools.rs#L455-L491) · [global_tools.rs L546–626](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-project-agent/src/runner/global_tools.rs#L546-L626) · [tools.rs L91–104](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-project-agent/src/bot_bus/tools.rs#L91-L104) |
| D5 · 单路文件遍历与批量 lane 重扫 | [scan.rs L176–224](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-runtime/src/providers/file/scan.rs#L176-L224) · [scan.rs L237–251](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-runtime/src/providers/file/scan.rs#L237-L251) · [batch.rs L233–257](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-runtime/src/providers/file/batch.rs#L233-L257) |
| D5 · Git 未绑定诊断与 Desktop 模糊样式接缝 | [git_read.rs L219–231](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/crates/peer-runtime/src/git_read.rs#L219-L231) · [task-artifact-preview-overlay.css L23–34](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/apps/desktop/renderer/src/styles/task-artifact-preview-overlay.css#L23-L34) · [task-artifact-preview-overlay.css L92–102](https://github.com/ly-ccx/Peer-Agent/blob/fa9fd91bd8f0f4949ce1d5a13e8e6f665ebe1927/apps/desktop/renderer/src/styles/task-artifact-preview-overlay.css#L92-L102) |

<a id="adr159-revision-2026-12-08"></a>

## 2026-12-08 · ADR 159：停滞取代轮次硬顶

[ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 用本节护栏 1 取代 ADR 143 D4 的 `MAX_PARENT_QA_ROUNDS`。护栏 4、D1 的无全局 Evidence 账本，以及 D3–D5 保持。`report.md` 本身不是证据。
