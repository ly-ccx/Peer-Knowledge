# ADR 165 · 桌面薄壳化、`peer-native` 100% 业务收口、纯 Rust `LocalCoreClient` 与旧组件彻底退役

创建时间：2026-12-18
最后更新：2026-12-20（Item #593 `e10438` 补充指向 Accepted ADR 166 的纯 Rust `longbridge/nsh v0.10.1` 原生桌面壳、`LocalCoreClient` 7 项增量与 `v0.2.0-rc.1` 彻底退役 Electron 交叉引用）。前次 2026-12-18
决策日期：2026-12-18（Item #592，`e9876`）
状态：Accepted（A 级，Item #592 `e9876`，2026-12-18 经主人正式拍板两项架构边界决策：① 直接并入 `PeerAgent/rc-55-train` 列车分支，按 4 个低风险原子波次完成 Electron 主进程残余业务逻辑 100% 下沉至 `peer-native` 并验收后再统一发布 `v0.1.0-rc.55`，全程严守 `crates/peer-store/src/matter/v10/schema.sql` 零字节改动；② 执行最大化减法退役边界，彻底退役内嵌浏览器密码库及自动填表 `password-vault`、Chrome Cookie 会话导入 `session-import`、旧 Gateway 远程访问 `remote-access:*`、Classic `goalPlans:*` 写路径与 5 个 Electron 主进程遗留 TS 包。代码实施、门禁验证与发布验收另记）
级别：A-level
关联与演进（Related / Supersedes / Amends）：
- [ADR 文档图谱](./00-adr-map.md)
- [ADR 133：全端统一 Rust Core 与双宿主融合终局架构](./133-unified-rust-core-and-dual-host-architecture.md)
- [ADR 132：MCP 统一 Vault、旧凭据迁移与原生 OAuth](./132-mcp-vault-and-native-oauth.md)
- [ADR 0001：跨平台凭证 Vault 与统一 Helper](./0001-cross-platform-credential-vault.md)
- [ADR 142：渠道本地月度支出预算、生产计费与隔离浏览器校准](./142-channel-local-monthly-spend-budget-and-isolated-sync.md)
- [ADR 136：下线 Qoder（本机 CLI）模型渠道与 Gemini OAuth 链路](./136-retire-qoder-cli-provider-and-gemini-oauth.md)
- [ADR 155：原生 iOS/Android App、共享 Rust 客户端内核与零信任多宿主机远程连接](./155-native-mobile-apps-shared-rust-client-core-and-zero-trust-multi-host-remote.md)
- [ADR 163：单逻辑主会话、单一 SQLite 任务真值与轻量 Worker 邮箱](./163-single-logical-conversation-unified-sqlite-kernel-and-worker-mailbox.md)
- [ADR 164：7 层第一性原理闭环架构：通用任务域、单一投影真相源与主聊自然序](./164-general-purpose-task-domain-single-presentation-and-chronological-timeline.md)
- 衔接参考：[ADR 28](./28-openai-subscription-oauth.md)、[ADR 31](./31-mcp-connection-management.md)、[ADR 32](./32-mcp-authentication.md)、[ADR 54](./54-open-runtime-public-packages-and-release-policy.md)、[ADR 74](./74-deployment-surfaces-and-local-storage.md)、[ADR 85](./85-project-agent-hosts-inputs-and-surfaces.md)、[ADR 115](./115-input-prediction-and-draft-boundary.md)、[ADR 118](./118-openui-interactive-results-and-runtime-boundaries.md)、[ADR 149](./149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md)、[Coding Agent 工程总纲](../architecture/00-engineering-philosophy.md)、[架构治理基线](../architecture/20-architecture-governance.md)、[Electron Main Process 架构治理方案](../architecture/electron-main-process-governance.md)、[发版流程](../../playbook/release-process.md)

**源码法医审计基线**：本文全部量化统计与源码边界锚点均基于对 `Peer-Agent` 列车分支 `origin/PeerAgent/rc-55-train` 精确提交 `737372d1895fd9509f31c437732e55d144fcdab3`（Tree `c32d65e5c32356a52595de7254f3ff26f510f151`）全量 507 个主进程生产文件、85,486 行生产代码与 502 条 IPC 通道的 100% 只读法医清点，以及 `Peer-Knowledge` `origin/main` `c93c5dcbb0c8bfb7f38f5f84a625c4c6cc144fed`（截至 ADR 164）的跨 ADR 核验。

> **2026-12-20 · 后续演进交叉引用（Item #593 `e10438`）**：[ADR 166](./166-pure-rust-nsh-desktop-electron-retirement-and-cross-shell-upgrade.md) 正式承接本篇 §8，定案 `v0.2.0-rc.1` 采用纯 Rust 模式 `longbridge/nsh v0.10.1`（关闭 QuickJS）三端同步替代 Electron、补齐 `LocalCoreClient` 7 项生产增量并在 Wave 7 物理删除 Electron 壳体与 950 文件 React Renderer；本篇确立的 Class A/B/C 三类边界、416 条 `peer-native` 单核收口、通用 `oauth.prompt`、P01 签名绑定、最大化减法退役边界与零字节 `v10/schema.sql` 改动红线保持不变。

---

## §1 · 背景与第一性原理动机

### 1.1 法医清点量化基线：Electron 主进程仍滞留 83.7% 残余业务逻辑

尽管 [ADR 133](./133-unified-rust-core-and-dual-host-architecture.md) 确立了「以 Rust Core 为全端唯一底层内核、Desktop 退薄为轻量宿主」的终局原则，且核心会话与任务执行主链已迁入 `peer-native`，但对 `Peer-Agent @ 737372d1895f` 的 100% 只读法医解剖表明，Electron 主进程仍是庞大且与 Rust Core 争抢磁盘真值的重型业务进程：

