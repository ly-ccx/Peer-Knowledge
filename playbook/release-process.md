# Peer Agent 发布流程

创建时间：2026-07-27

最后更新：2026-12-07（在五道真包门禁之后、合流与打 tag 之前增加本地真包构建与主人实机验收）

本文用于发布 Peer Agent Desktop、原生 CLI/TUI 与同版本 npm 包，并规定原生 iOS/Android 从 M4 开始的发布验收。负责人于 2026-12-02 批准「方案 1 · RC 集成分支合批」。L0/L1/L2 继续执行，自 `v0.1.0-rc.53` 起，最终候选额外执行 [ADR 154 的五道零泄漏真包防线](../knowledge/decisions/154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md#d6--五道零泄漏发版防线)。三端全量 L2 与五道门禁 10/10 之后、汇总 PR Merge、删除列车和推送附注 tag 之前，还必须完成 [本地真包构建与主人实机验收](#本地真包构建与主人实机验收)。正式版与独立紧急热修打 tag 适用同一顺序。口径与代码仓 `AGENTS.md` 的 Owner Local Build UAT Gate 和 `skills/release-process/SKILL.md` v0.1.11 一致。

## 一、发布事实源

在按 [工作区规则](../AGENTS.md#本机路径解析) 解析的 `$PEER_AGENT_ROOT` 内执行发版。代码仓维护版本、发布说明、站点、校验、构建和发布流水线。知识仓维护决策和人工 SOP。两仓的改动各自提交并推送。

| 内容 | 代码仓事实源 |
|---|---|
| RC 列车与验证范围 | [`AGENTS.md` 的 Release Pull Request Gate](https://github.com/ly-ccx/Peer-Agent/blob/PeerAgent/dev/0.1.0/AGENTS.md#release-pull-request-gate) 和 [Validation Scope](https://github.com/ly-ccx/Peer-Agent/blob/PeerAgent/dev/0.1.0/AGENTS.md#validation-scope) |
| 按序执行的发版操作 | 工作区级 [`skills/release-process/SKILL.md`](https://github.com/ly-ccx/Peer-Agent/blob/PeerAgent/dev/0.1.0/skills/release-process/SKILL.md) |
| CI 分流、平台校验与定时调度 | [`ci.yml`](https://github.com/ly-ccx/Peer-Agent/blob/PeerAgent/dev/0.1.0/.github/workflows/ci.yml)、[`ci-platform.yml`](https://github.com/ly-ccx/Peer-Agent/blob/PeerAgent/dev/0.1.0/.github/workflows/ci-platform.yml) 和 [`ci-nightly.yml`](https://github.com/ly-ccx/Peer-Agent/blob/PeerAgent/dev/0.1.0/.github/workflows/ci-nightly.yml) |
| 版本与发布面 | 发布以 Git tag `v<version>` 为准。工作区从根 `VERSION` 对齐受管 package 与 Cargo 清单及 `Cargo.lock`。 |
| 产品说明与站点 | `release-notes/v<version>.md` 是用户更新日志的唯一内容源。`CHANGELOG.md` 记录累积变更，`README.md` 维护产品入口，`docs/` 由 Pages workflow 部署。 |
| 产物、更新通道与 npm 发布 | [`release.yml`](https://github.com/ly-ccx/Peer-Agent/blob/67316d9ddc10dc7da365726de15247b49f40a22a/.github/workflows/release.yml) 与 CLI 安装器的 `packages/npm-cli/lib/platform.mjs` |

## 二、冻结发版列车

先执行 `git status -sb`，在干净工作区或明确列出的改动集上工作，保留已有未提交工作和运行实例。与用户确认目标版本、目标分支和本轮用户可见变更。0.1.0 RC 的发布目标是受保护的 `PeerAgent/dev/0.1.0`，正式版目标是 `main`。受保护分支通过 PR 合流。

1. 从 `PeerAgent/dev/0.1.0` 最新远端提交创建并推送临时列车 `PeerAgent/rc-<N>-train`。首轮为 `PeerAgent/rc-50-train`。列车分支不受保护，指向它的 PR 和推送到它的提交均不自动触发 GitHub Actions CI。
2. 日常子需求从当前列车切分支，PR 统一指向列车。本机 L0 通过且 PR 无冲突后，Worker 即可提交证据报审，无需逐单等待 GitHub Actions 三端云端 CI。主理人完成代码与适用的 1:1 视觉终审后，直接 Squash Merge 到列车分支，每单保留一个独立提交供 `git bisect` 定位。独立紧急热修仍可直接向 `PeerAgent/dev/0.1.0` 提 PR，走单 PR 门禁。
3. 固定本班纳入的 PR 清单，确认各项已合入列车。无关 Draft 与未完成工作顺延，回执记录顺延项和原因。纳入项的未解决冲突或门禁失败会阻断本班。用 `git log` 和 `git diff` 核对上一发布 tag 到列车候选的实际变化，汇总用户可见的新功能、优化、修复、破坏性变更和已知问题。将发布说明和版本准备一并纳入列车。
4. 本轮合齐后，由 `PeerAgent/rc-<N>-train` 向 `PeerAgent/dev/0.1.0` 提唯一一个汇总 PR。最终组合候选在此 PR 集中执行一次完整三端全量 CI（macOS L2、Ubuntu L2、Windows MSVC）、标准视觉验收与 [Gate 1–5](#五道零泄漏发版防线)。将证据和合入范围绑定到实际候选。这三项全绿只允许进入主人实机验收，不允许合并汇总 PR、删除列车或推送附注 tag。正式版的发版准备 PR 仍可从 `release/**` 指向 `main`，按受保护分支门禁触发 L2，并对同一候选执行真包门禁，打 tag 前同样先完成主人实机验收。
5. 汇总 PR 的自动 CI 已执行完整 L2 时，采用该次结果。自动 CI 若只执行 L1，先将最新开发线同步到列车 PR 的源分支，再在该分支手动触发完整 L2，例如 `gh workflow run ci.yml --ref PeerAgent/rc-50-train -f mode=l2`。在同一汇总 PR 记录运行链接与受测 SHA，确认受测文件树与待合并候选一致且 PR 必过检查通过。候选验证失败时在列车上定位和修复，推送后在同一个汇总 PR 上重验。候选文件树变化后，三端全量 L2 与五道真包门禁都要重新绑定。这两项再次全绿后，仍须重新完成主人实机验收。

多阶段需求可先在特性分支按范围执行 L0，收敛后以一个子需求 PR 进入当前列车。

## 三、分层验证

### L0 · 单 PR 本地

审阅 diff，按影响范围编译受影响的 Rust crate，运行 `cargo fmt --check`、`cargo clippy --all-targets -- -D warnings` 和定向 `cargo test`，验证零 `unsafe`。执行 `pnpm architecture:check`、`pnpm ui:check`、受影响 TypeScript 包的 `typecheck`、定向 `node --test`、定向冒烟和适用的 `ipc:check`、`check:packaged-main`。UI 或交互改动须在隔离数据下使用真实 Electron 采集受影响场景的浅色和深色两套截图，并附 DOM 和计算样式的量化断言供主理人 1:1 视觉终审。用隔离数据验证相关失败、恢复与后续准入。纯文档和指令核对内容、引用和 diff。日常单 PR 禁止在本地重复执行全量 `pnpm test`、全量 `scripts/native-cli/verify.mjs` 或全量 200-Bot 烟测。

需要 Desktop 定向烟测时，先构建工作区，并在 `target/` 准备 release `peer-native` 与 debug `vault-fixture`。在 macOS 运行 `pnpm --filter @peer-agent/desktop smoke:bots --l1-smoke`，在 Linux 运行 `xvfb-run -a pnpm --filter @peer-agent/desktop smoke:bots --l1-smoke`。烟测自行创建临时数据目录。

### L1 · 触发 CI 的 PR

独立紧急热修直提开发线时适用单 PR 门禁，合入前须确认 macOS、Ubuntu 和 Windows MSVC 全绿。若自动分流漏跑其中一端，先同步最新开发线，再对同一 PR 候选补跑完整 L2 并附证据。`ci.yml` 的 `changes` 按整个 PR diff 分流，混合改动采用命中的检查组合。

| 改动范围 | 执行的检查 |
|---|---|
| 仅 Markdown、`skills/**`、`release-notes/**` 或 `docs/**` | 只跑 `docs-check` 的 changelog、空白与相对 Markdown 链接检查，通常在一分钟内完成。 |
| Rust crate、Cargo 配置、`scripts/native-cli/**` 或 `packages/protocol/**` | 启用 macOS 与 Ubuntu 的 `native-verify` 及 `ci-windows-rust`。纯 Rust CLI/TUI 改动跳过 Desktop 烟测。 |
| App、包、脚本或 JS 工作区 | 启用 `desktop-prep` 与 `js-tests`。 |
| Desktop、共享包、共享原生 Core（含 `peer-cli` 内的 `peer core --stdio` 入口）或能力改动 | 同时执行 `desktop-prep`、`js-tests` 与 `desktop-smoke-l1`。 |

macOS 与 Ubuntu 各自的 `desktop-prep` 合并构建与静态检查（选中 JS/TS 或 L2 时），上传本次运行的 JS 和 Peer Core 构建，供下游 JS 测试和 Electron 烟测复用。CI 三端 Rust Job 使用 `Swatinem/rust-cache`。分支保护的必过汇总检查为 `ci-macos-14` 和 `ci-ubuntu-latest`。纯文档也由这两个汇总检查确认门禁状态，实际 macOS 构建 runner 为 `macos-15`。

### L2 · 最终组合候选

RC 汇总 PR 走三端全量门禁。`release/**` 源分支的 PR、触发 CI 的 PR 中的 CI 或烟测基建改动、Nightly，以及手动 `workflow_dispatch` 的默认 `mode=l2` 也启用 L2。推送到 `PeerAgent/dev/0.1.0` 的 CI 是合入后的独立检查，汇总 PR 须在合入前通过。复核 `ci-macos-14`、`ci-ubuntu-latest`、`ci-windows-rust` 及 Desktop 分片实际运行并通过。合并候选的 `desktop-e2e-l2` 在 macOS 和 Ubuntu 各执行全部四片。每片执行 `pnpm --filter @peer-agent/desktop smoke:bots --l2-shard <index>/4`。macOS 两台 runner 分别顺序执行 1、2 片和 3、4 片，Ubuntu 四片并行。

第 1 片始终验证 200-Bot 目录正确性，记录列表 p50（100 ms）与搜索 p50（150 ms）。PR/push 超预算只记告警，正确性仍为必过项。Nightly 和显式传入 `enforce_catalog_performance: true` 的手动 L2 对超预算判失败。直接调用烟测默认严格执行预算，`--enforce-catalog-perf` 与 `--no-enforce-catalog-perf` 可覆盖 `PEER_ENFORCE_CATALOG_PERF=1|0`。

对最终组合候选集中执行一次标准视觉验收。在仓库外的临时目录运行 `pnpm qa:product:capture --output <evidence-dir>`，逐张审阅必查截图，在 `review.json` 记录具体观察，再运行 `pnpm qa:product:verify --output <evidence-dir>`。按[产品回归手册](product-regression.md#2-发布前的一次完整执行)执行 Capture、审阅和 Verify。记录审阅是否独立以及真实模型、安装包、平台和无障碍覆盖范围。保留失败和待验项。候选源码变化时，将所需检查和证据重新绑定到新候选。

### 五道零泄漏发版防线

每次 RC 和正式发版均须以最终组合候选执行 Gate 1–5，五门一票否决。门禁独立于 L2 和标准视觉审阅，日常子 PR 仍按 L0。进入主人实机验收前执行并登记 `pnpm release:precheck:realworld`（代码仓入口 `scripts/release/pre-release-realworld-gate.mjs`）。10/10 与主理人像素签收只表示可以开始主人实机验收。它们不授权合流或推 tag。主人批准的文件树若随后变化，五道门禁必须在新树上重跑。

| 门禁 | 执行与阻断条件 |
|---|---|
| Gate 1 · No-Mock-For-Ship | 在隔离数据根，用候选生产构建的 `electron-builder --dir` 打包目录启动真实 Electron、生产 preload/IPC 和真实 `peer-native core --daemon`。隐藏窗口无打扰执行，截图时由真实 Electron 渲染目标窗口。禁用 Vite 开发态、模拟 IPC/daemon 和协议替身作为发版通过证据。 |
| Gate 2 · Finder 极简 PATH | macOS 用 `env -i HOME=<隔离目录> SHELL=/bin/zsh PATH=/usr/bin:/bin:/usr/sbin:/sbin` 的等价环境启动真包，禁沿用测试终端的 Node/npm PATH。验收 Core 的真实 CLI 发现、`#!/usr/bin/env node` 包装器启动及握手。可用隔离 `$HOME/.local/bin` 的包装器覆盖发现与 PATH 解析，真实 Codex 对话仍须独立通过。其他平台沿 ADR 150 与三端 L2 验证各自的解析及启动链。 |
| Gate 3 · 重度老用户与 60 秒空闲 | 固定种子和版本的合成夹具包含 ≥1,800 个 Plan（含至少一个 20 MB 离群文件）、≥200 个会话（含至少一个 20 MB JSONL）、至少 8 MB 协调日志与真实行形态的非空 usage DB。测冷启动及连续 200 次按键，Main event-loop P95 `< 16 ms`，无 `>= 100 ms` 阻塞，键入 P95 `< 16 ms`。热空闲 60 秒内 daemon 单核 CPU `< 1%`、RSS `< 200 MiB`、协调日志重放 `0 B`、空诊断日志新增 `0` 行。保留样本、计时区间、采样口径和计数差值。 |
| Gate 4 · 非空、全交互态双主题 | 使用生产 Vite CSS 分块，保持 `cssCodeSplit` 开启。真实 Electron 使用非空生产形态数据，Paper/Obsidian 两套分别覆盖折叠、展开、弹窗、窄视口。保留截图、DOM 与计算样式的行高、对齐、零溢出、零套娃边框和文字对比度 ≥ 4.5:1 断言。用量明细须实际点击开合，逐张主理人像素终审。涉及 UI 的 L0 同时覆盖受影响场景。 |
| Gate 5 · 黄金路径 | 在同一候选真包上结合 Gate 2 环境与 Gate 3 夹具跑下列 10 项，结果须全部通过。 |

#### Gate 5 的 10 项黄金路径

1. **冷启动。** 记录启动耗时与 Main event-loop，满足 Gate 3，`>= 100 ms` 冻结、未捕获异常与 console error 各为 0。
2. **侧栏。** 实际展开/收起，核对 38 px 顶轨与置顶区几何零退化。
3. **设置全页签。** 巡检通用、外观、快捷键、Agent 运行时、模型服务商、使用统计及候选已有页签，每页给足可见真实形态数据。点击用量明细展开，断言行高 ≤156 px，点击收起，断言恢复 ≤68 px。M1 巡检候选中实际提供的运行时入口，M2 起必验 Agent 运行时独立入口。
4. **额度与用量。** 从左下角打开双栏弹窗，切换 `7d/30d`，悬停柱图，按 Esc 关闭并检查焦点恢复。
5. **Finder PATH。** 通过真实 daemon 探测本机 CLI 与 Node 包装器、实测握手，`runtime_not_installed` 误报数为 0。M1 使用本机 Codex 0.174.0 实测对话，后续记录候选获准版本及生产回合。
6. **引擎与模型联动。** 从输入框切换到已准入引擎，验证模型目录和实际请求同步切换，例如 Peer 的 MiniMax 选择不随请求错传给不兼容的外部 Runtime。
7. **键入与中文 IME。** 连续 200 次键入及中文 IME 组合输入，P95 `< 16 ms`，无全树重渲染，草稿防抖正常。
8. **审批拒绝与实时 Stop。** 实触发一次拒绝、一次运行中 Stop，核对拒绝无副作用，并按 ADR 150 平台收容范围验证发出 Stop 后 ≤500 ms 内受管进程树停稳且零残留。
9. **热空闲。** 连续 60 秒满足 Gate 3，另核对 `slow-timer.log` 新增 0 行、`obligation.log` 空轮询新增 0 行。
10. **优雅退出。** 关闭应用后验证本次候选启动的 Main、Renderer、GPU、`peer-native` 和外部子进程全部退出，孤儿进程为 0。

在发版 PR 保留候选提交与文件树、真实包标识、平台/OS、引擎及协议版本、隔离环境、夹具版本、脚本输出、指标、截图/视觉终审与每项回执。十项通过后才进入下一节的主人实机验收。任一项失败或缺证据时阻断进入验收、合流和推 tag，在同一 PR 修复并复验。候选文件树变化后为新候选重新取证。

### 本地真包构建与主人实机验收

Owner Local Build UAT Gate 排在三端全量 L2 全绿和本节五道门禁 10/10 之后，汇总 PR Merge、删除临时列车和推送附注 Release Tag 之前。正式版与独立紧急热修在推送附注 tag 前适用同一闸口。任何 Agent 或发布主理人不得以「CI 已全绿」或「自动化 D6 真包冒烟已 10/10 通过」跳过。

1. 在与最终发版文件树完全一致的干净精确提交上本地构建最新真包。`pnpm dist:mac` 必须成功，含打包运行时校验，并交付本次写出的 macOS arm64 Desktop 包：`dist-electron/mac*/Peer Agent.app` 与 `dist-electron/Peer-Agent-<version>-arm64.dmg`。同一次构建还须交付原生 CLI：`target/release/peer-native`、`target/release/peer-credential-helper`，以及随后执行 `node scripts/package-cli-archive.mjs darwin-arm64` 得到的 `cli-dist/peer-darwin-arm64.tar.gz`。核对安装包版本与 `VERSION`、目标 tag 一致。对 `.app` 执行 `codesign --verify --deep --strict` 且必须成功，并记录实际签名身份。本地缺少 Apple 公证凭据时可以跳过公证；交付说明必须写明这一点，且不得把该本地包说成 Release CI 的 Developer ID 产物。记录 `git rev-parse HEAD` 与 `git rev-parse 'HEAD^{tree}'`。开发服务器、旧包或其他 SHA 的包一律无效。
2. 把安装包与 CLI 的绝对路径、启动和安装指引，以及本次核心改动自测清单交给主人。由主人亲自实机测试。
3. 主人发现问题后必须修复，并重跑该修复触及的门禁。候选文件树一旦变化，三端全量 L2 与五道真包门禁都要在新树上重跑。然后基于新精确树重新构建并再次交付。禁止复用旧包。
4. 只有主人明确回复「测试通过」或「批准发布」后，才允许以 merge commit 合并汇总 PR、删除临时列车，并推送附注 Release Tag。该 tag 才会触发 `release.yml` 与 `pages.yml`。主理人自己的签收不能代替主人的回复。合流产生的提交若文件树与主人批准的树不一致，批准作废，必须按新树重新构建并请主人复测后才能打 tag。

阻塞红线：没有主人对当前精确树的「测试通过」或「批准发布」之前，禁止合并汇总 PR、删除列车和推送 tag。CI 全绿、五道门禁 10/10 和主理人签收都不能代替这句回复。

Checklist：

- [ ] 最终精确候选的三端全量 L2 已全绿，回执含受测 SHA 与运行链接，且受测文件树与待发布文件树一致
- [ ] ADR 154 五道零泄漏真包门禁在同一精确树上 10/10 通过，回执、截图与 SHA-256 已保存
- [ ] 已基于该精确树本地构建最新 macOS arm64 Desktop `.app` / `.dmg` 与原生 CLI，并核对版本号、`codesign --verify --deep --strict` 与树 SHA
- [ ] 安装包与 CLI 的绝对路径、启动和安装指引、本轮核心改动自测清单已交付主人亲自实机测试
- [ ] 主人已明确回复「测试通过」或「批准发布」。若测试发现问题，已修复、重跑对应门禁，并基于新精确树重新构建交付复测，未复用旧包
- [ ] 仅在上述批准之后：RC 汇总 PR 已以 merge commit 合入，临时列车已删除；附注 tag 从与主人验收树一致的提交推送

### 移动端原生发布门禁

[ADR 155](../knowledge/decisions/155-native-mobile-apps-shared-rust-client-core-and-zero-trust-multi-host-remote.md) 规定 App 仅通过原生 iOS（Swift 6 + SwiftUI）与原生 Android（Kotlin 2 + Jetpack Compose）交付，共用零 `unsafe` 的 Rust `peer-client-core` 和 UniFFI。禁止使用 Mobile PWA 或 WebView 套壳作为移动交付。M4（`rc.56`）为 TestFlight、直装 APK / Internal Testing Beta，M5（`rc.57+`）为双端正式上架。

自 M4 起，移动 Beta 与正式候选均依据 [ADR 155 D5](../knowledge/decisions/155-native-mobile-apps-shared-rust-client-core-and-zero-trust-multi-host-remote.md#d5--移动端发版门禁与分期) 核对同源 `.xcframework` / `.aar`、Rust 协议/加密/重连/并发审批、iOS 扩展峰值内存 `< 12 MB`、双端非空双主题快照及主理人逐张像素终审。两端真机均完成扫码、切网续流、锁屏加密推送与高危滑动生物识别、后台 ≤500 ms Stop、杀后台及飞行模式离线审阅。Android 同时验证 FCM 与无 GMS 直连；M4 可用隔离测试通道验锁屏和推送，M5 验证实际托管/自托管中继及正式推送通道。记录版本、受测设备与 OS、网络和推送通道、制品标识、测量数据、截图与回执。缺项或失败阻断分发与上架。

### Nightly · 性能预算

`ci-nightly.yml` 每日 18:00 UTC（北京时间次日 02:00）调用 `PeerAgent/dev/0.1.0` 上的 L2，并传入 `enforce_catalog_performance: true`。只有 `.github/workflows/ci-nightly.yml` 同步到默认分支 `main` 后，GitHub 才会激活定时触发。

## 四、准备发布资料与版本

1. 写 `release-notes/v<version>.md`，各用一个 `<!-- locale:zh-CN -->` 和 `<!-- locale:en-US -->` 标记非空内容。将该版段落和相关 Unreleased 条目写入 `CHANGELOG.md`。涉及文档站更新时，中英文 notes 均交代用户可见变化。
2. 检查 `docs/docs.html`、`docs/index.html` 的产品行为、安装、入口和版本文案，按实际变化更新。生成门禁要求在 stamp 和打 tag 前依次通过 `pnpm build:changelog` 与 `pnpm check:changelog`。核对 CHANGELOG 有本版标题，生成的 `docs/changelog-data/v<version>.json` 存在，manifest 包含本版，`generatedAt` 为有效的非 epoch 时间戳。每次从 notes 生成数据，禁止手工维护 `docs/changelog-data/` 或恢复内嵌 `ENTRIES`。
3. 每版核对根 README 的已发布版本、安装方式与 CLI 平台、Desktop/TUI/CLI 入口、能力、链接及站点文案。用代码注册表核对移除和保留的入口，例如 [ADR 136](../knowledge/decisions/136-retire-qoder-cli-provider-and-gemini-oauth.md) 规定的渠道退役范围。按实际变化更新 README 和落地页，回执记录 `README: updated` 或 `README: no-op`。当前通道版本应有对应 tag 与 release note。
4. 运行 `node scripts/stamp-version.mjs <version>` 对齐根 `VERSION`、受管 package 和 Cargo 版本，再运行 `node scripts/check-version.mjs`。保留生成检查的通过输出。RC 的资料与版本改动先进入列车，随唯一汇总 PR 验收。正式版的资料与版本改动纳入发版准备 PR。合流后复核最终候选的精确提交和证据。
5. 架构、规范或发布流程有变更时，同步知识仓对应文档，各仓分别提交推送。

若本次只开启开发线，执行最小版本戳和标明「开启开发线」的 `CHANGELOG.md` 条目。首个开发版本只可写作「开发中」，此步骤禁止写 release notes、生成站点更新日志或标成当前通道。

## 五、合流、打附注 tag 与流水线

发版回执包含本班已合入的子需求 PR、RC 汇总 PR、顺延项及原因、目标分支精确提交、最终候选的受测 SHA 与 L2 运行链接、视觉验收、Gate 1–5 结果、主人对当前精确树的「测试通过」或「批准发布」、适用的原生移动制品和真机门禁结果，以及未覆盖或尚未通过的项。只有主人批准之后，才使用 merge commit 合入开发线，保留列车上的子需求独立提交，并删除临时列车分支。任一适用门禁失败、缺证据，或缺少主人对这一文件树的明确批准时，暂停合流和打 tag。终审人从与主人批准的文件树相同的精确提交创建附注 tag。若合流提交的文件树与批准树不一致，批准作废，按新树重新构建并请主人复测。RC 使用 `v0.1.0-rc.<N>`，`alpha` 和 `beta` 使用约定的目标分支，正式版要求提交已包含在 `origin/main`。独立紧急热修打附注 tag 前，同样先完成五道真包门禁和主人实机验收。

在隔离工作区取回目标分支与 tags，切到终审确认的候选提交并复核 `git rev-parse HEAD`。以下变量对应本次已确认的版本，无 `v` 前缀。

```sh
RELEASE_TAG="v$version" RELEASE_COMMIT=HEAD pnpm release:source-check
# 仅在主人对当前精确树回复「测试通过」或「批准发布」，且 HEAD^{tree} 与批准树一致后执行
git tag -a "v$version" -m "$version"
git push origin "refs/tags/v$version"
```

推送 `v*` tag 触发 `release.yml`。先运行 `release:readiness-check`（含双语 notes、版本与 changelog 检查，以及版本戳无漂移核验）和 `release:source-check`，再解析 tag 的版本及通道并构建发布产物。

| 发布面 | 验证与分发 |
|---|---|
| Desktop | 以 Cargo 构建原生 `peer-native` 和 `peer-credential-helper`，用 electron-builder 在三端各自打包（`--publish never`）。收齐 macOS arm64 DMG/ZIP、Windows NSIS 安装包、Linux x64 AppImage 与 `.deb` 及各自的更新清单。macOS 产物须通过 Developer ID 签名和公证核验。 |
| CLI/TUI | Cargo 构建 `peer-native`，按 `peer` 与 `peer-credential-helper` 同目录打包。当前支持 `darwin-arm64` 与 `linux-x64`。macOS CLI 复用已签名的 Desktop Helper 以保持 Keychain 身份一致。核对 `scripts/package-cli-archive.mjs` 生成的两份归档，以及无需 Node/Bun 的解包命令冒烟。 |
| GitHub Release | `release` Job 收齐 Desktop 和 CLI 资产后集中发布，同一 tag 使用对应 notes。Desktop 预发布（含 RC）走 `beta` 更新通道，稳定版走 `latest`。 |
| npm | GitHub Release 就绪后，`publish-npm` 检查库包内容并按 tag 通道发布。当前顺序为 `@peer-agent/protocol`、`@peer-agent/runtime-core`、`@peer-agent/runtime-sdk`，再发布从 GitHub Release 下载原生 CLI 的 `@peer-agent/cli` 安装器。npm dist-tag 分别用 `alpha`、`beta`、`rc` 或 `latest`。无 `NPM_TOKEN` 时跳过 npm publish。长期公开面收敛至 `@peer-agent/protocol` 和 `@peer-agent/cli`，两项 Runtime 包沿 ADR 54 / 133 在 `1.0.0` 前完成退役。 |
| Pages | `pages.yml` 从相应 ref 的 notes 构建并上传 `docs/`。检查目标 tag 或符合路径触发条件的 `main` 推送对应的部署。 |

## 六、发布后核验与故障收尾

- 核对 tag 对应的 Actions 运行、GitHub Release 标题与 notes、预发布标记及全部资产。验证 Desktop 安装包、对应通道更新清单、CLI 归档和适用时的 npm 版本及 dist-tag，分别记下结果。
- 核对 Pages 部署运行，打开落地页、文档页与 changelog 页，验证线上 manifest 中 `latest.stable` 或 `latest.beta` 指向本版且 `generatedAt` 合法。核对 README 漂移结果和知识仓同步提交。
- Pages 缺本版时，检查 notes、CHANGELOG、changelog 生成检查及 Pages workflow 的 ref 和部署结果。产物缺失时，检查对应平台构建、签名、公证、归档或上传步骤。记录失败证据并从受支持的步骤恢复。
- tag 已推送且尚未发布时，先停止旧流水线、保留证据，并核对 GitHub Release 及 npm 版本是否已经存在。禁止静默移动公开 tag、覆盖已发布产物或重发已有 npm 版本。已有公开产物时按影响安排修复发布或授权撤回，并记录原因。

## 七、关联决策

- [版本管理](../knowledge/specifications/06-version-management.md)
- [ADR 48 · CLI 一等发布](../knowledge/decisions/48-cli-first-class-release.md) 与 [ADR 129 · 原生 Rust CLI 和 Ratatui](../knowledge/decisions/129-native-rust-cli-and-ratatui.md)
- [ADR 54 · Runtime 包与发布策略](../knowledge/decisions/54-open-runtime-public-packages-and-release-policy.md) 与 [ADR 133 · 统一 Rust Core 与双宿主架构](../knowledge/decisions/133-unified-rust-core-and-dual-host-architecture.md)
- [ADR 58 · 工作区 Skill 范围](../knowledge/decisions/58-local-skill-scope-and-workspace-mounting.md) 与 [ADR 61 · 预发布通道自动毕业](../knowledge/decisions/61-beta-to-stable-channel-graduation.md)
