# CLI First-Class Release（CLI 与 Desktop 同仓一等发布）

创建时间: 2026-07-20
最后更新: 2026-11-16（对齐 [ADR 129](129-native-rust-cli-and-ratatui.md) 原生 Rust CLI 与 [ADR 133](133-unified-rust-core-and-dual-host-architecture.md) 统一 Rust Core 终局，保持同仓、同 `VERSION` 与零 Desktop 依赖不变；2026-11-15 补充重号消歧及 macOS 签名/公证；2026-11-06 [ADR 108-cli](108-cli-basic-shell-commands.md) 收窄「CLI 自动更新可缓做」）

> [!NOTE] 2026-11-16 技术终局对齐（[ADR 129](129-native-rust-cli-and-ratatui.md) / [ADR 133](133-unified-rust-core-and-dual-host-architecture.md)）
> CLI 构建产物终态迁由 Cargo 原生产出 `peer` 与 `peer-credential-helper`（原 `apps/tui` / `@peer-agent/tui` 构建面为迁移历史），版本门禁同步覆盖 Cargo workspace 与共享协议包；**同仓、同根 `VERSION`、同 tag 双宿主发布、`@peer-agent/cli` 安装面及“无需先装 Desktop”硬约束保持不变**。

> [!NOTE] 重号消歧
> 历史并发编写导致编号 `48` 同时对应 [48-cli-first-class-release.md](48-cli-first-class-release.md)（本篇，CLI 与 Desktop 同仓一等发布）与 [48-provider-model-options.md](48-provider-model-options.md)（渠道无关的模型选项与渠道投影）。外部引用 `ADR 48` 时必须附带完整文件名以免混指。

> 2026-11-14 原生迁移修订（评审稿原编号 116）：共享算法、资源、契约及 conformance 见 [ADR 131](131-native-cli-contract-storage-and-recovery.md)。仅替换 ADR 129 §3 指定的语言和直接共享实现，权限、Evidence、上下文准入与数据真源保持原边界。实现与发布验收另记。

## Status

**Accepted（阶段一 + npm 安装面已落地）**。

以下为 `peer_agent` 阶段一历史记录（示例版本 `0.0.1-beta.41`），构建入口以后续 Cargo 决策为准：

| 包 / 路径 | npm name | private | 角色 |
|-----------|----------|---------|------|
| `apps/tui` | `@peer-agent/tui` | **true** | CLI/TUI **构建面**：`pnpm --filter @peer-agent/tui build` → `dist/peer` + helper |
| `packages/npm-cli` | `@peer-agent/cli` | **false**（公开） | CLI **安装面**：`npm install -g @peer-agent/cli` → `peer` shim，postinstall 拉 GitHub Release 二进制 |

硬约束（与 `knowledge/architecture/22-tui-desktop-shared-runtime-and-host-governance.md` 一致）：

> 用户可**仅**安装 CLI，**完全不依赖 Desktop 客户端**是否安装。  
> monorepo 源码可暂时共享 Desktop Main 切片（构建时嵌入），**运行时/发布物不得要求 Electron App**。

本地/CI 已具备：

- 版本门禁：`check-version` / `stamp-version` 含 `apps/tui/package.json` 与 `packages/npm-cli/package.json`
- `peer --version` / `-v`（构建注入 `PEER_CLI_*`）
- GitHub Release：`build-cli` 产出平台归档（`peer` + `peer-credential-helper` 同目录）
- npm：`release.yml` 的 `publish-npm` 发布 `@peer-agent/cli`（依赖 Release 资产就绪；`NPM_TOKEN` 未设则跳过 npm，不阻断 GitHub Release）

## Context

阶段一落地时，Peer Agent 在 monorepo 中同时存在：

- Desktop：`apps/desktop`（`@peer-agent/desktop`）
- CLI/TUI 源码与构建：`apps/tui`（`@peer-agent/tui`，`private: true`）
- CLI 公开 npm 包装：`packages/npm-cli`（`@peer-agent/cli`）

二者（Desktop / CLI）共享 Runtime、会话存储与 `~/.peer-agent` 设置，**运行时不互相依赖**。

**早期阶段一之前**：正式发版几乎只产出 Desktop（版本门禁不含 TUI、无 `build-cli`、无稳定 `peer --version`）。

**阶段一落地后**：同 tag 挂 CLI 归档 + Desktop 安装包；`peer --version` 可用。

**当前（2026-07）**：在阶段一之上增加 **npm 全局安装通道**，用户可：

```bash
npm install -g @peer-agent/cli
peer
```

无需安装或启动 Desktop。包装包从 GitHub Release 下载与 `build-cli` 对齐的平台二进制，而不是把 Electron 打进 npm。

对标 OpenCode：单仓；同一 Release 同时挂 CLI 平台归档与 Desktop 安装包；安装通道可另建，源码不拆仓。

## Decision

1. **保持 monorepo**，不拆 CLI / Desktop 为两个 Git 仓库。  
2. **CLI 与 Desktop 同为产品一等入口**：同 git tag、同根 `VERSION` 发版；**安装彼此独立**。  
3. **数据继续共享** `~/.peer-agent`（会话、设置、凭证）；不为 CLI 单独数据根。  
4. **命名拆分（必须牢记）**：  
   - **构建面** Cargo workspace：CI/本地构建 `peer` 可执行文件与 helper。
   - **安装包** `@peer-agent/cli`：npm 公开包，`bin.peer` → 下载/启动预构建二进制。  
