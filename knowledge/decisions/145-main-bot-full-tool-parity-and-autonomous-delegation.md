# ADR 145：主 Bot 全量工具权限与自主分流

> **2026-12-05 修订。** D1 的直接工具结算改用会话与 Plan/Matter 的宿主记录。 文中 `EvidenceIndexStore` 为旧实现接缝，由 [ADR 152 D1](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md#d1--退役全局-evidence-账本) 取代。

> **2026-12-03 · Browser Use 2.0**　D1/D3/D5 的 Browser 例外。主 Bot 可在直做回合投影获准的 Browser 能力，委托需重新准入。审批、Claim、unknown 与结果留在原调用或相应 Matter/Run。 见[ADR 149](149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md)。

创建时间：2026-12-02

最后更新：2026-12-08（ADR 159 将普通委派改为 `matter_dispatch`。前次 2026-12-07：浏览器投影改按 ADR 149；远程审批限制收窄为未配对旧远程网页，已配对原生移动端按 ADR 155）

状态：Accepted（项目主人在 Item #127 `e1621` 接受主 Bot 工具权限平等、自主分流及工程和体验护栏。Peer-Agent 分期实现、合流和发布验收另记）。局部修订范围：浏览器投影准入按 [ADR 149](149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md)；未配对旧远程网页不能批准，已配对原生移动端的审批和停止按 [ADR 155](155-native-mobile-apps-shared-rust-client-core-and-zero-trust-multi-host-remote.md)。D1–D6 的主 Bot 全量工具与自主分流仍以本文为准。

级别：A（工具投影、权限、Evidence、执行归属、资源 Claim 与 System Context）。包含 B 级宿主接线与 C 级呈现。

基线：Peer-Knowledge `origin/main` `7b0038e`，含 PR #159–#161 的 ADR 144、ADR 104-progressive / 121 读模型和 ADR 141 统一工作现场增补。Peer-Agent 源码审计基线为 `dc3a8b7e49a079bd17804f675c0b0205e206c072`。 [固定源码树](https://github.com/ly-ccx/Peer-Agent/tree/dc3a8b7e49a079bd17804f675c0b0205e206c072) · [ADR 图谱](./00-adr-map.md)

**内置全局 Bot。** [ADR 146](./146-builtin-global-peer-bot-and-cross-project-concierge.md) D3–D4 扩展专属主 Bot 投影与代建的强制单次审批。直接回合仍走本 ADR 的 Grant、Claim、Evidence 和恢复链。

## 1. 背景与范围

主 Bot 默认拥有与当前 Bot 授权等级和配置一致的子 Agent 全量工具权限，并保有调度、记忆、Matter 与协同能力。用户负责目标、边界与关键决定。主 Bot 在获准范围内自主决定顺手直做或下放后台 Worker。适用入口为同一 Bot 的主聊天与 Matter 线程。

审计基线中，主 Bot 的清单、角色规则和效果宿主分别收窄能力。主回合使用 `spawn_read_only_host(cancel, || true)`，文件写 Provider 却可以经通用 `Check` 请求到达效果，因而名称无法提供只读保证。旧结果回写会合成 grant 并忽略 Evidence 注册错误。新派 Worker 已使用 `NativeConversationRuntime` 的持久调用链，其会话执行 Claim 与旧协调 Worker 已使用的设备级资源 Claim 是不同作用域。Desktop 已将过程放在对应回复的详情中，Native TUI 主聊天尚无同源持久工具步骤。 [主回合工具执行](https://github.com/ly-ccx/Peer-Agent/blob/dc3a8b7e49a079bd17804f675c0b0205e206c072/crates/peer-project-agent/src/runner.rs#L3692-L3811) · [文件 Provider](https://github.com/ly-ccx/Peer-Agent/blob/dc3a8b7e49a079bd17804f675c0b0205e206c072/crates/peer-runtime/src/providers/file.rs#L395-L439) · [新 Worker 装配](https://github.com/ly-ccx/Peer-Agent/blob/dc3a8b7e49a079bd17804f675c0b0205e206c072/crates/peer-project-agent/src/supervisor.rs#L2982-L3020) · [旧执行资源准入](https://github.com/ly-ccx/Peer-Agent/blob/dc3a8b7e49a079bd17804f675c0b0205e206c072/crates/peer-runtime/src/session_host/episode.rs#L233-L251)

## 2. 核心决策

### D1 · 角色能力矩阵与全量工具平等

主聊天与 Matter 使用同一组原生 Provider、Manifest、处理器及已挂载能力登记。按当前 Bot 策略、Provider 可用性、挂载、角色与宿主 scope 生成 Runtime Projection，执行时再核对实际准入。披露和请求预算可以决定定义何时进入请求。主 Bot 在相同合法条件下应可到达普通子 Agent 能到达的全部本机、公网及挂载工具。

| 能力 | 主 Bot 主聊天与 Matter | 普通原生 Worker 及其他角色 |
|---|---|---|
| 本机读取、搜索、材料与 Git | `read_file`、`list_files`、`search_files`、`batch_search`、`read_tool_result`、结构化只读 `git_query`。附件与交互产物沿各自的真实资源和宿主桥接准入。 | 使用同一 Provider，按任务、目标与引用权限收窄。 |
| 文件写、编辑、进程 | `write_file`、`edit_file`、前台和后台 `bash` 以及 `shell_stop`。停止绑定直接回合自有句柄，Git 共享元数据写仍按 D4 的受控路径。 | 按 Worker 投影和实际执行范围准入。Worker 只控制自有句柄。 |
| 公网与挂载 | `web_search`、`web_fetch` 及当前已挂载且准入的 `local.skill.*`、`local.mcp.*`。Skill 读取正文和受管资源，其中提及的脚本须以对应能力独立准入。MCP 按挂载、风险、schema、凭证代次及连接归属治理。 | 普通 Worker 按实际能力清单执行。只读 Worker 的显式投影和 `web_research` 等预设仍收窄能力。 |
| 主 Bot 调度、记忆、Matter、协同 | 保留既有调度、自然回复、记忆、Matter、协同和受控收口入口及其各自准入。 | Worker 沿明确的任务、Matter 及协同接口工作。 |
| Worker 专属流程 | 主回合工具步骤归当前 turn，保持无 Worker Plan、无父级的直接执行身份。 | ~~`update_plan`、`request_parent_input`、`notify_parent` 仅投影给具备相应 Plan 或父级及有效代次的 Worker。~~ 2026-12-08 ADR 159：Worker 的进展、提问和升级走 `matter_post`。旧工具名在过渡期适配到同一原语，不再携带字符上限。 |

Verifier、Explorer、Automation 与未配对旧远程网页各自的专门上限继续适用。浏览器投影按 [ADR 149](149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md) 准入。~~L2 浏览器适配能力遵守其独立实际投影。~~ 外部 CLI 继续作为 ADR 135 受隔离的 Worker adapter。Full 仍只作用于已准入调用的审批语义。委派预检使用目标 Worker 的实际投影与需求并集，落清单快照指纹并在建会话和实际执行时复核。 [ADR 85](./85-project-agent-hosts-inputs-and-surfaces.md) · [ADR 101](./101-bot-owned-access-policy.md) · [ADR 106](./106-readonly-git-and-delegation-capability-admission.md) · [ADR 135](./135-editorial-cat-avatars-inline-worker-stream-and-pluggable-cli-executors.md)

**工具序列与 Prompt Cache。** 保留固定核心工具组，追加固定本地执行组，再挂载已准入的 Skills / MCP。固定核心、本地执行组及扩展组各按规范 `capabilityId`、alias 的确定顺序声明，拒绝重复 alias。常用定义使用共享 Manifest 的精简说明及完整 schema，避免在系统区重复抄写清单，罕用协调包沿原受管机制追加。相同策略、挂载、模型编码和记忆版本下，主聊天与 Matter 的共有前缀及固定工具定义逐字节一致。动态目录、事件、时间、锚定事实与软提醒进入受管尾区。策略、挂载或定义变化刷新 inventory fingerprint，下一次实际发送和执行复核当前性，删除已撤销定义及引用。直接文件或 Git 变化触发记忆反向锚复验，首次受影响物理发送移除失效记忆。 [ADR 140 §3](./140-bot-layered-readable-memory-and-long-term-governance.md#3-统一架构与工程契约) · [ADR 141 D2](./141-bot-matter-brief-work-panel-and-thread-architecture.md#d2--同-bot-逻辑独立线程与共享稳定前缀)

工具定义计入各 encoder 的线上 UTF-8 字节和输入 token 预算，连同消息、系统上下文和输出预留共同校验模型窗口。固定组预算优先保留，扩展使用独立额度。超过扩展额度的高基数或长 schema 挂载沿现有渐进投影按需加入真实定义，保留获准能力的可发现性及可达性。所有发送均受适用的请求字节上限及模型窗口约束。固定组或单工具定义本身过限时返回可诊断的容量受阻。Phase 2 在开放前以控制组测量并登记每个受支持 encoder / 模型的固定组和扩展组字节及 token 上限，Phase 3 绑定最终候选执行 D6 的容量、缓存和时延门禁。

### D2 · 统一授权、真实审批与 Evidence 结算

主回合通过可复用的原生对话工具执行与结算接缝，和 Worker 共用 `BotAccessPolicy`、`PermissionGrant`、`ApprovalStore`、效果准入及 `EvidenceIndexStore` / `settle_conversation_tool`。接缝从 `NativeConversationRuntime` 提炼，保留主 Bot 原认知循环、持久输入游标、自然回复和 Matter 路由。执行状态绑定真实主对话或 Matter turn，沿现有 conversation execution journal 和有效 run token 结算。禁止借完整 Chat host 伪造会话、输入或 Worker Plan。

1. 在工具投影与准备后持久化真实调用意图，绑定 `workspaceId`、Bot policy root（档案 `agentConversationId`）、当前 `conversationId`、`turnId` / run、`toolCallId`、capability、`argsDigest`、作用域以及策略、投影、配置、凭证代次。宿主核对当前租约/代次、取消、投影、显式拒绝、适用档位及运行时边界，再持久化真实 Grant 或拒绝事实。需要人工决定的调用须先由 `ApprovalStore` 判定。授权成立后取得所需 Claim，效果派发和实际写入、进程及 MCP 连接仍须复验有效归属、作用域、Grant 与 Claim。
2. 宿主托管调用或进程句柄，持久记录派发与结果，用真实授权及工具事实登记 canonical Evidence，再执行结算。拒绝、未派发、派发失败、已成功和结果未知保留各自事实。废止主侧对 `spawn_read_only_host(cancel, || true)` 的依赖，禁止合成 `grant-<callId>`、用成功结果推出授权或忽略 Evidence 写入错误。物化、journal 或登记未闭合时保留原操作身份并进入恢复。过程预览和历史文本均不能生成工具证据。
3. 直接审批按 `workspaceId + conversationId + turnId + toolCallId` 归属，`planId` 和 `sessionId` 均为 `null`。Worker 继续按真实 session/plan 归属。两端复用同一 `approvalId` 的权威决定，缺少有效决定路由时不派发。超时、撤销、租约切换或参数、scope、策略与凭证变化按当前性 fail closed。单次批准限原调用，不能扩大为整个会话授权。Desktop 与 Native TUI（`bot_shell.rs`）均装配本机主回合审批 port。~~远程会话不接受批准。~~ 未配对旧远程网页不接受批准；已配对原生移动端按 ADR 155 审批和停止，最终 CAS 仍在宿主机 Daemon。
4. 等待审批时持久化 continuation 并让出前台切片。主聊天和 Matter 在各自安全点有序继续，同一未决调用保持单一身份，其他 Matter 与独立 Worker 可继续推进。重启或接管后从恢复屏障校验直接 turn/run、持久意图及 `argsDigest`。确认**未派发**且满足 ADR 85 时效和身份条件的调用，可依本机明确决定在当前代次重新签发一次授权并完整复验再派发。**已派发或结果未知**的调用先走 journal / Evidence 对账，未闭合效果交既有 `obligation` 治理，严禁重放写操作。沿 ADR 126 / 127 的 `ask` 与 `bot_verified` 处理资源闭合，保留原记录和真实终态。工具审批、委派计划批准与 obligation 处置各沿自身权威。

[ADR 85](./85-project-agent-hosts-inputs-and-surfaces.md) · [ADR 88](./88-project-agent-execution-continuity.md) · [ADR 101](./101-bot-owned-access-policy.md) · [ADR 126](./126-execution-resource-claim-closure-and-unknown-retention.md) · [ADR 127](./127-unknown-outcome-reconciliation-and-delegated-resolution.md)

### D3 · 自主分流、软提示与安全点交接

- **顺手直做。** 确定路径的数步读取、轻查询、短且已获准的命令、范围明确的单点小改动及快速验证，可在当前回合完成并自然回复。~~多文件开发、需要独立 Git worktree、长编译或测试、多线并行或用户明确要求后台执行，主 Bot 主动调用 `spawn_session`，或沿 `message_session(intent="followup")` 续作已有 Worker。~~ 2026-12-08 ADR 159：这类独立委派使用 `matter_dispatch`，并发布完整 `spec.md`。显式「无需立单」才继续 `spawn_session`。同一 Worker 的续作优先 resume，跨引擎走 `matter_handoff_run`。已知派发范围时可以直接派发。分流由任务性质决定，权限由宿主判定。Wake 中 Worker 报告、网页和附件属于外部事实，不能授予额外写权限。保持自然回复、静默 `NO_REPLY`、线程级失败暂挂与防重复派发。 [ADR 138](./138-project-bot-unified-scheduling-followup-and-natural-reply.md) · [ADR 143](./143-worker-parent-autonomous-escalation-and-coordination.md)
- **感知前台成本。** 按实际直接工具调用统计连续步数，从首个效果准入以 monotonic 时钟计时。软阈值可调，初值约 4 个连续直接工具或 15 秒。到达任一阈值时，在下一个安全模型请求经 typed Context 尾区注入一次非阻塞软提示，评估继续、立即收尾或安全点下放。长单工具期间继续支持输入和 Stop。每工具 timeout、可停止执行和硬回合预算保持独立。软提醒不修改固定前缀、用户输入或消费游标。
- **交接以已结算边界为准。** 先停止派发新的直接写，持久记录已结算 Evidence、当前文件、实际 HEAD 及未提交改动。携带精确剩余范围、验证标准、获准目标及合法 Evidence / artifact refs 派发或续作。禁止重复已结算动作或把未知结果作为可重放输入。独立 worktree 按 ADR 144 的冻结基线准备，主目录未提交内容须显式说明其未进入隔离树。收到耐久派发回执后自然回复并让出前台。派发受阻时如实说明已完成部分及剩余范围。
- **输入和停止。** 新输入先持久化，在安全点消费，用户输入沿原优先级使 wake 让路。Stop / Cancel 或租约失效立即关闭新准入及旧审批继续权，终止直接回合自有的执行句柄，保留已证实效果，未证实停稳或结果交对账。已持久派发的 Worker 保持独立取消域。用户可以显式重试，重试须先检查原操作结算与保护。已发生直接动作的用户回合仍须有基于原事实的答复或处置回执，模型静默或答复失败不能触发重放工具。 [ADR 85](./85-project-agent-hosts-inputs-and-surfaces.md) · [ADR 88](./88-project-agent-execution-continuity.md)

### D4 · 写操作对称 Claim 与 ADR 144 Worktree 协同

旧协调 Worker、新 `NativeConversationRuntime` Worker、主 Bot 直接写以及 worktree 准备、handoff 与清理管理入口共用设备级 `ExecutionResourceStore` 的原子 Claim 域。主 Bot 直接调用的所有者为 `workspaceId + conversationId + turnId + toolCallId + hostEpoch`。旧 Worker 保留其 Plan/执行代次身份，新 Worker 使用其可核验的会话执行身份。调度槽位可以提前识别等待，最终执行资格由 Store 原子取得和复验的 Claim 决定，跨 Bot、workspace 和路径别名的实际同一资源仍互斥。

- **绑定与作用域。** 按 ADR 144 D1 的正式契约，`repoCommonDir` 是 canonical Git common-dir 资源身份，`repoRoot` 是绑定目标 checkout 的 canonical 根，`executionRoot` 是宿主核验并准入的实际执行根。执行根可指向与目标 checkout 不同的受管树。派发的 `requestedIsolation` 保存 `auto / none / worktree`，省略记录 `auto`，旧任务无可信请求时保持缺失。`effectiveIsolation` 仅在宿主核实实物保护后记 `worktree`，确认准入无 Git worktree 执行才记 `none`，待绑定、核验或恢复时保持缺失。主回合由宿主从当前直接授权解析实际根与写域。直接执行不产生一份委派隔离绑定。 [ADR 144 D1–D4](./144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md#2-核心决策)
- **原子取得必要资源。** 分别表达实际 checkout 的文件、index 及路径写域，和同一 `repoCommonDir` 的共享元数据域，必要时联合目标分支及其他资源键一次取得。不同 worktree 的受控纯文件写可按配额并行。同 checkout 写和共享元数据变更在对应冲突域内串行。共享 refs/objects、worktree 管理、分支及合回依 ADR 144 D3 走 Rust 控制面，handoff 锁定主 checkout 及目标分支，并在更新共享元数据时持 common-dir 锁。直接写在真实许可后、效果前取得 Claim，审批等待后的派发须重新准入；原地 Worker 启动前预约实际 checkout，并在各效果边界复验。
- **保守处理不透明写入。** 通用 Shell、hook 和 opaque 本地写 MCP 覆盖其可抵达的受管资源范围，至少覆盖已知 `repoCommonDir`。仅 `cwd`、日志推断或 MCP 缺省空 scope 无法保证隔离。需要强制跨根隔离且宿主不能落实边界时，只允许可核验的受控工具，或返回阻塞。进程外的用户 Git 不参与账本，合回仍按既有 Git 检查、CAS 及目标漂移保护执行。
- **双向避让。** 主 Bot 直接写先持 Claim 时，后到的冲突原地 Worker 保持原任务 queued，释放后复核并重试。后台原地 Worker 先占时，主 Bot 收到结构化资源冲突结果，包含冲突码、占用方类型、有权显示的引用、冲突范围及可行动作，可先答复，或对剩余工作显式 `spawn_session(isolation="worktree")`。要求隔离时，准备失败依 ADR 144 D2 保持可恢复的 `blocked`，禁止降级原地写。仍有未知效果或交接输入依赖其结果时继续保护原 scope 并对账。
- **结束、取消与未知。** 正常结算并证实效果持有者已停稳后释放。取消先关闭新效果并 drain，沿 ADR 126 / 127 按证据释放或保持 `RetainedUnknown` 保护。旧代次回执无权释放新持有者 Claim。受限于现有持久事实的旧任务保留原执行根、权限与审计身份。 [ADR 126](./126-execution-resource-claim-closure-and-unknown-retention.md) · [ADR 127](./127-unknown-outcome-reconciliation-and-delegated-resolution.md)

### D5 · 气泡过程、即时审批与工作现场来源

- **直接过程锚定到回复。** 同一 Rust typed view 按直接 `conversationId / turnId / toolCallId` 投影实时与持久步骤、批准状态及可达 Evidence。Desktop 气泡内默认折叠，可展开或钻入既有 `BotProcess` 与详情。Native TUI 主聊天可用键盘展开同源持久步骤，Matter 线程按原会话锚定。流式到持久历史以同一标识交接，预览有界且脱敏，重启与切 Bot 时复核 scope、水位和引用。旧历史只呈现可核对事实。 [ADR 87](./87-user-turn-live-process-presentation.md) · [ADR 135](./135-editorial-cat-avatars-inline-worker-stream-and-pluggable-cli-executors.md)
- **即时可决策。** 直接审批卡锚定当前正在运行的回复或 turn，等待最终文本期间即可操作。渲染复用原生卡片和决定回执。拒绝、取消、失效和执行结果展示各自权威状态。Native TUI 可快捷处理、关闭显示并重开，保留输入和粘贴草稿。展开及恢复沿 Frost、共享披露、焦点、滚动和减少动效规则。 [Peer 人机交互契约](../specifications/peer-human-agent-interaction-contract.md) · [切换系统](../specifications/transition-system.md)
- **工作现场只消费已有任务来源。** 沿 ADR 141 的统一清单读取可信 Matter 与实际委派的 GoalPlan / Session。主 Bot 直接工具及其审批归当前回复，禁止为其创建 GoalPlan、Matter、Run、内联任务引用、侧栏任务计数或任何工作现场条目。由宿主 scope 在统一投影显式排除直接审批及其未决处置，覆盖已有 Matter、备用 lane、未匹配审批 fallback、重连与兼容记录，禁止流入「需要你」「进行中」等分组。真实委派及有据的 Matter 自身决定沿原契约投影。工作区文件、Git 改动和参考材料摘要继续按实际磁盘及产物事实更新。 [ADR 141 2026-12-02 增补](./141-bot-matter-brief-work-panel-and-thread-architecture.md#unified-work-panel-2026-12-02)

### D6 · 三阶段实施、回滚与验收

三个 Peer-Agent PR 按依赖顺序各自可合并、可回退。每阶段保留完整的能力、权限和迁移边界。

| 阶段 | 原子交付与验收门 |
|---|---|
| Phase 1 · 共享执行内核与对称 Claim | 提炼 `NativeConversationRuntime` 可复用的 project-turn 执行与结算接缝。旧协调 Worker、新 Worker 及 worktree 管理入口对称接入 Store，保留前置预约、按效果复验、持久未知与旧任务恢复。主 Bot 写工具仍不曝光。验证真实多进程竞争、原子多 scope 取得、路径别名与 linked checkout、旧 Plan / 审批恢复、代次拒绝及重启保留保护。 |
| Phase 2 · 全量工具、真实审批与自主分流 | 主聊天与 Matter 同时贯通文件读写、Shell、Web、Skills / MCP、共享 Grant、审批恢复、Claim、Evidence 与结算。Desktop 与 Native TUI 同时具备可操作的即时审批及宿主 scope 排除规则。固定投影、权限与资源安全门、两端基本呈现、动态软提示和持久交接同一候选原子启用。更新仍可达的 Node 兼容 mode policy 与原生合同 fixtures，兼容宿主只在具备完整安全链时开放。验证当前投影、两种争用顺序、两端审批/恢复、单点直做、安全点转交和记忆锚撤销，登记每 encoder 容量基线。 |
| Phase 3 · 折叠过程与全链路验收 | Desktop 气泡内默认折叠过程与详情入口、Native TUI 主聊天持久步骤展开，工作现场正常、备用、降级与恢复投影严格验收。覆盖真实 Electron 与 Native TUI、全链路故障注入、并发和恢复、Prompt Cache 字节/token/延迟以及历史与无障碍回归。沿既有体验矩阵和验收规程登记两端受影响入口。 [产品体验开发规程](../../playbook/product-experience-development.md) |

**回滚。** Phase 3 可撤回新增详情呈现并保留 Phase 2 已上线的即时审批、工作现场排除与安全链。Phase 2 回退先同步收紧投影与新准入，持久化未派发、派发中及已结算调用事实，收尾或对账后保留审批、journal、Claim、Evidence 和恢复入口。Phase 1 的原子 Claim 接入只在依赖它的投影关闭且已保护操作完成受控收尾后回退。跨版本数据沿单写者与兼容门槛处理，旧宿主不能写入无法识别的持久执行状态。若不能安全交给旧宿主，继续由支持当前数据的 Core 对账，保留用户历史和工作树。

| 验收组 | 候选必须满足 |
|---|---|
| 投影、权限与撤销 | 用 Desktop、Native TUI 的真实主聊天和 Matter 入口比较已授权普通 Worker 与主 Bot 的实际定义和 ToolCall。覆盖 Ask / Session / Restricted / Full、远程、Verifier / Explorer / Automation、显式 deny、挂载和凭证变更。验证批准、拒绝、过期、取消、重复或迟到决定，及参数、scope、租约、代次漂移。验证未准入无效果，批准先于 dispatch，Evidence 取自原调用及真实 Grant。 |
| 持久因果、恢复与 Stop | 在权限挂起、派发前后、落盘效果后及 Evidence 注册失败时中断和重启。验证精确恢复未派发调用、已派发不重复写、未知保持保护、过期宿主无法释放新版 Claim。待批时输入持续可用，其他 Matter 与 Worker 能推进。Stop 后核对进程组/连接停稳、真实停止回执及独立后台 Worker 继续执行。 |
| 写互斥与安全交接 | 使用真实临时仓、同 checkout 不同 `workspaceId`、路径别名、symlink、非 Git 工作区及 linked worktree，覆盖双向排队/冲突、纯文件并行、共享 refs 和 opaque 写互斥、显式隔离失败及管理路径 Claim。核对交接中的 HEAD、脏改动、合法引用和只执行剩余范围；复查已存在的直接回合、旧 Worker 数据与受保护现场。 |
| 两端呈现 | 验证实时审批先于终态、同一 call/card/Evidence 的持久交接、折叠和键盘重开、草稿与阅读位置、换 Bot 或重启无错配。混合直接和委派时，仅真实委派和对应 Matter 进入统一清单和计数。正常、未匹配、备用、降级和恢复路径均不出现直接审批行。验证自然回复、原有卡片、Matter 派发、`NO_REPLY` 和 Worker 协同。 |
| 容量、缓存与前台延迟 | 对每个支持的 encoder 在空挂载、典型挂载及长 schema 上实测线上工具定义字节、输入 token、可观察 cache 读写与命中、首 token 及轻量前台 p50/p95。以固定模型、权限、配置、记忆和环境与启用前基线配对比较冷/热请求，验证跨主聊天 / Matter 前缀逐字节一致并实证可观测的热缓存复用。预算在发版验收前固定；超过 D1 登记的任一上限、固定条件下实测缓存复用丢失或超过已登记的延迟预算均阻塞该组合发布。记录产品既有快档代理回合 p50 < 6 秒验收及 D3 软提示的影响。Encoder 无原生计量时须登记可复验的估算与缺项，不把请求字节一致当作实测命中。 [0.1.0 性能预算](../../design/product/v0.1.0-release-plan.md#92-性能预算rc-01-验证) |

单 PR 执行与范围相称的 L0 定向验证和 L1 CI。最终组合候选绑定源码和真实环境证据后执行 L2，覆盖三端、恢复与标准视觉验收。已接受的决策、源码实现、实机证据和发布结果分别登记。 [发版流程](../../playbook/release-process.md)

## 3. 既有契约修订与衔接

| 契约 | 本决策生效的范围 |
|---|---|
| [ADR 80](./80-project-agent-delegation-model.md) | 取代前置 1–2、决策 2 的主 Bot 只读硬上限。决策 10 的 GoalPlan 前置要求作用于委派任务，主回合副作用由 D2、D4 的直接执行身份保护。保留子任务层级、稳定 anchor 与真实签收。 |
| [ADR 85](./85-project-agent-hosts-inputs-and-surfaces.md) | 决策 1–3 及 RC 的持久输入、审批、恢复和 Stop 适用于直接回合。决策 5 的浏览器投影按 ADR 149。~~L1 与远程审批限制继续有效。~~ 未配对旧远程网页仍不能批准；已配对原生移动端的审批与停止按 [ADR 155](155-native-mobile-apps-shared-rust-client-core-and-zero-trust-multi-host-remote.md)，最终 CAS 授权仍在宿主机 Daemon。 |
| [ADR 101](./101-bot-owned-access-policy.md) | §1、§2.5 的主 Bot 只读限制由 D1–D2 取代。Bot 策略主体、动态继承、具体批准以及角色、档位和撤销的约束继续有效。 |
| [ADR 106](./106-readonly-git-and-delegation-capability-admission.md) | 主 Bot Shell 和文件写按实际投影及准入处理，§3 增加资源冲突层。§1 的结构化只读 Git 和 §2 的委派能力预检继续生效，旧实施收据保留原版本语义。 |
| [ADR 135](./135-editorial-cat-avatars-inline-worker-stream-and-pluggable-cli-executors.md) | §3.1–3.2、§5 的任务行、引用与计数只源于实际委派。§4 的 Peer Rust Core 同时承载主 Bot 直接原生执行，外部 CLI 仍沿受隔离 Worker adapter 的准入、桥接、取消与核验。 |
| [ADR 138](./138-project-bot-unified-scheduling-followup-and-natural-reply.md) | D5.1 的强制派发和 §5 的主 Bot 只读映射由 D1、D3 取代。自然回复、续作、单真源、超时降级与线程级暂挂继续有效。 |
| [ADR 144](./144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md) | D3–D4 的资源域扩至主 Bot 直接调用及各 Worker 装配。D1–D2 的目标绑定、默认受管隔离、严格阻塞与 Matter 并发上限继续有效。 |
| [ADR 88](./88-project-agent-execution-continuity.md)、[ADR 126](./126-execution-resource-claim-closure-and-unknown-retention.md)、[ADR 127](./127-unknown-outcome-reconciliation-and-delegated-resolution.md) | 以直接 turn/call 所有者承接 intent、切片、停止、闭合及未知保护，继续依真实 Evidence 和决定回执恢复。 |
| [ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md)、[ADR 141](./141-bot-matter-brief-work-panel-and-thread-architecture.md)、[ADR 143](./143-worker-parent-autonomous-escalation-and-coordination.md) | 共享稳定前缀、记忆引用撤销、Matter 独立线程及 Worker 原生协同继续有效。直接执行事实按 turn 投影，工作现场按 2026-12-02 统一来源及 D5 路由。 |
| [产品对齐](../../design/product/peer-product-alignment.md)、[0.1.0 版本计划](../../design/product/v0.1.0-release-plan.md) | 产品继续以用户持有目标与决定、Peer 持续推进为方向。产品对齐 §3、§7、§8 和既有落地材料所述主 Bot 只读、所有写先建 Plan 的历史技术约束，以 ADR 145 对直接执行的决定为准。 |

## 2026-12-03 · 统一任务手册衔接

[ADR 147](./147-unified-matter-dossier-default-intake-and-verified-closure.md) D1 接续 D3、D5 的工作区分流和工作现场规则。符合条件的新任务默认先立单，轻量主回合仍零污染。D2 在已显式立单的直做工作中复用本 ADR 的真实直接 Evidence。D1–D4 的工具准入、Grant、Claim、恢复与安全交接继续适用。

## 2026-12-03 · 持久化同事工作台衔接

D4/D7 扩展同一审批入口与作用域规则。原直接回合、Worker Grant、偏好及 Evidence 继续有效，命中规则时照常复核当前作用域。 [ADR 148](./148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md)

<a id="adr159-revision-2026-12-08"></a>

## 2026-12-08 · ADR 159：派单动词

[ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 修订 D1 的 Worker 问询投影和 D3 的下放动词。D2 的审批与 Evidence、D4 的对称 Claim、D5 的短直做不进工作现场保持。直接回合仍然不创建 Matter。
