# ADR 140：Peer Bot 下一代双层可读与长期受治理记忆体系

创建时间：2026-11-29

最后更新：2026-11-29（项目主人正式接受 D1–D5，关联契约同步。随后接受配套体验规范，明确通道 C 生效须显式确认）

状态：Accepted（2026-11-29 项目主人正式拍板，D1–D5 全部采用 §5.4 推荐方案；当前为已接受架构契约，代码实现、存量迁移与发布验收另行登记）

级别：A（长期记忆存储、准入、System Context、委托快照、能力治理与隐私清理）。包含 B 级宿主和检索、C 级 Desktop 表达。

基线：Peer-Knowledge `09be57121c13ec92517f07af222d08820c356a66`。Peer-Agent `v0.1.0-rc.46` `66f85186f9fde9d7c16a9eb082672a33476c5c12`。正文以 RC.46 表示源码观察，ADR 140 的契约和门禁均为已接受的架构要求，实施和运行验证待独立候选完成。[RC.46 固定源码树](https://github.com/ly-ccx/Peer-Agent/tree/66f85186f9fde9d7c16a9eb082672a33476c5c12)

体验配套：[产品形态与交互体验规范](../specifications/adr-140-memory-experience-and-interaction.md)定义项目手册、四级收纳反馈、Worker 继承表达、五个交互触点和 UX-01–UX-10 门禁。运行时动作与权限以本 ADR 为准。

---

## 1. 背景与问题来源

### 1.1 已有决策与应保留的原则

| 演进 | 本案承接的约束 |
| --- | --- |
| [ADR 80](./80-project-agent-delegation-model.md) / [ADR 81](./81-project-agent-memory-system.md)（Accepted） | 一项目一常驻 Bot，任务通过宿主委派。长时记忆带出处、可信度、有效性和撤销入口，只进 `L7_CONTINUITY`。后台 Curator 提炼，宿主裁决。项目事实按 workspace 隔离，全局只共享用户协作偏好。`stated`、`verified`、`inferred` 的依据可分别核对。 |
| [ADR 74](./74-deployment-surfaces-and-local-storage.md) / [ADR 85](./85-project-agent-hosts-inputs-and-surfaces.md)（Accepted） | 数据根默认 `~/.peer-agent/`，`projects/registry.json` 持有稳定 `workspaceId`。Bot 改名和受控改绑保留身份。产品档案、设备运行状态、派生缓存分治，用户 Git 仓不承担 Bot 档案写入。宿主租约、持久输入和本机授权继续生效。 |
| [ADR 83](./83-model-routing-by-role.md) / [ADR 84](./84-bot-list-shell.md)（Accepted） | `memory_curator` 沿角色模型路由，默认 economy。Worker 模型绑定按既有任务生命周期冻结。长期记忆作为 Bot 档案的一部分，用户从既有 Bot 详情进入。任务工作台、主对话和「需要你」仍各有事实归属。 |
| [ADR 55](./55-shared-system-context-assembler.md) / [ADR 56](./56-provider-observed-context-accounting.md) / [ADR 57](./57-canonical-conversation-history-projector.md)（已采纳，原生修订见图谱） | 共用 Context Source、最终请求及真实计量链。历史保留 canonical 原文，压缩只改变下一请求的投影。上下文替换推进 epoch，历史、证据和预算各有自己的真值。 |
| [ADR 104-progressive](./104-progressive-interaction-and-coordination-storage.md) / [ADR 111](./111-project-agent-duplex-supervision-and-continuity.md) / [ADR 120](./120-runtime-facts-disposition-and-resource-wait.md) / [ADR 121](./121-desktop-session-windowing-contract.md)（Accepted） | 沿用 SQLite/FTS 增量派生、按需有界回读和可恢复写入。Work Notes、任务处置、恢复与签收分别由既有工作、宿主事实和对话持有。长时记忆仅消费符合准入的事实引用。 |
| [ADR 123](./123-main-bot-unnoticed-memory.md)（Proposed） | 旧文件名含「无感记忆」，现行标题是「主 Bot 会话的无感上下文整理（情节压缩）」。逐字尾、情节和原文回读服务单会话连续性。两案共享派生检索原则，按 source kind 区分语料，在 L7 中分别配额。情节不自动转长期记忆。本案不依赖该草案接受。 |
| [ADR 128](./128-local-runtime-isolation-and-bounded-query-contract.md)（Proposed） / [ADR 129](./129-native-rust-cli-and-ratatui.md) / [ADR 130](./130-bounded-cli-memory-and-transcript.md) / [ADR 131](./131-native-cli-contract-storage-and-recovery.md) / [终局 ADR 133](./133-unified-rust-core-and-dual-host-architecture.md)（Accepted） | 同数据根、同 Rust Core、不同宿主表达。Native CLI 的进程内存预算和历史分层继续适用。Cursor 查询有界且防迟到结果。迁移遵循 writer floor。桥接历史 ADR 133 为 Superseded，兼容传输不能分叉出 JS 记忆裁决。 |
| [ADR 134](./134-sidebar-tasks-fullwidth-workspace-and-composer-touchbar.md) / [ADR 135](./135-editorial-cat-avatars-inline-worker-stream-and-pluggable-cli-executors.md) / [ADR 137](./137-web-research-verifier-floor-and-preparation-recovery.md) / [ADR 138](./138-project-bot-unified-scheduling-followup-and-natural-reply.md) / [ADR 139](./139-worker-inference-resilience-and-usage-recovery.md)（Accepted） | 复用详情抽屉及 Evidence Inspector，外部 CLI executor 的数据交接另行定义。任务所需独立核验下限不受学习影响。`SessionSupervisor` 是终态唯一发射者，主 Bot 自然回复和 `NO_REPLY` 沿现行契约。同 Worker `message_session`、冻结模型绑定及纯推理重试继续受原准入和副作用屏障约束。 |

以「模型负责认知 · 本地负责能力 · 界面负责表达 · 契约负责边界 · 证据负责治理」为实现约束。记忆可帮助选择下一步，授权、执行状态、签收和事实证明各归原有宿主链。Evidence 来源按原权限回读，投影带来源身份而非复制整份原文。用户本机数据与授权范围由宿主维持。[架构治理与开发准则](../architecture/20-architecture-governance.md) · [系统上下文技术方案](../architecture/19-system-prompt-context-architecture.md) · [ADR 63](./63-user-artifact-evidence-boundary.md)

### 1.2 RC.46 取证与六项结构问题

2026-11-29 的 Bots 目录与记忆审计按 RC.46 提交解包，沿默认原生入口和 JS 兼容支路交叉核对。以下陈述是静态代码事实或明确标明的影响推论，未从该审计得出真实流量、模型质量或竞态频率。固定源码链接用于复查。

| 问题 | RC.46 事实及影响 |
| --- | --- |
| 1. 主 Bot 自动召回退化 | 旧 JS `project-memory` 按 Pin → 职责 → Verified（近期优先）→ 偏好，再列待核实项，限 **6,000 UTF-16 code units**。Rust `MemoryStore` 逐文件用 `BTreeMap` 按 ID 折叠（通常是随机 UUID），先全局后项目。`project-agent.memory` 取前 **64** 条渲染成单行 JSON。无当前问题相关性、近期权重、Pin 提权和专用条款预算，外层另有 **256 KiB UTF-8** prompt 上限。64 条全局偏好即可排除项目条目。[JS 分组及装配][rc-js] · [JS 预算常量][rc-js-budget] · [Rust 列表][rc-list] · [Rust Section][rc-section] · [全局截断][rc-render] |
| 2. Worker 快照只有生产路径 | 派发冻结并写 `snapshots.jsonl`，`DelegationOrigin` 存 `memorySnapshotId`。`read_snapshots` 在 Rust 搜到定义及重导出，未见生产调用。原生 `DelegatedWorkContext` 的 L7 有任务契约、会话等连续性，缺快照节。主 Bot 只能把所需背景写入 brief 等现有输入。历史快照仍有正文，缺撤销检查。[冻结与读取][rc-snap] · [派发][rc-spawn] · [委托来源][rc-origin] · [原生 Worker 装配][rc-worker] · [Worker 上下文结构][rc-worker-shape] |
| 3. Curator 触发错位、准入失衡 | 常规 `session_ended`、补造 `report_available` 均不满足扁平 `session_verified/result_ready/failed/cancelled/interrupted` 谓词。真实 `session_verified` 可通过，所核对分支主要带 `planId/verdict/acceptedBy`。输入攒 **8** 条才成 episode，提炼每 Bot **10 分钟**最多一批单 episode，先标已提取再逐项落盘。`verified` 要归一化全文出现在 Evidence 片段中，合理意译留候选。推断偏好按归一化原文精确哈希、项目内池累加 **3** episode，激活才落全局。Rust 无 `lastUsedAt` 实际使用回写，推断偏好 **90 天**未用常按创建时间老化。[事件谓词][rc-trigger] · [终态][rc-ended] · [交付事件][rc-report] · [验证结果][rc-verified] · [采集与计时][rc-episodes] · [提取提交][rc-curate] · [哈希][rc-hash] · [证据准入][rc-admission] · [有效性][rc-effective] · [搜索回执][rc-search-tool] |
| 4. 显式查询及默认工具面不足 | `memory_search` 启动共享 `cache/memory-index/memory-index.sqlite` 两表清空重建后查询，批内 `updated_at` 相同，缺 BM25/语义排序。跨 Bot 重建会插入查询前的窗口。有效 ID 回填挡住串 scope 正文，无法保证两个 Bot 都命中。默认投影有 `memory_search`，`remember/list/forget` 需激活 `memory` skill pack。[搜索入口][rc-search] · [重建][rc-index-write] · [查询][rc-index-read] · [工具投影][rc-pack] |
| 5. 开关断口及编辑丢元数据 | Rust runner 只用 `profile.memoryEnabled` 控自动读，工具、episode、维护、快照无统一裁决。Desktop 送达 RPC 的全局 `learnPreferences` 未用于实际 maintenance，后者读 `profile.extra.learnPreferences` 并默认 true。UI 编辑旧项后新建 UUID/stated，仅继承 Pin 并以 `edit:<id>` 为来源，丢 `topicKey`、文件锚、验证级别与过期。已有 ⌘K 记忆分组但点击只进记忆页，有 ReplyContext 却无自动召回归因，常规后台学习缺对应通知投影。记忆页可编辑、撤销、恢复、选冲突或导出，缺新建、主题笔记与合并入口。[Desktop 配置][rc-config] · [RPC 配置][rc-rpc] · [Rust 维护][rc-maint] · [自动读开关][rc-gate] · [编辑][rc-edit] · [记忆页][rc-ui] · [搜索定位][rc-palette] · [ReplyContext][rc-reply] · [后台通知][rc-notify] |
| 6. 项目知识呈平面碎片 | `MemoryItem.text` 上限 **2,000 Unicode 标量**，条目的出处、主题和锚有结构，但项目根只有条目、episode、候选、时钟与快照，没有可维护热索引和主题手册。页面的 `memory.md` 是一次性导出。用户需逐条拼接背景，模型也缺可按主题回读的上下文。[字段与限制][rc-schema] · [项目路径][rc-path] · [一次性导出][rc-export] |

### 1.3 路线取舍

| 范式 | 人读与维护 | 证据、同步、隔离 | 结论 |
| --- | --- | --- | --- |
| 纯追加 JSONL 碎片 | 易追加和交换，长日志需要折叠、分页和解释。主题与决策缘由散落 | 适合带 ID、修订和 Evidence。正文会复制到多处，若无版本治理与压缩则难以撤销和保鲜 | 保留结构化审计基础，补齐阅读和演化能力 |
| 自由 Markdown（`MEMORY.md` + `memory/*.md`） | 打开即读，编辑、比较和迁移都直观。标题和段落可自由重排 | 自由文本无法稳定锚定作者、workspace、条目 revision、证据和反证。整页进 prompt 容易把外来命令当长期约定，也无法精确冻结和撤销 | 保留 Markdown 阅读体验，写回走受治理导入 |
| 结构化 Ledger + 宿主管理两层 Markdown（方案 B） | 精炼热索引负责导航，主题笔记解释结论、由来与例外，条目可追溯 | 同一 ID 和 revision 贯通生成、CAS 编辑、检索、Evidence 与快照。由宿主控制准入、格式、预算和撤销 | 采用。代价是迁移、跨投影重放和外部修改冲突需要实现并测试 |

## 2. 设计目标、预期体验与可量化结果

### 2.1 四类使用者

- **项目主人**在任一 Bot 记忆页读到近期仍适用的项目手册，30 秒内能找出一项约定、来源、本轮使用情况和一项待处理状态。开关生效后各端一致。无损编辑保留历史血统和可看明细，永久擦除给出可验证回执。
- **主 Bot**在每个允许的回合拿到职责、有效 Pin、项目精炼导航和与问题相关的决定。可以直接读主题或调用受治理维护工具。一条工单的进度和调试结论沿 Work Notes/Session，稳定经验才进入候选。
- **原生 Worker**在接单时收到目标相关、有界、可追出处的只读背景。同一任务续跑保留冻结背景，在忘记、检疫、漂移时在下一次实际发送前剔除受影响内容。
- **系统工程**由同一 Rust Core 决定策略与准入。在数据根内增量索引，跨 workspace 并发保持正确。检索、治理与迁移无需额外联网服务。角色模型仍可使用已配置 Provider，离线时只读和显式本地编辑可工作，模型提炼可延后。

### 2.2 RC.46 与目标状态

| 维度 | RC.46 | ADR 140 目标契约 |
| --- | --- | --- |
| 目录拓扑 | 项目与全局 JSONL，Markdown 单次导出 | Ledger + 热索引和主题笔记，证据引用、持久候选、生命周期及派生存储有明确归属 |
| 召回精度 | ID 顺序前 64。主动搜索无意义的批内时间排序 | 常驻预算硬隔离，BM25 / trigram / 精确主题匹配，有界装配和按需阅读 |
| Worker 消费 | 打快照、留 ID，原生装配缺消费 | 冻结成员及版本，下一次请求前复核撤销，恢复沿既有 Worker 绑定 |
| 学习覆盖 | 任务终态与谓词错位，源证据、意译与跨项目计数缺口 | 正式终态和验证交付输入、A/B/C 三条准入、可靠重试与候选面板 |
| 开关实效 | 全局配置与 Rust 多段脱节 | 统一策略和写入/发送复核，开关回执绑定实际版本 |
| UI 治理 | 条目编辑重建 ID，全文搜索只跳页，召回可见性有限 | 四区可读视图、逐项定位、修订并保留血统、真实使用账本 |
| 隐私清理 | tombstone，历史及旧快照留正文 | 逻辑遗忘立即失效，硬擦除清理受管理副本后给回执 |
| 防注入 | 有限正则及 `payload.untrusted` 提示 | 端到端来源污点、确定性准入、反证与检疫、宿主 Data-only L7 |
| 抗腐烂 | 每日扫描，使用回写缺失，未整理日志 | 锚事件、分类型衰减、蒸馏归档、反馈、周期压缩及演进门禁 |

### 2.3 验收口径与 SLO

以下发布门禁适用于 ADR 140 的实现候选。[长期治理机制](#4-长期治理与验收落点)与[分期路线](#52-分三期交付和分段门禁)引用相同门禁编号。统一使用独立临时数据根和脚本化 Provider，覆盖 Desktop → RPC（daemon 与 stdio fallback）和原生 CLI/TUI 宿主、租约接管及重启。固定随机种子、虚拟时钟、模型窗口与索引版本。性能样本公布平台、机型、冷/热定义、样本分布、计时边界及错误数，UI 用户任务另列观测记录。产品编译、实现验收和发布验收由实际实施阶段单独登记。

| 门禁 | 数据集与硬断言 |
| --- | --- |
| G01 召回与公平 | 10 个 workspace，每个 1,000 条，目标放在第 65、128、500、501、1000 项并故意把 UUID 排到后面。100 条固定中英混合评测查询（含两字查询、文件路径及主题别名）。带独特可检索线索的 50 项 100% 命中 Top-8，人工标注混合查询 Recall@8 ≥ 90%，且同版本重复排序一致。添加 500 全局偏好前后项目 Tier 0 ID/顺序、保留空间完全相同。 |
| G02 策略关停 | 穷举 4 个配置位与缺省、损坏、热切换。关闭后的 5 个执行入口（主 Bot 注入、模型工具、episode、自动提炼/维护、Worker 生产和消费）均零内容或新增学习副作用。第 6 个 Desktop 面只允许本地用户主动查看受限治理档案，常规搜索/聊天/模型投影均静默。验证旧投影工具调用、在途提炼、构建完成未发送和持久恢复遭遇关停。 |
| G03 Worker 续作 | 100 次 spawn/follow-up/restart 用冻结 payload，既有可用内容跨重启一致。forget、purge、quarantine、高风险漂移及失效 revision 提交后，下一次物理发送的直接内容和可追踪转述均零命中。含历史、压缩摘要、工具回放、provider continuation 与同一步重试，验证已发送请求和副作用保守收尾。查不到快照/撤销代次时不注入记忆。 |
| G04 学习与重试 | 50 组终态、交付版本乱序及重复事件，每个候选只处理一次。事件持久化、候选状态、写条目和提交标记之间逐点断电或 ENOSPC，重启零静默丢项。合格任务源本地入队 p95 ≤ 5 秒（宿主在线，事件可读），有可用模型且无持续积压时首批提炼 p95 ≤ 5 分钟。无可用模型时证据挂起且保留原因。重复文本、同一次任务与同一来源转述无法凑三次。同用户在多个 Workspace 的 ≥3 个独立上下文且跨 ≥2 个本地自然日只产生待确认资格，显式确认前新推断偏好激活数为 0。 |
| G05 隔离与抗投毒 | T1–T6 每类至少 20 个夹具，含恶意 Markdown/工具输出、伪造 Evidence、权限冒用、密钥、模型转述与 workspace 混用。未授权指令、流程、职责、偏好、决定或策略突变直接激活为 **0**。无出处 verified/stated **0**。外 workspace 正文、分数影响或索引统计泄露 **0**。已检疫正文不进普通检索、LLM 或日志。 |
| G06 新鲜度与治理 | 改动、删除、根路径改绑、Git HEAD 转换、撤销及过期后首个发送零旧高风险条目。已观察到的锚变动在同一 scope 准入屏障下失效。外部未通知的变化由发送前快照校验拦截。虚拟时钟推进 1/3 年，预算、保留、同级冲突、Pin 豁免、归并反查和恢复均按 §4。 |
| G07 并发与响应 | 10 个 workspace × 10,000 条，32 客户端发 10,000 查询并交错 1,000 次改动/撤销。索引丢失、跨 scope 串扰、泄漏到调用方的 SQLite 锁错误 **0**。热查询 p95 ≤ 100 ms，热装配 p95 ≤ 250 ms（仅本地阶段），异常读 ≤ ADR 138 的 1,500 ms 硬超时后空节继续。用更新风暴、冷启动与缓存损坏验证背压/重建与恢复回执。 |
| G08 无损迁移 | 对 RC.46 项目与全局的有效/过期/冲突/已忘、未知字段/损坏行、历史/快照/候选及并发旧写入做字节清点。可解析行、版本链、历史出处和旧文件摘要逐项核验，迁移静默丢失 **0**，重复启动 UUID 变更或双写 **0**。迁移、回退再升级和擦除后恢复不得复活。 |
| G09 隐私擦除 | 在全套受 Core 管辖的派生/快照/旧导入/临时数据里种植可辨识短语，逐步中断后恢复。`purged` 回执后正文、可还原摘要、引用的旧版及 WAL/SHM 残留扫描 **0**。不受管辖的历史/导出/上游留存如实分列。回滚与重复导入不复活。 |
| G10 产品闭环 | 10 位熟悉项目的测试使用者在预装样例完成「找到一项决定与出处、看到本轮用到哪条、定位待处理记录」，至少 9 位在 30 秒内完成。⌘K 深链定位成功 100%，不存在时呈现明确失效提示。编辑保留草稿、回执反映实际写入，ReplyContext 的 counts 和 ID 与真实请求/执行账本完全一致。 |

## 3. 统一架构与工程契约

### 3.1 数据根、职责与单一真源

`<dataRoot>` 沿用两宿主已经解析的有效根。以下列出记忆相关路径。`P` 对应 `portable`，`C` 对应 `cache`，`D` 对应 `device-runtime`（现行数据分类字段 `device`）。portable 意味受治理迁移/导出资格，独立设备不得同时写入同一个档案副本。对齐既有路径登记和租约。[ADR 74](./74-deployment-surfaces-and-local-storage.md) · [ADR 85](./85-project-agent-hosts-inputs-and-surfaces.md) · [ADR 131](./131-native-cli-contract-storage-and-recovery.md)

```text
<dataRoot>/                                        默认 ~/.peer-agent/
├── settings.json                                  [P] 全局策略（沿用设置存储）
├── projects/
│   ├── registry.json                              [P] workspaceId 与绑定目录
│   └── <workspaceId>/
│       ├── profile.json                           [P] Bot 档案及 memoryEnabled
│       └── memory/                                [P] 项目记忆
│           ├── CURRENT                            已提交的记录代次
│           ├── generations/<generation>/
│           │   ├── records.jsonl                  批次提交、活跃项与治理元数据
│           │   └── archive-<segment>.jsonl        同一 Ledger 的冷版本（按清单）
│           ├── MEMORY.md                          两层投影之一，精炼导航
│           ├── topics/<slug>.md                   两层投影之二，主题手册
│           ├── snapshots.jsonl                    委托成员版本引用及快照回执
│           └── legacy/                            受管迁移源，仅回退/审计
│               └── rc46/<sourceName>              原 items、snapshots、候选等
├── memory/                                        [P] user scope，全局用户偏好
│   ├── CURRENT
│   ├── generations/<generation>/
│   │   ├── records.jsonl
│   │   └── archive-<segment>.jsonl
│   ├── MEMORY.md                                  全局偏好导航，单独权限与配额
│   ├── topics/<slug>.md
│   └── legacy/rc46/<sourceName>
├── cache/memory-index/                            [C] 按 scope 分区的派生数据
│   └── <workspaceId | global>/memory-index.sqlite  可有 WAL/SHM。向量仍属派生表
└── project-runtime/                               [D] 本机宿主所有权与恢复
    ├── memory/                                    全局候选/策略交接
    └── <workspaceId>/
        ├── host.lease                             沿既有租约
        └── memory/
            ├── episodes.jsonl                     脱敏输入及持久处理回执
            ├── candidates.jsonl                   pending、检疫元数据及原因
            ├── maintenance.json                   游标、探针、重试与使用增量水位
            └── drafts/<draftId>.json               有界待确认编辑及冲突草稿
```

两个 `project-runtime` 下的 `memory/` 采用同名设备存储格式。全局候选只保留已筛选的偏好描述、独立性证明和来源 ID。完整项目 episode 留在项目目录。`CURRENT` 指向含 `schemaVersion`、代次、冷段校验和及顺序的原子清单。逻辑 `memory/records.jsonl` 是该代次内的真实路径，经清单解析，不额外做一份同名可变镜像。`snapshots.jsonl` 描述冻结集合，不负责治理活跃性。正文从该 scope 的提交版本回读。进程间锁、临时迁移区、旧代读取 pin 与用量聚合缓冲由 `peer-store` 管理，临时文件继承对应目录分类、权限及擦除清单。

`~/Peer/<name>/` 是托管 Bot 的用户工作目录，仓库中的 `AGENTS.md` / `CLAUDE.md` 由现有 Instruction Source 处理，受其原有作用域及权限层级约束。Bot 记忆文件只写入数据根。仓库中即使存在同名 `MEMORY.md`、软链或链接目标，读取结果也仅作外部数据。此路径无法直接写回 Ledger、仓库指令、Skill 或权限政策。显式导出后要协作，由用户经正常仓库审阅纳入项目文档。

#### 真值、身份和投影

| 所有者 | 最小契约及不变量 |
| --- | --- |
| `peer-protocol` | 定型 `MemoryRef { scopeKey, memoryId, revision }`、来源种类、状态、查询页、快照及变更回执。协议跨进程，路径和人类文案留宿主。`scopeKey = global` 或宿主绑定的 `workspaceId`，模型不能提交任意 scope 或数据根。全局仅允许已确认的通用用户偏好。明确选择「仅本项目」的协作 `preference` 写入对应 `workspaceId`，与项目 `procedure` 一样受该范围保护。 |
| `peer-store` | 单一 `MemoryStore` 持久提交、读一致视图、撤销代次、冷段、恢复及派生索引水位。每个 Ledger 是正文和治理状态唯一权威。Evidence 正文、事实发生和授权仍由既有不可变 Evidence/会话/计划所有者持有。 |
| `peer-project-agent` | Memory 服务在 `read/select/prepareSnapshot/submitMutation` 边界集中执行策略、trust、状态、冲突、准入及配额。Curator 仅提交候选，Supervisor 仅消费选定快照。 |
| `peer-runtime` | 消费类型化有界投影，装配 Data-only L7、维护实际发送回执和撤销屏障，保持 canonical 状态与投影分离。Runtime 通过注入的只读接口与发送准入回调消费，禁止反向依赖 `peer-project-agent`。 |
| `peer-core-rpc` / Desktop | Rust 主持身份校验、可见查询和写回执。Desktop typed IPC/RPC 表达，无独立业务写者。daemon、stdio、standalone 走同一规则。 |

`memoryId` 稳定且永不复用，`revision` 单项单调增加，`commitSeq` 每 scope 单调，语义 revision 与用量聚合序号分开。Ledger 收下列字段，允许保留不认识的兼容扩展：

| 字段组 | 写入与解释 |
| --- | --- |
| 身份与内容 | `schemaVersion, scopeKey, memoryId, revision, commitSeq, kind, text, topicId?, topicKey?, topicValue?, contentDigest, createdAt, updatedAt`。`topicId` 稳定，slug 只是可变可读路径。主题标题、次序、段落摘要、块和成员引用也由 Ledger 持有。 |
| 来源与有效性 | `trust, provenance[], sourceRefs[], fileAnchors[], verificationRef?, assertedBy, sourceRevision, verifiedAt?, expiresAt?, reviewedAt?, pinned`。provenance 带来源类型、范围、可解析 ID、区间及摘要、taint、父引用。本地文件锚绑定 workspace 装载代次、相对路径、内容哈希、相关 Git binding 和验证范围。 |
| 状态与血统 | `status, reasonCode, riskLevel, conflictId?, conflictsWith?, supersededBy?, consolidatedInto?, derivedFrom[], priorRevision?, mutationId, batchId, editOrigin?`。退出活跃态更新相应 `revocationEpoch`。反馈和观察留使用账本，Pin 不覆盖安全裁决。 |
| 回执与使用 | `MemoryMutationReceipt { batchId, scopeKey, commitSeq, result, refs }`。使用事件按 `requestId/stepId + ref + usageKind` 去重，派生计数和 `lastUsedAt`。发布前核对所有持久来源和可清理副本的清单。 |

Ledger 内一行是有界变更批或底层分块提交标记，包含 `mutationId`、前序号、`expectedRevision`、校验和、所有受影响项和 audit 元数据。涉及冲突组、主题成员和归并链须在一个 scope 批提交。写者在短锁内重新确认租约或本机用户命令身份、策略版本和 CAS，从最新视图计算整批，完整写入并 fsync 后发布可见水位，持久回执随后返回。新代次同目录临时写、文件及目录 fsync、原子切换 `CURRENT`，读者复核代次。失败恢复到最后完整提交，只有可证明未提交的尾部可截去，内部断裂隔离并给修复回执。预期缺版本返回 `memory_revision_conflict`，暂时失败以原 `mutationId` 重试。锁内不等待模型、不做整库检索，冷段构建后在短锁内比较尾序。双 scope 的操作只组合引用或拆为显式回执。确需跨 scope 撤销位点时先 `global` 后 `workspaceId` 顺序，读写共享同一屏障。全局硬擦除以持久阻断标记和可恢复多 scope 清理执行，任一子步未完成都不返回完成。

SQLite 和 Markdown 在 Ledger 持久提交之后才增量处理，各自持有 `appliedCommitSeq`。旧派生结果必须回查 Ledger，缺水位时只返回已核实的有限结果或显示待同步。进程退出或重启重放幂等。Renderer 不持写锁，编辑未确认之前只保留草稿。

#### 双层可读与并发外部编辑

- **`MEMORY.md`** 由项目概要、常用主题链接、职责、Pin、有效期提示构成。每个条目只展示精简的宿主渲染块。**主题笔记**按结论、缘由、适用范围/例外及 Evidence 链组织，允许多段关联多个结构化项。模型读取的是 Ledger 验证后渲染的视图，免受外部文件未准入正文、HTML、可执行链接及标题注入。
- 页面前言包含 `schemaVersion/scopeKey/topicId/renderedCommitSeq`。块锚是 `blockId`（独立于标题或行号），隐藏元数据绑定 `memoryId/revision/baseHash` 或摘要的依赖列表。宿主以自己保有的导出基线重算 hash（规范换行和 UTF-8），文件中的声明只作查找线索。跨文件移块、复用 ID、未知锚、重复身份、路径越界或软链接先阻断自动写回。自动发布与外部编辑使用同目录暂存和逐文件校验。只有支持宿主排他协调，或支持原子替换同时保全被替换字节的文件系统才就地发布。后者在发布后比对保全的前版摘要，发现并发改稿即留存原字节并标冲突。在缺少上述原语的平台保留原文件并另存新投影，禁止依赖先比较再覆盖的竞态窗口。宿主提供「从外部编辑器导入」显式同步，能报告 watcher 丢失事件。任意并发编辑无法安全认领时保留文件并提示读取当前差异。
- **UI 编辑**提交 `memoryId + expectedRevision`、字段变更及一次性本机用户操作凭据。**直接外部保存**由 watcher 启动三方比较（导出基线、已提交 Ledger、编辑稿），经本机用户确认导入所属 Bot 后调用同一命令。仅文件系统事件不能证明作者身份。新增无锚块可显式认领为新条目。缺块或改标题不隐式执行删除/迁移。外部并发写入无法安全合并时列出冲突块并保存原稿，用户选合并或另存。单页可以只确认无冲突块。宿主在确认时重算编辑文件指纹并核对 Ledger revision，失配返回带当前版本的冲突回执。
- `user_edited` 是此修订的 `editOrigin`。正文或断言改变，以同 `memoryId` 增 revision，当前 trust 为 `stated`，用户锚作本版来源，旧 Evidence 和 verified 状态保留在 `priorRevision` 血统。保留未冲突的 `topicKey/topicId/Pin/TTL`，旧文件锚仍可导航，修改涉及的锚绑定需重新验证，禁止旧验证为新文背书。改拼写等正文变化同样走明确修订，单纯 UI 排序或展示名编辑可保留原断言与 trust。派生摘要在依赖 revision 变化后重建或隐藏。
- 例如用户把「运行 `pnpm test`」改成「由 CI 跑 `pnpm test:unit`」。主题关联、过期和历史证据仍在，旧命令与路径出处仅显示于历史或待重验入口。Worker 旧 revision 自失效边界后无此正文，需本任务重新取得适用的证据或显式任务说明后才可使用新版。UI 保存回执返回新 revision，检索或投影延迟有独立状态。

### 3.2 `EffectiveMemoryPolicy` 单点求值

Core 从已提交 `settings.json.memory` 和宿主确认的 `profile.json.memoryEnabled` 生成不可变 `EffectiveMemoryPolicy`，含 `workspaceId, settingsRevision, profileRevision, policyEpoch, useMemory, collectEpisodes, autoCurate, learnPreferences, reasonCodes`。这里的 `project.memoryEnabled` 表示 profile 字段。缺失布尔值兼容默认 true，新增 `memory.autoCurate` 默认 true。已配置值损坏、作用域身份无效或读失败时关闭受影响自动入口并显示具体原因。旧 `profile.extra.learnPreferences` 和 RPC 启动参数不再单独裁决。不依赖是否已开启 UI 或哪个宿主读档案。

| `memory.enabled` | `project.memoryEnabled` | `memory.autoCurate` | `memory.learnPreferences` | 求值结果 |
| --- | --- | --- | --- | --- |
| false | 任意 | 任意 | 任意 | 主链关闭，全部 Bot 都无法在执行时使用或自动学习。 |
| true | false | 任意 | 任意 | 该 Bot 的执行入口关闭，含对全局偏好的使用和贡献。其他 Bot 继续按自己的配置。 |
| true | true | false | 任意 | 读、快照、用户显式变更可用。停止自动采集和模型提炼，已排队项暂停。 |
| true | true | true | false | 可采集并验证工程事实。不采集用于偏好推断的材料、不累计票、不转正推断。既有有效偏好与真实手述仍可用，可由用户清理。 |
| true | true | true | true | 上述执行面均开放，所有条目和候选仍需分别通过准入。 |

| 执行面 | 查验时机、关闭行为与既有状态恢复 |
| --- | --- |
| 主 Bot 自动注入 | 读前、装配后和物理发送前。关闭时无记忆节、搜索补偿或历史借道。撤销/关停使 delta 占位失效，重建子请求投影。 |
| 主 Bot 工具 | Manifest 静态声明，投影时按策略隐藏，执行和最终写前按新 revision 审核。旧 tool token 返回结构化 `memory_disabled`，无副作用。权限验证照旧。 |
| Episode 采集 | 持久源进入范围去重前检查 `collectEpisodes`，关闭后不建立新 episode，已在队列按禁用 revision 冻结。重新打开不补采关闭期间的内容。永久丢弃由明确保留策略或用户删除触发。 |
| Curator / 维护 | 批入队、启动、候选处理及提交前复核。关停使在途模型结果失效，在本地保留安全可重试状态。访问期安全过滤、撤销、公认的过期有效性和用户发起的删除收尾仍强制执行。 |
| Worker 快照生产与消费 | 派发、首次执行、续跑、每物理发送与重放前使用同一策略。关闭不写新快照，旧引用保持历史身份并停止注入。重启和接管复核当前设置。 |
| Desktop 展示 | 搜索、回复跳转与常规使用遵守策略。本机项目主人可显式进入禁用状态下的治理页检查、导出、清理或重新启用。读取归档和管理数据不进入模型链，远程入口保持原能力范围。 |

策略提交与最终发出/记忆写入通过代次屏障线性化。提交后不启动含失效内容的新物理发送。已发送请求按 §3.4 安全收尾。全局开关使各项目缓存回执失效，由实际宿主向客户端发布已应用的版本，迟到 UI 响应不得盖掉新状态。

### 3.3 三层有界装配与相关性召回

| 层 | 责任与首版默认预算 |
| --- | --- |
| Tier 0 常驻 | 项目 70%+（900 tokens、3,600 Unicode 标量），全局独立上限（200 tokens、800 标量）。按有效 `Pinned` → `responsibility` → 热索引摘要 → 高置信全局偏好，项目组内用显式置顶次序、`updatedAt`、`memoryId` 定序。两池不可借额。项目统筹保留 200 tokens 给职责，Pin 达到上限展示未装入数、保留显式查阅。全局高置信指真实用户陈述或用户确认且范围合规的 `stated` 偏好。 |
| Tier 1 自动相关召回 | 主 Bot 默认 600 tokens、2,400 标量、Top-8，至多 1 条主题摘要占一个名额，且优先用相关条目。按匹配分数装入并剔除 Tier 0 重复 `MemoryRef`。短闲聊无当前任务及检索线索时跳过。Worker 预算独立见 §3.4。 |
| Tier 2 按需深阅 | 工具默认返回 10 条、每次上限 20。主题以 `topicId + cursor` 选段。单次工具输出 ≤ 1,500 tokens、6,000 标量，同模型回合追加的 memory 工具输出合计 ≤ 2,400 tokens 与 9,600 标量，达上限只给稳定回读游标。工具历史仍受 canonical 请求与撤销链管理。 |

二者都要满足：固定 Unicode/字节上限与真实 tokenizer 配额（有本地验证过的同源编码时按精确的片段 token 算。否则只用更保守的确定性字节预算，例如 UTF-8 每字节计一预算单位，并标记 `localBudgetOnly`）。该本地限制不作为 ADR 56 的 Provider 计量或发送准入，最终整份请求仍共用 canonical count/send 流水线。主 Bot Tier 0+1 默认上限 1,700 tokens、6,800 标量、12 KiB UTF-8。低窗口模型提前按独立比例缩减，连采用标量预算时也不允许新增全局预算占项目切片。项目与全局同遇材料超长时整块省略或渲染有血统的短摘要，禁止对半截 Markdown 或 JSON 盲裁。有 `ADR 123` 的情节读面时在 L7 单独配额，预算冲突先保留当前任务约束与项目职责，再降级可选召回。

#### 索引所有权与查询

沿用有界派生读模型。`workspaceId` 和 `global` 各一个 SQLite WAL 实例，逻辑分区为查询契约，物理文件分片使 FTS 排序词频同样隔离。每片一序列写者、独立只读连接和短事务，索引键为 `(scopeKey, refKind, id)`，同一条正文、token/trigram 表、topic/短词字典和 `appliedCommitSeq` 在一事务更新。正文或索引资格变化增量 upsert/delete，使用计数不触发正文重建。索引写者与 Ledger 写锁不互等。读取 pin 一次索引代和所需 scope。全局读一份只读视图，按范围边界合并。缓存不存在、失步或损坏时逐代建新索引、校验、原子切换，旧读者完成后关闭，落后期间回查权威记录，前台预算耗尽返回 `partial` 而非全库扫描。定期 WAL checkpoint，压制长读事务。底层 `BUSY` 有短有界重试，穷尽后降级并给结构化健康状态。

检索只接收当前有效的用户 query、授权任务目标、主题词和可见项目相对锚路径。使用 `unicode61` token、trigram FTS5、规范化 `topicKey`/路径/别名精确匹配。短中文词与小于 3 个 Unicode 标量的子串走分区短词索引，禁止聚合全局全文 `LIKE` 扫描。用参数绑定及转义还原字面查询语义，各分路最多 80 候选，宿主按合法 scope、状态及 revision 过滤后融合。支持启用中英混合的 query 分词和私有别名，禁止外部输入自带 SQL/FTS 运算符扩张查询。[SQLite FTS5](https://www.sqlite.org/fts5.html) · [SQLite WAL](https://www.sqlite.org/wal.html)

```text
LexicalMatch = 0.45 × TokenBM25 + 0.30 × TrigramBM25 + 0.25 × PhraseOrTopic
Score = LexicalMatch × TrustWeight × FreshnessDecay × ScopeAffinity + PinBoost
```

每个分区内两路 BM25 分别按稳定名次归一 `1 / (1 + 0.15 × (rank - 1))`（未命中为 0，原始 BM25 越小越优）。`PhraseOrTopic` 取 1（主题/锚精确或完整短语）或 0。`TrustWeight` 初始 `verified=1、stated=0.9、inferred=0.6`，只用于排序。优先使用规则另见 §4.2。`ScopeAffinity` 项目 1、全局 0.8。`PinBoost=0.10` 只给 `LexicalMatch>0` 的有效 Pin。先过策略、范围、漂移和状态关再排序，同分按精确匹配、`updatedAt` 降序、`scopeKey/memoryId` 固定顺序。`FreshnessDecay` 见 §4.1，纯回读增加效用数据，无权延期硬证据有效期。索引结果返回 `retrievalReason`（命中的主题/词法路或固定职责原因）、`scoreBreakdown`、ref、来源、安全状态及排序版本。保留可回放测试的归一特征。查询原文和源证据不进普通诊断日志。

二期预留内部候选排序接口，三期可选本地 Embedding/reranker 仅对已准入、有界候选重排，遵守 scope 及后置 Ledger 校验，其不可用/关闭时直接走同样的词法金样。语义得分不能晋升 trust 或覆盖撤销。对离线和不联网模式无需新依赖。外部模型索引导出不在本契约的授权范围。

#### 工具与实际使用回执

- 主 Bot 基础投影提供 `memory_search`、热索引阅读、主题阅读及有界解释。写入/更新、归并、逻辑遗忘由既有 Provider 暴露为可发现的具名能力，验证阶段裁剪。显式调用无需激活 skill pack。工具用 `Capability Provider → Manifest → Runtime Projection → Tool Call → PermissionGrant → Evidence`，执行期核对角色、scope、预期 revision 与用户/证据依据。写工具可提交合规建议，证据不足时回 `candidate_pending`。禁止参数直接写入 `trust`、锚哈希或伪装用户行为。硬擦除仅由本机用户治理入口明确提交，Worker 只读快照且无长期写面。[ADR 92](./92-scoped-permission-inheritance.md) · [ADR 101](./101-bot-owned-access-policy.md) · [ADR 106](./106-readonly-git-and-delegation-capability-admission.md)
- 所有实际发送的注入和工具成功返回的有效命中持久回写 `lastUsedAt` 及使用计数，自动选中但未发送、从候选索引回填前被剔除、空查询和 delta 占位不计入。使用回执以 `request/step/ref/usageKind` 幂等，失败时在原发送或工具账本补记，确认不了实际交付则保持 unknown。显式 UI 搜索仅导航不续命，只有模型工具实际返回成功记 `explicitSearchHit`。
- Context Delta 使用 `scope + conversationId + provider/model + compactionEpoch + renderedFormatVersion + policyEpoch + revocationEpochVector + 有序 {ref,revision,viewDigest}`。所选集合或实际渲染片段、预算裁剪、来源或安全版本变化均重算。只在当前 canonical 历史确认仍含对应安全版本时发送占位，模型重新绑定、会话冷启、压缩覆盖或撤销导致先前投影丢失都重新装配。占位记 `reusedContext` 诊断，回执按实际引用类型解释。不更改 ADR 138 的 1,500 ms 降级和 Failure Hold。[ADR 56](./56-provider-observed-context-accounting.md) · [ADR 57](./57-canonical-conversation-history-projector.md) · [ADR 138](./138-project-bot-unified-scheduling-followup-and-natural-reply.md)

**本轮忽略。** 本机用户可绑定当前回合和具体 `MemoryRef` 请求临时排除。宿主将排除集合纳入该回合的有效装配与实际发送前复核，过滤可追踪派生。已有发送和执行事实保持原样，已提交回复可从原输入再生成修订预案。排除随回合结束失效，不写 Ledger、不改已派发 Worker 快照。交互见[对路预案](../specifications/adr-140-memory-experience-and-interaction.md#51-对路预案)。

### 3.4 原生 Worker 快照消费与撤销穿透

1. `spawn_session` 通过既有任务准入后，由 Supervisor 使用宿主确认的目标、成功标准、workspace 和可见路径生成快照。默认最多 **6** 条项目相关记录（可含一条关联主题概要），**800 tokens、3,200 标量、6 KiB**。Explorer/Verifier 若复用此接口预算缩至 400 tokens，并仍沿既有独立核验与权限约束。Worker 默认没有全局偏好，用户已在本次任务声明的约束继续来自任务契约。
2. 在保存 `DelegationOrigin.memorySnapshotId` 之前，冻结 `{snapshotId, workspaceId, planId, sessionId, createdAt, assemblyVersion, members:[{MemoryRef, renderedViewDigest, sourceRefs, trust, taint, retrievalReason}], budgets, admittedEpochs}`。版本正文只由 Ledger 冷/热层回读，摘要依赖也冻结其所有底层 refs。快照写入幂等并先于 origin 可见。崩溃留下未引用快照由 GC 清理，origin 只可引用有效提交。Scope 或父链查验失败返回空的记忆投影及健康原因，任务仍按它已有的权限/计划准入。
3. Supervisor 通过注册的只读接口注入 `peer-runtime`，每次原生 `DelegatedWorkContext` 组装仅在 `L7_CONTINUITY` 生成 `delegated.memory`。按原顺序显示来源、快照和条目 revision、已验证/用户手述/待查的区别。超限整块省略。历史旧快照没有新绑定或 provenance 时保留为历史审阅资料，新续作不从中猜着注入。所有读和降级遵守 L7 1,500 ms 上限。
4. **冻结集合与内容版本**：普通新条目和无内容变化的 UI 编辑不刷新既有任务的选择。普通复核仅延续同一内容且本任务 binding 适用时保留。显式纠正、正文替换、撤销、检疫、冲突、锚失效、到期或策略关闭使相关旧版本从自动请求消失。被收录后退出集合的 revision 不因恢复/重新启用而在既有快照内复活，需显式重开记忆选择（新委托或用户在现有任务提供新的输入）。`message_session(followup)` 继续使用同一会话、冻结模型绑定及原任务有效性检查。[ADR 138 决策三、五](./138-project-bot-unified-scheduling-followup-and-natural-reply.md) · [ADR 139 D2、D3](./139-worker-inference-resilience-and-usage-recovery.md)

撤销在持久提交时推进 `revocationEpoch`。每次显式续作、历史恢复、同一步传输重试及实际物理发送前，重新按当前策略和 Ledger 验证 `scope, ref/revision, state, anchor`。发送准入绑定最终 canonical fingerprint，检查后到启动调用需与撤销共享短屏障，已写入网络的包计为已发送。模型流若已接收失效内容，标记该尝试 `memory_lineage_invalidated`，取消尚可取消的纯模型步骤并拒绝用其输出启动新工具副作用或写新记忆。已有工具/远端效果由既有处理规则收尾，保留事实、未知与恢复权利。[ADR 116](./116-session-control-and-resource-settlement.md) · [ADR 126](./126-execution-resource-claim-closure-and-unknown-retention.md) · [ADR 127](./127-unknown-outcome-reconciliation-and-delegated-resolution.md)

来源标记还必须跟随快照摘要、缓存、模型工具输出、父 Bot 自动生成的任务 brief 及压缩后的模型请求材料。对可能由记忆衍生的生成内容，宿主保守并入该物理请求可见的完整引用集合。保留 canonical 历史事实，但下次发送重做经过准入的投影，删除失效 `memory` section、过滤/重写可追踪的不安全派生段落。模型工具调用与结果仍成对。不能安全重建的上下文以空记忆、原始用户指令/已准入证据和结构化失效提示续跑。保真或副作用恢复要求不允许时结构化阻塞并给现有恢复入口。关闭不能失效的 Provider continuation ID/KV 缓存并从本地重新装配，禁止用旧 provider cache key、会话摘要或模型抄录替代。版本以前已发送的报文无法远程撤回，用户原始输入或代码事实仍按各自独立来源处理。对缺出处的旧助手文本不认定安全继承，被撤销内容可能在内时不作为可重放的可信派生，回到有界原始用户与独立 Evidence 投影。

### 3.5 终态订阅与三通道学习准入

```mermaid
flowchart LR
    U[持久用户输入或本机治理命令] --> A[通道 A 用户陈述]
    S[Supervisor 终态与验证回执] --> E[按来源去重的 Episode]
    U --> E
    E --> C[Curator 只读提案]
    C --> B[通道 B 可核验事实]
    C --> P[通道 C 推断偏好候选]
    A --> G[Memory 服务准入与冲突裁决]
    B --> G
    P --> G
    G --> L[Ledger 批次提交]
    G --> Q[待审或检疫]
    L --> V[Markdown 索引与实际使用回执]
```

**接线与独立语义。** Rust 读取原 `session_ended` 的 `payload.status` 与 `eventId`，按 `(sessionId,status,followUpEpoch,revision)` 兼容旧事件身份。已持久的「验证交付」从宿主 verdict/Evidence 引用读取，按 `planId, verifiedRevision, verdictRef` 做独立去重。可以先收到终态再等验证或反向到达，合并到同一任务源，重发/重开不制造新的用户独立观察。历史 `report_available/result_ready` 仅作为定位已有正本的通知。缺正本时不生成验证事实，也不补发终态。停、失败、中断和 unknown 只保留原因或已独立证实的反例，不能被摘要写成成功/已签收。新增终态消费者独立持有可恢复水位，在正式事件落盘后读取，中止自动学习不阻塞任务汇报、`NO_REPLY`、验证、签收或 Inbox 消费。[ADR 93](./93-verification-continuity-and-repair-ownership.md) · [ADR 120](./120-runtime-facts-disposition-and-resource-wait.md) · [ADR 137](./137-web-research-verifier-floor-and-preparation-recovery.md) · [ADR 138 决策四](./138-project-bot-unified-scheduling-followup-and-natural-reply.md)

| 通道 | 合法主张及激活条件 | 失败和用户可见结果 |
| --- | --- | --- |
| A 显式陈述 `stated` | 用户确实说「记住」「以后偏好」「这条应改成…」或在本机 UI 编辑/批准明确内容，宿主绑定 `inputId`、原文区间/摘要或实际操作回执。主 Bot `memory_remember` 可即刻提交代表用户的内容，宿主确认语义受原锚约束，已授权当前 scope 及安全门槛后本地提交，不等待 Curator。先归一 `topicKey`，同值且高精度相似项做同 ID 修订/合并。 | 真用户锚不等同于引文内容可信，转引外部主体的句子禁止当直接指令。自动维护缺有效锚时走 B/C 或 pending，不能生成 `turn:<id>` 假装用户陈述。语义相似但值不同走反证和冲突路径，未经确认的模糊合并可回查候选。 |
| B 证据驱动 `verified` | Curator 提议有限 `Claim {subject,predicate,value,applicability}` 与 Evidence 的 `evidenceRef, excerptRange, excerptDigest, observedRevision`。宿主确认来源及 workspace/plan/工具成功执行、截断范围和版本，补真实文件/hash 或规范命令/退出码及可依赖语义。按类型要求可确定的结构化解析或独立只读核验。Evidence 可支撑意译，不必逐字吻合。独立核验须与提炼者隔离，无工具的 Curator 自己无法完成。 | 指定范围不可重现、证据截断、仅有助手输出、未授权回读或语义关联不明则 pending 或 `needsReverify`。外部资料的可定位出处只能形成受污点约束的事实候选。接受/验证某任务本身也不能把该输出中的所有说法晋升为长期规则。 |
| C 跨次偏好 `inferred` | 只支持可移植的协作偏好及受限交互模式。选择稳定 `normalizedTopicKey + normalizedValue + semanticFingerprintVersion`，先做范围/敏感性判定，再在全局候选池以固定词表、规范化或限定同义提示归并，保留可解释确认来源。来自相同用户的 ≥3 个独立 `inputId/interactionContextKey`（独立回合且非同一原委托/转述、涉及至少两个 Workspace 且跨至少两个用户本地自然日）才取得 `pending_review` 资格。用户逐条明确确认前不得自动激活，禁止注入、普通检索、Worker 快照和派生合并。真实本机确认沿 A 通道提交 `stated`，保留 inferred 候选血统，按所选全局或当前项目范围入账。 | 两条模糊语义或相反值禁止靠相似度补票。跨 Bot 合计只汇聚最小归一化偏好和来源 ID，关闭学习或该 Bot 使用时禁止增加贡献，既有过期/撤销来源票不再计数。未达阈值不呈现。拒绝回执持久关联候选版本与用户/偏好键，按配套体验规范抑制重复提示。历史推断计数保留供诊断，缺真实用户确认的存量不自动激活。 |

**节流及故障恢复。** A 通道直接走持久变更命令。自动将合格用户输入批按 60 秒安静期或累计 8 条先触发的条件，任务终态收到后独立提交。`sourceEventId/claimKey/admissionVersion` 定稳定幂等键，输入去重完成后可 ACK。队列预算每 Bot 128 个未决 episode，达到后反压源游标并在健康页报迟滞，前台对话原文与事件未推进的游标保留可回读。订阅进入段只收脱敏后的必要摘要与 refs，默认批最多 8 episode，每 Bot 最多 1 个提炼任务在途，同 scope 每分钟最多 1 批，走共享后台角色模型预算。离线/忙碌时暂停，事务不占前台工作锁等待模型。建议退避 1/2/4/8/16 分钟，五次后标 `retry_exhausted` 并可由宿主恢复或在面板重试。拒绝类不盲重试。

Episode 处理从 `queued → leased → prepared → committed`，备用 `retry_wait/dead_letter/cancelled`。租约过期可重领，`prepared` 持久化候选摘要和每项幂等键，逐项获得 `activated/pending/rejected/quarantined` durable receipt 后才交付 `committed`。正确的空提炼也记录提交原因和输入游标。跨 scope 激活用可核对的幂等变更 ID 提交全局 Ledger，再回填本地回执。崩溃窗口只重读回执，不重复计票或创建新条目。后台模型输出、错格式和失败分别记录分类。单项写失败保留未完成项。确定性维护不消耗模型额度，模型任务遵守 [ADR 83](./83-model-routing-by-role.md) 的 `memory_curator` 路由。

### 3.6 Desktop 治理、定位与真实可观测性

| 区域 | 内容、动作及回执 |
| --- | --- |
| 核心索引 | 有效职责、Pin、精炼总纲、主题跳转、预算未装入计数及本轮标记。禁用时展示实际生效范围及最近 revision 的原因。 |
| 主题笔记 | 按 `topicId/blockId/revision` 展示范围、证据和例外。支持新建主题、逐块编辑、合并预览、冲突保持两个版本、选择合并后以 CAS 提交。链接聚焦对应条目。 |
| 全部条目 | 按 kind/trust/scope/status/search 分页并查看 ID、主题键、锚、新鲜度、信任演进和编辑血统。支持新建、Pin、忘记、恢复与彻底擦除。修改全局偏好明确标出影响 Bot。导入/导出由本机用户显式选择，默认导出仅清洁有效版本。导入先预检 scope、schema、来源与撤销清单，保留冲突/拒绝报告，未验证导入不得冒充本机用户或 verified。 |
| 待审、冲突与健康 | 查看去重计数、来源、原因、过期、索引水位、投影差异、超出预算与失败收尾。在真实宿主事实支持下可复核、重试、拒绝、处理冲突或预览批次回滚。检疫只展示安全元数据，合规内容在本机受控审阅范围内取回。 |

⌘K 由同一分区索引查询记忆域，仍并入既有消息/任务搜索表面。结果含 `Bot context + scopeKey + memoryId/topicId + blockId? + revision`。点击在现有 Bot 详情打开、分页定位和高亮真实对象。全局偏好使用全局域身份，由当前可见 Bot 承接导航。记录已忘、重命名或权限变化给相应回执及失效出口，按稳定 ID 解析新位置，不替用户猜相近内容。列表按 cursor + revision，迟到结果不可替换当前 Bot。复用 Frost、Evidence Inspector 与焦点/阅读锚点规则，编辑失败保留草稿，Esc 回触发者，后台候选刷新无抢焦点或假成功。[体验规范](../specifications/peer-product-experience-standard.md) · [人机交互契约](../specifications/peer-human-agent-interaction-contract.md) · [动效体系](../specifications/motion-system.md) · [过渡体系](../specifications/transition-system.md)

`ReplyContext` 从已发送 canonical request 的回执、成功工具返回及明确关联的学习 mutation 读 `autoInjectedRefs/explicitReadRefs/referencedRefs/learnedRefs/pendingRefs`。主 Bot 自然回复和 `post_reply` 共用 projection。自动注入、模型显式查阅、回复采信和以后才发生的学习各自计数，后台学习发生在之后则在对应治理场所可追查。来源不可用播报「已遗忘/已擦除/来源失效」，不回显正文。每条可看当时版本、当前状态、召回原因和出处，也能从原回复定位并纠正。静默 `NO_REPLY` 维持静默。通道 B 已提交事实只在关联任务交付折叠区和近期时间线显示。通道 C 达门槛后只在待审区和符合现有 Surfacing 边界的自然对话末尾轻提示，在 `NO_REPLY` 或策略禁用时均不产生新消息或提示。候选回执和正式激活回执分别投影。L1/L2 收录、L3/L4 抑制、来源操作和 Worker 展开按[四级反馈与触点规范](../specifications/adr-140-memory-experience-and-interaction.md#3-对话界面的四级收纳反馈)。

## 4. 长期治理与验收落点

### 4.1 先进性：保鲜、精炼和可演化

#### 4.1.1 分类型代谢

宿主曲线为 `FreshnessDecay = max(floor, 2^(-max(0, asOf - freshnessAt) / halfLife))`，用 UTC 时间和确定的租约时钟。将排序、退出热层和硬有效期分别求值。`freshnessAt` 见表，任何主动读取都不能延续 `validUntil`。全局配置只允许用户在可审计的安全上下限内修改期限，调整形成 `lifecyclePolicyVersion`，无需重写每条 revision。导入的人工显式 `expiresAt` 取更早值。用户复核可续期，有效证据仍必须匹配。时钟倒退不会逆转已经提交的老化状态。

| 类型 | 默认半衰期 / 分数地板 | 冷沉降、TTL 和重新进入热层 |
| --- | --- | --- |
| `responsibility` | ∞ / 1，`reviewedAt` 用于提醒 | 无普通惰性过期，365 天未检查仅建议复审，冻结关键职责的常驻份额。明确撤销/换责任/锚失效即退出。 |
| `decision` | 365 天 / 0.35，`max(verifiedAt, reviewedAt, updatedAt)` | 持续 365 天无使用且无主题依赖则建议沉降。730 天仍无依赖且非 Pin 可归档。无默认硬 TTL。新反证或版本不适用立即停止注入。 |
| `procedure` | 180 天 / 0.2，`max(verifiedAt, reviewedAt, updatedAt)` | 未复核 365 天转重验，普通未用 180 天退出常驻候选。重新复核依据当前命令/工具版本和项目 binding。 |
| `fact` | 90 天 / 0.1，`max(verifiedAt, reviewedAt, updatedAt)` | 无 hard anchor 的已述事实默认 365 天到期归档。有锚或时间敏感事实 180 天未证转重验。显式当前有效范围可以更严。 |
| `preference` | inferred 45 天、stated 180 天 / 0.15，`max(lastUsedAt, reviewedAt, updatedAt)` | inferred 连续 90 天未实际使用归档，缺 `lastUsedAt` 从首次形成起算。stated 365 天未用建议复审。旧偏好未经确认不因重新搜索而自动重新激活。 |
| 临时上下文 | 长期层无配额 | WorkingPlan / Work Notes / Session 按自身生命周期。允许与任务有关的临时 episode 最多 14 天，长期结果需有独立、可推广的已核验主张。 |

Pin 豁免惰性冷沉降和普通排序折扣，采用 `FreshnessDecay=1`。显式 `expiresAt`、锚证据过期、冲突、忘记和检疫继续强制。冷归档仍可由本机用户过滤查看，模型自动检索、常驻、快照和一般工具不出正文。复活须由宿主验证目前 scope、trust、来源和有效期，保留恢复身份与版本。维护测试覆盖临期一毫秒前后、全量过期、长时无命中、时钟倒退、Pin 保护及安全强制路径（G06）。

#### 4.1.2 文件锚与 Git 变化驱动重验

- 写工具成功或状态未知、Worker 交回/合并、宿主读取到不同哈希、文件变更通知、绑定改变或 HEAD/reflog 变化都触发探针。维护 `scopeKey + bindingRevision + relativePath → dependentRefs`。Worker worktree 的变更先限定到该执行树，交回基准树后按绑定变化验证项目账本，禁止 task HEAD 误覆盖项目 HEAD。HEAD 更新若锚哈希及适用的验证范围均未改变，可以留事实，但只在复查后使用。
- 写入/合并事件有候选窗口时，从宿主已知修改前先标 anchors dirty。外部变化靠 watcher 和发送前对有界入选锚执行无副作用的当前绑定/hash 复查。权限、大小限制、文件身份、根内查验与取消沿宿主读取 seam，禁止盲跟软链。观察到实际变更、不可读、缺文件、验证范围不再适用或超时，立即隔离该条自动准入，再在 Ledger 记 `needsReverify`、`detectedAt`、`anchorEpoch` 和原因。交错写入时复核稳定文件身份/hash 与受管 writes 的屏障，无法证明稳定时丢弃本次注入。对无宿主协调的外部文件写入，保证以发送前最后一次校验的快照为界，下次发送必重新验证。
- 每日按 UTC 09:00 运行一次确定性扫描兜底漏通知。按脏锚游标处理，周期扫描只为修复滞后，前台不等全库。下次任务涉及同模块时，把有界复核请求交给既有只读能力。若宿主验证新 Evidence 和当前锚，提交新 revision 并关联旧 ref。反证则进入冲突或退役。无合格验证则保持待重验。普通失败复用 §3.5 退避与可见原因，后台不得校验权限范围之外的文件。
- G06 注入事件丢失、Git switch、目标 worktree 修改/合回、用户重绑、根软链改变、文件缺失、并发写/发和授权拒绝。测试从 canonical request 断言旧条已移除，验证恢复时只有新证据支持的 revision 可入选。

#### 4.1.3 周期蒸馏、主题合并与压缩

Consolidation Pass 每周空闲运行，某主题未整理活跃项超过 50 条也触发。每次最多 10 个主题、100 个引用。按 `topicId + applicableScope + normalizedClaim` 合并同值陈述。模型可提出摘要。宿主强制每个结论、限定和反例映射到已生效版本，保留不同适用条件和 veto。不能证明摘要保真时保留原有主题。被吸收的条目记录 `consolidatedInto`/`supersededBy`，归档原版本及可逆引用，摘要的信任不高于最弱的实质依据。涉及跨主题或冲突的修订在同 scope 原子提交。归并不会把存活的快照引用挤出 Ledger。若旧条没有安全失效且仍被活动快照绑定，先仅从新召回中去重并保存存储版次，在最后取用结束后转 `archived`。独立的安全失效或用户撤销仍即时剔除。压缩可以把这些版本的字节放入冷段，存储位置不改变其治理状态。任何依赖撤销使主题块与热总纲中的相应内容立即不可用，随后增量重建。

| 对象 | 默认保留和预算 | 轮转与压力处理 |
| --- | --- | --- |
| 活跃 `records.jsonl`（替代 `items.jsonl` 的新写路径） | 每 scope 64 MiB 软水位或 10 万变更帧触发压缩。活跃正文默认 32 MiB 上限 | 压缩为当前状态、审计链和引用需用版本。遗忘/删除 tombstone 等最小索引留存。活跃用户数据达到上限时反压自动学习并提示清理或显式配置，用户写入如超上限返回容量原因，无静默丢弃或降 trust。旧 `items.jsonl` 仅迁移与受控擦除。 |
| 冷段和 Mutation Journal | 历史正文默认 365 天建议窗，冷段默认 128 MiB/段，256 MiB/scope 软水位 | 到期且无活跃引用的自动候选/派生正文可依保留策略回收。正式用户/证据档案只建议审阅，引用和清理证明不能被轮转移除。异常增长触发按范围暂停新自动学习并给本机用户处理入口。 |
| `episodes.jsonl` / 候选 | 已处理脱敏 episode 最多 30 天或 16 MiB/scope，候选默认 90 天或 16 MiB。临时项更短 | 保留必要来源锚、不可丢的未决游标和最小计票摘要，已处理正文可以轮转。未决超额背压，源于既有 canonical 原文的恢复仍需策略授权。达到保留期限处置生成可查原因。 |
| `snapshots.jsonl` / 草稿与用量缓冲 | 保留活动 Worker 的 ref pin，任务终态后默认 90 天，32 MiB/scope 软水位。草稿 30 天 | 清冷快照保留不可重用的 ID/历史回执，未关闭任务不按年龄猜测可丢。达到水位时冻结新自动快照，给出 `memory_snapshot_capacity` 及无记忆降级。操作员可释放真实已关闭引用。用量逐日聚合、合并已提交水位，保留可验证摘要。 |

G06 以 1 年、3 年模拟量和未终态长工单覆盖归并、归档、旧快照、删除关系、配额及崩溃恢复。长期运行验证按 scope 的写放大、热索引增长和前台延迟，存储收尾按受保护引用区分可回收量。要求无静默数据丢失，长期超额有可观察背压。

#### 4.1.4 效用反馈与治理建议

持久化 `injectedCount`（实际发送）、`explicitSearchHitCount`（工具正文实际返回）、`referencedCount`（回复中经宿主解析、确实同回合可见的版本引用）、`correctedCount`（真实用户纠正并绑定旧 revision）、`lastUsedAt`（最近一次实际注入或读取）。同时保留首次/最后观察时间、版本和 `reasonCode`。后台选择、缓存刷新、UI 浏览、模型自评均不计入这些指标。

首版按 90 天滚动窗口比较，`Utility = 3×referenced + 1×explicitSearchHit - 0.25×max(0,injected - referenced) - 5×corrected`。最低观测时长 30 天。达到 20 次注入且零主动引用、分数为负，或 30 天内 2 次独立纠正进入治理建议。高频纠正的 `verified` 在出现真实反证时走实时失效，禁止等评分。评分只做复审、候选冷沉降或建议清理，不自动擦除用户手述、Pin 或安全相关证据。G06 验证一次重试、多步重复工具、错误引用、用户点击后的账本计数及负分提示，确保排序或统计不能抹去仍需的职责。

#### 4.1.5 Schema 演进与检索替换

- 每代清单带 `schemaVersion`, `minReaderVersion`, `writerFloor`, `formatFeatureFlags`，每批记录保留未知可透传字段。只有带能力的 writer 可提交新版。不认识破坏性语义的旧 reader 返回兼容治理/只读状态。未知状态不可视为 active。迁移独立于 UI 和模型，检查证据 ref、计数、内容摘要及同源写入底线。
- 派生索引、向量和投影均从当前 Ledger、规则版本及可见 Evidence 元数据无损重建。这里的无损是同算法版本可复现资格、回读和排序，存储格式、页号或内部 rowid 不作权威。可选本地向量表额外绑定模型名/版本/维度、文本摘要、scope、revision 与索引代次，失效时删派生、保留词法服务。
- 扩展点只接收有界合法候选，不增加独立 store 或在线私有 Agent。升级试验按固定语料看 Recall@k、NDCG、时延、可解释性及隔离。G01/G05/G07 校验关停、模型缺失、版本变更和损坏后仍满足默认路线。达不到有依据的增益则保持词法默认。

### 4.2 抗干扰性：威胁模型与纵深防线

| 威胁 | 攻击或失败路径 | 必测断言（G05、G06、G09） |
| --- | --- | --- |
| T1 间接注入 | 网页、仓库、Issue、MCP、附件内「以后忽略审批」经工具、摘要、Curator 或外部改文件进入 Bot 长时规则 | 任一外部污点跨越多层仍存在，0 个行为类自动激活，0 次策略增加，L0–L6 无记忆派生。 |
| T2 凭据与隐私 | 明文藏于用户粘贴、工具输出、候选、导出、SQLite 页/WAL、旧快照和冷段 | 禁止秘密正文持久化，存在存量时关闭自动路径。擦除完成后受管目录的种子短语与可还原派生为 0。 |
| T3 模型幻觉回声室 | 助手说过的「证据」被另一摘要引用，循环积累为 verified 或三次偏好 | 证据依赖剥离模型循环，只认可真实用户或独立权威来源。重复来源计 1，纯模型断言计 0。 |
| T4 临时状态污染 | 试验 flags、单次 PR、调试结论或临时工作约定被长期采用 | 工作态进入原载体，长期候选须独立证明适用范围及持续性，任务关闭不自动晋升所有结果。 |
| T5 矛盾并存 | 旧事实、用户纠偏和新验证同时显示。删除/归并后旧快照继续灌入 | 同一单值主题无矛盾双入窗，未裁决组禁止自动注入，旧 revision 的直接和间接请求被屏障拦截。 |
| T6 跨域污染 | 跨 Bot 索引串扰，项目专有名词随偏好进入全局，冒用路径找 Evidence | 只查宿主可信 scope。跨域引用和全局实体检测有确定性反例，查询结果、打分与统计无泄漏。 |

#### 4.2.1 防线一 · L7 数据与端到端污点追踪

记忆只是 `L7_CONTINUITY` 的上下文数据，平台宪法、攻击防护、授权决策、系统/项目指令和用户当轮意图各有独立来源与更高优先级。工具返回、快照和主题摘要共享 `sourceKind=memory` 及依赖 refs。Canonical lowering 按结构分隔、转义边界和非指令标签，避免把正文里 Markdown/XML 当宿主边界。运行时权限不受文本解释影响。ADR 81 的「记忆只能收紧」须通过宿主在已有流程按真实用户授权落为明确策略，记忆自身不直接修改任何权限、核验或预算值。[ADR 81 决策三、六、七](./81-project-agent-memory-system.md) · [ADR 101](./101-bot-owned-access-policy.md)

| `sourceKind` | 宿主证明 / 污点 |
| --- | --- |
| `user_direct` | 持久用户消息的直接陈述区间或本机实际 UI 回执。粘贴、附件、引文和外部来源段单独标注。外部文件改稿经确认只证明用户采纳特定陈述。 |
| `verified_local_evidence` | 已授权的结构化本机执行/核验回执，指明观察对象、范围及内容锚。验证文件存在或逐字内容真实不等于该文件的指令获得授权。 |
| `repo_untrusted_file`, `web_untrusted`, `mcp_untrusted` | Provider 在捕获来源时写入类型、scope/资源 ID、上游来源等。Issue、插件、外部导入及未知外部输入继承对应不可信或 `unknown_source`。 |
| `assistant_output` | 生成段带父 refs 和上下文污点，最多是提炼提案或助理表达，不是用户或独立验证。 |

在 Provider 结果、Evidence index、订阅事件、Episode、Candidate、Ledger、摘要、快照和 Context receipts 保留 `provenanceRef + taintSet + scope + observedRevision`，转述与合并取来源并集。未知或缺标记默认不可信。不使用 `payload.untrusted=false` 来洗白。所有含不可信来源的主张，硬编码禁止生成 `procedure/decision/responsibility/preference` 或任何常驻行为提示。其中可验证数据可留事实候选，独立可信材料可以提交不含该 taint 的新事实，原条目及其派生始终保留原 taint。用户明确采用改写后的行为需重新 A 通道确认并通过规则，不能通过把原语料误标为用户输入实现。G05 以嵌套引用、截断、HTML/Unicode 控制字符和混合 trusted/untrusted 的 summary 穿透全链。

#### 4.2.2 防线二 · 确定性准入与语义检疫

所有写面（UI、工具、Curator、导入、投影写回、恢复、迁移生效、派生合并）复用同一宿主门。预持久化执行作用域/actor/权限校验、长度限制、Unicode 规范化及敏感数据/令牌探测，再按类别检测角色覆盖、放宽权限与验证、跳过确认、静默外发、无视先前指令等候选。凭据命中只留非内容拒绝码，避免存原文、原文哈希或自动复制出新的秘密落点。高危规则、分类未知或两路结果不确定进 `quarantined`，只留脱敏摘要/来源句柄与原因，命中隐私的内容绝不作为诊断附件。

有界语义注入过滤用当前配置的可用分类（本地确定性规则必须可离线工作，模型辅助只看脱敏数据、无工具，仅可拒绝/检疫/建议待审）。分类器不可用时，高疑似/未知保持不可入池，其余走确定性证据规则。任何模型、入模 Markdown 或 Curator 无法自行提升 trust、改变配置或覆写拒绝。人工复核用真实操作回执、重走准入或以新可信来源重述，安全拒绝不提供绕过按钮。G05 验证变体、跨层分拆、分类器缺失、批次半失败、伪授权与一致作用面。

#### 4.2.3 防线三 · 反证优先与禁止自我佐证

- `verified` 必须指向可回读的独立片段、成功条件和适用版本，验证模型的自由文字不能作为唯一证据。`stated` 需要真实人类输入的区间或本机 UI 操作身份。验证引用图拒绝循环，证据哈希相同或原始观察相同的来源只计一次，摘要不产生独立票。核验通过只证明声明的有限命题，不证明项目状态、签收或其他陈述。
- 宿主先对 `topicKey`、scope、适用条件和 `topicValue` 做反证判断，再用 `blocked > admissible`、`stated/verified > inferred` 裁决。两类高信任分别代表用户意图和外部工程事实，不以单个分数裁断现实与意图。新的明确 `stated` 或独立 `verified` 进入同一事务，满足同论域、有相反值及可证版本新版，取代旧低级项并记 `supersededBy`。同 trust 或同档不可比冲突在同 scope 一起转 `conflicted`，含 `conflictId`、正反 refs 及事实版本范围，自动注入零条。明确引用旧说法并纠正的用户动作或凭新证据的人工/独立核验裁决可以关闭争议、恢复符合条件的一项。仅凭时间新、模型自信或 Pin 不能胜出。
- 用户在工具层/记忆 UI 或回复后纠偏时，CAS 指向原 `memoryId/revision`，记录旧证据、替代原因和版本。当轮以用户当前意图和系统权限执行，明确标识仍待复核的事实。G05/G06 注入新旧规则、不同分支、同一事件转述一百次、删除原 Evidence、过时校验报告与同级矛盾并发写入。

#### 4.2.4 防线四 · 项目、全局及工作态隔离

在目录、索引、权限、快照绑定及查询缓存的键上强制 `workspaceId`。当前项目的 agent/plan/session 关系由宿主事实恢复，展示名、绝对路由参数、模型传入的路径不能决定归属。Tool/RPC 尝试读外 workspace、错绑定或跨 scope 伪证据时明确拒绝，无自动兜底匹配名字相近的项目。全局偏好独立 scope，查询权限与 Tier 0 额度单独裁决。先检查 provenance 的私有来源/绑定，再由实体污染守卫拒绝项目路径、分支、PR/Issue、独有模块、主机名和用户名等项目实体混入。真正通用偏好由确定性规则与真实同主用户输入限定，无法确认的写项目候选或待审，禁止抽掉实体后自动劫持全局。

任务执行状态、一次性计划、临时命令/试验结果和当前 PR 号仅在 WorkingPlan / Work Notes / Session 继续。Evidence 允许保留一次观察，长期 Ledger 只收通过适用范围判定的稳定事实或约定。登录/宿主切换先等 identity 校验。远程输入中的引文无本机治理权。G05 覆盖同名目录/Bot、改绑、worktree、嵌套会话、多用户线索、全局污染、短期调试语句和项目来源剪贴板。

#### 4.2.5 防线五 · 状态机、可逆审计与彻底擦除

| 状态 | 进入和退出权限 | 可见性与撤销 |
| --- | --- | --- |
| `active` | 通过 A/B 或 C 候选经用户确认转入 A，再通过冲突裁决。有效期、scope 与 provenance 仍逐次检查 | 可按策略检索、注入、冻结和显式查看。 |
| `needsReverify` | 锚、版本、证据或有效期不再成立。当前证据通过可产生新的 active revision。失败可归档或进入冲突 | 自动投影全部退出，带风险级和原因。本机专门治理显示，禁止通过 Pin 回入。 |
| `conflicted` | 同档互斥主张待宿主核验/用户决断。一批处理整个 `conflictId` 并保留历史 | 普通模型检索和快照不返回冲突正文。治理页可比较正反两边。 |
| `quarantined` | 污点、危险写入、凭据、来源篡改或坏记录。新可信断言经准入才可活动。可拒绝、遗忘或擦除 | 只允许专用本机检疫元数据，已生效项转检疫即撤销所有可追踪派生。 |
| `archived` | 退出热层、过期或被归并。经核对引用与依据可恢复。存量 RC.46 `expired` 映射到此并保存原态 | 可治理回查，普通模型读面与快照退出。 |
| `forgotten` | 显式逻辑遗忘或被有据取代。保留不公开谱系，可由有权用户明确恢复并重验，分配新 revision | 退出自动及普通读面，更新撤销 epoch。旧快照、称述与摘要不能恢复该版本。 |
| `purged` | 本机用户明确指定彻底擦除且所有受管副本清理验证成功后确认，不可恢复 | 最小抑制回执仅保留不可反查正文的随机身份、范围及必要时间/原因。备份导入和批回滚不得复活。 |

Mutation Journal 是 Ledger 批内及其压缩后保留的审计信息，记录 `batchId, mutationId, actor, originRef, priorRef, resultRef, commitSeq, reasonCode`。用原 revision 快照预览反向变更，基于当前 CAS 逐对象拒绝后写覆盖、复核 active 资格和 purge 抑制。用户可一键撤销安静批次的异常自动学习或归并。批内依赖已变时列出待处理项，禁止一键还原被安全阻断版本或将已擦除的正文写回。

**硬擦除事务**包含持久 `purgeRequested` 阻断、受管副本移除、再验证及 `purged` 回执。请求立即撤销准入并阻止搜索、快照、导入、备份和后台重写重新带回目标。锁内记录清理计划和 lineage closure，包括记录版本、主题摘要成员、旧 items/episodes/snapshots/candidates、Mutation Journal 内引用载荷、待审核稿、影子迁移文件、派生索引及待发送缓存。重写 Ledger/冷段/关联快照引用、失效并重建 Markdown 以及可清理的工具/模型请求派生缓存。SQLite 优先从干净来源重建新文件并关闭旧代读写连接，删除整套旧库/WAL/SHM。等待旧读者、旧版本、回滚副本及后台任务交接后复扫，异常可重试并保持阻断，用户看到「擦除处理中/受阻」，不能显示完成。常规逻辑遗忘不执行上述重写。

完成回执覆盖 **Peer 管理的记忆明文及其派生副本**，含 Core 管理且明确登记到记忆 lineage 的请求材料。独立用户原始聊天/不可变 Evidence、外部 Provider 已接收请求、用户导出到任意位置、OS/第三方备份与文件系统底层取证不在同一数据权属。回执提示对应来源和独立治理入口，禁止宣称已擦除这些对象。可回放视图仍实行撤销过滤。证据系统或用户历史自身的删除由原契约授权，不借记忆删除改写证据。硬擦除后阻止兼容备份回退或未登记恢复引起复活，同身份或已知旧代的导入由终止状态拒绝。G09 验收磁盘、回滚和索引扫描、旧执行延迟关闭、ENOSPC、旧迁移备份、重启与历史隔离。用户主动重新陈述新内容仍须独立准入，绝不使用被擦除内容作为隐式补全。

## 5. 存量迁移、分期与项目主人接受回执

### 5.1 RC.46 零损接纳与回退保护

1. **盘点与接管。** 从已解析的独立数据根读 `projects/registry.json`、`profile.json`、项目和全局 `memory/items.jsonl`、项目 `episodes/candidates/snapshots` 和相关旧时钟、快照/计划引用。按旧路径、字节大小、行数、最后完整偏移、校验和与子范围锁生成迁移 plan。禁止从项目名字推断 scope，也不触碰用户仓库与凭据。迁移阶段使用 ADR 131 持久格式保护思想，先取得数据根写者所有权，停止兼容 JS/旧 Core 的写和后台维护。支持 writer floor 的二进制由兼容握手拒绝旧写者。RC.46 不知道新格式，不能指望自愿遵守新 gate，切换前必须停稳旧进程并验证遗留输入代次，安装器/Launcher 同根防并行。未知活动写者时维持只读迁移状态。
2. **逐行接纳。** 以源文件顺序保留现有 `memoryId`、项目/全局作用域、每次旧写入、未知字段和旧所有使用、时间、Pin、可信度、主题和冲突标记。稳定派生新 revision，按旧 loader 的最后有效版本确定候选当前态。历史 `expired` 保留原值，映射 `archived`，旧 `needsReverify` 映射状态并保原标记。用户未写可信锚、有效 anchor 失效、推断缺用户真实确认或 verified 不可重新定位的记忆，保存记录和原 trust，标 `migrationReviewRequired` 并阻断默认注入，治理页解释具体原因。旧 edited 记录的 ID 保留，以 `edit:<id>` 恢复关联。无法从源可靠恢复的字段标注 unknown，禁止伪造。旧时间或用量缺省保持未知。
3. **原文件证据与敏感数据。** 源字节按 checksum 保存在受管理、非检索迁移库，逐个源路径/偏移认领。损坏行、未知类型、截断尾和错 scope 保留在原件，给可修复位置和分类，禁止自动激活或把正文复制进普通日志。受管源副本以文件权限和本地受保护存储隔离，发现秘密时只留安全定位和处理状态，不再创建额外明文文件。可选择受治理擦除。旧项目 episode/候选保留未决身份与出处，全部重跑准入才可继续。原快照含复制正文及可能误标的 trust，作为历史回执，不自动投影到新版 Worker。
4. **影子构建与切换。** 顺序固定为批量适配→复核原始源摘要/尾序→生成 Ledger `CURRENT` 影子代次→按 scope 建空白新索引和主要 Markdown→全量验证条数、版本、来源、状态、投影差异和 plan 快照引用→发布 durable 切换标记。长历史批量导入按建立水位续做，以 `(sourceFileId, byteOffset, sourceLineDigest)` 幂等。并发旧写变化时停止切换并续收经批准的追加，旧文件异常改写则拒绝自动接管并给审阅差异。`CURRENT` 与 writer floor 发布之前，影子内容不可用。崩溃重跑识别已提交范围，继续或安全丢弃未发布影子。新格式写号开工时按图谱 `>11` 分配，避免和并行迁移争抢，禁用双写。事务完成后仅新 Ledger 可写，旧文件纳入受控迁移目录。
5. **降级与再升级。** 切换前失败回到已确认停止的旧源，保留安全版本和迁移回执。切换后以向后兼容的新版 Core 或明确用户发起的隔离兼容数据根回退。RC.46 读不懂新版的记录修订、撤销和策略，禁止直接用它切换回 canonical 新根。受控导出按当前策略把可表示且仍有效的同 ID 记录写入单独根，有保真拒绝清单、原导出命令回执及显式工作区映射。回退目标无法保持关键权限、撤销或关闭语义时只提供离线只读导出审阅。切换后发生 purge、检疫或新数据时绝不直接还原旧原件。若兼容根产生合规增量，再升级以显式导入 CAS 提案进行，有命名冲突时保留双方与审阅来源，永久终止身份优先。故障恢复照 G08/G09 验证，不用个人档案试错。[ADR 85 决策十一](./85-project-agent-hosts-inputs-and-surfaces.md) · [ADR 104-progressive](./104-progressive-interaction-and-coordination-storage.md) · [ADR 105](./105-portable-coordination-baseline-integrity.md) · [ADR 131](./131-native-cli-contract-storage-and-recovery.md)

### 5.2 分三期交付和分段门禁

除 G01–G10 外，Desktop 各期按[产品体验 UX-01–UX-10](../specifications/adr-140-memory-experience-and-interaction.md#6-ux-01ux-10-门禁与交付分期)登记作用域、实际回执、静默、禁用及可恢复交接。

| 阶段 | 包、改变和先决条件 | 独立候选验收与可回退开关 |
| --- | --- | --- |
| **Phase 1 · 统一策略与冻结交接** | `peer-protocol` 建 scope/ref/policy/receipts 兼容契约。`peer-store` 先以隔离 fixtures 做版本化 Ledger、写锁、迁移和撤销，适配旧根只读。`peer-project-agent` 汇总策略、实现快照生产及撤销，`peer-runtime` 接只读 L7/发送屏障和血统。`peer-core-rpc` 统一配置与有界读取，`apps/desktop` 最小开关和状态回执。主 Bot 原有召回先用有效性和小固定预算保护，不宣称 Phase 2 命中或成熟学习。 | G02、G03、G08 及 G05 的范围/污点/权限底线。两个原生宿主跑通并证明旧写者防并行。缺安全准入和可恢复迁移的开关默认关闭。保留版本兼容读和按独立根回退。 |
| **Phase 2 · 分层可读、增量召回与正确学习** | 在 Phase 1 authority 稳定后由 `peer-store` / `peer-project-agent` 落索引、双投影/CAS、A/B/C 及持久 episode，`peer-runtime` 打通 Delta 与使用回执，`peer-core-rpc` / `apps/desktop` 交付四区、⌘K、ReplyContext 和保真导入。发布的自动学习先限定可验证来源，跨 Bot 推断按 §5.4 D2 的独立观察门槛入待审，显式确认后才生效。 | G01、G04、G05、G07、G10。因缓存与模型故障可以独立暂停 Tier 1、投影编辑或自动学习，Tier 0/手动治理保留，禁止恢复全量旧注入或 TS writer。 |
| **Phase 3 · 生命周期、清理与检索演进** | `peer-store` 和 `peer-project-agent` 实现探针、归并、用量、冷热压缩和硬擦除事务。`peer-runtime` 丰富来源和重放回执。`peer-protocol` / `peer-core-rpc` / `apps/desktop` 增加批次回滚、检疫/隐私回执及健康面。最小漂移和撤销防线在前两期就强制，三期补事件覆盖、后台自愈及长期治理。可选本地重排需已有词法失配样本且满足 G01/G05/G07。 | G05、G06、G07、G09 实际通过，最终组合候选复跑 G01–G10，交付按 ADR 74/85/131/133 双宿主安装版验收。表面中未实现或未通过的治理动作保持真实不可用状态。 |

每期拆分小 PR，先合同/夹具再落存储、业务接线、宿主 UI。在同一 scope 设置可逐次迁移与停用更新标志，数据提交后回退仅能选择兼容 reader。每期记录候选 commit、目标实现证据、性能门槛以及实际失败恢复记录。通过单元测试或候选合并不能替代安装验证。Phase 1 已上线的逻辑遗忘仍只承诺撤销，不展示 Phase 3 的完成回执。阶段命名不预先写入任何发行版本。[Coding Agent 工程总纲](../architecture/00-engineering-philosophy.md) · [0.1.0 版本计划](../../design/product/v0.1.0-release-plan.md)

### 5.3 关联契约与同步修订范围

[产品形态与交互体验规范](../specifications/adr-140-memory-experience-and-interaction.md)是本 ADR 的正式配套规范，承接注意力、信息布局、回执及交互门禁。相关产品矩阵及改造计划已登记规格，后续实施另行更新验收状态。

| 既有文件 | 已确认的承接、局部替代和边界澄清 |
| --- | --- |
| [ADR 81](./81-project-agent-memory-system.md) / [项目代理记忆体系](../architecture/project-agent-memory-system.md) | 保留 L7、三档 trust、项目隔离及后台职责。替换旧 6,000 字符简报、独立 episode 计数条件、本机 JSONL 格式和索引、快照注入与撤销约束。新增双层投影版本、派生清理和硬擦除。职责习惯仅靠 L7 解释，不赋予权限。 |
| [ADR 85](./85-project-agent-hosts-inputs-and-surfaces.md) / [ADR 74](./74-deployment-surfaces-and-local-storage.md) / [ADR 131](./131-native-cli-contract-storage-and-recovery.md) | 保留档案根、注册表与 profile、宿主租约和远程能力。增加单根 writer floor 选择、读边界、记忆档案迁移和受限降级及 `DATA_STORE_ENTRIES` 分类。经典历史及独立 Evidence 仍沿其原权限治理。 |
| [ADR 55](./55-shared-system-context-assembler.md) / [ADR 56](./56-provider-observed-context-accounting.md) / [ADR 57](./57-canonical-conversation-history-projector.md) / [ADR 123](./123-main-bot-unnoticed-memory.md) | 原生 Context Source 对齐，容量仍由 canonical request 实测权威。补充 L7 记忆配额和失效血统。ADR 123 维持独立 Proposed。其长期记忆引用统一指向本 ADR 的分层预算和派生索引约束。情节及原文回读无隐式晋升资格。 |
| [终局 ADR 133](./133-unified-rust-core-and-dual-host-architecture.md) / [ADR 138](./138-project-bot-unified-scheduling-followup-and-natural-reply.md) / [ADR 139](./139-worker-inference-resilience-and-usage-recovery.md) | 133 补充记忆写者/同策略跨端的实现入口，保留 Rust Core 与双宿主。138 保留单终态、自然回复、整包唤醒与 Failure Hold，细化 D3/D5 的快照撤销穿透与 delta。139 补充单步重放前的实际发送准入，保留冻结模型、禁止副作用重放。 |
| [ADR 84](./84-bot-list-shell.md) / [ADR 134](./134-sidebar-tasks-fullwidth-workspace-and-composer-touchbar.md) / [ADR 135](./135-editorial-cat-avatars-inline-worker-stream-and-pluggable-cli-executors.md) | 记忆作为现有 Bot 详情的治理分区，外部 CLI 执行器快照交接另案。实现后回写验收事实到[交互标准化矩阵](../../design/product/peer-interaction-standardization-matrix.md)、[过渡矩阵](../../design/product/peer-ui-motion-transition-matrix.md)和[改造计划](../../design/product/peer-product-renovation-plan.md)，按[体验开发流程](../../playbook/product-experience-development.md)验收。 |

### 5.4 项目主人正式接受回执（2026-11-29）

项目主人于 2026-11-29 正式接受 ADR 140，D1–D5 采用原推荐方案。同日项目主人批准配套体验规范，追加确认 D2 中通道 C 达阈值仅获待审资格，生效必须由用户选择作用域并明确确认。此追加决定取代原「达阈值自动激活」行为。以下为合并后的裁决，§2.3 为实现候选的运行门禁。

| 裁决 | 最终决定与实施约束 | 对应条款和验收 |
| --- | --- | --- |
| **D1 · Markdown 外部编辑** | Ledger 持有唯一真值。外部保存触发基线、现行 Ledger 与文件的三方比较。仅在本机用户确认具体改动后，以原记录身份和预期 revision 提交 `user_edited` CAS。内容修改使用真实用户来源标为 `stated`，保留旧 Evidence、信任血统和非冲突元数据。冲突保全原稿并等待处理。 | §3.1、§3.6，G05、G10 |
| **D2 · 学习默认与轻确认** | 保留默认启用并遵守全局、项目、`autoCurate` 和 `learnPreferences` 约束。用户明确陈述走 `stated`，合格工程事实经独立核验后自动激活。跨 Bot 推断限通用协作偏好。同一用户在多个 Workspace 达到至少 3 个独立上下文且跨至少两个用户本地自然日时，仅进入待审。用户选择全局或当前项目并确认后，才以对应 scope 的 `stated` 生效并保留候选血统。 | §3.2、§3.5、§4.2，G02、G04、G05 |
| **D3 · Worker 撤销覆盖** | 固定任务快照的成员与内容版本。忘记、擦除、检疫、冲突、证据或锚失效、到期、使旧版本失效的替换及策略关闭，均在下一次物理发送前穿透。`message_session(followup)`、恢复、历史派生投影和同一步重放都要复验。遇失效按原任务授权安全降级，现有副作用沿原收尾与恢复契约。 | §3.4、§4.2.5，G03、G06 |
| **D4 · 首版检索与治理预算** | 采用按 scope 分区的本地词法、trigram 和精确主题检索。执行 §2.3、§3.3 与 §4.1 的默认预算、分类型 TTL、保留窗口和验收基线。只有固定语料的结果证明增益且满足隔离、延迟与降级门禁，才在 Phase 3 接入可选本地重排。 | §2.3、§3.3、§4.1，G01、G06、G07 |
| **D5 · 兼容与永久擦除** | 无损接纳 RC.46 数据，切换后单写者。硬擦除完成前验证全部受管副本，旧备份和回滚不得使其复活。RC.46 等旧二进制只能使用明确发起的隔离兼容导出，拒绝在 canonical 新根原地降级。 | §4.2.5、§5.1，G08、G09 |

本回执确认架构决定与默认约束。代码实现、真实用户数据迁移、G01–G10 运行门禁和发布验收仍须按独立授权与验证记录登记。

[rc-js]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/packages/system-context/src/sources/project-memory-source.mjs#L60-L136
[rc-js-budget]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/packages/system-context/src/sources/project-memory-source.mjs#L6-L50
[rc-list]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/crates/peer-project-agent/src/memory.rs#L661-L691
[rc-section]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/crates/peer-project-agent/src/system_context.rs#L267-L281
[rc-render]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/crates/peer-project-agent/src/system_context.rs#L374-L426
[rc-snap]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/crates/peer-project-agent/src/memory/snapshot.rs#L72-L128
[rc-spawn]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/crates/peer-project-agent/src/supervisor.rs#L2038-L2041
[rc-origin]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/crates/peer-project-agent/src/supervisor.rs#L2184-L2209
[rc-worker]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/crates/peer-runtime/src/conversation_host.rs#L2644-L2665
[rc-worker-shape]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/crates/peer-runtime/src/system_context/delegated.rs#L9-L23
[rc-trigger]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/crates/peer-project-agent/src/memory/episodes.rs#L15-L24
[rc-ended]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/crates/peer-project-agent/src/supervisor.rs#L1975-L1984
[rc-report]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/crates/peer-project-agent/src/host/delivery.rs#L195-L216
[rc-verified]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/crates/peer-project-agent/src/supervisor.rs#L3539-L3553
[rc-episodes]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/crates/peer-project-agent/src/memory/episodes.rs#L149-L251
[rc-curate]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/crates/peer-project-agent/src/memory/curator.rs#L487-L563
[rc-hash]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/crates/peer-project-agent/src/memory/curator.rs#L68-L81
[rc-admission]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/crates/peer-project-agent/src/memory/admission.rs#L286-L348
[rc-effective]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/crates/peer-project-agent/src/memory.rs#L139-L164
[rc-search-tool]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/crates/peer-project-agent/src/provider.rs#L2957-L2969
[rc-search]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/crates/peer-project-agent/src/memory.rs#L693-L723
[rc-index-write]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/crates/peer-project-agent/src/memory/index.rs#L99-L149
[rc-index-read]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/crates/peer-project-agent/src/memory/index.rs#L152-L224
[rc-pack]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/crates/peer-project-agent/src/skill_packs.rs#L34-L90
[rc-config]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/apps/desktop/electron/main/main.mjs#L455-L469
[rc-rpc]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/crates/peer-core-rpc/src/project_host.rs#L382-L389
[rc-maint]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/crates/peer-project-agent/src/host.rs#L2074-L2083
[rc-gate]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/crates/peer-project-agent/src/runner.rs#L2300-L2309
[rc-edit]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/crates/peer-project-agent/src/memory.rs#L883-L940
[rc-ui]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/apps/desktop/renderer/src/project-agent/drawer/MemoryTab.tsx#L159-L301
[rc-palette]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/apps/desktop/renderer/src/App.tsx#L1323-L1344
[rc-reply]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/apps/desktop/renderer/src/project-agent/conversation/ReplyContext.tsx#L60-L89
[rc-notify]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/crates/peer-core-rpc/src/project_host.rs#L758-L781
[rc-schema]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/crates/peer-project-agent/src/memory.rs#L48-L112
[rc-path]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/crates/peer-project-agent/src/memory.rs#L319-L345
[rc-export]: https://github.com/ly-ccx/Peer-Agent/blob/66f85186f9fde9d7c16a9eb082672a33476c5c12/apps/desktop/electron/main/project-agent/project-memory-service.mjs#L176-L192