5. **交付物分两层**：  
   - **Release 归档**（阶段一核心）：如 `peer-darwin-arm64.tar.gz`，内含 `peer` + `peer-credential-helper` 同目录。  
   - **npm 包装**（已落地）：`@peer-agent/cli` 不把巨型二进制塞进 npm tarball，而在 install 时拉取对应 Release 资产。  
6. **版本门禁**：根 `VERSION` 对齐 Cargo workspace、共享协议、`packages/npm-cli` 与 Desktop 等受管产物。
7. **CLI 版本查询**：`peer --version` / `-v`（不启动完整 TUI 会话亦可）。  
8. **CI**：tag 驱动 `release.yml` 含 Cargo 原生 CLI 构建与可选 `publish-npm`。
9. **阶段一仍可不做**（与 npm 安装面正交）：brew 全家桶、CLI 自动更新（见下文 `108-cli` 收窄补记）、Desktop 强制捆绑 CLI、完整 i18n、默认全平台矩阵一次到位。
10. **签名与公证（2026-11-15 对齐 [ADR 0001 §5](0001-cross-platform-credential-vault.md)）**：本地开发构建可使用 ad-hoc 签名；**macOS 正式发布构建（含同打包 `peer-credential-helper`）必须使用稳定 `Developer ID Application` 身份并完成 Apple notarization**（避免升级后代码身份变化触发 Keychain 重复授权）；不与「必须先装 Desktop」挂钩。

## Consequences

### 正向

- CLI-only 用户可从 **npm 或 GitHub Release** 获取可运行 CLI，无需 Desktop。  
- Desktop 用户仍走既有安装包；两端可共享 `~/.peer-agent` 数据（可选互通）。  
- 构建失败（`build-cli`）默认阻断整次 Release，避免「桌面发了、CLI silently 缺失」。

### 代价 / 风险

- 必须同步 Cargo 构建面与 npm 安装面的受管版本元数据。
- npm 包装依赖 GitHub Release 资产 URL/平台矩阵正确；Release 未就绪时 install 失败信息要清晰。  
- 旧 OpenTUI 构建曾静态引入 Desktop Main 切片，原生 CLI 直接装配 Rust Core。

### 明确不采用

| 选项 | 原因 |
| --- | --- |
| 拆双仓 | 共享 Runtime/协议演进成本高 |
| 只上传 `peer` 单文件、不要 helper | helper 同目录契约被破坏 |
| 把 `@peer-agent/tui` 直接 `npm publish` | private 构建面；体积与原生依赖不适合当安装面 |
| 运行时要求先装 Desktop / 连 Electron IPC | 破坏一等 CLI 硬约束 |
| 用 npm 安装 Desktop 客户端代替 CLI | 产品形态错误 |

## 与双宿主架构的关系

- 总览与长期治理：`knowledge/architecture/22-tui-desktop-shared-runtime-and-host-governance.md`  
- 本地能力对齐：`knowledge/architecture/desktop-cli-local-capability-parity.md`  
- [Provider wire 分叉（2026-07 历史快照）](../architecture/archive/tui-desktop-provider-wire-gap-map.md)

本 ADR **只规范发布与安装面**；共享内核 / 宿主分叉细节以 `22` 为准。  
脚本面（`peer exec` 无头发起）见 `knowledge/decisions/65-cli-headless-exec.md`。

后续（2026-11-06）：基础壳命令见 [108-cli-basic-shell-commands.md](108-cli-basic-shell-commands.md)。本文第 9 条对 CLI 自动更新的缓做，只保留无人值守安装；显式 `peer update` 改由 [ADR 108-cli](108-cli-basic-shell-commands.md) 规定。第 9–10 条关于 macOS 签名与 notarization 的口子已在 2026-11-15 对齐 [ADR 0001 §5](0001-cross-platform-credential-vault.md)。

## 阶段一历史实现记录（摘要，指向代码仓）

- `apps/tui` — `@peer-agent/tui` build → `dist/peer`  
- `packages/npm-cli` — `@peer-agent/cli` publish + postinstall 拉二进制  
- `scripts/check-version.mjs` / `scripts/stamp-version.mjs` — 含 tui + npm-cli  
- `.github/workflows/release.yml` — `build-cli` + `publish-npm`  
- 产品方案（若仍存在）：`design/product/cli-first-class-release.md`

### Bun 版本注入踩坑（历史，已修）

1. `--env` 是前缀通配：必须 `--env=PEER_CLI_*`。  
2. 只有直接 `process.env.PEER_CLI_VERSION` 会被 rewrite；经函数参数读取不会内联。

## References

- 双宿主总览：`knowledge/architecture/22-tui-desktop-shared-runtime-and-host-governance.md`  
- 工程结构：`knowledge/architecture/01-project-structure.md`  
- 版本规范：`knowledge/specifications/06-version-management.md`  
- Desktop 发版：`design/product/release-auto-update.md`（若存在）  
- 代码仓：`VERSION`、`apps/tui`、`packages/npm-cli`、`scripts/check-version.mjs`、`scripts/stamp-version.mjs`、`.github/workflows/release.yml`  
- 对标：https://github.com/anomalyco/opencode  
