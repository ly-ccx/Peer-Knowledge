# Peer 产品路线图

创建时间：2026-09-06
最后更新：2026-12-05（登记 ADR 152 rc.52 范围；前次登记 ADR 151 并行排期）

> 状态：活文档 / 产品规划真源。理念以[北极星](peer-product-alignment.md)为准，壳层以[改造总纲](peer-transformation-charter.md)为准；近期工作包、依赖与退出条件见[当前产品改造计划](peer-product-renovation-plan.md)。
> 本轮是计划梳理，不实施全部工作包，不合并 PR，不安装或发布产品。

## 1. 当前方向

Peer 是一个人把真实工作交给本机代理、只在关键节点回来拍板的任务委托系统。代理持续推进，交还前证明结果；验证归代理，签收按既有策略，细节按需披露。

体验主线是**安静委托，清晰交接**。六个判断标准：意图有回执、行动有归属、执行有边界、结果有依据、中断可恢复、注意力归用户。具体视觉、交互与动效规则以最新三份体验规范为准，不在路线图里另立配色、组件或状态机。

Desktop/TUI/CLI/远程表达同一套本机 Runtime 事实；模型负责认知，本机负责能力与 Evidence。手机/远程是入口扩展，不能提高授权范围或另起执行真相。

## 2. 文档分工

| 来源 | 管什么 | 使用规则 |
|---|---|---|
| [peer-product-alignment.md](peer-product-alignment.md) | 人群、品类、责任、价值、委托链 | 产品方向冲突以它为准 |
| [peer-transformation-charter.md](peer-transformation-charter.md) | 壳与阶段，历史 A–E、当前项目代理壳 | 不以旧原型 A 指挥新机器人壳 |
| [体验规范](../../knowledge/specifications/peer-product-experience-standard.md)、[交互契约](../../knowledge/specifications/peer-human-agent-interaction-contract.md)、[动效](../../knowledge/specifications/motion-system.md) | 怎样表达、怎样交接、怎样变化 | 后续所有产品开发的体验基线 |
| 本文 | 当前事实、近中远景、有序赌注 | 排序不自动批准能力与权限变更 |
| [peer-product-renovation-plan.md](peer-product-renovation-plan.md) | 当前工作包 E00–E14、R0–R4 批次与依赖 | 对现有实现做收敛，按实际范围领卡 |
| [v0.1.0-release-plan.md](v0.1.0-release-plan.md)与发布记录 | 0.1.0 范围、候选、验收和 GA | 历史故事不覆盖新存储/权限契约 |
| [ADR74](../../knowledge/decisions/74-deployment-surfaces-and-local-storage.md)等对应 ADR | 部署、身份、存储与能力边界 | Proposed 不当 Accepted；已有 ADR85 多入口不因 74 未实施而被抹去 |
| [ADR 121](../../knowledge/decisions/121-desktop-session-windowing-contract.md) | Desktop 会话窗口：冷路径切片、热路径 open block、P2 统一 Session Service | 基线为已发布 `0.1.0-rc.36`（`PeerAgent/dev/0.1.0`）。执行与 Evidence 仍在用户侧节点；经典正文保持文件，Bot 走其 SQLite 适配器 |
| [交付状态](peer-delivery-status.md) | 已实现、已集成、已验证、已发布分别记录 | 未核对旧专题不当现行缺陷 |
| [ADR 147](../../knowledge/decisions/147-unified-matter-dossier-default-intake-and-verified-closure.md) · [Desktop / Native TUI 2.0 设计](./peer-matter-dossier-2-0-design.md) | Matter 2.0 默认建单、交付闭环与双端规格 | rc.51 三期实施，按最终候选登记验收 |
| [ADR 148](../../knowledge/decisions/148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md) · [Desktop / Native TUI 2.0 设计](./peer-persistent-workspace-2-0-design.md) | Bot 名册与多方协同、按需工作、产物、例行与记忆规则 | 随 rc.51 合批实现与验收 |
| [ADR 149](../../knowledge/decisions/149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md) | Browser Use 2.0 · Rust CDP、精简 AX、受限视觉证据与用户接管 | Item #154，Phase 0–3 纳入 rc.51，与 146/147/148 合批，候选门见 D8 |
| [ADR 150](../../knowledge/decisions/150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md) | 可插拔多 Runtime 与四层统一用量，Codex / Claude 原生协议优先 | Item #156 / #157，rc.51 发版后 rc.52 优先交付 R1 |
| [ADR 151](../../knowledge/decisions/151-inter-bot-mail-targeted-broadcast-and-host-resource-lease.md) | 跨 Bot 异步邮箱、精准广播、宿主机资源租约 | Item #178 `e2573`，rc.52 的 B1/B2 与 ADR 150 R1 并行启动，B3 待双端 1:1 审验 |
| [ADR 152](../../knowledge/decisions/152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md) | 运行时瘦身、进展驱动执行与 Bot 自治 | Item #181（`e2738`，方案 B）与 Item #182（`e2745`），纳入 rc.52，候选另验 |

