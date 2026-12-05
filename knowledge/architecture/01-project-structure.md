# Peer Agent 工程结构设计

创建时间：2026-06-10
最后更新：2026-12-05（登记 ADR 152 rc.52 范围；前次登记 ADR 151 并行排期）

> [!NOTE]
> [ADR 129](../decisions/129-native-rust-cli-and-ratatui.md) 确立 Rust / Ratatui CLI，[ADR 133](../decisions/133-unified-rust-core-and-dual-host-architecture.md) 确立 CLI 与 Desktop 共用唯一 Rust Core。Desktop 经受管 `peer core` 连接同一内核，嵌入式 JS/TS Runtime SDK 已退出产品执行链。公开包退场依 ADR 133 §2.4。跨语言资源、共享磁盘与 conformance 依 [ADR 131](../decisions/131-native-cli-contract-storage-and-recovery.md)，权限、Evidence、上下文准入与数据真源沿用原契约。

> 状态：工程结构基线（持续修订）  
> 目标：定义 Peer Agent 的仓库组织、模块边界与双宿主落地路径。  
> 关联总览：`knowledge/architecture/22-tui-desktop-shared-runtime-and-host-governance.md`  
> 关联发布：`knowledge/decisions/48-cli-first-class-release.md`

---

## 一、推荐仓库结构

当前 monorepo 以 **Desktop + CLI/TUI 双宿主** 为产品入口，共享 Rust Core：

```text
peer_agent/
├── apps/
│   └── desktop/                 # @peer-agent/desktop — Electron GUI 宿主
│       ├── electron/
│       │   ├── main/
│       │   └── preload/
│       └── renderer/
├── crates/
│   ├── peer-protocol/            # 跨语言契约的 Rust 表达
│   ├── peer-runtime/             # 回合、能力准入、模型与上下文共享运行时
│   ├── peer-store/               # 持久化、锁与有界读取
│   ├── peer-project-agent/       # 项目代理、委派与工作区协调
│   ├── peer-core-rpc/            # 宿主 RPC、CoreEngine 与共享 daemon
│   ├── peer-cli/                 # peer 原生入口与 peer core 子命令
│   ├── peer-tui/                 # Ratatui 终端宿主
│   └── peer-credential-helper/   # 独立原生凭据助手
├── packages/
│   ├── protocol/
│   ├── conversation-store/
│   ├── credential-helper/
│   ├── npm-cli/                 # @peer-agent/cli — 公开 npm 安装面（postinstall 拉 peer 二进制）
│   ├── chat-kernel/
│   ├── task-thread/
│   ├── i18n/
│   └── ui/
├── Cargo.toml
├── VERSION
├── package.json
├── pnpm-workspace.yaml
└── .github/workflows/release.yml
```

说明：

- **构建面**为 Cargo workspace，**安装面**为 `@peer-agent/cli`（见 [ADR 48-cli](../decisions/48-cli-first-class-release.md)）。
- CLI 可 `npm install -g @peer-agent/cli` 独立运行，**不依赖 Desktop 客户端已安装**。
- 早期 `crates/cu-proxy-core` 占桩已被 `crates/peer-*` 取代。遗留 `packages/runtime-*` 的兼容和退场边界见 ADR 133 §2.4。
- 模型渠道遵循 [ADR 136](../decisions/136-retire-qoder-cli-provider-and-gemini-oauth.md)；Qoder 本机 CLI 与 Gemini OAuth / Code Assist 已退役，普通 Gemini API Key 和 Skills「Qoder 市场」继续保留。

---

## 二、模块职责

### 2.1 `apps/desktop`

Electron 桌面客户端（`@peer-agent/desktop`）。

职责：

- 窗口、托盘、快捷键。
- 受管 `peer core` 连接与安全 IPC；消费 Rust Core 的会话、能力和项目投影。
- 桌面专属 Host Capability Provider，受统一的 Manifest / Projection / Grant / Evidence 约束。
- Codex-like task thread。
- Sidebar / Header / Composer。
- Review card。
- Evidence summary。
- 设置入口。
- 可视 browser 控制（Desktop-only 能力）。

限制：

