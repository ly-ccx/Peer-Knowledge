# 0.1.0 任务卡总目录

创建时间：2026-09-26
最后更新：2026-12-04（登记 ADR 151 并行排期）。上次登记：2026-12-03（登记 ADR 150 多 Runtime 与统一用量）

> 用途：把 0.1.0 的全部工作拆成可以单独派给任何模型执行的任务卡。  
> 地位：执行层合同。方向与范围以 `design/product/v0.1.0-release-plan.md` 与 ADR 80–85 为准；执行规矩以 `playbook/project-agent-implementation-handbook.md` 为准（本目录取代手册 §7 的旧卡片）。  
> 冲突时的优先级：ADR > 版本计划 > 本目录卡片 > 执行手册示例。发现冲突按手册 §9 提交边界变更请求。

rc.51 Browser Use 2.0 的四期交付项见 [ADR 149](../../knowledge/decisions/149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md) D7；D8 登记夹具、历史回归、安全与性能验收口径，各项回执绑定代码候选。

rc.52 优先子项与 R1–R3 边界见 [ADR 150](../../knowledge/decisions/150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md) D6，协议探针、量化门与候选恢复回执见 D7–D8。

rc.52 的 [ADR 151](../../knowledge/decisions/151-inter-bot-mail-targeted-broadcast-and-host-resource-lease.md) B1/B2 与 ADR 150 R1 并行启动。B3 在双端 1:1 设计审验后实施。

RC 期间的分支、PR 目标和验证门禁按[发版流程](../release-process.md)执行。任务卡和历史回执中的旧分支或逐单 CI 约定已由该流程取代。

---

## 1. 文件

| 文件 | 内容 |
|---|---|
| `m0-prep.md` | P0-1 … P0-6：开发线、ADR 评审、基线、CI、入口指引 |
| `beta1-foundation.md` | B1-01 … B1-12、B1-R：执行宿主、待批准、设置迁移、项目身份、协议、SQLite、模型分工、开关、子会话原语 |
| `beta2-skeleton.md` | B2-01 … B2-17、B2-R：项目代理骨架与三件套界面（开关后） |
| `beta3-daily.md` | B3-01 … B3-11、B3-R：可日用能力、旧数据迁移、默认开启、全局入口 |
| `beta4-parallel.md` | B4-01 … B4-08、B4-R：并行、隔离、项目目标、恢复、记忆维护 |
| `beta5-surfaces.md` | B5-01 … B5-05、B5-R：TUI 与远程入口 |
| `rc-release.md` | RC-01 … RC-06、GA |
| `autonomous-coordination.md` | R91-01 … R91-05：主 Bot 自主协调、并行资源、取消重派、事件推进；已实施、合入并发布RC12 |
| `rc12-candidate.md` | RC12不可变源码绑定、正式发布、143张产品截图、30项升级恢复、签名包8个真实模型场景及覆盖限制 |
| `rc13-candidate.md` | RC13图片具体文件授权继承、核验截止、145张产品截图、31项升级恢复、正式签名包图片授权及重启、公开下载与覆盖限制 |
| `bot-reply-yield-feedback-20261016.md` | RC15“已收到后无动静”的真实时序、调度让出反馈修复、输入关联与验证边界（PR162，已随 RC16 发布） |
| `rc14-candidate.md` | RC14 自动图片权限卡、授权续跑/拒绝/取消/停止/实际五分钟超时、152张产品截图、32项升级恢复、正式签名包真实 HTTP 看图流程与覆盖限制 |
| `rc16-candidate.md` | RC16 持续推进、回复/子任务/历史错误分离、无默认累计执行上限；180 图自审、34 项升级恢复、正式签名包与公开更新验收 |
| `rc15-candidate.md` | RC15 Full 连续看图、中断核验恢复、小猫状态栏；候选源码、发布门禁与安装验证记录 |
| `bot-owned-access-policy.md` | ADR101 主 Bot 授权主体、子任务动态继承、逐文件修改评审与测试验收 |
| `input-prediction.md` | ADR115 智能输入建议；IP-00—IP-06 已实施，提前功能验证与限制见 input-prediction-validation.md；IP-07 版本门禁另行执行 |
| `intent-driven-coordination.md` | ADR117 意图驱动协调与目标闭环；四包源码自测完成；与 ADR116 的 RC32 组合契约见 ADR117 §15，发布门禁待执行 |
| `session-control-and-resource-settlement.md` | ADR116 任务控制、停止屏障、资源交接和遗留恢复；SC-01—SC-05 已实现并源码自审；SC-R 发布门禁待执行 |

