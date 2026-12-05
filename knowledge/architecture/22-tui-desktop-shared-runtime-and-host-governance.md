# TUI 与 Desktop 共享运行时与宿主治理

创建时间：2026-07-23
最后更新：2026-12-05（登记 ADR 152 rc.52 范围；前次登记 ADR 151 并行排期）
状态：架构总览 / 长期治理基线  
关联代码仓：`peer_agent`

> **硬约束（发布与依赖）**  
> CLI **必须**可单独通过 npm 安装并独立运行，**完全不依赖 Desktop 客户端**是否安装。  
> 公开安装面：`@peer-agent/cli`（`npm install -g @peer-agent/cli` → `peer`）。  
> Cargo 构建的 `peer` 与 Desktop 共享 Rust Core，以同仓、同版本和独立安装语义发布。

## 关联文档

- [ADR 129 原生 Rust / Ratatui CLI](../decisions/129-native-rust-cli-and-ratatui.md)
- [ADR 131 跨语言契约、共享磁盘与离线恢复](../decisions/131-native-cli-contract-storage-and-recovery.md)
- [ADR 133 统一 Rust Core 与双宿主终局](../decisions/133-unified-rust-core-and-dual-host-architecture.md)
- [ADR 136 模型渠道退役范围](../decisions/136-retire-qoder-cli-provider-and-gemini-oauth.md)
- [ADR 148 持久化同事工作台](../decisions/148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md)与[Desktop / Native TUI 2.0 设计](../../design/product/peer-persistent-workspace-2-0-design.md)，共享群聊、Pages、Routines、Vault 和审批权威。

- `knowledge/specifications/runtime-sdk-boundary-architecture.md` — Runtime 分层边界
- `knowledge/architecture/20-architecture-governance.md` — 全局架构治理准则
- `knowledge/architecture/01-project-structure.md` — 仓库双宿主结构与包边界
- `knowledge/architecture/desktop-cli-local-capability-parity.md` — 本地能力对齐矩阵
- [Provider wire 缺口映射（2026-07 历史快照）](./archive/tui-desktop-provider-wire-gap-map.md)
- `knowledge/architecture/19-system-prompt-context-architecture.md` — System Context / 提示词组装
- `knowledge/architecture/21-auto-context-compaction-run-resume.md` — 压缩与 run 续接
- `knowledge/architecture/23-compaction-path-root-governance.md` — 压缩路径根治理(单闸门 + 双端一致)
- `knowledge/specifications/tui-and-hook-design-standard.md` — TUI 与 Hook 设计规范
- `knowledge/specifications/06-version-management.md` — 版本与发版面
- `knowledge/specifications/15-goal-plan-lifecycle-governance.md` — Goal 生命周期
- `knowledge/decisions/48-cli-first-class-release.md` — CLI 一等发布与 npm 安装面
- [ADR 65 CLI 无头发起（`peer exec`）](../decisions/65-cli-headless-exec.md)
- `knowledge/decisions/54-open-runtime-public-packages-and-release-policy.md` — 开放 Runtime 公开包与版本/发布策略
- `knowledge/decisions/35-mode-scoped-tool-projection.md` — 模式工具投影
- `knowledge/decisions/37-provider-channel-and-wire-protocol-separation.md` — channel / wire 分离
- `knowledge/decisions/51-unified-desktop-cli-file-tools.md` — 文件工具统一

---

## 1. 共享内核与双宿主

Rust Core 统一执行会话、模型请求、工具准入、协调和状态结算。CLI / TUI 装配原生内核，Desktop 经受管的 `peer core` 本机进程消费同一内核。Electron 负责安全 IPC、桌面表达及桌面专属 Host Capability Provider。终端和桌面共享协议、存储和租约语义，各自负责授权交互与展示。

嵌入式 JS/TS Runtime SDK 已退出产品执行链，遗留包与公开 npm 退场见 ADR 133 §2.4。对外长期集成入口为 `peer acp`、`peer exec`、`@peer-agent/protocol` 与原生 Rust crate；桌面私有宿主 RPC 的生命周期归 Desktop 与 Rust Core。

---

## 2. 治理原则（不可破坏）

以 ADR 133 和架构治理为准，继承 Runtime 分层规范中的能力链与 Hook 不变量：

```text
Runtime 拥有认知边界
Capability Provider 拥有执行边界
Evidence 拥有事实边界
Prompt Assembly 拥有上下文准入边界
Host 只负责授权交互、环境适配、结果表达
```