| 审计维度 | 精确量化基线（`Peer-Agent @ 737372d1895f`） | 占比与结构诊断 |
|---|---:|---|
| **`apps/desktop/electron/main/` 生产源码** | **507 文件 / 85,486 LOC** | 另含 261 个测试文件（53,108 LOC，单列排除）；静态可达 496 文件（84,931 LOC），完全不可达死代码孤儿 11 文件（555 LOC） |
| ├ **Class A · 纯 OS 桌面壳** | **57 文件 / 8,188 LOC** | 11.2% 文件 / 9.6% LOC（任何未来原生壳均需自备） |
| ├ **Class B · 纯 RPC 转发与 IPC 胶水** | **43 文件 / 5,699 LOC** | 8.5% 文件 / 6.7% LOC（换壳时直接替换为原生 JSON-RPC 客户端） |
| └ **Class C · 残余业务逻辑（含巨石入口 `main.mjs`）** | **407 文件 / 71,599 LOC** | **80.3% 文件 / 83.7% LOC**；其中 `host-runtime/index.mjs`（87 行）超级桶一把拖入约 185 个文件与 30,000+ LOC 僵尸 JS 运行时及双轨 fallback |
| **`apps/desktop/electron/{ipc,preload,shared}/`** | **10 文件 / 2,830 LOC** | `ipc/` 2（749）、`preload/` 6（1,966）、`shared/` 2（115） |
| **`packages/*` 主进程专属遗留 TS 包（5 个）** | **107 文件 / 18,432 LOC** | `@peer-agent/conversation-store`（5,333）、`@peer-agent/credential-helper`（500）、`@peer-agent/runtime-core`（6,759）、`@peer-agent/runtime-sdk`（1,392）、`@peer-agent/system-context`（4,448） |
| **全量 IPC 通道（`DESKTOP_IPC_CATALOG`）** | **502 通道** | 441 处理器（434 `invoke` + 5 `send-sync` + 2 `send`）+ 61 `event` |
| ├ **Class A · 纯 OS 壳（含 3 个已退役 `appshot:*` 空桩）** | **76 通道**（58 处理器 + 18 事件） | 15.1% |
| ├ **Class B · 100% 直通 `peer-core-rpc`** | **134 通道**（104 处理器 + 30 事件） | 26.7% |
| └ **Class C · 含主进程业务逻辑（混合 + 全残留）** | **292 通道**（279 处理器 + 13 事件） | **58.2%**（其中 `C-Hybrid` 81 条 + `C-Full` 211 条） |

按领域簇拆解，407 个 Class C 文件（71,599 LOC）集中分布在 12 个业务簇：`C0-GodFile`（`main.mjs` 1 / 4,264）、`C1-LLM-OAuth-Quota`（85 / 15,938）、`C2-MCP-Client-OAuth`（9 / 1,962）、`C3-Settings-DataStore`（26 / 4,217）、`C4-Skills-Marketplaces`（9 / 1,893）、`C5-Input-Prediction`（6 / 517）、`C6-FileAccess-Git-Edit`（24 / 3,720）、`C7-Interactive-OpenUI`（38 / 3,688）、`C8-Vault-SessionImport`（11 / 1,869）、`C9-Classic-Goal-Prompt`（81 / 14,484）、`C10-ProjectAgent-Legacy`（73 / 13,137）与 `C11-Gateway-LegacyRemote`（44 / 5,910）。其中 106 个文件直接调用 `node:fs`、44 个文件直触 `~/.peer-agent` 数据根、9 个文件直开 SQLite、11 个文件直发业务 HTTP/本地回调服务、22 个文件直接派生业务子进程、47 个文件持有业务定时器或内存状态。

### 1.2 双进程锁竞争根因复盘（`model_config_lock_busy` 风暴）

生产现场暴露的 `model_config_lock_busy` 锁风暴，本质是**双进程并存双写者**的必然架构后果：

1. 每次渲染层触发只读列表 `llm:list` 或 `llm:groups:list`，Electron 主进程的 `provider-configuration-application-service.mjs` 都会无条件附带异步调度 `scheduleOAuthRefresh` 与 `scheduleMissingPricingBackfill`。
2. `provider-credential-resolver.mjs` 随后经 `llm-config-store.mjs`（2,099 LOC）的 `withModelConfigLock` 抢占 `~/.peer-agent/llm-providers.json.lock`，并在持锁窗口内通过 `model-credential-client.mjs` + `signed-helper-worker.cjs` 派生 `Worker` 执行 `signed-bundle.cjs` 全套 `lsof`/`codesign` 校验，再以 `SharedArrayBuffer` + `Atomics.wait` 同步阻塞拉起 `peer-credential-helper`。
3. 与此同时，Rust `peer-native` 在模型调用、`model_oauth.rs` 刷新及 `usage_snapshot/vendor.rs` 采集路径中经 `ModelConfigStore` 抢占**同一把** `llm-providers.json.lock`。即便临时通过退避冷却与只读旁路缓解症状，**只要 Electron 主进程仍握着 `llm-config-store.mjs` 与磁盘锁，跨进程写锁风暴就永远只能止血而非根治**。

值得强调的是，法医审计同时确认了一项关键利好：Rust `peer-runtime` **早已完整实现** ChatGPT PKCE OAuth + `127.0.0.1:1455` 回调服务（`model_auth.rs`、`oauth_callback.rs`）、Grok RFC 8628 Device Flow（`model_auth/device.rs`）、OAuth CAS 占位刷新与 `zeroize` 擦除（`model_oauth.rs`）、MCP OAuth2（`mcp_oauth.rs`、`mcp_auth.rs`）以及订阅/厂商配额采集（`subscription_quota.rs`、`usage_snapshot/*`）。收口的核心动作不是推倒重写，而是打通 `peer-core-rpc` 暴露面并果断拆除 Electron 侧重复 JS 栈。

### 1.3 换壳前置的第一性原理要求

在迈向未来原生桌面壳（SwiftUI / GPUI / Tauri）之前，必须先彻底清空外层壳中的业务状态机、磁盘锁、`fs.watch` 与 `electron.safeStorage`：

- **消除换壳复刻税**：若 71.6k LOC 业务逻辑与 292 条业务 IPC 滞留壳层，任何新壳都必须用 Swift 或 Rust 重写一遍模型配置、OAuth、MCP、设置、工作区、Git、资源编辑与 OpenUI 校验，彻底违背单一 Rust Core 原则。
- **消除跨壳状态与锁分裂**：单一数据根 `~/.peer-agent`（[ADR 74](./74-deployment-surfaces-and-local-storage.md)）必须由单一写者进程 `peer-native` 独占落盘和文件锁；壳层不得直接碰盘或依赖 `fs.watch` 反向猜测状态变化。
- **消除框架绑定密文与安全债**：`password-vault-store.mjs` 仍在活跃使用 `electron.safeStorage` 并附带 `plaintext.local` 明文降级兜底，既直接违反 [ADR 0001](./0001-cross-platform-credential-vault.md) / [ADR 132](./132-mcp-vault-and-native-oauth.md) 的 fail-closed 红线，也会令非 Electron 原生壳天然无法解密 Chromium `Electron Safe Storage` 密文。

---

## §2 · 三类边界冻结（Class A / B / C 铁律）

即日起，所有桌面外层壳（现行 Electron 桌面壳与未来 SwiftUI / GPUI / Tauri 原生壳）与 `peer-native` 之间的职责切分严格受以下 **Class A / B / C 三类边界铁律** 约束，纳入架构治理门禁并禁止回退：