- Renderer 不允许直接读写文件。
- Renderer 不允许直接启动命令。
- Renderer 不允许直接连接 MCP。
- Renderer 不保存密钥。
- Renderer 不成为权限事实源。

### 2.1b `peer-cli`、`peer-tui` 与 `packages/npm-cli`

| 路径 | npm name | 角色 |
|------|----------|------|
| `crates/peer-cli`、`crates/peer-tui` | — | Cargo 构建 `peer`，装配 Rust Core 和 Ratatui 界面 |
| `packages/npm-cli` | `@peer-agent/cli`（公开） | npm 全局安装器；下载/启动 Release 中的 `peer` |

职责（CLI 宿主）：

- 终端会话、slash / leader、审批与时间线表达。
- 直接装配 Rust Core；支持的共享宿主入口可经同一 daemon 消费会话与工作区投影。
- 独立发布：`peer --version`、GitHub Release 归档、npm 安装通道。

限制：

- 运行时不得要求 Electron / Desktop App 已安装。
- 禁止另起旁路工具编排；须走 Manifest / Projection / Grant / Evidence。
- Rust crate 不依赖 Electron Main 源码。CLI 与 Desktop 的宿主适配见 [共享运行时治理](22-tui-desktop-shared-runtime-and-host-governance.md)。

### 2.2 `packages/protocol`

客户端与云端之间，以及客户端内部共享契约。

第一阶段对象：

```text
LocalAccessLevel
CapabilityManifest
RuntimeProjection
ClientToolCall
ClientToolResult
PermissionGrant
Evidence
AuditEvent
ClientSessionState
ClientBootstrap
LocaleCode
LocalizedText
```

这个包是工程的第一优先级。Desktop renderer、Desktop main、CLI/TUI、Rust Core 都应围绕这些对象对齐。

### 2.3 `packages/i18n`

客户端国际化边界。

职责：

- locale 解析。
- 中英文资源。
- 术语边界。
- capability name / description 本地化。
- UI 和 task thread 的共享文案。

原则：

```text
中文优先表达业务语义。
英文保留工程对象语义。
locale 必须来自 session，不由组件各自猜测。
```

### 2.4 `packages/chat-kernel`

对话内核，不绑定具体 UI。

职责：

- Chat Stream client。
- message model。
- quote / attachment / artifact model。
- thinking / tool event model。
- SSE event 解析。

这个包可以吸收现有 Web `module-ai-chat-flow` 的协议经验，但不能直接复制 Web 页面。

### 2.5 `packages/task-thread`

任务线程状态和渲染编排。

职责：

- thread event reducer。
- user / assistant / tool / review / evidence / artifact 的线程事件模型。
- Composer 状态。
- Review card 状态。
- 线程恢复和本地缓存策略。
- 从 `ClientSessionState + CapabilityManifest` 派生任务线程。
- 按 session locale 生成任务文案。

这个包让 UI 不直接理解底层工具协议，而是消费运行态事件。

Codex.app 参考下，`task-thread` 是客户端最核心的产品内核：

- 线程事件是运行态账本。
- Tool call、Review、Evidence、Artifact 都必须进入线程。
- 权限中心、能力中心、诊断中心默认通过线程事件或按需抽屉进入，不做首屏常驻管理页。

### 2.6 `packages/ui`

客户端基础 UI 组件。

职责：

- Button、Input、Popover、Sheet。
- Card、AttachmentCard、ToolCallCard、ReviewCard。
- StatusBadge、AccessLevelSelect。
- 设计 token。
- 中英文基础控件文案。

原则：

```text
UI 组件可以复用品牌和基础体验。
业务运行态语义不要下沉到纯 UI 组件里。
```

### 2.7 Rust Core 与宿主入口

[ADR 148](../decisions/148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md) 规划同事工作台。调度驻留 `peer-core-rpc` 的 daemon 模块，`peer-project-agent` 负责实体协调，`peer-store` 持久群、文档和规则，Desktop 与 Native 复用同一协议和审批链。

[ADR 149](../decisions/149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md) 规划 `crates/peer-browser` 持有目标、受限 CDP、观测、动作与进程回收；`peer-runtime` 接入 BrowserProvider 与四线编码。Desktop Main 经认证通道适配可见 guest，Native 可独立使用受管目标。