主链路（两端必须遵守）：

```text
Capability Provider
  -> Manifest
    -> Runtime Projection
      -> Tool Call
        -> PermissionGrant
          -> Evidence
```

**禁止：**

1. 在 TUI `chat-controller` 或 Desktop renderer 里旁路执行文件 / Shell / 网络
2. 用 UI state 充当 PermissionGrant 或会话事实源
3. 为 CLI 复制一套脱离 Runtime Projection 的“快捷工具”
4. 用 prompt 摘要代替 Tool Result / Evidence
5. 在 Rust Core、终端宿主与 Desktop Main 之间建立反向或循环源码依赖
6. **让 CLI 运行时依赖 Desktop 客户端已安装**（Electron App、IPC 到桌面主进程、必须先启动 GUI 等）
7. **把仅 Desktop 才能交付的路径写成 CLI 的唯一实现**（除非明确 Desktop-only 能力，如可视 `browser_*`）

---

## 3. 现行分层与安装面

| crate | 职责 |
|---|---|
| `peer-protocol` | Rust 侧契约；`packages/protocol` 是跨语言事实源，资源与 conformance 按 ADR 131 对齐 |
| `peer-runtime` | 会话、回合、System Context、压缩、模型请求与工具执行边界 |
| `peer-store` | 共享会话事实、持久化、锁、恢复与有界读取 |
| `peer-project-agent` | Bot、Goal、委派与工作区协调 |
| `peer-core-rpc` | `peer core` 的 RPC、CoreEngine 和本机 daemon |
| `peer-cli` | `peer` 命令、headless / ACP 入口与宿主装配 |
| `peer-tui` | Ratatui 终端交互、审批和可访问的状态表达 |
| `peer-credential-helper` | 独立的系统安全存储与凭据助手 |

Desktop 走 UDS / Named Pipe daemon 或受管 `--stdio` 传输，使用相同的 Rust 执行链、数据根与 `host.lease`；反向桌面能力调用仍进统一的授权链。CLI 可独立运行，支持的共享宿主入口可消费同一 daemon，隔离入口同样装配 Rust Core。发布时 `@peer-agent/cli` 下载 Cargo 产出的对应平台 `peer`，无需安装 Electron 或桌面客户端。

Provider 配置与 ADR 136 同步：Qoder 本机 CLI、Gemini OAuth / Code Assist 已退役，普通 Gemini API Key、Skills「Qoder 市场」及 [ADR 132 MCP Vault v2 / 原生 OAuth](../decisions/132-mcp-vault-and-native-oauth.md) 保留。

---

> [!NOTE]
> §§4–8 保留旧 TypeScript / OpenTUI 宿主的共享矩阵、差异与迁移路线，用于追溯等价性要求。旧包依赖、执行入口、Provider 差异和阶段计划均对应当时的实现；现行装配与渠道范围以 §§1–3、ADR 133 和 ADR 136 为准。

## 4. 历史分域共享矩阵

评分含义：

- ★★★★★ 契约与实现路径基本统一
- ★★★★☆ 契约统一，实现入口两端各有适配
- ★★★☆☆ 事实面统一，算法 / 管线仍分叉
- ★★☆☆☆ 理念统一，代码入口未统一
- ★☆☆☆☆ 基本不共享

| 维度 | 共享度 | 共用什么 | 分叉什么 |
|------|--------|----------|----------|
| 协议 / 类型 | ★★★★★ | `protocol` | — |
| 工具契约 / 模式投影 | ★★★★☆ | `runtime-core` 契约与 projection | 工具集合、Desktop-only、历史命名漂移 |
| Runtime Pipeline 内核 | ★★★★☆ | `createRuntimePipeline` / Session | 宿主如何喂消息、如何挂 provider |
| Node 本地能力 | ★★★★☆ | file/shell/hook/web_fetch 等 | Shell 任务管理深度、审批 UX |
| 会话存储 | ★★★★☆ | `conversation-store` + `~/.peer-agent` | 宿主读写时机与 UI 同步 |
| 压缩持久化 / 连续性 | ★★★★☆ | `_compaction`、revision、contextSnapshot | — |
| 压缩算法 | ★★☆☆☆ | marker 与恢复语义 | Desktop LLM compact vs TUI structural compact |
| System Context / 提示词 | ★★☆☆☆ | 规范、部分 source | Desktop 完整 assembler vs TUI 轻量拼装 |
| Provider wire | ★★☆☆☆ | `llm-providers.json` 配置 | Desktop multi-wire vs TUI 兼容层压扁 |
| Goal store / runner | ★★★★☆ | goal-plan-store + goal-runner | 宿主 adapter / 面板 / worker 接线 |
| 权限 / Hook 语义 | ★★★★☆ | grant / evidence 语义 | UI 确认交互 |
| UI / 会话渲染 | ★☆☆☆☆ | — | OpenTUI vs Electron React |
| 可视浏览器控制 | — | — | 旧可见 guest 的 Desktop-only 工具，2.0 见 §5.2 |

