# ADR 文档图谱

创建时间：2026-11-06
最后更新：2026-12-08（登记 ADR 159：决策文件 147、独立编号 142，页头分桶 Accepted 116、部分取代 15，合计 147，下一可用编号 160+。Matter-First 协作总线、宿主文件化交接与五个协作原语已定案，Phase 1–3 实现与发版验收未完成。同日修订 ADR 138、141、143、144、145、147、148、150、151、152、154、155、158。）前次 2026-12-07（登记 ADR 158：决策文件 146、独立编号 141，页头分桶 Accepted 115、部分取代 15，合计 146，下一可用编号 159+。现行入口表增加「会话区渲染、内联沙箱与流式性能」，以 ADR 158 为唯一权威。架构已定案，Phase 1/2/3 实现与发版验收未完成。同日较早记录：第 3 批增加八域现行单一入口时页头分桶为 Accepted 114、部分取代 15，合计 145。第 2 批：ADR 46 与 59-browser 转入部分取代。第 1 批记录仍有效。同日既有记录：Item #194 Wave B2.5 细化 ADR 155 D3；Item #218 `e3269` 修订 ADR 150 D3、154 D1/D3/D4、155 D4。Item #228 方案 B 修订 ADR 87、134、135、147、148 的工作现场总账与连续回复时间轴，不新增决策文件，分桶不变。Item #229 `e3513` 修订 ADR 106 与 ADR 144 的聊天输入框「工作树与基线」入口，设计已批准并启动施工，代码与发布验收另记。Item #230 `e3528` 修订 ADR 141、147、148：列表与详情同源的 `MatterDisplayState`、`create_matter` 同目标去重、主 Bot 有界取消未启动零 Run 空重复草稿，以及右侧总览与详情共享浮卡和宽度/层级动效。不新增决策文件，分桶不变。设计已批准并启动施工，代码与发布验收另记）

> 这是 `knowledge/decisions/` 的索引，不是一条新的架构决定。
> 2026-11-15 全量跨 ADR 对齐以 `7600b00` / `923fb71` 为历史基线；原生 CLI 与现行双宿主决策已纳入下列目录。
> 编号 `48`、`59`、`104`、`108`、`133` 各有两篇（见下文重号表）；正文与交叉引用必须带文件名或约定简名，禁止裸写号数。

本页只记录文件里写明的状态、日期和替代关系。页头写了接受，只说明这篇决定曾被接受，不说明对应实现已经发布验收。

