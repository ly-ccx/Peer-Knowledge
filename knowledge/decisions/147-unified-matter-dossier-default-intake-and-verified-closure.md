# ADR 147 · 统一任务手册（Matter 2.0）

> **2026-12-03 · Browser Use 2.0**　D2/D5 的浏览器截图胶囊绑定原 Matter、调用、目标与文档代次，按不可变哈希回读。D3 默认不上交付面，逐条核验与签收另有回执。 见[ADR 149](149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md)。

创建时间：2026-12-03

最后更新：2026-12-08（ADR 159 修订立单工具与报告载体。四阶段关闭和 `MATTER_REQUIRED` 保持。前次 2026-12-07 Item #230。代码与发布验收另记）

状态：Accepted（项目主人在 Item #148 `e2040` 批准方案 B、D1–D7 与 `v0.1.0-rc.51` 三期计划。代码实现、候选验收与发布另行登记。2026-12-07 Item #230 `e3528` 已批准设计稿并启动施工，代码与发布验收另记）

级别：A（发起与持续推进、System Context、持久关联与投影、验收及 Evidence）。包含 B 级双宿主接线和 C 级界面表达。

基线：Peer-Knowledge `origin/main` `3a5e872171403e4e3b36f5d1af5502e8bc5686bf`。Item #148 的 `audit-report-rc51.md`（SHA-256 `969a9706df62f8dc716418e3accc02013e6aad29ba53e9d9c6edeb4e22f24990`）以 Peer-Agent `382d2c8e782845a2fafd6d2f64420e30e998165e` 为审计基线。本文现状锚点按远端 `PeerAgent/rc-51-train` 的 `04de69985abde23221a5cd74eab5acede5dab7eb` 重新定位。文中新增字段、投影和回执是实施契约。

配套见 [Frost v2、Native TUI 2.0 规格](../../design/product/peer-matter-dossier-2-0-design.md)、[ADR 图谱](./00-adr-map.md)和[产品对齐](../../design/product/peer-product-alignment.md)。

用户在主聊天发起工作，在同一份任务书回看约定、决定和交付。Rust Core 持有 Matter 归属、CAS 和生命周期，Session Supervisor 持有每轮执行与验收事实，协调日志和会话 Store 持有原始问询、回执与消息，Evidence Index 持有证据。Desktop、CLI 和 TUI 读取同一权威投影。任务手册由既有工作区主 Bot 主持，Run 为实际子 Agent 执行轮。全局 Bot 的跨项目观察和代建仍按 [ADR 146](./146-builtin-global-peer-bot-and-cross-project-concierge.md) 执行。

## D1 · 默认立单与源头绑定

| 当前受准意图 | 主 Bot 路径 |
|---|---|
| 直接答复、顺手只读查阅，或者无需独立验收和后续推进的单轮短直做 | 留在主聊天。直接工具、审批及 Evidence 归原回合，工作现场无新增任务行或计数。 |
| 用户明确要求立项跟进，或主 Bot 判定需要独立可验交付、跨回合推进、委派子 Agent 中任一项 | 先复用已确认目标的 Matter。~~缺少时先 `create_matter`；如需子 Agent，随后按创建回执 `dispatch_matter_run`。~~ 2026-12-08 ADR 159：新路径由 `matter_dispatch` 在一个事务里发布完整 `spec.md` 并创建 Run。旧工具名保留为适配层。同一目标一个 Matter。 |
| 用户明确要求为主 Bot 自己完成的工作留档 | 仍先立单，运行期间可为 0 Run。D2 以该 Matter 线程内的宿主 Direct Tool Evidence 形成交付。主聊天的既有工具结果可作为追溯上下文，单内真实核查须产生新 Evidence。 |
| 已确认在既有 Matter 续作、纠偏或追加审阅 | 用原 `matterId`。以当前 `revision` 派发，续同会话附 `sessionId + expectedEpoch`，新会话通过可信 Run 绑定入单；轮内回答或纠偏沿既有协调与控制工具。 |
| 明确提出无需立单，或兼容及已接受的非 Matter 低层入口 | 按原授权使用 `spawn_session`。显式「无需立单」与同一目标的立单请求冲突时请用户澄清。普通兼容 Session 保持原有结算和历史身份。 |

默认在工作区主聊天当前受准用户锚点生效。创建交易使用既有 operation ID 与冻结目标，再持久返回 `matterId/revision/briefRevision`；同一输入恢复沿原回执，不生成重复对象。首次派发需消费同一冻结目标及持久版本，派发准备失败保留已立 Matter、诊断与可重试动作。末轮尚无 Matter 时可先持久立单，再按已登记的未派发状态由原线程继续；回执到达前不宣称已派员。可解析的目标存在争议时先澄清。守望和自动化仅按 ADR 141 D5 明示逐规则准入，继承原来源与去重键。

> **2026-12-07 Item #230。** `create_matter` 对同项目同目标的未关闭任务书做宿主去重。列表与详情的可见状态改为单一 `MatterDisplayState`。主 Bot 只在四项安全前置同时成立时，附 `reason` 取消自己误建的未启动零 Run 空重复草稿。已启动 Run 或含外部状态的任务书仍维持用户取消边界。见 [文末修订](#item-230-honest-states-2026-12-07)。代码与发布验收另记。