| 边界分类 | 唯一允许职责 | 严格禁止行为（红线） | 现行 Electron 终态与未来原生壳映射 |
|---|---|---|---|
| **Class A · 纯 OS 壳能力** | 窗口管理与崩溃恢复页；系统托盘、Dock 图标与 Popover；原生菜单与全局/本地快捷键；原生 OS 对话框（`showOpenDialog` / `showSaveDialog`）；系统通知（仅渲染 Core 推送的成品载荷）；`shell.openExternal` / `openPath` / `trashItem` / 本机编辑器拉起；OS 权限引导（如 macOS FDA 拖拽浮窗）；应用自动更新器（`electron-updater` / 未来 Sparkle）；同包 `peer-native` 进程启动、版本移交与 P01 签名绑定握手；资源窗/L1 视图外壳；**ADR 142 Google AI Studio 隔离 WebView 账单同步可选壳辅助**。 | 禁止在壳能力内直接解析/写入 `~/.peer-agent` 业务文件、持有业务锁、调用 `peer-credential-helper`、执行模型/MCP/市场网络请求或维护业务状态机。 | Electron 收敛保留约 57 个 Class A 文件（`main.mjs < 800` LOC）；未来 SwiftUI / GPUI / Tauri 原生壳按平台原生 API 各自实现等价薄壳能力。 |
| **Class B · 极薄 JSON-RPC 2.0 转发与事件桥** | 渲染层/UI 动作 ↔ `peer-native`（UDS / Windows Named Pipe NDJSON JSON-RPC 2.0）的参数白名单校验、窗口角色鉴权、请求透传、取消传播与事件推送转发。 | **四零铁律**：① **零业务状态**（仅允许由 `settings.changed` 被动刷新的 3 字段只读 UI 镜像 `appearance`/`locale`/`shortcuts` 用于首帧防白屏）；② **零 `~/.peer-agent` 读写与磁盘锁**；③ **零 `fs.watch`**；④ **零 `peer-credential-helper` 直调**。 | Electron 仅保留极薄 IPC 注册器、`preload` 桥与 `peer-core-client`；未来原生壳直接替换为纯 Rust `LocalCoreClient`（§5.2），零业务翻译逻辑。 |
| **Class C · 业务逻辑（100% 收归 `peer-native` 或正式退役）** | 一切模型与渠道配置/定价/配额/连通性测试、OAuth 登录与刷新、MCP 客户端与凭据管理、设置与开发者设置、工作区注册与文件搜索、模型路由与外部 CLI 探测缓存、技能安装与三市场（**严守 ADR 136 保留 Qoder 技能市场**，迁入 Rust `classic.skills.qoder_*` RPC）、输入预测（ADR 115 独立账本）、工作区文件/Git 读写与目录监控、文档预览、资源编辑草稿与提交审批状态机、OpenUI 校验与持久化、任务总览与诊断快照（`prompt-snapshots`、`prompt-context-epochs`）。 | **严禁滞留外层壳**；禁止保留任何 `classicCoreBridge.isAvailable()` 双轨 JS fallback；已决议退役的旧组件（§4）严禁以兼容开关或隐藏入口形式复活。 | 100% 在 `crates/peer-core-rpc` / `peer-runtime` / `peer-store` / `peer-project-agent` 单核闭环；任意非 Electron 壳零业务代码即可 100% 驱动产品能力。 |

**专项澄清**：
- **ADR 142 隔离账单同步**：归类为 Class A 可选 WebView 壳辅助（因其面向无公开余额 API 的 Google AI Studio 网页交互），但必须剥离对 `llmConfigStore` 的本地读盘，统一通过 `llm.providers.list` 与 `usage.channelBudget.*` RPC 与 Rust Core 协作。
- **ADR 136 Qoder 技能市场**：属于核心业务能力（Class C），完整保留并下沉至 Rust `classic.skills.qoder_*` RPC，保持与 Qoder 本机 CLI 模型渠道（已按 ADR 136 下线）的彻底解耦。

---

## §3 · 通用无壳依赖 OAuth 协议、反向 `host.*` 瘦身与核心事件推送

### 3.1 通用无壳依赖 OAuth 协议（100% 覆盖 LLM 与 MCP OAuth）

所有保留的 OAuth 链路——OpenAI ChatGPT PKCE（`127.0.0.1:1455`）、Grok Build RFC 8628 Device Code Flow 以及 MCP OAuth2（[ADR 28](./28-openai-subscription-oauth.md)、[ADR 132](./132-mcp-vault-and-native-oauth.md)）——统一收敛至一套**零壳层依赖的通用协议契约**，外层壳永不参与回调端口监听、轮询、Token 交换或凭据持久化：

```text
Shell -> Core RPC:   oauth.start  (域方法: llm.oauth.start / classic.mcp.oauth_start)
                     oauth.cancel (域方法: llm.oauth.cancel / classic.mcp.oauth_cancel)
Core -> Shell Event: oauth.prompt {
                       sessionId: string,
                       flow: "pkce" | "device",
                       authorizeUrl: string,
                       userCode?: string,
                       expiresAt?: string
                     }
Shell 纯 OS 动作:    openExternal(authorizeUrl)
                     若 flow == "device" 且存在 userCode: 可选复制剪贴板 + UI 展示配对码
Core 内部 100% 闭环: loopback HTTP 回调监听 (含 Frost HTML 回调页与 1455 端口 EADDRINUSE 350ms 单次重试)
                     或 RFC 8628 Device 受控退避轮询
                     -> PKCE / Device token 交换
                     -> peer-credential-helper CAS 原子加密入库 + zeroize 内存擦除
                     -> 原子发布非敏感元数据
Core -> Shell Event: oauth.completed / oauth.failed (及配置变更通知 llm.providers.changed 等)
```

**强制不变量**：
1. `llm.providers.list` / `llm.providers.groups` 必须为**严格无写副作用纯读 RPC**，绝不再触发同步持锁刷新或定价回填；过期 OAuth 刷新完全由 `peer-native` 内部单飞防抖后台任务执行（复用既有 `model_oauth.rs` CAS `reservation` 占位机制），完成后推送 `llm.oauth.refreshed` / `llm.providers.changed`。
2. OAuth `clientSecret`、`codeVerifier`、`accessToken`、`refreshToken` 全程使用 `zeroize::Zeroizing` 托管内存，严禁进入 JSON-RPC 日志、错误详情、配置 JSON 或外层壳进程内存。
3. [ADR 136](./136-retire-qoder-cli-provider-and-gemini-oauth.md) 对 `oauth_google` 与 `qoder` 本地 CLI 渠道的拒绝策略原样维持。

### 3.2 反向 `host.*` 宿主回调瘦身

审计显示当前 Rust Core 仍通过 `classic-core-bridge.mjs` 反向调用 6 项宿主方法。本 ADR 正式执行反向回调大瘦身，彻底切断核心对 Electron 主进程业务逻辑的反向依赖：

| 反向 `host.*` 方法 | 现行状态 | ADR 165 处置决定 |
|---|---|---|
| `host.goal.prepareWorkspace` | 调 Electron 主进程准备 Goal 工作区 | **正式废除**（Classic `goalPlans:*` 退役，Matter 工作区准入与 Worktree 100% 归 Rust Core） |
| `host.goal.runVisualVerification` | 调 Electron 开发态预览执行视觉复核 | **正式废除**（网页多模态核验统一走 [ADR 149](./149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md) Rust 受限 CDP） |
| `host.interactive.validate` | 调 Electron 主进程校验 OpenUI 结构 | **正式废除**（Wave 3 将 OpenUI 校验与持久化迁入 Rust `interactive_rpc`） |
| `host.capability.execute`（非 L1 浏览器类） | 调主进程执行 `local.image.*`、`local.automation.propose`、`local.desktop_preview.*` 等业务能力 | **正式废除**（全部下沉 Rust Core，禁止核心借壳执行业务工具） |
| `host.ping` | 核心健康探活 | **永久保留**（必选最小心跳原语） |
| `host.openExternal` / `host.browser.*` | 唤起系统外链 / 驱动可选 L1 内嵌浏览器视图 | **按能力协商可选保留**（启动握手 `externalCapabilities` 声明；未声明时 Core 优雅降级，不阻塞无头/CLI/原生壳） |

