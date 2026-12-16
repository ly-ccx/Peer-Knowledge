# Peer Knowledge

创建时间：2026-06-25

最后更新：2026-12-16（Item #530 冻结 ADR 163）。前次 2026-12-15（Item #504 登记 ADR 162）。前次 2026-12-14（Item #476 登记 ADR 161）。前次 2026-12-12（Item #402 登记 ADR 160）。前次 2026-12-10（Item #327 修订 ADR 150 / 154 / 155 / 158 / 159：废除对话级引擎强锁定与手动「交接上下文」拆分只读新线程，确立原地无缝切换引擎 + 后台静默上下文续接 + 旧锁定态平滑解封，保留单次后台子 Worker Run/Attempt 冻结与安全隔离红线。前次 2026-12-08 登记 ADR 159，2026-12-07 登记 ADR 156、ADR 157、ADR 158、Item #218 方案 B、遗留占用宿主自收口，以及本地真包构建与主人实机验收。当时下一可用 ADR 编号为 160+）

Peer Agent 开发知识库。与代码仓 `peer_agent` 解耦，专注于架构决策、设计规范、开发经验和运维流程。

## 最高工程指导

所有 Coding Agent 开始设计、修改或评审前，必须先读取 [Coding Agent 工程总纲](knowledge/architecture/00-engineering-philosophy.md)。该文件是跨项目最高工程指导和唯一权威正文；本入口只规定知识仓的定位、操作和交付方式，不复制总纲。项目有效 ADR 与专项契约继续约束具体实现，不能因通用原则被静默改写。

## 关联代码仓