---

## 2. 派活前负责人检查

1. 卡片的「依赖」全部已合入本卡目标分支。
2. 卡片的「级别」为 A 时，对应 ADR 状态行是 `Accepted`（打开文件确认）。
3. 「允许改动」里的文件当前没有另一张卡在改（查 §4 冲突表与在途 PR）。
4. 派活提示词用手册 §10 模板。RC 日常子需求的基线和 PR 目标填当前 `PeerAgent/rc-<N>-train`。独立紧急热修按[发版流程](../release-process.md)填写开发线目标。

---

## 3. 卡片字段

每张卡都有：目标 · 级别 · 规模 · 依赖 · 必读 · 代码锚点 · 允许改动 · 不许改动 · 实现要点 · 必须新增的测试 · 退出条件。部分卡另有「交接要点」（下一张卡需要知道的事）。

- **允许改动**里写「新建」的文件，路径必须一致；需要改清单外文件时停下提交边界变更请求。
- **代码锚点**的行号基于 `main` a087988c，执行时以 `rg` 重新定位为准；行号漂移不算文档偏差，符号不存在才算。
- **必须新增的测试**是下限，不是上限。
- **退出条件**全部满足才能开 PR。

---

## 4. 热点文件冲突表

以下文件多张卡都要碰。同一时间只允许一张卡在改；负责人按此表排队。

| 文件 | 会碰它的卡（按顺序） |
|---|---|
| `apps/desktop/electron/main/main.mjs` | B1-01 → B1-02 → B1-03 → B1-04 → B2-06 → B2-13（每张净增 ≤ 0 行） |
| `apps/desktop/electron/main/llm-chat-service.mjs` | B1-02（`turnProfile`）→ B1-03（`reattach` 快照）→ B1-09 → B2-01 → B2-02 → B2-11 |
| `apps/desktop/electron/main/chat-runtime/permission-gate.mjs` | B1-03 → B2-01 → B2-02 → B3-01 |
| `apps/desktop/electron/main/chat-runtime/goal-mode-gate.mjs` / `projected-tool-executor.mjs` | B2-01 |
| `apps/desktop/electron/main/agent-host/goal-runner-host.mjs` | B1-04（新建）→ B1-09 → B2-02 → B2-06 → B4-01 → B4-02 |
| `packages/runtime-node/src/goal-plan-store.mjs` | B2-04 → B2-09 → B4-03 |
| `packages/runtime-node/src/project-agent/mode-policy.mjs` | B2-01（新建）→ B2-03 → B2-10 → B3-05 → B4-04 |
| `packages/runtime-node/src/project-agent/tool-specs.mjs` / `delegation-provider.mjs` | B2-03（新建）→ B2-10 → B3-02 → B3-03 → B3-04 → B3-05 → B4-03 → B4-04 → B4-06 |
| `packages/runtime-node/src/project-agent/session-supervisor.mjs` | B2-04（新建）→ B2-09 → B3-01 → B3-02 → B4-01 → B4-02 → B4-03 → B4-07 |
| `packages/runtime-node/src/project-agent/card-projection.mjs` / `reply-composer.mjs` | B2-08（新建）→ B3-01 → B3-05 → B3-07 → B4-02 → B4-06 → B4-08 |
| `packages/conversation-store/src/index.mjs` | B1-12 |
| `packages/runtime-node/src/data-store.mjs` | B1-03 → B1-06 → B1-08 → B2-10（每张只追加自己的条目） |
| `packages/system-context/src/prompt-assembler.mjs` | B2-11 |
| `packages/protocol/src/index.ts` | B1-07 → B5-03（只追加导出） |
| `apps/desktop/electron/ipc/channels.mjs` | B1-10 → B2-13 → B3-06 → B3-09 → B4-04 → RC-03（由 `sync-ipc-catalog.mjs` 生成的部分按脚本流程改） |
| `apps/desktop/renderer/src/App.tsx` | B2-14 → B3-10 → B3-11（只加入口分支） |
| `apps/desktop/renderer/src/app/components/SettingsPage.tsx` | B1-10 → B1-11 → B3-05 |
| `packages/i18n/src/index.ts` | 几乎所有界面卡；每张卡只追加自己的键，按命名空间分块（`projectAgent.*`、`modelRouting.*`、`developer.*`…） |
| `apps/tui/src/app.tsx` | B5-02 |