### 3.3 大附件本机路径直传与核心事件推送取代全部壳层 `fs.watch`

1. **大附件本机路径直传**：
   - `project.bot.submit_input` 与新增 `attachments.ingest_path` 支持外层壳直接传入本机绝对文件路径，由 `peer-native` 在 Rust 侧执行 `canonicalize` 路径与权限边界核验、大小上限校验以及流式写入 content-addressed blob；
   - 彻底消除 Electron 主进程 `compactDraftBackedAttachments` 读盘转码与 64 MiB NDJSON 帧内 base64 膨胀，同时天然适配未来 SwiftUI / GPUI / Tauri 原生拖放与文件选择。
2. **核心主动事件推送取代全部壳层 `fs.watch`**：
   - 随着 `~/.peer-agent` 全部写路径收归 `peer-native` 单写者管辖，由 Rust Core 主动推送 `settings.changed`、`llm.providers.changed`、`llm.oauth.*`、`workspaces.changed`、`classic.conversations.changed`、`resource_edit.changed`、`task_overview.changed` 与基于 Rust `notify` crate 的 `fs.dir_changed` 事件；
   - 彻底删除 Electron 主进程现有的全部 4 路核心 `fs.watch`（`settings.json`、`llm-providers.json`、`profile.json`、`conversations/`）以及文件访问侧的 JS 目录监控；
   - 对于 Electron 预加载脚本首帧防白屏依赖的同步 IPC `settings:get-sync`，主进程仅保留一份由 `settings.changed` 通知被动刷新的 **3 字段只读内存镜像**（`appearance`、`locale`、`shortcuts`），零读盘、零持锁。
3. **多客户端订阅过滤预留**：为桌面主窗 + 托盘 + CLI 共用同一 `peer-native core --daemon` 的并发场景，协议层支持按需增量引入 `core.subscribe({ topics })` 与快照版本号，抑制全量广播风暴。

---

## §4 · 最大化减法退役决议（显式 Supersedes / Amends 与强制保留清单）

基于 2026-12-18 Item #592（`e9876`）主人明确拍板的**最大化减法退役边界**，以下 5 项遗留能力与 TS 包不再向 Rust Core 搬运，直接纳入本轮 `rc.55` 列车按原子波次**彻底退役**；同时明确保留 2 项经确认的现行产品能力：

### 4.1 彻底退役清单（Delete & Retire Permanently）

1. **彻底退役内嵌浏览器密码库及自动填表（`password-vault` 整条链路，Wave 1B）**：
   - 彻底删除 `password-vault-store.mjs`（关闭违规 `electron.safeStorage` + `plaintext.local` 明文兜底安全债）、`password-vault-fill-application-service.mjs`、`ipc/register-password-vault-ipc.mjs`、5 条 `password-vault:*` IPC 通道（`list`、`upsert`、`delete`、`reveal`、`fill`）以及全部对应 preload/renderer UI 入口与 L1 `<webview>` 密码自动填表逻辑。
   - **明确不在 `peer-native` 中重建 `password-vault` 替代存储**。
   - **非破坏性磁盘约束**：升级与运行期间不静默删除或篡改用户磁盘上既有无关文件（包括历史遗留的 `password-vault.json` 本体），但系统彻底不再读取、写入、迁移或暴露任何 `password-vault:*` IPC 通道与 UI 入口。
2. **彻底退役 Chrome Cookie 会话导入（`session-import`，Wave 1B）**：
   - 彻底删除 `session-import/*`（含调用 macOS Keychain `security find-generic-password` 解密 Chrome Cookie 的 `chrome-keychain.mjs`）、`browser-session-import-application-service.mjs`、4 条 `browser:*session*` IPC 通道（`browser:list-session-sources`、`browser:session-import-preflight`、`browser:list-session-sites`、`browser:import-site-session`）以及对应 preload/renderer UI 入口。网页任务与持久化会话统一遵循 [ADR 149](./149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md) Rust 受限 CDP 边界。
3. **彻底退役旧 Gateway 远程访问与无调用 `local-tool-host` 入口（Wave 3）**：
   - 彻底删除 `runtime-gateway/remote-access-controller.mjs`、`runtime-gateway/setup-remote-access.mjs`、`host-runtime/remote-*.mjs`、`ipc/register-remote-access-ipc.mjs` 与 3 条 `remote-access:*` IPC 通道（`status`、`update`、`apply`）；远程访问 100% 收敛至 [ADR 155](./155-native-mobile-apps-shared-rust-client-core-and-zero-trust-multi-host-remote.md) 纯 Rust 零信任盲中继 `daemon-remote-access:*`（Noise IKpsk2 + `peer-relay`）。
   - 同期清除生产零调用的旧 `local-tool-host` / `local-permission-gate` 遗留通道（`client-tool:execute`、`shell:permissions:list`、`shell:permissions:add`、`shell:tasks:list`、`shell:tasks:stop`、`shell:tasks:stop-active` 共 6 通道）及关联死代码。
4. **彻底退役 Classic `goalPlans:*` 写路径与旧 JS 目标计划状态机（Wave 3）**：
   - 彻底删除 `goal-*.mjs`（14 文件）、`host-runtime/goal-*.mjs`（14 文件，含 `goal-plan-store.mjs` 3,061 LOC）、`ipc/register-goal-ipc.mjs`、25 条 Classic `goalPlans:*` IPC 通道以及主进程旧 Goal Intake / Recovery 钩子。
   - 彻底消除双轨旧目标状态机，确立 [ADR 163](./163-single-logical-conversation-unified-sqlite-kernel-and-worker-mailbox.md) / [ADR 164](./164-general-purpose-task-domain-single-presentation-and-chronological-timeline.md) 的 `matters.sqlite` v10 为项目多步执行的唯一真源（保留用户磁盘上既有历史 `goal-plans/` 文件不做破坏性静默删除，不再提供旧写路径与主进程状态机）。