---

## 5. 历史分域详解

### 5.1 运行时

**共用：**

- `runtime-core`：工具契约、模式投影、权限决策合并、Evidence 形状
- `runtime-sdk`：`createRuntimePipeline`、Session 控制器
- `runtime-node`：File / Shell / Interaction / Hook / 部分 Model / 共享本地工具内核

**入口：**

| 宿主 | 入口 |
|------|------|
| TUI | `apps/tui/src/chat-controller.ts` 直接建 pipeline |
| Desktop | `apps/desktop/electron/main/chat-runtime/runtime-pipeline-adapter.mjs` 包一层 `runDesktopRuntimePipeline` |

**分叉：**

| Desktop | TUI |
|---------|-----|
| `llm-chat-service` + 多 provider agent-loop | `provider-chat-model` + runtime-node 兼容层为主 |
| `tool-orchestrator` / `permission-gate` / projected executor | host bundle + 终端审批 |
| 更厚的流式 / UI 事件编排 | 更薄的 controller + OpenTUI 状态 |

**治理要求：**

1. 新能力必须先进入 `runtime-core` 契约与 `runtime-node` provider，再由两端投影
2. 禁止在任一宿主新增第二套 agent loop 语义
3. Desktop 会话编排向 Pipeline 迁移时，不得削弱 TUI 已共用的端口契约

### 5.2 工具投影与本地能力

通用规则见[能力对齐](desktop-cli-local-capability-parity.md)。Browser Use 2.0 按 [ADR 149](../decisions/149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md) 在 Rust Core 共享九项能力，按角色、目标、宿主及授权投影。Native 默认 managed，可见预览、Design Mode 与 GUI 接管由 Desktop 提供。

rc.51（ADR 146–149）发版后，rc.52 优先实施多 Runtime Phase R1 与统一用量监控。随后预研 Computer Use 混合架构、OS 级执行沙箱与确定性 Hooks，正式 ADR 编号按图谱顺延。Desktop、Native CLI/TUI 共用 Core 引擎目录、冻结身份和 `usage.snapshot`，隔离账单浏览器由 Desktop 采集已确认的锚点。 [ADR 150](../decisions/150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md)

rc.52 同期启动跨 Bot 邮箱、精准广播与宿主机资源租约的 B1/B2。 [ADR 151](../decisions/151-inter-bot-mail-targeted-broadcast-and-host-resource-lease.md)

rc.52 同期实施全局账本退役、进展驱动执行、Bot 原生定时、总管 Peer 连续性和基础体验护栏。 [ADR 152](../decisions/152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md)

**必须共享（非可视语义）：**

- 文件五件套
- `bash` / `shell_stop`
- `batch_search`、`web_fetch`
- Goal：`goal_create_plan` / `goal_update_task` / `goal_get_plan` / `request_explorer`
- `request_user_input`
- Skill / MCP（注册表共享，生命周期可适配）

**旧 Desktop 可见 guest 工具（迁移前）：**

- `browser_navigate` / `browser_click` / `browser_type` / `browser_screenshot` / `browser_read_dom`  
  语义依赖可视 Workbench webview，CLI 不得用无头浏览器冒充

**适配允许：**

- 同一 capability 两端实现路径不同（例：Desktop Shell 任务管理器 vs TUI 前台 shell）
- 结果表达不同（Desktop 卡片 vs TUI 文本时间线）
- 但 **模型看到的工具名、capabilityId、Schema、模式可见性** 必须一致

**治理检查清单（工具变更）：**

1. 是否写入 `SHARED_LOCAL_TOOL_CONTRACTS` 或等价公开契约？
2. 两端 projection 是否同名同 schema？
3. 是否误把 Desktop-only 能力标成共享？
4. 是否出现“摘要支持但未注册可调用”的假能力？

### 5.3 会话、上下文占用与压缩

**共用数据面：**

- `@peer-agent/conversation-store`
- 共享 home：`~/.peer-agent`
- 压缩 marker：`_compaction`
- 连续性字段：`contentRevision`、`contextSnapshot`、request projection

