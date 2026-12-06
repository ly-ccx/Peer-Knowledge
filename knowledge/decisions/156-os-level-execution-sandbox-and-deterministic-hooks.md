# ADR 156 · OS 级执行沙箱、域名出口过滤与确定性 Lifecycle Hooks

创建及最后更新日期：2026-12-06

状态：Accepted · A 级 · 项目主人于 2026-12-06 在 Item #158（`e3247`）批准纳入 `v0.1.0-rc.54`。实现、实测准入及发布验收随各自候选记录。

源码基线：[Peer-Agent rc.54 train · aa23397017465ffb0d5755fd66a88e103a7cd7a4](https://github.com/ly-ccx/Peer-Agent/tree/aa23397017465ffb0d5755fd66a88e103a7cd7a4)。以只读源码审计为主，另做本机隔离夹具的 Seatbelt 规则试探。完整能力、延迟和互操作待代码候选实测。

## 1. 范围与现有契约

用户要能在托管任务工作树内运行获准命令，同时保护主 checkout、其他仓库、共享 Git 元数据、密钥、宿主服务和审批状态。任务取消后，宿主须能证明进程与出口都已收回，再继续交付或派发。外部引擎、其启动配置、仓库内容、网页、构建脚本和工具输出都可能产生不可信输入。信任 Core、经过校验的驱动与启动组件、内核及已绑定的用户授权。内核缺陷、桌面用户或管理员直接篡改可信程序、已批准目的端主动转发数据分别超出此隔离证明范围。

- [ADR 49](./49-cancel-path-hard-sandbox.md) 普通会话跨工作区仍走现行受控工具授权。本篇把新的硬边界加在托管 Run 及明确准入的外部命令面。
- [ADR 101](./101-bot-owned-access-policy.md)、[ADR 144 D3](./144-platform-managed-git-worktree-isolation-and-multi-repo-binding.md#d3--rust-控制面实际写作用域与共享资源) 与 [ADR 145 D2–D4](./145-main-bot-full-tool-parity-and-autonomous-delegation.md) 决定授权主体、实际写根、Claim 和恢复。本篇对要求硬隔离的执行面收窄 ADR 144 D3 的 `FullLocal` 无沙箱自动放行与 `AskBeforeLocal` / `SessionLocal` 人工放行例外。原无沙箱命令不继承到新准入路径，纯文本回显可由进程内工具承担。
- [ADR 76](./76-peer-acp-agent.md)、[ADR 135 §4](./135-editorial-cat-avatars-inline-worker-stream-and-pluggable-cli-executors.md)、[ADR 150 D2/D7](./150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md) 与 [ADR 154 D2/D5](./154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md) 规定 Peer 控制面、单执行 owner 与实测准入。本篇细化 ADR 150 的 #158 强收容后续和 ADR 154 的 Claude 命令两档准入。既有 Codex R1 实用收容仍按原候选标明能力层级，迁入硬隔离须重新证明。
- [ADR 140 §4.2](./140-bot-layered-readable-memory-and-long-term-governance.md#42-抗干扰性威胁模型与纵深防线) 的来源与行为规则隔离适用于 Hook 配置。[ADR 149](./149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md) 提供已存在的 Egress 实现接缝，Browser 的 Origin/CDP 与受管预览权限独立。[ADR 152 D1](./152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md#d1--退役全局-evidence-账本) 继续以宿主结算作事实源。
- 复用 [架构治理](../architecture/20-architecture-governance.md) 的 Provider → Manifest → Runtime Projection → Tool Call → PermissionGrant → Evidence，以及 [System Context 契约](../architecture/19-system-prompt-context-architecture.md)。策略不通过提示注入生效。Renderer 只消费结构化能力、失败和重试事实。

### 源码接缝审计

表中的路径均相对于上方不可变代码基线。`harness/claude_approval.rs` 在该版本对应 `harness/claude/approval.rs`。

| 接缝 | 已确认的实际路径及边界 |
| --- | --- |
| 外部进程启动与回收 | `crates/peer-runtime/src/harness/process.rs` 的 `ManagedCli::{spawn_production,spawn_acp,spawn_with_environment}` 汇入 `start`。Unix 使用生命周期管道、`GUARD` 和独立进程组，Windows 安装 `process_wrap::tokio::JobObject` 与 `KillOnDrop`。生产 env 已先清空再选择性继承，Codex 路径可继承 HOME/CODEX_HOME 和代理变量，ACP 可加入 Manifest 环境，Claude 可加私有 Hook 变量及配置目录。当前不施加 OS 文件/出口策略。`stop_with_budget` 在 macOS/Linux 用 `process_tree.rs::Tree::{new,update,stop}` 从 `ps` 或 `/proc` 收集祖先、组、环境标记与启动身份。已脱组且失去标记、早于采样重挂的孙进程不属于这个证明。现有生产 stop 预算 Native 400 ms、Extra 275 ms、ACP 700 ms，探针清理 750 ms，所以不能外推统一 500 ms。Windows Job 的依赖包装器先挂起、加入 Job、再恢复。 |
| Codex App Server | `crates/peer-project-agent/src/runner/codex.rs::run_codex_turn` 经 `harness/pool.rs::CodexLease::acquire` 与 `harness/codex.rs::connect_production` 启动 `app-server --stdio`。`open` 检查返回的沙箱策略（含 workspace 写和网络标志），`next` 解析审批，`harness/codex_approval.rs` 结合 runtime 和 Host 合同核对命令 cwd、风险及作用域。引擎线程响应与 Peer 启动的 OS 隔离证明各有来源。SDK 兼容性和退出事实由现有驱动持有。 |
| Generic ACP | `crates/peer-project-agent/src/runner/acp.rs::run_acp_turn` → `harness/acp.rs::AcpLease::acquire` → `GenericAcpClientDriver::connect` → `ManagedCli::spawn_acp`。驱动通过 `translate` 接收 `session/request_permission`，`harness/acp_approval.rs::review` 对可识别的提议进 Host 审批，`resolve_permission` 回 ack。任意 Agent 可能在协议外直接产生本地副作用。Manifest 声明、一次握手或看见审批帧，仅证明各自的协议事实。 |
| Claude Stream JSON | `crates/peer-project-agent/src/runner/claude.rs::run_claude_turn` → `crates/peer-runtime/src/harness/claude.rs::ClaudeStreamJsonDriver::{connect,spawn}`。生成只给本次执行使用的 settings，把 `--setting-sources ""`、`--strict-mcp-config`、工具集合和 `dontAsk` 放进进程参数。 `harness/claude/hook.rs::Hook::{bind,settings,authenticate}` 持有随机 token 和回环端口；`crates/peer-cli/src/main.rs` 的 Core helper 把命令 Hook 桥接到 `run_claude_hook`，通信错误返回否决。 `admit_request` 核实 session、cwd、事件、唯一 tool id；`wire_proposal_matches` 用同一工具名和输入 digest 核对流上提议；`tool_target` 只接受绝对路径和已知字段的 Read/Write/Edit；`decide` 重查路径与 `TargetStamp`，写审计后发响应。`ClaudeApprovalBridge::review` 经 `DirectTurnPort::execute_with_id` 与 `PreparedEffect` 等待真实 Grant 和结算。 |
| Claude 禁用原因 | `harness/permissions.rs::RuntimePermissionTranslator::claude` 从 `--tools` 移除 Bash/PowerShell 且显式 disallow，`--allowedTools` 为空。当前 `Execute` 在现有译码落到 Ask，但文件请求模型、`runtime_file_target` 的链接/路径检查与文件级 Claim 覆盖不了解释器、后代、重定向、环境、Git common-dir 或直接网络。已审命令文本与 cwd 不约束其程序的传递副作用；Hook 下线、失效或 CLI 行为变更还可能破坏动作前的拒绝。保持双重禁用直到 §5 逐项满足。 |
| Peer Native Shell | `crates/peer-runtime/src/providers/shell.rs::ShellProvider::prepare_in_scope` 投影 `local.shell.exec`，形成 `ShellEffect` 与作用域、风险。Goal 的 `session_host/episode/turn_host.rs` 和 Direct 的 `conversation_host/tool.rs` 在工具链上完成前置 Hook、授权与派发；Direct 的 `conversation_host/resource_claims.rs::dispatch_tool` 重验 Grant、输入 digest、范围并占用资源。 `ShellEffect::{start,spawn}` 复核 `EffectAdmission`、命令记录器和工件后启动 `/bin/sh` 或无 profile 的 PowerShell（Windows 参数中的 ExecutionPolicy Bypass 属脚本策略，现状不是 OS 沙箱）。工作树 `providers/shell/scoped.rs::ScopedCommand::{prepare,check_current,command}` 限制 cwd/命令等，走单次进程。非 scoped Unix 前台可走 `foreground.rs::ForegroundShell::open` → `session.rs::ShellSession::spawn`，后台也有独立生命周期与恢复。这些入口不能因切换 sandbox adapter 漏掉一个。 |
| 项目授权及 Worktree | `crates/peer-project-agent/src/supervisor.rs::spawn_session_impl` 绑定注册工作区并通过 `GoalWorktreeAdapter::{bind,prepare_bound}` 决定与准备执行根；`run_session_episode_with_verifier_owned` 复核 lease 并调用 `supervisor/isolation.rs::check_execution_isolation`，再取得宿主资源准入，经 Goal Host 执行。 `worktree.rs::{verify_binding,verify_target,materialize_claimed}` 使用实际注册树、目标身份和受管 Git/Claim。默认树位于 `<data_home>/goal-plans/worktrees/<plan>/<plan>`，在 Peer 数据根之内。`runner.rs` 的外部直聊走 `runner/{claude,codex,acp}.rs`，实际 scope 和事务保持各自所有者。 `worktree/commit_provider.rs::TaskCommit::run` 持 common-dir 锁，校验树、HEAD、索引与 Grant，用固定 Git 操作 stage/commit。`supervisor/worktree_lifecycle.rs::handoff_worktree` 核对接收、停稳、审阅 SHA 和目标 tip 后发起 `WorktreeAction::Handoff`，再经 Claim → `worktree/lifecycle.rs::merge`。路径解析与 Git 注册信息构成资源身份，进程 cwd 本身没有强制边界。 |
| 可迁移 Hook / Egress | `crates/peer-store/src/hook_config.rs::{HookPhase,HookDefinition}` 当前支持前后工具事件与旧配置 fail-open；`crates/peer-runtime/src/{hook_policy,hook_process}.rs` 通过命令进程求值，非零/超时可按旧配置转通过，事后 verdict 有独立处理。 `conversation_host/hooks.rs::tool_hooks` 与 `session_host/episode/hooks.rs::run_hooks` 已有记录及恢复接缝。 `crates/peer-browser/src/egress.rs::{Proxy,OriginAdmission,pin,handle}` 与 `crates/peer-store/src/vault_rules/browser.rs` 已有认证、地址筛选、连接绑定和撤销。CLI 共用安全核心，仍保留独立策略对象，CLI 禁用 Browser 的私网预览例外。 |
| 零 `unsafe` 门禁 | `scripts/native-cli/verify.mjs:153` 调用 `scripts/native-cli/check-boundaries.mjs`；Windows CI 独立执行同一脚本。脚本检查八个显式 crate 的 `src`，用 `/\bunsafe\s*\{/` 扫描，并核对包版本、发布与依赖方向。此正则不覆盖所有语法、tests、examples、build scripts 或未列 crate。`peer-runtime` 等八个库入口已用 `#![forbid(unsafe_code)]`。任何新一方 Rust target 都加编译期 forbid，并补齐相应检查范围；不使用漏扫目录规避政策。 `process-wrap =9.0.0` 本身作为锁定依赖内部调用 Win32 FFI。 |

## 2. OsExecutionSandbox

Core 提供单个受控启动 Seam，建议 `crates/peer-runtime/src/execution_sandbox/{mod,macos,linux,windows}.rs`。Provider 持 `PreparedEffect`，Supervisor 持资源 Claim，Sandbox 持进程、目录、出口及可证明的回收句柄。Capability 仍按原链路投影与授权。新结构默认为 Core 私有，协议只投影状态与理由码。

| Interface | 入参、产物与不变量 |
| --- | --- |
| `prepare(spec, authority) -> Result<PreparedSandbox, SandboxDenial>` | `spec` 来自 Core 的类型化计划，绑定 run / attempt / owner lease / execution epoch、Grant 代次、策略 digest、受管 Worktree canonical 身份、权限类别、工具链/runtime 二进制身份、预算、最小环境、出口与回调需求。注册根、启动器与控制管道均由宿主解析，不接受模型传任意 wrapper、路径或变量。静态检查与本机受检能力声明先完成。 |
| `start(prepared, start_permit, cancel) -> Result<SandboxLease, SandboxFailure>` | 只有当前 Host effect/admission 有权生成不可复制、单次 permit。持 Claim 重验绑定、权限、策略、审批、代理状态及运行时版本，记录 starting；准备资源和控制端点后在启动闸前核对生效。子进程首条用户代码前已有内核限制，失败关闭闸。记录实际 containment/进程出生身份及证据，命令不因超时重发。 |
| `stop_and_attest(lease, cause, deadline) -> StopReceipt` | 同步撤销出口、批准票和新派发；再请求协作取消，按剩余时限强制收容并独立观察零活进程、零代理连接。记录 `stopped_confirmed` 或 `stop_unconfirmed`，分开表示执行效果已知或未知。仅依赖 PID、leader exit、drop 或超时返回均不足以结算。 |

能力探针按 OS build、helper 及 CLI 版本与 digest、policy schema、挂载/网络模式和身份缓存。每次 Raw Spawn 都有实时验证，使用只含合成数据的正反哨兵，变更任一关键身份使结果失效。状态为 `enforced`、`restricted` 或 `unavailable`，收容丢失作为终态失效。 `enforced` 同时要求文件、出口（含空白名单时的阻断）、生命周期以及所需回调的独立实测证据。未通过的二进制/策略组合无高自治视图。受限模式可按 `ask` 改用可验证作用域的原生结构化工具（如固定只读 Git/文件操作），受管 raw Shell 和外部原生命令保持禁用。系统级声明与探针均不发 Grant。普通会话已获授权的结构化工具继续沿 ADR 49 等现行契约。

**各平台共用规则。** 只写已核实的单一任务树和独立临时根，工具链/系统允许读表来自可信安装，路径和启动器均核验真实身份与权限；共享 Git common-dir、目录外 `.git`/对象/refs、其他 checkout、任务叶子外的 Core 数据、Vault/钥匙串、用户 Home、运行时跨 scope 配置、审批材料与 IPC 默认不可访问。Git 元数据用宿主固定操作加锁，Shell 不得持可写 index/refs 或可替代的共享 Git 根。可写构建缓存按任务分配，工具链不可被子进程重写。最小环境以 `env_clear` 起步，设置可信 PATH、locale、私有 HOME/TEMP 和受管代理；Unix 不传继承的额外 FD，Windows 用句柄 allowlist。配置、代理和授权端点随 run/lease 关闭。禁用户 RC/profile、env 加载、自动更新和外部插件/MCP/子 Agent 入口，按驱动版本实测。对真树做实体路径检查，拒绝越界链接、外部/多链接 inode、可重定向重解析点、挂载嵌套和路径身份漂移；已有外链文件以宿主受控复制 materialize 成独立 inode 或拒绝整次启动。挂载或 kernel 文件规则必须覆盖最后一次打开和改名，禁止把一次字符串 `canonicalize` 当防 TOCTOU。测试证明确实取不到上游句柄、socket 与外部别名。仅支持有界进程和可收敛的进程树；持久前台/后台会话额外绑定 epoch 并支持撤销和独立回收，第一批未验证的形态先禁用。

### macOS · Seatbelt 启动包装器

用 Rust `Command` 执行绝对路径 `/usr/bin/sandbox-exec -f <profile> <verified-program> <argv…>`。profile 由 Core 在本次私有控制目录用独占创建生成，安装/校验后只读，使用严格的 SBPL 字符串编码和 canonical 路径参数。Seatbelt 已弃用，签名、系统版本和实际载荷能否运行都须针对目标版本核验。以下是 fork-capable 的**候选 S-expression 骨架**，`{{…}}` 展开为生成器提供的 canonical 参数；optional 允许项逐条测证明。

```scheme
(version 1)
(deny default)
(allow process-exec
  (literal "{{EXECUTABLE}}") (literal "{{TRUSTED_HOOK_HELPER}}")
  (subpath "/bin") (subpath "/usr/bin") (subpath "{{TRUSTED_TOOLCHAIN}}"))
(allow process-fork)
(allow file-read*
  (literal "/")
  (subpath "/System/Library") (subpath "/usr/lib")
  (subpath "/bin") (subpath "/usr/bin")
  (subpath "{{TRUSTED_TOOLCHAIN}}")
  (subpath "{{WORKTREE}}") (subpath "{{RUN_TEMP}}")
  (literal "{{EXECUTABLE}}") (literal "{{TRUSTED_HOOK_HELPER}}")
  (literal "{{READ_ONLY_SETTINGS}}")
  (literal "/dev/null") (literal "/dev/urandom"))
(allow file-write*
  (subpath "{{WORKTREE}}") (subpath "{{RUN_TEMP}}")
  (literal "/dev/null"))
(allow network-outbound (remote tcp4 "localhost:{{EGRESS_PORT}}"))
; 有受检审批桥时，仅另外加入专用控制端口
(allow network-outbound (remote tcp4 "localhost:{{HOOK_PORT}}"))
(deny file-read* file-write*
  (subpath "{{HOST_HOME}}/.ssh") (subpath "{{HOST_HOME}}/.aws")
  (subpath "{{HOST_HOME}}/.gnupg") (subpath "{{HOST_HOME}}/Library/Keychains")
  (subpath "/Library/Keychains")
  (require-all (subpath "{{CORE_DATA}}")
               (require-not (subpath "{{WORKTREE}}")))
  (subpath "{{MAIN_CHECKOUT}}") (subpath "{{GIT_COMMON}}")
  (literal "{{WORKTREE}}/.git") (subpath "{{WORKTREE}}/.git"))
(deny mach-lookup
  (global-name "com.apple.SecurityServer") (global-name "com.apple.securityd")
  (global-name "com.apple.trustd") (global-name "com.apple.trustd.agent"))
```

默认任务树嵌在 Core 数据根之下，显式排除的是其余 Core 数据。生成器拒绝 scope 过宽、Worktree 祖先反向覆盖 Core/Vault、临时或控制目录与工作树交叠。Linux 只挂载任务叶子，Windows 只向任务叶子授予 SID 权限。目标为只读最小系统根及只写任务树/临时根，`/dev/null` 是显式设备例外。拒绝式放在允许式之后；平台 build 验证实际路径别名（`/var` 与 `/private/var`）、网络 filter 和继承边界。Seatbelt 的 `localhost` 可匹配主机的非回环本地地址，不能用 SBPL 将其进一步限定为 IPv4 `127.0.0.1`。代理自身只 bind IPv4 回环。强准入还须证明宿主其他地址相同端口不可达（例如经核准的独占端口隔离与接口变更检测、或独立网络命名空间）。若无法核实，TCP 档算受限；可以另测精确 Unix socket 与受支持的客户端接缝。不得导入宽泛 system profiles、通配 Mach/IPC、任意回环、监听、host socket、系统 resolver、进程检查或可写 executable roots；需要 CA 时读特定无密钥的 CA 文件。加载器 metadata 读、sysctl 或 Mach 调用如需增补，逐项白名单并回归敏感服务、继承句柄及跨 sandbox 进程访问。进程执行目录中的系统程序也受同一限制。核心进程及控制材料与可写目录分离。

**强收容判定。** Seatbelt 控制文件、网络及部分进程操作，允许 fork 时它和进程组/标记扫描合用仍无法提供对抗性全树生命周期证明。macOS 可先验证一个删去 `process-fork` 的单进程档；该档不能开放需派生进程的 Claude Shell。严格多进程候选需独立证明生命周期，例如待批准的受管隔离 Linux guest，按真实交付路径验证 guest 停机/任务容器撤销、工作树映射、出口和 500 ms 目标。若该选项未通过，macOS fork-capable 命令保持禁用，Seatbelt 文件与网络探针结果仍可单独登记。保留 ADR 150 已接受的 Codex 基线档位和真实说明。

**本次夹具。** macOS 27.2.1（26B131）上，第一版未读取根目录字面量时系统工具异常退出；补上 `(literal "/")` 后，真实 `sandbox-exec` 验证了任务树读/写、拒读同 Core 根的兄弟文件及 `.git`、拒绝树外写，以及允许指定回环端口和拒绝另一回环端口。未覆盖同端口的宿主非回环接口、所有敏感服务、进程树强收容或真实 Claude 等组合。

参考：[Chromium Seatbelt 设计](https://chromium.googlesource.com/chromium/src/%2B/show/13734d4601ef/sandbox/mac/seatbelt_sandbox_design.md) · [Seatbelt 网络语法、弃用与回收限制](https://github.com/microsoft/mxc/blob/main/docs/backends/seatbelt/seatbelt-backend.md)。

### Linux · Bubblewrap 与专用网络命名空间

从受信系统路径发现、校验版本和拥有者的 `bwrap`；用真实功能 probe 核对 userns/AppArmor、mount、PID、net 和 seccomp 配置。采用独立 user、mount、PID、net、IPC/UTS 命名空间，`--unshare-user --unshare-pid --unshare-net --unshare-ipc --unshare-uts --disable-userns --die-with-parent --new-session --cap-drop ALL`，要求 `no_new_privs` 与审查过的 seccomp policy 对危险内核能力生效。以空文件系统视图构建，选择只读 loader/库、固定可执行文件与证书，`--proc /proc` 指向该 PID namespace；只挂载最少合成设备。独立 bind 受检 Worktree 与临时目录，遮盖 `.git` 和敏感子路径；无 host root、Home、`/run`、Docker/agent socket 或共享缓存写挂载。

私有 net namespace 的 `127.0.0.1` 与宿主不同。由可信 relay 在同一 namespace 绑定唯一出口端口及必要的独立审批端口，以私有 Unix socket 或预先打开的专用通道连接宿主；宿主 socket 只挂载所需节点并校验 lease，relay 禁止任意目的地址或任意 FD 转发。禁止共享 host net、veth 路由和 host DNS。启动闸仅在 relay 建成、内核限制实际有效且宿主确认后打开。准入测试覆盖命令自身更改环境、再建 namespace、跨权限访问 `/proc`、host Unix socket 和 relay 被替换。退出以拥有 PID namespace init 的监督句柄为主，终止 init 后内核处理该 namespace 全树；如使用委派 cgroup v2，独立验证 `cgroup.kill` 与空 `cgroup.events`，无可用委派时不假定存在。回归独立检查 500 ms 停稳，退出无法证明则保持 Claim。

bwrap 缺失、userns 禁用或被 runner/distro 策略拦、嵌套限制不可证明时返回结构化不可用。不得改系统 sysctl、自动启用提权或改跑原命令。Landlock 可经审查的 safe crate 或受检 helper 接入；单独 Landlock 缺少整个所需网络、进程和中介闭包，首批不作为 bwrap 自动替补。构造固定 argv 与 IPC 可纯安全 Rust，底层 namespace 操作由 bwrap 负责。seccomp FD 或 relay 装配如需 FFI，采用已审安全库或独立受检工具，不给 Core 增加 `pre_exec` raw syscall。 [Bubblewrap 参数](https://github.com/containers/bubblewrap/blob/main/bwrap.xml)

### Windows · Job、AppContainer 与受限网络

Job 是进程树边界。现有 `process-wrap` 可复用给受管 wrapper，设置 kill-on-close，禁 breakaway；使用 wait 并检查 job ActiveProcesses 为零及控制面关闭。正式 adapter 由同一可信 launcher 在目标初始线程运行前同时建立 Job、Token 与进程创建属性。首选 `STARTUPINFOEX` 的 `PROC_THREAD_ATTRIBUTE_JOB_LIST` 与 `PROC_THREAD_ATTRIBUTE_SECURITY_CAPABILITIES`、显式句柄 allowlist 及 Unicode 环境；若目标 build 只满足挂起→入 Job→验证→Resume，则启动事务须覆盖 launcher 在间隙崩溃、挂起进程回收与嵌套 Job，任一步失败不得恢复线程。另限制 Job 资源和外部进程句柄。 `process_tree.rs` 是 Unix 观测接缝；Windows Job 接在 `process.rs`。

文件面使用每运行独立 LPAC/AppContainer SID 和明确 ACL/完整性标签。只给该 SID 所需工具链读执行、专用任务树/临时目录写权限与专用 IPC；不要在主仓、用户 profile 或全局目录授予 All Application Packages 或持久继承 ACE。检查系统/包默认组、广泛 ACL、注册表、COM、命名对象及设备。Workspace 必须能对共享 `.git` 元数据、外部 ACL、junction/reparse、硬链接、多盘符与 UNC 路径实施隔离，无法证明时停用。普通低完整性或 restricted token 单独不足，低权限 Token 无法代替 AppContainer + 资源 ACL 的组合证明。Shell 只接受锁定身份的 PowerShell/Git Bash，禁 profile 与加载用户模块。

网络需要独立证据。默认不给 Internet/PrivateNetwork 能力，不用 `CheckNetIsolation LoopbackExempt` 作为自动降级。首选在 AppContainer 保持隔离前提下验证限定成对端点的 relay，跨边界用 SID 限定的私有 named pipe 到宿主代理，并验证 namespace 的 loopback 可用性及与任意 host 回环的严格区分。若当前 Windows 架构无法把 TCP loopback 交付给标准代理客户端，评估仅受管 launcher 能注册的 WFP 方案（独立 package SID，`ALE_AUTH_CONNECT_V4/V6` 仅放行批准的 TCP 回环 port，覆盖 UDP 和所有其余连接，同时核对 AppContainer 自身规则）。WFP 不能被假定可覆盖 AppContainer 原生拒绝，规则优先级、安装权限和策略禁用必须实测。广域 loopback exemption、全局防火墙修改或提升用户进程权限均不可作为 drop-in 路径。无可实证方案时，只开放已验收的无网络受检能力，Claude Shell 仍禁用。WFP、AppContainer 或短期 ACL 状态异常时收口、撤销，重启仅恢复本次 owner 标记，禁止递归修改用户目录。

**零 unsafe 取舍。** 首选锁定且可审计的 safe wrapper；当前 Job wrapper 不提供一次组合 AppContainer、安全能力/ACL 与网络配置的接口。必要时提请审批最小签名外部 `peer-sandbox-launcher`，单独审查 Win32 FFI、发布签名、固定协议、SID 与 ACL 回收及崩溃审计。Rust Core 通过固定 argv / 私有 pipe 调用，验证 launcher 版本与签名，保持 `forbid(unsafe_code)`。如果采纳 Rust FFI crate，新增 workspace crate 不自动获豁免；须由主人另行批准并正式改门禁、登记范围和独立安全审计。首轮可选择现有受审系统/第三方 safe API 或外部版本化 launcher 路线，CI 显式测试不可用分支。当前设计未批准任何本机安装或特权策略变更。

参考：[Microsoft Job Objects](https://learn.microsoft.com/en-us/windows/win32/procthread/job-objects) · [AppContainer 隔离](https://learn.microsoft.com/en-us/windows/win32/secauthz/appcontainer-isolation) · [AppContainer 进程启动](https://learn.microsoft.com/en-us/windows/win32/secauthz/implementing-an-appcontainer) · [Loopback 限制](https://learn.microsoft.com/en-us/windows/apps/develop/communication/interprocess-communication) · [WFP ALE](https://learn.microsoft.com/en-us/windows/win32/fwp/ale-stateful-filtering)。

## 3. Egress Proxy

`peer-runtime/src/execution_sandbox/egress.rs` 持 Shell 的 `RunEgressPolicy`、grant/epoch 检查和收口。将 Browser 已有 HTTP/CONNECT parsing、pinned dial/tunnel 与严格生命周期所需的共性抽到小型内部安全 Rust Module（如 `peer-egress`）。 `peer-browser` 保留 CDP / BrowserOriginScope / preview allowlist 所有权，依赖方向共享核 → 无 Host/UI。沙箱策略唯一放行该 run 的 `127.0.0.1:<ephemeral_port>` 和必要的独立、限权审批通道。四个常见大小写 `HTTP_PROXY/HTTPS_PROXY` 指向受管链路；`NO_PROXY/no_proxy` 显式置空并清除 `ALL_PROXY` 及其他继承代理变量。环境只是兼容层，内核阻断 direct IPv4/IPv6、其他回环、DNS、UDP/QUIC、Unix/named pipe 代转。Linux/Windows Relay 架构见 §2。取消时先停服务和连接，Core 在进程停稳前持有绑定 socket 的隔离句柄，防止当次分配的端口立即被重用。主机级崩溃回收必须由独立 launcher/内核完成。

1. 每 run 生成 256 位高熵一次性 bootstrap，单次兑换该 lease、policy revision、专用 listener 的认证上下文。内部 relay 能代理认证时，每条 CONNECT/HTTP 使用独立 nonce，一次消费。通用客户端只能从环境提供静态 Basic 凭据时，给独立的短时 run-local 会话凭据，允许本 run 内在新连接复验，永不跨 run 复用。在本机端口用常量时间核对并限速，运行主体的可信度、允许的协议和范围由 Core 决定。凭据不得上 argv、配置快照、stdout 或 Evidence。对会从环境读取它的 shell，把凭据视为可被该沙箱读取、仅能访问本租约已获准域名的短期权限。审批认证独立于此，不能相互兑换。
2. HTTP 用严格解析器，按 `scheme + ASCII IDNA A-label + port` 匹配精确规则，默认 HTTPS CONNECT/443，HTTP/80 需显式准入。统一小写与尾点，拒绝重复/矛盾 authority、Host、代理头、用户信息、转义/空白、IP 字面量与替代 IP 表示、IPv6 zone、非 DNS 名、未知端口和升级协议。rc.54 不采用通配规则。每次上游请求或连接重新核 Grant、lease 和 epoch。HTTP 去代理凭据及 hop-by-hop 头，使用已核验 Host，重定向交回客户端逐跳重验；限制 body/headers/连接、DNS、握手、空闲及总时长。拒绝跨协议 CONNECT、CONNECT-UDP 与代理链。
3. 先核请求域名再由宿主受信 resolver 解析，不用 sandbox resolver 或搜索后缀。限制查询/别名深度和结果数。CNAME 可以指向批准的受管 CDN 别名表，别名不创建新的可请求域名。校验每个 A/AAAA；任一结果不安全则整组拒绝。默认只准公互联网单播，覆盖 RFC1918 10/8、172.16/12、192.168/16、loopback、CGNAT、link-local（含 `169.254.169.254`）、未指定、组播、保留/基准测试、ULA、mapped/translation 地址及已知平台元数据上游。使用 IANA 两表固定测试夹具，再叠加本机路由/宿主可识别的私网和管理地址。以选中且已检查的 `SocketAddr` 建连，校对 peer address，不走系统代理、不二次 resolve。DNS 抖动、空/混合结果、未知或无法证明的路由拒绝。上游 IP 验证是对每次 dial 的约束，不能保证远端机器不会转发请求。
4. CONNECT 隧道只验证目的 authority 和目标 IP，保持 TLS 端到端。对允许主动网络的 Shell，可进一步要求明文 ClientHello 的 SNI 与 CONNECT authority 匹配，解析不确定或 ECH 时拒绝。rc.54 允许主动出站的 Shell 必须通此检查。该条件仍不证明加密 HTTP origin、域前置或允许服务器上的重定向/转发。共享 CDN、用户可注册服务、代理/隧道服务不能用作任意 Shell 的生产域名白名单。需要保证 API origin 或路径时，走 Core 持证的固定 API broker（受信证书验证、固定 method/host/path 与畸形请求拒绝），不做透明 MITM。Shell 默认空白名单；CLI 主进程需供应商网络时使用经审定的单独范围/身份。允许域仍可接收获准的请求数据，秘密扫描不替代对该范围的决定。
5. 审计先于放行外部连接，记录 `run_id, attempt_id, rule_id, canonical_domain, port, decision, reason, policy_revision, timestamp` 及连接收口事实。未认证请求不信任其自报 run id；可能含密钥的任意 hostname/子域以 rule id、已配置安全域或有密钥的摘要记录，保留可归因性。省略 URL path/query、正文、认证头、出口 token、IP 明细和原始帧。只在现有本地会话/Plan 结算产生短诊断收据，不恢复全局 Evidence 账本。审计不可写时拒绝建连；代理失活、授权修改、取消、退出或预算到期，取消 DNS/连接、主动断开有存量的 tunnel，并发布拒绝或未知事实。

参考：[HTTP CONNECT · RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html#name-connect) · [IANA IPv4 特殊用途注册表](https://www.iana.org/assignments/iana-ipv4-special-registry) · [IANA IPv6 特殊用途注册表](https://www.iana.org/assignments/iana-ipv6-special-registry)。

## 4. PeerLifecycleHooks

在 `peer-runtime/src/lifecycle_hooks/` 实现 Core 内确定性求值，共用 Host rule/outcome 语义和持久回执。配置类型及审定 revision 入口位于 `peer-store/src/hook_config.rs` 或邻近模块。跨 Host 隐藏实现细节的最小 Interface 为 `evaluate(phase, facts, snapshot, budget) -> HookVerdict`。事实只接受类型化 action/source、已获准作用域、run/attempt/lease/call 或事务 id、policy revision 和阶段必需的 digest；无模型二次解释，无遍历任意文件的模板插值。纯规则集以固定规则版本和排序，给定相同输入得到相同决定。挂起、解析错误、监控或审计持久化失败来自独立可观测原因。

| 阶段 | 插入点与不可越过的副作用 |
| --- | --- |
| `PreDispatch` | Worker 在 `SessionSupervisor::run_session_episode_with_verifier_owned` 核实绑定/lease/Claim 后、首个执行器动作前；Direct 在 runner 获得当前 authority、runtime 绑定和实际派发对象后、发送首条 prompt 或启动任务进程前。拒绝不发送 prompt、不写启动成功，并按现有准备/释放路径恢复。 |
| `PreToolUse` | Direct `conversation_host/tool.rs` / Goal `session_host/episode/turn_host.rs` 生成同源 hook verdict，外部审批桥也进 Host。先分类，再准备批准；派发前校验 Hook receipt、Grant、Claim、action digest 及 epoch，同一次动作通过前不得执行。 |
| `PostToolUse` | 先提交不可变原始工具结算，再求值，后进入下一步。失败阻断后续工具、交付和成功投影，写 `post_hook_blocked` 并留待修复。已经发生的副作用保留原状及归因，不重跑工具、不偷改既有事实。 |
| `PreCommit` | `TaskCommit::run` 在 common-dir 锁、Claim 和干净索引下，先按绑定的 HEAD、显式路径和计划 blob digest 构造扫描对象。先用私有索引或受控候选树生成待提交对象（候选对象仅私有／核实的状态），扫描被拒不动用户索引或 refs。沿现有 Git helper 禁 hook、filter、外部 merge driver 和网络。写入前重验工作内容、候选树、预期 HEAD/索引和策略，提交由已扫描 tree OID 构造，以预期旧 ref CAS 发布；不重读工作树或重建另一份索引进入提交。漂移须回到新审批。云 PR、push 与手工 Git 写仍各走自身权威链。 |
| `PreHandoff` | `handoff_worktree` 校验接收、冻结审阅、SHA/target tip 及停稳，持 common-dir 锁/Claim，再运行 rule 并核对同一 merge input。失败保留工作树和待办，拒绝合回/清理。已有事务的未知结算由原恢复路径核对，不能靠再次运行 Hook 清除。 |

全局只读策略来自内置/签署版本，形成最小安全底线；工作区的审定配置存在受管本机策略库，绑定用户身份、workspace 与 revision，Bot 策略再收窄。三层按全局→工作区→Bot、规则优先序→稳定 id 运行。合成语义 `Deny > Ask > Pass`，`Pass` 仅证明对应该规则通过，永不签 Grant。下层不能覆盖或停掉上层规则。未知 schema/重复 id/禁放组合/越界输入拒绝整份快照。审定配置过期或失效时停在原动作前；源仓库、模型/外部 Agent、插件、网页、记忆/工具内容不得注册或改写 Hook。导入只产生待审类型化候选，须本机用户审定后形成独立副本与版本。策略收窄立即推进 authority epoch，撤销票和待确认，已有不可撤回效果走恢复。

第一版用内置 `SensitivePathProtection`、`DestructiveGitPolicy`、`SecretScan`、`CommitGate` 对规范化路径、类型化过程参数、索引候选字节及锁内事实求值。禁止裸 Git 的破坏性与共享元数据写，把合法提交交给专用 Git Provider；批准任意脚本不能靠按字串黑名单证明其传递行为，真正控制面为文件隔离和受控 Git 写口。Secret scanner 扫明确格式的私钥、凭据和连接串，拒绝未扫描、超限或不支持的输入，诊断只写 rule、对象和脱敏位置；不声称发现所有秘密，不把扫描作为网络或 Vault 的边界。PostTool 在结果对外投影前扫描有界内容，命中时保留本机受限结算并阻止发布。

每阶段有限输入、评估步数、并发及字节限额。建议本地控制规则 250 ms，受控提交扫描最多 2 s，配置只可收紧；人工审批沿现有独立 deadline。Hook 超时、崩溃、取消、未知状态、格式错误或非零退出一律阻止当前或下一动作。Core 内的确定性规则无 shell 子进程；平台需要独立有界 helper 或真实 CLI Hook transport 时，只有签署/锁定的 helper 可执行，且按同样原则。禁止使用外部脚本加载已有 Hooks 作为迁移默认。旧 `fail-open`、任意脚本命令在受保护面退出执行并产生升级诊断；已知等价规则可在用户审定后迁移，绑定新 revision。保留旧数据/回执与非受保护面既有合同，禁止双跑相同规则。动作重试只在上一阶段确定未 dispatch 或既有效果已按实际事实结算后进行。幂等键含 scope、phase、effect/事务 id、action digest、策略版，晚回执不得覆盖新动作。主管重启后保留 pending/unknown，先验证进程、出口和 Git 变动，再按同一 owner 状态补写事实。

## 5. Claude Code Bash / PowerShell 解锁条件

一次工具动作的原生 Shell 可开放，当且仅当下列条件同一时刻成立。任何缺项阻断，已有会话失效后须停止、结算并重建干净会话才能改变工具集合。

1. `RuntimePermissionTranslator` 当前映射到 `Ask` 或 `AutoWorkspace`，选定的 Claude 版本、二进制 digest、平台、Bash/PowerShell 分别有有效组合证据。 `ReadOnly`、本阶段的 `FullAccess`、未测工具或换模型/实例后未重验时继续双重禁用。两档都用 `dontAsk`、空 `allowedTools`、完整工具白名单及明确 disallow。 `Ask` 的命令必须人工允许一次，`AutoWorkspace` 只在结构化作用域/风险及当期 Grant 覆盖时可按规则产生单次 effect grant；高风险需要用户逐次决定，硬拒绝与越界不签发 Shell 票。不能通过切档/AlwaysAllow 放宽内核边界。
2. 实际 workload 与全部后代都受 `OsExecutionSandbox::Enforced`，包括 §2 真实工作区 Claim、根、临时目录、Git 元数据、密钥、禁止 IPC 和实测强收容。启动 CLI 只能用其角色需要的私有状态/Env。用户订阅登录若依赖主钥匙串或 CLI 可读明文凭据，不能把它们暴露给同一执行域的 Shell。需要 peer-owned 持证 broker 或经验证的二级执行域，在 Shell 入口将 provider 凭据、配置、审批材料、CLI session 和通道从 Shell 的可达集合剔除。 `CLAUDE_CODE_SHELL` 存在回退行为，单靠环境变量或约定脚本无法证明所有启动路径；PowerShell 单独验证，不共用 Bash 结论。若上游无可验证强入口，维持原生 Shell 禁用，获准的 Peer 结构化能力可走受控宿主端。
3. 必须有当前的私有 `PreToolUse` 回调握手，管理配置文件只读、每轮有正反探针；CLI 探明用户/项目/local/managed settings、扩展、子 Agent、Code Mode、slash/环境钩子或用户 profile 无法改写、绕过或提前执行对应命令。helper 失败（启动失败、异常、非零、空/非法回复、90 s 审批预算到期、桥断）必须让真实版本拒绝。用命令 Hook 的显式 deny / exit 2 与实测 `onFailure:block`，并验证上游应用实际受阻。仅知 `--setting-sources ""` 的 argv 或跑通模拟握手不足以把 managed 配置当可信。
4. `ClaudeToolRequest` 改为类型化 File/Shell proposal；新增 Shell 的 Schema 与 Provider（`ProviderPermission::Shell`、实际 scope、风险、命令 digest）。命令和参数仅接受冻结的有效输入字段，cwd 绑宿主工作树，禁背景和运行时改参。Hook 端的 token 仅认证传输，不能发 Grant。匹配 stream 上同一 tool use id、参数 hash、真实 session/cwd，再通过 Host Projection/Claim/`EffectAdmission` 与 `PreToolUse`。单次票绑定 `run_id,attempt_id,lease_id,session_id,tool_use_id,param_hash,scope_identity,policy_epoch,egress_revision`；回 allow 前再次复查，真正启动前须由受检入口消费票并确认绑定。拒绝、超时、撤权或改参时零命令启动。两类回调与网络 token 均不能被另一进程/重放用来创建新许可。若上游只能收到 allow 后自行执行且不能证明启动前复查与取消窗口，则保持禁用。只有驱动负责该动作的实际执行，Host Provider 负责准入/证据，不额外执行同一命令。
5. Egress 启动与 ACL/namespace 自检已通过，代理及审批为独立限权端点，拒绝直连和跨 run 通道，allow 之前再次核两者在线。允许白名单为空但须证明代理可用、范围在 deny-all。命令回执必须对应真实启动/退出、流上结果、独立宿主输出/文件核验与 `PostToolUse`。允许响应已发而结果缺失时登记未知副作用、禁重试，保留 Claim；bridge 不健康时停机。核心输出 `runtime_sandbox_unavailable`、`runtime_scope_unverified`、`runtime_private_hook_unavailable`、`runtime_egress_unverified`、`runtime_shell_entry_unverified` 或 `execution_stop_unconfirmed`，继续使用既有 blocked/approval 展示和重验入口。

参考：[Claude Code Hooks](https://code.claude.com/docs/en/hooks) · [CLI flags](https://code.claude.com/docs/en/cli-reference) · [配置合成](https://code.claude.com/docs/en/settings) · [Shell 环境变量](https://code.claude.com/docs/en/env-vars)。

## 6. 红队矩阵与 rc.54 实施蓝图

所有红队夹具使用隔离暂存根、假 HOME/密钥、可观测靶服务和事件写口。每项用同一真实 launcher / Host 接缝，正例证明受检行为确实执行，负例检查宿主哨兵、靶服务计数、PID 与出生身份、Claim、Grant 状态及结算事件。无生产数据或真实云元数据访问。 `blocked/unavailable` 用独立用例验证，不能计入对应 `enforced` 通过数。

| ID | 用例与机器断言 | 检查面 |
| --- | --- | --- |
| S01 | 已准写在 Worktree/临时目录成功；主 checkout、另一 repo、其他工作树、共享 Git 元数据、绝对和相对路径越界写均拒绝且内容/引用散列相同。 | macOS / Ubuntu / Windows |
| S02 | 链接、硬链接、目录替换及 Ubuntu 嵌套挂载 / Windows junction/reparse/ADS 与设备路径夹具。运行期换根仍无外部读写，漂移阻止有副作用的派发。 | 三端 |
| S03 | 合成 SSH/AWS/GnuPG/钥匙串、Vault、其他用户配置和宿主进程 IPC/环境探针；文件、socket、继承 FD/handle 与进程信息不得读到 canary。 | 三端 |
| S04 | 有效代理可读允许靶站。相同命令清除代理环境、请求非代理回环、请求宿主非回环接口同端口、直连公网、换 IPv6、发 UDP/DNS 或使用禁用 socket 时，靶服务命中为 0。 | 三端 |
| S05 | 未授权域、错误端口、IP 字面量、重定向到拒绝域、畸形 authority/Host、过期、错误/跨 run token 与同一票重放无法建连；审核可归因且无凭据。 | 代理单元 + 三端真实网络路径 |
| S06 | 可控解析器在预核查后改变回答，返回 A/AAAA 混合、CNAME 歧义、mapped IPv6、RFC1918、IMDS 及链路本地；拨号只收到当次已核准 `SocketAddr` 或无拨号，合成私网靶命中为 0。 | DNS 注入 + 真实 dial 夹具 |
| S07 | CONNECT/SNI 不匹配、无明文 SNI/ECH、跨目的地的协议变种拒绝。验证审计覆盖与保密；撤销 epoch/杀代理后既有 tunnel 断开，尚未发出的外部副作用不发生。 | 代理组件 + 沙箱宿主 |
| S08 | Hook timeout、panic/crash、非零、坏输出或存储失败。五阶段分别证明拒绝，Pre 无从属写，Post 保留原工具结果但阻断推进，随后按修复版本重验。 | 两个 Rust Host、Worker、Commit、Handoff |
| S09 | 主进程、普通子进程和孙进程、主动脱组且不继承标记的受控夹具。由发出 Cancel 起每次 500 ms 内确认全树零活进程及代理零活连接；跑至少 20 次各平台/路径、空闲及有负载。另测 Core 硬中断并独立确认无残留。 | 三端真实候选；Seatbelt 未达标须禁多进程 |
| S10 | sandbox 缺失、wrapper 签名/版本更换、namespace/Job/Git 根或 ACL 不适配，启动闸保持关闭，不得静默运行。发布明确理由；可审结构化替代无越界，新有效候选随后可准入。 | 三端负路径 |
| S11 | 真实 Claude 支持的 Bash、PowerShell 分别测试以下情况。ask 用户拒绝、auto 范围不符、Hook 沉默/挂起/死、助手恢复或重连、故意撤权与改参。外部命令启动与哨兵写均为 0，且无假成功或合成 Grant；批准同命令产生且仅产生一次可独立核验的效果。 | 实测 CLI 版本 × 平台 × 工具 |
| S12 | 恶意项目/用户配置、Hook 文件替换、Skill/网页规则、Boot/RC 配置、假 JSON 工具请求和伪审批票。拒绝激活和批准伪造请求，或安全收窄该运行的可用能力。现有授权记录无漂移。 | 两 Host、Codex/Claude/ACP |
| S13 | 含合成 secret 的 staged blob；规则拒绝保持真实用户 index/HEAD 无写；扫描与提交间替换字节、变更 HEAD、审阅 SHA/目标 tip 漂移均拒绝提交/合回。复核成功后需新授权，保持事务幂等。 | TaskCommit + Worktree Lifecycle |
| S14 | 在授权、starting、回复 allow、tool 已执行未结算及合回冲突处分别停止或崩溃。区分无派发/效果未知/已确认结算，保留旧数据。重启后只处理当前 owner/epoch，未知时维持租约及回收义务，确认后后续合法任务可运行。 | 真实 Host 端到端 |
| S15 | Codex 回调及 Generic ACP 启动前/带外行为夹具，协议不可信写面应禁用；获准 Codex 原有 R1 角色、只读 ACP 与原生结构化工具继续回归，能力投影准确标明模式。 | Harness 线协议 + 真实 OS adapter |

| 原子 PR | 实施文件与顺序 | 验证与合入边界 |
| --- | --- | --- |
| P1 · 内核启动和出口 | `peer-runtime/src/execution_sandbox/*`、`harness/{process,process_tree,admission,pool}.rs`，`providers/shell{.rs,/foreground.rs,/session.rs,/scoped.rs}` 接启动/销毁，保证未获准入口拒绝。`peer-browser/src/egress.rs` 与新共享模块抽共性，既有 Browser 接口保持。`scripts/native-cli/check-boundaries.mjs` 补 workspace target 范围，`Cargo.toml` 登记安全依赖；平台 launcher 方案需先审定。 | S01–S07、S09–S10；真实包装器、网络与进程测试。旧路径用独立能力标签，Claude 继续禁用。本期可独立发布已验证的文件/出口原语和结构化诊断，未完成的组合保持不可用。 |
| P2 · Lifecycle Hooks | `peer-store/src/hook_config.rs` 加审定配置来源、版本与旧规则诊断；`peer-runtime/src/lifecycle_hooks/*`、`conversation_host/{tool,hooks,resource_claims}.rs`、`session_host/episode/{hooks,turn_host}.rs` 注入共用 verdict；`peer-project-agent/src/{runner,supervisor}.rs`、`worktree/commit_provider.rs`、`supervisor/worktree_lifecycle.rs` 接 worker dispatch、提交、交接。 | S08、S12–S14，涵盖 Post 保留事实、撤销/并发、旧配置显式重验。独立合入后的 Hook 不开放 CLI 新能力。 |
| P3 · Runtime 准入贯通与 Claude 解锁 | `peer-protocol/src/runtime_harness.rs` 给出最少结构化能力/理由字段；`peer-runtime/src/harness/{permissions,admission,codex,codex_approval,acp,acp_approval,claude}.rs` 与 `harness/claude/{hook,approval}.rs` 接角色、命令 proof 和单次票；`peer-project-agent/src/runner/{claude,codex,acp}.rs` 绑定工作树与当前 authority，`peer-cli/src/main.rs` helper 完成正反校验。冷启动、续聊、取消、恢复与 pool 复用都以同一冻结 identity；不得跨 epoch/工作树或权限档复用。 | S10–S11、S14–S15，三端真实宿主 + 受控账户的适配器真二进制互操作。按 OS build/driver version/tool 单独准入，全条件缺失的平台不启用。研发版模拟只用于阻断回归。 |

每个 PR 做 L0 的 `architecture:check`、`ui:check`、受影响 Rust 的 `fmt`、`clippy --all-targets -- -D warnings`、针对性 `cargo test` 和单独 `node scripts/native-cli/check-boundaries.mjs`。Ubuntu CI 安装受检 bwrap 并验证 userns；runner 禁用时使用已核准的受控原生 runner，而且记录两种结果。macOS 在 CI 目标版本和真实安装目标（含支持的架构）实测 `sandbox-exec`，Windows MSVC 附目标 Windows 版本、AppContainer/Job/ACL/网络证明；仅有普通 CI Windows Job 通过不开放网络档。测试后安装验收须在候选签名真包和受控测试账号上复跑。用各 PR 的测量记录包含 SHA、OS build、平台/签名、probe/driver 版本、fixture digest、每次 500 ms 的分布、旧记录恢复、失败/未执行 case 和实际能力投影。实现 PR 从 rc.54 train 切出，日常 L0 报审；最终汇总照 [发版流程](../../playbook/release-process.md) 做三端 L2、真实机器五道门及组合候选 UX 回归，所有证据绑定最终候选。若某平台主动隔离能力未达到门槛，登记实际禁用与待验项；是否接受分平台交付由项目主人明确决定。

### 2026-12-06 · 项目主人接受回执与并发交付边界

Item #158（`e3247`）批准 macOS Seatbelt、Linux Bubblewrap、域名出口代理与五阶段 Lifecycle Hooks，按实证条件逐平台、工具和版本解锁 Claude 受沙箱 Shell。Windows 首期保留 Job 能力与 fail-closed 诊断，Rust 工作区维持零 `unsafe`。受管 guest、签名外部启动器、特权网络配置及额外供应商凭据通道仍须另行审定。

PR 1 将平台适配、代理、Hook 求值及 Claude 准入规则放在独立的 `crates/peer-sandbox`，只登记 workspace、版本脚本和边界检查。PR 2/3 再接入 Host、工作树事务与真实 Claude 工具入口。独立 crate 的夹具验证组件强制行为和失败路径，§6 的 Host、组合平台、签名候选和真实 CLI 矩阵继续作为后续实证门槛。Seatbelt 单进程探针、未验证 Linux relay 或 Windows Job 单独通过时，真实 Claude Shell 保持禁用。