2026-12-04：[ADR 148](148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md#2026-12-04--rc51-desktop-导航收敛) 局部替代 D1 与 D8 Phase 2 的桌面入口。工作与设置分别承接 Pages/Routines 和 Vault 的原有功能。

2026-12-06：[ADR 148 Item #212](148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md#2026-12-06--rc54-desktop-设置中心重组) 替代 rc.51 的全局 Vault 入口归属。授权账本转入「授权与权限」，全局规则和用户记忆转入「个性化」，共享模板退出桌面设置。

2026-12-07：[Item #228 方案 B](148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md#item-228-plan-b-2026-12-07) 修订 [ADR 134](134-sidebar-tasks-fullwidth-workspace-and-composer-touchbar.md#item-228-plan-b-2026-12-07) / [135](135-editorial-cat-avatars-inline-worker-stream-and-pluggable-cli-executors.md#item-228-plan-b-2026-12-07) / [147](147-unified-matter-dossier-default-intake-and-verified-closure.md#item-228-plan-b-2026-12-07) / [148](148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md#item-228-plan-b-2026-12-07)。主对话顶栏横向任务书条与输入框上方 `1 个任务 / 历史任务 N` 汇总条退役。任务书、产出、自动化与统一历史只归右侧工作现场；收起态仅在顶栏工作现场图标上使用极简中性数字徽标。 [ADR 87](87-user-turn-live-process-presentation.md#item-228-continuous-trace-2026-12-07) 将同一可见回复的多段执行并成一条连续时间轴，全量开关改为「全部事件」/「All events」。项目主人已批准设计稿并启动施工，代码与发布验收另记。

2026-12-07：[Item #230](141-bot-matter-brief-work-panel-and-thread-architecture.md#item-230-honest-states-2026-12-07)（`e3528`）修订 [ADR 141](141-bot-matter-brief-work-panel-and-thread-architecture.md#item-230-honest-states-2026-12-07) / [ADR 147](147-unified-matter-dossier-default-intake-and-verified-closure.md#item-230-honest-states-2026-12-07)。右侧任务书列表与详情共用 `MatterDisplayState`：未决决定或审批为「待你拍板」，运行中 Run 为「推进中」，`result_ready` 待签收为「待验收」，最新 Run 失败或受阻为「执行受阻」，仅真实外部阻塞的 `waiting` 为「等待中」，`pending` 且零 Run 为「未启动」。`create_matter` 对同项目同目标的未关闭任务书去重。主 Bot 只在 `status == Pending`、`runs.is_empty()`、无未决用户决定、无外部副作用或资源 Claim 这四项同时成立时，附 `reason` 取消自己误建的空重复草稿。已启动 Run 或含外部状态的任务书仍维持用户取消边界。[ADR 148](148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md#item-230-unified-panel-2026-12-07) 让工作现场总览与任务书详情共享同一纯白/黑曜石浮卡；宽度过渡 240ms，层级 slide + fade 220ms，曲线 `cubic-bezier(0.2, 0.8, 0.2, 1)`，并尊重 `prefers-reduced-motion`。设计已批准并启动施工，代码与发布验收另记。

## 知识库分层

ADR 是知识库五层中的决策层。产品方向和架构治理各自保留权威；2026-10-23 起，体验冲突以规范层为准。同一篇 ADR 里，后写的「后续」只改它点名的条款。

| 层 | 位置 | 回答的问题 |
|---|---|---|
| 架构 | `knowledge/architecture/` | 系统怎么分，哪条链不能旁路。治理基线是 [20-architecture-governance.md](../architecture/20-architecture-governance.md) |
| 决策 | `knowledge/decisions/` | 某一次边界怎么定。A 级改动先改这里，再改代码 |
| 规范 | `knowledge/specifications/` | 体验、动效和交互怎么做 |
| 产品 | `design/product/`、`design/visual/` | 路线和版本计划。方向以 [peer-product-alignment.md](../../design/product/peer-product-alignment.md) 为准 |
| 执行与现场 | `playbook/`、`knowledge/experience/` | 怎么落地、怎么回归、出过什么问题 |

决策目录内部不再按主题分文件夹。编号大致按写入时间排列。读某一条时，先看文件名，再看页头状态，再看文末「后续」。同一主题先读下表的现行入口，再读旧篇里被点名保留的条款。

## 现行单一权威入口（按主题域）

这张表只标现行先读哪一篇。它不新开决策，也不把未发布的实现写成已上线。旧篇链接仍在下面的目录里。

| 主题域 | 现行单一入口 | 旧篇怎么读 |
|---|---|---|
| Claim、停止义务与遗留恢复 | 先读 [ADR 126](126-execution-resource-claim-closure-and-unknown-retention.md) 与 [ADR 127](127-unknown-outcome-reconciliation-and-delegated-resolution.md)。2026-12-07：已死、无活句柄且 `unknownCalls` 为空的 legacy / unproven 占用由宿主自收口。含未知副作用或无法排除活句柄的占用走受控闭包，Item #221 只作该兜底入口。 | [ADR 124](124-legacy-stop-obligation-controlled-resolution.md) 只留「不展示待核实」。[ADR 116](116-session-control-and-resource-settlement.md) 只留停稳回执。[ADR 119](119-user-stop-cognition-admission-and-settlement.md) 仍是 Proposed，不是现行契约。 |
| 浏览器与桌面操控 | 网页执行面以 [ADR 149](149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md) 的 Rust 受限 CDP 为准。OS 像素操控只见 [ADR 157](157-computer-use-hybrid-cua-driver-and-peer-control-plane.md)，网页仍回 ADR 149。 | [ADR 40](40-embedded-browser-and-agent-control.md)、[46](46-conversation-bound-browser-tabs.md)、[59-browser](59-browser-panel-reveal-capability.md)、[66](66-browser-headless-fallback-execution.md)、[70](70-l1-browser-action-surface.md)、[71](71-l2-playwright-external-browser.md)、[72](72-l1-default-web-entry.md) 只作历史。 |
| 记忆体系 | [ADR 140](140-bot-layered-readable-memory-and-long-term-governance.md) v3：可读 Markdown 真源，达阈值后须用户确认。来源隔离见 [ADR 151](151-inter-bot-mail-targeted-broadcast-and-host-resource-lease.md)。 | [ADR 81](81-project-agent-memory-system.md) 只作历史。[ADR 123](123-main-bot-unnoticed-memory.md) 仍是 Proposed。 |
| 多 Runtime、引擎生命周期与双宿主 | 引擎锁定、显式交接、设置分设和异构 Worker 以 [ADR 154](154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md) 为准。Harness 准入与用量以 [ADR 150](150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md) 和 [ADR 153](153-unified-model-pricing-catalog-and-ledger.md) 为准。Rust Core 双宿主终局以 [终局 ADR 133](133-unified-rust-core-and-dual-host-architecture.md) 为准。 | [ADR 135](135-editorial-cat-avatars-inline-worker-stream-and-pluggable-cli-executors.md) 不再单独发明执行引擎切换规则。 |
| 桌面端 IA、Classic Shell 与 Matter 薄账本 | 壳层与设置中心以 [ADR 148](148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md) 和 ADR 154 D3 为准。桌面 Classic Shell 退役以 [ADR 85](85-project-agent-hosts-inputs-and-surfaces.md) Item #187 为准。Matter 薄账本以 [ADR 147](147-unified-matter-dossier-default-intake-and-verified-closure.md) 和 [ADR 141](141-bot-matter-brief-work-panel-and-thread-architecture.md) Item #215 为准。协作总线、宿主文件交接与五个协作原语以 [ADR 159](159-matter-first-collaboration-bus-and-file-backed-handoff.md) 为准，Phase 1–3 未完成。2026-12-07 Item #228 方案 B：主对话顶栏任务书条与输入框上方汇总条退役，任务书、产出、自动化与统一历史只归右侧工作现场；收起态仅用顶栏图标上的中性数字徽标。2026-12-07 Item #230（`e3528`）：任务书列表与详情共用 `MatterDisplayState`，`create_matter` 对同目标活跃任务书去重，主 Bot 仅可有界取消未启动零 Run 空重复草稿；右侧总览与详情共享纯白/黑曜石浮卡，宽度 240ms、层级 slide + fade 220ms。设计已批准并启动施工，代码与发布验收另记。 | [ADR 67](67-task-shell-workbench-radar.md) 只留经典壳对照。 |
| 执行事实与产物归属 | [ADR 152 D1](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md#d1--退役全局-evidence-账本)：事实下沉到会话 `conversations/<id>.jsonl` 与 Plan/Matter 宿主结算。Hook 短收据见 [ADR 156](156-os-level-execution-sandbox-and-deterministic-hooks.md)。 | 不得恢复全局 `evidence-index.jsonl`。[ADR 63](63-user-artifact-evidence-boundary.md) 只留「用户产物不由模型自述产生」。 |
| 定时调度与守望 | 用户与 Bot 定时日程的唯一写者是 [ADR 148 D7](148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md) 与 [ADR 152 D3](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md#d3--bot-原生定时任务) 的 Rust Daemon Routine。 | [ADR 82](82-project-objectives-and-watches.md) 的 Watch 只观察和唤醒，不另立执行链。[ADR 62](62-automation-runtime-boundary.md) 只作历史。 |
| 远程访问与原生移动端 | [ADR 155](155-native-mobile-apps-shared-rust-client-core-and-zero-trust-multi-host-remote.md)：原生 iOS / Android、共享 Rust 客户端内核、零信任多宿主机。已配对原生端可以远程查看、派发、审批和停止，最终 CAS 在宿主机 Daemon。Mobile PWA 与 WebView 套壳已否决。 | [ADR 74](74-deployment-surfaces-and-local-storage.md) 只管本机数据根，以及 Gateway 不是执行真源。未配对旧远程网页仍不能批准。 |
| 会话区渲染、内联沙箱与流式性能 | 会话区四层渲染、`::peer-canvas`、内联沙箱 HTML/SVG、Mermaid/KaTeX 与流式性能以 [ADR 158](158-conversation-rendering-2-0-inline-sandbox-html-and-100x-streaming.md) 为唯一权威。审批、提问和权限卡由宿主原生绘制。内联沙箱不得带 `allow-same-origin`，也不得访问网络。Phase 1/2/3 的代码与发版验收未完成。 | [ADR 118](118-openui-interactive-results-and-runtime-boundaries.md) 仍是 `interactive-result://` 的结构化交互结果契约。[ADR 87](87-user-turn-live-process-presentation.md) 仍是过程时间轴。右侧全宽画布仍归 [ADR 148](148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md)。 |

## 编号

- 2026-11-07 按 `origin/main` `3402e83` 重数：本图谱之外有 **110** 个决策文件、**105** 个编号。缺号为 `2`–`14`、`19`、`20`、`23`、`107`（`0001` 不占 `1`）。
- 2026-11-09 按 `origin/main` 重数：图谱之外为 **114** 个决策文件、**110** 个编号（含 `48` / `59` / `104` / `108` 四组同号双篇），已计入 ADR 126 / 127。
- 2026-11-15 基于 `923fb71`（同步 `origin/main` `7600b00`）复核：本图谱之外仍为 **114** 个决策文件、**110** 个独立编号（`0001` + `15`–`127`；缺失 `2`–`14`、`19`、`20`、`23`、`107` 严禁回填或复用，历史悬空 `ADR 23` 引用已清理）。
- 2026-11-16 新增 [ADR 133](./133-unified-rust-core-and-dual-host-architecture.md) 后（当时计入新增文件，未计尚在评审的 `128–132`）：本图谱之外为 **115** 个决策文件、**111** 个独立编号（`0001` + `15`–`127` + `133`；在途 `PR #132` 占 `128`，在途 `PR #133` 占 `129`–`132`）。
- 2026-11-30 按实际文件重数：图谱之外有 **131 个决策文件、126 个独立编号**，目录覆盖 **131/131**。按目录「读取」栏的状态首项计，**Accepted 111 篇、Proposed 6 篇、其他状态 14 篇**（含早期草案、分阶段及保留有效条款的部分替代）。`0001` 单独计入，历史缺号 `2`–`14`、`19`、`20`、`23`、`107` 保留空缺。五组重号见下表。
- 2026-12-01 复核退役修订：目录覆盖仍为 **131/131**（126 个独立编号）。按目录「读取」栏首项计，**Accepted 110 篇、Proposed 6 篇、其他状态 15 篇**。ADR 60 转为 Superseded，ADR 85 维持 Accepted。
- 2026-12-02 登记 ADR 144：图谱之外有 **132 个决策文件、127 个独立编号**，目录覆盖 **132/132**。按目录「读取」栏首项计，**Accepted 111 篇、Proposed 6 篇、其他状态 15 篇**。
- 2026-12-02 登记 ADR 145：图谱之外有 **133 个决策文件、128 个独立编号**，目录覆盖 **133/133**。按目录「读取」栏首项计，**Accepted 112 篇、Proposed 6 篇、其他状态 15 篇**。
- 2026-12-03 登记 ADR 146：图谱之外有 **134 个决策文件、129 个独立编号**，目录覆盖 **134/134**。按目录「读取」栏首项计，**Accepted 113 篇、Proposed 6 篇、其他状态 15 篇**。
- 2026-12-03 登记 ADR 147：图谱之外有 **135 个决策文件、130 个独立编号**，目录覆盖 **135/135**。按目录「读取」栏首项计，**Accepted 114 篇、Proposed 6 篇、其他状态 15 篇**。
- 2026-12-03 登记 ADR 148：图谱之外有 **136 个决策文件、131 个独立编号**，目录覆盖 **136/136**。按目录「读取」栏首项计，**Accepted 115 篇、Proposed 6 篇、其他状态 15 篇**。
- 2026-12-03 登记 ADR 149：图谱之外有 **137 个决策文件、132 个独立编号**，目录覆盖 **137/137**。按目录「读取」栏首项计，**Accepted 116 篇、Proposed 6 篇、其他状态 15 篇**。
- 2026-12-03 登记 ADR 150：图谱之外有 **138 个决策文件、133 个独立编号**，目录覆盖 **138/138**。按目录「读取」栏首项计，**Accepted 117 篇、Proposed 6 篇、其他状态 15 篇**。
- 2026-12-04 登记 ADR 151：图谱之外有 **139 个决策文件、134 个独立编号**，目录覆盖 **139/139**。按目录「读取」栏首项计，**Accepted 118 篇、Proposed 6 篇、其他状态 15 篇**。五组既有同号双篇照旧。
- 2026-12-05 登记 ADR 152：图谱之外有 **140 个决策文件、135 个独立编号**，目录覆盖 **140/140**。按目录「读取」栏首项计，**Accepted 119 篇、Proposed 6 篇、其他状态 15 篇**。
- 2026-12-06 登记 ADR 154 / 155（含已在目录的 ADR 153）：图谱之外有 **143 个决策文件、138 个独立编号**，目录覆盖 **143/143**。按目录「读取」栏首项计，**Accepted 121 篇、Proposed 6 篇、其他状态 16 篇**。
- 2026-12-06 登记 ADR 157：图谱之外有 **144 个决策文件、139 个独立编号**，目录覆盖 **144/144**。按目录「读取」栏首项计，**Accepted 122 篇、Proposed 6 篇、其他状态 16 篇**。
- 2026-12-06 登记 ADR 156：图谱之外有 **145 个决策文件、140 个独立编号**，目录覆盖 **145/145**。按目录「读取」栏首项计，**Accepted 123 篇、Proposed 6 篇、其他状态 16 篇**。该句停在登记当时，不是下面的页头口径。
- 2026-12-07 按页头状态句重数：图谱之外仍为 **145 个决策文件、140 个独立编号**，目录覆盖 **145/145**。缺号 `2`–`14`、`19`、`20`、`23`、`107` 不回填。分桶取每篇页头第一条状态句（`状态：` / `Status:`，含块引用；或 `## 状态` / `## Status` 下的状态正文），去掉强调符号后按开头分类词互斥归桶，合计 145：
  - **Accepted 114**。状态句以 `Accepted`、`已采纳` 或 `已定案` 开头；ADR 91 写明第 1–14 节为 Accepted；ADR 75 页头为「已实现，本文按代码补记」。句中后部再出现 Partially Superseded 或「局部修订范围」的仍算本桶（ADR 80、85、88、135、145）。
  - **Proposed 6**：77、104-visibility、113、119、123、128。
  - **部分取代 15**：状态句以 `Partially Superseded`、`Superseded in part`、`Superseded in default` 或「部分修订（Superseded in part）」开头。第 1 批改页头的是 35、40、62、63、66、70、71、72、81、124；第 2 批补入 46、59-browser；原有 41、52、67。
  - **整篇 Superseded 3**：42、60、133-desktop-bridge。
  - **设计草案 3**：15、17、18。
  - **分阶段 1**：38，Phase 1 Accepted，Phase 2 Proposed。
  - **本机已实现 2**：44、53。页头不以 Accepted 开头。
  - **部分作废 1**：16。页头不以 Accepted 开头。
  - 114+6+15+3+3+1+2+1=145。这套数字按页头，不按目录「读取」栏首项。下方「部分作废或部分被取代」名单是阅读范围，篇数另计，不与这 15 篇混成同一口径。
- 2026-12-07 Item #228 方案 B 只修订既有 ADR 87、134、135、147、148，不新增决策文件。图谱之外仍为 **145 个决策文件、140 个独立编号**，目录覆盖 **145/145**。页头分桶仍为 Accepted 114、部分取代 15，合计 145。
- 2026-12-07 Item #230 `e3528` 只修订既有 ADR 141、147、148，不新增决策文件。图谱之外仍为 **145 个决策文件、140 个独立编号**，目录覆盖 **145/145**。页头分桶仍为 Accepted 114、部分取代 15，合计 145。设计已批准并启动施工，代码与发布验收另记。
- 2026-12-07 登记 ADR 158：图谱之外有 **146 个决策文件、141 个独立编号**，目录覆盖 **146/146**。缺号 `2`–`14`、`19`、`20`、`23`、`107` 不回填。页头分桶在 2026-12-07 重数的 Accepted 114 上增加本篇，为 **Accepted 115**、Proposed 6、部分取代 15、整篇 Superseded 3、设计草案 3、分阶段 1、本机已实现 2、部分作废 1。115+6+15+3+3+1+2+1=146。当时下一可用编号 **159+**。架构已定案，Phase 1/2/3 代码实现与发版验收未完成。
- 2026-12-08 登记 ADR 159：图谱之外有 **147 个决策文件、142 个独立编号**，目录覆盖 **147/147**。缺号不回填。页头分桶在 Accepted 115 上增加本篇，为 **Accepted 116**、Proposed 6、部分取代 15、整篇 Superseded 3、设计草案 3、分阶段 1、本机已实现 2、部分作废 1。116+6+15+3+3+1+2+1=147。下一可用编号 **160+**。架构已定案，Phase 1–3 代码实现、三端真包门禁与发布验收未完成。

同一个编号有两篇时，引用必须带文件名或如下约定简名：

| 编号 | 约定简名 / 文件 | 当前状态 |
|---|---|---|
| 48 | `ADR 48-cli` / [48-cli-first-class-release.md](./48-cli-first-class-release.md) | Accepted（保留 npm 独立安装与同版本，原生构建见 ADR 129 / 133，显式更新见 ADR 108-cli） |
| 48 | `ADR 48-provider` / [48-provider-model-options.md](./48-provider-model-options.md) | Accepted（渠道模型选项与裁剪基线，已退役渠道以 ADR 136 为准） |
| 59 | `ADR 59-appshots` / [59-appshots-capability-boundary.md](./59-appshots-capability-boundary.md) | Accepted（P0a Appshots 能力边界） |
| 59 | `ADR 59-browser` / [59-browser-panel-reveal-capability.md](./59-browser-panel-reveal-capability.md) | Partially Superseded by ADR 149（旧 webview reveal 只保留历史；显式查看和可见回执以 ADR 149 为准） |
| 104 | `ADR 104-visibility` / [104-bot-capability-visibility.md](./104-bot-capability-visibility.md) | **Proposed（未接受）**；已清理外部未合入 `ADR 107` 引用 |
| 104 | `ADR 104-progressive` / [104-progressive-interaction-and-coordination-storage.md](./104-progressive-interaction-and-coordination-storage.md) | Accepted（交互优先读模型与协调日志增量存储；统一 §9 路径口径） |
| 108 | `ADR 108-bot` / [108-bot-reply-document-preview.md](./108-bot-reply-document-preview.md) | Accepted（展示容器部分已由 ADR 109 / ADR 114 取代） |
| 108 | `ADR 108-cli` / [108-cli-basic-shell-commands.md](./108-cli-basic-shell-commands.md) | Accepted（实现未发布验收；收窄 ADR 48-cli 与 ADR 61） |
| 133 | [133-unified-rust-core-and-dual-host-architecture.md](./133-unified-rust-core-and-dual-host-architecture.md) | Accepted，现行唯一权威 |
| 133 | [133-unified-rust-core-and-desktop-bridge.md](./133-unified-rust-core-and-desktop-bridge.md) | Superseded，Classic 先行 C0–C4d 历史 |

### 在途远端分支占号与重编规则（2026-12-06 复核）

- ADR 128–136、138、139 已合入 `main`。本次将 [ADR 137](./137-web-research-verifier-floor-and-preparation-recovery.md) 合入后，ADR 128–139 全部在 `main` 落盘。ADR 128 仍为 Proposed，范围限于 Desktop Shell ↔ Rust Core 进程边界及有界查询契约。
- `137` 正式归属联网只读任务独立核验下限与核验准备失败回执。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 占用 `140`，Memory 2.0 v3 已接受，保留 Markdown-First v2 历史。实现由后续候选验收。[ADR 141](./141-bot-matter-brief-work-panel-and-thread-architecture.md) 占用 `141`，任务书、工作现场与逻辑线程为 Accepted。[ADR 142](./142-channel-local-monthly-spend-budget-and-isolated-sync.md) 占用 `142`，渠道本地月度支出预算、生产计费与隔离校准为 Accepted。[ADR 143](./143-worker-parent-autonomous-escalation-and-coordination.md) 占用 `143`，子 Agent 主动汇报、结构化问询与主 Bot 自主升级为 Accepted。[ADR 144](./144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md) 占用 `144`，平台托管 Git worktree 隔离与多仓绑定为 Accepted。[ADR 145](./145-main-bot-full-tool-parity-and-autonomous-delegation.md) 占用 `145`，主 Bot 全量工具权限与自主分流为 Accepted。[ADR 146](./146-builtin-global-peer-bot-and-cross-project-concierge.md) 占用 `146`，内置全局 Peer Bot 与跨项目总控为 Accepted。[ADR 147](./147-unified-matter-dossier-default-intake-and-verified-closure.md) 占用 `147`，统一任务手册为 Accepted。[ADR 148](./148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md) 占用 `148`，持久化 AI 同事工作台为 Accepted。[ADR 149](149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md) 占用 `149`，Browser Use 2.0 为 Accepted。[ADR 150](150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md) 占用 `150`，可插拔多 Runtime 与统一用量监控为 Accepted。[ADR 151](151-inter-bot-mail-targeted-broadcast-and-host-resource-lease.md) 占用 `151`，跨 Bot 邮箱、精准广播和宿主机资源租约为 Accepted。[ADR 152](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md) 占用 `152`，运行时瘦身与 Bot 自治为 Accepted。[ADR 153](153-unified-model-pricing-catalog-and-ledger.md) 占用 `153`，[ADR 154](154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md) 占用 `154`，[ADR 155](155-native-mobile-apps-shared-rust-client-core-and-zero-trust-multi-host-remote.md) 占用 `155`，均为 Accepted。[ADR 157](157-computer-use-hybrid-cua-driver-and-peer-control-plane.md) 按 Item #155 指定占用 `157`，Computer Use 混合架构纳入 rc.54。[ADR 156](./156-os-level-execution-sandbox-and-deterministic-hooks.md) 占用 `156`，Item #158 `e3247` 接受 OS 级执行沙箱、域名出口和五阶段 Hooks。[ADR 158](./158-conversation-rendering-2-0-inline-sandbox-html-and-100x-streaming.md) 占用 `158`，会话区四层渲染、内联沙箱 HTML 与流式提速为 Accepted，Phase 1/2/3 实现与发版验收未完成。[ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 占用 `159`，Matter-First 协作总线与文件化交接为 Accepted，Phase 1–3 实现与发版验收未完成。此后新立 ADR 从 **`160+`** 的下一未占用编号顺延。原拟议「Peer ACP 社区标准对齐与会话级 MCP / Skill 扩展契约」仍待起草，若后续定案也使用 `160+`，[ADR 76](./76-peer-acp-agent.md) 继续提供现行 ACP 基线。[ADR 104-visibility](./104-bot-capability-visibility.md) 提及的 Bot 专属自定义指令若单独定案，沿用同一编号规则。
- `origin/docs/persistent-shell-session` 的 `66-persistent-shell-session.md`、`67-read-file-line-range.md`，以及 `origin/docs/adr-123-tool-result-spill` 的 `123-oversized-tool-result-local-spill.md` 均与现行 ADR 重号，合入前须用下一未占用编号重编。
- 持久化 / 格式兼容门槛代次 `6`–`11` 已被主线历史与 ADR 124 占用（未接受的 ADR 119 拟占 `10` 已作废且不得复用）；包括 [ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 的迁移及 [ADR 113](./113-checkpoint-content-addressed-storage-and-retention.md)、[ADR 123](./123-main-bot-unnoticed-memory.md)、[ADR 126](./126-execution-resource-claim-closure-and-unknown-retention.md) 在内的后续特性门槛统一使用 `> 11`（即 `12+`）的下一个未占用整数。

## 已写明的替代和作废

下表登记正文明确写出的局部替代、收窄、承接与范围澄清。日期对应变更或登记时间，篇目自己的最后更新见目录。

| 文件 | 变更日期 | 写明的变化与替代关系 |
| --- | --- | --- |
| [`15-plugin-skill-mcp-system.md`](./15-plugin-skill-mcp-system.md) | 2026-11-15 | 草案保留主链；云端 `SkillDefinition` 已被 [ADR 58](./58-local-skill-scope-and-workspace-mounting.md)/[ADR 16](./16-skill-call-lifecycle.md) 取代，Shell `allow` `wildcard` 已被 [ADR 49](./49-cancel-path-hard-sandbox.md)/[92](./92-scoped-permission-inheritance.md)/[101](./101-bot-owned-access-policy.md) 废止，Desktop 单一 `<userData>` 存储路径已被 [ADR 74](./74-deployment-surfaces-and-local-storage.md)/[85](./85-project-agent-hosts-inputs-and-surfaces.md) 取代 |
| [`16-skill-call-lifecycle.md`](./16-skill-call-lifecycle.md) | 2026-11-15 | 本地能力链与 `scope.cwd` 规则有效；「宙斯客户端 / Cloud CEO Gateway」主语已作废 |
| [`17-local-context-compaction.md`](./17-local-context-compaction.md) | 2026-11-15 | 草案的 `0.75/0.95` 阈值与 `user` 消息交接块已被 [Architecture 19](../architecture/19-system-prompt-context-architecture.md) 与 [ADR 55](./55-shared-system-context-assembler.md)/[56](./56-provider-observed-context-accounting.md)/[57](./57-canonical-conversation-history-projector.md) 取代 |
| [`18-claude-code-style-file-edit-plan.md`](./18-claude-code-style-file-edit-plan.md) | 2026-11-15 | 历史计划草案：§1–§12 统一文件工具已被 [ADR 51](./51-unified-desktop-cli-file-tools.md) 吸收，§13 工具参数流式进度已被 [ADR 29](./29-tool-arg-progress-streaming.md) 独立定案 |
| [`21-pending-task-resume.md`](./21-pending-task-resume.md) | 2026-11-15 | 收窄适用至经典单会话 `/restart`；Project Agent 多工作持久化恢复与双工监督已由 [ADR 88](./88-project-agent-execution-continuity.md)/[104-progressive](./104-progressive-interaction-and-coordination-storage.md)/[111](./111-project-agent-duplex-supervision-and-continuity.md) 承接 |
| [`22-stream-reattach-on-reload.md`](./22-stream-reattach-on-reload.md) | 2026-11-15 | 隐藏思考回传渲染层与单活跃流假设已被 [ADR 85](./85-project-agent-hosts-inputs-and-surfaces.md)/[87](./87-user-turn-live-process-presentation.md)/[121](./121-desktop-session-windowing-contract.md) 部分取代 |
| [`27-workspace-switch-and-cross-workspace-running.md`](./27-workspace-switch-and-cross-workspace-running.md) | 2026-11-15 | 跨项目并发投影与侧栏可见性已由 [ADR 80](./80-project-agent-delegation-model.md)/[84](./84-bot-list-shell.md)/[85](./85-project-agent-hosts-inputs-and-surfaces.md) 扩展承接 |
| [`28-openai-subscription-oauth.md`](./28-openai-subscription-oauth.md) | 2026-11-16、2026-11-25 | §6 旧 GPT 前缀白名单与 §8 远程目录兜底由 2026-11-16 同篇原生移植修订改为内置权威订阅目录。[ADR 136](./136-retire-qoder-cli-provider-and-gemini-oauth.md) 退役 Qoder 本机 CLI 与 Gemini OAuth / Code Assist 的相关渠道边界，OpenAI 订阅及 Grok 专属入口各按原契约。 |
| [`30-provider-recovery-broker.md`](./30-provider-recovery-broker.md) | 2026-11-26 | [ADR 139](./139-worker-inference-resilience-and-usage-recovery.md) 细化 Rust Core 内单步纯推理重试与只读重连准入，复用同模型重试责任。 |
| [`31-mcp-connection-management.md`](./31-mcp-connection-management.md) | 2026-11-15 | Cloud Gateway 主路径与 Electron `<userData>/mcp/servers.json` 单宿主假设被跨宿主 `<dataRoot>` `mcp-registry` 取代；凭据统一走 [ADR 0001](./0001-cross-platform-credential-vault.md) Helper。 |
| [`32-mcp-authentication.md`](./32-mcp-authentication.md) | 2026-11-15、2026-11-16 | `file-fallback` 明文降级按 [ADR 0001](./0001-cross-platform-credential-vault.md) 废止。[ADR 132](./132-mcp-vault-and-native-oauth.md) 取代以 Electron safeStorage / plaintext fallback 做新写入的条款；旧凭据只供受控迁移，新写入由 Vault v2 与不可变 slot 提交。 |
| [`33-per-message-turn-duration.md`](./33-per-message-turn-duration.md) | 2026-11-15 | `conversations:replace-messages` 全量写回假设在活跃对话与 Project Bot 主链路中已被宿主增量 `append` 取代 |
| [`34-conversation-delete-goal-plan-cascade.md`](./34-conversation-delete-goal-plan-cascade.md) | 2026-11-15 | 硬删除适用范围收窄至经典空闲对话；0.1.0 须服从资源锁与 unknown 义务约束 |
| [`35-mode-scoped-tool-projection.md`](./35-mode-scoped-tool-projection.md) | 2026-12-07 | Partially Superseded by [ADR 145](./145-main-bot-full-tool-parity-and-autonomous-delegation.md) D1。主 Bot（`project_agent`）工具投影与当前 Bot 授权一致；只读 Explorer / Verifier 保留只读白名单。浏览器投影按 [ADR 149](149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md)。 |
| [`40`](./40-embedded-browser-and-agent-control.md)/[`46`](./46-conversation-bound-browser-tabs.md)/[`59-browser`](./59-browser-panel-reveal-capability.md)/[`66`](./66-browser-headless-fallback-execution.md)/[`70`](./70-l1-browser-action-surface.md)/[`71`](./71-l2-playwright-external-browser.md)/[`72`](./72-l1-default-web-entry.md) | 2026-12-07 | [ADR 149](149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md) L11 局部取代 40、59-browser、66、70、71、72 的执行、工具或默认路由，并修订 46 的目标身份。现行执行面是 Rust 受限 CDP，按前台可见、后台受管、用户点选 Attach 分目标。与下方 ADR 149 登记行一致。 |
| [`41-rename-goal-mode-to-plan-mode.md`](./41-rename-goal-mode-to-plan-mode.md) | 2026-11-15 | `plan` wire 迁移有效；「Runner 独占 goal」与 §5 早期选型对比表已被 2026-07-03 B2-b 修订推翻 |
| [`42-context-display-vs-trigger-accounting.md`](./42-context-display-vs-trigger-accounting.md) | 2026-11-15 | **Superseded**：整体口径已被 [ADR 52](./52-unified-next-request-context-accounting.md) 与现行 [ADR 56](./56-provider-observed-context-accounting.md) 取代 |
| [`47-workbench-multi-resource-tabs.md`](./47-workbench-multi-resource-tabs.md) | 2026-11-15 | 决策一第 4 条（目录不建标签）在资源窗口标签条范围内被 [ADR 125](./125-resource-window-directory-tabs.md) 替代；兼容 ADR 118 `interactive` |
| [`48-cli-first-class-release.md`](./48-cli-first-class-release.md) | 2026-11-06、2026-11-14 | [ADR 108-cli](./108-cli-basic-shell-commands.md) 收窄「CLI 自动更新可缓做」，仅保留无人值守安装的排除，显式 `peer update` 属于基础命令。[ADR 129](./129-native-rust-cli-and-ratatui.md) §3 局部取代决策 4、6、8 的构建实现，Cargo 产出 CLI，保留 npm 安装面、同版本、平台归档和 Helper。 |
| [`48-provider-model-options.md`](./48-provider-model-options.md) | 2026-11-25 | [ADR 136](./136-retire-qoder-cli-provider-and-gemini-oauth.md) 移除 Qoder 本机 CLI 渠道和 Gemini OAuth / Code Assist 链路的选项与入口。Skills「Qoder 市场」和普通 Gemini API Key 渠道保留。 |
| [`49-cancel-path-hard-sandbox.md`](./49-cancel-path-hard-sandbox.md) | 2026-11-15 | 跨工作区操作规则已被 [ADR 90](./90-local-image-capability-and-product-review.md)/[92](./92-scoped-permission-inheritance.md)/[101](./101-bot-owned-access-policy.md)/[106](./106-readonly-git-and-delegation-capability-admission.md) 部分取代 |
| [`52-unified-next-request-context-accounting.md`](./52-unified-next-request-context-accounting.md) | 2026-07-25 | 本地估算作为当前权威值的决策已由 [ADR 56](./56-provider-observed-context-accounting.md) 取代，最终请求投影、`_compaction` 分界和 revision 防乱序继续适用。 |
| [`54-open-runtime-public-packages-and-release-policy.md`](./54-open-runtime-public-packages-and-release-policy.md) | 2026-11-16 | 按 [ADR 133](./133-unified-rust-core-and-dual-host-architecture.md)（方案 B）正式触发其“回退条件”：`@peer-agent/runtime-core` / `@peer-agent/runtime-sdk` 于 `1.0.0` 前走 deprecation 全面退出 npm，**不另立 JS 薄壳 / N-API 运行库**；长期公开 npm 包收敛为 `@peer-agent/protocol` 与 `@peer-agent/cli` |
| [`55-shared-system-context-assembler.md`](./55-shared-system-context-assembler.md) | 2026-11-14、2026-11-29 | [ADR 129](./129-native-rust-cli-and-ratatui.md) §3 取代 §2.1–§2.3 的唯一 TypeScript 实现要求，改用共享算法契约、资源、版本与跨语言等价验证。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 共享 Context Source 的 Bot 记忆部分统一注册 Rust L7 数据来源，提供稳定 L7 索引和动态尾区，以实际引用及撤销代次校验最终发送。 |
| [`56-provider-observed-context-accounting.md`](./56-provider-observed-context-accounting.md) | 2026-11-29 | [ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 补充 L7 记忆独立配额和 canonical 请求重算约束，Provider 精确计量与放行权威保留。 |
| [`57-canonical-conversation-history-projector.md`](./57-canonical-conversation-history-projector.md) | 2026-11-14、2026-11-15、2026-11-29、2026-12-01 | [ADR 129](./129-native-rust-cli-and-ratatui.md) §3 改写 §3.1、§3.3 的唯一 TypeScript 实现要求；[ADR 131](./131-native-cli-contract-storage-and-recovery.md) NR-04 的 historySelection v1 / projector3 局部替代 §3.1、§3.6 和不变式 5 的无条件 suffix。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 补充记忆撤销血统在 canonical 请求投影中的过滤与恢复，保留原会话事实、分界与工具配对。[ADR 85 修订](./85-project-agent-hosts-inputs-and-surfaces.md#2026-12-01-退役快速会话)退役 Quick Chat 的兼容 Adapter。 |
| [`58-local-skill-scope-and-workspace-mounting.md`](./58-local-skill-scope-and-workspace-mounting.md) | 2026-11-27 | 同篇 A 级修订取代[技能市场架构](../architecture/peer-skill-marketplace.md#工作区安装目标)中 Bot 模式的单安装目标与路径必填条款。市场候选、安装准入和已安装视图统一使用有效目标集合；多选安装复用已校验包并逐目标复核、写入和回执。 |
| [`60-quick-chat-independent-popover-window.md`](./60-quick-chat-independent-popover-window.md) | 2026-11-15、2026-12-01 | 早期 `effort` 选项由 [ADR 37](./37-provider-channel-and-wire-protocol-separation.md) 与 [ADR 48-provider](./48-provider-model-options.md) 统一，模型分组复用 [ADR 76](./76-peer-acp-agent.md)。2026-12-01 **Superseded**，[ADR 85 修订](./85-project-agent-hosts-inputs-and-surfaces.md#2026-12-01-退役快速会话)退役浮窗及其 Popover，本文保留历史。 |
| [`61-beta-to-stable-channel-graduation.md`](./61-beta-to-stable-channel-graduation.md) | 2026-11-06 | [ADR 108-cli](./108-cli-basic-shell-commands.md) 将 CLI 手动毕业限定为升级到严格高于当前预发布版的正式版 `latest`，日常仍同通道更新。 |
| [`62-automation-runtime-boundary.md`](./62-automation-runtime-boundary.md) | 2026-12-07 | Partially Superseded by [ADR 148](./148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md) D7 / [ADR 152](./152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md) D3。Rust Daemon 单写 Routine 并向 Bot 投影 `local.routine.*`；Electron 主进程只读消费投影。权限与结算仍走主链，落点是会话或 Plan/Matter 宿主记录。 |
| [`63-user-artifact-evidence-boundary.md`](./63-user-artifact-evidence-boundary.md) | 2026-12-07 | Partially Superseded by [ADR 152](./152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md) D1。运行链改为会话 `conversations/<id>.jsonl` 与 Plan/Matter 宿主结算。UserArtifact 仍不由模型自述产生，用户产物与治理流水分离。 |
| [`64-workbench-source-highlight-without-monaco.md`](./64-workbench-source-highlight-without-monaco.md) | 2026-11-15 | 流式开块按帧全树高亮被 [ADR 121](./121-desktop-session-windowing-contract.md) P1 延迟高亮取代；只读源码前提在 [ADR 109](./109-resource-reference-preview-and-artifact-collaboration.md) R9/R10 用户显式编辑范围放宽 |
| [`65-cli-headless-exec.md`](./65-cli-headless-exec.md) | 2026-11-16 | 旧 `createTuiHost` / `@peer-agent/runtime-sdk` Pipeline 是历史实现。CLI 与脚本接入收敛到 [ADR 129](./129-native-rust-cli-and-ratatui.md) / [ADR 133](./133-unified-rust-core-and-dual-host-architecture.md) 的 Rust Core，保留命令契约、投影、权限、退出码和 Evidence。 |
| [`67-task-shell-workbench-radar.md`](./67-task-shell-workbench-radar.md) | 2026-11-15 | **Superseded in default 0.1 shell**：默认 0.1 外壳已切换至 [ADR 80](./80-project-agent-delegation-model.md) 与 [ADR 84](./84-bot-list-shell.md)，仅保留为经典壳层历史对照 |
| [`68`](./68-goal-delivery-mode-contract.md) / [`69`](./69-handoff-triage-classifier.md) | 2026-11-15 | Project Bot 模式下默认 `direct` 写回、无确认直落与静默 `AUTO_MERGE` 已被 [ADR 80](./80-project-agent-delegation-model.md) 决策 7–8 取代，并受 [ADR 116](./116-session-control-and-resource-settlement.md)/[127](./127-unknown-outcome-reconciliation-and-delegated-resolution.md) 资源锁约束。ADR 68 的预配置基准分支另由 [ADR 79](./79-remove-preconfigured-base-branch.md) 收窄为绑定工作区实时 HEAD。 |
| [`74-deployment-surfaces-and-local-storage.md`](./74-deployment-surfaces-and-local-storage.md) | 2026-11-15、2026-11-29 | 本机数据根按 [ADR 81](./81-project-agent-memory-system.md)、[ADR 85](./85-project-agent-hosts-inputs-and-surfaces.md) 落地项目分层，远程项目动作沿后者决策 8 的授权边界。内网自托管与远程 Gateway 拓扑分阶段演进。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 登记项目和全局的 Markdown 真源、派生索引与设备治理库的存储分类，延续数据根及 Vault 边界。 |
| [`80-project-agent-delegation-model.md`](./80-project-agent-delegation-model.md) | 2026-10-10、2026-11-26 | [ADR 145](./145-main-bot-full-tool-parity-and-autonomous-delegation.md) D1–D3 取代前置结论 1–2 与决策 2 的只读硬上限和强制委派。短活直做，复杂、隔离或长时工作才委派。[ADR 91](./91-project-bot-autonomous-coordination.md) 部分覆盖第 4–6 条及决策 7；[ADR 138](./138-project-bot-unified-scheduling-followup-and-natural-reply.md) §5 改为自然回复为主。 |
| [`81-project-agent-memory-system.md`](./81-project-agent-memory-system.md) | 2026-11-29 | [ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 局部替代 6,000 字符简报、自动准入计数、衰减、JSONL/索引、记忆工具与快照交接，承接 L7、trust、Evidence、Curator 与 workspace 身份。v2 通道 C 的跨会话观察由 v3 通道 B 承接，达阈值只进入待确认。旧架构说明指向现行条款。 |
| [`83`](./83-model-routing-by-role.md) / [`99`](./99-authoritative-reply-receipts-and-model-recovery.md) | 2026-11-15 | 三层切换契约明确：[ADR 30](./30-provider-recovery-broker.md) 负责同模型重试；ADR 83 负责档位备选境界切换（`work_session` 子任务开任务冻结）；ADR 99 仅对主 Bot 生效会话模型重基。[ADR 139](./139-worker-inference-resilience-and-usage-recovery.md) 细化冻结绑定与旧记录唯一还原准入，主 Bot 模型重基继续沿 ADR 99 §2.2。 |
| [`84-bot-list-shell.md`](./84-bot-list-shell.md) | 2026-11-23、2026-11-25、2026-11-29 | [ADR 134](./134-sidebar-tasks-fullwidth-workspace-and-composer-touchbar.md) 部分修订侧栏任务、全宽任务工作台和右侧抽屉职责；[ADR 135](./135-editorial-cat-avatars-inline-worker-stream-and-pluggable-cli-executors.md) §3 在其上升级为侧栏树、主对话内联任务流和输入框上方汇总条。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 细化决策 5 的 Bot 详情「记忆」标签与来源定位，原任务壳与导航由现行 ADR 管理。 |
| [`85-project-agent-hosts-inputs-and-surfaces.md`](./85-project-agent-hosts-inputs-and-surfaces.md) | 2026-11-09、2026-11-29、2026-12-01、2026-12-02 | 展示交接条款由 [ADR 87](./87-user-turn-live-process-presentation.md) D1–D11 修订；公开 delta 归过程，正式正文由已准入的 canonical 回复承接。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 补充统一有效记忆策略及档案分类，决策 11 的记忆档案迁移与回退采用单写者、隔离兼容导出，经典历史和远程授权中，未配对旧远程网页仍不能批准；已配对原生移动端按 [ADR 155](./155-native-mobile-apps-shared-rust-client-core-and-zero-trust-multi-host-remote.md) 查看、派发、审批和停止，最终 CAS 仍在宿主机 Daemon。2026-12-01 [ADR 85 修订](./85-project-agent-hosts-inputs-and-surfaces.md#2026-12-01-退役快速会话)退役 Quick Chat 窗口与全局快捷键，旧设置仅做读取兼容。Item #108 决策 1、2、13 及诊断导出补充耐久交付、三态待办探测与跨端队列和受阻投影。决策 5 的浏览器执行面改按 [ADR 149](149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md)。 |
| [`86`](./86-batched-persisted-conversation-reads.md) / [`96`](./96-task-execution-responsiveness.md) | 2026-11-15 | ADR 86 热会话与 ADR 96 §3.1、§3.3 的历史读写及窗口投影由 [ADR 104-progressive](./104-progressive-interaction-and-coordination-storage.md) 与 [ADR 121](./121-desktop-session-windowing-contract.md) 承接。 |
| [`87-user-turn-live-process-presentation.md`](./87-user-turn-live-process-presentation.md) | 2026-11-09、2026-12-07 | D1–D11 取代原决定正文 / commentary 来自可见 delta 与 post_reply 参数进度的表述；过程、未提交预览和正式交付分别投影。2026-12-07 Item #228 将同一可见回复的多段执行并成一条连续时间轴，退役底部「这次回复的其他过程」跳转栏，全量开关改为「全部事件」/「All events」。代码与发布验收另记。 |
| [`88-project-agent-execution-continuity.md`](./88-project-agent-execution-continuity.md) | 2026-10-18、2026-11-15、2026-11-25–26、2026-12-07 | §8 默认工作总额由 [ADR 95](./95-progress-driven-execution-policy.md) 取代。§21.2 的默认累计轮次、工具次数和单批计数硬顶已废除，只保留显式用户预算、单次调用超时、停滞检测和停稳门。§7.2、§11.2 见原文演进指针。[ADR 137](./137-web-research-verifier-floor-and-preparation-recovery.md) §3 收窄 §7.1，联网只读任务独立核验为 `not_required`，告知性 `model_review` 不阻断关闭。[ADR 138](./138-project-bot-unified-scheduling-followup-and-natural-reply.md) §5 修订为 `SessionSupervisor` 单源发射终态、新增限额 `FailureHold`。 [ADR 152 D1](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md#d1--退役全局-evidence-账本) 将执行事实下沉至所属会话/Plan/Matter，[ADR 152 D2](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md#d2--默认按实际进展持续执行) 废除默认核验硬顶。 |
| [`92-scoped-permission-inheritance.md`](./92-scoped-permission-inheritance.md) | 2026-10-21 | §9.3 全局 `settings.localAccessLevel` 真源决定被 [ADR 101](./101-bot-owned-access-policy.md) 局部取代 |
| [`93-verification-continuity-and-repair-ownership.md`](./93-verification-continuity-and-repair-ownership.md) | 2026-10-18 | [ADR 95](./95-progress-driven-execution-policy.md) 取代核验累计次数及总截止硬停止，显式用户预算、单次调用超时和安全恢复继续适用。 |
| [`94-reply-attempts-silent-wait-and-recovery.md`](./94-reply-attempts-silent-wait-and-recovery.md) | 2026-11-26 | [ADR 138](./138-project-bot-unified-scheduling-followup-and-natural-reply.md) §5 将必须调用 `wait_for_sessions` 才能静默改为自然结束或 `NO_REPLY`。 |
| [`95-progress-driven-execution-policy.md`](./95-progress-driven-execution-policy.md) | 2026-11-26、2026-12-05 | [ADR 138](./138-project-bot-unified-scheduling-followup-and-natural-reply.md) §5 限定 WatchPublisher 发非终态 `stalled`、`needs_user`、`progress`，终态由 SessionSupervisor 单源发射。 [ADR 152 D2](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md#d2--默认按实际进展持续执行) 将持续执行落实到 Rust 生产入口与 Harness。 |
| [`98`](./98-large-history-execution-responsiveness.md) / [`99`](./99-authoritative-reply-receipts-and-model-recovery.md) | 2026-12-02 | Item #108 修订 ADR 98 §3.2 的规范提交及派发准入预算、ADR 99 §2.4 的跨线程安全让出与继续。 |
| [`104-progressive-interaction-and-coordination-storage.md`](./104-progressive-interaction-and-coordination-storage.md) | 2026-11-15、2026-12-02 | §5.1 早期路径描述统一至 §9 `read-models` 存储路径口径。Item #108 §4.1、§7、§8 修订大历史规范读写预算及恢复验收。 |
| [ADR 108-cli](108-cli-basic-shell-commands.md) | 2026-12-04 | §1 退役经典 TypeScript TUI 可选后台更新弹窗，原生 CLI 继续提供显式 `peer update`。 |
| [`108-bot-reply-document-preview.md`](./108-bot-reply-document-preview.md) | 2026-11-15 | 回复预览卡片与文档查看展示容器部分由 [ADR 109](./109-resource-reference-preview-and-artifact-collaboration.md) / [ADR 114](./114-reply-citation-resolution-and-open.md) 取代 |
| [`109-resource-reference-preview-and-artifact-collaboration.md`](./109-resource-reference-preview-and-artifact-collaboration.md) | 2026-11-15 | 目录标签与 launcher 头部快捷入口受 [ADR 125](./125-resource-window-directory-tabs.md) 部分取代；§23 裸文件名定位由 [ADR 114](./114-reply-citation-resolution-and-open.md) §2 取代 |
| [`110-follow-up-responsibility-and-current-list.md`](./110-follow-up-responsibility-and-current-list.md) | 2026-11-07、2026-11-15 | [ADR 124](./124-legacy-stop-obligation-controlled-resolution.md) 收窄当前列表展示，有效 `indexed` 且没有活体和人工门时移出列表。[ADR 126](./126-execution-resource-claim-closure-and-unknown-retention.md) / [ADR 127](./127-unknown-outcome-reconciliation-and-delegated-resolution.md) 定义保留 unknown、闭包与设置/诊断恢复出口。 |
| [`111-project-agent-duplex-supervision-and-continuity.md`](./111-project-agent-duplex-supervision-and-continuity.md) | 2026-11-26 | [ADR 138](./138-project-bot-unified-scheduling-followup-and-natural-reply.md) §5 扩展 `message_session` 为同 Worker 全生命周期续作，加入 `followup`、`followUpEpoch` 和 `started_fresh` 降级。 |
| [`112-runtime-module-and-loading-boundaries.md`](./112-runtime-module-and-loading-boundaries.md) | 2026-11-01 | 早期 manifest 3 草案被替代；实际沿用 schema 2，最小 reader/writer 为 5（主线后随 ADR 124 推进至 `11`，未来特性门槛迁 `> 11`） |
| [`115-input-prediction-and-draft-boundary.md`](./115-input-prediction-and-draft-boundary.md) | 2026-11-15 | `input_prediction` 用量从 [ADR 25](./25-runtime-usage-ledger.md) `requests.jsonl` 隔离至独立 `usage/input-prediction.jsonl` |
| [`116-session-control-and-resource-settlement.md`](./116-session-control-and-resource-settlement.md) | 2026-11-15 | §6.1–§6.3 / §12 的目录粒度永久 hold 与唯一释放条件被 [ADR 126](./126-execution-resource-claim-closure-and-unknown-retention.md) / [ADR 127](./127-unknown-outcome-reconciliation-and-delegated-resolution.md) 部分取代。[ADR 139](./139-worker-inference-resilience-and-usage-recovery.md) 细化原地恢复的停稳与代次校验，用量缺失与执行效果未知分别判断。 |
| [`119-user-stop-cognition-admission-and-settlement.md`](./119-user-stop-cognition-admission-and-settlement.md) | 2026-11-15 | 仍为 Proposed；§6.3 `FollowUp.handling` 已被 [ADR 120](./120-runtime-facts-disposition-and-resource-wait.md) 事实取代，§12 门禁 `10` 已作废，遗留三件义务工具已由 [ADR 124](./124-legacy-stop-obligation-controlled-resolution.md)（门禁 `11`）独立处置 |
| [`123-main-bot-unnoticed-memory.md`](./123-main-bot-unnoticed-memory.md) | 2026-11-29 | [ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 澄清单会话情节与长期记忆的独立配额、派生语料及准入，本文维持 Proposed。 |
| [`124-legacy-stop-obligation-controlled-resolution.md`](./124-legacy-stop-obligation-controlled-resolution.md) | 2026-12-07 | Partially Superseded by [ADR 126](./126-execution-resource-claim-closure-and-unknown-retention.md) / [ADR 127](./127-unknown-outcome-reconciliation-and-delegated-resolution.md)。保留不展示「待核实」、不把未知写成成功。2026-12-07：无活句柄且 `unknownCalls` 为空的 legacy / unproven 死占用由宿主自收口；含未知副作用或无法排除活句柄的占用才走受控闭包。 |
| [`128-local-runtime-isolation-and-bounded-query-contract.md`](./128-local-runtime-isolation-and-bounded-query-contract.md) | 2026-11-16 | 受 [ADR 129](./129-native-rust-cli-and-ratatui.md) 与 [ADR 133](./133-unified-rust-core-and-dual-host-architecture.md) 收窄，移除 Bun CLI / TUI sidecar 与 TS 侧全量内核重写。剩余 Desktop 隔离与有界查询范围仍是 Proposed。 |
| [`129-native-rust-cli-and-ratatui.md`](./129-native-rust-cli-and-ratatui.md) | 2026-11-16（2026-11-29 登记） | §2.6 的 Desktop 接入预留由 [ADR 133](./133-unified-rust-core-and-dual-host-architecture.md) 定案为共用 Rust Core，嵌入式 JS/TS SDK 退出执行链。 |
| [`131-native-cli-contract-storage-and-recovery.md`](./131-native-cli-contract-storage-and-recovery.md) | 2026-11-25（2026-11-29 登记退役范围） | [ADR 136](./136-retire-qoder-cli-provider-and-gemini-oauth.md) 取代 NR-04 的 Qoder 本机 CLI 与 Gemini OAuth / Code Assist 迁移、验收要求；[ADR 137](./137-web-research-verifier-floor-and-preparation-recovery.md) 澄清 NR-04 独立核验要求限于普通 headless Goal Runner。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 将 §4–§7 的单根写者所有权及切换/恢复法用于 Bot 记忆档案，旧版走隔离兼容导出，会话 Store 沿原契约。 |
| [`132-mcp-vault-and-native-oauth.md`](./132-mcp-vault-and-native-oauth.md) | 2026-11-16 | 同篇修订以刷新前置加密意图取代「已登记刷新失败时仍发布旧凭据」的解释；原生运行时在原 Grant 下可执行一次受管刷新，取代首卡的仅显式刷新阶段限制。 |
| [`133-unified-rust-core-and-desktop-bridge.md`](./133-unified-rust-core-and-desktop-bridge.md) | 2026-11-29 | **Superseded**，由 [终局 ADR 133](./133-unified-rust-core-and-dual-host-architecture.md) 取代。C0–C4d 桥接、TS 回退退役和验收记录保留作过渡历史。 |
| [`133-unified-rust-core-and-dual-host-architecture.md`](./133-unified-rust-core-and-dual-host-architecture.md) | 2026-11-29、2026-12-01 | [ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 细化唯一 Rust Core 对 Bot 记忆的策略、写入及迁移所有权，Desktop 和 CLI/TUI 消费同一类型化投影。按 [ADR 85 修订](./85-project-agent-hosts-inputs-and-surfaces.md#2026-12-01-退役快速会话)同步 Desktop 宿主窗口清单。 |
| [`134-sidebar-tasks-fullwidth-workspace-and-composer-touchbar.md`](./134-sidebar-tasks-fullwidth-workspace-and-composer-touchbar.md) | 2026-11-25、2026-11-29、2026-12-07 | [ADR 135](./135-editorial-cat-avatars-inline-worker-stream-and-pluggable-cli-executors.md) §3 在原结构上升级侧栏任务树、内联任务行与 Touch Bar 汇总，保留 ADR 134 的全宽任务工作台基础。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 细化 Bot 详情的「记忆」标签四区治理与定位，任务工作台沿原契约。2026-12-07 Item #228 方案 B 退役主对话输入框上方旧汇总条，活跃任务与统一历史归右侧工作现场；内联任务行与左侧栏活跃子行保留。代码与发布验收另记。 |
| [`135-editorial-cat-avatars-inline-worker-stream-and-pluggable-cli-executors.md`](./135-editorial-cat-avatars-inline-worker-stream-and-pluggable-cli-executors.md) | 2026-11-29、2026-12-02、2026-12-07 | [ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 补充 §3 的 Bot 详情记忆入口和回复定位。§4 外部 CLI 快照交接保持独立决策，ADR 140 只覆盖原生 Worker。[ADR 144](./144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md) 补充 §4.2 的真实绑定、准入与实际写作用域。2026-12-07 Item #228 方案 B 退役 §3.2 输入框上方汇总条。代码与发布验收另记。 |
| [`139-worker-inference-resilience-and-usage-recovery.md`](./139-worker-inference-resilience-and-usage-recovery.md) | 2026-11-29 | [ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 细化 D2 单步重试、D3 原地恢复的发送前记忆准入，保留模型冻结、尝试预算和副作用重放屏障。 |
| [`138-project-bot-unified-scheduling-followup-and-natural-reply.md`](./138-project-bot-unified-scheduling-followup-and-natural-reply.md) | 2026-11-26、2026-11-29、2026-11-30、2026-12-02 | [ADR 139](./139-worker-inference-resilience-and-usage-recovery.md) 细化 §3 D3–D4 的已结束 Worker 续作。`resumed_followup` 需重检六项条件，`started_fresh` 沿原替代准入，终态仍由 `SessionSupervisor` 单源发射。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 补充 D3 续作撤销复核、D4 终态与验证交付只读消费、D5 稳定记忆前缀与请求复核，保留唯一终态发射者、自然回复与 Failure Hold。[ADR 141](./141-bot-matter-brief-work-panel-and-thread-architecture.md) 承接有界唤醒及自然回复，在同 Bot 内按 Matter 目标路由。Item #108 D5 修订暂挂为目标线程范围，保留阻塞项且独立线程可继续。 2026-12-08 [ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 修订决策二的 6000 字预览与截断长正文，唤醒包改为摘要、文件指针和 SHA-256。 |
| [`141-bot-matter-brief-work-panel-and-thread-architecture.md`](./141-bot-matter-brief-work-panel-and-thread-architecture.md) | 2026-12-03、2026-12-06、2026-12-07 | [ADR 147](./147-unified-matter-dossier-default-intake-and-verified-closure.md) D1–D4、D6 接续 §2、D4、§6 与 12-02 增补的默认立单、完结门、活动和跨端路由。旧无主原样可读，保留后台兼容。 [ADR 148](./148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md) D2 给工作现场和空闲任务条指定按需容器。2026-12-07 [Item #230](./141-bot-matter-brief-work-panel-and-thread-architecture.md#item-230-honest-states-2026-12-07)（`e3528`）确立列表与详情同源的 `MatterDisplayState`，`create_matter` 对同项目同目标活跃任务书去重，并允许主 Bot 在四项安全前置下有界取消未启动零 Run 空重复草稿。已启动 Run 或含外部状态的任务书仍维持用户取消边界。设计已批准并启动施工，代码与发布验收另记。 2026-12-08 [ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 修订 D1 单写库、D2 唤醒尾和 D6 四工具。D3–D5 与 Item #230 保持。 |
| [`143-worker-parent-autonomous-escalation-and-coordination.md`](./143-worker-parent-autonomous-escalation-and-coordination.md) | 2026-12-03 | [ADR 147](./147-unified-matter-dossier-default-intake-and-verified-closure.md) 落实 D6 的同源协同读模型及双端选项和自由答案，保留原问题、用户回执及回灌事实。 [ADR 148](./148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md) D5 将群发言、接力与原 Worker 决定预算分开。 2026-12-08 [ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 修订外部引擎另行实现、长度上限、`MAX_PARENT_QA_ROUNDS` 与协同日志写入。D2/D3/D5 保持。 |
| [`144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md`](./144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md) | 2026-12-02、2026-12-03、2026-12-07 | 衔接 ADR 106 的只读 Git 身份、ADR 135 的控制面，以及 ADR 141 D3 的实际 worktree 与冻结审阅。ADR 141 Phase 3 的单 Matter 多写须经独立 Accepted ADR。 [ADR 147](./147-unified-matter-dossier-default-intake-and-verified-closure.md) 复用本 ADR 的目标绑定、实际隔离与准备失败。任务书关单不触发合回、推送或清理。 [ADR 148](./148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md) D5 明确群关系不充当工作区/资源授权。 Item #229 `e3513` 将聊天输入框底栏收口为「工作树与基线」，默认起点基线优先供自动开托管 Worktree 采纳，且不改动主工作区当前分支。设计已批准并启动施工，代码与发布验收另记。 2026-12-08 [ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 把可核验 diff 改为宿主直采的 `diff.json`。 |
| [`145-main-bot-full-tool-parity-and-autonomous-delegation.md`](./145-main-bot-full-tool-parity-and-autonomous-delegation.md) | 2026-12-02、2026-12-03 | 局部修订 ADR 80 前置 1–2 / 决策 2、10、ADR 85 决策 1–3、5 及 RC 停止条款、ADR 101 §1 / §2.5、ADR 106 §1 / §3、ADR 135 §3–5、ADR 138 D5.1 / §5。衔接 ADR 144 D3–D4 的共享资源与隔离。 [ADR 147](./147-unified-matter-dossier-default-intake-and-verified-closure.md) 接续 D3、D5 的工作区默认分流和列表。0 Run 交付复用本 ADR 的获准直接工具 Evidence。 [ADR 148](./148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md) D4/D7 细化权威决定入口、持久规则分级与撤销。 2026-12-08 [ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 把普通委派从 `spawn_session` 收到 `matter_dispatch`。短直做不立单保持。 |
| [`146-builtin-global-peer-bot-and-cross-project-concierge.md`](./146-builtin-global-peer-bot-and-cross-project-concierge.md) | 2026-12-03、2026-12-04、2026-12-05 | 为 ADR 84 / 85 的列表、首启与宿主补充全局 Bot 分支。复用 ADR 101 / 145 的权限、审批与 Evidence，ADR 135 的头像工坊，以及 ADR 140 的用户记忆隔离。 [ADR 147](./147-unified-matter-dossier-default-intake-and-verified-closure.md) 明确项目 Matter 与全局只读总览的归属，在 rc.51 Phase 2 核对全局 Bot 与工作区计数。[ADR 148](./148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md) D1/D4 接续首页与通用审批卡，保留单例、显隐、跨项目只读和代建单次批准。 ADR 140 v3 对齐：全局 Peer 汇总跨项目候选并管理通用工作背景。 [ADR 152 D4](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md#d4--全局-peer-的跨项目观察与对话连续性) 补齐本轮观察、跨轮历史和实时活动摘要。 |
| [`147-unified-matter-dossier-default-intake-and-verified-closure.md`](./147-unified-matter-dossier-default-intake-and-verified-closure.md) | 2026-12-03、2026-12-05、2026-12-07 | [ADR 148](./148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md) D2/D5/D6 接续宿主容器、群聊来源及 Pages 单源目录，保留任务手册对象、主持权、线程和有据验收。 [ADR 152 D1](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md#d1--退役全局-evidence-账本) 修订核对和交付物的宿主事实来源。2026-12-07 Item #228 方案 B 与 ADR 148 同日修订：退役主对话顶栏横向任务书条，右侧工作现场为唯一可见总账，收起态仅用中性数字徽标。2026-12-07 [Item #230](./147-unified-matter-dossier-default-intake-and-verified-closure.md#item-230-honest-states-2026-12-07)（`e3528`）确立列表与详情同源的 `MatterDisplayState`，`create_matter` 对同项目同目标活跃任务书去重，并允许主 Bot 在四项安全前置下有界取消未启动零 Run 空重复草稿。已启动 Run 或含外部状态的任务书仍维持用户取消边界。设计已批准并启动施工，代码与发布验收另记。 2026-12-08 [ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 修订两步派单与报告载体。四阶段关闭和 `MATTER_REQUIRED` 保持。 |
| [ADR 149](149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md) | 2026-12-03 | 局部替代 40、59-browser、66、70、71、72 的承载、执行与默认路由。修订 38、46、85、145 的浏览接缝及 148 D4/D7 的 Origin 规则资格。逐条对照见 ADR 149 D7。 |

| [`148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md`](./148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md) | 2026-12-08 | [ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 只改协同记录来源。D1 五个产品原语不改名。 |
| [`150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md`](./150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md) | 2026-12-08 | [ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 将最多 8 KB 的交接包改为文件指针与 SHA-256，上限仍为 8192 字节 UTF-8。 |
| [`151-inter-bot-mail-targeted-broadcast-and-host-resource-lease.md`](./151-inter-bot-mail-targeted-broadcast-and-host-resource-lease.md) | 2026-12-08 | [ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 复用 D5 fencing 做 Run 活跃租约。不释放第 2 类执行 Claim，不另造 60 秒时钟。 |
| [`152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md`](./152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md) | 2026-12-08 | [ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 用 D2 相同调用指纹取代 ADR 143 的问答轮次硬顶。压缩保留文件指针。 |
| [`154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md`](./154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md) | 2026-12-08 | [ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 修订 D4 交接包与 MCP 工具表。Gate 1–5 编号不变。 |
| [`155-native-mobile-apps-shared-rust-client-core-and-zero-trust-multi-host-remote.md`](./155-native-mobile-apps-shared-rust-client-core-and-zero-trust-multi-host-remote.md) | 2026-12-08 | [ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 修订对话行的 `ContextHandoffPack` 为文件指针。 |
| [`158-conversation-rendering-2-0-inline-sandbox-html-and-100x-streaming.md`](./158-conversation-rendering-2-0-inline-sandbox-html-and-100x-streaming.md) | 2026-12-08 | [ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 让 `report.md` 走四层渲染。交接包不内联正文。沙箱红线不变。 |
| [`159-matter-first-collaboration-bus-and-file-backed-handoff.md`](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) | 2026-12-08 | Accepted。修订上列交接、工具和报告载体。不改 ADR 126/127 的第 2 类闭包，不改 ADR 154 Gate 1–5，不改 ADR 148 的五个产品原语。Phase 1–3 未实现。 |
## 不能整篇当作现行契约

按页头和正文读取以下范围。草案与 Proposed 等待接受，局部替代以「已写明的替代和作废」逐项点名的范围为准。

| 类别 | 文件 | 当前页头 / 适用说明 |
| --- | --- | --- |
| **Proposed（未接受，6 篇）** | [`77`](./77-image-generation-capability.md)、[`104-visibility`](./104-bot-capability-visibility.md)、[`113`](./113-checkpoint-content-addressed-storage-and-retention.md)、[`119`](./119-user-stop-cognition-admission-and-settlement.md)、[`123`](./123-main-bot-unnoticed-memory.md)、[`128`](./128-local-runtime-isolation-and-bounded-query-contract.md) | 含 ADR 128 的 Desktop 隔离提案。ADR 113 仅 §4.6 提前落地，ADR 119 的 `handling` 与门槛 `10` 已由后续决策处置。 |
| **早期草案（3 篇）** | [`15`](./15-plugin-skill-mcp-system.md)、[`17`](./17-local-context-compaction.md)、[`18`](./18-claude-code-style-file-edit-plan.md) | 早期设计或历史实施计划，后续 Accepted ADR 已吸收或作废点名条款。 |
| **分阶段状态（1 篇）** | [`38-web-search-fetch-provider.md`](./38-web-search-fetch-provider.md) | Phase 1 `web_fetch` 为 Accepted / Shipped，Phase 2 `web_search` 为 Proposed。 |
| **整体 / 默认壳被取代（4 篇）** | [`42-context-display-vs-trigger-accounting.md`](./42-context-display-vs-trigger-accounting.md)、[`60-quick-chat-independent-popover-window.md`](./60-quick-chat-independent-popover-window.md)、[`67-task-shell-workbench-radar.md`](./67-task-shell-workbench-radar.md)、[`133-unified-rust-core-and-desktop-bridge.md`](./133-unified-rust-core-and-desktop-bridge.md) | ADR 42、ADR 60 与过渡 ADR 133 的页头为 Superseded。ADR 67 只在默认 0.1 壳范围被取代，保留经典壳对照。 |
| **部分作废或部分被取代（66 篇）** | [`16`](./16-skill-call-lifecycle.md)、[`21`](./21-pending-task-resume.md)、[`22`](./22-stream-reattach-on-reload.md)、[`27`](./27-workspace-switch-and-cross-workspace-running.md)、[`28`](./28-openai-subscription-oauth.md)、[`31`](./31-mcp-connection-management.md)、[`32`](./32-mcp-authentication.md)、[`33`](./33-per-message-turn-duration.md)、[`34`](./34-conversation-delete-goal-plan-cascade.md)、[`35`](./35-mode-scoped-tool-projection.md)、[`40`](./40-embedded-browser-and-agent-control.md)、[`41`](./41-rename-goal-mode-to-plan-mode.md)、[`46`](./46-conversation-bound-browser-tabs.md)、[`47`](./47-workbench-multi-resource-tabs.md)、[`48-cli-first-class-release`](./48-cli-first-class-release.md)、[`48-provider-model-options`](./48-provider-model-options.md)、[`49`](./49-cancel-path-hard-sandbox.md)、[`52`](./52-unified-next-request-context-accounting.md)、[`54`](./54-open-runtime-public-packages-and-release-policy.md)、[`55`](./55-shared-system-context-assembler.md)、[`57`](./57-canonical-conversation-history-projector.md)、[`58`](./58-local-skill-scope-and-workspace-mounting.md)、[`59-browser-panel-reveal-capability`](./59-browser-panel-reveal-capability.md)、[`61`](./61-beta-to-stable-channel-graduation.md)、[`62`](./62-automation-runtime-boundary.md)、[`63`](./63-user-artifact-evidence-boundary.md)、[`64`](./64-workbench-source-highlight-without-monaco.md)、[`65`](./65-cli-headless-exec.md)、[`66`](./66-browser-headless-fallback-execution.md)、[`68`](./68-goal-delivery-mode-contract.md)、[`69`](./69-handoff-triage-classifier.md)、[`70`](./70-l1-browser-action-surface.md)、[`71`](./71-l2-playwright-external-browser.md)、[`72`](./72-l1-default-web-entry.md)、[`74`](./74-deployment-surfaces-and-local-storage.md)、[`80`](./80-project-agent-delegation-model.md)、[`81`](./81-project-agent-memory-system.md)、[`84`](./84-bot-list-shell.md)、[`85`](./85-project-agent-hosts-inputs-and-surfaces.md)、[`86`](./86-batched-persisted-conversation-reads.md)、[`87`](./87-user-turn-live-process-presentation.md)、[`88`](./88-project-agent-execution-continuity.md)、[`92`](./92-scoped-permission-inheritance.md)、[`93`](./93-verification-continuity-and-repair-ownership.md)、[`94`](./94-reply-attempts-silent-wait-and-recovery.md)、[`95`](./95-progress-driven-execution-policy.md)、[`96`](./96-task-execution-responsiveness.md)、[`104-progressive-interaction-and-coordination-storage`](./104-progressive-interaction-and-coordination-storage.md)、[`108-bot-reply-document-preview`](./108-bot-reply-document-preview.md)、[`109`](./109-resource-reference-preview-and-artifact-collaboration.md)、[`110`](./110-follow-up-responsibility-and-current-list.md)、[`111`](./111-project-agent-duplex-supervision-and-continuity.md)、[`112`](./112-runtime-module-and-loading-boundaries.md)、[`115`](./115-input-prediction-and-draft-boundary.md)、[`116`](./116-session-control-and-resource-settlement.md)、[`124`](./124-legacy-stop-obligation-controlled-resolution.md)、[`129`](./129-native-rust-cli-and-ratatui.md)、[`131`](./131-native-cli-contract-storage-and-recovery.md)、[`132`](./132-mcp-vault-and-native-oauth.md)、[`134`](./134-sidebar-tasks-fullwidth-workspace-and-composer-touchbar.md)、[`135`](./135-editorial-cat-avatars-inline-worker-stream-and-pluggable-cli-executors.md)、[`145`](./145-main-bot-full-tool-parity-and-autonomous-delegation.md)、[`146`](./146-builtin-global-peer-bot-and-cross-project-concierge.md)、[`147`](./147-unified-matter-dossier-default-intake-and-verified-closure.md)、[`150`](./150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md)、[`151`](./151-inter-bot-mail-targeted-broadcast-and-host-resource-lease.md) | 含页头为 Accepted、已实现或明确标注部分作废、部分修订的文件。范围以替代和作废表为准。 |

> 注：此前本表曾将 `74`、`76`、`105`、`126`、`127` 列为未接受或无状态；2026-11-15 已在对应原文规范标注为 `Accepted`。

## 修订记录

列出历次已登记修订、页头更新日期晚于创建日的 ADR，以及 2026-11-16 及以后新增或同日定案的条目（共 134 条）。2026-12-07 登记 ADR 158 时按表内数据行重数，在此前 133 条上增加本篇一行。摘要按页头及对应修订节核对。

| 文件 | 创建 | 最后更新 | 修订摘要 |
| --- | --- | --- | --- |
| [`0001-cross-platform-credential-vault.md`](./0001-cross-platform-credential-vault.md) | 2026-07-15 | 2026-11-16 | ADR 132 将 Helper / Vault 扩展到 MCP credentialRef 与 OAuth envelope，保留旧密文的 Desktop-only 安全迁移责任。 |
| [`15-plugin-skill-mcp-system.md`](./15-plugin-skill-mcp-system.md) | 2026-05-20 | 2026-11-15 | 标注早期设计草案中已作废的云端 Skill / wildcard 放行 / 单一 `<userData>` 路径条款 |
| [`16-skill-call-lifecycle.md`](./16-skill-call-lifecycle.md) | — | 2026-11-15 | 跨 ADR 对齐：Clarify `scope.cwd` 与 ADR 49 / 90 / 92 / 101 规则衔接 |
| [`17-local-context-compaction.md`](./17-local-context-compaction.md) | 2026-06-08 | 2026-11-15 | 标注早期 `0.75/0.95` 与 `user` 消息交接块条款已被 [System Context 架构](../architecture/19-system-prompt-context-architecture.md) 及 [ADR 55](55-shared-system-context-assembler.md) / [ADR 56](56-provider-observed-context-accounting.md) / [ADR 57](57-canonical-conversation-history-projector.md) 取代 |
| [`18-claude-code-style-file-edit-plan.md`](./18-claude-code-style-file-edit-plan.md) | 2026-06-09 | 2026-11-15 | 标明本文统一文件工具设计已被 ADR 51 吸收、§13 工具参数流式进度已独立为 ADR 29 |
| [`21-pending-task-resume.md`](./21-pending-task-resume.md) | — | 2026-11-15 | 明确与 Project Agent 持久化连续性契约的适用边界 |
| [`22-stream-reattach-on-reload.md`](./22-stream-reattach-on-reload.md) | — | 2026-11-15 | 补注隐藏思考不回传渲染层与单活跃流前提被后续 ADR 部分取代，澄清 HMR 重连定位 |
| [`24-provider-cache-and-empty-response-guard.md`](./24-provider-cache-and-empty-response-guard.md) | — | 2026-11-15 | 修正治理基线相对路径链接 |
| [`25-runtime-usage-ledger.md`](./25-runtime-usage-ledger.md) | 2026-06-25 | 2026-11-15 | 跨 ADR 对齐：明确 `requests.jsonl` 与 [ADR 115](115-input-prediction-and-draft-boundary.md) `input_prediction` 账本物理隔离。[ADR 142](./142-channel-local-monthly-spend-budget-and-isolated-sync.md) 沿原回合结算补齐三条 Rust 生产路径的费用及来源。 |
| [`26-agent-loop-termination.md`](./26-agent-loop-termination.md) | — | 2026-11-15 | 明确单回合无限循环与 Project Agent 自主协调循环（ADR 88/95/96/103/117）的适用边界 |
| [`27-workspace-switch-and-cross-workspace-running.md`](./27-workspace-switch-and-cross-workspace-running.md) | — | 2026-11-15 | 明确跨工作区可见性在 0.1 默认 Bot 列表工作台与项目代理宿主下的衔接 |
| [`28-openai-subscription-oauth.md`](./28-openai-subscription-oauth.md) | — | 2026-11-29 | 对齐原生模型目录、请求与账号入口，登记 ADR 136 的渠道退役范围。 |
| [`30-provider-recovery-broker.md`](./30-provider-recovery-broker.md) | 2026-06-15 | 2026-11-15 | 明确三层模型切换边界：ADR 30 同模型重试 vs ADR 83 档位备选故障切换 vs ADR 99 主 Bot 重基；标注 KXT ADR-0005 为外部仓引用 |
| [`31-mcp-connection-management.md`](./31-mcp-connection-management.md) | — | 2026-11-15 | 跨 ADR 对齐：更新架构文档相对路径，明确 Local-First Desktop + CLI/TUI 共用本地 `mcp-registry` 与 ADR 0001 fail-closed `peer-credential-helper` |
| [`32-mcp-authentication.md`](./32-mcp-authentication.md) | 2026-06-16 | 2026-11-16 | ADR 132 规范 Vault v2、新写入与旧凭据迁移，续承原 OAuth 2.0 与 fail-closed Helper 基线。 |
| [`33-per-message-turn-duration.md`](./33-per-message-turn-duration.md) | — | 2026-11-15 | 对齐主进程 `append` 持久化边界，标注 `conversations:replace-messages` 在活跃聊天与 Project Bot 主链路已被取代 |
| [`34-conversation-delete-goal-plan-cascade.md`](./34-conversation-delete-goal-plan-cascade.md) | 2026-06-18 | 2026-11-15 | 收窄硬删除适用范围至经典空闲对话，补充 0.1.0 资源锁/未知义务边界 |
| [`35-mode-scoped-tool-projection.md`](./35-mode-scoped-tool-projection.md) | — | 2026-12-07 | Partially Superseded by ADR 145 D1。主 Bot 不再使用只读白名单上限；只读 Explorer / Verifier 保留。四维投影矩阵仍是 Explorer / Verifier 的历史实现记录。 |
| [`37-provider-channel-and-wire-protocol-separation.md`](./37-provider-channel-and-wire-protocol-separation.md) | 2026-06-18 | 2026-11-15 | 更新实施状态，对齐 `effort` 全词表与 [ADR 48-provider](48-provider-model-options.md) / ADR 83 模型选项及档位校验 |
| [`38-web-search-fetch-provider.md`](./38-web-search-fetch-provider.md) | 2026-06-20 | 2026-12-03 | 标明 Phase 1 `web_fetch` 已跨宿主无 Electron `BrowserWindow` 落地、记录 manifest `riskLevel` 现状差异，Phase 2 `web_search` 维持 Proposed [ADR 149](149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md) 承接Status、D1–D6 动态页面关联。 |
| [`39-updater-download-ux.md`](./39-updater-download-ux.md) | 2026-06-25 | 2026-12-02 | Item #110 扩展桌面更新遥测契约与后台下载展示（方案 B） |
| [`40-embedded-browser-and-agent-control.md`](./40-embedded-browser-and-agent-control.md) | 2026-06-25 | 2026-12-07 | Partially Superseded by ADR 149。划掉 Project Bot 固定 L2 Playwright。执行与默认路由以 Rust 受限 CDP 为准。 |
| [`41-rename-goal-mode-to-plan-mode.md`](./41-rename-goal-mode-to-plan-mode.md) | 2026-06-30 | 2026-11-15 | 明确 §5 方案选型表已由下方「六之补二：B2-b 修订」与统一执行契约最终定案，历史记录保留 |
| [`42-context-display-vs-trigger-accounting.md`](./42-context-display-vs-trigger-accounting.md) | 2026-06-30 | 2026-11-15 | 标明整体契约已被 [ADR 52](52-unified-next-request-context-accounting.md) 与 [ADR 56](56-provider-observed-context-accounting.md) 取代 |
| [`43-conversation-runtime-state-bucketing.md`](./43-conversation-runtime-state-bucketing.md) | 2026-07-01 | 2026-11-15 | 规范标注 Accepted，并标明后续向 [ADR 87](87-user-turn-live-process-presentation.md) 与 [ADR 121](121-desktop-session-windowing-contract.md) 的演进 |
| [`45-mcp-oauth-config-ux-simplification.md`](./45-mcp-oauth-config-ux-simplification.md) | 2026-07-01 | 2026-11-15 | 对齐跨宿主 OAuth 安全边界与 ADR 0001 / ADR 32 |
| [`46-conversation-bound-browser-tabs.md`](./46-conversation-bound-browser-tabs.md) | 2026-07-15 | 2026-12-07 | Partially Superseded by ADR 149。会话绑定保留；旧标签模型不再是唯一目标身份。~~对齐 work_session 固定 L2 Playwright。~~ |
| [`47-workbench-multi-resource-tabs.md`](./47-workbench-multi-resource-tabs.md) | 2026-07-15 | 2026-11-15 | 对齐 [ADR 118](118-openui-interactive-results-and-runtime-boundaries.md) `interactive` 标签兼容、[ADR 125](125-resource-window-directory-tabs.md) 资源窗口与 [ADR 109](109-resource-reference-preview-and-artifact-collaboration.md) 第一阶段已接受 / 后续包待实施边界；2026-11-09 补充 ADR 125 替代范围 |
| [`48-cli-first-class-release.md`](./48-cli-first-class-release.md) | 2026-07-20 | 2026-11-16 | 对齐 ADR 129 原生 CLI 与 ADR 133 双宿主，保留同仓、同版本、零 Desktop 依赖及 ADR 108-cli 显式更新语义。 |
| [`48-provider-model-options.md`](./48-provider-model-options.md) | 2026-07-17 | 2026-11-29 | 登记 ADR 136 的渠道退役范围与 2026-11-16 原生标量等价性。 |
| [`49-cancel-path-hard-sandbox.md`](./49-cancel-path-hard-sandbox.md) | 2026-07-21 | 2026-11-15 | 跨 ADR 对齐：明确被 ADR 90 / 92 / 101 / 106 部分取代的范围 |
| [`50-cli-system-proxy-fallback.md`](./50-cli-system-proxy-fallback.md) | 2026-07-22 | 2026-11-16 | 补记原生模型网络迁移，区分旧实现和原生候选验收。 |
| [`51-unified-desktop-cli-file-tools.md`](./51-unified-desktop-cli-file-tools.md) | 2026-07-22 | 2026-07-23 | 日期有更新，括号未写原因 |
| [`52-unified-next-request-context-accounting.md`](./52-unified-next-request-context-accounting.md) | 2026-07-23 | 2026-07-25 | 日期有更新（标明部分被 ADR 56 取代） |
| [`54-open-runtime-public-packages-and-release-policy.md`](./54-open-runtime-public-packages-and-release-policy.md) | 2026-07-24 | 2026-11-16 | 关联 [ADR 133](133-unified-rust-core-and-dual-host-architecture.md) 方案 B 触发退场：`@peer-agent/runtime-core` / `@peer-agent/runtime-sdk` 于 `1.0.0` 前 deprecation 退出 npm，不设 JS 薄壳运行库；`protocol`/`cli` 保持长期公开 |
| [`55-shared-system-context-assembler.md`](./55-shared-system-context-assembler.md) | 2026-07-25 | 2026-11-29 | [ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 共享 Context Source 的 Bot 记忆部分统一注册 Rust L7 数据来源，提供稳定 L7 索引和动态尾区，以实际引用及撤销代次校验最终发送。 |
| [`56-provider-observed-context-accounting.md`](./56-provider-observed-context-accounting.md) | 2026-07-25 | 2026-11-29 | 跨 ADR 对齐：明确 `input_prediction` 预约与 UTF-8 估算迁出 `requests.jsonl`，守护不变式 1 / 7。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 补充 L7 记忆独立配额和 canonical 请求重算约束，Provider 精确计量与放行权威保留。 |
| [`57-canonical-conversation-history-projector.md`](./57-canonical-conversation-history-projector.md) | 2026-07-25 | 2026-12-01 | 跨 ADR 对齐：登记 [ADR 97](97-reasoning-replay-and-continuation-custody.md) / [ADR 104-progressive](104-progressive-interaction-and-coordination-storage.md) 两条窄例外与 mid-turn `_compaction` 冷重载不变量。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 补充记忆撤销血统在 canonical 请求投影中的过滤与恢复，保留原会话事实、分界与工具配对。[ADR 85 修订](./85-project-agent-hosts-inputs-and-surfaces.md#2026-12-01-退役快速会话)退役 Quick Chat 的兼容 Adapter。 |
| [`58-local-skill-scope-and-workspace-mounting.md`](./58-local-skill-scope-and-workspace-mounting.md) | 2026-07-27 | 2026-11-27 | 统一 Bot 模式下的技能安装目标，定义多选批量安装和逐目标回执。 |
| [`59-appshots-capability-boundary.md`](./59-appshots-capability-boundary.md) | 2026-07-30 | 2026-11-15 | 补充重号消歧说明；P0a 边界保留 |
| [`59-browser-panel-reveal-capability.md`](./59-browser-panel-reveal-capability.md) | 2026-08-03 | 2026-12-07 | Partially Superseded by ADR 149。旧 webview reveal 与可见回执路径只保留历史。重号消歧说明仍在文首。 |
| [`60-quick-chat-independent-popover-window.md`](./60-quick-chat-independent-popover-window.md) | 2026-07-30 | 2026-12-01 | 规范标注 Accepted 并对齐 `effort` 全词表与渠道分组口径。[ADR 85 修订](./85-project-agent-hosts-inputs-and-surfaces.md#2026-12-01-退役快速会话)退役 Quick Chat，本文转为 Superseded。 |
| [`61-beta-to-stable-channel-graduation.md`](./61-beta-to-stable-channel-graduation.md) | 2026-08-03 | 2026-11-15 | 跨 ADR 对齐：将 `auto` 自动毕业规则由仅 `-beta` 扩展至 `-alpha` / `-beta` / `-rc` 全预发布通道，对齐 [ADR 54](54-open-runtime-public-packages-and-release-policy.md) 与 [ADR 108-cli](108-cli-basic-shell-commands.md) |
| [`62-automation-runtime-boundary.md`](./62-automation-runtime-boundary.md) | 2026-08-04 | 2026-12-07 | Partially Superseded by ADR 148 D7 / ADR 152 D3。Daemon 单写 Routine，Electron 主进程不再同时持调度写权。结算落点改到会话或 Plan/Matter 宿主记录。 |
| [`63-user-artifact-evidence-boundary.md`](./63-user-artifact-evidence-boundary.md) | 2026-08-16 | 2026-12-07 | Partially Superseded by ADR 152 D1。运行链改为会话 `conversations/<id>.jsonl` 与 Plan/Matter 宿主结算，不再把 EvidenceIndex 写成必经跳。 |
| [`64-workbench-source-highlight-without-monaco.md`](./64-workbench-source-highlight-without-monaco.md) | 2026-08-17 | 2026-11-15 | 跨 ADR 对齐：标注聊天开块延迟高亮与 ADR 109 R9/R10 用户显式编辑对部分前提的演进 |
| [`65-cli-headless-exec.md`](./65-cli-headless-exec.md) | 2026-08-18 | 2026-11-16 | 对齐 ADR 129 / 133 的 Rust Core 与旧 SDK 退场，保留命令、投影、权限、退出码和 Evidence 语义。 |
| [`66-browser-headless-fallback-execution.md`](./66-browser-headless-fallback-execution.md) | 2026-08-21 | 2026-12-07 | Partially Superseded by ADR 149。决策一至四标为历史，消除与文首退役句的自相矛盾。 |
| [`67-task-shell-workbench-radar.md`](./67-task-shell-workbench-radar.md) | 2026-08-22 | 2026-11-15 | 明确原型 A 默认 0.1 壳层已被 ADR 80 / ADR 84 取代 |
| [`68-goal-delivery-mode-contract.md`](./68-goal-delivery-mode-contract.md) | 2026-08-26 | 2026-11-15 | 标明 Project Bot 模式下默认直写与无确认合回已由 ADR 80 决策 7–8 取代，并受 ADR 116 / 127 资源占用锁约束 |
| [`69-handoff-triage-classifier.md`](./69-handoff-triage-classifier.md) | 2026-08-26 | 2026-11-15 | 标明 Project Bot 模式下静默 `AUTO_MERGE` 由 ADR 80 决策 7–8 取代，且合回写入受 ADR 116 / 127 资源锁约束 |
| [`70-l1-browser-action-surface.md`](./70-l1-browser-action-surface.md) | 2026-09-01 | 2026-12-07 | Partially Superseded by ADR 149。动作面不再作为现行默认浏览器执行面。 |
| [`71-l2-playwright-external-browser.md`](./71-l2-playwright-external-browser.md) | 2026-09-01 | 2026-12-07 | Partially Superseded by ADR 149。Playwright 第一刀仅保留历史；持久 Profile 与受控 Attach 以 Rust CDP 为准。 |
| [`72-l1-default-web-entry.md`](./72-l1-default-web-entry.md) | 2026-09-02 | 2026-12-07 | Partially Superseded by ADR 149。划掉 L1 / 固定 L2 Playwright 默认路由。 |
| [`73-goal-interruption-suspension-vs-failure.md`](./73-goal-interruption-suspension-vs-failure.md) | 2026-09-03 | 2026-11-15 | 澄清 Project Bot 模式下受委派 WorkSession 技术中断由主 Bot 接管续接；保留 `interrupted` 持久化规则与取消终态优先权 |
| [`74-deployment-surfaces-and-local-storage.md`](./74-deployment-surfaces-and-local-storage.md) | 2026-09-06 | 2026-11-29 | 对齐 ADR 133：各部署面底层共享 Runtime 收敛至 Rust Core；保留 2026-11-15 Accepted 口径与 `<dataRoot>` 分层/Helper v1 边界。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 登记项目和全局的 Markdown 真源、派生索引与设备治理库的存储分类，延续数据根及 Vault 边界。 |
| [`75-remote-read-preflight.md`](./75-remote-read-preflight.md) | 2026-09-26 | 2026-11-15 | 跨 ADR 对齐：补注 [ADR 85](85-project-agent-hosts-inputs-and-surfaces.md) 决策 8 的 4 个 opt-in project 操作与远程无授权底线 |
| [`76-peer-acp-agent.md`](./76-peer-acp-agent.md) | 2026-09-08 | 2026-11-15 | 状态规范标注为 `Accepted`，与 [ADR 48-provider](48-provider-model-options.md) / [ADR 83](83-model-routing-by-role.md) 选项契约保持一致 |
| [`77-image-generation-capability.md`](./77-image-generation-capability.md) | 2026-09-15 | 2026-11-15 | 明确工作区外生成图片的会话 `imageReadGrant` 边界对齐 [ADR 90](90-local-image-capability-and-product-review.md) / [ADR 92](92-scoped-permission-inheritance.md)；状态仍为 Proposed |
| [`78-intake-ui-delivery-arm.md`](./78-intake-ui-delivery-arm.md) | 2026-09-23 | 2026-11-15 | 标明与 Project Agent 连续核验及意图闭环的衔接 |
| [`80-project-agent-delegation-model.md`](./80-project-agent-delegation-model.md) | 2026-09-24 | 2026-12-07 | ADR 145 D1–D3 取代前置结论 1–2 与决策 2 的只读硬上限和强制委派。ADR 91 仍补充自主协调、目标修订与取消重派。 |
| [`81-project-agent-memory-system.md`](./81-project-agent-memory-system.md) | 2026-09-24 | 2026-12-07 | Partially Superseded by ADR 140。划掉自动生效、出现 3 次自动生效和 6000 字符项目简报。达阈值只进入待确认。 |
| [`82-project-objectives-and-watches.md`](./82-project-objectives-and-watches.md) | 2026-09-24 | 2026-11-15 | 对齐 `watches` 仅限本机执行、`act` 写盘走资源 claim 锁，以及用户目标作为持续委派锚点的地位 |
| [`83-model-routing-by-role.md`](./83-model-routing-by-role.md) | 2026-09-24 | 2026-11-15 | 明确三层模型切换边界：同模型单次重试 / 档位边界切换 / 主 Bot 重基 vs 子任务冻结；对齐 effort 全词表、渠道能力裁剪及专用通道归属 |
| [`84-bot-list-shell.md`](./84-bot-list-shell.md) | 2026-09-26 | 2026-11-29 | 补充 [ADR 109](109-resource-reference-preview-and-artifact-collaboration.md) 与 [ADR 125](125-resource-window-directory-tabs.md) 新增第 4 栏可展开资源工作区与独立资源窗口 `NativeResourceWindow`；原 2026-09-30 角色更新保留。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 细化决策 5 的 Bot 详情「记忆」标签与来源定位，原任务壳与导航由现行 ADR 管理。 |
| [`85-project-agent-hosts-inputs-and-surfaces.md`](./85-project-agent-hosts-inputs-and-surfaces.md) | 2026-09-26 | 2026-12-07 | Amended by ADR 155：已配对原生移动端可远程查看、派发、审批和停止；未配对旧远程网页仍不能批准。决策 5 的浏览器执行面改按 ADR 149，不再写固定 L2 Playwright。以及 ADR 87 展示交接契约。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 补充统一有效记忆策略及档案分类，决策 11 的记忆档案迁移与回退采用单写者、隔离兼容导出，经典历史和远程授权依原边界。2026-12-01 [ADR 85 修订](./85-project-agent-hosts-inputs-and-surfaces.md#2026-12-01-退役快速会话)登记 Item #92，移除快速会话浮窗、Popover 和全局快捷键。Item #108 补充耐久交付与跨端受阻投影。 [ADR 149](149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md) 承接决策 5 的 Browser 专项投影。 |
| [`86-batched-persisted-conversation-reads.md`](./86-batched-persisted-conversation-reads.md) | 2026-10-02 | 2026-11-15 | 补充与 [ADR 104-progressive](104-progressive-interaction-and-coordination-storage.md) 及 [ADR 121](121-desktop-session-windowing-contract.md) 的演进边界 |
| [`87-user-turn-live-process-presentation.md`](./87-user-turn-live-process-presentation.md) | 2026-10-05 | 2026-12-07 | 修复 D1 对 ADR 111 的错误编号引用，原 `2026-11-09` 追加过程叙述与正式交付分离修订；同日经用户（负责人）接受，D1 表"接受本草案后修订的范围"列所列条款替代生效；实施未完成，V01–V17 待验证。2026-12-07 Item #228 将同一可见回复的多段执行并成连续时间轴，退役底部跳转栏，全量开关改为「全部事件」/「All events」。代码与发布验收另记。 |
| [`88-project-agent-execution-continuity.md`](./88-project-agent-execution-continuity.md) | 2026-10-07 | 2026-12-07 | §21.2 的默认 12 逻辑轮、128 次只读工具和每批 16 计数硬顶已由 ADR 152 D2 与 ADR 154 D4 废除。显式用户预算、单次调用超时、停滞检测和停稳门继续有效。登记 ADR 137 修订 §7.1。 [ADR 152 D1](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md#d1--退役全局-evidence-账本) 将执行事实下沉至所属会话/Plan/Matter，[ADR 152 D2](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md#d2--默认按实际进展持续执行) 废除默认核验硬顶。 |
| [`89-independent-agent-delegation-and-communication.md`](./89-independent-agent-delegation-and-communication.md) | 2026-10-10 | 2026-10-10 | 补充 ADR 91 自主协调设计引用 |
| [`91-project-bot-autonomous-coordination.md`](./91-project-bot-autonomous-coordination.md) | 2026-10-10 | 2026-11-23 | 补 Rust Core 有界恢复实施契约、ADR 82 的持久目标委派来源及 §15 实现候选。 |
| [`92-scoped-permission-inheritance.md`](./92-scoped-permission-inheritance.md) | 2026-10-11 | 2026-10-21 | 日期有更新（ADR 101 局部取代 §9.3） |
| [`93-verification-continuity-and-repair-ownership.md`](./93-verification-continuity-and-repair-ownership.md) | 2026-10-18 | 2026-11-01 | 关联 ADR 117 实施边界 |
| [`94-reply-attempts-silent-wait-and-recovery.md`](./94-reply-attempts-silent-wait-and-recovery.md) | 2026-10-18 | 2026-11-01 | 关联 ADR 117 实施边界 |
| [`95-progress-driven-execution-policy.md`](./95-progress-driven-execution-policy.md) | 2026-10-18 | 2026-12-05 | 消息终态、稳定输入排序与恢复事实补充 [ADR 152 D2](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md#d2--默认按实际进展持续执行) 将持续执行落实到 Rust 生产入口与 Harness。 |
| [`96-task-execution-responsiveness.md`](./96-task-execution-responsiveness.md) | 2026-10-18 | 2026-11-15 | 补充 §3.1 与 ADR 104-progressive、§3.3 与 ADR 121 的演进衔接说明；2026-11-06 消息终态、稳定输入排序与恢复事实补充 |
| [`97-reasoning-replay-and-continuation-custody.md`](./97-reasoning-replay-and-continuation-custody.md) | 2026-10-18 | 2026-11-15 | 跨 ADR 对齐：补全 ADR 19 相对链接，并作为窄例外登记入 ADR 57 |
| [`98-large-history-execution-responsiveness.md`](./98-large-history-execution-responsiveness.md) | 2026-10-18 | 2026-12-04 | Item #108 明确规范提交不依赖完整快照。§3.2 衔接已验证前缀及无锁执行读。 |
| [`99-authoritative-reply-receipts-and-model-recovery.md`](./99-authoritative-reply-receipts-and-model-recovery.md) | 2026-10-19 | 2026-12-02 | 修正 Architecture 文档引用；明确主 Bot 模型重基与 `work_session` 冻结分工的边界。Item #108 补充跨线程安全让出。 |
| [`102-unified-task-lifecycle-projection.md`](./102-unified-task-lifecycle-projection.md) | 2026-10-21 | 2026-11-15 | 明确关联引用为 [ADR 104-progressive](104-progressive-interaction-and-coordination-storage.md) |
| [`104-bot-capability-visibility.md`](./104-bot-capability-visibility.md) | 2026-10-22 | 2026-11-15 | 补充重号消歧说明，清理外部未合入的自定义指令草案引用并标明对 ADR 58 的拟取代范围 |
| [`104-progressive-interaction-and-coordination-storage.md`](./104-progressive-interaction-and-coordination-storage.md) | 2026-10-22 | 2026-12-04 | 补充重号消歧说明，并与 §9 统一 read-models 存储路径表述；2026-10-28 历史分叉、安全恢复与旧 writer 屏障补充。Item #108 §4.1、§7、§8 修订大历史规范读写预算及恢复验收。§4.1.1 补充 Classic 已验证前缀的硬上限、全扫兜底及正文领先索引时的无锁执行读。 |
| [`105-portable-coordination-baseline-integrity.md`](./105-portable-coordination-baseline-integrity.md) | 2026-10-22 | 2026-11-15 | 规范标注 `状态：Accepted` 并消歧 [ADR 104-progressive](104-progressive-interaction-and-coordination-storage.md) |
| [`106-readonly-git-and-delegation-capability-admission.md`](./106-readonly-git-and-delegation-capability-admission.md) | 2026-10-23 | 2026-12-07 | 明确依赖指向 ADR 104-progressive，与重号 Proposed 草案 ADR 104-visibility 消歧。[ADR 144](./144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md) 衔接受管写目标绑定，保留只读 Git 及能力预检。 Item #229 `e3513` 明确主对话输入框改以 ADR 144 托管 Worktree 与默认起点基线为准，`local.git.query` 与 Claim 治理的 Git 变更继续保留。设计已批准并启动施工，代码与发布验收另记。 |
| [`108-bot-reply-document-preview.md`](./108-bot-reply-document-preview.md) | 2026-10-24 | 2026-12-01 | A 级修订规定 Desktop 用户显式点击的根外单文件只读预览，保留通用及后台允许根边界。展示容器部分由 ADR 109 / 114 取代 |
| [`108-cli-basic-shell-commands.md`](./108-cli-basic-shell-commands.md) | 2026-11-06 | 2026-12-04 | 补充重号消歧说明，并对齐 `peer update` 跨频道毕业语义。§1 退役旧 TypeScript TUI 后台提示，保留显式 `peer update`。 |
| [`109-resource-reference-preview-and-artifact-collaboration.md`](./109-resource-reference-preview-and-artifact-collaboration.md) | 2026-10-25 | 2026-12-01 | §8 对齐根外单文件预览及宿主授权回执。目录标签与头部快捷入口由 [ADR 125](125-resource-window-directory-tabs.md) 部分取代，§23 裸文件名规则由 [ADR 114](114-reply-citation-resolution-and-open.md) 取代 |
| [`110-follow-up-responsibility-and-current-list.md`](./110-follow-up-responsibility-and-current-list.md) | 2026-10-28 | 2026-11-15 | 补充 ADR 126 / 127 对 `indexed` / 未知 claim 闭包与 `plan.status` 边界的衔接说明；2026-11-08 同步 ADR 124 可见性修订 |
| [`111-project-agent-duplex-supervision-and-continuity.md`](./111-project-agent-duplex-supervision-and-continuity.md) | 2026-10-28 | 2026-11-15 | 明确 [ADR 104-progressive](104-progressive-interaction-and-coordination-storage.md) 引用消歧 |
| [`112-runtime-module-and-loading-boundaries.md`](./112-runtime-module-and-loading-boundaries.md) | 2026-10-28 | 2026-11-01 | 关联 ADR 117 实施边界 |
| [`113-checkpoint-content-addressed-storage-and-retention.md`](./113-checkpoint-content-addressed-storage-and-retention.md) | 2026-10-29 | 2026-11-15 | 跨 ADR 对齐：将拟议特性门槛从 `6` 迁至 `> 11` 未占用代次，并明确引用 [ADR 104-progressive](104-progressive-interaction-and-coordination-storage.md)；全文仍为 Proposed |
| [`114-reply-citation-resolution-and-open.md`](./114-reply-citation-resolution-and-open.md) | 2026-10-30 | 2026-12-01 | 按 [ADR 108-bot](108-bot-reply-document-preview.md) 修订根外路径定位、`scope_denied` 的二次确认和硬拒绝语义，以及 Desktop 验收条款 |
| [`115-input-prediction-and-draft-boundary.md`](./115-input-prediction-and-draft-boundary.md) | 2026-10-31 | 2026-11-15 | 跨 ADR 对齐：`input_prediction` 账本分拆为 `usage/input-prediction.jsonl` 并收口单开关契约 |
| [`116-session-control-and-resource-settlement.md`](./116-session-control-and-resource-settlement.md) | 2026-11-01 | 2026-11-15 | 标注 ADR 126 / 127 已接受，对 §6.1–§6.3 / §12 的部分取代；2026-11-08 曾确认 ADR 124 可见性修订不改释放条件 |
| [`117-intent-driven-coordination-and-goal-closure.md`](./117-intent-driven-coordination-and-goal-closure.md) | 2026-11-01 | 2026-11-15 | 补充 ADR 82 持久目标作为合法委派来源，以及与 ADR 120 / 126 / 127 对 §14–§15 资源等待契约的对齐 |
| [`118-openui-interactive-results-and-runtime-boundaries.md`](./118-openui-interactive-results-and-runtime-boundaries.md) | 2026-11-02 | 2026-11-05 | 2026-11-05 用户接受 IUI-00—04 首期范围并纳入 RC36 集成与发布验证 |
| [`119-user-stop-cognition-admission-and-settlement.md`](./119-user-stop-cognition-admission-and-settlement.md) | 2026-11-03 | 2026-11-15 | 跨 ADR 对齐：标明 §6.3 `FollowUp.handling` 与 §12 门禁 `10` 已被 [ADR 120](120-runtime-facts-disposition-and-resource-wait.md) / [ADR 124](124-legacy-stop-obligation-controlled-resolution.md) 事实取代；本文仍为 Proposed |
| [`120-runtime-facts-disposition-and-resource-wait.md`](./120-runtime-facts-disposition-and-resource-wait.md) | 2026-11-03 | 2026-11-08 | 文末确认 ADR 124 的退役索引不对用户开放，且不改变本文的停止确认归属 |
| [`121-desktop-session-windowing-contract.md`](./121-desktop-session-windowing-contract.md) | 2026-11-05 | 2026-11-15 | 跨 ADR 对齐：准确区分 `BotSqliteAdapter` 消费 [ADR 104-progressive](104-progressive-interaction-and-coordination-storage.md) 交互 SQLite 读模型与 `store.appendMessage` JSONL 持久真源 |
| [`123-main-bot-unnoticed-memory.md`](./123-main-bot-unnoticed-memory.md) | 2026-11-06 | 2026-11-29 | 跨 ADR 对齐：更名为「无感上下文整理（情节压缩）」，增补 `L7_CONTINUITY` 与 [ADR 81](81-project-agent-memory-system.md) 预算仲裁、复用 [ADR 104-progressive](104-progressive-interaction-and-coordination-storage.md) SQLite/FTS 及非阻塞回读约束；本文仍为 Proposed。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 澄清单会话情节与长期记忆的独立配额、派生语料及准入，本文维持 Proposed。 |
| [`124-legacy-stop-obligation-controlled-resolution.md`](./124-legacy-stop-obligation-controlled-resolution.md) | 2026-11-07 | 2026-12-07 | 页头改为 Partially Superseded by ADR 126 / 127。划掉不放开目录、不新增释放工具、仅 `user_panel` 的现在时条款。无活句柄且无未知调用的死占用由宿主自收口。不展示「待核实」、不把未知写成成功仍然保留。 |
| [`125-resource-window-directory-tabs.md`](./125-resource-window-directory-tabs.md) | 2026-11-09 | 2026-11-15 | 跨 ADR 对齐：在被替代条款补入 [ADR 109](109-resource-reference-preview-and-artifact-collaboration.md)，并显式保留 [ADR 118](118-openui-interactive-results-and-runtime-boundaries.md) `interactive` 标签与 §17.4 布局兼容 |
| [`126-execution-resource-claim-closure-and-unknown-retention.md`](./126-execution-resource-claim-closure-and-unknown-retention.md) | 2026-11-09 | 2026-12-07 | 2026-12-07 主人裁定：无活句柄且 `unknownCalls` 为空的 legacy / unproven 死占用由宿主自收口；`unknownCalls` 非空或无法排除活句柄时受控闭包，Item #221 只作该兜底入口。不把 PR #580 写成已发布。 |
| [`127-unknown-outcome-reconciliation-and-delegated-resolution.md`](./127-unknown-outcome-reconciliation-and-delegated-resolution.md) | 2026-11-09 | 2026-12-07 | `user_panel` 收窄为含未知副作用或活句柄风险的 `ask` 档，不再是全部 legacy Claim 的默认门。`auto` 重放仍禁止。 |
| [`128-local-runtime-isolation-and-bounded-query-contract.md`](./128-local-runtime-isolation-and-bounded-query-contract.md) | 2026-11-11 | 2026-11-16 | 按 ADR 129 / 133 移除 CLI / TUI Bun sidecar 与 TS 侧全量内核重写，收窄到 Desktop 隔离和有界查询；仍为 Proposed。 |
| [`129-native-rust-cli-and-ratatui.md`](./129-native-rust-cli-and-ratatui.md) | 2026-11-14 | 2026-11-29 | 登记 §2.6 已由终局 ADR 133 定案；原生 CLI 接受日期为 2026-11-14。 |
| [`131-native-cli-contract-storage-and-recovery.md`](./131-native-cli-contract-storage-and-recovery.md) | 2026-11-14 | 2026-12-03 | 迁移记录更新至 2026-11-19；标明 ADR 136 已退役渠道的历史范围。 11-29 补充 Desktop 模型配置快照读取与死进程锁恢复。12-03 增补会话与 Page 可恢复目录锁 v2，其余无自愈能力的多文件事务继续保留崩溃围栏。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 将 §4–§7 的单根写者所有权及切换/恢复法用于 Bot 记忆档案，旧版走隔离兼容导出，会话 Store 沿原契约。 |
| [`132-mcp-vault-and-native-oauth.md`](./132-mcp-vault-and-native-oauth.md) | 2026-11-16 | 2026-11-16 | 新增 MCP Vault v2 与原生 OAuth；同日补受管刷新、网络策略、当前 TS 发送者所有权和迁移兼容。 |
| [`133-unified-rust-core-and-desktop-bridge.md`](./133-unified-rust-core-and-desktop-bridge.md) | 2026-11-22 | 2026-11-29 | 标记 Superseded，由现行 ADR 133 取代，保留 Classic 先行 C0–C4d 桥接历史。 |
| [`133-unified-rust-core-and-dual-host-architecture.md`](./133-unified-rust-core-and-dual-host-architecture.md) | 2026-11-16 | 2026-12-07 | Hook 审计改为写入所属会话或 Plan/Matter 短诊断收据，不恢复全局 Evidence 账本。整篇仍为 Accepted。记录 C0–C4d 桥接文档的取代关系、RC46 落地基线与 JS/TS Runtime SDK 退役。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 细化唯一 Rust Core 对 Bot 记忆的策略、写入及迁移所有权，Desktop 和 CLI/TUI 消费同一类型化投影。按 [ADR 85 修订](./85-project-agent-hosts-inputs-and-surfaces.md#2026-12-01-退役快速会话)移除 Quick Chat 窗口职责。 |
| [`134-sidebar-tasks-fullwidth-workspace-and-composer-touchbar.md`](./134-sidebar-tasks-fullwidth-workspace-and-composer-touchbar.md) | 2026-11-23 | 2026-12-07 | 新增已接受的侧栏任务层级、全宽任务工作台与输入框 Touch Bar 契约。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 细化 Bot 详情的「记忆」标签四区治理与定位，任务工作台和 Touch Bar 沿原契约。。2026-12-05 [Item #183](./134-sidebar-tasks-fullwidth-workspace-and-composer-touchbar.md#2026-12-05--rc52-桌面窗口轨与快捷键item-183) 细化 Desktop 折叠顶轨、窗口键位真源和发送偏好。2026-12-07 [Item #228 方案 B](./134-sidebar-tasks-fullwidth-workspace-and-composer-touchbar.md#item-228-plan-b-2026-12-07) 退役主对话输入框上方旧汇总条，活跃任务与统一历史归右侧工作现场。代码与发布验收另记。 |
| [`135-editorial-cat-avatars-inline-worker-stream-and-pluggable-cli-executors.md`](./135-editorial-cat-avatars-inline-worker-stream-and-pluggable-cli-executors.md) | 2026-11-25 | 2026-12-07 | 新增已接受的绘本猫形象、侧栏与内联任务流，以及后续多 CLI 执行器边界。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 补充 §3 的 Bot 详情记忆入口和回复定位。§4 外部 CLI 快照交接保持独立决策，ADR 140 只覆盖原生 Worker。 §2.1 同步已合入的方案 A 探头猫及旧档兼容。[ADR 144](./144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md) 补充 §4.2 的目标绑定及执行准入。 [ADR 152](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md)。§4 的独立核验引用改用会话与 Plan/Matter 的宿主结算记录。2026-12-07 [Item #228 方案 B](./135-editorial-cat-avatars-inline-worker-stream-and-pluggable-cli-executors.md#item-228-plan-b-2026-12-07) 退役输入框上方汇总条。代码与发布验收另记。 |
| [`136-retire-qoder-cli-provider-and-gemini-oauth.md`](./136-retire-qoder-cli-provider-and-gemini-oauth.md) | 2026-11-25 | 2026-11-25 | 新增已接受的 Qoder 本机 CLI 与 Gemini OAuth / Code Assist 退役，保留 Skills「Qoder 市场」与普通 Gemini API Key。[ADR 142](./142-channel-local-monthly-spend-budget-and-isolated-sync.md) 仅以隔离的用户浏览会话校准后者的本地支出，不恢复模型 OAuth / Code Assist。 |
| [`137-web-research-verifier-floor-and-preparation-recovery.md`](./137-web-research-verifier-floor-and-preparation-recovery.md) | 2026-11-25 | 2026-11-25 | 新增已接受的联网只读核验下限及准备失败回执，原文记录推送候选和合并后复验。 |
| [`138-project-bot-unified-scheduling-followup-and-natural-reply.md`](./138-project-bot-unified-scheduling-followup-and-natural-reply.md) | 2026-11-26 | 2026-12-02 | 新增已接受的自然回复与静默、整包唤醒、同 Worker 续作、单源终态及失败暂挂。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 补充 D3 续作撤销复核、D4 终态与验证交付只读消费、D5 稳定记忆前缀与请求复核，保留唯一终态发射者、自然回复与 Failure Hold。[ADR 141](./141-bot-matter-brief-work-panel-and-thread-architecture.md) 承接有界唤醒及自然回复，在同 Bot 内按 Matter 目标路由。Item #108 按目标线程隔离失败暂挂。 |
| [`139-worker-inference-resilience-and-usage-recovery.md`](./139-worker-inference-resilience-and-usage-recovery.md) | 2026-11-26 | 2026-11-29 | 项目主人审定转为 Accepted，授权 Wave 2 A 级实施。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 细化 D2 单步重试、D3 原地恢复的发送前记忆准入，保留模型冻结、尝试预算和副作用重放屏障。 |
| [`140-bot-layered-readable-memory-and-long-term-governance.md`](./140-bot-layered-readable-memory-and-long-term-governance.md) | 2026-11-29 | 2026-12-04 | 项目主人正式接受 D1–D5。同日补充裁决采用 Markdown 真源、稳定 L7 前缀与尾区渐进披露、先读后写、单项目 L4 准入及原生 Worker 撤销，并同步 [关联契约](./140-bot-layered-readable-memory-and-long-term-governance.md#53-关联契约与同步修订范围)。补充[产品形态与交互体验规范](../specifications/adr-140-memory-experience-and-interaction.md)与跨会话偏好显式确认。实施、迁移和发布另记。 [v3 D6–D9](./140-bot-layered-readable-memory-and-long-term-governance.md#6-memory-20-架构演进契约) 修订四域、捕获准入、分池混合检索与六主体治理，新增 G11–G13，从 rc.51 起分期实施。 |
| [`141-bot-matter-brief-work-panel-and-thread-architecture.md`](./141-bot-matter-brief-work-panel-and-thread-architecture.md) | 2026-11-30 | 2026-12-07 | 项目主人接受 D1–D6。Matter 采用 Rust 事务单源，主聊天与事项共享稳定前缀，独立线程沿原调度、原生决定回执和证据路径。记忆准入与擦除承接 ADR 140 v2。Phase 2A/2B 已合入开发线。Item #99 在现有 Core 契约下增加 TUI 决策与独立评论，发布验收另记。[ADR 144](./144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md) 对齐 D3 和 Phase 3 的并发准入。 [ADR 147](./147-unified-matter-dossier-default-intake-and-verified-closure.md) 衔接范围见原文增补。2026-12-07 [Item #230](./141-bot-matter-brief-work-panel-and-thread-architecture.md#item-230-honest-states-2026-12-07)（`e3528`）确立列表与详情同源的 `MatterDisplayState`，`create_matter` 对同项目同目标活跃任务书去重，并允许主 Bot 在四项安全前置下有界取消未启动零 Run 空重复草稿。已启动 Run 或含外部状态的任务书仍维持用户取消边界。设计已批准并启动施工，代码与发布验收另记。 |
| [`142-channel-local-monthly-spend-budget-and-isolated-sync.md`](./142-channel-local-monthly-spend-budget-and-isolated-sync.md) | 2026-11-30 | 2026-11-30 | 项目主人接受 D1–D6。沿 ADR 25 / 133 补齐 Rust 生产计费与有界月度查询，复用普通 Gemini API Key，在 ADR 136 退役边界外用隔离页面或手动校准。下一 RC 验收另记。 |
| [`143-worker-parent-autonomous-escalation-and-coordination.md`](./143-worker-parent-autonomous-escalation-and-coordination.md) | 2026-11-30 | 2026-12-03 | Accepted。项目主人正式接受 D1–D7，确立双通道协同、同一请求原子升级、用户决定回灌、独立熔断与三端同源记录。当前 RC.47 发版完成后按 Phase 1–3 实施，验收另记。 [ADR 147](./147-unified-matter-dossier-default-intake-and-verified-closure.md) 衔接范围见原文增补。 |
| [`144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md`](./144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md) | 2026-12-02 | 2026-12-07 | Accepted。Item #120 `e1586` 接受 D1–D5，分两期实施，发布验收另记。 [ADR 147](./147-unified-matter-dossier-default-intake-and-verified-closure.md) 衔接范围见原文增补。 [ADR 152](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md)。更新后续立项编号。 Item #229 `e3513` 将聊天输入框底栏收口为两段式「工作树与基线」，默认起点基线优先供自动开托管 Worktree 采纳，且不改动主工作区当前分支。设计已批准并启动施工，代码与发布验收另记。 |
| [`145-main-bot-full-tool-parity-and-autonomous-delegation.md`](./145-main-bot-full-tool-parity-and-autonomous-delegation.md) | 2026-12-02 | 2026-12-07 | 浏览器投影准入改按 ADR 149。未配对旧远程网页不能批准；已配对原生移动端按 ADR 155。Accepted。Item #127 `e1621` 接受 D1–D6，Peer-Agent 分三期实施，运行证据与发布另记。 [ADR 147](./147-unified-matter-dossier-default-intake-and-verified-closure.md) 衔接范围见原文增补。 [ADR 149](149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md) 承接D1/D3/D5 的 Browser 例外。 [ADR 152](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md)。D1 的直接工具结算改用会话与 Plan/Matter 的宿主记录。 |
| [`146-builtin-global-peer-bot-and-cross-project-concierge.md`](./146-builtin-global-peer-bot-and-cross-project-concierge.md) | 2026-12-03 | 2026-12-04 | Accepted。Item #138 `e1906` 正式接受内置全局 Bot 四项产品决定。配套 [Frost v2 与 Native TUI 2.0 设计](../../design/product/peer-global-bot-design.md)。实施和验收按 D8 登记。 [ADR 147](./147-unified-matter-dossier-default-intake-and-verified-closure.md) 衔接范围见原文增补。 [ADR 149](149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md) 承接浏览器准入与证据。 ADR 140 v3 对齐：全局 Peer 汇总跨项目候选并管理通用工作背景。 |
| [`147-unified-matter-dossier-default-intake-and-verified-closure.md`](./147-unified-matter-dossier-default-intake-and-verified-closure.md) | 2026-12-03 | 2026-12-07 | Accepted。Item #148 `e2040` 批准任务手册默认立单、有据关闭、统一因果活动、所有入口同源、交付物胶囊及 Native 同源输入。配套 [Frost v2 与 Native TUI 2.0 设计](../../design/product/peer-matter-dossier-2-0-design.md)。 [ADR 149](149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md) 承接浏览器准入与证据。2026-12-07 [Item #228 方案 B](./147-unified-matter-dossier-default-intake-and-verified-closure.md#item-228-plan-b-2026-12-07) 退役主对话顶栏横向任务书条，右侧工作现场为唯一可见总账。2026-12-07 [Item #230](./147-unified-matter-dossier-default-intake-and-verified-closure.md#item-230-honest-states-2026-12-07)（`e3528`）确立列表与详情同源的 `MatterDisplayState`，`create_matter` 对同项目同目标活跃任务书去重，并允许主 Bot 在四项安全前置下有界取消未启动零 Run 空重复草稿。已启动 Run 或含外部状态的任务书仍维持用户取消边界。设计已批准并启动施工，代码与发布验收另记。 |
| [`148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md`](./148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md) | 2026-12-03 | 2026-12-07 | Accepted。Item #150 `e2073` 批准 D1–D8；[Desktop / Native TUI 2.0 设计](../../design/product/peer-persistent-workspace-2-0-design.md)。ADR 147 的项目 Core 前驱，Desktop 与 Native 分别合批，G01–G14 与原 12 门共同约束 rc.51。 [ADR 149](149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md) 承接D4/D7 持久规则资格。 ADR 140 v3 对齐：群共识显式定向，群与 Routine 来源拒绝静默采集。2026-12-07 [Item #228 方案 B](./148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md#item-228-plan-b-2026-12-07) 确认工作现场为任务书、产出、自动化与统一历史的唯一总账，收起态仅用中性数字徽标。2026-12-07 [Item #230](./148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md#item-230-unified-panel-2026-12-07)（`e3528`）让右侧工作现场总览与任务书详情共享同一纯白/黑曜石浮卡、去框顶栏与同源 Composer。宽度过渡 240ms，层级 slide + fade 220ms，曲线 `cubic-bezier(0.2, 0.8, 0.2, 1)`，并尊重 `prefers-reduced-motion`。设计已批准并启动施工，代码与发布验收另记。 |
| [ADR 149](149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md) | 2026-12-03 | 2026-12-05 | Item #154 e2143 接受 D1–D8，rc.51 分期实施，M01–M11 与 P01–P08 的候选回执另记。Item #160 补充 `managed_isolated` 认证回环出站代理与防 DNS Rebinding 边界。Phase 1–3 细化 B13/B14、Gemini 签名续发、Classic 主体与网页交付、命名 Profile 归属及 TUI/Daemon 宿主。 [ADR 152](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md)。更新后续立项编号，视觉核对直接读取宿主截图时效回执。 |
| [`150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md`](./150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md) | 2026-12-03 | 2026-12-07 | D1、R01–R06 修订 Harness 准入，宿主结算记录承接产物核验。 Item #188 `e2889` 批准 `v0.1.0-rc.53` 的 Unix 实用收容、Codex CLI 直聊审批桥与沙箱准入。 [D1/D2 修订](150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md#2026-12-06--unix-实用收容准入与-codex-cli-直聊执行边界)。 Item #218 对齐新对话默认、会话锁定及显式交接，取代 D3 单轮覆盖。 |
| [`151-inter-bot-mail-targeted-broadcast-and-host-resource-lease.md`](./151-inter-bot-mail-targeted-broadcast-and-host-resource-lease.md) | 2026-12-04 | 2026-12-05 | §3、§5 的总线产物校验下沉，补充全局 Peer 观察衔接。 |
| [`152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md`](./152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md) | 2026-12-05 | 2026-12-07 | D2 护栏 4 对齐 2026-12-07：无活句柄且无未知调用的死占用由宿主自收口。Accepted。Item #181（`e2738`，方案 B）与 Item #182（`e2745`）；rc.52 运行时瘦身、进展驱动执行与 Bot 自治。 |
| [ADR 154](154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md) | 2026-12-06 | 2026-12-08 | Accepted。Item #191 `e2906` 批准 D1–D6（M1–M3），承接 [ADR 150](150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md) 的平权多 Runtime 演进，rc.53 起实施五道真包防线。 Item #218 方案 B 冻结线程及 Run、显式交接新线程，并登记 P0 探针修复。 Item #263 修订随包目录组成与接入向导。 |
| [ADR 155](155-native-mobile-apps-shared-rust-client-core-and-zero-trust-multi-host-remote.md) | 2026-12-06 | 2026-12-07 | Accepted。Item #191 `e2906` 批准 D1–D5（M4–M5），依赖 [ADR 148](148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md) / [ADR 153](153-unified-model-pricing-catalog-and-ledger.md) / [ADR 154](154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md)，登记原生双端、共享 Rust 内核、零信任多宿主机及双端真机验收。 Item #218 对齐原生新对话选引擎与 Core 显式交接回执。 Item #194 Wave B2.5 细化 D3 宿主分发、审批修订、游标恢复与推送边界。 |
| [ADR 156](156-os-level-execution-sandbox-and-deterministic-hooks.md) | 2026-12-06 | 2026-12-06 | Accepted。Item #158 `e3247` 批准纳入 rc.54。收窄 ADR 144 D3 未经硬隔离的受管 Shell 准入，细化 ADR 150 D2/D7 与 ADR 154 D2/D5 的外部 CLI 沙箱及 Claude 命令门，沿 ADR 140 治理 Hook 来源。 |
| [ADR 157](157-computer-use-hybrid-cua-driver-and-peer-control-plane.md) | 2026-12-06 | 2026-12-06 | Item #155 接受混合架构及 rc.54 排期。登记 MIT 驱动与 Peer 控制面、Browser 优先路由、前台租约、停滞和双主题验收。实现及发布另验。 |
| [ADR 158](158-conversation-rendering-2-0-inline-sandbox-html-and-100x-streaming.md) | 2026-12-07 | 2026-12-07 | Item #236 审计 `213953a46` 后，主人接受四层会话渲染、内联沙箱红线与五刀流式提速。扩展 ADR 134 / 135 / 147 / 148，不废除右侧全宽画布，不把审批卡放入 HTML 沙箱。Phase 1/2/3 实现与发版验收未完成。 |

## 过时引用

2026-11-29 复查架构和规范文档的 ADR 状态引用。下列两处已核实，未发现仍待更正的同类状态引用。

| 位置 | 复核结果 |
| --- | --- |
| [双宿主治理的关联文档](../architecture/22-tui-desktop-shared-runtime-and-host-governance.md#关联文档) | 已不再将 [ADR 65](./65-cli-headless-exec.md) 写成 Proposed，链接指向 Accepted 原文（P0 已落地）。 |
| [任务生命周期与验收流转](../architecture/task-lifecycle-and-acceptance-flow.md) | 将 [ADR 80](./80-project-agent-delegation-model.md) 决策 8 的过时 Proposed 标注更新为 2026-09-26 Accepted。 |

## 目录

「创建」「最后更新」按 ADR 页头登记。页头未单独给出日期时记作 `—`。「读取」列保留页头状态及跨 ADR 边界提示，实施和验收见原文。

### 0001 凭据

| 编号 | 文件 | 创建 | 最后更新 | 读取 |
|---|---|---|---|---|
| 0001 | [ADR 0001：跨平台凭证 Vault 与统一 Helper](./0001-cross-platform-credential-vault.md) | 2026-07-15 | 2026-11-16 | Accepted（跨宿主 fail-closed Vault；MCP 扩展见 ADR 132） |

### 15–18 早期能力草案

| 编号 | 文件 | 创建 | 最后更新 | 读取 |
|---|---|---|---|---|
| 15 | [Plugin / Skill / MCP 能力体系设计](./15-plugin-skill-mcp-system.md) | 2026-05-20 | 2026-11-15 | 设计草案（局部作废：云端 Skill / wildcard `allow` / `<userData>` 路径已被 16/49/58/74/85/92/101 取代） |
| 16 | [Peer Agent Runtime 调用生命周期](./16-skill-call-lifecycle.md) | — | 2026-11-15 | 部分作废（本地能力链与 `scope.cwd` 有效；「宙斯 / Cloud CEO Gateway」已作废） |
| 17 | [Local Context Compaction 机制设计](./17-local-context-compaction.md) | 2026-06-08 | 2026-11-15 | 设计草案（`0.75/0.95` 与 `user` 交接块已被 ADR 55 / 56 / 57 与 Architecture 19 取代） |
| 18 | [Claude Code 风格文件编辑机制计划](./18-claude-code-style-file-edit-plan.md) | 2026-06-09 | 2026-11-15 | 历史计划草案（§1–§12 已并入 ADR 51；§13 已独立为 ADR 29） |

### 21–79 宿主、工具、浏览器与发布

| 编号 | 文件 | 创建 | 最后更新 | 读取 |
|---|---|---|---|---|
| 21 | [ADR 21 — 跨重启的任务续传（Pending Task Resume，会话锚定版）](./21-pending-task-resume.md) | — | 2026-11-15 | Accepted（适用经典单会话 `/restart`；Project Agent 由 ADR 88 / 104-progressive / 111 承接） |
| 22 | [ADR 22 — HMR/重载后的流式重连(Stream Reattach on Reload)](./22-stream-reattach-on-reload.md) | — | 2026-11-15 | Accepted（隐藏思考回传渲染层与单活跃流前提已被 ADR 85 / 87 / 121 部分取代） |
| 24 | [Provider Cache And Empty Response Guard](./24-provider-cache-and-empty-response-guard.md) | — | 2026-11-15 | Accepted（2026-06-11 本机落地，后续修正治理基线路径） |
| 25 | [Runtime Usage Ledger](./25-runtime-usage-ledger.md) | 2026-06-25 | 2026-12-03 | Accepted（`requests.jsonl` 与 ADR 115 `input_prediction` 账本物理隔离）。[ADR 142](./142-channel-local-monthly-spend-budget-and-isolated-sync.md) 沿原幂等写口补齐生产计费。 [ADR 150](150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md) D4 承接 JSONL 与恢复。 |
| 26 | [ADR 26 — Agent Loop Termination Semantics](./26-agent-loop-termination.md) | — | 2026-11-15 | Accepted（2026-06-12 本机接受；单回合模型循环无上限，Project Agent 自主协调另受 ADR 88 / 95 / 96 / 103 / 117 约束） |
| 27 | [ADR 27 — 工作区切换与跨工作区运行可见性(Workspace Switch & Cross-Workspace Running)](./27-workspace-switch-and-cross-workspace-running.md) | — | 2026-11-15 | Accepted（跨项目并发投影与侧栏可见性已由 ADR 80 / 84 / 85 扩展承接） |
| 28 | [28. OpenAI Subscription OAuth (ChatGPT Login)](./28-openai-subscription-oauth.md) | — | 2026-11-29 | Accepted（原生内置订阅目录、账号入口与 `oauth_chatgpt` 渠道独占；退役范围见 ADR 136） |
| 29 | [29. 工具调用参数流式进度（Tool Arg Progress Streaming）](./29-tool-arg-progress-streaming.md) | — | — | Accepted |
| 30 | [30. Provider Recovery Broker](./30-provider-recovery-broker.md) | 2026-06-15 | 2026-11-15 | Accepted（第一层同模型退避重试；区分 ADR 83 档位切换与 ADR 99 主 Bot 重基；标注外部 KXT 引用） |
| 31 | [31. MCP 连接管理与设置入口](./31-mcp-connection-management.md) | — | 2026-11-15 | Accepted（2026-06-15 本机接受；Desktop 与 CLI/TUI 共用本地 `mcp-registry`，凭据强制走 ADR 0001 Vault） |
| 32 | [ADR 32: MCP Authentication and Credential Injection](./32-mcp-authentication.md) | 2026-06-16 | 2026-11-16 | Accepted（合入 `oauth2`，废止 `file-fallback`；ADR 132 规范 Vault v2 新写入与旧凭据迁移） |
| 33 | [Per-Message Turn Duration Persistence](./33-per-message-turn-duration.md) | — | 2026-11-15 | Accepted（2026-06-17 本机实施；活跃对话与 Project Bot 主链中 `replace-messages` 由增量 `append` 取代） |
| 34 | [Conversation Delete Cascades to Goal Plans](./34-conversation-delete-goal-plan-cascade.md) | 2026-06-18 | 2026-11-15 | Accepted（硬删除收窄至经典空闲对话；0.1.0 须遵守资源锁与 unknown 义务约束） |
| 35 | [Mode-Scoped Tool Projection](./35-mode-scoped-tool-projection.md) | — | 2026-12-07 | Partially Superseded by ADR 145。主 Bot 工具投影按 ADR 145 D1；只读 Explorer / Verifier 保留只读白名单。2026-06-18 本机实现记录保留为历史。 |
| 36 | [36. MCP 工具卡标题透传（MCP Tool Card Title Passthrough）](./36-mcp-tool-card-title-passthrough.md) | — | — | Accepted |
| 37 | [37. Provider Channel 与 Wire 协议分离](./37-provider-channel-and-wire-protocol-separation.md) | 2026-06-18 | 2026-11-15 | Accepted（`effort` 统一为 `off \| low \| medium \| high \| xhigh \| max`，与 ADR 48-provider / 83 联动裁剪） |
| 38 | [38. Web Search / Fetch Provider（联网搜索与读链接能力）](./38-web-search-fetch-provider.md) | 2026-06-20 | 2026-12-03 | Phase 1 Accepted / Shipped，Phase 2 Proposed（`web_fetch` 已跨宿主落地，`web_search` 为提案） [ADR 149](149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md) 承接动态网页独立准入，沿用静态 HTTP。 |
| 39 | [39. 应用更新下载交互改造（非模态后台下载）](./39-updater-download-ux.md) | 2026-06-25 | 2026-12-02 | Accepted（Item #110 更新后台下载遥测；签名公证见 ADR 0001 §5 / ADR 48-cli；渠道升级见 ADR 61） |
| 40 | [40. 内嵌浏览器 + Agent 操控（webview 载体 + webContents 直控桥）](./40-embedded-browser-and-agent-control.md) | 2026-06-25 | 2026-12-07 | Partially Superseded by ADR 149。执行与默认路由以 Rust 受限 CDP 为准；固定 L2 Playwright 只保留为历史。 |
| 41 | [ADR 41：将现有「Goal 模式」正名为「Plan 模式」](./41-rename-goal-mode-to-plan-mode.md) | 2026-06-30 | 2026-11-15 | 部分修订（Superseded in part）。保留 `plan` wire，Runner 独占与 §5 选型表由 B2-b 取代。 |
| 42 | [ADR 42：上下文计数口径分离（显示口径 vs 压缩触发口径）](./42-context-display-vs-trigger-accounting.md) | 2026-06-30 | 2026-11-15 | Superseded（整体契约已被 ADR 52 与现行 ADR 56 取代） |
| 43 | [会话运行时状态按 conversationId 分桶（消灭跨会话串内容）](./43-conversation-runtime-state-bucketing.md) | 2026-07-01 | 2026-11-15 | Accepted（分桶与跨流路由原则已向 ADR 87 与 ADR 121 演进） |
| 44 | [44. 全局动效体系：自建语义基元 + 激进收敛（不引第三方库）](./44-motion-system-consolidation.md) | 2026-07-01 | 2026-07-01 | 本机已实现（2026-07-01；Token、语义基元及 JS 动效编排） |
| 45 | [45. MCP OAuth 配置交互简化：探测即自动配置 + 回调地址只读 + 授权端点自动发现](./45-mcp-oauth-config-ux-simplification.md) | 2026-07-01 | 2026-11-15 | Accepted（对齐跨宿主 OAuth 安全边界与 ADR 0001 / ADR 32） |
| 46 | [46. 会话绑定的 Workbench 与多标签浏览器](./46-conversation-bound-browser-tabs.md) | 2026-07-15 | 2026-12-07 | Partially Superseded by ADR 149。会话绑定保留；旧浏览器标签不再是唯一目标身份。目标身份与执行面见 [ADR 149](149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md)。 |
| 47 | [47. Workbench 多资源标签模型](./47-workbench-multi-resource-tabs.md) | 2026-07-15 | 2026-11-15 | Accepted（决策一第 4 条在资源窗口范围被 ADR 125 取代；兼容 ADR 118 `interactive` 与 ADR 109） |
| 48 | [CLI First-Class Release（CLI 与 Desktop 同仓一等发布）](./48-cli-first-class-release.md) | 2026-07-20 | 2026-11-16 | Accepted（阶段一与 npm 安装面已落地；Cargo 实现与双宿主见 ADR 129 / 133，显式更新见 ADR 108-cli） |
| 48 | [48. 渠道无关的模型选项与渠道投影](./48-provider-model-options.md) | 2026-07-17 | 2026-11-29 | Accepted（渠道模型选项、原生标量等价；Qoder 本机 CLI 与 Gemini OAuth / Code Assist 由 ADR 136 退役） |
| 49 | [49. 取消路径硬沙箱（允许跨工作区读写）](./49-cancel-path-hard-sandbox.md) | 2026-07-21 | 2026-11-15 | Accepted（跨工作区边界已被 ADR 90 / 92 / 101 / 106 部分取代） |
| 50 | [50. CLI 系统代理回退（macOS）](./50-cli-system-proxy-fallback.md) | 2026-07-22 | 2026-11-16 | Accepted（旧 TS 实现已落地；原生迁移实施复核与候选验收另记） |
| 51 | [Unified Desktop and CLI File Tools（桌面端与 CLI 文件工具统一）](./51-unified-desktop-cli-file-tools.md) | 2026-07-22 | 2026-07-23 | Accepted（吸收 ADR 18 §1–§12） |
| 52 | [ADR 52：统一下一次请求上下文统计](./52-unified-next-request-context-accounting.md) | 2026-07-23 | 2026-07-25 | Superseded in part（本地估算权威由 ADR 56 取代，最终投影等继续有效） |
| 53 | [Tool Call Duration Accounting](./53-tool-call-duration-accounting.md) | 2026-07-23 | 2026-07-23 | 本机已实现（2026-07-23；记录工具调用时长） |
| 54 | [ADR 54：开放 Runtime 公开包与发布策略](./54-open-runtime-public-packages-and-release-policy.md) | 2026-07-24 | 2026-11-16 | Accepted（部分被取代并触发退场，ADR 133 方案 B：`runtime-core`/`runtime-sdk` 于 `1.0.0` 前退出 npm，不留 JS 薄壳；`protocol`/`cli` 长期公开） |
| 55 | [ADR 55：Desktop 与 TUI 统一 System Context Assembler](./55-shared-system-context-assembler.md) | 2026-07-25 | 2026-11-29 | Accepted。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 记忆数据来源与实际装配指纹 |
| 56 | [ADR 56：Provider 实测优先的精确上下文记账](./56-provider-observed-context-accounting.md) | 2026-07-25 | 2026-11-29 | Accepted（实测优先上下文权威；明确 ADR 115 `input_prediction` 估算迁出 `requests.jsonl`）。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) L7 配额与 canonical 请求重算 |
| 57 | [ADR 57：Desktop 与 TUI 统一 Canonical Conversation History Projector](./57-canonical-conversation-history-projector.md) | 2026-07-25 | 2026-12-01 | Accepted（登记 ADR 97 / 104-progressive 两条窄例外及 `_compaction` 冷重载不变量）。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 记忆撤销后的请求投影。[ADR 85 修订](./85-project-agent-hosts-inputs-and-surfaces.md#2026-12-01-退役快速会话)退役 Quick Chat 的兼容 Adapter。 |
| 58 | [本地 Skill 范围与工作空间挂载](./58-local-skill-scope-and-workspace-mounting.md) | 2026-07-27 | 2026-11-27 | Accepted（本地发现、挂载、同名覆盖与 Bot 技能安装；2026-11-27 统一目标与逐目标批量回执） |
| 59 | [Appshots 能力边界与 Evidence 链](./59-appshots-capability-boundary.md) | 2026-07-30 | 2026-11-15 | Accepted（P0a 边界保留） |
| 59 | [59. Browser 面板主动打开与可见工作现场闭环](./59-browser-panel-reveal-capability.md) | 2026-08-03 | 2026-12-07 | Partially Superseded by ADR 149。旧 `<webview>` reveal 与可见回执只保留历史；显式 reveal 与可见回执以 [ADR 149](149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md) 为准。 |
| 60 | [Quick Chat 独立 Popover 窗](./60-quick-chat-independent-popover-window.md) | 2026-07-30 | 2026-12-01 | Superseded（[ADR 85 修订](./85-project-agent-hosts-inputs-and-surfaces.md#2026-12-01-退役快速会话)退役 Quick Chat 独立 Popover；保留历史设计） |
| 61 | [61. beta→stable 通道自动毕业决策](./61-beta-to-stable-channel-graduation.md) | 2026-08-03 | 2026-11-15 | Accepted（`auto` 毕业扩展至 `-alpha` / `-beta` / `-rc` 全预发布通道，对齐 ADR 54 / 108-cli） |
| 62 | [62. Automation Runtime 与持久化边界](./62-automation-runtime-boundary.md) | 2026-08-04 | 2026-12-07 | Partially Superseded by ADR 148 D7 / ADR 152 D3。Daemon 单写 Routine；Electron 主进程只读消费投影。权限与结算仍走主链。 |
| 63 | [63. 用户产物与 Evidence 边界](./63-user-artifact-evidence-boundary.md) | 2026-08-16 | 2026-12-07 | Partially Superseded by ADR 152 D1。运行链改为会话与 Plan/Matter 宿主结算。UserArtifact 仍不由模型自述产生。 |
| 64 | [64. Workbench 源码预览先复用 highlight.js，不上 Monaco](./64-workbench-source-highlight-without-monaco.md) | 2026-08-17 | 2026-11-15 | Accepted（按帧全树高亮由 ADR 121 延迟高亮取代；只读前提对 ADR 109 R9/R10 放宽） |
| 65 | [65. CLI 无头发起（`peer exec`）](./65-cli-headless-exec.md) | 2026-08-18 | 2026-11-16 | Accepted（对齐 ADR 129 / 133：底层收敛至 Rust Core，命令/权限/Evidence 契约不变） |
| 66 | [66. 浏览器工具的后台降级执行（Headless Fallback）](./66-browser-headless-fallback-execution.md) | 2026-08-21 | 2026-12-07 | Partially Superseded by ADR 149。决策一至四标为历史，不再授权隐藏窗静默降级或自动替换。 |
| 67 | [67. 任务壳 + 工作台雷达（原型 A）](./67-task-shell-workbench-radar.md) | 2026-08-22 | 2026-11-15 | Superseded in default 0.1 shell（默认 0.1 壳层已切至 ADR 80 / ADR 84；仅作历史对照） |
| 68 | [68. 交付模式契约：direct 与隔离合回统一语义](./68-goal-delivery-mode-contract.md) | 2026-08-26 | 2026-11-15 | Accepted（经典 Goal 基线；Project Bot 下默认直写与无确认合回已由 ADR 80 取代） |
| 69 | [69. 合回分流（Triage）分类器：结构化 verdict 替代布尔判定](./69-handoff-triage-classifier.md) | 2026-08-26 | 2026-11-15 | Accepted（分类诊断保留；Project Bot 下静默 `AUTO_MERGE` 已由 ADR 80 取代） |
| 70 | [70. L1 内嵌浏览器动作面扩展（hover / scroll / key / drag）](./70-l1-browser-action-surface.md) | 2026-09-01 | 2026-12-07 | Partially Superseded by ADR 149。动作面与宿主投影以 Rust 受限 CDP 为准。 |
| 71 | [71. L2 受控外部浏览器（Playwright / CDP）安全模型](./71-l2-playwright-external-browser.md) | 2026-09-01 | 2026-12-07 | Partially Superseded by ADR 149。Playwright 第一刀仅保留历史；持久 Profile 与受控 Attach 以 Rust CDP 为准。 |
| 72 | [72. 网页任务默认入口：L1 内置浏览器（`browser_*`）](./72-l1-default-web-entry.md) | 2026-09-02 | 2026-12-07 | Partially Superseded by ADR 149。默认路由不再是 L1 或固定 L2 Playwright。 |
| 73 | [73. Goal 中断挂起与失败解耦的状态契约](./73-goal-interruption-suspension-vs-failure.md) | 2026-09-03 | 2026-11-15 | Accepted（受委派 WorkSession 技术中断由主 Bot 接管续接；保留 `interrupted` 与取消终态） |
| 74 | [74. 部署面与本机存储策略](./74-deployment-surfaces-and-local-storage.md) | 2026-09-06 | 2026-11-29 | Accepted（对齐 ADR 133：唯一内核终局为 Rust Core；`<dataRoot>` 分层与 Helper v1 不变）。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 本机记忆存储分类 |
| 75 | [75. 远程读取预检：通过不等于获得执行权](./75-remote-read-preflight.md) | 2026-09-26 | 2026-11-15 | 已实现（按 0.0.18 代码补记；关联 ADR 85 决策 8） |
| 76 | [ADR 76：Peer 作为 ACP Agent](./76-peer-acp-agent.md) | 2026-09-08 | 2026-12-03 | Accepted（实施边界已定；与 ADR 48-provider / 83 选项契约一致，打包验收另记） [ADR 150](150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md) D2 定义对称 Client。 |
| 77 | [77. 多服务图片生成能力与凭证、产物边界](./77-image-generation-capability.md) | 2026-09-15 | 2026-11-15 | Proposed（未接受；工作区外 `imageReadGrant` 对齐 ADR 90 / 92） |
| 78 | [78. Intake 期武装 UI 交付视觉验证门](./78-intake-ui-delivery-arm.md) | 2026-09-23 | 2026-11-15 | Accepted（与 ADR 80 / 88 / 117 连续核验及意图闭环协同生效） |
| 79 | [79. 移除预配置基准分支：交付绑定跟随工作区实时 HEAD](./79-remove-preconfigured-base-branch.md) | 2026-09-23 | — | Accepted |

### 80–99 0.1.0 项目代理与执行链

| 编号 | 文件 | 创建 | 最后更新 | 读取 |
|---|---|---|---|---|
| 80 | [80. 项目代理委托模型：一个项目一个代理，任务由代理开出](./80-project-agent-delegation-model.md) | 2026-09-24 | 2026-12-02 | Accepted（项目代理与后台委派；调度见 ADR 91，回复通道和唤醒载荷见 ADR 138）。[ADR 145](./145-main-bot-full-tool-parity-and-autonomous-delegation.md) 主 Bot 自主直做或下放，委派 GoalPlan 与直接执行身份各自受准入保护。 |
| 81 | [81. 项目代理记忆体系：带来源的事实记录，只进事实层，自动但可撤](./81-project-agent-memory-system.md) | 2026-09-24 | 2026-12-07 | Partially Superseded by ADR 140。可读 Markdown 真源为 `MEMORY.md` 与 `topics/*.md`；达阈值只获得待审资格，须用户确认后生效。 |
| 82 | [82. 项目目标与定时 / 事件驱动推进](./82-project-objectives-and-watches.md) | 2026-09-24 | 2026-11-15 | Accepted（`watches` 仅限本机；`act` 写盘受资源 claim 锁约束；为用户目标持续委派锚点） |
| 83 | [83. 模型分工：档位 + 角色，用户说了算，开任务时冻结](./83-model-routing-by-role.md) | 2026-09-24 | 2026-11-15 | Accepted（三层切换：30 重试 / 83 边界切换 / 99 主 Bot 重基；`work_session` 冻结；`effort` 对齐） |
| 84 | [84. 机器人列表壳：工作台不再是页面，应用本身就是机器人列表](./84-bot-list-shell.md) | 2026-09-26 | 2026-12-06 | Accepted（Bot 列表壳与资源窗口；侧栏任务树、主对话任务流、工作台和汇总条见 ADR 134 / 135）。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) Bot 详情记忆分区 [Item #187](./85-project-agent-hosts-inputs-and-surfaces.md#2026-12-06-退役桌面经典壳层) 退役桌面经典壳层与设置开关。 |
| 85 | [85. 项目代理的宿主、输入与多入口（0.1.0 落地边界）](./85-project-agent-hosts-inputs-and-surfaces.md) | 2026-09-26 | 2026-12-06 | Accepted（展示交接部分被 ADR 87 2026-11-09 修订取代)。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 记忆档案迁移、降级和统一策略。[ADR 85 修订](./85-project-agent-hosts-inputs-and-surfaces.md#2026-12-01-退役快速会话)退役 Quick Chat 浮窗与全局快捷键，保留旧设置读取兼容。Item #108 决策 1、2、13 及诊断导出补充耐久交付、三态待办探测与跨端队列和受阻投影。[ADR 145](./145-main-bot-full-tool-parity-and-autonomous-delegation.md) 补充直接回合的本机审批、持久恢复、停止及可准入 Web 工具。 [ADR 149](149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md) 承接决策 5 Browser 目标与角色。Amended by [ADR 155](./155-native-mobile-apps-shared-rust-client-core-and-zero-trust-multi-host-remote.md)：已配对原生移动端可远程查看、派发、审批和停止；未配对旧远程网页仍不能批准；最终 CAS 在宿主机 Daemon。 [Item #187](./85-project-agent-hosts-inputs-and-surfaces.md#2026-12-06-退役桌面经典壳层) 退役桌面经典壳层与设置开关。 |
| 86 | [ADR 86：已持久化对话的批量读取](./86-batched-persisted-conversation-reads.md) | 2026-10-02 | 2026-11-15 | Accepted（热会话读写优先走 ADR 104-progressive / 121；批量/目录读取继续复用） |
| 87 | [87. 用户回合可展开的实时过程](./87-user-turn-live-process-presentation.md) | 2026-10-05 | 2026-12-07 | Accepted（D1–D11 已接受并部分取代 ADR 85；修正 D1 对 ADR 111 引用；V01–V17 待验证）。2026-12-07 [Item #228](./87-user-turn-live-process-presentation.md#item-228-continuous-trace-2026-12-07) 将同一可见回复的多段执行并成连续时间轴，全量开关为「全部事件」/「All events」。代码与发布验收另记。 |
| 88 | [88 项目代理连续执行与结果交付方案](./88-project-agent-execution-continuity.md) | 2026-10-07 | 2026-12-07 | Accepted（ADR 137 修订 §7.1 的联网只读核验下限；ADR 138 修订终态发射与失败暂挂；§21.2 默认计数硬顶已废除；§7.2、§11.2、§22 见正文） [ADR 152 D1](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md#d1--退役全局-evidence-账本) 将执行事实下沉至所属会话/Plan/Matter，[ADR 152 D2](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md#d2--默认按实际进展持续执行) 废除默认核验硬顶。 |
| 89 | [ADR 89：独立 Agent 接手、双向通信与真实工作动态](./89-independent-agent-delegation-and-communication.md) | 2026-10-10 | 2026-10-10 | Accepted（补充 ADR 91 引用） |
| 90 | [ADR 90：本地图片能力与安装版产品截图审查](./90-local-image-capability-and-product-review.md) | 2026-10-10 | 2026-10-10 | Accepted |
| 91 | [ADR 91：主 Bot 自主协调、并行调度与取消重派](./91-project-bot-autonomous-coordination.md) | 2026-10-10 | 2026-11-23 | Accepted（§§1–14）；§15 为独立候选。页头另记 RC12 验收、ADR 82 委派来源与 Rust Core 有界恢复。 [ADR 143](./143-worker-parent-autonomous-escalation-and-coordination.md) 细化协调授权内的子 Agent 汇报、问答与主 Bot 自主裁决。 |
| 92 | [ADR 92：具体资源授权与执行链继承](./92-scoped-permission-inheritance.md) | 2026-10-11 | 2026-10-21 | Accepted（§9.3 全局真源被 ADR 101 局部取代） |
| 93 | [ADR 93：复核续跑与未完成工作的处理责任](./93-verification-continuity-and-repair-ownership.md) | 2026-10-18 | 2026-11-01 | Accepted（关联 ADR 117 实施边界） |
| 94 | [ADR 94：主 Bot 回复、静默等待与历史错误](./94-reply-attempts-silent-wait-and-recovery.md) | 2026-10-18 | 2026-11-01 | Accepted（ADR 117 实施边界；强制 `wait_for_sessions` 静默由 ADR 138 修订） |
| 95 | [ADR 95：以实际进展驱动持续执行](./95-progress-driven-execution-policy.md) | 2026-10-18 | 2026-12-05 | Accepted（取代 ADR 88 §8 默认工作总额与 ADR 93 核验硬上限；Watchdog 非终态范围见 ADR 138） [ADR 152 D2](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md#d2--默认按实际进展持续执行) 将持续执行落实到 Rust 生产入口与 Harness。 |
| 96 | [ADR 96：任务执行期间的响应性与有序持久化](./96-task-execution-responsiveness.md) | 2026-10-18 | 2026-11-15 | Accepted（§3.1 历史写读与 §3.3 窗口投影已演进对齐 ADR 104-progressive / 121） |
| 97 | [ADR 97：推理回传、续接归属与已汇报等待](./97-reasoning-replay-and-continuation-custody.md) | 2026-10-18 | 2026-11-15 | Accepted（补全 Architecture 19 相对链接，并作为窄例外登记入 ADR 57） |
| 98 | [ADR 98：大历史规模下的任务执行响应性](./98-large-history-execution-responsiveness.md) | 2026-10-18 | 2026-12-04 | Accepted。Item #108 §3.2 明确规范提交及派发准入与完整快照预算隔离。本次衔接已验证前缀及无锁执行读。 |
| 99 | [ADR 99：权威回复回执、模型切换恢复与历史详情](./99-authoritative-reply-receipts-and-model-recovery.md) | 2026-10-19 | 2026-12-02 | Accepted（`continuity_model_changed` 重基仅适用主 Bot；`work_session` 维持 ADR 83 冻结）。Item #108 §2.4 补充跨线程安全让出与继续。 |

### 100–127 近期契约

| 编号 | 文件 | 创建 | 最后更新 | 读取 |
|---|---|---|---|---|
| 100 | [ADR 100：待处理事项与对话提问生命周期](./100-actionable-attention-and-question-lifecycle.md) | 2026-10-20 | 2026-10-20 | Accepted |
| 101 | [ADR 101：主 Bot 授权主体与子 Agent 动态继承](./101-bot-owned-access-policy.md) | 2026-10-21 | 2026-12-04 | Accepted（局部取代 ADR 92 §9.3）。[ADR 145](./145-main-bot-full-tool-parity-and-autonomous-delegation.md) 修订主 Bot 只读上限，直接回合共用 Bot 策略、授权与撤销。 §3 链接 ADR 144 D3 的工作树 Shell 审批边界。 |
| 102 | [ADR 102：任务生命周期单一投影](./102-unified-task-lifecycle-projection.md) | 2026-10-21 | 2026-11-15 | Accepted（关联引用消歧至 ADR 104-progressive） |
| 103 | [ADR 103：核验收口、进度与停滞治理](./103-verification-settlement-and-progress.md) | 2026-10-21 | — | Accepted |
| 104 | [ADR 104：Bot 能力绑定与专属上下文：全局共享、独立配置及动态继承](./104-bot-capability-visibility.md) | 2026-10-22 | 2026-11-15 | Proposed（未接受；Bot 自定义指令待独立 ADR，编号按本图谱占号规则） |
| 104 | [ADR 104：交互优先读取与协调日志增量存储](./104-progressive-interaction-and-coordination-storage.md) | 2026-10-22 | 2026-12-04 | Accepted（统一 §9 read-models 存储路径口径；交互优先 SQLite 与协调真源）。Item #108 §4.1、§7、§8 修订大历史规范读写预算及恢复验收。§4.1.1 补充 Classic 已验证前缀的硬上限、全扫兜底及正文领先索引时的无锁执行读。 |
| 105 | [ADR 105：协调基线的可迁移内容证明](./105-portable-coordination-baseline-integrity.md) | 2026-10-22 | 2026-11-15 | Accepted（协调基线可迁移内容证明契约；引用消歧至 ADR 104-progressive；发布验收另记） |
| 106 | [ADR 106：结构化只读 Git 与委派能力准入](./106-readonly-git-and-delegation-capability-admission.md) | 2026-10-23 | 2026-12-07 | Accepted（明确依赖指向 ADR 104-progressive，与重号 Proposed 草案 ADR 104-visibility 消歧）。[ADR 144](./144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md) 补充写任务绑定。[ADR 145](./145-main-bot-full-tool-parity-and-autonomous-delegation.md) 衔接主 Bot 直接执行与资源冲突诊断，保留结构化 Git 与委派预检。 Item #229 `e3513` 明确主对话输入框改以 ADR 144 托管 Worktree 与默认起点基线为准，`local.git.query` 与 Claim 治理的 Git 变更继续保留。设计已批准并启动施工，代码与发布验收另记。 |
| 108 | [108. Bot 回复文件引用的有界只读预览](./108-bot-reply-document-preview.md) | 2026-10-24 | 2026-12-01 | Accepted（Desktop 显式点击的根外单文件只读预览。展示容器部分由 ADR 109 / 114 取代） |
| 108 | [ADR 108：CLI 基础壳命令](./108-cli-basic-shell-commands.md) | 2026-11-06 | 2026-12-04 | Accepted（实现未发布验收；收窄 ADR 48-cli 自动更新与 ADR 61 预发布毕业语义）。§1 退役旧 TypeScript TUI 后台提示，保留显式 `peer update`。 |
| 109 | [ADR 109：内容引用、资源预览与产物协作契约](./109-resource-reference-preview-and-artifact-collaboration.md) | 2026-10-25 | 2026-12-01 | Accepted（§8 对齐单文件预览。第一阶段 R1–R4d/R5/R5a/R6；独立窗口与 R7–R10 待后续包；部分被 ADR 114 / 125 取代） |
| 110 | [ADR 110：跟进责任收口与当前待办列表判定](./110-follow-up-responsibility-and-current-list.md) | 2026-10-28 | 2026-11-15 | Accepted（衔接 ADR 124 `indexed` 退役及 ADR 126 / 127 unknown claim 闭包边界）。[ADR 143](./143-worker-parent-autonomous-escalation-and-coordination.md) 细化同一问题的责任迁移，用户回答后跟进归还 Bot。 |
| 111 | [ADR 111：主 Bot 双向监督、可靠续接与上下文连续性](./111-project-agent-duplex-supervision-and-continuity.md) | 2026-10-28 | 2026-11-15 | Accepted（ADR 104-progressive 消歧；ADR 138 扩展同 Worker 的全生命周期续作）。[ADR 143](./143-worker-parent-autonomous-escalation-and-coordination.md) 增补 §5–§7、§9 的双通道、同一身份升级与决定回灌。 |
| 112 | [ADR 112：运行时模块与功能加载边界](./112-runtime-module-and-loading-boundaries.md) | 2026-10-28 | 2026-11-01 | Accepted（实际沿用 schema 2，最小 reader/writer 为 5；关联 ADR 117 深模块边界） |
| 113 | [ADR 113：检查点内容寻址存储与本机数据保留](./113-checkpoint-content-addressed-storage-and-retention.md) | 2026-10-29 | 2026-11-15 | Proposed（未接受；兼容门槛迁至 `> 11`，仅 §4.6 提前落地） |
| 114 | [114. 回复引用的定位与打开](./114-reply-citation-resolution-and-open.md) | 2026-10-30 | 2026-12-01 | Accepted（Desktop 根外单文件预览、二次确认及拒绝。取代 ADR 109 §23 裸文件名定位规则） |
| 115 | [ADR 115：智能输入建议与用户草稿边界](./115-input-prediction-and-draft-boundary.md) | 2026-10-31 | 2026-11-15 | Accepted（`input_prediction` 账本独立写入 `usage/input-prediction.jsonl` 并收口单开关契约） |
| 116 | [ADR 116：任务控制、执行停稳与资源交接](./116-session-control-and-resource-settlement.md) | 2026-11-01 | 2026-11-15 | Accepted（§6.1–§6.3 / §12 部分被 ADR 126 / 127 取代；2026-11-08 确认可见性不改释放） |
| 117 | [ADR 117：意图驱动的协调判断、持续责任与目标闭环](./117-intent-driven-coordination-and-goal-closure.md) | 2026-11-01 | 2026-11-15 | Accepted（补充 ADR 82 持久目标委派来源；§14–§15 对齐 ADR 120 / 126 / 127；未合入未发布） |
| 118 | [ADR 118：OpenUI 可交互结果复用与运行时边界](./118-openui-interactive-results-and-runtime-boundaries.md) | 2026-11-02 | 2026-11-05 | Accepted（IUI-00—04 首期范围；尚未发布验收） |
| 119 | [ADR 119：用户停止、认知续跑准入与宿主收尾](./119-user-stop-cognition-admission-and-settlement.md) | 2026-11-03 | 2026-11-15 | Proposed（未接受；§6.3 `FollowUp.handling` 与 §12 门禁 `10` 已被 ADR 120 / 124 取代） |
| 120 | [ADR 120：运行事实、统一处置与资源等待闭环](./120-runtime-facts-disposition-and-resource-wait.md) | 2026-11-03 | 2026-11-08 | Accepted（统一运行事实处置；退役索引不对用户开放，不改停止确认） |
| 121 | [ADR 121：Desktop 会话窗口契约](./121-desktop-session-windowing-contract.md) | 2026-11-05 | 2026-11-15 | Accepted（`BotSqliteAdapter` 消费 ADR 104-progressive 读模型，`store.appendMessage` 为 JSONL 真源） |
| 122 | [ADR 122：TUI 机器人列表与输入条呈现](./122-tui-bot-list-and-composer-chrome.md) | 2026-11-06 | 2026-11-06 | Accepted（实现未发布验收） |
| 123 | [ADR 123：主 Bot 会话的无感上下文整理（情节压缩）](./123-main-bot-unnoticed-memory.md) | 2026-11-06 | 2026-11-29 | Proposed（未接受；已更名「无感上下文整理（情节压缩）」，复用 ADR 104-progressive SQLite/FTS)。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 长期记忆与情节配额边界 |
| 124 | [ADR 124：遗留停止义务的受控核实与跟进退役](./124-legacy-stop-obligation-controlled-resolution.md) | 2026-11-07 | 2026-12-07 | Partially Superseded by ADR 126 / ADR 127。保留不展示「待核实」、不把未知写成成功。无活句柄且无未知调用的死占用由宿主自收口。 |
| 125 | [125. 资源窗口目录标签](./125-resource-window-directory-tabs.md) | 2026-11-09 | 2026-11-15 | Accepted（目录为一等资源标签；含决策五；补全对 ADR 109 部分取代与 ADR 118 兼容） |
| 126 | [ADR 126：执行资源 claim 的受控闭包、unknown 保留与隔离逃生](./126-execution-resource-claim-closure-and-unknown-retention.md) | 2026-11-09 | 2026-12-07 | Accepted。2026-12-07：已证明死亡、无活句柄且 `unknownCalls` 为空的 legacy / unproven 占用由宿主自收口；`unknownCalls` 非空或无法排除活句柄时走受控闭包，Item #221 受阻回复只作该兜底入口。`auto` 重放仍禁止。尚未把实现写成已发布。 |
| 127 | [ADR 127：未知执行结果的对账协议、策略化自主收口与资源范围收敛](./127-unknown-outcome-reconciliation-and-delegated-resolution.md) | 2026-11-09 | 2026-12-07 | Accepted。`user_panel` 只是含未知副作用或活句柄风险时的 `ask` 档，不是全部 legacy Claim 的默认门。`auto` 仍取消。 |

### 128–155 Rust Core、宿主体验与项目运行治理

| 编号 | 文件 | 创建 | 最后更新 | 读取 |
|---|---|---|---|---|
| 128 | [ADR 128：本地运行时隔离与有界查询契约](./128-local-runtime-isolation-and-bounded-query-contract.md) | 2026-11-11 | 2026-11-16 | Proposed（按 ADR 129 / 133 收窄为 Desktop 隔离止损、Desktop Shell ↔ Rust Core 进程边界与有界查询；实现及发布待验） |
| 129 | [ADR 129：CLI 全面迁移到原生 Rust 与 Ratatui](./129-native-rust-cli-and-ratatui.md) | 2026-11-14 | 2026-11-29 | Accepted（原生 Rust CLI 与 Ratatui；其 §2.6 关于 Desktop 消费原生内核的预留已由 ADR 133 升级定案） |
| 130 | [ADR 130：CLI 有界内存、历史驻留与流式背压](./130-bounded-cli-memory-and-transcript.md) | 2026-11-14 | 2026-11-14 | Accepted（有界内存与历史预算；待实测验收） |
| 131 | [ADR 131：原生 CLI 的跨语言契约、共享数据与恢复](./131-native-cli-contract-storage-and-recovery.md) | 2026-11-14 | 2026-12-03 | Accepted（跨语言契约、共享存储与恢复；ADR 136 划定退役渠道，ADR 137 澄清 NR-04 普通 headless 范围）。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 记忆写者与兼容导出。Item #159 增补会话与 Page 可恢复目录锁 v2。Rust/JS 模型配置锁沿用 v1，历史裸锁仅可在全部写者停稳后显式离线核验清理。 |
| 132 | [ADR 132：MCP 统一 Vault、旧凭据迁移与原生 OAuth](./132-mcp-vault-and-native-oauth.md) | 2026-11-16 | 2026-11-16 | Accepted（MCP Vault v2 与原生 OAuth 边界） |
| 133 | [ADR 133：全端统一 Rust Core 与双宿主融合终局架构](./133-unified-rust-core-and-dual-host-architecture.md) | 2026-11-16 | 2026-12-07 | Accepted（唯一现行 ADR 133；嵌入式 JS Runtime SDK 退役；部分取代 ADR 54）。Hook 审计写入所属会话或 Plan/Matter 短诊断收据，不恢复全局 Evidence 账本（ADR 152 D1 / ADR 156）。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 覆盖记忆逻辑与写者所有权。[ADR 85 修订](./85-project-agent-hosts-inputs-and-surfaces.md#2026-12-01-退役快速会话)退役 Quick Chat 窗口 |
| 133 | [ADR 133：统一 Rust Core 基座与 Desktop 接入架构（Classic 先行）](./133-unified-rust-core-and-desktop-bridge.md) | 2026-11-22 | 2026-11-29 | Superseded（保留 C0–C4d 历史；现行契约见终局 ADR 133） |
| 134 | [134. 侧栏任务层级、全宽任务工作台与输入框一体化动态 Touch Bar](./134-sidebar-tasks-fullwidth-workspace-and-composer-touchbar.md) | 2026-11-23 | 2026-12-07 | Accepted（侧栏最多 3 项活跃任务、全宽工作台、Evidence Inspector 与 Touch Bar；后续演进见 ADR 135）。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 详情「记忆」分区。2026-12-07 [Item #228 方案 B](./134-sidebar-tasks-fullwidth-workspace-and-composer-touchbar.md#item-228-plan-b-2026-12-07) 退役输入框上方旧汇总条，活跃任务与统一历史归右侧工作现场；内联任务行与左侧栏活跃子行保留。代码与发布验收另记。 |
| 135 | [ADR 135：自然绘本猫形象体系、主对话内联任务流与可插拔 CLI 执行器架构](./135-editorial-cat-avatars-inline-worker-stream-and-pluggable-cli-executors.md) | 2026-11-25 | 2026-12-07 | Accepted（方案 A 8 只自然毛色探头猫（Peer-Agent PR #418 已合入）、自家小猫 CLI `ExecutorIcon`、侧栏树 + 对话流内联任务动态、抽屉收口及阶段 2–4 多 CLI Control Plane / WorkerExecutor 边界；配套 [实施设计文档](../specifications/adr-135-implementation-design.md)）。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 原生 Worker 与外部执行器记忆边界。[ADR 144](./144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md) 衔接托管 Git 隔离与外部执行器。[ADR 145](./145-main-bot-full-tool-parity-and-autonomous-delegation.md) 主 Bot 直接过程和审批归回复气泡，任务条目源自实际委派。 [ADR 150](150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md) D1–D6 演进 §4 和 Phase 2–4。 §4 的独立核验引用改用会话与 Plan/Matter 的宿主结算记录。 [ADR 152](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md)。2026-12-07 [Item #228 方案 B](./135-editorial-cat-avatars-inline-worker-stream-and-pluggable-cli-executors.md#item-228-plan-b-2026-12-07) 退役输入框上方汇总条。代码与发布验收另记。 |
| 136 | [ADR 136：下线 Qoder（本机 CLI）模型渠道与 Gemini OAuth 链路（核心瘦身）](./136-retire-qoder-cli-provider-and-gemini-oauth.md) | 2026-11-25 | 2026-11-25 | Accepted（全仓彻底移除 Qoder 本机 CLI 私有模型渠道与 Gemini OAuth / Code Assist 链路，同步裁剪 6 个 Rust 加密 crate 与 `@qoder-ai/qoder-agent-sdk`；强制保留 Skills「Qoder 市场」与普通 Gemini API Key；配套 [实施设计文档](../specifications/adr-136-implementation-design.md)）。[ADR 142](./142-channel-local-monthly-spend-budget-and-isolated-sync.md) 的 AI Studio 页面校准独立于模型鉴权。 |
| 137 | [ADR 137：联网只读任务的独立核验下限与核验准备失败回执](./137-web-research-verifier-floor-and-preparation-recovery.md) | 2026-11-25 | 2026-11-25 | Accepted（`not_required` 适用于限定联网只读任务；准备失败可回给核验模型更正；候选 `8451826c` 已推送，未并入开发线、未经安装版验收） |
| 138 | [ADR 138：主 Bot 统一唤醒直投、同 Worker 全生命周期续作与自然回复静默契约](./138-project-bot-unified-scheduling-followup-and-natural-reply.md) | 2026-11-26 | 2026-12-08 | Accepted（确立自然回复为主通道 + `NO_REPLY` 静默协议、唤醒整包直投、同 Worker 全生命周期续作、单真源终态发射与增量上下文/Failure Hold；局部修订 ADR 80 / 88 / 94 / 95 / 111；配套 [实施设计文档](../specifications/adr-138-implementation-design.md)）。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 续作、终态消费与记忆指纹。[ADR 141](./141-bot-matter-brief-work-panel-and-thread-architecture.md) 事项目标路由与同 Worker 续作。[ADR 143](./143-worker-parent-autonomous-escalation-and-coordination.md) 扩展有界唤醒和受检 `answer`，复用 `amend` 与静默结算。Item #108 D5 修订暂挂为目标线程范围，保留阻塞项且独立线程可继续。[ADR 145](./145-main-bot-full-tool-parity-and-autonomous-delegation.md) 自主直做、软提示和安全点下放取代原强制派发。 2026-12-08 [ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 修订决策二：32 KiB 唤醒包改传摘要、文件指针与 SHA-256，全文在 `report.md`。 |
| 139 | [ADR 139：Worker 单步推理重试、用量缺失与原地恢复](./139-worker-inference-resilience-and-usage-recovery.md) | 2026-11-26 | 2026-11-29 | Accepted（项目主人已审定，拆分用量观测与执行副作用、限定单步重放和只读重连活动、按冻结绑定启动与恢复，并规定 Responses WebSocket 后续准入）。[ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 重试及恢复时的记忆发送准入 |
| 140 | [ADR 140：Peer Bot 下一代双层可读与长期受治理记忆体系](./140-bot-layered-readable-memory-and-long-term-governance.md) | 2026-11-29 | 2026-12-04 | Accepted（Item #169，2026-12-04 v3 D6–D9。四域与 Frontmatter v2、三通道五维准入、分片混合召回、L7a/L7b 分池预算、Worker 实发与治理回流、G11–G13 黄金评测。D1–D5 与 Markdown 平台提交回执保留。配套[产品形态与交互体验规范](../specifications/adr-140-memory-experience-and-interaction.md)。实现、迁移和发布验收另记）。[ADR 141](./141-bot-matter-brief-work-panel-and-thread-architecture.md) 共享前缀、Channel B 与 G09 联动。 [ADR 151](151-inter-bot-mail-targeted-broadcast-and-host-resource-lease.md) 衔接 D7，阻断跨 Bot 邮件和广播进入自动长期记忆。 |
| 141 | [ADR 141：Peer Bot 任务书（Matter）、工作现场与逻辑线程架构](./141-bot-matter-brief-work-panel-and-thread-architecture.md) | 2026-11-30 | 2026-12-08 | Accepted（SQLite WAL 单源、五态与 Needs You、同 Bot 逻辑线程、真实 worktree 并发、四工具与全端同源。承接 ADR 138 / 140，配套[产品与交互设计](../../design/product/peer-matter-brief-and-work-panel-design.md)。Phase 2A/2B 随 Peer-Agent PR #411 合入开发线，发布验收另记）。[ADR 143](./143-worker-parent-autonomous-escalation-and-coordination.md) 承接独立线程、原生决策卡及活动引用。[ADR 144](./144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md) 承接冻结审阅与单 Matter 并发上限。 [Item #215](141-bot-matter-brief-work-panel-and-thread-architecture.md#thin-ledger-desktop-2026-12-06)。2026-12-07 [Item #230](./141-bot-matter-brief-work-panel-and-thread-architecture.md#item-230-honest-states-2026-12-07)（`e3528`）确立列表与详情同源的 `MatterDisplayState`，`create_matter` 对同项目同目标活跃任务书去重，并允许主 Bot 在四项安全前置下有界取消未启动零 Run 空重复草稿。已启动 Run 或含外部状态的任务书仍维持用户取消边界。设计已批准并启动施工，代码与发布验收另记。 2026-12-08 [ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 修订 D1/D2/D6：身份仍在 SQLite，无损正文在宿主文件仓；四工具改为五个协作原语的兼容适配层。 |
| 142 | [ADR 142：渠道本地月度支出预算、生产计费与隔离浏览器校准](./142-channel-local-monthly-spend-budget-and-isolated-sync.md) | 2026-11-30 | 2026-12-03 | Accepted（渠道组本地预算、三条 Rust 生产计费、跨端同源、Gemini 429 归因与 Desktop 隔离校准。实现和发布验收另记） [ADR 150](150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md) D4 衔接 L4 实账与预算。 |
| 143 | [ADR 143：子 Agent 主动汇报、结构化问询与主 Bot 自主升级](./143-worker-parent-autonomous-escalation-and-coordination.md) | 2026-11-30 | 2026-12-08 | Accepted（项目主人正式接受 D1–D7。承接 ADR 91 / 110 / 111 / 138 / 141，确立非阻塞通知、结构化阻塞问询、同一身份升级与回灌、独立防循环及同源协同记录。当前 RC.47 发版完成后按 Phase 1–3 实施，验收另记） 2026-12-08 [ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 修订 §2、D1、D4、D6：外部引擎走同一协作原语，废止问答轮次硬顶与长度上限。D2/D3/D5 保持。 |
| 144 | [ADR 144：平台托管的默认 Git Worktree 隔离与多仓目标绑定](./144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md) | 2026-12-02 | 2026-12-08 | Accepted（Item #120 `e1586`。Git 写任务默认独立 worktree，结构化目标与基线，非静默阻塞，实际写作用域与同仓资源 Claim，安全合回及清理。分期实现与发布验收另记）。[ADR 145](./145-main-bot-full-tool-parity-and-autonomous-delegation.md) 补充主 Bot 与各 Worker 的对称资源 Claim 和双向避让。 Item #166 `e2384` 明确 rc.51 完全访问下合规 Shell 的自动单次 Grant、硬拒绝及无 OS 沙箱审计。 后续 OS 级沙箱另案从 `156+` 顺延。 更新后续立项编号。 [ADR 152](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md) Item #229 `e3513` 将聊天输入框底栏收口为两段式「工作树与基线」：有活跃工作树时触发器为「{N} 个工作树」，空闲单仓为基线简称，空闲多仓为「{N} 个仓库」。默认起点基线优先供自动开托管 Worktree 采纳，且不改动主工作区当前分支。设计已批准并启动施工，代码与发布验收另记。 2026-12-08 [ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 修订 D4/D5 的 diff 载体为宿主直采 `runs/<runId>/diff.json`。隔离与 Claim 保持。 |
| 145 | [ADR 145：主 Bot 全量工具权限与自主分流](./145-main-bot-full-tool-parity-and-autonomous-delegation.md) | 2026-12-02 | 2026-12-08 | Accepted（Item #127 `e1621`。主聊天与 Matter 直接执行、共享授权与 Evidence、资源 Claim、自主分流和回复内过程。分期实现与发布验收另记） [ADR 149](149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md) 承接浏览器投影准入。未配对旧远程网页不能批准；已配对原生移动端按 [ADR 155](./155-native-mobile-apps-shared-rust-client-core-and-zero-trust-multi-host-remote.md)。 D1 的直接工具结算改用会话与 Plan/Matter 的宿主记录。 [ADR 152](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md) 2026-12-08 [ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 修订 D1/D3 的普通委派动词为 `matter_dispatch`。短直做仍留主聊天。 |
| 146 | [ADR 146：内置全局 Peer Bot 与跨项目总控架构](./146-builtin-global-peer-bot-and-cross-project-concierge.md) | 2026-12-03 | 2026-12-05 | Accepted（A 级。Item #138 `e1906`。UUID 与受管沙箱、共享显隐/置顶、只读跨项目总览、强制审批代建与用户记忆隔离。配套 [Desktop / Native TUI 设计](../../design/product/peer-global-bot-design.md)，rc.51 分期实施与验收） [ADR 149](149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md) 承接Global Bot 浏览器授权。 ADR 140 v3 对齐：全局 Peer 汇总跨项目候选并管理通用工作背景。 [ADR 151](151-inter-bot-mail-targeted-broadcast-and-host-resource-lease.md) 登记租约总览与受控后台协调。 [ADR 152 D4](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md#d4--全局-peer-的跨项目观察与对话连续性) 补齐本轮观察、跨轮历史和实时活动摘要。 |
| 147 | [ADR 147：统一任务手册（Matter 2.0）](./147-unified-matter-dossier-default-intake-and-verified-closure.md) | 2026-12-03 | 2026-12-08 | Accepted（A 级。Item #148 `e2040`。Core 逐项有据验收、统一活动与寻址、跨端输入与有据交付，rc.51 三期实施。配套 [Desktop / Native TUI 设计](../../design/product/peer-matter-dossier-2-0-design.md)） [ADR 149](149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md) 承接冻结截图与逐项核验。 [ADR 152 D1](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md#d1--退役全局-evidence-账本) 修订核对和交付物的宿主事实来源。 [Item #215](147-unified-matter-dossier-default-intake-and-verified-closure.md#thin-ledger-desktop-2026-12-06)。2026-12-07 [Item #228 方案 B](./147-unified-matter-dossier-default-intake-and-verified-closure.md#item-228-plan-b-2026-12-07) 退役主对话顶栏横向任务书条，右侧工作现场为唯一可见总账，收起态仅用中性数字徽标。2026-12-07 [Item #230](./147-unified-matter-dossier-default-intake-and-verified-closure.md#item-230-honest-states-2026-12-07)（`e3528`）确立列表与详情同源的 `MatterDisplayState`，`create_matter` 对同项目同目标活跃任务书去重，并允许主 Bot 在四项安全前置下有界取消未启动零 Run 空重复草稿。已启动 Run 或含外部状态的任务书仍维持用户取消边界。设计已批准并启动施工，代码与发布验收另记。 2026-12-08 [ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 修订载体与工具名。四阶段、缺证不关单和 `MATTER_REQUIRED` 保持。 |
| 148 | [ADR 148：持久化 AI 同事工作台](./148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md) | 2026-12-03 | 2026-12-08 | Accepted（A 级。Item #150 `e2073`。消隐壳与三层工作台、在线态、三决策、群聊、Pages、Routines、Vault 随 rc.51 合批。[Desktop / Native TUI 2.0 设计](../../design/product/peer-persistent-workspace-2-0-design.md)，实现与验收另记） [ADR 149](149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md) 承接D4/D7 的 BrowserOriginScope。 [ADR 150](150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md) D1/D5 衔接群聊与 Routine。 Item #166 `e2384` 明确 rc.51 Direct 与 Worker 镜像的审核资料及按实际授权时长呈现的审批选项。 ADR 140 v3 对齐：群共识显式定向，群与 Routine 来源拒绝静默采集。 [ADR 151](151-inter-bot-mail-targeted-broadcast-and-host-resource-lease.md) 衔接 D5/D7 的群、Routine 与 Vault 边界。 [ADR 152 D3](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md#d3--bot-原生定时任务) 补齐 Bot 原生 Routine 工具与条件静默。 [Item #215](148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md#thin-ledger-desktop-2026-12-06)。2026-12-07 [Item #228 方案 B](./148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md#item-228-plan-b-2026-12-07) 确认工作现场为任务书、产出、自动化与统一历史的唯一总账，收起时不回弹横条，仅用中性数字徽标。2026-12-07 [Item #230](./148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md#item-230-unified-panel-2026-12-07)（`e3528`）让右侧工作现场总览与任务书详情共享同一纯白/黑曜石浮卡、去框顶栏与同源 Composer。宽度过渡 240ms，层级 slide + fade 220ms，曲线 `cubic-bezier(0.2, 0.8, 0.2, 1)`，并尊重 `prefers-reduced-motion`。设计已批准并启动施工，代码与发布验收另记。 2026-12-08 [ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 只改协同记录的数据来源。D1 五个产品原语保持原名。 |
| 149 | [ADR 149：Browser Use 2.0 统一 Rust CDP 与多模态验收](./149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md) | 2026-12-03 | 2026-12-05 | Accepted（A 级，Item #154 e2143，rc.51。九项能力、三目标、四线图像、Vault Origin 与 D8 候选门。Item #160 补充 `managed_isolated` 认证回环出站代理与防 DNS Rebinding 边界。） [ADR 150](150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md) D2/D5 衔接 Browser 原生能力边界。Phase 1–3 细化 B13/B14、Gemini 签名续发、Classic 主体与网页交付、命名 Profile 归属及 TUI/Daemon 宿主。 后续 Computer Use 混合架构从 `156+` 顺延。 更新后续立项编号，视觉核对直接读取宿主截图时效回执。 [ADR 152](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md) |
| 150 | [ADR 150：可插拔多 Runtime 与四层统一用量监控](./150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md) | 2026-12-03 | 2026-12-08 | Accepted（A 级，Item #156 `e2150`、#157 `e2152`。rc.52 优先实施 R1。演进 ADR 135 §4，补齐 ADR 76 Client，衔接 ADR 142 / 25 的预算与账本，补充 rc.52 Desktop 额度与用量、可选按日投影及本机日志授权。代码候选另验。） [ADR 151](151-inter-bot-mail-targeted-broadcast-and-host-resource-lease.md) B1/B2 与 R1 在 rc.52 并行启动。 [ADR 152 D2](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md#d2--默认按实际进展持续执行) 修订 D1、R01–R06 的 Harness 准入，[ADR 152 D1](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md#d1--退役全局-evidence-账本) 下沉产物验证来源。 Item #188 `e2889` 批准 `v0.1.0-rc.53` 的 Unix 实用收容、Codex CLI 直聊审批桥与沙箱准入。 [D1/D2 修订](150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md#2026-12-06--unix-实用收容准入与-codex-cli-直聊执行边界)。 [Item #213 B 线](150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md#2026-12-06--rc54-官方用量缓存与弹窗读取) 补充只读查询、脱敏缓存与弹窗逐渠道恢复。 Item #218 对齐新对话默认、会话锁定及显式交接，取代 D3 单轮覆盖。 2026-12-08 [ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 将 `ContextHandoffPack` 改为不超过 8192 字节的文件指针与 SHA-256。 |
| 151 | [ADR 151：跨 Bot 异步邮箱、精准广播与宿主机资源租约](./151-inter-bot-mail-targeted-broadcast-and-host-resource-lease.md) | 2026-12-04 | 2026-12-08 | Accepted（A 级，Item #178 `e2573`。默认放行同主人本机提问和主机协调，派单走收件方授权。合作清场和 Core 硬排队。rc.52 的 B1/B2 与 ADR 150 R1 并行，代码候选另验。） [ADR 152 D1](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md#d1--退役全局-evidence-账本) 下沉总线产物校验，[ADR 152 D4](152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md#d4--全局-peer-的跨项目观察与对话连续性) 衔接全局 Peer 观察。 2026-12-08 [ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 让 `matter_run_leases` 复用 D5 fencing。邮箱、广播和 6 轮/60 秒防环保持。 |
| 152 | [ADR 152：运行时瘦身、进展驱动执行与 Bot 自治](./152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md) | 2026-12-05 | 2026-12-08 | Accepted（A 级，Item #181（`e2738`，方案 B）与 Item #182（`e2745`）。退役全局 Evidence 账本，执行改由进展驱动，补齐原生定时、全局 Peer 连续性、检索与 Desktop 性能。纳入 rc.52，代码候选另验。）D2 护栏 4：无活句柄且无未知调用的死占用由宿主自收口；含未知副作用的仍按 ADR 126 / 127 受控闭包。 2026-12-08 [ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 确认相同调用指纹取代问答轮次硬顶，压缩保留文件指针。D1 与护栏 4 保持。 |
| 153 | [ADR 153：统一模型定价目录与多币种账本](./153-unified-model-pricing-catalog-and-ledger.md) | 2026-12-05 | 2026-12-05 | Accepted（A 级，Item #185，rc.52。离线目录、Rust 结算、币种和折算口径，衔接 ADR 25 / 142 / 150。） |
| 154 | [ADR 154：全平权多 Runtime、异构 Worker 与五道零泄漏发版防线](./154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md) | 2026-12-06 | 2026-12-08 | Accepted（A 级，Item #191 `e2906`，M1–M3。[ADR 150](150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md) → ADR 154，承接已批准的执行准入，增加 Manifest、多实例、四驱动、异构派发、上下文接棒及五道真包门禁。实现与发布另验。） Item #218 方案 B 冻结线程及 Run、显式交接新线程，并登记 P0 探针修复。 2026-12-08 [ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 修订 D4 交接包为文件指针，并给 `PeerControlMcpServer` 增加三个协作工具。Gate 1–5 不改号。 Item #263 修订随包目录组成与接入向导。 |
| 155 | [ADR 155：原生双端、共享 Rust 客户端内核与零信任多宿主机](./155-native-mobile-apps-shared-rust-client-core-and-zero-trust-multi-host-remote.md) | 2026-12-06 | 2026-12-08 | Accepted（A 级，Item #191 `e2906`，M4–M5。[ADR 148](148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md) / [ADR 153](153-unified-model-pricing-catalog-and-ledger.md) / [ADR 154](154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md) → ADR 155。SwiftUI、Compose、UniFFI、E2EE 与双端真机验收，禁止 Mobile PWA/WebView 套壳。实现与发布另验。） Item #218 对齐原生新对话选引擎与 Core 显式交接回执。 Item #194 Wave B2.5 细化 D3 宿主分发、审批修订、游标恢复与推送边界。 2026-12-08 [ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 修订对话行的交接包为文件指针。原生壳与 BottomSheet 保持。 |
| 156 | [ADR 156：OS 级执行沙箱、域名出口过滤与确定性 Lifecycle Hooks](./156-os-level-execution-sandbox-and-deterministic-hooks.md) | 2026-12-06 | 2026-12-06 | Accepted（A 级，Item #158 `e3247`，rc.54。三端沙箱、域名出口、五阶段 Hooks。Claude Shell 逐平台、工具和版本按实证解锁，Windows 先登记 Job 与 fail-closed。实现与发布按候选验收。） |
| 157 | [ADR 157：Computer Use 混合架构](157-computer-use-hybrid-cua-driver-and-peer-control-plane.md) | 2026-12-06 | 2026-12-06 | Accepted（A 级，Item #155，rc.54。MIT Cua Driver 私有助手、Peer 权限/硬黑名单/熔断、ADR 149 双轨路由、ADR 151 前台租约与 ADR 152 四态进展回执，分两单实施。按候选验收。） |
| 158 | [ADR 158：会话区渲染 2.0](./158-conversation-rendering-2-0-inline-sandbox-html-and-100x-streaming.md) | 2026-12-07 | 2026-12-08 | Accepted（A 级，Item #236。四层异构渲染、`::peer-canvas` 与围栏预览、沙箱不得 `allow-same-origin` 或联网、五刀流式提速。扩展 ADR 134 / 135 / 147 / 148。Phase 1/2/3 实现与发版验收未完成。§4 的毫秒和帧率是目标，不是已测结果。） 2026-12-08 [ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 修订交接包表述。`report.md` 的 Markdown 与 HTML 分别走 Layer 0 与 Layer 2，拍板卡留在 Layer 1。 |
| 159 | [ADR 159：Matter-First 协作总线与文件化交接](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) | 2026-12-08 | 2026-12-08 | Accepted（A 级，Item #249。设备级 SQLite 身份加宿主 `spec.md` / `report.md` / `diff.json` / `run-brief.md`，五个协作原语，6 态派生，159-G01–159-G14。修订 ADR 138 / 141 / 143 / 144 / 145 / 147 / 148 / 150 / 151 / 152 / 154 / 155 / 158。Phase 1–3 实现与发版验收未完成。） |

## 维护

2026-11-06 起，修改和新增功能先过本页，再写代码。细则见 [change-intake.md](../../playbook/change-intake.md)。

新增一篇 ADR 时，使用还没有被占用的编号（当前从 `160+` 顺延），并在同一天给本页目录加一行。修订一篇 ADR 时，改那篇的「最后更新」，写明新增、删减、修复或优化了什么，以及哪一条款被替代，同时改本页对应行。禁止复用已有编号或回填历史缺号。不要因为本页写了「页头已接受 / Accepted」，就把它说成发布验收已经通过。

2026-11-06 本轮落实既有 ADR 95 / 96 / 120 的输入排序、有序持久化及统一恢复事实；各原文新增日期补充，未新增编号，既有权限、Evidence、存储所有权边界保持。实施与逐项验收见 [persisted-turn-recovery.md](../../playbook/v0.1.0/persisted-turn-recovery.md)。

2026-11-06 实施前收紧：ADR110/120 以 A 级明确既有 blockedReason 的本地存储机器故障投影与安全失败叶子准备，不新增存储格式；ADR95 限定查询工件完整/截断材料的进度认定。

2026-11-07 新增 ADR 124。同日 20:03（Asia/Shanghai）用户明确「那就落实124」，状态改为已接受并授权实施。它只在有效 indexed 处置下收窄 ADR 110 的当前列表规则，不改变 ADR 116 的释放条件，不接受 ADR 119 的其余条款，也不把核实写成 ADR 120 的停止确认。

2026-11-08 修订 ADR 124 的用户可见性。用户在 Peer-Agent PR 297 手测通过后确认「要」：待核实不对用户开放。确认后仍写 `disposition=indexed` / `obligation_indexed`，索引留给诊断、支持和以后核对。Desktop、TUI 和工作面板不展示「待核实」分区、列表、徽章或注意提示。证据、停稳回执、占用、`user_panel` 授权和主 Bot 工具边界不变。

2026-11-09 新增 ADR 125（资源窗口目录标签），并修订 ADR 47 决策一第 4 条在资源窗口标签条范围内的适用；经典 Workbench 一级能力栏语义不变。新增 ADR 126 与 ADR 127 提案，解决长时阻塞的 unknown 永久锁问题。

2026-11-11 登记 ADR 128 提案的初版。拟修订 85/86/96/98/104-progressive-interaction-and-coordination-storage/112/121 的局部执行位置与同步产品查询边界；现阶段不使它们失效。保留 102 的单一生命周期，以及 116/120/126/127 的授权、停止、unknown、对账与恢复约束。当时按主线最大值 127 后取 128，不复用同号文件。现场与结构证据见[架构审查](../experience/desktop-runtime-responsiveness-architecture-audit.md)，实施包见[运行时隔离](../../playbook/runtime-isolation-implementation.md)。

当日 PR #132 工作树核对：新增 ADR 128 后为 115 个决策文件、111 个编号。

同日补充 [Peer 本地代理系统总体设计](../architecture/local-agent-system-blueprint.md)：自产品目标推导逻辑 Module、事实归属、依赖禁令、四条完整时序与详细设计就绪条件；是 ADR128 提案的支撑，不另立新 ADR，不表示具体方案已接受或代码已解耦。

同日按用户要求补齐[详细设计v1](../specifications/runtime-isolation/README.md)，重构前先审查；明确新增command交付日志/计算许可/异步提交/平台上下文、两项Renderer生产角色收紧、头像分片和pending输入交接，受保护writer floor预留13。15个核心Module与11个已有Feature owner、21种View、14条队列和411项IPC路由均在规格中固定。[自上而下自审回执](../experience/runtime-isolation-detailed-design-review.md)保留R01–R26发现与修订；ADR128仍为Proposed、未开始产品重构，原先“每阶段再补设计”的安排被本轮要求取代。

2026-11-15 执行全量跨 ADR 一致性对齐（合入 `origin/main` `7600b00` 后基于 `923fb71` 推进，共修订 87 篇 ADR 并全量重建本图谱）：
1. **A2 正式接受 ADR 126 + ADR 127**：双篇一并转为 `Accepted` 并显式标出对 ADR 116 / 124 的部分取代范围；ADR 127 仅保留 `ask` / `bot_verified` 两档（`auto` 取消），退役后 `indexed` 的过期 `ask` 声明经 Settings / 诊断与受阻提示出口而不重开「待核实」主列表。
2. **A3 模型切换与选项收敛**：明确 ADR 30（同模型重试）→ ADR 83（档位边界切换、`work_session` 冻结）→ ADR 99（仅主 Bot 会话重基）三层边界；统一 `effort` 全词表与渠道裁剪（37 / 48-provider）、`oauth_chatgpt` 独占（28）及 Architecture 19 Phase 4.5 推理回放降级。
3. **A4 网页工具双层隔离与资源窗口收敛**：明确 0.1.0 `work_session` 剥离 L1 `browser_*` 并专走 L2 Playwright（ADR 71）+ `web_fetch`（ADR 38），L1 保留于经典会话 / 独立浏览窗 / 用户资源窗口标签；确认 ADR 109 第一阶段（R1–R4d/R5/R5a/R6）Accepted 与 R7–R10 / R5w1-w2 待后续包，ADR 125 补全对 ADR 109 部分取代与 ADR 118 兼容。
4. **A5 凭据与账本边界**：严格坚持 ADR 0001 fail-closed Vault，废止 ADR 32 `file-fallback`；将 ADR 115 `input_prediction` 隔离到独立 `usage/input-prediction.jsonl` 账本。
5. **A6 Proposed 严控与重号 / 门禁清理**：维持 `77 / 104-visibility / 113 / 119 / 123` 五篇 `Proposed` 不转正；清理 `ADR 107` 无效引用，将 `113 / 123 / 126` 特性门槛重编至 `> 11`；重号 `48 / 59 / 104 / 108` 全文消歧并登记在途远端分支 `128–131` 及待重编至 `132+` 规则。

2026-11-16 新增 [ADR 133：全端统一 Rust Core 与双宿主融合终局架构](./133-unified-rust-core-and-dual-host-architecture.md)（`Accepted`，A 级决策，实施与发布验收另记）：确立后续以 Rust Core（`crates/peer-*`）为唯一底层核心、Desktop 退薄复用同一体系并叠加桌面专属效果；按 [ADR 54](./54-open-runtime-public-packages-and-release-policy.md) 回退条件正式触发 `@peer-agent/runtime-core` / `@peer-agent/runtime-sdk` 退场（方案 B：不另建 JS 薄壳运行库，外部嵌入走 `peer acp` / `peer exec` / Rust crate，npm 长期只保留 `@peer-agent/cli` 与 `@peer-agent/protocol`）；按 ADR 129（在途 `PR #133` `129-native-rust-cli-and-ratatui.md`）§2.6 升级 Desktop 消费原生核心终局，冻结 TS 双轨回填并明确对在途 `PR #132` 与 `PR #133`/`PR #327` 的收口边界；同步更新 `128–132` 占号并将后续可用号顺延至 `134+`。

2026-11-25 衔接已接受的 `ADR 134`（Desktop Bot 壳层导航与 Touch Bar，已在 `Peer-Agent` `codex/native-rust-cli` 落地）并新增 [ADR 135：自然绘本猫形象体系、主对话内联任务流与可插拔 CLI 执行器架构](./135-editorial-cat-avatars-inline-worker-stream-and-pluggable-cli-executors.md)（`Accepted`，A 级决策）与配套 [工程实施文档](../specifications/adr-135-implementation-design.md)：确立路线 A 8 只自然毛色绘本猫（兼容既有 `BOT_AVATAR_SHAPES`/`BOT_AVATAR_COLORS` 协议契约）、自家小猫 CLI 优先的 `ExecutorIcon` 与防“猫套猫”角标规则、侧栏 Bot→活跃任务树（去黑块/去行内重验/按需搜索）+ 主对话流无边框单行任务动态 + Touch Bar 轻量化三位一体流转模型、抽屉细节收口，以及阶段 2–4 基于 Rust `WorkerExecutor` trait + Worktree 隔离 + 统一 Verifier/Evidence 闭环的多 CLI 执行器架构。

2026-11-25 同日新增 [ADR 136：下线 Qoder（本机 CLI）模型渠道与 Gemini OAuth 链路](./136-retire-qoder-cli-provider-and-gemini-oauth.md)（`Accepted`，A 级决策）与配套 [工程实施文档](../specifications/adr-136-implementation-design.md)：确立全仓彻底移除 Qoder 本机 CLI 模型渠道（连同 6 个 Rust 加密 crate 与 `@qoder-ai/qoder-agent-sdk`）与 Gemini OAuth / Code Assist 链路，强制保留 Skills「Qoder 市场」与普通 Gemini API Key 渠道，并规定遗留 `llm-providers.json` 的安全降级边界。

2026-11-25 新增 [ADR 137：联网只读任务的独立核验下限与核验准备失败回执](./137-web-research-verifier-floor-and-preparation-recovery.md)（Accepted）。A 级修订限定联网只读会话的独立核验下限，B 级修订让委派核验模型可更正已投影工具的准备错误，并同步 `spawn_session` 的 `model_review` 描述。候选与复验见原文。

2026-11-26 新增 [ADR 138：主 Bot 统一唤醒直投、同 Worker 全生命周期续作与自然回复静默契约](./138-project-bot-unified-scheduling-followup-and-natural-reply.md)（`Accepted`，A 级决策）与配套 [工程实施文档](../specifications/adr-138-implementation-design.md)：吸收 `stablyai/orca` 的核心编排与回复范式，确立主 Bot 自然 Final Message 即回复 + `NO_REPLY` 静默防闪烁协议、`WakeEnvelope` 唤醒整包直投、同 Worker 全生命周期 `message_session(followup)` 原地续作与安全降级、`SessionSupervisor` 单真源终态发射（Watchdog 收窄为纯非终态停滞观测）以及增量上下文指纹与限额 `FailureHold` 策略；局部修订 ADR 80 / 88 / 94 / 95 / 111。

2026-11-26 新增 [ADR 139：Worker 单步推理重试、用量缺失与原地恢复](./139-worker-inference-resilience-and-usage-recovery.md)（`Accepted`，A 级决策）。本决策细化 ADR 30 的 Rust Core 单步重试、ADR 83 的冻结模型绑定及 ADR 138 的原地续作准入。项目主人已审定 D1–D4，已授权 Wave 2 A 级实施。代码落地与发布验收另行核实，后续可用编号顺延至 `140+`。

2026-11-27 修订 [ADR 58：本地 Skill 范围与工作空间挂载](./58-local-skill-scope-and-workspace-mounting.md)（项目主人已确认，维持 `Accepted`）。市场候选、主进程准入与「已安装」视图统一消费有效的 Bot 及经典兼容目标集合。Bot 模式的一次多选安装复用同一份已校验包，逐目标复核、写入和回执。代码落地与发布验收另行核实。

2026-11-29 [ADR 140](./140-bot-layered-readable-memory-and-long-term-governance.md) 正式转为 Accepted。项目主人接受全部 D1–D5，详见 [正式回执及 v2 补充裁决](./140-bot-layered-readable-memory-and-long-term-governance.md#54-项目主人正式接受回执2026-11-29)。v2 采用 Markdown 真源与独立 SQLite 治理，替换旧记忆装配、编辑和整理方式。按 §5.3 同步关联 ADR、记忆架构文档与现行替代关系。同日录入[产品形态与交互体验规范](../specifications/adr-140-memory-experience-and-interaction.md)，明确单项目及多项目的通道 C 达阈值只进入待审。Peer-Agent 代码、迁移与运行门禁另记。

## 原生 CLI 迁移（2026-11-14）

用户已接受原生 Rust / Ratatui 三份迁移决策并授权按 P0→P1 自测后持续实施，最终无 Bun/Node sidecar。评审稿原编号 116–118 与本页既有 ADR 冲突，改登记为 129–131；既有 116–118 不变，ADR 128 为另立的 Proposed 设计。

| 编号 | 文件 | 状态 |
|---|---|---|
| 129 | [原生 Rust CLI 与 Ratatui](129-native-rust-cli-and-ratatui.md) | Accepted，2026-11-14；实现 / 验收另记 |
| 130 | [有界内存与历史](130-bounded-cli-memory-and-transcript.md) | Accepted，2026-11-14；预算待实测 |
| 131 | [跨语言契约、数据与恢复](131-native-cli-contract-storage-and-recovery.md) | Accepted，2026-11-14；2026-11-15 A级补充用量恢复；2026-11-16 A级补充 Helper 条件提交及加密模型 OAuth 刷新意图，未知保全与跨宿主兼容闸；2026-11-17 A级登记原生受管child的canonical pending身份与语义floor13，保护只读任务恢复；2026-11-18 A级补充普通 recover --session、目录FD排他恢复与窄token，原未知和停稳/账本边界保留；实现 / 恢复另记  macOS稳定起点/旧记录保全实施前已登记   2026-11-18 A级补充原生 Skill 准入、挂载当前性与同会话正文检索   2026-11-18 A级补充原生 Hook 子进程、原 Tool Call 与保守恢复；同日登记委派 Work Hook 原 dispatch、持久化最低版本与停稳恢复、原 Tool Call 消息身份与 Post 前返回持久化 |
| 132 | [MCP Vault 与原生 OAuth](132-mcp-vault-and-native-oauth.md) | Accepted，2026-11-16；MCP Helper 命名空间、旧凭据迁移、不可变 slot 与刷新意图；同日A补充execution内存epoch和原grant/Context续行。实现 / 验收另记 |

2026-11-14 同日澄清 ADR 131 §1 的同号引用：`104-bot-capability-visibility.md` 仍未接受；`104-progressive-interaction-and-coordination-storage.md` 已接受的 writer fence / 恢复契约保留。未移动既有边界。

2026-11-14 NR-03：ADR 131 增补 canonical budget nativeRecorder v1 可选合同与原生停稳观测 Adapter；只证明 runner 死亡且无开放句柄，unknown/权限/Evidence/claim 收口要求不变，实施及验收另记。

2026-11-14 NR-03 复核：ADR 131 补充真实 Provider 创建结果/Evidence/dispatch 已确认后，同 owner 的 missing file claim 身份确认；保留 unknown/closure/外来身份阻断，schema 不变。

2026-11-15 ADR131/57: A-level historySelection v1, projector3 and capacity boundary binding supplement precedes implementation. Legacy markers retain suffix semantics; compatibility/recovery acceptance is tracked separately.

2026-11-17 NR-04：ADR131在实现前登记Qoder本地凭据/目录原生密码格式、严格有界解封、第三方只读身份及真实SDK互操作验收；不捆绑/运行JS或WASM引擎，完整Qoder Provider与P4仍另验。

2026-11-17 NR-04：ADR131补充Qoder只读账户/来源身份、原生运行时认证封装、公钥兼容加密和COSY签名、专用encoder与既有Host/Network接线；逐项验收完整Provider，不把正常首环或格式Module称为P4完成。

2026-11-17 ADR131 Qoder实施前对照补充：官方prepareInferRequest的COSY envelope requestId是独立随机UUID，不是正文request_id；维持每次物理发送认证准备，不借该标识重放或结算工具。

2026-11-17 NR-04 ADR131实施前补充：Qoder旧JSON/Bearer方言、三个环境token优先级、metadata/config驱动分支和只读来源read set；不在错误后降级/换号，不改许可、Evidence、账本或unknown恢复边界。

2026-11-17 NR-04 ADR131实施前补充：Qoder队列/重复/瞬态/连接重试归Host逐尝试计费和预算准入；冻结非身份正文、刷新请求身份/签名、等待续约/取消与历史版本复核，不重放本地工具或重启续发。

2026-11-19 NR-04 ADR131 实施前补充：普通 headless 使用已结算的本轮创建与 canonical Goal 版本触发原自动 inspect，同批后继按实际提交版本派发，复用只读 Explorer 与停稳。运行推进、核验和 P4 总闸分别验收。

2026-11-19 NR-04 ADR131 实施前补充：普通 headless Runner 将模型续推、同 stream 任务更新、只读检查及真实停稳绑定到 canonical Goal，沿现有 Source、工具授权与完成门。

2026-11-19 NR-04 ADR131 实施前补充：普通 headless 独立 Verifier 复用只读 Host，真实引用绑定父 Goal 与 stream，报告按来源版本保存，父宿主停稳后复核完成门。ADR93、103 仍持有续接与返修责任。

2026-11-19 NR-04 ADR131 实施前补充：普通 headless 沿既有 `modelReviews` 保存且复核独立 Verifier 的标准级判断，通过当前修订和原核验身份留痕。

2026-11-19 NR-04 ADR131 实施前补充：普通 headless 自驱 Goal 沿 ADR93/95/103/116/117，在当前独立失败核验上记录同一宿主的有界返修、真实派发和续审；原停稳、授权和 unknown 边界保留。

2026-11-19 NR-04 ADR131 实施前补充：普通自驱 Goal 的确定性验收缺口沿既有核验行记录检查来源，机械检查和模型核验共享原返修额度，完成仍要求新独立核验与真实停稳。

2026-11-19 NR-04 ADR131 实施前补充：按 ADR34、108-cli-basic-shell-commands、116 接通会话删除，对确切确认范围登记持久级联与原锁的所有权，保护未结算事实及外来锁。

## 统一 Rust Core 基座的桥接历史（2026-11-22 建档）

用户接受 Classic 先行的统一基座架构方案并授权先落 A 级设计决策再按 C0–C3 分阶段实施：以单一 `peer` 原生二进制暴露跨平台 `peer core --stdio`（后续演进至本机 UDS / Named Pipe 共享 Daemon），经双向有界 JSON-RPC 2.0 统一驱动 Desktop 与 CLI，并通过 `ExternalRpcProvider` 保持 Desktop 专属能力仍走唯一 `Capability Provider → Manifest → Runtime Projection → Tool Call → PermissionGrant → Evidence` 主链。

| 编号 | 文件 | 状态 |
|---|---|---|
| 133 | [统一 Rust Core 基座与 Desktop 接入架构（Classic 先行）](133-unified-rust-core-and-desktop-bridge.md) | Superseded，2026-11-29 由 [终局 ADR 133](./133-unified-rust-core-and-dual-host-architecture.md) 取代；历史记录为 C0–C4d 全部完成（C4d `3559a986` 退役 Desktop TS Agent 内核并整体收敛至 Rust Core，取代 C3b–C4c 过渡期 `PEER_CORE_CLASSIC=0` TS 回退条款，保留 `PEER_CORE_DAEMON=0`、`fallbackToStdio` 与 `--standalone`） |

## 原生 CLI 迁移补充登记

2026-11-23：新增 [ADR134 侧栏任务层级、全宽任务工作台与输入框一体化动态 Touch Bar](134-sidebar-tasks-fullwidth-workspace-and-composer-touchbar.md)（A/B 级，用户已确认原型与实施契约；部分修订 ADR 84 壳层任务入口，保留 ADR 80 一对一模型与 ADR 110/124 唯一 `followUp` 投影）。

2026-11-19：ADR131 登记普通 `peer-ts` 前台 Shell 的同一 `shell_session` 记录。旧宿主先持久化原授权、启动与本次命令绑定，凭原进程组消失结清句柄；新版读侧保全旧宿主未证明停稳的记录，后台 Shell 与冷恢复权限保持原范围。

2026-11-18：ADR131 登记普通 Goal 创建、任务更新和只读 Explorer。沿既有根锁、canonical 文件及同一个会话执行 owner，保留 Plan 批准闸。Explorer 的独立历史、派发、报告及取消沿真实证据和停稳契约，部分提交保全并阻断未经核对的重放。

2026-11-18：ADR131 登记普通 Goal 查询的会话范围、canonical 计划与 Runner 复核、实际 TS 工具契约及原生 Tool Result 回读。显式 ID 查询收紧到同会话。

2026-11-18：ADR131 复核普通显式 Goal 的文件与 Shell 准入。真实旧包拒绝无计划写入，原生候选实测产生文件效果。以 canonical Goal 及原会话、实际目录核对准入，沿原 Grant、Evidence 和停稳边界收口。

2026-11-18：ADR131补充真实旧 TUI v3 设置的 Native 显式执行读取规则，普通和 Work 继续以各自已有授权真源为准。

2026-11-18：ADR131补充原生压缩摘要输入的单项和总量预算及原文回读规则，保留 canonical、Tool Result、冷读重计数和恢复契约。

2026-11-18：ADR131登记委派 Work 后台 Shell，同执行原启动 Evidence 后继续派发，定向停止沿原资源和实际 owned handle。

2026-11-18：ADR131登记委派 Work 持久 Shell，经原 attempt 与 pending Tool Call 保存解释器和本次许可，原 claim/Registry 停稳，coordination-v2 semantic floor 15 防止旧宿主误写。

2026-11-18：ADR131沿65/116/129登记原生后台 Shell。启动回执、现有 native process/handle、定向停止与最终停稳由同一 Host 持有，前序 Grant、scope、unknown 及其他执行隔离不变。普通 handles 兼容和委派 fence 分别验收。

2026-11-18：ADR131根据公开 `exec` 双后台红例修正同一执行的 pending 准入。只接受原已确认的 Running Shell 启动、完整进程镜像、原 Grant 与 Evidence；其他挂起、未知及跨宿主准入维持保护。

2026-11-18：ADR131依据真实旧 Shell Session 与 `b1490f69` 原生包登记持久前台 Shell 的原会话串行派发、每次写入授权、独立命令事实与空闲句柄、实际停稳和未知保留。

2026-11-18 ADR131 记录持久 Shell 句柄与短命令绑定的总约束，以及前台控制帧、内核目录证据和分步授权。

2026-11-18 ADR131 补充持久 Shell 的命令输出归属。实测有迟到的异步子进程输出混入下一条命令，公开入口要求独立输出通道。

2026-11-18：ADR131沿65/116/129复核 Shell 旧产物只读引用和有界写入。固定路径、目录/文件 FD、2 MB 正文及 64 KiB 预览、真实截断和原 owner 停稳不改 Grant/Evidence。保留公开入口的链接与 100,000 字节输出失败基线，持久/后台能力另验。

2026-11-18：ADR131沿ADR118 §17.3/§19、108-cli-basic-shell-commands和ADR129复核原生 `peer result`。原 profile、schema 5、发布回执/索引、真实墓碑与原可携带会话来源仍是事实来源；只读、有界，无新持久格式、模型执行、授权或 Evidence。B级移植前登记，旧实现与原生失败基线保留。

2026-11-18：ADR131按实际旧 CLI 冷读兼容复核原 WAL 与缺少 `-shm`。仅由同一只读 SQLite 恢复已有 WAL 的派生索引，主库/WAL 的版本和内容保全，无执行或写入事实。

2026-11-18：ADR131/76 在 ACP Store 修正前登记目标会话逻辑 sourceRevision 与事务整索引实际代的职责。原真实双会话零模型请求反例保留，禁止用旧索引覆盖其它行。

2026-11-18：ADR131在OS Adapter修复前A登记 macOS PROC_PIDTBSDINFO 微秒 epoch 的 macos-v2 起点、固定安全 libproc seam与旧显示时间记录保全；真实跨TZ活owner误接管反例已保留。未知/旧起点仍活时 Unproven，不伪造死亡/升级或杀进程；五字段schema/授权/Evidence不变，完整验收另记。

2026-11-18：ADR131在普通恢复实现前A登记 `recover --session`、原目录FD排他恢复 guard 与窄token；无新持久格式或普通派发权。完整 owner/child OS 证明、原 Grant/Tool Result/Evidence 与已知账本分开核对；未知效果/starting/未知孤锁保全，不从文件存在推导成功，不以本入口替代 P4完整对账或旧宿主drain。

2026-11-18：ADR131在普通生产Host接线前B复核真实Conversation主体、同一ExecutionRegistry/credential epoch与loop/Provider；原Goal身份、access/Grant/Evidence/unknown和存储格式不变。普通Source以默认TS registry的实际section/hash对照，不用worker/测试Source替代；实际入口、旧宿主drain与P4总闸另验。

2026-11-18：ADR131在普通Host实现前A登记原Conversation metadata的runtimeExecution v1与真实Store metadata publication回执：普通conversation身份/owner、pending/用量/停稳/unknown，沿原锁/CAS及Grant/Evidence；保留ADR25每stream汇总和严格历史当前性，无假Goal/私有执行日志，旧已加载宿主drain及完整P4另验。

2026-11-18：ADR131在共享Context请求管线实现前B复核ADR55/56/57/65/76/129：同一计数/压缩/重试与用量事实捕获只依赖Host seam；Goal保留实际授权/预算/lease/MCP当前性，普通Host身份/持久执行仍另接，无新Source/格式/权限边界。

2026-11-18：ADR131在CI兼容证明修正前B登记：保留原失败和8b3ffbcf旧JSONL digest，以实际冻结旧writer↔当前Store重写取代仅靠当前源码未变的推断；原ADR118附件/游标/幂等边界不变，不宣称完整旧宿主drain。

2026-11-18：ADR131在共享原生turn loop实现前B复核ADR26/65/76/129的同一循环语义；Goal adapter保留实际权限/预算/存储/停稳与计费，普通默认不添隐式回合上限，不以抽出循环声称普通Host或P4完成。

2026-11-18：ADR131在普通会话 Store 接线前B复核既有v1流式sidecar与终态CAS；TS streaming写/清理共用原锁，部分提交保全并以新source核对原终态patch恢复，不新建执行日志或权限真源，普通Host/P4总闸仍开放。

2026-11-18：ADR131在普通 Runtime 接线前B复核 typed mode 投影与 capability allowlist 交集，先冻结真实 TS helper/隔离 Host 向量；既有 Goal 显式选 mode，不新增授权/存储路径，普通执行与 P4 另验。

2026-11-17：ADR131在计时修复前保留并行Git超时，按既有约定区分工具spawn起15秒累计窗口与Probe原绝对10秒总时限；spawn前Host准入单独有界，不提高预算或放宽unknown。

2026-11-17：ADR131沿ADR65/76/129复核共享Provider执行接缝：调用事实不授予权限，原绑定Host端口校验；MCP未启动driver由原Host先登记owner再运行。B级解耦，不改原授权/存储/unknown边界，不以此宣称普通exec/ACP完成。

2026-11-17：ADR131在修正实现前登记Darwin快速退出child的登记时点：ESRCH仅允许保全完整身份并等待，不代表group absent；正常wait/组不存在与恢复定向kill的证明要求不变。

2026-11-17：ADR131在原生git_query实现前登记既有ADR106固定Git观察、共享owned child与原Probe窄边界、有界完整产物及动态读取scope的同Host批准/事实保真；不新增Shell/跨调用许可或unknown自动收口。

2026-11-17：ADR131在实现前登记旧CLI静态web_fetch原生迁移：逐跳授权/Network、压缩隔离与有界正文、真实截断/脱敏事实、legacy网页产物兼容和不可变回读、FD发布/配额/partial unknown；不接受Proposed ADR38或新增Browser能力。

2026-11-17：ADR131批量搜索B复核保留真实Grant与失败结果分离；undeclared硬退出继续保守保护原命名空间，同范围后续任务仍阻断、独立目录另验，不放宽unknown恢复。

2026-11-18：ADR131登记原生用户本地图片输入，沿原用户消息、模型预算与明确选择边界，新增显式 `exec --image`，不投影模型侧图片读取工具。

2026-11-17：ADR131实施前校正CLI实际可达集（view_image仅Desktop装配，图片附件仍须迁移），并登记既有batch_search原生Adapter、有界lane调度/partial/控制取消与同一Grant/Evidence链。

2026-11-17：ADR131附件接线前补充分离事实上下文8MiB序列化预算与固定1MiB权限/控制摘要预算；JS算法及授权不变。纯图片预检在ready→started之前，实际请求仍重检，不清旧control/unknown。

2026-11-17：ADR131在实现前登记已保存用户图片的原生请求准入：事实留在user分片，无本机/URL抓取，不可表达时在count/send前拒绝而非丢图，保持原预算、canonical选择与授权/Evidence边界；本地图片Provider及P4完整验收另记。

2026-11-17：ADR131实现前登记受管父目录创建：同一write_file/Grant，现存祖先协调claim，NOFOLLOW目录FD与实时授权复核，128层预算及首次效果后unknown保全，不扩大Goal/权限、不自动重放。

2026-11-17：ADR131在实现前登记模型侧结果编码、按原消息身份绑定的视图覆盖、历史观察受管材料化与sourceRevision复核；失败/stderr/Unicode保真、同字节count/send及压缩事实视图。原canonical/授权/Evidence/unknown不由视图改写，旧大历史与P4总闸另验。

2026-11-17：ADR131在接线前补充local.tool-result.read原生快照回读能力，经原Provider/Projection/Read Grant/Evidence，严格绑定实际会话并校验全文摘要；无任意路径、跨会话、缓存回填或执行重放。

2026-11-17：ADR131在实现前登记Conversation Store不可变工具快照、内容引用/流式校验、无覆盖发布和保留配额；大文件与模型结果副本、参数预算按v2资源迁移。原授权/Evidence/unknown政策不变；不以缓存逐出删除历史，不以当前工作区补旧事实，完整P4另验。

2026-11-17：ADR131在原生文件能力实现前登记五种既有Manifest操作、受管I/O任务与实时EffectAdmission复核、扫描/结果双预算及明确超限；ICU4X对照原locale排序/搜索。授权/未知恢复边界不变，大文件artifact与P4总闸另验。

2026-11-17：ADR131沿既有108-cli-basic-shell-commands在实现前登记只读doctor、会话目录与流式展示导出：独立于canonical模型历史，源版本复核、原子目标发布、原目标/会话保全和取消；复用有界JSON projection，不新增工具或授权/Evidence/Context来源。实现/大历史与P4总闸另验。

2026-11-17：ADR131/28的Grok原生实现按源前2d5e1cf实施于5182ad5e，并沿ADR108补齐原生shell补全。冻结原生tree29ea：387 Rust/148 Episode/291根1688互读/9PTY及featureless固定URL TLS工具闭环通过；最终仅另改CI总作业预算，前Mac45分钟超时和新CI待验均保留。device提示秘密字段反例与修正保留。未改变本地授权/Evidence边界，真实服务/安装drain与P4–P7仍待验，见实施账本和p4-native-grok-20261117回执。

2026-11-16：ADR131/28在Grok原生实现前登记device授权提示/有界轮询、实际scope与固定身份、既有Vault CAS和Grok专用兼容版本Module；仅原协议426受限再发一次。Model Provider不向本地能力授权，真实服务/安装drain与P4总闸另验。

2026-11-16：ADR132/131当前TS owned exchange、显式pending恢复与原生旧SDK缓存兼容按cf9540e实施于dc70fc3c；373 Rust/138 Episode原生门禁及最终TS投影67项聚焦通过，真实Provider/canonical预算保留unknown。安装drain/真实平台与P4总闸另验，详见实施账本。

2026-11-16：ADR132/131实施前A补齐当前TS MCP token发送前owned intent（含code交换）、一次提交回执、无工具认证重放和显式pending管理恢复；原生核对旧SDK issuer cache/实际token.scope。旧运行版本drain与全P4另验。

2026-11-16：ADR132原生自动刷新接线前B复核跨代旧凭据脱敏寿命与原64值/256KiB预算；epoch不持秘密。区分OAuth数值CONNECT与普通MCP域名CONNECT，不放宽地址或权限。

2026-11-16：ADR132/131实施前A补齐原生MCP运行时刷新、execution内存credential epoch与原grant/Context续行；仅受管真实发布推进，外部修改阻断；旧连接停稳后替换，工具不重放。TS预读发送guard/安装drain另验。

2026-11-16：ADR132/131实施前A补齐MCP加密刷新意图；同owner持锁publish推进binding，已登记后失败未知不恢复旧refresh；Rust与Desktop冷读阻断，显式原生重登恢复。旧预读发送者/drain及自动刷新grant延续另验。

2026-11-16：ADR132 OAuth数值连接实施复核：沿已接受地址/权限边界接SDK HTTP，64 DNS/32KiB头与原30秒/1MiB/256KiB约束、同一可信根、标准CONNECT upgrade和原域名TLS；失败不切路、不重放。B级接线前登记，实现验收另记。

2026-11-16：ADR132实施前A补充普通MCP统一Native Network策略、逐物理请求预检/dispatch与代理凭据脱敏；旧SDK默认fetch与模型专用策略明确区分。OAuth代理必须先批准IP再数值CONNECT并保留原TLS主机名，当前卡不放宽地址政策。实现/验收另记。

2026-11-16：ADR50按实际CLI迁移原生模型网络Module：逐请求macOS代理、原env/NO_PROXY、显式extra CA和受限OS信任查询，保留TLS及OAuth不重放；MCP地址策略不借本卡放宽。实施/平台验收另记。

2026-11-16：ADR131环境来源Adapter接线前补齐显式openai-compatible身份、原三字段选择/既有canonical四字段校验与独立env Chat编码；不把环境key注入文件渠道，不改变工具授权。

2026-11-16：ADR131 NR-04补齐OAuth提示重建与窄models reconcile恢复入口：真实Vault与metadata结果分开、无秘密影子库、不重放认证，提示变化不取代operational binding；status/models列表仍不写或解封秘密。实现/平台验收另记。

2026-11-16：ADR131 NR-04配置范围校正：原CLI models是列表，PEER_MODEL_*是独立环境配置；按原实际可达集迁移，撤回把Desktop全套CRUD新增命令列为P4前提的扩大解释。Store共锁、Vault条件恢复、原有功能与完整P4–P7验收不变。

2026-11-16：ADR28/131实施前A补齐原生models auth/logout/status，固定Adapter身份与S256/loopback，原凭据代CAS及真实Vault状态；纠正OAuth提示字段被误作准入真值。完整配置写入/恢复和升级drain仍待实施，不新增工具授权。

2026-11-16：ADR0001/131同日A补强：模型OAuth须前置CAS加密刷新意图，唯一刷新者才发远端请求；未知结果保全并阻止旧refresh自动重放。完成仅提交自己的意图代；旧预读token宿主仍须迁移并通过drain/升级兼容闸，不宣称新增字段解决全版本并发。

2026-11-16：ADR131 NR-04补齐模型配置共享mkdir锁、严格有界读取、未知字段/CAS/原子提交和损坏保全；配置/Vault联合事务与旧宿主drain须独立验收，不因文件锁宣告完整P4。
2026-11-16：ADR28/`48-provider-model-options.md`原生移植前A校正：订阅采用当前生产内置权威模型目录（替代旧gpt-5前缀/远程fallback文字），选择值沿当前Protocol标量类型，有限select投影预算；订阅Responses不发送max_output_tokens，off/default采用原有CLI语义。普通API-key与权限边界不变，实现/真实模型验收另记。

2026-11-16：ADR0001/131实施前A修订：原生模型OAuth可协商Helper v1快照/条件写入，原Vault nonce作为opaque记录revision，迟到刷新不能覆盖轮换或复活删除。旧四action/密文格式/权限不变，缺feature在远端刷新前拒绝；模型配置写入与提示投影仍须单独验收，不冒充P4完成。

2026-11-16：新增 [ADR132 MCP Vault 与原生 OAuth](132-mcp-vault-and-native-oauth.md)，先登记 MCP Helper 命名空间、v2 元数据与不可变 slot 提交；取代 ADR32 的新写入 safeStorage / plaintext fallback。实现及验收另记。

2026-11-16：ADR131补记MCP Streamable HTTP的有界控制回复和双向请求id区分；属ADR31已有双向协议的B级补齐，不新增能力或授权路径。

2026-11-15：ADR131 增补 NR-04 原生 MCP dispatch 与停稳观测，实施前登记可选 nativeMcp handle 身份、初始化后实时复核和 unfenced external 对账。授权、可见性、Evidence 与既有人工收口政策不变；实现/验收另记。

## 委托任务核验下限（2026-11-25）

[ADR 137：联网只读任务的独立核验下限与核验准备失败回执](./137-web-research-verifier-floor-and-preparation-recovery.md) 修订 ADR 88 §7.1。请求联网搜索或抓取、未请求交互结果发布的只读会话按验证闸门（叶子证据）交付，独立核验记 `not_required`，`model_review` 如实列为未经独立核验且不阻断签收。委派核验员在已投影工具的准备失败后收到未派发结果，可更正参数。真实权限拒绝仍立即结束核验。ADR 131 NR-04 的独立核验要求适用于普通 headless Goal Runner。

| 编号 | 文件 | 状态 |
|---|---|---|
| 137 | [ADR 137：联网只读任务的独立核验下限与核验准备失败回执](./137-web-research-verifier-floor-and-preparation-recovery.md) | Accepted，2026-11-25。实现候选 `Peer-Agent` `8451826c` 已推送，分支为 `PeerAgent/pa/research-verifier-floor`，未并入开发线、未经安装版验收。 |

2026-12-04：[ADR 87 · RC 51 回复 Trace 渐进披露](87-user-turn-live-process-presentation.md#2026-12-04--rc-51-回复-trace-渐进披露)细化过程展示、既有 Trace 持久化接缝与可选计时，关联 ADR 97、138、145。

2026-12-07：[Item #228 方案 B](134-sidebar-tasks-fullwidth-workspace-and-composer-touchbar.md#item-228-plan-b-2026-12-07) 修订 ADR 134、135、147、148 与 [ADR 87](87-user-turn-live-process-presentation.md#item-228-continuous-trace-2026-12-07)。退役主对话顶栏横向任务书条和输入框上方汇总条；右侧工作现场是任务书、产出、自动化与统一历史的唯一总账，收起态仅用中性数字徽标。同一可见回复的多段执行并成连续时间轴，全量开关为「全部事件」/「All events」。项目主人已批准设计稿并启动施工，代码与发布验收另记。不新增决策文件，当时页头分桶仍为 145。

2026-12-07：新增 [ADR 158](158-conversation-rendering-2-0-inline-sandbox-html-and-100x-streaming.md)。会话区渲染、内联沙箱 HTML/SVG/Mermaid/KaTeX 与流式性能以该篇为唯一权威。审批与决策卡保持原生绘制，沙箱不得放开 `allow-same-origin` 或网络。页头分桶合计 146，当时下一可用编号 159+。Phase 1/2/3 实现与发版验收未完成。

2026-12-08：新增 [ADR 159](159-matter-first-collaboration-bus-and-file-backed-handoff.md)。Matter-First 协作总线、宿主文件化交接与五个协作原语以该篇为权威。页头分桶合计 147，下一可用编号 160+。Phase 1–3 实现与发版验收未完成。同日修订 ADR 138、141、143、144、145、147、148、150、151、152、154、155、158。