**算法路径分叉（当前允许，但必须接口化）：**

| 宿主 | 压缩实现 | 约束 |
|------|----------|------|
| Desktop | `compaction-coordinator` 可走 LLM 摘要 | 必须写共享 marker / snapshot |
| TUI | `context-compact.ts` 本地结构化压缩 | 不得发明私有恢复格式 |

**目标态：**

```text
CompactionStrategy (interface)
  ├─ LlmSummaryStrategy      (Desktop 默认)
  └─ StructuralStrategy      (TUI 默认 / Desktop 可降级)
        │
        ▼
Shared persistence: marker + revision + contextSnapshot + continuity
```

**治理要求：**

1. 压缩算法可变，**恢复后的会话事实形状不可私有**
2. 首次打开已有会话时，未知占用不得显示伪百分比（见 `contextReady` 一类保护）
3. 压缩失败语义与 run 续接遵循 `21-auto-context-compaction-run-resume.md`

### 5.4 提示词 / System Context

**理念（共用）：**

系统提示词不是一个静态字符串，而是 Runtime 在安全边界内组装的系统上下文。  
见 `19-system-prompt-context-architecture.md`。

**现状：**

| 宿主 | 状态 |
|------|------|
| Desktop | 完整 Prompt Assembler + source registry（identity / workspace / attachments / continuity / project instructions…） |
| TUI | 轻量 `getSystemPrompt` / mode prompt / turn system context；仅复用部分 Desktop source（如 explorer/verifier） |

**目标态：**

```text
packages/* 中的 PromptAssembler + PromptSource
        │
   ┌────┴────┐
Desktop 注入宿主 source      TUI 注入宿主 source
（browser/workbench…）      （cwd/tty/cli flags…）
```

**治理要求：**

1. 新增 system context section 必须先成为共享 source 契约
2. 禁止仅在 Desktop `llm-prompts.mjs` 增加“只有桌面知道”的关键行为指令（除非明确 Desktop-only）
3. TUI 不得长期旁路拼装与 Desktop 冲突的身份/安全基线

### 5.5 Provider / 模型请求路径

Desktop 与原生 CLI 通过同一 Rust Core 执行模型请求。共享 Provider 适配器处理渠道与 wire，宿主承担各自的交互和装配职责。新增渠道须遵守跨宿主契约与 [ADR 37 的 channel / wire 划分](../decisions/37-provider-channel-and-wire-protocol-separation.md)，当前渠道范围见 [ADR 136](../decisions/136-retire-qoder-cli-provider-and-gemini-oauth.md)。[双宿主终局](../decisions/133-unified-rust-core-and-dual-host-architecture.md)记录了共享边界。

Electron/TS 双轨期间同一配置可能因宿主 wire 不同触发兼容层错误，现场见 [2026-07 Provider wire 缺口映射](./archive/tui-desktop-provider-wire-gap-map.md)。

### 5.6 Goal

**共用：**

- 磁盘 `goal-plan-store`（计划是 Evidence/artifact）
- `goal-runner` 状态机与 pump
- intake → accepted 闸门
- Goal 工具与 evidence 回写规则

**适配：**

| Desktop | TUI |
|---------|-----|
| 主进程 + IPC + 右侧面板 | `goal-bridge` + `goal-runner-adapter` + 终端侧栏 |
| Explorer/Verifier worker 接线成熟 | worker adapter + 独立 pipeline（需持续对齐） |

**治理要求：**

1. 禁止复制第二套 Goal Runner pump
2. 失败时必须同步 **plan + runner + 活跃叶子任务** 状态（避免 plan failed 而 task 仍 running）
3. 失败默认 **停机给人看**，不静默无限 resume；可恢复错误走显式 resume 策略

---

## 6. 迁移前宿主职责边界

### 6.1 Desktop 负责

- Electron 窗口、IPC、preload 契约
- Workbench / 可视 browser 控制
- 完整 Appearance / 多面板 UX
- 与 `chat-kernel` / `task-thread` 绑定的会话表现
- 更深的 LLM compaction 与 multi-wire provider 运营面

### 6.2 TUI / CLI 负责

- OpenTUI 交互、终端主题、键盘 leader / slash command
- 终端审批与紧凑时间线表达
- 单进程启动、打包二进制（`peer`）与 **npm 独立分发**（`@peer-agent/cli`）
- structural compact 与轻量 prompt 路径（在共享契约内）
- 无可视浏览器时的 `web_fetch` 路径
- **无 Desktop 客户端时的完整可用路径**（模型、工具、会话、Goal；Desktop-only 能力除外）