---

## 5. 统一命名（补充手册 §5）

| 概念 | 代码名 | 所在 |
|---|---|---|
| 项目注册表 | `projects/registry.json`、`createProjectRegistry` | `packages/runtime-node/src/project-registry.mjs` |
| 机器人档案 | `BotProfile`、`projects/<id>/profile.json` | `protocol/src/project.ts`、`runtime-node/src/project-agent/bot-profile-store.mjs` |
| 机器人列表项 | `BotListItem`、`projectBotListItem`、`sortBotList` | `protocol/src/project.ts` |
| 输入 | `ProjectInput`、`input-queue.jsonl` | `protocol/src/delegation.ts`、`runtime-node/src/project-agent/input-queue.mjs` |
| 宿主租约 | `HostLease`、`host.lease` | `runtime-node/src/project-agent/host-lease.mjs` |
| 待批准 | `PendingApproval`、`approvals.jsonl` | `protocol/src/delegation.ts`、`runtime-node/src/project-agent/approval-store.mjs` |
| 回合执行器 | `AgentTurnExecutor`、`TurnSink` | `apps/desktop/electron/main/agent-host/` |
| 脚本化回合执行器 | `createScriptedTurnExecutor` | `packages/runtime-node/src/testing/scripted-turn-executor.mjs` |
| 设置迁移 | `SETTINGS_MIGRATIONS`、`runSettingsMigrations` | `packages/runtime-node/src/settings-migrations.mjs` |
| SQLite 驱动 | `openSqlite`、`createFtsIndex` | `packages/runtime-node/src/sqlite/` |
| 壳层设置 | `projectAgent.shell: 'bots' \| 'classic'` | `settings.json` |
| 渲染层目录 | `BotListShell`、`BotList`、`BotRow`、`BotConversation`、`BotProfileDrawer`、`NewBotSheet`、`HistorySheet` | `apps/desktop/renderer/src/project-agent/` |

---

## 6. 通用退出条件（每张卡都要满足，卡内不再重复）

1. 只改了「允许改动」的文件；`main.mjs` 净增 ≤ 0；`ChatSurface.tsx`、`Sidebar.tsx`、`LlmSettingsPanel.tsx` 无功能新增；`sendMessage` 参数表除 B1-02 的 `turnProfile` 外无新增。
2. 本机跑过：卡内定向测试、受影响包完整测试、`pnpm typecheck`、`pnpm architecture:check`；改了 IPC 的跑 `pnpm --filter @peer-agent/desktop ipc:check`；改了 TUI 的跑 `pnpm --filter @peer-agent/tui test`。
3. RC 列车子需求本机 L0 通过且 PR 无冲突后交主理人终审。独立紧急热修按单 PR 门禁执行，RC 汇总 PR 集中完成三端 L2。
4. beta.3 之前：开关关闭时，界面、行为、存储写入与改动前一致（有测试）。
5. 新增存储已登记 `DATA_STORE_ENTRIES`；新增 IPC 有协议类型、进 catalog。
6. 交接报告按手册 §8，测试结果是真实输出。