5. **彻底退役 5 个 Electron 主进程专属 TS Workspace 包（Wave 1B + Wave 2）**：
   - Wave 1B 退役：`@peer-agent/credential-helper`（2 文件 / 500 LOC）；
   - Wave 2 退役：`@peer-agent/conversation-store`（24 文件 / 5,333 LOC）、`@peer-agent/runtime-core`（26 文件 / 6,759 LOC）、`@peer-agent/runtime-sdk`（9 文件 / 1,392 LOC）、`@peer-agent/system-context`（46 文件 / 4,448 LOC）；
   - 合计清除 **107 个生产文件 / 18,432 LOC**。渲染层目前仅引用的极少量纯前端辅助与类型（`inputPrediction`/`inputRecovery` 纯函数、`RuntimeSdkEvent` 类型、`gitBranchPrefix` 常量）提前收归 `@peer-agent/protocol` 或 `apps/desktop/renderer`。对外长期公开 npm 包严格维持 [ADR 133](./133-unified-rust-core-and-dual-host-architecture.md) 既定的 `@peer-agent/protocol` 与 `@peer-agent/cli`。

### 4.2 显式 Supersedes / Amends 契约对照表

| 关联 ADR | 本文 Supersedes / Amends 范围 | 完整保留与继承的条款 |
|---|---|---|
| [ADR 133](./133-unified-rust-core-and-dual-host-architecture.md) | 将其「Desktop 退薄、TS Runtime 退场」原则从原则性终局推进为精确三类边界（Class A/B/C）、4 波次全量收口与 5 个遗留 TS 包物理删除；废除 4 项业务性反向 `host.*` 回调。 | Rust Core 全端唯一底层核心、唯一能力主链、`@peer-agent/protocol` 与 `@peer-agent/cli` 长期公开入口、CLI 零 Desktop 依赖。 |
| [ADR 0001](./0001-cross-platform-credential-vault.md) / [ADR 132](./132-mcp-vault-and-native-oauth.md) | 收敛 `peer-credential-helper` 的桌面调用方至 `peer-native` 唯一进程（桌面外层壳不再直调 Helper、退役 `@peer-agent/credential-helper`）；通过**永久退役 `password-vault`** 彻底根除最后的 `electron.safeStorage` + `plaintext.local` 违规写入点。 | Helper v1 协议、AES-256-GCM 加密 Vault、平台安全存储 fail-closed 红线、MCP Vault v2 不可变 slot 与 OAuth CAS 前置刷新意图。 |
| [ADR 155](./155-native-mobile-apps-shared-rust-client-core-and-zero-trust-multi-host-remote.md) | 彻底退役旧 Gateway `remote-access:*` 通道与主进程控制器，远程访问 100% 收敛至纯 Rust 盲中继 `daemon-remote-access:*`；同时明确本地桌面全量 RPC 由独立 `LocalCoreClient` 承载，不向移动端 Noise 库 `crates/peer-client-core` 混入本机管理面。 | 原生 iOS/Android 零 WebView、Noise IKpsk2 零信任配对、`peer-relay` 盲中继、移动端 19 变体受控远程面与真机发版门禁。 |
| [ADR 54](./54-open-runtime-public-packages-and-release-policy.md) / [ADR 85](./85-project-agent-hosts-inputs-and-surfaces.md) | 完成 `@peer-agent/runtime-core` / `@peer-agent/runtime-sdk` 物理退场，连同 Classic `goalPlans:*` 写路径一并退役，不再维持双轨旧 Goal 状态机。 | `peer acp` / `peer exec` 公开程序化入口、多入口产品语义与安全审批红线。 |
| [ADR 163](./163-single-logical-conversation-unified-sqlite-kernel-and-worker-mailbox.md) / [ADR 164](./164-general-purpose-task-domain-single-presentation-and-chronological-timeline.md) | 在不改动 `v10/schema.sql` 任何 1 字节前提下，消除最后残留的 Classic `goalPlans:*` 写路径与主进程 SQLite 直连（如 `resource-edit` / `profileStore`），彻底实现单进程真值写者。 | 十条硬不变量、`matters.sqlite` v10 零 DDL 签名、7 层通用任务域与 `MatterPresentationV1` 12 表面单一投影真相源。 |

### 4.3 明确保留边界（DO NOT REMOVE — 零误伤红线）

1. **[ADR 142](./142-channel-local-monthly-spend-budget-and-isolated-sync.md) Google AI Studio 隔离账单同步**：完整保留为桌面壳层**可选 WebView 插件**（独占 `persist:provider-billing-google-ai` 隔离分区、用户亲手登录与显式确认），仅将主进程配置读取改为调用 `llm.providers.list` RPC、写回继续走 Rust `usage.channelBudget.*` RPC。
2. **[ADR 136](./136-retire-qoder-cli-provider-and-gemini-oauth.md) Qoder 技能市场与普通 Gemini API Key**：完整保留能力中心「Qoder 市场」与标准 Gemini API Key 渠道；将 `skills:qoder:*` 4 条通道完整迁入 Rust `classic.skills.qoder_{query,detail,install,taxonomies}` RPC，严禁在瘦身过程中误删。

---

## §5 · P01 macOS 签名绑定与纯 Rust 桌面客户端核 `LocalCoreClient`

### 5.1 P01 macOS 同包签名绑定（零 Electron 耦合，原生壳天然兼容）

对 `crates/peer-runtime/src/credentials/sibling.rs` 的源码核验确认，P01 同包签名绑定契约**不存在任何 Electron 框架硬编码**：

- **校验本质**：仅核对 macOS `.app` 同构目录布局下的三个签名主体——`Contents/MacOS/Peer Agent`（Bundle Identifier `com.peeragent.desktop`）、`Contents/Resources/bin/peer-native` 与 `Contents/Resources/bin/peer-credential-helper`（含内嵌版本标记）——均由同一 Team OU（`82672N97RP`）签名、`lipo -archs` 架构一致、CDHash 与 `CFBundleShortVersionString` 一致，并在每次调用 Helper 前执行 `O_NOFOLLOW` + `(dev, ino, ctime)` 不可变性与 CDHash 复验。
- **未来原生壳 100% 兼容**：无论是 SwiftUI、GPUI 还是 Tauri，只要打包后的 macOS `.app` 保持相同同构布局与 Team OU 签名身份，即可不削弱任何 P01 安全红线直接通过绑定校验。
- **架构简化红利**：Wave 1A/1B 收口后，外层桌面壳**彻底不再直接调用 `peer-credential-helper`**，从而永久删除复杂的 `signed-helper-worker.cjs`（`Worker` + `SharedArrayBuffer` + `Atomics.wait`）与 `model-credential-client.mjs`；壳层只需在连接 `peer-native` 时经 `core.initialize({ bundle })`（以及 `.app` 在线移动/改名后的 `core.rebindBundle`）完成一次绑定握手。
- **`Resources/bin` 边界保持 fail-closed**：位于 `.app/Contents/Resources/bin/peer-native` 的二进制必须先完成桌面宿主 `bundle` 绑定才允许解析同胞 Helper，否则继续 fail-closed 返回 `Denied`；独立 CLI 与无头服务维持各自独立安装路径。

### 5.2 纯 Rust 全双工异步多路复用桌面客户端核 `LocalCoreClient`