### 6.3 两端都不得负责

- 私自定义“另一套工具权限真相”
- 把 renderer / TUI React state 当 Evidence 库
- 绕过 projection 直接调用本机能力

---

## 7. 迁移前主要技术债（按风险排序）

| 优先级 | 债务 | 风险 | 目标修复方向 |
|--------|------|------|--------------|
| P0 | Provider wire 分叉 | 同配置两端行为不一致 | wire 下沉 packages；TUI 不再盲目 OpenAI-compatible |
| P0 | TUI **源码**静态依赖 Desktop Main | 包边界崩溃、**发布物与源码树耦合**（注意：不等于运行时依赖 App） | goal/skill/mcp/data-store 迁出 shared package；`peer` 构建不再 import `apps/desktop/**` |
| P0 | 任何使 CLI 必须先装 Desktop 的设计 | 破坏 npm 独立安装硬约束 | 评审直接否决；CLI 路径必须可无 GUI 闭环 |
| 已完成（ADR 55） | Prompt assembler 曾仅 Desktop 完整 | 安全/身份指令漂移 | `@peer-agent/system-context` 已承载 assembler + 完整默认 sources，宿主只注入事实 Adapter |
| P1 | Compaction 算法双轨无统一接口 | resume/占用口径回归 | Strategy 接口 + 共享 persistence;路线细化见 `23-compaction-path-root-governance.md` |
| P2 | 工具集合与接线仍有历史缺口 | 假能力 / 不可调用 | 以 parity 矩阵持续契约测试 |
| P2 | Goal worker 接线成熟度不均 | Goal 在 TUI 半失效 | 共用 runner + 对称 worker port |
| P3 | UI 层完全分叉 | 体验不一致但可接受 | 只对齐语义 token 与状态文案，不强行共用组件 |

---

## 8. 历史治理路线图

### Phase A — 止住分叉（1–2 个迭代）

1. **契约测试**：同一工作区 / 同一 mode，两端投影工具名与 schema 快照 diff
2. **Provider 矩阵**：每个 channel 标注 Desktop wire / TUI wire / unsupported
3. **禁止新增** TUI → `apps/desktop/electron/main/*` 的新 import（只准减不准增）
4. **Goal 失败态**：plan/runner/task 三态同步成为硬门禁
5. **CLI 独立发布门禁**：`@peer-agent/cli` postinstall + `peer --version` 在无 Desktop 安装的干净环境可跑通（CI 或发版检查）

### Phase B — 内核下沉（中期）

1. 抽出 `@peer-agent/goal-store` / `@peer-agent/goal-runner`（或并入 runtime 包）
2. 抽出共享 PromptAssembler
3. CompactionStrategy 接口化，两端实现可替换
4. skill/mcp registry 与 provider 彻底离开 Desktop 路径

### Phase C — 宿主变薄（长期）

1. Desktop `llm-chat-service` 退化为 Pipeline + wire 的薄编排
2. TUI `chat-controller` 与 Desktop 共用同一 session/run 状态机语义
3. UI 只做 projection：Token 占用、Goal 面板、审批卡、时间线

完成判据：

```text
同一 conversation-store 记录
  + 同一工具契约投影
  + 同一 provider wire（或显式 unsupported）
  + 同一 prompt 基线
  + 同一 compaction 恢复形状
= 两端可互换继续同一会话（允许 UX 不同）
```

---

## 9. 变更评审问题单

任何跨 Desktop / TUI 的变更，评审至少回答：

1. **落在哪一层？** 跨语言协议 / Rust Core / 本机 RPC / 宿主能力与 UI
2. **契约是否两端可见？** 还是 Desktop-only / TUI-only？
3. **事实存在哪里？** store / evidence / grant，而不是 React state
4. **是否引入新的 TUI↔Desktop 源码耦合？**
5. **压缩 / resume / 上下文占用口径是否仍一致？**
6. **provider 配置共享后，请求路径是否仍正确？**
7. **失败时 plan / task / runner 是否同步终态？**
8. **CLI 是否仍可无 Desktop 客户端独立安装与运行？**（`@peer-agent/cli` / `peer`）

只要答案依赖“另一端暂时不用”“先在 Desktop 做、TUI 以后再说”或“用户反正会装客户端”且影响共享契约 / CLI 独立发布，就必须升级为显式 ADR 或本文件修订。