System Context 的通用角色指令及 Runner 最后工具轮提醒明确改为上表。首次普通工作区回合即可从固定清单看到 `create_matter`、`read_matter`、`update_matter`、`dispatch_matter_run`（以及既有 `list_matters/comment_matter`）；Manifest 精确声明输入与身份，Progressive、Full 和出站 schema 使用同一登记。主 Bot 的受准清单中保留 `spawn_session`，描述降为显式无单、历史兼容和非 Matter 内部调度。普通新任务的模型调用若直接选择 `spawn_session`，宿主要求当前已核对的显式无单授权或既有兼容入口身份，缺失返回 `MATTER_REQUIRED` 且无启动/写入副作用。已冻结 Matter 的派发继续拒绝 `USE_DISPATCH_MATTER_RUN`；线程输入和醒来载入当前目标的只读状态、证据目录、待核对条目和真实可用动作。Worker 的工具投影无 Matter 写工具，工具可见性、权限与效果宿主分别校验。[角色指令](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/crates/peer-project-agent/src/system_context.rs#L152-L173) · [Runner 末轮](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/crates/peer-project-agent/src/runner.rs#L1854-L1868) · [Matter 工具](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/crates/peer-project-agent/src/matter/tools.rs#L22-L74) · [清单与投影](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/crates/peer-project-agent/src/skill_packs.rs#L11-L56) · [普通派发门](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/crates/peer-project-agent/src/provider.rs#L2015-L2031)

既有无主 Session 保留其身份与历史读取入口。仅消费已经持久确认的历史认领关系，保留 ADR 141 规定的受限兼容接口，产品入口不提供认领。标题、时间、目录、消息相邻、同分支或相似文字都不能推导绑定，禁止批量回填。 [旧认领兼容锚点](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/crates/peer-project-agent/src/matter/execution.rs#L190-L250)

主 Bot 直接回合的权限、审批、Claim、未知效果与直做转委派安全点按 [ADR 145](./145-main-bot-full-tool-parity-and-autonomous-delegation.md) D2–D5 执行；写 Run 的目标、准备失败、隔离和并发按 [ADR 144](./144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md) D1–D5 执行。

## D2 · 可恢复的有据核对与关闭

> **2026-12-05 修订。** [ADR 152 D1](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md#d1--退役全局-evidence-账本) 取代下文「已索引 Evidence」「Direct Tool Evidence」对独立或全局账本的依赖。D2 核对及 D3 活动来源按已绑定会话、Plan/Matter 的宿主结算、独立核验或合法豁免回执解析。存量引用按同一事实核查，缺失仍须补核。现有逐项结案、候选版本与独立核验门继续执行。

审计报告 §5 的死锁链为 `criteria_from_brief` 生成 `model_review` → `dispatch_matter_run` 缺省无需独立核验 → 主 Bot 自然汇报后 Session 可被政策接受 → `authorize_delivery` 缺独立报告或有 Evidence 的逐项结论时返回 `DELIVERY_CRITERION_UNVERIFIED` → `reverify_session` 对已接受轮拒绝 `session_already_accepted`。目前 `result_ready → accepted` 也不会再次满足进入 settled 的唤醒条件，普通 Session 投递重读排除了已绑定轮。[criteria_from_brief](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/crates/peer-project-agent/src/matter/execution.rs#L637-L659) · [spawn_matter_session 的初始核对数组](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/crates/peer-project-agent/src/supervisor.rs#L2598-L2617) · [默认核验策略](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/crates/peer-project-agent/src/acceptance.rs#L147-L166) · [authorize_delivery](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/crates/peer-project-agent/src/matter/execution.rs#L79-L159) · [reverify_session 拒绝](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/crates/peer-project-agent/src/supervisor/verification.rs#L413-L455) · [Run 对账](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/crates/peer-project-agent/src/matter/host.rs#L313-L409) · [普通投递过滤](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/crates/peer-project-agent/src/host/delivery.rs#L33-L66)

### 四阶段

| 检查点 | 持久条件和转移 |
|---|---|
| 1 · Run settled | Core 使用原 Supervisor 事实投影 `result_ready / failed / stopped`，固定 epoch、结果版本与已索引 Evidence。失败或停止轮可给出诊断和有用事实，不能作为成功交付候选。0 Run 分支以已完成结算且可索引的 Direct Tool Evidence 进入核对。活动、未知结果、未结算准备和人工门由原宿主管理。 |
| 2 · 主 Bot 逐条核对 | 主 Bot 读取当前约定、候选及证据，通过下述审阅动作写入逐项处置。只要存在 `open`、过期核对、缺证或必做独立核验未完成，Matter 保持可推进或显示真实等待及责任。 |
| 3 · Session acceptance（若有） | 当前作为交付候选的写/实现/调研 Run 在第 2 阶段有效后，沿原 Session 门结算签收。原核验、持久汇报、政策或明确人工签收按原机制执行。Core 在 Session 写入 acceptance 前检查候选核对已就绪；政策路径和用户确认 RPC 均走同一检查。普通自然汇报仍可展示，不能补写核对或提前签收。其他 Run 按其原宿主政策结算，审阅 Run 的 Evidence 可以支撑当前候选。0 Run 不生成 Session acceptance。 |
| 4 · Matter delivered | 主 Bot 经 `update_matter` 提交 `patch.status=delivered` 和 `patch.delivery:{summary,reviewId}`。Core 在交易内复核当前 revision、候选、签收、证据、决策及所有在途效果；成功后固定验收、产物及回链，失败返回可诊断事实，保留现场。 |

**核对动作。** 在 `update_matter` 增加独占 `patch.review`，不与 brief、decision 或 delivery 同步写。使用现有 `matterId/revision/briefRevision` CAS 和宿主稳定操作身份。请求包含 `candidate`（Run 形态为 `{sessionId,followUpEpoch,resultRevision}`，直做形态为 `{kind:"direct",evidenceRefs:[…]}`）和 `criteria: [{criterionId,status:"met"|"open"|"waived",evidenceRefs:[…],summary,waiverReceiptRef?}]`。候选由 Core 解析成不可变目标版本，包括存在时的 Git commit/快照。按 ID 原子提交一条或多条无重复处置，同版本可以分批追加，`reviewId` 标识累计快照。按已核对的操作 ID 去重，同 ID 不同负载冲突，CAS 失败不写入并返回当前版本。条目摘要必填，`open` 可无引用，`met` 至少一条可核实的正向证据，`waived` 必须有宿主核对的同 scope、同 Matter、同标准和版本的明确用户豁免回执。全豁免保留 0 Run 兼容路径，用 `{kind:"waivers"}` 候选和逐项回执。自由文字决策、签收、普通权限批准均不能推定为豁免。标准变更、替换候选、结果或授权失效时，旧核对保留为历史，交付前须再次核对受影响条目。

**可信来源。** Core 按当前 workspace、Matter owner、Run/epoch/结果版本、索引状态和当前可读权限解析引用。可用来源为该 Matter 已绑定轮的宿主索引 Evidence、对同一冻结候选的真实独立 Verifier 报告或冻结独立审阅 Run 的宿主索引结论、该 Matter 线程内 ADR 145 授权并已结算的直接工具 Evidence、同条标准的有效用户豁免回执。直做引用绑定已冻结 Matter 的 turn/call/Grant，跨回合恢复从原调用事实回读。多轮证据只有通过候选版本、冻结 SHA 或宿主明确验证的版本继承关系才能支撑当前结论。同一 Matter 内其他版本的通过结果不能直接代用。对命令/测试等机器标准核验实际通过记录及作用范围；模型核对需说明引用如何覆盖对应标准。纯自然回复、模型自报、失败结果中的未验证文本、未索引路径、跨 scope、提交后变更内容、过期或不可解析引用均不能记为 `met`。Core 验证来源、作用范围、版本及门禁，主 Bot 承担语义判断。已经授权或政策强制的独立核验仍必须通过，普通小改用可信工程事实逐条复核即可。真实权限、Unknown Outcome、关闭前原人工门和执行签收均保持原约束。

**标准上限。** 新建和修改完成清单统一采用 **1..8** 个标准，单句标准归一成一条带稳定 ID 的清单。Matter 和新 Run 的输入校验共享同一上限；初始项由 Core 标为 `open`。派发冻结当前标准版本，排除有效豁免项，全豁免时不需执行 Run；如果仍需执行新工作，先修订为含可验标准的新约定。存量 9–16 条原样可读、可逐条核对并可凭已有绑定候选或可信直做结项。新增执行轮前须经原约定修订及必要用户批准缩至 8 条以内；返回明确诊断，禁止静默截断、自动豁免或覆盖旧约定。UI 的实时状态读取当前有效处置，核对失效时回到待核验，旧结项快照继续显示其原版本事实。

**唤醒与旧轮修复。** 落盘/对账时分别为首次结算、相关结果版本变化、独立审阅回执、真实 `resultAcceptance` 新 revision、人工门结算写有界唤醒意图。去重身份包含 scope、matterId、事件种类、原业务主体及事实版本（Run 含 epoch/结果版本；签收含 acceptance revision）。用事务 outbox 先写后发，下一轮即使没收到实时通知也能核对；相同事实重放复用原回执，关单或撤权后取消无效通知。已 accepted 的旧轮缺复核时可直接给其固定真实 Evidence 补交审阅，或通过同 Matter 派发独立只读审阅并绑定原冻结候选。原 acceptance 不可变。若源失效、候选漂移或原强制独立门缺有效通过事实，走获准的冻结审阅、合法豁免或新执行；已接受轮的重验禁令仍生效。补证路径同时适用于升级读取到的同类断点，避免靠改历史恢复。

**关单交易。** 对选定候选校验有效核对覆盖全部现行条目、原签收满足（如果有）、无待决/未结算影响；把已验证项写 `met`，保留 `waived` 及回执。固定主持 Bot、候选、约定版本、逐条理由、Evidence 引用、交付物快照与原接受身份，追加 `matter_delivered` 并同交易入主聊天 outbox。投递用 `(scope,matterId,deliveryActivityId)` 去重，生成可直回原结项事件的 `MatterDeliveryCard`，重连可恢复；重开保存旧快照并生成新关闭代次，按现有准入使用新轮或本代新的真实直接证据。取消按原停稳对账，禁止构造交付。关单无 `git merge`、`git push`、开 PR 或清理 Worktree 副作用，相关操作均走原授权和回执。[交付 outbox](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/crates/peer-project-agent/src/matter/host.rs#L132-L175) · [MatterDeliveryCard](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/apps/desktop/renderer/src/project-agent/matter/MatterDeliveryCard.tsx#L12-L60)

## D3 · Core 统一 Matter 活动与来源读模型

在既有 `project.matter.get` 和 Matter 目录读口追加共享投影。详情返回当前 Matter/brief 版本、宿主允许的动作和等待原因、精确来源、Run 摘要、产物以及活动页。模型 `read_matter` 消费同源有界投影，具可定位的证据和待办。底层继续使用原 Matter SQLite 事务、Run 归属、协调日志及线程 Store。每个活动有稳定 `activityId`、Matter 内 `seq`、种类、主体、来源版本、短摘要和来源引用。时间和时区只用来展示。线程正文、完整问答上下文、长日志、截图及原 Evidence 用受准的原记录读取，活动索引保留可查指针与短投影。

**因果准入与分页。** 原 Matter 活动沿用已有单调 seq，`created/delivered/reopened/cancelled` 在读投影映射为本表事件名称。新增跨流记录以受准 `(scope,matterId,sourceStream,sourceRecordId,sourceRevision)` 幂等写入同一 Matter 事务序列，跨流的适配器使用原日志顺序/持久版本、可信 Run 绑定或线程元数据。事务同时提交新 seq 与该源已消费的连续 watermark。首个 Run 事实须越过其 `run_dispatched`，Run 关联的决定须越过其升级请求，回答须越过其原问题，回灌须越过回答，结项须越过其审阅和必需签收。来源暂缺时保留缺口并重读，后续同源记录不可跳过其水位；独立来源之间用实际准入 seq 排序。旧 Matter 以已持久原活动作稳定前缀，仍可核实的历史映射追加准入记录或填充对应活动指针，遵守源内次序与可证明依赖；未知的跨源先后不表述为历史精确排序，缺源展示原因。禁止按客户端时钟拼接或重排旧 seq。

首次读取返回已准入 `snapshotSeq`，历史游标包含 scope、Matter、快照和排他 `beforeSeq`，后页继续同一快照。在最新视口，增量从已确认 `afterSeq` 读取，按 seq 去重并入；过期/撤权/跨对象游标拒绝，重读当前可用对象并保留合法阅读锚。迟到来源的新活动用新 seq，不改已交付页的身份。统一读模型由 Core 执行授权和撤权，客户端只合并匹配对象和请求代次的返回。不能读取来源时保持可读且获准的历史事实，移除不可见内容并停用相应动作。

| 活动类型 | 可读投影和权威来源 |
|---|---|
| `matter_created` | 创建者、约定版本、来源深链。保留约定及状态变化的既有审计活动。 |
| `run_dispatched` | 按准入顺序分配稳定子 Agent 序号，角色、隔离准备/实际回执以及完整 `(matterId,sessionId,followUpEpoch)`。同 Session 不同 epoch 各自可达，运行中轮内 steer 不另生 Run。 |
| `worker_coordination` | 原 `CoordinationLog` 的上报、问询、父级裁决、投递与观察摘要。主 Bot 能自行处理的保持安静，以原事件、请求和回执去重。与结构化决定相关的升级或回答链接到同一卡。承接 ADR 143 D6。 |
| `decision_asked` / `decision_answered` | 保留原问题、上下文、请求身份、所有选项与各摘要、推荐项、真实选择或自由文字、用户回执和当前回灌状态。原问题所在卡保持身份，回答有独立事件与 seq，可定位原卡，无需重复长正文。按原日志区分「待回答」「已记录 · 待回灌」「已投递」「子 Agent 已读」「回灌失败／受阻」。主 Bot 自己的决定无 Worker 即表示「已记录给主 Bot」。 |
| `run_settled` | 相应轮的原终态/结果版本、可核实的测试、构建与核验概要及诊断。后续签收和逐项核对通过同一活动读出各自真实进度。 |
| `deliverable_linked` | 类型化产物、关联审计身份及可见的有效性/失效诊断，按 D5。 |
| `matter_comment` / `matter_thread_message` | 静默备注与真正用户/主 Bot 线程消息各持来源身份。实时输入以 inputId 和原消息去重，回显仅在真实接收时接管草稿。 |
| `matter_delivered` | 固定的主 Bot 逐项验收、签收和不可变交付物快照，轻卡直链该条。 |
| `matter_reopened` / `matter_cancelled` | 宿主理由、回执、关闭代次及原快照链接。取消申请和真实停稳按现有事实区分。 |

新增可空 `originChatId`、`originMessageId`，保留 `origin={kind,ref}`。由 Core 从同 workspace 的真实发起锚点成对绑定，创建时固定。兼容读取仅可沿已有 message 引用和经核对的父对话证明生成深链。Desktop 与 TUI 点击后进入原主聊天、分页载入并定位高亮该消息。不可达时显示「来源消息不可用」及可公开原因。若主聊仍可访问，可另行打开主聊天。手动、守望、已断链等来源继续显示可证原类型。[Matter 事务与原来源](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/crates/peer-project-agent/src/matter.rs#L450-L486) · [Store 表](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/crates/peer-store/src/matter/schema.sql#L45-L108) · [原线程](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/crates/peer-project-agent/src/matter/thread.rs#L7-L45) · [协调投影](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/crates/peer-project-agent/src/coordination_log.rs#L253-L343) · [决定回执](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/crates/peer-runtime/src/parent_coordination/journal.rs#L900-L987)

## D4 · 整个产品从 Matter 寻址，Run 为子视图

> **2026-12-07 Item #228 方案 B。** 下文「主聊天 Touch Bar」不再作为可见入口。主对话顶栏横向任务书条退役。任务书在右侧「工作现场」只展示一份。见 [文末修订](#item-228-plan-b-2026-12-07)。代码与发布验收另记。

Desktop 左栏 Bot 任务树、右侧工作现场及其「历史」、~~主聊天 Touch Bar「进行中／历史任务」、~~系统及产品通知、交付轻卡，与 TUI 对应入口统一消费 Core 的权威 owner。经确认存在 `matterId` 时主入口统一打开 `MatterDetailView` 或 `FrostPage::Matter`，可附 decision/activity 锚点。计数及分页先按 Matter 汇总，普通 Session 保留其真实唯一身份。已知绑定的行在详情暂不可读时显示失败/重试，禁止回退打开裸会话或暴露已撤权内容。审批通知仍回到原宿主审批门，经任务手册定位只改变导航。已公开的无主旧 Session 按原身份只读回看。兼容入口中新产生的显式无单执行仍可通过其原合法运行时和审批入口处理。 [Desktop 侧栏](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/apps/desktop/renderer/src/project-agent/BotSidebarTasks.tsx#L22-L65) · [工作现场](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/apps/desktop/renderer/src/project-agent/conversation/BotWorkPanel.tsx#L39) · [Touch Bar](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/apps/desktop/renderer/src/project-agent/conversation/TouchBarTray.tsx#L45-L110) · [Matter 详情](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/apps/desktop/renderer/src/project-agent/matter/MatterDetailView.tsx#L80-L141) · [TUI 入口模型](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/crates/peer-tui/src/frost/mod.rs#L28-L49)

只有手册顶部和活动行的 Run 胶囊等显式下钻使用完整 `(matterId,sessionId,followUpEpoch)` 打开 `TaskWorkspaceView` 或对应 TUI Run 子页，面包屑 `Bot > 任务书 #N > 子 Agent #k`。2026-12-08 ADR 159：该视图只读打开已发布的 `report.md` 与 `diff.json`，不把模型自述当成 diff。工具流、终端记录、Scope、工作计划、Worktree 和 Evidence 保有原权限。epoch 不匹配的旧轮显示原可证只读详情，原记录缺失则解释原因。退回手册恢复该胶囊的焦点及阅读锚。若胶囊撤权，回到当前可访问的标题或行。两处底部输入均标明收件人是主 Bot 的当前独立任务书线程。Run 身份仅作为上下文，由主 Bot 决定是否下发。 [Run 执行现场](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/apps/desktop/renderer/src/project-agent/task-workspace/TaskWorkspaceView.tsx#L246-L280)

## D5 · 可点击的类型化交付物

> **2026-12-05 修订。** 会话和 Matter 的宿主记录承载产物归属、可用性与交付回链。视觉材料直接核对截图时效回执与当前验收目标。见 [ADR 152 D1](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md#d1--退役全局-evidence-账本)。

以宿主 Evidence Index、Git Lineage、DeliveryBinding 或显式受准关联审计记录生成 `{deliverableId,kind,label,sourceRef,candidateVersion,runRef?,validity,reasonCode?}`。来源解析结果决定实际支持的动作。每次读和每次打开重新校验 scope、用户读取授权和对象身份。悬浮与预览不能触发权限、命令、写文件或 Git 改动。活动区留固定关联事实，结项区使用不可变快照。有效性另按当前可达性投影为「可打开」「来源失效」「身份已变化」「读取受限」或「待确认」并附可公开原因。撤权时隐藏受保护内容，仍获准的事实可保留诊断。

| 类型 | 核验并固定的身份 | 打开动作 |
|---|---|---|
| Worktree | 已绑定 repo/common-dir、checkout、实际隔离与宿主路径 | 受准路径及来源详情，可进入该 Run 的 Git/Scope。宿主验证后读当前 Diff，明示当前工作树版本。清理后保留已归档 commit/diff 引用。 |
| Branch / Commit | 仓库 repoId、完整 ref、冻结 base SHA、候选完整 SHA，并按需显示已观测 tip | 分支与基线说明、复制已核验 ref/SHA，打开固定 commit 或 Diff。分支前移时保留交付时 SHA，并注明当前状态。 |
| Diff | 冻结 base/target 或索引到受准的不可变差异快照 | 使用现有只读 Diff 资源读口，得到确切版本。失效时保留摘要及原因。 |
| PR | 由可信 Git 服务/受准连接器或验证回执取得 canonical HTTPS 目标、repo、PR number、head/base 版本，关联审计操作记录 | 打开宿主验证的 PR。状态以重新读取的可信回执为准，快照用当时事实。模型文本里的 URL、标题或号码仅作文字，不能得到可信胶囊。 |
| 文件 / 截图 | 已登记 artifact/Evidence ID、固定版本、媒体类型/大小以及可核验源和摘要 | 经宿主校验打开原文件或截图的只读预览。禁止越界路径、symlink 替换和伪造类型。截图用实物 Evidence。 |

顶部呈现当前任务关联，结项区呈现该次快照，重开保留各代。Git 合回与 PR 状态只在独立事实到达后变化。 [现有交付和产物收集](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/crates/peer-project-agent/src/matter/execution.rs#L10-L76) · [现有 Git 血统 UI](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/apps/desktop/renderer/src/project-agent/task-workspace/TaskBranchLineage.tsx#L29-L65)

## D6 · Desktop 与 Native CLI/TUI 2.0 共用行为

Matter 与其 Run 现场的普通文本提交统一调用宿主 `projectAgentSubmitInput` 对应的原生输入方法，携带 `workspaceId,matterId,inputId,text`。可带已核对 Run 引用，收件人仍为主 Bot。Core 先持久接收，调度该 Matter 线程并返回输入回执。TUI `Enter` 默认发送。显式静默备注走 `project.matter.comment`，追加活动且无唤醒。提交前检查作用对象、可操作权限和草稿。重试用同一 ID，发送失败、重连或竞争时保留可编辑原稿与回执对账。对已关闭单可发起只读追问，执行和约定推进先满足现行重开规则。 [Desktop/Core 输入](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/crates/peer-core-rpc/src/project_bot_live.rs#L721-L744) · [Matter 输入宿主](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/crates/peer-project-agent/src/host.rs#L3664-L3692) · [TUI 旧评论路径](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/crates/peer-cli/src/terminal/bot_shell/matter.rs#L769-L831)

待决时普通 composer 仍发给主 Bot。明确进入「自由回答」控件后，Enter 提交结构化决定。两端均呈现完整 1–5 项、推荐项与自由文字，既有纯开放问题继续用文字回答。决策操作携带 `decisionId`、当前决定 revision、稳定 inputId 和恰一个 `optionId` 或 `text`，沿用原 ADR 143 用户回执、checkpoint 与回灌链。过期或并发答案返回当前决定，保留未发送原稿，已持久答复显示原问答。Run 选择、重读及回链一律以完整 epoch 身份为准。 [升级选项 schema](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/crates/peer-project-agent/src/provider.rs#L336-L355) · [TUI 详情渲染](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/crates/peer-tui/src/frost/render.rs#L557-L789) · [现有选项截断](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/crates/peer-cli/src/terminal/bot_shell/matter.rs#L659-L706)

`peer bots matter` 共用授权工作区及唯一 Matter 解析器，目标接受 `#N` 或 Matter ID，`#N` 仅在该 workspace 解析。保留现有纯数字编号简写及 `--workspace`、`--json` 参数。无明确 workspace 时沿已选 workspace，冲突或未选时返回可操作诊断。机器输出稳定 JSON，受拒退出非零并提供宿主错误码。

| 子命令 | 作用与输出 |
|---|---|
| `list [--cursor CURSOR] [--limit N]` | 读取授权工作区任务清单和分页回执，历史/在做/待决定使用共用归属与计数。 |
| `show TARGET [--cursor CURSOR] [--limit N]` | 输出详情和 D3 活动页及 continuation，保留完整 Run 身份、决定、产物与有效性。 |
| `comment TARGET --text TEXT [--operation-id ID]` | 使用原评论方法，返回记录 ID，无唤醒和无决定效果。保留已发布的参数兼容。 |
| `send TARGET --text TEXT [--input-id ID]` | 持久投递 Matter 主 Bot 线程，返回排队或已接收的输入回执，不等待模型结果。 |
| `answer TARGET --decision-id ID --revision N (--option-id ID \| --text TEXT) [--input-id ID]` | 提交同一决定的原生回执，返回记录和回灌状态。重复 ID 同负载回读原回执。 |
| `open TARGET` | 有 TTY 时在原生 Bot shell 打开同一 Matter。无 TTY 返回明确错误及可复制目标，供 `show` 使用。Run 从详情显式下钻。 |

CLI 保留既有作用域、JSON 和操作 ID 规则。`send/answer` 首次省略 ID 时由CLI 在第一次提交时生成，Core 在回执中返回该 ID；无法确认结果时 CLI 仍显示 ID，重试传原 ID。相同 ID 不同负载返回冲突，权限与 CAS 在宿主检查。命令不提供绕过 Model/宿主的派发或强关。 [现有 CLI 命令](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/crates/peer-cli/src/bots/matter.rs#L159-L205) · [Core Matter RPC](https://github.com/ly-ccx/Peer-Agent/blob/04de69985abde23221a5cd74eab5acede5dab7eb/crates/peer-core-rpc/src/project_matter.rs#L182-L223)

## D7 · RC.51 三期实施和实机验收

在 `PeerAgent/rc-51-train` 下分期 PR，依次确认前期界面契约与数据兼容。使用增量、可回读迁移，按现行 writer floor 和单 Core 写者契约处理旧宿主。Phase 1 默认路径先在实现候选与真实 Core 入口验证。组合候选中默认启用须在 Desktop 和 Native 均能处理对应决定、输入、关闭和恢复。逐期撤回先停入口和新准入，保留已持久 Matter、绑定、原签收、Evidence、未决门和 outbox，按现行安全点完成或恢复。 [双宿主架构 ADR](./133-unified-rust-core-and-dual-host-architecture.md) · [发版流程](../../playbook/release-process.md)

| 期别 | 独立验收及合流 |
|---|---|
| Phase 1 · Rust Core | D1 默认立单/显式无单，D2 逐条核验与四阶段迁移，D3 统一活动读模型及 D5 产物来源解析。RPC/Protocol 向两端提供同源入口。完成真实 loopback LLM 端到端和旧 accepted/崩溃恢复。 |
| Phase 2 · Desktop | Frost v2 1:1 任务手册、决策、来源/资源预览、Run 下钻和所有入口直达手册。隔离 profile 实拍 Paper/Obsidian，提交可复核 DOM、计算样式和交互断言。补正 L1 全局 Bot 计数，全局行单列，项目范围只数真实项目。工作现场/历史按授权对象、owner 折叠后计数，空集、仅全局、全局加 N 工作区、重连与撤权在同一候选核对。 |
| Phase 3 · Native CLI/TUI | 同输入队列、完整决定选项及自由回答、三档布局与可访问降级、精确 Run 身份、CLI 六命令。用真 PTY 核对宽窄、回复、回执、恢复。同步双语 README 与官网用法，检查生成输出与文档一致。 |

**12 项硬门。** 用临时真实 Git 仓和隔离数据根。固定实现候选 SHA、Loopback 请求/RPC 及 Store 回执、分支与候选 SHA。Electron 保存双主题截图和可量化断言，TUI 保存真 PTY 记录。Loopback 模型通过真实接口返回工具调用或内容，Worker 真执行，Verifier（测试涉及强制独立核验时）走真 Host。全链禁止手工注入 fake `passed`、fake `accepted`、假的 Evidence 或绕门直写 Store。旧已接受候选用未升级宿主经真实流程先生成。单 PR 按列车 L0 执行，最终同树组合候选执行三端 L2（macOS、Ubuntu、Windows MSVC）及标准 `qa:product:capture`。

| # | 正常入口和故障注入 | 通过证据 |
|---|---|---|
| 01 | 主聊天 → 主 Bot 自动立单 → 隔离 Write Run → Worker 升级问询 → 用户就地拍板 → Worker 完成 → 主 Bot 逐条核验 → Session 接受 → Matter 交付 → 主聊天轻卡 | 真实节点、唯一 Matter、同一请求和回灌、Worktree、indexed Evidence、签收和交付次序全部可回读。轻卡回到原结项活动，发起链接回原用户消息。 |
| 02 | 主聊天短答／只读／单轮直做、显式无单派发及显式 0 Run 留档 | 轻量和无单兼容路径不生成 Matter。0 Run 有真实 Direct Tool Evidence 并结项。伪造或主聊无归属的直接工具引用受拒。 |
| 03 | 审阅逐条提交、机械检查失败、必做独立核验与合法豁免 | 跨 scope、错 epoch、错版本、废证和无真回执的 waiver 均受拒。逐项处置可追溯。合法豁免原样记录，旧 9–16 不截断，新 1/8 可派、9 明确拒绝。 |
| 04 | 从真实已接受旧轮打开断点，在结果、签收、关闭和轻卡消费之间重启或重复投递 | 保留原 acceptance，经真实旧 Evidence 或冻结独立只读审阅补证。后验收重唤醒，快照与卡片一份，主 checkout 的 HEAD/index/dirty 和远端 refs 不因关闭改变。 |
| 05 | 真实隔离写和冻结候选并发审阅、准备失败、多仓消歧、越权及 Unknown Outcome | 真实工作树及绑定可证，只允许 1 写 + 1 冻结审阅。审批/Claim/未知门有效，修正准备可恢复且仅启动一次。 |
| 06 | 同 Session 两个 epoch、同单新 Session、原无主历史、同标题不同任务及全量入口 | 所有权威归属行回同一任务手册，特定 Run 精确下钻。旧无主只读原身份。去重先于计数、搜索和分页，L1 全局 Bot 计数用例有效。 |
| 07 | 多源乱序、短页、重复 wake、历史导入、撤权后迟到 | Core 返回同一因果 seq、请求身份及连续水位。无重复或跳项，已读历史保持锚点，撤权后的正文及动作不可达。 |
| 08 | 父 Bot 自治、用户从 5 选项选最后一项或自由回答、冲突/过期、原生审批覆盖 | 原回答、推荐项、真实回执与回灌分段保留。主 Bot 自治时无用户待办。原生审批独立校验，重开后的旧投影无权限。 |
| 09 | 同一候选的 Worktree/Branch/Commit/Diff/PR/文件/截图及失效 | 全部正常解析路径可达。文本假 PR 不升级。删除工作树、分支漂移、权限失效或路径替换后有诚实诊断，快照固定。 |
| 10 | Electron Paper/Obsidian，基准尺寸与窄窗/文字放大，降低动效/键盘/中文 IME | 原型几何按设计阈值量化，正常及异常状态可读。运行 CSS/DOM、焦点归还、阅读锚与草稿均留证。 |
| 11 | Native CLI 六命令与真 PTY 窄中宽，五项/自由回答、发送/静默备注、ANSI 256/ASCII | 同一 Core 回执和结构化顺序。普通发送真实唤醒原线程、备注无唤醒，重连/缩放保持对象、草稿和读位。双语 README/官网可按文档操作。 |
| 12 | 重开/取消/真实停止失败、手工来源与已断来源、最终组合候选 | 旧结项与证据可达，取消/未知保留原诊断，来源降级不乱跳。三端 L2、标准视觉与产品验收证据绑定最终候选树。 |

## 2026-12-03 · 持久化同事工作台衔接

Phase 1 Core 与协议已随 [Peer-Agent #464](https://github.com/ly-ccx/Peer-Agent/pull/464) 合入 rc.51 列车。最终组合候选的验收仍按 D7 执行。

D2/D6 用 Tier 2 / Tier 3 和 Pages 承载同一任务手册，Run 沿原 epoch 下钻。D5 增加群来源与双向深链。Phase 1 为前驱，后两期从统一壳交付，保留本 ADR 的逐条有据关闭和 12 项硬门。 [ADR 148](./148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md)

<a id="thin-ledger-desktop-2026-12-06"></a>
## 2026-12-06 · RC.54 Desktop 薄账本

Item #215（`e3191`）批准完成标准、原位决定与状态反馈、关联执行与外链、关键进展四区。D3 的宿主因果 seq 与决定身份仍为依据，回答保留在原问题位置，回灌按宿主已观察到的状态呈现。D4 的工作现场和联动入口传递决定锚点；运行链接以原 epoch 下钻，返回恢复触发点与读位。工具过程留在执行视图。

逐项验收、结项门禁、冻结交付快照和 Worktree 生命周期仍消费原宿主事实。尚无宿主事实的 PR 状态、外部等待、回收、执行结果及关闭资格不由界面推断。输入沿 D6，普通发送只进入指定任务书线程，静默备注不触发执行。

<a id="item-228-plan-b-2026-12-07"></a>
## 2026-12-07 · Item #228 方案 B：工作现场是任务书的唯一可见总账

项目主人于 2026-12-07 批准 1:1 Frost v2 设计稿并启动施工。本节修订 D4 的桌面可见入口。代码与发布验收另记。

- 退役主对话顶栏横向任务书条。同一屏不并列两份任务书正文。
- 活跃任务书、产出与文档、自动化与守望、统一历史归档只归右侧「工作现场」。
- 工作现场收起时不回弹任何顶部横条，也不回弹输入框上方的 `1 个任务 / 历史任务 N` 汇总条。仅在聊天顶栏右上角「工作现场」图标的右上角显示极简中性数字徽标：不用蓝或红报警色；工作现场处于展开态，或活跃数为 0 时，徽标隐藏。
- 点该图标、对话内联任务行或左侧栏子任务行，展开右侧工作现场并聚焦对应任务书。左栏活跃子行与对话内联行保留，它们是入口，不是第二份任务书。
- D4 的 Matter 寻址、Run 下钻、计数先按 Matter 汇总，以及通知回到原审批门，继续有效。TUI 入口不因本节改写。立单、核对与关闭事务不变。

<a id="item-230-honest-states-2026-12-07"></a>
## 2026-12-07 · Item #230：诚实任务书状态、同目标去重与空重复草稿

Item #230（`e3528`）已批准设计稿并启动施工，代码与发布验收另记。本节修订 D1 的 `create_matter` 与 D4 右侧任务书的可见状态，并给取消权增加一条窄例外。D2 的逐条核对、关单交易和已启动 Run 的用户取消边界继续有效。判定与 [ADR 141](./141-bot-matter-brief-work-panel-and-thread-architecture.md#item-230-honest-states-2026-12-07) 同日修订为同一份派生。

### 单一 `MatterDisplayState`

右侧「工作现场 → 任务书」列表与任务书详情读取同一次派生，两处标签 100% 同源。废除把非 running 的活跃任务书一刀切显示成「等待中」。`MatterDisplayState` 只是展示投影，不新增存储状态，也不改写 `pending`、`in_progress`、`waiting`、`delivered`、`cancelled`。已交付与已取消仍用各自终态，不进入下表。其他投影这份任务书状态的入口使用同一派生。

按下列顺序取第一条命中。最新 Run 指宿主按准入顺序记录的最后一轮，不以客户端时钟挑选。

| 顺序 | 宿主事实 | 展示 |
|---|---|---|
| 1 | 存在未结算的宿主决定、问题或审批 | **待你拍板** |
| 2 | 存在运行中的 Run | **推进中** |
| 3 | 最新 Run 已是 `result_ready`，签收尚未写入 | **待验收** |
| 4 | 最新 Run 失败，或该轮执行受阻且当前没有更新的运行中 Run | **执行受阻** |
| 5 | 存储状态为 `waiting`，唤醒源是真实外部阻塞（PR/CI watch、timer、Objective Watch 或其他已登记的外部唤醒），且不是未决用户决定，也不是失败或未启动 | **等待中** |
| 6 | 存储状态为 `pending`（`status == Pending`），且 `runs` 为空 | **未启动** |

`result_ready` 待签收只显示「待验收」，它本身不是「待你拍板」。另有未结算决定或审批时，顺序 1 优先。只有顺序 5 命中才显示「等待中」，详情同时保留该外部唤醒源。未命中上表的活跃任务书保持宿主事实可读；列表与详情给出同一个未命中结果，禁止改写成「等待中」。

### `create_matter` 防呆去重

同一项目 scope、同一已确认目标下，若已有未关闭任务书，`create_matter` 不分配新 `#N`，回传既有 `matterId`、`revision` 和去重事实。已有多份时回传编号最小的那一份。标题相似、时间相邻或目录相近不能当成同一目标。多个真实独立目标仍分单。operation ID 重放沿 D1 的原回执。这是宿主门禁，不替代 D1「先复用已确认目标」的模型路径。

### 主 Bot 有界取消空重复草稿

`Actor::Bot` 的主 Bot 可以取消自己误建的空重复草稿，而且只能取消这种草稿。宿主不采信模型自称「重复」或「误建」。调用者必须是这份任务书的创建者；Worker 没有 Matter 写工具，不能走这条路径。同一项目、同一已确认目标下必须仍有另一份未关闭任务书，取消不得拿走最后一份。

在此之上，下列四项安全前置必须同时成立：

1. `status == Pending`。
2. `runs.is_empty()`。
3. 没有未决用户决定。
4. 没有外部副作用，也没有资源 Claim。

请求还要附带非空 `reason`。`reason` 写入取消活动，供审计。任一条件不成立就拒绝，并且不改变状态。

取消仍走既有取消交易，不新开写工具，原活动保留。已经启动过 Run，或带有外部副作用、资源 Claim、未决用户决定的任务书，取消权仍只在用户或既有授权策略。这条路径不能完成 D2 的交付，也不能把未知执行效果写成已取消。未知执行效果沿 [ADR 126](./126-execution-resource-claim-closure-and-unknown-retention.md) 与 [ADR 127](./127-unknown-outcome-reconciliation-and-delegated-resolution.md)。

<a id="adr159-revision-2026-12-08"></a>

## 2026-12-08 · ADR 159：报告不是验收

[ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 修订 D1 的工具名、D2 的候选载体、D3 的协同活动来源和 D4 的下钻文件。`report.md` 是候选叙述，单独存在不能把标准写成 `met`，也不能跳过四阶段。文书缺漏进入 `in_review` 或返回可恢复错误，不把 Worker 判成失败。`DELIVERY_CRITERION_UNVERIFIED`、标准上限 1..8，以及关单不 merge、不 push、不删 Worktree，全部保持。短直做仍留主聊天。