法医核查对比了现行两个 Rust 客户端模块：
- **`crates/peer-client-core`**（4,143 LOC）：面向 [ADR 155](./155-native-mobile-apps-shared-rust-client-core-and-zero-trust-multi-host-remote.md) iOS/Android 移动端的 Noise XK 零信任远程客户端 + SQLite 离线镜像，其 `RemoteRequest` 严格收敛于 19 个移动端受控远程变体，不讲本机 UDS/Named Pipe JSON-RPC 2.0，也不承载 LLM/OAuth/MCP/Settings/Skills/Workspace/FileAccess/Git/ResourceEdit 等桌面全量管理面。
- **`crates/peer-core-rpc/src/client.rs`**（419 LOC）：已支持跨平台 UDS / Windows Named Pipe、`core-daemon.json` 发现与 `core.initialize`，但目前为单飞串行 `&mut self` 调用，缺乏并发多路复用、独立异步事件流、daemon 自动拉起与版本移交、P01 签名绑定器与 `$/cancelRequest`。

**明确架构边界决议**：**严禁**将本地桌面全量 RPC 硬塞入移动端零信任 Noise 库 `crates/peer-client-core`（以免破坏 ADR 155 移动端最小远程权限面与包体积边界）。取而代之，在 `crates/peer-core-rpc`（`local_client` 模块，或独立轻量 crate `crates/peer-local-client`）交付零 `unsafe` 的全双工异步多路复用 **`LocalCoreClient`**：

| 核心能力 | `LocalCoreClient` 契约规格 |
|---|---|
| **全双工异步多路复用** | 基于 Tokio 后台 reader/writer 任务与并发 `pending` 请求表，支持无锁并发 `request(&self, method, params)`、最大 64 MiB 帧预算校验与背压控制。 |
| **独立事件订阅流** | 通过 `tokio::sync::broadcast` 向壳层推送 `oauth.prompt`、`settings.changed`、`llm.providers.changed`、`fs.dir_changed`、`project.*` 等结构化核心事件，支持可选 topic 订阅与重连状态重建回调。 |
| **Daemon 托管与无感版本移交** | 内置 `core-daemon.json` 发现、自动拉起 `peer-native core --daemon`、版本不匹配时经已鉴权 `core.shutdown({ shutdownDaemon: true })` 与进程所有权复验执行 `retire_daemon` 移交、`core.ping` 探活与指数退避重连，退出时遵循 `shutdownIfLast` 不误杀共享 CLI。 |
| **P01 签名绑定器** | 内置 macOS `BundleIdentity` 采集校验（对齐 `sibling.rs`），自动携带 `bundle` 完成 `core.initialize` 并在应用移动/改名后触发 `core.rebindBundle`。 |
| **极简反向宿主桥与取消传播** | 提供异步 `ReverseHostHandler`（仅需 `host.ping` 与按能力协商的可选 `host.openExternal` / `host.browser.*`）以及 `$/cancelRequest` 取消传播。 |
| **跨原生壳直接复用** | GPUI / Tauri 原生壳直接依赖纯 Rust crate（零跨语言序列化开销）；SwiftUI 原生壳经极薄 UniFFI 绑定（`connect / requestJson / subscribeEvents / openExternalCallback`）直接复用，免写任何 Swift 进程托管与 P01 签名校验代码。 |

---

## §6 · 零 Schema 改动红线与分波次原子实施路线（并入 `v0.1.0-rc.55`）

### 6.1 零字节 `v10/schema.sql` 改动红线

承接 [ADR 163](./163-single-logical-conversation-unified-sqlite-kernel-and-worker-mailbox.md) 与 [ADR 164](./164-general-purpose-task-domain-single-presentation-and-chronological-timeline.md)，`crates/peer-store/src/matter/v10/upgrade.rs` 在每次打开 `matters.sqlite` 时执行全库 `sqlite_schema` SHA-256 严格签名比对，任何未升 `user_version` 的 1 字节 DDL 变更均会触发 `Error::Corrupt`。本 ADR 全程严格执行 **0 字节 `schema.sql` 改动红线**：

- **Wave 1A / 1B**：仅读写 `~/.peer-agent/llm-providers.json`、`mcp-registry.json`、`mcp-credentials.json` 与 `peer-credential-helper` Vault（退役 `password-vault` 与 Chrome Cookie 导入零触库）；
- **Wave 2**：仅读写 `~/.peer-agent/settings.json`、`projects/registry.json`、`skills/`、`usage/input-prediction.jsonl`、`pending-task.json` 与既有 `conversations/`；
- **Wave 3**：仅操作工作区文件/Git、`project-runtime/` 独立资源编辑与 OpenUI 存储、`prompt-snapshots/` 以及 `LocalCoreClient` 客户端代码（退役旧 Gateway 与 Classic `goalPlans:*` 零触库）。

整个列车落地期间及最终发布候选树中，`git diff --stat crates/peer-store/src/matter/v10/schema.sql` 必须始终为空。

### 6.2 桌面薄壳化收敛架构总图

```mermaid
flowchart TB
    subgraph ThinShell["薄桌面壳层 (现行 Electron / 未来 SwiftUI, GPUI, Tauri)"]
        ClassA["Class A · 纯 OS 壳能力 (窗口 / 托盘 / 菜单 / 快捷键 / 对话框 / 通知 / 外链 / 更新器 / P01 启动器)"]
        BillingOpt["可选 WebView 插件 (ADR 142 Google AI Studio 隔离账单同步)"]
        ClassB["Class B · 极薄转发桥 (零业务状态 / 零磁盘锁 / 零 fs.watch / 零 Helper 直调)"]
        LocalClient["纯 Rust LocalCoreClient (并发多路复用 / 事件流 / Daemon 移交 / P01 绑定 / UniFFI)"]
    end

    subgraph RustCore["peer-native 唯一业务与状态真源 (100% 收口)"]
        RpcLayer["peer-core-rpc (JSON-RPC 2.0: llm / oauth / mcp / settings / workspace / skills / fs / git / resource_edit / interactive / project)"]
        CoreDomain["peer-runtime + peer-project-agent (OAuth PKCE 与 Device / 单飞刷新 / MCP / 路由 / Qoder 市场 / 输入预测 / OpenUI 校验)"]
        CoreStore["peer-store 单写者 (llm-providers / settings / mcp / matters.sqlite v10 零 DDL 改动 / notify 推送)"]
        CredHelper["peer-credential-helper (唯一凭据调用方: 仅 peer-native 经 P01 签名绑定调用)"]
    end

    subgraph RemoteMobile["ADR 155 远程移动端链路 (独立边界)"]
        MobileClient["crates/peer-client-core (Noise XK 零信任远程 + 19 变体受控面 + peer-relay 盲中继)"]
    end

    subgraph Retired["本轮彻底退役 (零搬运 / 零残留)"]
        Ret1["password-vault (违规 safeStorage + plaintext.local) 与 Chrome Cookie session-import"]
        Ret2["旧 Gateway remote-access:* / local-tool-host / Classic goalPlans:* 写路径"]
        Ret3["5 个主进程遗留 TS 包 (conversation-store / credential-helper / runtime-core / runtime-sdk / system-context)"]
    end

    ClassA --> ClassB
    BillingOpt -->|"仅调 llm.providers.list 与 usage.channelBudget.*"| ClassB
    ClassB -->|"UDS 或 Windows Named Pipe (NDJSON JSON-RPC 2.0)"| RpcLayer
    LocalClient -->|"未来原生壳直连或 UniFFI"| RpcLayer
    RpcLayer -->|"核心事件推送与通用 oauth.prompt"| ClassB
    RpcLayer -.->|"仅保留 host.ping 及可选 host.openExternal / host.browser.*"| ClassA
    RpcLayer --> CoreDomain
    CoreDomain --> CoreStore
    CoreDomain -->|"P01 CDHash + O_NOFOLLOW 校验"| CredHelper
    MobileClient -->|"daemon-remote-access:* 盲中继"| RpcLayer
```