rc.51（ADR 146–149）发版后，rc.52 优先实施多 Runtime Phase R1 与统一用量监控。随后预研 Computer Use 混合架构、OS 级执行沙箱与确定性 Hooks，正式 ADR 编号按图谱顺延。两个已准入回合驱动点共享 Rust HarnessRuntime，Core 维护 JSONL 派生索引与统一用量快照。 [ADR 150](../decisions/150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md)

rc.52 同期启动跨 Bot 邮箱、精准广播与宿主机资源租约的 B1/B2。 [ADR 151](../decisions/151-inter-bot-mail-targeted-broadcast-and-host-resource-lease.md)

rc.52 同期实施全局账本退役、进展驱动执行、Bot 原生定时、总管 Peer 连续性和基础体验护栏。 [ADR 152](../decisions/152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md)

`peer-runtime`、`peer-store` 和 `peer-project-agent` 持有共享执行、存储与协调语义。`peer-core-rpc` 承接受管进程的有界 RPC；支持本机 UDS / Named Pipe daemon 和 `--stdio` 托管传输。两种传输装配同一 Rust 内核，并沿同一数据根和租约约定。凭据经独立的 `peer-credential-helper` 访问系统安全存储，MCP Vault 见 [ADR 132](../decisions/132-mcp-vault-and-native-oauth.md)。

---

## 三、运行时边界

```text
Desktop Renderer → preload typed API → Electron Main → peer core（受管本机 RPC）
CLI / TUI / exec / ACP → peer-cli / peer-tui → Rust Core（进程内装配）
                         共同使用 Manifest → Projection → Tool Call → Grant → Evidence
```

边界规则：

- 模型不直接访问本地端口，也不绕过授权执行。
- Electron Renderer 只展示和请求，不执行高权限能力。
- Electron Main 只做桌面胶水和安全 IPC 转发。
- 本地工具必须进入 Manifest / Projection / ToolCall / Evidence 主链路。

---

## 四、第一阶段历史实现范围

以下保留 2026-06 初始脚手架记录，现行结构以第一至三节及 ADR 133 为准。

### 4.1 必须有

- Monorepo 初始化。
- Electron desktop app。
- React task thread。
- Sidebar：New task、Search、Plugins、Automations、Pinned、Projects、Settings。
- Composer：`+`、local access level、model selector、input、send。
- Review card contract flow。
- Tool call card contract flow。
- Evidence summary contract flow。
- `bootstrap:get` IPC。
- `zh-CN` / `en-US` i18n scaffold。
- Electron main capability registry，来源于 `capabilities/*.json`。
- Electron main project index，来源于 workspace/package/git status。
- Electron main local session store。
- `packages/protocol` 类型。
- `crates/cu-proxy-core` health stub。

### 4.2 暂缓

- 真实文件读写。
- 真实 MCP lifecycle。
- Plugin 安装和签名。
- 云端 client gateway。
- 个人经验存储。
- 任意命令执行。
- 完整 SDK。

### 4.3 验收标准

第一阶段完成时，应该能在本地看到一个可运行客户端：

```text
用户输入任务
  → 线程中出现 assistant work summary
    → 出现 local health tool call card
      → 出现 Review card
        → 用户确认
          → Rust health stub 返回 result
            → 线程展示 Evidence summary
```

即使没有真实云端 Agent，也要先把交互和契约骨架跑通。

---

## 五、禁止事项

第一阶段与持续治理禁止：

- Renderer 直接调用 `fs`。
- Renderer 直接调用 `child_process`。
- IPC 传任意命令字符串。
- 用宿主 UI 状态充当权限事实源。
- 把 Plugin / MCP 做成 UI 内部状态。
- 把权限授权只存在前端 store。
- 把本地个人经验塞进普通 chat context。
- 把客户端描述成本地 Agent。
- **让 CLI 运行时依赖 Desktop 客户端已安装。**
- **混淆 Cargo 构建与 `@peer-agent/cli` 的 npm 安装职责。**

这些禁止项不是洁癖，而是为了防止工程偏离 Runtime 编排、能力声明、本地授权、Evidence 闭环与双宿主独立发布的设计原则。