新主题先检查是否强化正确签收、授权和证明；移动 A 级边界先写/更新对应 ADR；再排进路线图。`design/product/` 中的一篇历史设想不是当期任务授权。

## 3. 当前事实（2026-10-23）

| 面 | 当前事实 | 对规划的意义 |
|---|---|---|
| 稳定 / 预览 | 稳定版 `v0.0.18`；最新预览 [RC26](https://github.com/ly-ccx/Peer-Agent/releases/tag/v0.1.0-rc.26)，tag `3583d06a` | 0.1.0 仍在 RC，不宣布 GA |
| 集成基线 | 远端开发线 `3583d06a`；本地试用组合 `cb2f5695` 多 10 个提交 | 本地功能不能混称已发布 |
| 在途 | 代码 PR197–200 open，其中 #199 draft；知识 PR67 draft | 按精确 head 和 ADR 依赖收口；本轮不执行合并 |
| 重要版本差异 | 本地已有 #197/199/200 最新 head；#198 只含 `c8423eb2`，未含当前 `86eb3fbb` | 不能以“本地合过 PR198”判断最新 TUI 修复已在试用组合 |
| 新规范 | 两仓 `codex/product-experience-standard` 已推送规范与 AGENTS | 纳入集成；push 不等于已进主线 |
| 已有产品基础 | 机器人壳、连续回复、主 Bot 权限、生命周期、核验、渐进读取/可移植恢复 | 不重复开发；优先一致性与恢复 |
| 发布证据 | RC26 记录完整候选门禁、240 图自审/Verify和隔离官方包恢复 | 只证明其版本与覆盖范围，本轮未重跑 |
| 仍有边界 | 真模型质量/时延、部分原生合成、Win/Linux交互安装、完整读屏、长期日用及 GA | 分别收口，不能靠截图数推导全部通过 |

精确来源、PR 状态和源码观察见[当前改造计划 §2–§6](peer-product-renovation-plan.md)。[固定 RC26 记录](https://github.com/ly-ccx/Peer-Knowledge/blob/43fece5fde940d60009158382450b0a5533374c5/playbook/v0.1.0/rc26-candidate.md)保留原始失败、复验和覆盖限制。本轮没有重新认证发布包或当前个人安装实例。

## 4. 近景：0.1.0 可信闭环收敛

| 顺序 | 重点 | 工作包 | 退出依据 |
|---|---|---|---|
| 0 | 对齐版本、规范与在途依赖 | E00/E01 | 唯一基线、准确 PR head、ADR 状态、已交付与缺口清单 |
| 1 | 保住输入，正确接收与恢复 | E02/E03 | 机器人草稿隔离；未确认发送、引用和附件可恢复；IME、回执、重试不混淆 |
| 2 | 决策与结果如实交接 | E04 | 列表/对话/详情同一行动权；批准、执行、验证、签收、Git交回分别表达 |
| 3 | 用户掌握阅读与焦点 | E05/E06 | 不抢滚动、最上层键盘、可见焦点、抽屉和拖动能退出 |
| 4 | 共享组件与日用入口 | E07–E12，按修复路径推进 | Frost状态统一；新建/模型/附件/记忆/目标/多入口/恢复可理解可控 |
| 5 | 最终组合候选与 GA | E13 | 按[发版流程](../../playbook/release-process.md)冻结本轮候选并完成发布门禁、产品逐图审查、真实范围与七天日用/用户决策 |

这张表不等于“全部内容必须塞进下一版”。影响输入安全、决定真实性或核心可达性的确认缺陷优先修；不阻塞闭环的全面换皮、可选动效转 0.1.x。按依赖与结果推进，不按未经估算的日历承诺。

日常只做实现与内容/diff 审阅；测试、build/type/architecture/IPC、截图/交互回归留到版本/RC 发布，用户明确要求时才提前执行。必要的契约测试可以编写，但不得把自动运行变成每天的交接门槛。

## 5. 旧计划的处置

| 旧主题 / 表述 | 现在怎样处理 |
|---|---|
| 原型 A 任务树 + 独立工作台页作为默认目标 | A–E 的历史交付；新壳使用机器人列表与项目代理，不重新实施旧主页 |
| 阶段 F Proposed / 从零开始项目代理壳 | 更新为已有实现并进入 RC 收敛；GA 未完成不等于壳未实现 |
| RC1/2 安装与模型失败直接当当前状态 | 留作历史问题；先查后来修复与目标版本，不能复制到当期缺陷清单 |
| 0.0.12/0.0.19–0.0.26 落地版本表 | 历史分期思路，0.1.0 计划已取代；不重新走一遍地基/骨架 |
| 每个结果都进待验收、每一步都让用户确认 | 当前是代理验证、策略签收与例外拍板；权限跟随真实 scope |
| Memory、并行、目标、多入口仍全是“中景未做” | 已有基础能力，先做日用一致性；增量单独列项 |
| 任意旧版本可以继续写最新同一份数据 | 按当前存储兼容与完整备份策略；RC25/26 不沿用早期无条件降级故事 |
| 上下文栏、ACP 等旧专题 | 标明最后核对版本，需复核才能回到近期票；不能整体合并旧远程分支 |
| 每次功能都必须完整或定向测试/截图 | 服从 2026-10-22 最新 AGENTS：普通交付内容/diff，发布统一验证 |

## 6. 中景：个人闭环稳定后的增量

以下是顺序和条件，不是 0.1.0 的额外冻结范围。

| 顺序 | 增量 | 前提与边界 |
|---|---|---|
| M1 | 完成非阻塞体验收敛、结果时间线、证据/来源可定位性 | 先保住核心交接；过程按需，Canvas只是已有对象投影 |
| M2 | 更稳定的模型分工、质量自闭环与任务内部多角色 | 复用已有路由/Verifier/Runner；不改成虚拟团队，不重做协调内核 |
| M3 | 记忆与 Skill/playbook 的证据复利 | 区分已有记忆与新增候选/审核链；可查可撤，记忆不放宽权限、不默认上云 |
| M4 | rc.52 的多 Runtime R1 后紧接 Computer Use 混合架构、OS 级执行沙箱与确定性 Hooks 预研 | OS AX/UIA、按需视觉与交还协议另行评审；编号按图谱另行登记，通用 ACP Client 随 ADR 150 R2 |
| M5 | 可嵌入 Runtime 与本机数据面的按需加厚 | 公共Runtime包、现有存储已经存在；新拓扑先按ADR评审，不做全库迁移。会话读取窗口与列表预览以 [ADR 121](../../knowledge/decisions/121-desktop-session-windowing-contract.md) 为准，在现有 JSONL 与 Bot SQLite 上收敛接口 |
| M6 | 内网 Gateway、身份/设备配对、远程体验与手机伴随面扩展 | 先完成部署/身份/委派的契约；现有0.1.0远程看/发消息继续保留；远程批准/附件另行A 级设计 |

M4 与 M5/M6 是不同扩展线，不能为了遥控演示绕过稳定的本机闭环。新型 webhook/邮件/日历触发、跨目标依赖、模板等按实际需求单独评审，不借最新设计规范一并扩范围。

## 7. 远景与明确后置

个人闭环稳定后再考虑小团队转交/共同验收、共享 Skill 审查、企业身份与策略、云增强长时工作。模型和执行节点可以变化，但本机能力授权、任务身份与 Evidence 不能被云端聊天替代。

更晚的探索包括 L3 系统 UI Computer Use、多设备接力、多人实时 Canvas、Skill市场、有预算的 swarm 与多 Peer 网络。它们不成为当期主页或营销主语，不作为 0.1.0 发版的隐含前提。

继续守住：零账号本机默认；不默认同步工作区/密钥/Evidence；Gateway 不成为执行真源；知识仓不迁入业务数据库；不做旁路能力、无限白板中心、企业工单台、代理群聊角色扮演或静默高风险自治。

## 8. 更新规则

- 实现、集成、发布、验收分别记录；任何一项变化都更新首页当前事实，不只在页尾叠补记。
- 新事实带代码 SHA、PR/候选身份和覆盖范围；旧失败保留，不能直接沿用或抹去。
- 对应工作包被修复或明确后置时，同步本文、改造计划和交付状态；不要求每个像素修复改整个路线图。
- 改产品身份先北极星，改运行时边界先 ADR，改体验先对应规范，改批次顺序在本文与改造计划说明原因。
- 发版前重新盘点开放 PR，最终组合检查完成才推标签。Git commit 后同轮 push；用户工作区与运行实例保持完整。