### 6.3 纳入 `PeerAgent/rc-55-train` 的 4 个原子波次实施路线

按 2026-12-18 Item #592（`e9876`）主人拍板，以下 **4 个可独立 `git bisect`、每波结束 Electron 桌面端保持 100% 全绿可用的原子波次**直接并入 `PeerAgent/rc-55-train`，全部验收通过后再统一发布 `v0.1.0-rc.55`：

| 波次 | 收口与退役主题 | 涉及 Class C 通道处置（合计 292 通道） | 待删 / 瘦身 TS/MJS 范围 | 预计净减 JS/TS | 预计新增 / 改造 Rust | `v10/schema.sql` 改动 |
|---|---|---|---:|---:|---:|---:|
| **Wave 1A** | **LLM / OAuth / Quota / Models / Providers 全量下沉 `peer-native`**（根除 `llm-providers.json.lock` 双边锁竞争） | **24 通道下沉**（`llm:*` 配置 CRUD / 渠道 / 模板 / 测试 / 模型目录 / 配额 / ChatGPT PKCE & Grok Device OAuth；另 7 条 ADR 142 账单同步切走 `llm.providers.list` + `usage.channelBudget.*` 保留壳层可选能力） | 删 `llm-config-store`、`provider-*`、`llm-oauth/*`、`account-usage*`、`subscription-quota*`、`provider-{adapters,encoders,transports,diagnostics}/*`（~84 main 文件）；瘦身 `provider-billing-sync.mjs` 与 IPC 注册器 | **~16,000 LOC** | ~2,000–2,600 LOC（大量复用既有 `model_auth` / `model_oauth` / `subscription_quota` / `usage_snapshot`） | **0 字节** |
| **Wave 1B** | **MCP Client & OAuth 下沉 + 彻底退役 `password-vault`、Chrome Cookie `session-import`、`@peer-agent/credential-helper` 与主进程 Helper 直调** | **26 通道处置**（**17 条 `mcp:*` 下沉**至 `classic.mcp.*` + **9 条退役**：5 条 `password-vault:*` + 4 条 `browser:*session*`） | 删 `mcp-credential-store`、`mcp-oauth-callback`、`mcp-application-service`、`host-runtime/mcp-*`、`password-vault-*`、`session-import/*`、`browser-session-import-*`、`model-credential-client`、`signed-helper-worker.cjs`、`packages/credential-helper` 与对应 UI/preload | **~5,500 LOC** | ~600–900 LOC（复用既有 `peer-runtime::mcp` / `mcp_oauth` / `peer-store::mcp_credentials`） | **0 字节** |
| **Wave 2** | **Settings / Workspace / Model Routing / Skills & Marketplaces / Input Prediction 下沉 + 拆毁 `host-runtime/index.mjs` 超级桶与全部 JS fallback + 退役 4 个 TS 包 + 消灭全部主进程 `fs.watch`** | **121 通道下沉**（`settings` / `developer-settings` / `locale` / `workspace` / `projects` / `model-routing` / `skills` 含 ADR 136 Qoder 市场 `classic.skills.qoder_*` / `input-prediction` / `automations` / `conversations` / `usage` / `pending-task` / `bootstrap` / `project-agent` 混合项去 fallback 与 `fs.watch`） | 删 `settings-*`、`workspace-application-service`、`project-index`、`skill-*`、`skillhub-*`、`qoder-marketplace-service`、`input-prediction/*`、`usage-*`、`conversation-*`、`automation-*`、`host-runtime/index.mjs` 及随桶脱落的 ~110 死 JS 内核文件；**退役 4 个 TS 包**（`conversation-store`、`runtime-core`、`runtime-sdk`、`system-context`）；`settings:get-sync` 改用 3 字段只读镜像 | **~48,000 LOC** | ~2,500–3,200 LOC | **0 字节** |
| **Wave 3** | **FileAccess / Git / ResourceEdit / OpenUI / TaskOverview / PromptSnapshots / Selection 下沉 + 彻底退役旧 Gateway `remote-access:*`、`local-tool-host` 与 Classic `goalPlans:*` 写路径 + 瘦身 `main.mjs`（`< 800` LOC）+ 交付纯 Rust 多路复用 `LocalCoreClient`** | **114 通道处置**（**80 通道下沉**：`file` / `fs` / `git` / `project-agent:git-*` / `resource-edit` / `interactive-results` / `resource-presentation` / `taskOverview` / `prompt-snapshots` / `prompt-context-epochs` / `selection` / `chat` 收口 + **34 通道退役**：3 条旧 `remote-access:*` + 6 条 `local-tool-host`/`client-tool`/`shell:*` + 25 条 Classic `goalPlans:*`） | 删 `file-access-*`、`document-preview-*`、`resource-edit-*`、`bot-git-service`、`interactive-results/*`、`goal-*`、`host-runtime/goal-*`、`task-overview-*`、`prompt/*`、`tools/*`、`selection-*`、`runtime-gateway/*` 残余（旧 Gateway 与 `local-tool-host`）；废除 4 项反向业务 `host.*` 回调；**瘦身 `main.mjs`（4,264 → `< 800` LOC）** | **~21,000 LOC** | ~3,000–3,800 LOC（含全双工 `LocalCoreClient` 与 Rust P01 绑定器；因退役 `goalPlans:*` 显著降本） | **0 字节** |
| **合计** | **4 个原子波次闭环** | **242 下沉 + 43 退役 + 7 ADR 142 可选壳 WebView = 292 Class C 全闭合** | **~407 main 文件清理/瘦身 + 5 个遗留 TS 包彻底移除**（主进程收敛至 ~60–75 文件 / ~9k–11k LOC） | **~90,500 LOC 净减** | **~8,100–10,500 LOC Rust** | **0 字节** |

> 注：同步清理对应被删 Class C 源码绑定的主进程单元测试（基线 261 测试文件 / 53,108 LOC 中归属退役/下沉域的部分），并由 Rust `cargo test`、安全单测与零 Electron 端到端冒烟测试承接更高覆盖度。

---

## §7 · 验收与安全门禁