- 代码仓名：`peer_agent`（package name: `peer-agent`，Electron + Vite Desktop、原生 Rust Core 与 CLI/TUI monorepo）
- 远程仓库：https://github.com/ly-ccx/Peer-Agent
- Engineering Delivery Consensus、Validation Scope 和 Release Pull Request Gate 见代码仓 [`Peer-Agent/AGENTS.md`](https://github.com/ly-ccx/Peer-Agent/blob/PeerAgent/dev/0.1.0/AGENTS.md)。
- 本地目录别名：`Peer-Agent`、`peer_agent`、`peer-agent`
- 说明：本知识库只存知识，代码改动一律在该代码仓落地。

不要把本机绝对路径写进本仓库。历史文档里出现的 `/Users/...` 只是撰写时的现场记录，不是克隆约定。

## 本机路径解析

按以下顺序解析代码仓根目录，解析到就停止：

1. 环境变量 `PEER_AGENT_ROOT`（目录必须存在）
2. 本仓根目录的 gitignored 文件 `.peer-workspace.local.json`（字段 `peerAgentRoot`）
3. 与本仓同级、且目录名匹配代码仓别名的目录
4. 当前多根工作区里已经打开的代码仓文件夹

知识仓自身可用 `PEER_KNOWLEDGE_ROOT`、`.peer-workspace.local.json` 的 `peerKnowledgeRoot`、或别名 `Peer-Knowledge` / `peer-knowledge` 做对称解析。

解析失败就询问，不要编造家目录路径，也不要把解析结果提交进 Git。

## 工作入口

日常入口是代码仓，不是本仓。Cursor / Agent 默认以 `Peer-Agent` 为第一工作区根；本仓按需挂在旁边。

2026-11-06 起，修改和新增功能都先过 `knowledge/decisions/00-adr-map.md` 和相关 ADR，再分级。已有决定且边界不动就按那篇实现；没有决定、决定冲突，或要改已写明的边界，就先修订或新增 ADR 和图谱，再写代码。细则见 `playbook/change-intake.md`。

| 级别 | 先做什么 | 改动落在哪 |
|---|---|---|
| C | 先过 ADR，确认只是局部表达、不碰已有决定 | 代码仓 |
| B | 先过 ADR；边界没动就在回复里点名读过的文件 | 代码为主，知识为辅 |
| A | 先改 ADR 和图谱，再实现 | 先知识，后代码 |

从本仓发起会话，不等于向本仓交付。可执行改动仍提交到代码仓。

## Git 同步

本地一旦 commit，必须在同一轮立刻 push 到当前跟踪的远程分支。多设备以 `origin` 为准；不要把提交只留在本机。

更短的入口说明见 `playbook/change-intake.md`。
项目代理落地进入 0.1.0 大版本（ADR 80–85）：版本计划见 `design/product/v0.1.0-release-plan.md`，执行约定见 `playbook/project-agent-implementation-handbook.md`，任务卡见 `playbook/v0.1.0/`；任何模型接手相关任务前必须先读。
产品理念与价值对齐见 `design/product/peer-product-alignment.md`（产品链路唯一对齐方向）。

## 产品体验规范（2026-10-23 起生效）

后续所有 Peer 产品设计与实现必须依据自己的规范。涉及视觉、组件、文案、输入、焦点、滚动、状态反馈或动画时，先读相关章节：

- `knowledge/specifications/peer-product-experience-standard.md`：Frost 视觉、组件与规范优先级。
- `knowledge/specifications/peer-human-agent-interaction-contract.md`：输入、行动权、授权、结果、恢复与用户控制。
- `knowledge/specifications/motion-system.md`：集中动效、语义选型、可中断与减少动效。
- `knowledge/specifications/transition-system.md`：页面、层级、对象切换时的输入、焦点、阅读位置与恢复连续性。
- `playbook/product-experience-development.md`：需求、实现、内容/diff 审阅与发布验收。

产品北极星和架构治理分别保留其权威。上述规范取代旧设计文件中相冲突的体验条款；历史 Demo 与 `design/product/open-claude-ui-study.md` 是参考依据，不是第二套规范。新文档不得另立配色、交互状态机或动画体系。

硬约束：意图有回执、行动有归属、执行有边界、结果有依据、中断可恢复、注意力归用户。复用 Frost/`--ui-*`、共享 SVG 与动效/焦点/滚动 seam；不能以点击、timer、动画或助手文本冒充权限、执行成功或 Evidence。

开发共识（2026-11-03）适用于全部后续修改。实现者承担验证与已有状态恢复责任，须执行与改动范围相称的验证，定位和修正相关失败并保留记录。存量恢复需要实际恢复证据。纯文档与指令改动核对内容、引用和差异。本共识取代 2026-10-22 的日常不自动验证约定。详见 [工程哲学与开发共识](knowledge/architecture/00-engineering-philosophy.md)。

全产品存量登记见 `design/product/peer-interaction-standardization-matrix.md` 与 `design/product/peer-ui-motion-transition-matrix.md`；具体排程见 `design/product/peer-product-renovation-plan.md`。新增或改变页面、组件与状态时，同步对应矩阵和改造任务；静态已存在不等于候选验收已通过。

规范定义应有行为，不表示存量已全部实现。知识只沉淀在本仓，运行时实现仍落代码仓；新增权限、Evidence、协议、System Context 或存储边界仍按 A/B 分级治理。

## 分层验证与 RC 集成分支合批（2026-12-02）

> rc.55 按 [ADR 163 §9.2](knowledge/decisions/163-single-logical-conversation-unified-sqlite-kernel-and-worker-mailbox.md) 执行「本地先测、定版再 CI」。下文先跑三端 L2 再交主人实测的顺序对 rc.55 不适用，所有门禁仍须通过。

负责人于 2026-12-02 批准「方案 1 · RC 集成分支合批」。RC 的 PR 目标与 CI 门禁按本节和[发版流程](playbook/release-process.md)执行，取代早期任务卡、设计稿和收尾记录里要求发布前合并全仓 PR 或日常逐单等待云端 CI 的流程描述。

- **开列车** 每轮从受保护的 `PeerAgent/dev/0.1.0` 拉出临时分支 `PeerAgent/rc-<N>-train`，首轮为 `PeerAgent/rc-50-train`。列车分支不受保护，指向它的 PR 和推送到它的提交均不自动触发 GitHub Actions CI。
- **子需求 PR 与 L0** 日常子需求从当前列车切分支，PR 统一指向列车。Worker 核对 diff，按影响范围完成受影响 crate 的编译、`fmt`、`clippy`、单测与零 `unsafe` 检查，相关包测试与定向冒烟，以及 `architecture:check`、`ui:check`。UI 或交互改动须提供隔离数据下的真实 Electron 浅色和深色两套截图，并附 DOM 和计算样式的量化断言。纯文档核对内容、引用与 diff。本机 L0 通过且 PR 无冲突即可报审，无需逐单等待 GitHub Actions 三端云端 CI。主理人完成代码与适用的 1:1 视觉终审后，直接 Squash Merge 到列车分支，每单保留一个独立提交供 `git bisect` 归因。日常单 PR 禁止在本地跑全量 `pnpm test`、全量 `scripts/native-cli/verify.mjs` 或全量 200-Bot 烟测。
- **唯一汇总 PR 与 L2** 冻结本轮纳入清单，核对各项及发版准备已进入列车。将无关 Draft 与未完成工作顺延，记录原因。由列车分支向受保护的 `PeerAgent/dev/0.1.0` 提唯一一个汇总 PR，在最终组合候选集中执行一次完整三端全量 CI（macOS L2、Ubuntu L2、Windows MSVC），并完成标准 `qa:product:capture` 视觉验收。自动 CI 若只跑 L1，按[发版流程](playbook/release-process.md)在同步开发线后的 PR 源分支手动触发 L2，核对受测文件树与合并候选一致。候选源码变化后，将验证证据重新绑定到新候选。三端全绿只完成合入前的自动化门禁之一。合流还须通过五道零泄漏真包门禁，以及下面的本地真包构建与主人实机验收。只有主人对当前精确树明确回复「测试通过」或「批准发布」之后，才以 merge commit 合入开发线并删除临时列车分支。核对发版回执、已验证目标提交和主人批准的文件树之后，才切 RC tag。CI 全绿或自动化 10/10 不能代替这句回复。
- **独立紧急热修与 L1** 独立紧急热修仍可直接向 `PeerAgent/dev/0.1.0` 提 PR，按单 PR 门禁执行，确认三端全绿后合入。L1 按整个 PR diff 分流文档、Native、JS 和 Desktop 检查。纯文档的内容检查由 `docs-check` 执行，`ci-macos-14` 与 `ci-ubuntu-latest` 仍为必过汇总检查。热修一旦要打附注 tag 正式发布，必须先对将要发布的精确树完成主人实机验收。
- **Nightly** 每日 18:00 UTC（北京时间次日 02:00）对 `PeerAgent/dev/0.1.0` 运行 L2 并严格执行 200-Bot 列表与搜索 p50 预算。GitHub 在调度文件进入默认分支 `main` 后启用定时触发。

## 五道零泄漏发版防线与原生移动交付（2026-12-06）

Item #191（`e2906`）自 `v0.1.0-rc.53` 起为每次 RC 和正式发布增加 [Gate 1–5](playbook/release-process.md#五道零泄漏发版防线)。最终组合候选须通过三端 L2、标准视觉验收和 `pnpm release:precheck:realworld`。真包五门依次为真实打包态与真实 daemon（No-Mock-For-Ship）、Finder 极简 PATH、重度老用户脏数据与 60 秒热空闲、生产 CSS 非空数据双主题及开合态像素验收、10 项黄金路径真包冒烟。任一失败、未执行或证据与候选文件树不符，阻断进入主人实机验收，也阻断合流和推 tag。10/10 只表示可以开始主人实机验收，不授权合并或打 tag。日常子 PR 继续按影响范围执行 L0。

## 本地真包构建与主人实机验收（2026-12-07）

Owner Local Build UAT Gate 排在三端全量 L2 与 [ADR 154](knowledge/decisions/154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md) 五道零泄漏真包门禁 10/10 之后，汇总 PR Merge、删除列车和推送附注 Release Tag 之前。正式版与独立紧急热修打 tag 适用同一闸口。任何 Agent 或发布主理人不得跳过。细则见 [发版流程](playbook/release-process.md#本地真包构建与主人实机验收)。

- **本地构建精确树。** 从将要发布的那次提交的干净检出，在主人的 arm64 Mac 上构建最新真实安装包。`pnpm dist:mac` 必须成功，包括打包运行时校验。交付这次写出的 macOS arm64 Desktop 包 `dist-electron/mac*/Peer Agent.app` 与 `dist-electron/Peer-Agent-<version>-arm64.dmg`，以及同一次构建的原生 CLI：`target/release/peer-native`、`target/release/peer-credential-helper`，和 `node scripts/package-cli-archive.mjs darwin-arm64` 得到的 `cli-dist/peer-darwin-arm64.tar.gz`。核对安装包版本与 `VERSION`、目标 tag 一致。对 `.app` 执行 `codesign --verify --deep --strict` 且必须成功，并记录实际签名身份。本地缺少 Apple 公证凭据时可以跳过公证，交付说明必须写明这一点，且不得把该本地包说成 Developer ID Release 产物。记录 `git rev-parse HEAD` 与 `git rev-parse 'HEAD^{tree}'`。开发服务器、旧包或其他文件树的包无效。
- **交给主人亲自测。** 给出安装包和 CLI 的绝对路径、安装和启动方式，以及本轮核心改动自测清单。由主人实机测试。
- **发现问题就重来。** 主人指出问题后必须修复，并重跑该修复触及的门禁。候选文件树一旦变化，三端全量 L2 与五道真包门禁都要在新树上重跑，再基于新精确树重新构建并交付。禁止复用旧包。
- **只有明确批准才能发布。** 只有主人对这一精确树明确回复「测试通过」或「批准发布」之后，才允许合并汇总 PR、删除临时列车，并推送附注 Release Tag。该 tag 才会触发 `release.yml` 与 `pages.yml`。主理人自己的签收不能代替主人的回复。CI 全绿不能代替。D6 的 10/10 不能代替。合流产生的提交若文件树与主人批准的树不一致，批准作废，必须按新树重新构建并请主人复测后才能打 tag。

移动端采用原生 iOS Swift 6 / SwiftUI 和原生 Android Kotlin 2 / Jetpack Compose，共享零 `unsafe` Rust 客户端内核与 UniFFI，禁止 Mobile PWA 或 WebView 套壳。M4（`rc.56` Beta）起移动分发另过双端真机弱网、加密推送/生物识别审批、远程 Stop 和双主题像素终审门禁。M5（`rc.57+`）带 E2EE 中继、正式加密离线推送及系统深集成上架。见[移动端原生发布门禁](playbook/release-process.md#移动端原生发布门禁)。

## 其他产品与交付入口

当前改造总纲见 `design/product/peer-transformation-charter.md`（任务壳 + 工作台雷达；阶段 A–E 已交付；阶段 F 项目代理壳已落地并进入 0.1.0 RC 收敛，见 ADR 80；记忆体系见 ADR 81；项目目标与定时 / 事件驱动见 ADR 82；模型分工见 ADR 83；机器人列表壳见 ADR 84；宿主、输入与多入口见 ADR 85）。
活的产品路线图（近/中/远景）见 `design/product/peer-product-roadmap.md`。
CLI 无头/脚本缺口见 `design/product/cli-scripting-and-headless-gap.md`。
P0 `peer exec` 契约见 `knowledge/decisions/65-cli-headless-exec.md`。
CLI 基础壳命令见 `knowledge/decisions/108-cli-basic-shell-commands.md`（Accepted，未发布验收）。
当前机器人 TUI 的列表行与输入条呈现见 `knowledge/decisions/122-tui-bot-list-and-composer-chrome.md`（Accepted，未发布验收）。
遗留停止记录的受控核实与跟进退役见 `knowledge/decisions/124-legacy-stop-obligation-controlled-resolution.md`（2026-11-07 20:03 Asia/Shanghai 已接受并授权实施；2026-11-08 修订：退役后的索引只留在内部审计，Desktop / TUI / 工作面板不展示「待核实」。Peer-Agent PR 297 未合并、未发版）。ADR 124 现在只留「不展示待核实」。空未知的已死占用由 ADR 126 的 2026-12-07 宿主自收口处理，不再编成 `user_panel` 审批卡。含未知副作用或无法排除活句柄的占用仍按 ADR 126 / 127 受控闭包。
执行资源 claim 闭包与 unknown 保留见 `knowledge/decisions/126-execution-resource-claim-closure-and-unknown-retention.md`（2026-11-15 Accepted，与 ADR 127 配套生效；实现与发布验收另记，不把未发布候选写成已上线）。2026-12-07 主人裁定：已证明进程死亡、无活句柄且 `unknownCalls` 为空的 legacy / unproven 占用由宿主自收口，不再编成人工 `user_panel` 审批卡。含未知副作用或无法排除活句柄的占用仍走受控闭包，Item #221 只作该兜底入口。`auto` 重放仍禁止。
未知执行结果的对账与策略化收口见 `knowledge/decisions/127-unknown-outcome-reconciliation-and-delegated-resolution.md`（Accepted，仅保留 `ask` / `bot_verified` 两档，部分取代 ADR 116 / 124 相关条款；尚待实现与发布验收）。
受管写任务的默认 Git Worktree 隔离、多仓目标绑定与准备失败回执见 [ADR 144](knowledge/decisions/144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md)（Accepted，尚待分期实现与发布验收）。
主 Bot 全量工具权限、自主分流、直接回合审批与资源 Claim 见 [ADR 145](knowledge/decisions/145-main-bot-full-tool-parity-and-autonomous-delegation.md)（Accepted，Peer-Agent 分三期实施与验收）。
内置全局 Peer Bot、只读跨项目总览与对话内批准代建见 [ADR 146](knowledge/decisions/146-builtin-global-peer-bot-and-cross-project-concierge.md)（Accepted，计划随 v0.1.0-rc.51 分三期实施）。
统一任务手册的默认立单、因果活动、逐条有据关闭和跨端输入见 [ADR 147](knowledge/decisions/147-unified-matter-dossier-default-intake-and-verified-closure.md)（Accepted，计划随 v0.1.0-rc.51 三期交付）。视觉、路由和终端布局见 [Desktop / Native TUI 2.0 设计](design/product/peer-matter-dossier-2-0-design.md)。
持久化 AI 同事工作台、消隐壳、群聊与 Pages / Routines / Vault 见 [ADR 148](knowledge/decisions/148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md)（Accepted，Item #150，rc.51 全功能合批），双端实施标尺见 [Frost v2 Desktop 与 Native TUI 2.0](design/product/peer-persistent-workspace-2-0-design.md)。
Browser Use 2.0 的 Rust CDP、三类目标、四线截图、Vault Origin 与量化验收见 [ADR 149](knowledge/decisions/149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md)（Accepted，Item #154 e2143，Phase 0–3 纳入 rc.51）。
可插拔多 Runtime 与四层统一用量监控见 [ADR 150](knowledge/decisions/150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md)（Accepted，Item #156 / #157）。rc.51 发版后优先在 rc.52 落地 Phase R1。OS 执行沙箱与确定性 Hooks 已另见 ADR 156，Computer Use 混合控制面已另见 ADR 157。二者是已接受的后续决策，不表示对应实现已经发布验收。

跨 Bot 异步邮箱、精准广播和宿主机资源租约见 [ADR 151](knowledge/decisions/151-inter-bot-mail-targeted-broadcast-and-host-resource-lease.md)（Accepted，Item #178 `e2573`）。rc.51 发版后在 rc.52 与 ADR 150 R1 并行启动 B1/B2，B3 待双端 1:1 设计审验。

运行时退役全局 Evidence 账本、按进展持续执行、Bot 原生定时和总管 Peer 连续性见 [ADR 152](knowledge/decisions/152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md)（Accepted，Item #181（`e2738`，方案 B）与 Item #182（`e2745`），纳入 rc.52）。

平权 Runtime Manifest、多实例、统一管理、异构 Worker 与五道发版防线见 [ADR 154](knowledge/decisions/154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md)（Accepted，Item #191 `e2906`，M1–M3）。2026-12-07 Item #218（`e3269`）方案 B 曾引入对话级引擎锁定与手动显式交接；2026-12-08 ADR 159 将 Matter `ContextHandoffPack` 收成不超过 8192 字节 UTF-8 的文件指针与 SHA-256。**2026-12-10 Item #327 推翻对话级引擎强锁定与手动「交接上下文」拆分只读新线程模型**，修订 ADR 150 / 154 / 155 / 158 / 159：设置中心与 Bot 抽屉仍配置「新对话默认引擎」；单条对话线程不再锁死引擎，用户在底栏点选任意就绪引擎当场原地生效，彻底废除锁标（`本对话已绑定`）、交接弹窗与拆分只读新线程，Bot 头像右上角品牌角标跟随活跃引擎动态刷新（`Peer Core` 保持纯净原版猫）；后端对同引擎同实例指纹继续原生 `resume`，对跨引擎切换或实例指纹变更（含 `A → B → A` 切回）严禁复用旧原生 `sessionId`/`threadId`，自动开启干净新原生会话并在对话已有历史且目标为外部引擎时于切换首轮静默拼入 `≤ 8 KB` 脱敏可读摘要（绝不透传密钥、API Key、隐藏推理链、旧 Grant 或大体积原始工具日志；`Peer Core` 原生直读无需注入）；历史 `handed_off` / `legacy_mixed_readonly` / `lockedRuntime` 对话平滑解封；单次后台子 Worker Run/Attempt 仍冻结引擎，Matter 跨引擎接棒继续走 ADR 159 `matter_handoff_run` 与文件指针包。这是已接受的契约修订，不表示对应代码已经发布验收。

原生双端 App、共享 Rust 客户端内核与零信任多宿主机远程连接见 [ADR 155](knowledge/decisions/155-native-mobile-apps-shared-rust-client-core-and-zero-trust-multi-host-remote.md)（Accepted，Item #191 `e2906`，M4–M5）。

OS 级执行沙箱与确定性 Hooks 见 [ADR 156](knowledge/decisions/156-os-level-execution-sandbox-and-deterministic-hooks.md)（Accepted）。Hook 审计写入所属会话或 Plan/Matter 的短诊断收据，不恢复全局 Evidence 账本。

Computer Use 混合控制面见 [ADR 157](knowledge/decisions/157-computer-use-hybrid-cua-driver-and-peer-control-plane.md)（Accepted）。它只增加 OS 像素路径，网页执行仍回 ADR 149。

会话区渲染 2.0 见 [ADR 158](knowledge/decisions/158-conversation-rendering-2-0-inline-sandbox-html-and-100x-streaming.md)（Accepted，Item #236）。它是会话区四层渲染、内联沙箱 HTML/SVG、Mermaid/KaTeX 与流式性能的唯一权威，并扩展 ADR 134 / 135 / 147 / 148 的桌面呈现与右侧画布。架构已定案，Phase 1/2/3 的代码实现与发版验收未完成。内联 HTML 沙箱只允许 `sandbox="allow-scripts"`，不得放开 `allow-same-origin`，不得访问网络、宿主 IPC 或 `file://`。审批、提问、停止和其它权限决策卡由 Desktop / iOS / Android 原生绘制，不得塞进 HTML 沙箱。

Matter-First 协作总线见 [ADR 159](knowledge/decisions/159-matter-first-collaboration-bus-and-file-backed-handoff.md)（Accepted，Item #249）。设备级 `matters.sqlite` 继续持有身份、状态与事件序。`spec.md`、`report.md`、`diff.json` 与 `run-brief.md` 由宿主发布在数据根，不写入用户 Git 仓库。五个协作原语是 `matter_dispatch`、`matter_read`、`matter_post`、`matter_submit`、`matter_resolve`，另有显式换引擎动作 `matter_handoff_run`。它们不是 ADR 148 的五个产品原语。60 秒 Run 心跳只回收活跃运行态租约和第 1 类死占用，不释放第 2 类执行 Claim。架构已定案，Phase 1–3 的代码实现与发版验收未完成。

长程编排见 [ADR 160](knowledge/decisions/160-autonomous-orchestration-waits-cli-worktree-workbench-and-decision-gates.md)（Accepted，Item #402）。rc.55 的事件等待、CLI、工作树围栏和通用拍板按该篇冻结接口。

十年双层存储、Fail-Open 记账、分层核验与不可变执行契约见 [ADR 161](knowledge/decisions/161-ten-year-storage-fail-open-accounting-layered-verification-and-immutable-contracts.md)（Accepted，Item #476）。D1–D7 已冻结，实现与发布验收另记。

主会话静默编排时间轨、NO_REPLY 静默轮、活体守望行与内联实体深链见 [ADR 162](knowledge/decisions/162-quiet-orchestration-rail-silent-turns-and-inline-entity-links.md)（Accepted，Item #504）。纳入 v0.1.0-rc.55 实施，发布验收另记。

方案 B 见 [ADR 163](knowledge/decisions/163-single-logical-conversation-unified-sqlite-kernel-and-worker-mailbox.md)（Accepted，Item #530），部分替代 ADR 159–162 对应旧条款，代码实施与发布验收另记。下一可用 ADR 编号见图谱，当前从 164+ 顺延。

ADR 目录见 [决策入口](knowledge/decisions/README.md)与 [ADR 文档图谱](knowledge/decisions/00-adr-map.md)。

## 目录结构

```
peer-knowledge/
├── knowledge/
│   ├── architecture/     # 架构设计文档（从 peer_agent/docs/architecture/ 迁移）
│   ├── specifications/   # 编码规范、Prompt 规范、设计语言规范
│   ├── experience/       # 踩坑记录、调试经验、性能优化心得
│   └── decisions/        # ADR（架构决策记录）
├── design/
│   ├── product/          # 产品设计、交互设计、功能规划
│   └── visual/           # Peer Frost 设计语言、Token 文档、视觉资产
├── playbook/             # 发版流程、运维 SOP、应急预案
└── AGENTS.md             # 本文件
```

## 使用原则

- 本仓库只存放**知识**，不存放可执行代码
- 代码仓的 `AGENTS.md` 关注工程治理（怎么写代码）；本仓库关注认知治理（为什么这么设计）
- 文档命名使用 kebab-case，按主题而非时间组织
- 每篇文档开头标注 `创建时间` 和 `最后更新`，便于判断时效性
