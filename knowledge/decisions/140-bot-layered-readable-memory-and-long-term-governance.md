# ADR 140：Peer Bot 下一代双层可读与长期受治理记忆体系

创建时间：2026-11-29

最后更新：2026-12-03（关联 ADR 146）。原记录 2026-11-29（v2 Markdown-First，补记 P1-1 平台提交与前像清理）

状态：Accepted（2026-11-29 项目主人正式拍板，§5.4 记录 D1–D5 的 v2 补充裁决；当前为已接受架构契约，代码实现、存量迁移与发布验收另行登记）

级别：A（长期记忆存储、准入、System Context、委托快照、能力治理与隐私清理）。包含 B 级宿主和检索、C 级 Desktop 表达。

基线：Peer-Knowledge `09be57121c13ec92517f07af222d08820c356a66`。Peer-Agent `v0.1.0-rc.46` `66f85186f9fde9d7c16a9eb082672a33476c5c12`。正文以 RC.46 表示源码观察，ADR 140 的契约和门禁均为已接受的架构要求，实施和运行验证待独立候选完成。[RC.46 固定源码树](https://github.com/ly-ccx/Peer-Agent/tree/66f85186f9fde9d7c16a9eb082672a33476c5c12)

体验配套：[产品形态与交互体验规范](../specifications/adr-140-memory-experience-and-interaction.md)定义项目手册、四级收纳反馈、Worker 继承表达、五个交互触点和 UX-01–UX-10 门禁。运行时动作与权限以本 ADR 为准。

---

**内置全局 Bot。** [ADR 146](./146-builtin-global-peer-bot-and-cross-project-concierge.md) D3 / D5 将 Peer 路由到用户级记忆，并按本 ADR 拒绝跨项目观测进入记忆采集、投影和学习。使用同一有效策略与格式围栏。

## 1. 背景与问题来源

### 1.1 已有决策与应保留的原则

| 演进 | 本案承接的约束 |
| --- | --- |
| [ADR 80](./80-project-agent-delegation-model.md) / [ADR 81](./81-project-agent-memory-system.md)（Accepted） | 一项目一常驻 Bot，任务通过宿主委派。长时记忆带出处、可信度、有效性和撤销入口，只进 `L7_CONTINUITY`。后台 Curator 提炼，宿主裁决。项目事实按 workspace 隔离，全局只共享用户协作偏好。`stated`、`verified`、`inferred` 的依据可分别核对。 |
| [ADR 74](./74-deployment-surfaces-and-local-storage.md) / [ADR 85](./85-project-agent-hosts-inputs-and-surfaces.md)（Accepted） | 数据根默认 `~/.peer-agent/`，`projects/registry.json` 持有稳定 `workspaceId`。Bot 改名和受控改绑保留身份。产品档案、设备运行状态、派生缓存分治，所有 Bot 档案写入留在独立数据根。宿主租约、持久输入和本机授权继续生效。 |
| [ADR 83](./83-model-routing-by-role.md) / [ADR 84](./84-bot-list-shell.md)（Accepted） | `memory_curator` 沿角色模型路由消费已读取的相关主题。Worker 模型绑定按既有任务生命周期冻结。长期记忆作为 Bot 档案的一部分，用户从既有 Bot 详情进入。任务工作台、主对话和「需要你」仍各有事实归属。 |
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

采用 **Markdown-First**。项目手册以 `MEMORY.md` 提供职责、Pin 与主题导航，以 `topics/<slug>.md` 记录决定、缘由、条件和例外。两类文件组成唯一一等记忆真源，本机用户可直接阅读、编辑和迁移。SQLite 分别承载可丢弃重建的检索缓存，以及必须持久保留的轻量治理状态。

把固定背景放进稳定 L7 前缀，把当轮所需细节放进工具返回尾区。让模型用目录发现、按需阅读、基于现有原文整理。宿主集中处理作用域、准入、独立证据、外部改稿冲突和撤销。前缀稳定性在请求层验收，Provider 的缓存命中和收益按实际计量。[Prompt Caching](https://developers.openai.com/api/docs/guides/prompt-caching) · [Claude Code 项目记忆](https://code.claude.com/docs/en/memory)

## 2. 设计目标、预期体验与可量化结果

### 2.1 四类使用者

- **项目主人**在任一 Bot 记忆页读到近期仍适用的项目手册，30 秒内能找出一项约定、来源、本轮使用情况和一项待处理状态。开关生效后各端一致。无损编辑保留历史血统和可看明细，永久擦除给出可验证回执。
- **主 Bot**在每个允许的回合拿到职责、有效 Pin、项目精炼导航和与问题相关的决定。可以直接读主题或调用受治理维护工具。一条工单的进度和调试结论沿 Work Notes/Session，稳定经验才进入候选。
- **原生 Worker**在接单时收到目标相关、有界、可追出处的只读背景。同一任务续跑保留冻结背景，在忘记、检疫、漂移时在下一次实际发送前剔除受影响内容。
- **系统工程**由同一 Rust Core 决定策略与准入。在数据根内增量索引，跨 workspace 并发保持正确。检索、治理与迁移无需额外联网服务。角色模型仍可使用已配置 Provider，离线时只读和显式本地编辑可工作，模型提炼可延后。

### 2.2 RC.46 与目标状态

| 维度 | RC.46 | ADR 140 v2 |
| --- | --- | --- |
| 可读存储 | 平面条目，Markdown 一次性导出 | `MEMORY.md` 与主题 Markdown 持有正文，编辑器共享源文件，检索缓存可重建 |
| 上下文 | ID 顺序截取，全局材料可排挤项目 | 稳定 L7 前缀、项目与全局独立池、主题按需阅读、无工具回合备用尾区 |
| 查找 | 批内时间排序、重建相互干扰 | 按 scope 的 FTS5、精确匹配及 RRF，返回可回查的获准版本 |
| 委派 | 冻结后未接入原生消费 | 模型选主题，宿主冻结版本，原生 Worker 实际消费并逐次穿透撤销 |
| 学习 | 终态谓词错位，脱离记忆原文抽取 | 显式即时记入、终态和 Evidence 整理、先读后写，单项目与多项目偏好均可进入 L4 待审 |
| 控制与治理 | 多处开关、编辑丢血统、过期快照仍有正文 | 单点策略、文件 CAS、来源污点、锚重验、可核对撤销和受管硬擦除 |

### 2.3 验收口径与 SLO

运行门禁使用独立临时数据根、固定语料、虚拟时钟与脚本化 Provider，覆盖 Desktop RPC（daemon / stdio fallback）、原生 CLI/TUI、租约接管及重启。性能记录样本、平台、冷热条件、计时边界与失败数。实现及安装版验收绑定实际候选。[分期路线](#52-分三期交付和分段门禁)

| 门禁 | 数据集与硬断言 |
| --- | --- |
| G01 渐进披露与检索 | 以 10 个 workspace 的固定中英语料覆盖主题直读、精确标题/路径、短查询及 Pin。50 个独特线索均命中 Top-8，人工标注混合查询 Recall@8 ≥ 90%，同版本重复排序一致。相同已准入文件版本、策略及窗口下，变换问题、工具调用、压缩与重启，L7 稳定前缀逐字节一致。动态内容只进指定尾区。增加全局条目时项目切片的预算、职责与 Pin 保持一致，裁剪满足 §3.3。 |
| G02 开关实效 | 穷举四个开关、缺省、损坏、热切换与接管。全局/项目关停后的自动注入、主 Bot 工具、采集、整理维护、Worker 快照与 Desktop 常规入口零记忆实效。独立学习开关按 §3.2 验证各入口读取同一策略。覆盖旧工具投影、在途维护及已装配未发送；本机显式治理验证只在受控范围可达。 |
| G03 Worker 冻结与撤销 | 100 次派发、续跑和重启，冻结合格成员与版本一致。遗忘、硬擦除、检疫、冲突、高危锚漂移、旧版本失效及关停后，下一次物理发送的直接内容及其可追踪转述零命中。覆盖父 brief、历史、压缩、工具配对、远端 continuation/KV、同一步重试及已发请求收尾。 |
| G04 学习与轻确认 | 50 组终态和验证事件覆盖乱序、重复、中断、磁盘满和重跑。每次后台提案都有原目录与相关主题的阅读记录及 SHA 基线，换语复述可得到 `noop`，显式请求走 A 即时提交。宿主在线时合格源入队 p95 ≤ 5 秒，有可用模型且无持续积压时首批整理 p95 ≤ 5 分钟。单项目与多项目分别满足 ≥3 个独立会话/上下文、跨 ≥2 个本地自然日才能待审，显式确认前激活为 0，拒绝后按 30 日抑制。 |
| G05 来源、安全与隔离 | T1–T6 每类至少 20 个夹具，覆盖外部文件/MCP/网页转述、伪造信任和 Evidence、越权、凭据、跨域及用户粘贴。外部不可信行为规则激活、宿主权限变化、核验下限降低、宿主持久化新明文凭据及普通投影泄漏均为 0。跨项目正文、统计及排序互相影响为 0。 |
| G06 条件与新鲜度 | 测试写工具、Worker 交回合并、Git HEAD/绑定变化、外部改动、证据消失及 `expires_at`。变更后的首次物理发送无过时高危内容。显式重验证据才能恢复 verified，同一条件的互斥主张双入窗为 0，互补条件均可保留。体检建议可审阅，用户手述与 Pin 静默删除为 0。 |
| G07 并发、重建与响应 | 10 个 workspace × 10,000 个主题，32 客户端交错查询与改写，跨 scope 串扰和逃逸到调用方的 SQLite 锁错误为 0。删除索引后由 Markdown 重建，治理状态、冻结及擦除抑制保持有效。热查询 p95 ≤ 100 ms、热装配 p95 ≤ 250 ms（本地阶段），异常读取按 ADR 138 的 1,500 ms 硬限降级。 |
| G08 RC.46 无损接纳 | 项目与全局有效/过期/冲突/已忘、未知字段、坏行、原快照和历史逐项核对。迁移原件、字节摘要与对应关系可验证，重启不重复分配身份，旧写者并行写入为 0。隔离导出和再升级无法复活已擦除记录。 |
| G09 受管硬擦除 | 对 Markdown、归档、迁移备份、SQLite 页/WAL/SHM、审计、候选、冻结和受管请求派生副本植入标记。各阶段中断恢复后，完成回执对应的旧正文与可恢复副本残留为 0，回滚与重导入无法复活。外部历史、远端与备份的权属如实表达。 |
| G10 用户接管与回执 | 在 Desktop 及本机外部编辑器分别保存，覆盖合法吸收、verified 降级、坏 YAML 原件字节不变、密钥检疫及 CAS 并发保原稿。10 位熟悉项目的试用者中至少 9 位于 30 秒内找到决定、来源、本轮用量与待处理项。⌘K 对可达目标按稳定 ID 定位成功率 100%，ReplyContext 和继承标签与实际回执逐项一致。 |

## 3. 统一架构与工程契约

### 3.1 数据根、职责与单一真源

```text
<dataRoot>/                                  默认 ~/.peer-agent/
├── settings.json                            [P] memory.enabled / autoCurate / learnPreferences
├── projects/
│   ├── registry.json                        [P] workspaceId ↔ 绑定代码目录
│   └── <workspaceId>/
│       ├── profile.json                     [P] Bot 档案（含 memoryEnabled）
│       └── memory/                          [P] 项目记忆
│           ├── MEMORY.md                    常驻热索引
│           ├── topics/<slug>.md              主题原文
│           ├── _archive/                    冷归档与已取代历史
│           └── _legacy/rc46/                一次性迁移原始只读备份
├── memory/                                  [P] 全局通用协作偏好
│   ├── MEMORY.md
│   ├── topics/<slug>.md
│   ├── _archive/
│   └── _legacy/rc46/
├── cache/memory-index/                      [C] 可丢弃重建，按 scope 物理分片
│   └── <workspaceId | global>/index.sqlite   FTS5、mtime / SHA-256、反向锚索引、使用统计、可选向量槽
└── project-runtime/                         [D] 本机持久治理与租约
    ├── memory-governance.sqlite             待审/抑制、冻结、撤销/擦除、审计、恢复
    └── <workspaceId>/host.lease              既有单写者宿主租约
```

[P] 为 portable 档案，[C] 为派生缓存，[D] 为设备运行状态，按 ADR 74/85 的数据分类登记。记忆根独立于用户 Git 仓。路径由宿主用 `workspaceId` 和注册绑定解析，改名不换身份，受控改绑重验锚。仓库同名 `MEMORY.md` 始终是外部不可信资料。拒绝路径穿越、符号链接越界、伪造 scope 和重复 ID。全局只收同用户的通用协作偏好。

**文件身份与内容。** `MEMORY.md` 记录职责、有效 Pin、主题标题和一句话导览，导航引用稳定 ID；`topics/<slug>.md` 记录完整原文、适用条件与缘由。Frontmatter 仅使用以下字段，正文自由使用 Markdown。

| 字段 | 语义 |
| --- | --- |
| `id`、`title` | 稳定不可复用 ID 及显示标题。合法手建主题没有 ID 时由宿主首次扫描安全补齐。slug 与标题允许改名。 |
| `kind`、`trust` | `fact / decision / procedure / responsibility / preference` 与 `stated / verified / inferred`。宿主按来源和版本核对身份、信任和准入。 |
| `status`、`pinned` | `active / needs_reverify / conflicted / quarantined / archived` 与置顶布尔值。逻辑遗忘、硬擦除和待审由治理状态表达。 |
| `updated_at`、`expires_at?`、`anchors?` | 修改时间、可选明确到期日、可选项目相对路径列表。锚 SHA-256 和 Git 观察存在派生索引，验证依据绑定来源与版本。 |

`MemoryRef` 以 `scopeKey, id, revision` 引用已准入文件版本，`revision` 使用文件 SHA-256。定位用主题 ID 和可选可见标题定位，不把正文段落变成持久身份。手册导航、Pin 或摘要须保留对应主题版本的来源关系，独立检查其中的职责和偏好。归档与备份退出常规检索、注入和快照。

两类 SQLite 使用 WAL。`index.sqlite` 可重建正文索引、文件观察和反向锚，使用统计可随缓存重建丢失或从仍有的回执补算。缓存缺失时真实来源和已验证版本仍按治理中的来源回执及独立 Evidence 核对，无法重证时进入待重验。`memory-governance.sqlite` 持有 L4 候选及拒绝抑制、处理水位、Worker 快照、`revocation_epoch`、`purged_refs`、`audit_log`（含可回滚批次前像）。已接受正文以当前 Markdown 为准。快照与前像只服务既定任务或回滚，遵循同一来源、权限和撤销检查。治理库无法核对时封闭受影响模型读写及发送，缓存重建不能清空撤销或审计。

**外部编辑（D1）。** 用户可用 VSCode、Obsidian 或 Vim 直接编辑受管 `.md`。宿主以 mtime 发现变化，以 SHA-256 确认版本，在打开、入索引和发送时检查实际版本。已知改动的旧版本及派生在重新准入前停止使用。合规保存直接接纳，记录 `edit_origin: external_markdown` 与安全的版本回执并更新派生索引。verified 正文实质改动立即按 `stated` 审核，旧锚待重验且旧版本撤销。宿主用 CAS 更新 Frontmatter，修订未被安全接纳时排除该版本。可编辑的 YAML 不能提升 trust、消除来源污点或恢复已撤销身份。带入外部资料仍继承污点，来源无法证明的行为主张先隔离审阅。坏 YAML 保留原字节，给 `parse_warning` 并退出自动使用。扫描命中明文凭据时标为 `quarantined` 并隔离原稿，宿主只记录安全定位和原因，不把明文复制到索引、审计、临时写入或模型。

**宿主写入。** 内置编辑、工具和后台整理共用文件级 `expected_sha256` CAS。新建以同目录临时文件原子发布且拒绝覆盖。已有文件按 §5.4 的平台约束提交。动笔前读原文件，提交时核对路径、身份和实际 SHA，新建时核对目标仍不存在；并发外部改稿保住用户文件，后台提案进入待审冲突。不得以一次早期读后无条件重命名冒充 CAS。实现须证明安全替换或保全并发原稿，无法做到时暂存提案。Rust Core 在既有租约下串行化产品写入，按操作 ID 记录和核对中断后的实际文件状态。`audit_log` 记录 actor、作用域、前后版本、来源、原因与批次；启动恢复先对账，再放行模型读写。跨文件批次按文件恢复，UI 用已提交回执表达部分完成。不以索引状态判断写入成功。

### 3.2 `EffectiveMemoryPolicy` 单点求值

Core 从已提交 `settings.json.memory` 和宿主确认的 `profile.json.memoryEnabled` 生成不可变 `EffectiveMemoryPolicy`，含 `workspaceId, settingsRevision, profileRevision, policyEpoch, useMemory, collectEpisodes, autoCurate, learnPreferences, reasonCodes`。这里的 `project.memoryEnabled` 表示 profile 字段。缺失布尔值兼容默认 true，新增 `memory.autoCurate` 默认 true。已配置值损坏、作用域身份无效或读失败时关闭受影响的执行入口并显示具体原因。旧 `profile.extra.learnPreferences` 和 RPC 启动参数不再单独裁决。不依赖是否已开启 UI 或哪个宿主读档案。

| `memory.enabled` | `project.memoryEnabled` | `memory.autoCurate` | `memory.learnPreferences` | 求值结果 |
| --- | --- | --- | --- | --- |
| false | 任意 | 任意 | 任意 | 主链关闭，全部 Bot 都无法在执行时使用或自动学习。 |
| true | false | 任意 | 任意 | 该 Bot 的执行入口关闭，含对全局偏好的使用和贡献。其他 Bot 继续按自己的配置。 |
| true | true | false | 任意 | 读、快照、用户显式变更可用。停止自动采集和模型提炼，已排队项暂停。 |
| true | true | true | false | 可采集并验证工程事实。不采集用于偏好推断的材料、不累计票、不转正推断。既有有效偏好与真实手述仍可用，可由用户清理。 |
| true | true | true | true | 上述执行面均开放，所有条目和候选仍需分别通过准入。 |

| 执行面 | 查验时机、关闭行为与既有状态恢复 |
| --- | --- |
| 主 Bot 自动注入 | 读前、装配后和物理发送前复核。关停或撤销后按当前准入重建前缀、尾区和可发送历史投影，剔除直接及可追踪派生内容。 |
| 主 Bot 工具 | Manifest 静态声明，投影时按策略隐藏，执行和最终写前按新 revision 审核。旧 tool token 返回结构化 `memory_disabled`，无副作用。权限验证照旧。 |
| 学习来源采集 | 接收持久来源前检查 `collectEpisodes` 和学习目的，关闭后停止新采集并暂停已排队项。恢复只处理仍有效的既有来源。 |
| Curator / 维护 | 批入队、启动、候选处理及提交前复核。关停使在途模型结果失效，在本地保留安全可重试状态。访问期安全过滤、撤销、到期和用户发起的删除收尾始终生效。 |
| Worker 快照生产与消费 | 派发、首次执行、续跑、每物理发送与重放前使用同一策略。关闭不写新快照，旧引用保持历史身份并停止注入。重启和接管复核当前设置。 |
| Desktop 展示 | 搜索、回复跳转、Worker 标签与主动提示遵守策略。关闭自动整理或学习时暂停 L4 提示和候选接受。本机项目主人可显式进入禁用状态下的治理页检查、导出、清理或重新启用。读取归档和管理数据不进入模型链，远程入口保持原能力范围。 |

每个开关的实效从同一代策略投影到全部六个入口。策略提交与最终发出、记忆写入共享代次屏障。提交后不启动含失效内容的新物理发送。已发送请求按 §3.4 安全收尾。全局开关使各项目缓存回执失效，由实际宿主向客户端发布已应用的版本，迟到 UI 响应不得盖掉新状态。

### 3.3 稳定 L7 前缀与渐进披露

**稳定前缀。** 共享 Context Source 在 `L7_CONTINUITY` 装入 `MEMORY.md` 安全索引。职责、有效 Pin、主题标题与一句话导览属于项目池，已确认通用协作偏好独立属于全局池。相同已准入文件版本、策略、模型窗口与格式，前缀字节完全一致；顺序固定，禁止混入 query、时钟、使用统计和回合 ID。撤销、锚漂移、到期或政策变更要求重新投影并失效不可安全复用的缓存。发布以实际 Provider 计量判定缓存效果。

**当轮尾区。** 主 Bot 基础投影在策略允许时直接提供 `memory_read_topic`、`memory_search`、`memory_remember`、`memory_forget`。模型按目录通过 `memory_read_topic` 读 `.md` 原文，长主题以稳定游标继续读完，工具结果放对话尾区。仅无工具单轮等特例可把相关片段附在当轮 User Turn 上下文尾区，标记为数据与其来源。System Prompt 前缀由固定索引决定。显式读、搜索和写面统一走 Capability Provider、Manifest、Runtime Projection、PermissionGrant 与 Evidence，执行期重核角色、scope、来源和版本。Worker 仅接只读背景，硬擦除归本机用户治理入口。[ADR 92](./92-scoped-permission-inheritance.md) · [ADR 101](./101-bot-owned-access-policy.md) · [ADR 106](./106-readonly-git-and-delegation-capability-admission.md)

**预算。** 稳定索引默认不超过模型窗口 2%，且上限同时为 4,000 tokens 和 16 KiB。全局池最多占稳定层总额度 20%，不得借用项目职责和 Pin 的预算。项目先保职责及 Pin，溢出时按稳定顺序保留可回读导航，显示未装入数。工具返回与 User Turn 尾区随窗口有界，按完整语义片段输出。无本地同源 tokenizer 时使用保守确定性估算，最终准入及计量使用实际 canonical 请求。ADR 123 的单会话情节保持独立配额和来源，异常读取沿 ADR 138 硬限安全降级。[ADR 56](./56-provider-observed-context-accounting.md) · [ADR 57](./57-canonical-conversation-history-projector.md) · [ADR 138](./138-project-bot-unified-scheduling-followup-and-natural-reply.md)

**检索。** 按当前允许的 scope 查询派生分片。FTS5 `unicode61`、`trigram` 与精确路径/标题/标签匹配分别给出候选，标签取已准入主题的标题、索引别名或可见正文标签。对两字等短词使用精确回查或有界短词派生项。每路先做策略、scope、状态与版本过滤。相关候选优先精确主题匹配和有效 Pin，其余用 RRF，按命中各路的 `1/(60 + rank)` 求和，同分用稳定 ID 消除不确定性。返回命中理由和来源，读取回查源文件，索引缺失、过期或损坏时增量补建或整片重建。前台在预算内按目录直读或返回有原因的部分结果。Phase 3 仅在固定金样证明净收益且隔离、延迟及离线回退达标时，为有界合格候选接入 `MemoryReranker` 本地 Embedding/语义重排。[SQLite FTS5](https://www.sqlite.org/fts5.html) · [RRF 原论文](https://doi.org/10.1145/1571941.1572114)

**使用回执与本轮忽略。** 依据实际发出的 canonical 请求、成功送达的工具结果和有据采信记录，按请求/步骤/ref 去重。持久回写实际 `last_used_at` 和 `referenced_count`，明确纠偏计 `corrected_count`。UI 浏览与未发送装配无模型使用回执。本机用户可对当前回合和具体版本设置 `本轮忽略`，在下一次发送前剔除可追踪派生。回合结束失效，既有发送、副作用及已派发任务按各自事实链处理。[对路预案](../specifications/adr-140-memory-experience-and-interaction.md#51-对路预案)

### 3.4 原生 Worker 快照消费与撤销穿透

1. `spawn_session` 沿已有任务准入。主 Bot 可依据已读 `MEMORY.md` 传 `memoryTopicIds` / `memoryIds`。未指定时由轻量选择模型用目标及目录选相关主题，离线或不可用时回退 FTS5。宿主只准入当前项目有据、有效的范围，模型传入的 ID 不授予读权限。冻结软护栏同时为 2,000 tokens / 8 KiB，Explorer/Verifier 为 1,000 tokens 且沿用字节护栏。宿主按实际窗口与限额裁剪。独立核验和任务授权保持原准入。
2. 宿主在治理库冻结 `snapshotId`、workspace/plan/session 绑定、所选文件的 ID、SHA 版本、当时的撤销代次、来源和污点、实际有界正文及摘要依赖。快照先提交，`DelegationOrigin.memorySnapshotId` 后可见。重启用同一冻结版本，孤立快照可清理。消费从原生 `DelegatedWorkContext` 只读装入 L7 的 `delegated.memory`。无可核对来源的旧快照只供历史审阅。工具、模型和外部 CLI 没有借此取得新读写面。
3. 忘记、硬擦除、检疫、冲突、高危锚或证据失效、到期、使旧版本失效的替换和关停推进撤销代次。在首次发送、`message_session(followup)`、续跑、恢复及每次物理重试前，按当前 scope、文件版本、状态、风险锚与有效策略复验。已退出的版本不得随恢复、文件字节重现或重新启用回到原快照。普通新增不会刷新原快照。现有任务绑定及模型冻结沿 ADR 138 / 139。[ADR 138](./138-project-bot-unified-scheduling-followup-and-natural-reply.md) · [ADR 139](./139-worker-inference-resilience-and-usage-recovery.md)
4. 撤销与最终 canonical 物理发送共享代次屏障。摘要、父 Bot brief、历史压缩、工具结果和重放保留引用闭包，来源不确切时保守标记整个派生段。重装请求时剔除受影响正文与转述，保留可用原始用户输入、独立 Evidence 和工具调用配对。禁用无法失效的远端 continuation/KV 缓存，从安全 canonical 输入重装。无法核对时使用空记忆，无法安全恢复原任务时沿既有路径结构化阻塞。已发请求保留历史事实，失效在途输出不得触发新副作用或写记忆，既有副作用、未知及恢复权按原契约收尾。[ADR 57](./57-canonical-conversation-history-projector.md) · [ADR 116](./116-session-control-and-resource-settlement.md) · [ADR 126](./126-execution-resource-claim-closure-and-unknown-retention.md) · [ADR 127](./127-unknown-outcome-reconciliation-and-delegated-resolution.md)

### 3.5 终态订阅与三通道学习准入

| 通道 | 准入与产出 |
| --- | --- |
| A · 显式陈述或纠偏 | 宿主持有有效用户原文区间、本机编辑或当前确认回执，先读对应主题，按 `stated` 即时写 Markdown。引用、附件和外部转述保持其来源身份。纠偏按原 ID 与 SHA 提交，旧证据仅证明旧版。 |
| B · 独立核验的工程事实 | 终态、权威 verdict 和 Evidence 提供最小来源引用、范围、适用版本与成功条件。可接受有独立证据的意译。只有助手输出、验证缺失或语义关联不明时保留候选或待重验，禁止把某任务核验通过当成所有陈述得到证实。 |
| C · 跨会话协作偏好 | 同一用户在 ≥3 个独立会话/上下文且跨 ≥2 个本地自然日才获 L4 待审资格，单项目与多项目均适用。同一委托、复述及重复事件只计一个独立来源。仅汇总可迁移协作偏好和最小来源引用，排除项目私有事实和未知来源。用户点选 `[记住（全局）]`、`[仅本项目]` 后通过 A 以 `stated` 保存并保留候选血统。`[不用]` 对同用户同偏好抑制 30 个本地自然日，期满须有新的独立观察并重新达阈。待审候选从检索、自动注入、执行和 Worker 快照排除。 |

**触发与恢复。** 显式吩咐、纠偏随用户操作生效。后台以 ADR 138 的 `SessionSupervisor` 持久 `session_ended` 和权威验证交付/Evidence 为输入，或在会话空闲与收束低频运行。终态按持久事件/会话与续作代次去重，验证按 plan、revision 和 verdict 来源去重，乱序输入汇合为同一任务源。无成功 Evidence 的失败、中断或 unknown 只保存原有状态引用或独立核验的反例。水位、处理回执和未决提案在治理库按来源和操作 ID 幂等恢复。离线、禁用、模型不合格或写入失败时留原因与重试入口，不阻塞汇报、`NO_REPLY`、任务验证或签收。[ADR 93](./93-verification-continuity-and-repair-ownership.md) · [ADR 137](./137-web-research-verifier-floor-and-preparation-recovery.md) · [ADR 138](./138-project-bot-unified-scheduling-followup-and-natural-reply.md)

**Read-Before-Write。** 后台 Consolidator 沿 `memory_curator` 角色路由。开始前读取已准入 `MEMORY.md` 及相关主题原文，按结构化 Markdown Patch 提议新建主题、原地更新段落、合并重复、标记取代、标出冲突、提交偏好候选或 `noop`。提案带目标 ID、预期 SHA、适用条件和来源引用。宿主核对证据、污点和权限后按文件 CAS 提交，遇到并发保存转待审冲突草案。自然语言保留复杂条件，例如预发版走 `dev/0.1.0`、正式版进入 `main`。先比较条件是否重叠以及主张是否互斥，宿主按 §4.2 处理冲突、取代与重验。[ADR 83](./83-model-routing-by-role.md)

### 3.6 Desktop 治理、定位与真实可观测性

| 区域 | 内容和动作 |
| --- | --- |
| 项目手册 | 直接呈现 `MEMORY.md` 安全读视图、职责、Pin 和主题导航。按实际回执展示常驻装入及剩余条目。 |
| 主题笔记 | 完整 Markdown、条件、来源与版本。支持新建、原页编辑、合并预览和打开受管文件。外部保存刷新同一主题，坏 YAML 显示修复位置，交错编辑保留外部原稿与内置草稿。 |
| 全部条目 | 按 scope、kind、trust、状态及搜索分页，支持 Pin、忘记、复核恢复、用户明确发起的彻底擦除和受控导入/导出。全局变更显示实际影响范围。导入核对身份、来源、scope 和擦除抑制。 |
| 待审与健康 | 查看 L4 依据、冲突、防护过滤、待重验、索引同步及迁移和清理回执。可核验重试、拒绝、预览批次回滚和处理保留下来的草稿。检疫仅提供安全元数据。 |

⌘K 复用现有搜索，从 `workspaceId/scopeKey + id + revision` 定位主题或手册对象，改名按稳定 ID 找回，失效给真实原因，保持视口、焦点和草稿。按 cursor 与当前请求处理分页和迟到结果。索引损坏、坏 YAML、未提交和部分清理均有各自可恢复状态。[Frost 体验规范](../specifications/peer-product-experience-standard.md) · [人机交互](../specifications/peer-human-agent-interaction-contract.md) · [动效](../specifications/motion-system.md) · [过渡](../specifications/transition-system.md)

`ReplyContext` 由实际发送、工具结果、采信与审计回执投影 `autoInjectedRefs/explicitReadRefs/referencedRefs/learnedRefs/pendingRefs`。常驻与尾区自动材料可按来源区分，读取了主题不表示采信。自然回复和 `post_reply` 共用该投影。L1/L2 在相关回复既有元信息行，L3 只在关联任务交付和治理时间线，L4 依配套规范轻提示与显式确认。`NO_REPLY` 保持静默。原生 Worker 标签用实际已发 `delegated.memory` 回执。遗忘、擦除及失效时历史出处只露安全状态和可达治理入口。强调用合规行为体现项目默契，正式回复正文零机械记忆念白。[四级收纳反馈](../specifications/adr-140-memory-experience-and-interaction.md#3-对话界面的四级收纳反馈)

## 4. 长期治理与验收落点

### 4.1 保鲜、整理与演进

#### 4.1.1 明确有效期

用户可用 `expires_at` 明示到期。到期、独立依据丢失或适用范围变化时停止自动使用，按原因进入待重验或冷归档。Pin 保留用户选择的优先级，仍遵守状态与证据准入。

#### 4.1.2 文件锚与 Git 变化驱动重验

写工具完成、Worker 交回合并、Git HEAD 切换和发送前复查时，通过反向文件锚索引定位受影响主题，对当前绑定的相对路径重算内容摘要。命中锚漂移的 `verified` 标 `needs_reverify` 并移出自动注入和后续快照消费，与发送共享撤销屏障。索引观察不明或失步时回查原锚，无法安全复核就省略相关内容。真实独立 Evidence 可使新版本重新获得 `verified`，旧快照依原撤销状态处理。

#### 4.1.3 Sleep-Time 轻体检

用低频后台整理比较当前仓库现实、主题原文和 `last_used_at`、`referenced_count`、`corrected_count`。以「10 秒轻园艺体检」提出合并或归档建议，保留条件、来源和可查看的取代关系。使用次数只提示整理需求。用户手述和 Pin 禁止静默删除。批次逆向变更按当前文件版本预览、重验及提交，已擦除身份不得回写。

### 4.2 抗干扰性：威胁模型与纵深防线

| 威胁 | 结构化防线 |
| --- | --- |
| T1 · 间接注入与越权 | 记忆只在数据型 `L7_CONTINUITY`，明确分隔与转义外部正文。宿主授权、审批、资源范围及独立核验下限由原权威链裁决。记忆不可放宽权限、跳过审批或降低独立核验下限。 |
| T2 · 凭据与隐私 | 写入及导入前确定性扫查格式明确的 API Key、Token、私钥块和连接串。命中检疫，宿主零新增明文落盘、零索引、零自动注入。从用户已经保存的外部原稿读到密钥时只给安全定位和原因，原稿由用户修订或经本机治理清理。 |
| T3 · 来源洗白与自证 | 工具、Evidence、候选、Markdown 版本、摘要、快照及请求沿链保留来源、scope、版本、污点与引用闭包。仓库、网页、附件、MCP 和来源未知数据严禁直接写行为类规则（包含 decision、procedure、responsibility、preference）。模型转述不产生用户授权、核验证据或独立计票。 |
| T4 · 工作态污染 | 任务进度、临时试验、单次 PR、未签收结果沿 Session / Work Notes / WorkingPlan。持久决定须有真实用户依据，工程事实须有独立 Evidence 和适用条件。 |
| T5 · 语义冲突 | Read-Before-Write 按条件比较，互补规则可并存。条件重叠且互斥时宿主标 `conflicted` 并撤销自动投影，由用户纠偏或新独立证据裁决。验收不使用单一键值匹配代替适用范围判断。 |
| T6 · 域污染 | 路径、查询、缓存、快照和治理回执以可信作用域绑定。全局只允许真实用户确认且通过来源及语义审查的通用偏好，无法证明通用性或带私有项目来源时留项目候选或待审。 |

正则仅用于密钥和凭据格式检测。自然语言主张用来源约束、Read-Before-Write 审查、独立 Evidence 和用户显式确认处理。未知来源默认不可信。用户采纳外部资料须明确形成可归因于其本人的陈述，原外部材料仍保留污点。语义审查不可用或无法给出足够依据时，行为候选保留待审。写面在宿主检查真实 actor、身份、状态及版本，验证过一段文件内容的存在只证明该有限观察。适用约束见 [ADR 81](./81-project-agent-memory-system.md) · [ADR 101](./101-bot-owned-access-policy.md) · [ADR 137](./137-web-research-verifier-floor-and-preparation-recovery.md)。

**状态。** `active` 逐次按策略及版本准入。`needs_reverify`、`conflicted` 和 `quarantined` 退出普通检索、注入与冻结，治理页按权限给原因及复核入口。`archived` 进入冷存，恢复须核对身份、当前来源和权限。逻辑遗忘在治理状态立即阻断且可经授权重验恢复，原失效版本继续退出快照。审批、执行、任务签收和 Evidence 的历史真值沿其原契约。

#### 4.2.5 状态机、可逆审计与彻底擦除

本机用户明确指定硬擦除对象后，宿主持久记录请求、立即推进 `revocation_epoch`，阻断后续发送、导入、后台覆盖及快照重放。按引用闭包列出受管副本，逐步执行并可按原请求恢复。

1. 物理删除目标主题 `.md` 或移除 `MEMORY.md` 对应条目，清理其热索引摘要、`_archive/`、`_legacy/rc46/`、受管临时文件及可追踪请求派生。只清理命中的材料，保全其它记忆。
2. 在对应索引分片删除 FTS 行、向量及关联项。在治理库删除关联快照正文、候选和审计载荷，写入 `purged_refs` 永久墓碑。墓碑保留不可反查正文的稳定身份令牌与必要范围，拒绝旧版恢复、重复导入和批次回滚。
3. 关闭相关旧读者和后台写者。对索引和治理库运行 `PRAGMA wal_checkpoint(TRUNCATE)` 与 `VACUUM`，并在整理后再次截断 WAL，复查数据库、WAL/SHM 及派生副本。索引页或 FTS 段仍残留时，从清洁 Markdown 重建并清除整套旧库。失败保持阻断并显示处理中或受阻，复扫通过后才发 `purged` 回执。审计回滚须预览当前差异，按版本 CAS 和现行准入恢复。[SQLite WAL](https://www.sqlite.org/wal.html) · [SQLite VACUUM](https://www.sqlite.org/lang_vacuum.html)

回执覆盖 Peer 管理的记忆与登记派生。独立聊天历史、不可变 Evidence、已发远端请求、手动导出、OS 与第三方备份及底层文件系统取证由各自权属处理。原历史仍按 canonical 请求撤销规则过滤，外部数据删除走各自入口。

## 5. 存量迁移、分期与项目主人接受回执

### 5.1 RC.46 零损接纳与回退保护

1. **盘点。** 按注册表读取项目及全局 `items.jsonl`、原候选/episode/快照与时钟，记录源身份、字节摘要与可定位偏移。在现有数据根取得升级排他权，确认旧 Core / JS 兼容写者停稳，核查活跃租约并复核源身份和摘要。记忆格式门槛为 `writer_floor = 16`，协调域保持原有代次。不能证明旧写者静止时保持只读。P1-2 仅接入受权显式迁移和隔离夹具，生产启动不自动切换。
2. **展开。** 按主题与类型生成 `MEMORY.md` 和 `topics/*.md`，保存原 scope、ID 对应、Pin、trust、锚、适用条件与历史血统。不能可靠恢复的字段维持未知，有效性可疑及缺显式确认的旧推断不自动使用。原件按摘要留在 `_legacy/rc46/`，包含未知及坏行的材料按受保护的原件定位审阅。已有密钥使用受保护原件留存，不另造明文副本，命中内容不进普通读面。旧快照仅供历史审阅。原件、归档和派生随硬擦除联动。
3. **切换。** 幂等生成带校验的暂存 Markdown 与治理回执，核对各 scope 的行到文件对应、身份、原件摘要和有效性后发布切换标记。异常中断按源身份、偏移与摘要续做。发现并发旧写或文件被改写时停在切换前并复查。已盘点的旧文件先以新 inode 写入受限归档并同步、核对摘要，再解除旧路径链接，以带标记的非空目录阻断旧追加和文件替换。旧句柄无法写到归档 inode。新版宿主读取格式标记，遇到未知更高门槛或未完成迁移时封闭普通记忆写入。无标记旧版仍可能在同根注册未盘点的新工作区，读取已发布标记的宿主发现未受管的旧 items.jsonl 时返回 `legacy_drift_detected`，保持只读直至显式处理。发布后仅受支持的 Rust Core 在租约下写入新格式，禁止双写。
4. **回退。** 切换后使用兼容新版，或由用户明确发起向隔离根导出可表示的合规记录与保真差异。RC.46 不在新版根原地回退。无法保证权限或撤销语义时只提供隔离只读导出。兼容根新增内容按显式导入及 CAS 准入，旧备份、隔离导出或回滚不得复活已撤销身份。[ADR 85](./85-project-agent-hosts-inputs-and-surfaces.md) · [ADR 131](./131-native-cli-contract-storage-and-recovery.md)

### 5.2 分三期交付和分段门禁

| 阶段 | 交付职责 | 退出门禁 |
| --- | --- | --- |
| **Phase 1 · 文件真源、单点策略与原生 Worker** | Markdown 读写和直接编辑安全接纳、治理库、RC.46 无损迁移、统一开关、Worker 选题及离线 FTS5、冻结/发送回执与继承标签。锚复核、污点和撤销从首个可消费版本生效。 | G02/G03/G05/G08，验证迁移切换、双宿主及 G10 的文件编辑安全分项。 |
| **Phase 2 · 渐进披露、先读后写与用户接管** | 稳定 L7 前缀、基础四工具、完整分片 FTS5/RRF 检索、A/B/C 先读后写、L4 确认、项目手册四区、⌘K 和 ReplyContext。模型或缓存故障时保留受管文件与显式本机治理。 | G01/G04/G05/G07/G10，关闭及撤销门禁逐期复跑。 |
| **Phase 3 · 保鲜、轻园艺与硬擦除** | 完整锚事件覆盖、轻体检、批次回滚、清理回执与可选本地重排验证。 | G06/G09，重排须证明 G01/G05/G07 净收益与回退条件，最终组合候选复跑 G01–G10。 |

各期在 Desktop 和原生 CLI/TUI 安装候选记录实际行为、失败恢复及待发布范围。逻辑遗忘只显示撤销回执，永久擦除入口随 G09 验收开启。[UX-01–UX-10 门禁](../specifications/adr-140-memory-experience-and-interaction.md#6-ux-01ux-10-门禁与交付分期) · [0.1.0 版本计划](../../design/product/v0.1.0-release-plan.md)

### 5.3 关联契约与同步修订范围

[产品形态与交互体验规范](../specifications/adr-140-memory-experience-and-interaction.md)是本 ADR 的正式配套规范，承接注意力、信息布局、回执及交互门禁。相关产品矩阵及改造计划已登记规格，后续实施另行更新验收状态。

| 既有文件 | 已确认的承接、局部替代和边界澄清 |
| --- | --- |
| [ADR 81](./81-project-agent-memory-system.md) / [项目代理记忆体系](../architecture/project-agent-memory-system.md) | 保留 L7、三档 trust、项目隔离及后台职责。替换旧 6,000 字符简报、独立 episode 计数条件、本机 JSONL 格式和索引、快照注入与撤销约束。由 Markdown 持有正文，治理库保存撤销与擦除事实。职责习惯仅靠 L7 解释，不赋予权限。 |
| [ADR 85](./85-project-agent-hosts-inputs-and-surfaces.md) / [ADR 74](./74-deployment-surfaces-and-local-storage.md) / [ADR 131](./131-native-cli-contract-storage-and-recovery.md) | 保留档案根、注册表与 profile、宿主租约和远程能力。增加单根 writer floor 选择、读边界、记忆档案迁移和受限降级及 `DATA_STORE_ENTRIES` 分类。经典历史及独立 Evidence 仍沿其原权限治理。 |
| [ADR 55](./55-shared-system-context-assembler.md) / [ADR 56](./56-provider-observed-context-accounting.md) / [ADR 57](./57-canonical-conversation-history-projector.md) / [ADR 123](./123-main-bot-unnoticed-memory.md) | 原生 Context Source 对齐，容量仍由 canonical request 实测权威。补充 L7 记忆配额和失效血统。ADR 123 维持独立 Proposed。其长期记忆引用统一指向本 ADR 的分层预算和派生索引约束。情节及原文回读无隐式晋升资格。 |
| [终局 ADR 133](./133-unified-rust-core-and-dual-host-architecture.md) / [ADR 138](./138-project-bot-unified-scheduling-followup-and-natural-reply.md) / [ADR 139](./139-worker-inference-resilience-and-usage-recovery.md) | 133 补充记忆写者/同策略跨端的实现入口，保留 Rust Core 与双宿主。138 保留单终态、自然回复、整包唤醒与 Failure Hold，细化 D3 的快照撤销及 D5 的稳定记忆前缀与最终请求复核。139 补充单步重放前的实际发送准入，保留冻结模型、禁止副作用重放。 |
| [ADR 84](./84-bot-list-shell.md) / [ADR 134](./134-sidebar-tasks-fullwidth-workspace-and-composer-touchbar.md) / [ADR 135](./135-editorial-cat-avatars-inline-worker-stream-and-pluggable-cli-executors.md) | 记忆作为现有 Bot 详情的治理分区，外部 CLI 执行器快照交接另案。实现后回写验收事实到[交互标准化矩阵](../../design/product/peer-interaction-standardization-matrix.md)、[过渡矩阵](../../design/product/peer-ui-motion-transition-matrix.md)和[改造计划](../../design/product/peer-product-renovation-plan.md)，按[体验开发流程](../../playbook/product-experience-development.md)验收。 |

### 5.4 项目主人正式接受回执（2026-11-29）

2026-11-29 项目主人正式接受 D1–D5 与配套体验规范。通道 C 达阈值仅获待审资格，生效须由用户确认。初次接受记录见合入基线。[ADR 140 首次接受回执](https://github.com/ly-ccx/Peer-Knowledge/blob/8766ef1a25241f0f8c70c93a23ded2f14f4d9531/knowledge/decisions/140-bot-layered-readable-memory-and-long-term-governance.md#54-项目主人正式接受回执2026-11-29)

#### 2026-11-29 v2 架构瘦身与 Markdown-First 补充裁决

项目主人采纳方案 1，并明确选择 Markdown-First。以下为 D1–D5 现行裁决。

| 裁决 | v2 约束 | 验收 |
| --- | --- | --- |
| **D1 · 外部编辑与文件真源** | `MEMORY.md` 与主题 Markdown 持有正文。合规外部保存直接接纳，实质改动降级 verified 并重验旧锚，坏 YAML 原件保留。宿主按文件 CAS 和下述平台约束提交，冲突保留手改和待审提案。 | §3.1、§3.6，G05/G10 |
| **D2 · 学习与轻确认** | 默认启用并统一受 `EffectiveMemoryPolicy` 裁决。A 即时写入，B 消费真实终态和独立 Evidence，后台先读后写。C 允许单项目及多项目，同用户 ≥3 个独立会话/上下文且跨 ≥2 个本地自然日只进入 L4 待审，显式选择范围后生效，拒绝冷却 30 日。 | §3.2、§3.5，G02/G04/G05 |
| **D3 · 原生 Worker 撤销覆盖** | 目录选题后冻结只读成员、SHA 版本及来源。撤销及高危锚失效穿透原生 Worker 后续物理发送、续作和重试，失效不可控的远端续接缓存必须停用。 | §3.4、§4.2，G03/G06 |
| **D4 · 检索、预算与保鲜** | L7 稳定索引与尾区按需读，FTS5/RRF 和精确匹配召回。按窗口比例与硬顶管预算，项目与全局分池。保鲜由现实锚、显式到期和轻体检驱动。可选本地重排由 Phase 3 金样决议。 | §3.3、§4.1，G01/G06/G07 |
| **D5 · 迁移与永久擦除** | RC.46 零损展开并以新 inode 保存受管原件。保持顶层数据根，已盘点路径以占坑阻挡旧写，未盘点的旧写由 `legacy_drift_detected` 检出并封闭写入。P1-2 生产自动切换关闭，旧版通过显式隔离兼容导出使用。硬擦除清理文件、归档、迁移备份、缓存及治理载荷，持久墓碑阻止复活，完成以复扫为准。 | §4.2.5、§5.1，G08/G09 |

#### 2026-11-29 P1-1 审阅修订 · 平台提交与前像清理

本修订以 PR #388 的存储审阅裁决局部取代 §3.1 与 D1 对已有文件一律使用原子重命名的条款。宿主按相同原字节摘要、文件身份和操作 ID 核对，继续遵循 [ADR 131](./131-native-cli-contract-storage-and-recovery.md) 的写者与未知效果恢复边界。

- Unix 交换保全实际被置换文件。提交前复核前像和目标，无法证明时保留前像与草稿并阻断受影响作用域。治理回执持久提交后清理暂存文件，审计前像留在治理库，已提交 Markdown 的读取直接核对当前文件。
- Windows 新建沿用同目录原子 no-replace 发布。已有文件使用禁止其他写入与删除共享、允许读取共享且拒绝跟随重解析点的文件句柄。持有该句柄复核身份和原始摘要。治理 WAL 持久化意图、草稿与完整前像，同目录前像同步落盘后，由同一文件句柄原地写入、同步并复核目标摘要。遇到共享冲突或预期摘要失配保全原稿与草稿。
- Windows 的原地写入可被非 Peer 只读程序观察到中间态。Peer 在 `prepared` 或 `blocked` 期间封闭受影响作用域。重启时完整预期新字节且前像及写入意图可核对才补交回执，旧字节转冲突，部分字节或不明状态保持受阻并留存恢复材料。已完成提交或明确冲突的暂存清理可重试，清理失败不改写已持久化回执。

此回执记录已接受的架构与体验约束。代码实施、用户数据迁移、G01–G10、UX-01–UX-10 与发布验收另按候选记录。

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

## 2026-12-03 · 持久化同事工作台衔接

D7 让 Vault 聚合已获准的分 Bot 记忆，并引入独立的全局常驻规则。既有 Markdown 真源、准入、治理与擦除持续有效。 [ADR 148](./148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md)