每个原子波次 PR 合入 `PeerAgent/rc-55-train` 前，以及 `v0.1.0-rc.55` 最终封板前，必须逐项通过以下硬门禁；任一项失败或缺少实测证据均阻断合流与发版：

| 门禁维度 | 强制检查命令 / 验证场景 | 硬通过标准 |
|---|---|---|
| **G1 · 零字节 Schema 锁死** | `git diff --stat crates/peer-store/src/matter/v10/schema.sql` | 输出完全为空，SHA-256 与基线 100% 一致。 |
| **G2 · 零 `unsafe` Rust 与静态分析** | `cargo fmt --check`、`cargo clippy --workspace --all-targets -- -D warnings`、核查涉及 crate 维持 `#![forbid(unsafe_code)]` | 0 warning、0 error、0 处 `unsafe`。 |
| **G3 · 零凭据泄漏与明文债务清零** | 审计配置/日志/错误文本与主进程代码；Wave 1B 后全局 grep 主进程 `safeStorage`、`plaintext.local`、`peer-credential-helper` 直调 | 0 API Key / OAuth token / 密码落盘或入日志；OAuth secret 均经 `zeroize` 擦除；Electron 主进程 0 `electron.safeStorage`、0 `plaintext.local`、0 `peer-credential-helper` 直调。 |
| **G4 · 锁竞争根除压测（Wave 1A）** | 隔离 `PEER_AGENT_HOME` 注入含过期 OAuth 渠道配置，并发发起 20 次 `llm:list` 与并行对话/用量读取 | **0 次 `model_config_lock_busy`**，0 次由读请求触发的同步持锁写盘，单飞刷新后正确推送变更通知。 |
| **G5 · 工程治理、IPC 与打包态静态门禁** | `pnpm check:packaged-main`、`pnpm ipc:check`、`pnpm architecture:check`、`pnpm ui:check`、`pnpm i18n:check`、`pnpm --filter @peer-agent/desktop typecheck` 与受影响 Rust/TS 单测 | 全部退出码 0；`app.asar` 静态导入图 0 `ERR_MODULE_NOT_FOUND`；Wave 1B/Wave 2 后确认 5 个已退役 TS 包 100% 脱离桌面依赖与导入图；IPC 清单与 preload/注册器 100% 匹配退役后精确通道集。 |
| **G6 · 零 Electron 依赖纯 `peer-native` 端到端冒烟** | 不启动任何 Electron 进程，由纯客户端（Wave 3 起直接覆盖纯 Rust `LocalCoreClient`）直连 `peer-native core --daemon` 跑通：`core.initialize` → `settings.get/update` → `llm.providers.add/list/test` → `llm.oauth.start`（验证 `oauth.prompt` 返回 `authorizeUrl` 并经本地 fixture 回调入 Vault）→ `classic.mcp.*` → `workspace.add` → `classic.skills.qoder_query` → `project.bot.create/submit_input/read_projection_v1` → `fs.read_dir`/`file.read`/`project.git.status` → `core.shutdown` | 全链路纯 JSON-RPC 2.0 100% 通过，直接证明任意非 Electron 外层壳无需一行业务逻辑即可完整驱动 Peer Agent。 |
| **G7 · `v0.1.0-rc.55` 签名真包全门禁与三端 L2 CI** | 遵循 [ADR 163](./163-single-logical-conversation-unified-sqlite-kernel-and-worker-mailbox.md) §9.2「本地先测、定版再 CI」、[ADR 164](./164-general-purpose-task-domain-single-presentation-and-chronological-timeline.md) §7.3 与 [发版流程](../../playbook/release-process.md)：Gate 1–5 零泄漏防线、macOS `codesign --verify --deep --strict` + P01 同包签名绑定实测（零 `BINDING_INVALID`）、隔离数据双主题视觉验收（确认退役入口已干净移除且 ADR 142 账单同步与 ADR 136 Qoder 技能市场完好） | 同树本地签名真包经主人实机明确拍板后，再跑 macOS / Linux / Windows MSVC 三端全量 L2 CI 并合流打 `v0.1.0-rc.55` 附注 Tag。 |

---

## §8 · 后续演进（`rc.56` 新壳平滑接入）

本 ADR 在 `v0.1.0-rc.55` 完成桌面薄壳化、100% 业务下沉、旧组件彻底退役与纯 Rust `LocalCoreClient` 交付后，`v0.1.0-rc.56` 起的新一代桌面原生壳接入彻底告别 Big-Bang 重写风险：

1. **零业务迁移成本接入**：
   - **GPUI / Tauri 原生壳**：直接作为 Rust crate 依赖 `LocalCoreClient`，零跨语言序列化损耗，仅需专注 Class A 原生壳能力与 Frost v2 界面表达。
   - **SwiftUI 原生壳（macOS）**：通过薄层 UniFFI 绑定直接消费 `LocalCoreClient`，自动获得全双工事件流、`core-daemon` 托管与无感版本移交、以及 P01 同包签名绑定；只需保持同构 `.app` 布局与 Team OU 签名身份，即可无缝承接既有 Keychain / Vault 信任链；ADR 142 Google AI Studio 账单同步可选用隔离 `WKWebView` 轻量复刻或沿用手动校准兜底。
2. **双壳共享单一数据根与灰度验证**：在 `rc.56` 过渡期内，薄壳化 Electron 与新原生壳消费同一 `peer-native` 二进制、同一 `matters.sqlite` v10 内核与同一 `~/.peer-agent` 用户数据根，支持零迁移并行灰度验证与平滑切换。
3. **三层终局拓扑成型**：与 [ADR 164](./164-general-purpose-task-domain-single-presentation-and-chronological-timeline.md) §7.2（Wave E2–E4 休眠宽限续租、`schema v11` 温和在线演进、`sibling.rs` 校验缓存）及 [ADR 155](./155-native-mobile-apps-shared-rust-client-core-and-zero-trust-multi-host-remote.md)（M4/M5 原生移动端）协同，最终固化清晰的「单一 `peer-native` Rust Core + 本地桌面全量 `LocalCoreClient` + 零信任远程移动 `peer-client-core`」三层架构。

---

## 修订记录

- **2026-12-18（Item #592，`e9876`）**：初版 Accepted。基于 `Peer-Agent @ 737372d1895fd9509f31c437732e55d144fcdab3` 全量只读法医清点，冻结桌面外层壳 Class A/B/C 三类边界铁律、通用无壳依赖 OAuth 协议与反向 `host.*` 瘦身、最大化减法退役清单（`password-vault`、Chrome Cookie `session-import`、旧 Gateway `remote-access:*`、Classic `goalPlans:*` 写路径及 5 个主进程遗留 TS 包）、P01 签名绑定兼容性与纯 Rust 全双工 `LocalCoreClient` 边界，并锁定以零字节 `v10/schema.sql` 改动在 `PeerAgent/rc-55-train` 按 4 个原子波次（Wave 1A / 1B / 2 / 3）收口并验收后统一发布 `v0.1.0-rc.55`。