---

## 10. 与专项文档的分工

| 文档 | 管什么 | 不管什么 |
|------|--------|----------|
| **本文** | 总览、共享/分叉边界、长期治理优先级 | 单个工具字段细节、单个 wire 的 HTTP 表 |
| `desktop-cli-local-capability-parity.md` | 工具/capability 对齐矩阵与实现切片 | Provider 协议细节 |
| [Provider wire 缺口映射（归档）](./archive/tui-desktop-provider-wire-gap-map.md) | 2026-07 双轨时期的 channel / wire 缺口与现象 | 当前渠道准入与工具集合 |
| `runtime-sdk-boundary-architecture.md` | 包分层与 Pipeline 边界 | 产品能力清单 |
| `19-system-prompt-context-architecture.md` | Prompt/Context 组装 | 宿主 UI |
| `21-auto-context-compaction-run-resume.md` | 压缩与 run 续接协议 | 工具 parity |
| `20-architecture-governance.md` | 全局不可破坏原则 | 双宿主落地细节 |

发生冲突时：

1. **治理原则**以 `20-architecture-governance.md` 为准  
2. **分层边界与终局**以 ADR 133 为准，Runtime 分层规范只提供仍有效的语义不变量。
3. **双宿主总览**见本文 §§1–3。
4. **专项细节**以对应专项文档为准，并回写对应现行契约

---

## 11. 代码锚点（便于评审定位）

| 主题 | 现行路径 |
|---|---|
| 内核、存储与项目代理 | `crates/peer-runtime`、`crates/peer-store`、`crates/peer-project-agent` |
| CLI、Ratatui 与 npm 安装 | `crates/peer-cli`、`crates/peer-tui`、`packages/npm-cli` |
| Desktop 受管 RPC | `crates/peer-core-rpc`、`apps/desktop/electron/main/peer-core-client.mjs`、`classic-core-bridge.mjs` |
| 跨语言契约与凭据助手 | `packages/protocol`、`crates/peer-protocol`、`crates/peer-credential-helper` |

### 迁移前代码锚点

| 主题 | 主要路径 |
|------|----------|
| TUI pipeline | `apps/tui/src/chat-controller.ts` |
| TUI host / tools | `apps/tui/src/tui-host.ts`, `skill-mcp-bridge.ts`, `goal-bridge.ts` |
| TUI goal runner 接线 | `apps/tui/src/goal-runner-adapter.ts` |
| TUI compact | `apps/tui/src/context-compact.ts` |
| CLI 构建面 | `apps/tui`（`@peer-agent/tui`，private → `dist/peer`） |
| CLI npm 安装面 | `packages/npm-cli`（`@peer-agent/cli` → `peer`） |
| CLI 一等发布 ADR | `knowledge/decisions/48-cli-first-class-release.md` |
| Desktop pipeline 适配 | `apps/desktop/electron/main/chat-runtime/runtime-pipeline-adapter.mjs` |
| Desktop 会话编排 | `apps/desktop/electron/main/llm-chat-service.mjs` |
| Desktop compact | `apps/desktop/electron/main/chat-runtime/compaction-coordinator.mjs` |
| Desktop prompt | `apps/desktop/electron/main/llm-prompts.mjs`, `.../prompt/` |
| Goal store/runner | `apps/desktop/electron/main/goal-plan-store.mjs`, `goal-runner.mjs` |
| 会话存储 | `packages/conversation-store` |
| 运行时内核 | `packages/runtime-core`, `runtime-sdk`, `runtime-node` |

---

## 12. 修订记录

| 日期 | 变更 |
|------|------|
| 2026-07-23 | 初版：汇总共享内核、宿主分叉、专项文档分工与长期治理路线 |
| 2026-07-23 | 硬约束：CLI 可单独 npm 安装、运行时不依赖 Desktop 客户端；区分源码耦合 vs 发布依赖 |
| 2026-07-23 | 交叉引用 01 / 48 / 06；代码锚点补 `@peer-agent/tui` 构建面 vs `@peer-agent/cli` 安装面 |
| 2026-11-29 | 对齐原生 CLI、双宿主与渠道退役决策，标明原 TS / OpenTUI 的历史范围 |

---

## 13. 结语

Desktop 与 TUI 共享 Rust Core 的契约、投影、Evidence、会话和 Goal 状态机。Electron 与 Ratatui 各自表达同一份事实，桌面专属能力通过受控 Host Capability Provider 接入。
