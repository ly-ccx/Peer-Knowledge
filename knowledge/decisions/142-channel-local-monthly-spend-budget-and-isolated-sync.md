# ADR 142：渠道本地月度支出预算、生产计费与隔离浏览器校准

创建时间：2026-11-30

最后更新：2026-12-20（Item #593 `e10438` 补充指向 [ADR 166](./166-pure-rust-nsh-desktop-electron-retirement-and-cross-shell-upgrade.md) 交叉引用：纯 Rust NSH 桌面壳继续以按需隔离受控 `WebView` 保留本篇 Google AI Studio 账单校准，读写统一经 `llm.providers.list` 与 `usage.channelBudget.*` RPC 协作）。前次 2026-12-03（衔接 ADR 150）。更早 2026-11-30（定案）

状态：Accepted（2026-11-30 项目主人采用混合方案，授权推进至 `PeerAgent/dev/0.1.0` 与下一 RC。实现、合流和发布验收另记）

级别：A（渠道组配置、生产账本、跨端只读协议与账单会话隔离）。包含 B 级宿主接线与 C 级界面表达。

基线：Peer-Knowledge `origin/main` `7fbe06f2`（含 ADR 141）；Peer-Agent `PeerAgent/dev/0.1.0` `15f4a144`。[开发线固定源码树](https://github.com/ly-ccx/Peer-Agent/tree/15f4a144c2a2923997f1744f33629c61af2e8e05)

关联：[ADR 25 运行时用量账本](./25-runtime-usage-ledger.md) · [终局 ADR 133 全端统一 Rust Core](./133-unified-rust-core-and-dual-host-architecture.md) · [ADR 136 Gemini OAuth / Code Assist 退役](./136-retire-qoder-cli-provider-and-gemini-oauth.md) · [ADR 图谱](./00-adr-map.md)

> **2026-12-03 · 多 Runtime**　D1–D5 的月预算、隔离校准锚点与有据 429 归因进入 UnifiedUsageSnapshot；L1/L2 的可追溯估值、L3 的订阅窗口与 L4 的厂商实账及预算分别呈现。 [ADR 150](150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md)
>
> **2026-12-20 · 纯 Rust NSH 隔离账单校准交叉引用（Item #593 `e10438`）**：[ADR 166](./166-pure-rust-nsh-desktop-electron-retirement-and-cross-shell-upgrade.md) 在 `v0.2.0-rc.1` 移除 Electron 后，继续以按需隔离受控 `WebView`（独立隔离会话存储、零宿主全量桥、用户亲手登录与显式确认）保留本篇 Google AI Studio 渠道账单校准，配置读写全部走 `LocalCoreClient` 的 `llm.providers.list` 与 `usage.channelBudget.*` RPC。

## 1. 背景与边界

- **Google。** `generativelanguage.googleapis.com` 对普通 Gemini API Key（`AIza...`）没有公开的余额、剩余信用额或 AI Studio 实验性 `Monthly spend cap` 查询 REST API 或响应头。Cloud Billing 管理 API 无免 BigQuery 的实时本月支出直查接口，BigQuery 导出也有延迟。公开生成响应提供 `usageMetadata` 和 `modelVersion`。撞限流或限额会遇到 `HTTP 429 RESOURCE_EXHAUSTED`，可带 `error.details[]`。 [Gemini REST 发现文档](https://generativelanguage.googleapis.com/$discovery/rest?version=v1beta) · [生成响应](https://ai.google.dev/api/generate-content) · [AI Studio 账单](https://aistudio.google.com/docs/billing#project-spend-caps) · [Cloud Billing API](https://docs.cloud.google.com/billing/docs/apis) · [BigQuery 账单导出](https://docs.cloud.google.com/billing/docs/how-to/export-data-bigquery)
- **生产账本。** Classic `conversation_host.rs`、Native Work `session_host/episode.rs`、Project Bot `runner.rs` 三条 Rust 路径写入 token 时未给 `estimatedCostUsd`、`pricingSource` 赋值。JS `input-prediction` 辅助路径有费用写入，`AccountUsageDetails` 的生产金额估算仍近乎无数据。Gemini `UsageAmounts` 已从常规输入扣缓存并把思考计入输出，缺请求级原始总 prompt 和实际返回模型。`gemini-model-catalog.mjs` 无内置参考价，依赖 `models.dev/api.json` 补价，手工价缺持久来源保护。
- **查询与界面。** `peer-store/src/usage_queries.rs` 使用固定 `localOffsetMinutes` 和 30 天日视图，缺 IANA 月界、渠道组／项目聚合与覆盖投影。`LlmSettingsPanel` 的 `usageSummaryChip` 在远端 `success === false` 时隐藏。`AccountUsageDetails` 已有 Frost v2 4px `role="progressbar"` 与本地用量区，`account-usage.ts` 区分远端 `balances/spend/windows` 与本地 `localUsage`。Desktop 已有 `openBrowserExternal`。

## 2. 核心决策

### D1 · 渠道组本地月度支出预算

适用于没有官方余额 API 的 AK 渠道，首落 `google-ai` / Gemini AK。OpenAI AK、Anthropic AK 或自定义渠道可沿同一契约。配置单源为 `llm-providers.json` 的 `channels[groupId].spendBudget`，沿 Rust `ModelConfigStore` 和 Desktop `llm-config-store` 现有 CAS 路径更新指定组。

模型目录同步、模型合并回写必须保全该组预算与锚点。

| 字段 | 契约 |
|---|---|
| `monthlyLimitUsd` | 可选。接受十进制字符串或有限正数，保留十进制精度。已设置的本地上限优先，其次读当期锚点的 `monthlyLimitUsd`，两者皆缺则只显示用量。 |
| `resetTimezone` | Gemini 默认 `America/Los_Angeles`，当地每月 1 日 00:00。其他渠道默认本机 IANA 时区，无法解析时用 UTC，均可配置。按 IANA 规则算 `[windowStartUtc, windowEndUtc)` 与 `YYYY-MM`，覆盖夏令时；有明确的官方账期口径时按其配置并核对锚点。 |
| `warnThresholds`、`policy` | 阈值默认 `[0.80, 0.95]`，首期 `warn_only` 仅提示。任何后续软拦截另走显式开关与准入裁决。 |
| `anchor` | 可选 `{ periodKey: "YYYY-MM", amountUsd, monthlyLimitUsd?, capturedAtUtc, source: "ai_studio_browser" \| "manual", projectLabel? }`。`capturedAtUtc` 取快照读取时刻，手动校准取用户确认的观察时刻。新确认的快照替换对应范围的当期锚点。 |
| `sharedProjectKey` | 可选。同项目组经用户确认关联后，引用选定组的单一锚点并聚合去重后的本地增量，其他组不复制锚点。项目名称仅供展示。未确认其他组归属时标「当前渠道组本地估算」，如用了项目锚点则另标其项目范围，禁止将多个组的结果相加。 |

- 当 `anchor.periodKey == currentPeriodKey` 且锚点范围有效，`本月估算已用 = anchor.amountUsd + 本地账本中 [anchor.capturedAtUtc, now) 的新增估算费用`。
- 当 `anchor.periodKey != currentPeriodKey` 或无有效锚点，旧月份金额与上限自动失效、不结转，`本月估算已用 = 本地账本中 [windowStartUtc, now) 的估算费用`。

区间按实际请求归属时刻切分，按请求身份去重，排除锚点前的本地费用。账期、时区、项目归属或配置版本变化时复核锚点与预览，拒绝跨期、未来时刻与已失效的写回。

`capturedAtUtc` 是观察时间，官方快照可能滞后，其他设备和应用的锚点后费用也可能缺席。

投影标「本地估算」或「官方校准锚点 + 本地增量」，人工输入另标「手动校准」。同时返回 `unpricedRequestCount`、表示有界尾扫未覆盖完整区间的 `truncated`，以及 `coverage: "complete" | "partial" | "none"`。

计价覆盖只描述选定范围的本地账本：完整扫描且全可计价为 `complete`，有已定价记录及缺口为 `partial`，有缺口且无可用计价为 `none`。截断时已读的未定价请求数是下界。`none` 时本地增量未知，已有锚点金额仍可单列。完整扫描的空区间可显示零。官方锚点不能把本地覆盖补成完整。

### D2 · Rust 生产账本统一计价

`peer-runtime::RuntimeUsageAccounting` 在请求级按实际模型与用量算价，`peer-store::usage_ledger` 透过现有结算写口将汇总的 `estimatedCostUsd`、`pricingSource` 写入 `usage/requests.jsonl`，覆盖 Desktop Classic、Native Work 和 Rust Project Bot。

仍按 ADR 25 的 `runtime_turn` 行、回合键幂等和终态结算写入。保留行内请求身份、时刻及计价归属供跨锚点／跨月、工具循环和模型回退的聚合使用，无第二份明细账。辅助 `input_prediction` 独立结算。旧 `null` 行可读，缺少明细时如实计入覆盖缺口。

- **Gemini 计价。** 保留原始 `promptTokenCount` 与实际 `modelVersion`，按适用模型的原始总 prompt 判断 `>200k` 长上下文阶梯。`cachedContentTokenCount` 从常规输入扣除，单独按缓存折扣计价；`candidatesTokenCount + thoughtsTokenCount` 按输出计价。`promptTokensDetails` 等模态信号及 `toolUsePromptTokenCount` 只按可核实的定价口径使用。参考价无法覆盖的维度留缺口。 [Gemini 响应字段](https://ai.google.dev/api/generate-content) · [Gemini 官方价格](https://aistudio.google.com/docs/pricing)
- **价格源。** 用户手工价（持久 `pricingSource: "manual"`，目录同步不得覆盖）优先于渠道／内置官方参考价（含 Gemini 2.5/3.x 主流模型及适用阶梯），再到 `models.dev` 参考价。缺足够单价、阶梯或用量时，请求 `estimatedCostUsd` 为 `null` 并计入 `unpricedRequestCount`。按已定价明细合计，保留来源与缺口，旧未知金额不转成零。

### D3 · Desktop 隔离浏览器与用户校准

用户点「同步 AI Studio 支出」才打开可见的独立 Electron `BrowserWindow`，首地址固定为 [AI Studio Spend](https://aistudio.google.com/spend)。Google 页面登录态只为该界面的用户操作服务。Gemini OAuth / Code Assist 渠道按 ADR 136 继续退役。

1. **分区隔离。** 独占 `partition: "persist:provider-billing-google-ai"`，与主窗口、普通浏览、MCP 和 Agent/Worker 的会话与存储分别隔离。远程内容启用 sandbox、context isolation，关闭 Node integration 与通用应用桥接。专用主进程入口校验调用者、窗口和导航范围。LLM、Worker、工具及外部桥接无权接触该分区 Cookie 或 DOM。
2. **用户亲手操作。** 登录、2FA、Passkey、人机校验、Project 选择均在可见窗口由用户完成。禁止后台隐藏抓取、绕过 CAPTCHA 或登录拦截、伪装受信浏览器、逆向调用 Google 私有 RPC。Google 允许的交互由用户完成，被拒绝即走手动路径。 [Google 嵌入登录限制](https://developers.google.com/identity/protocols/oauth2/native-app#disallowed-useragent) · [Electron 安全规范](https://www.electronjs.org/docs/latest/tutorial/security)
3. **只读解析与确认。** 用户在顶层页面 `https://aistudio.google.com/spend` 主动点击受信控件「读取并同步」时，专用解析器只读当前可见的「本月已用」「每月上限」「Project 名称」，仅返回有界标量。预览列出项目、金额、币种、账期与观察时刻，允许微调并标出改动。再由用户确认，经 Core／Config 的组级 CAS 写入 `source: "ai_studio_browser"` 的锚点。金额、项目或账期不明确时进入手动路径。导航、切项目、关闭、清除或版本失效使旧待确认结果作废，读取与取消均不写回。
4. **清除与降级。** Settings 始终提供「清除 Google 账单登录态」，关闭关联窗口、撤销预览并彻底清空专用分区存储，按实际清除回执反馈。嵌入式登录被拒（如 `This browser or app may not be secure`）、网络受限或实验性页面变化时，复用 `openBrowserExternal` 打开系统浏览器，并保留同级的手动已用／上限校准（`source: "manual"`）。系统浏览器登录态仅由系统浏览器持有。

### D4 · 全端同源与只读投影

厂商探针的 `success / balances / spend / windows` 继续严格表达厂商官方 API 结果。`localBudget` 与 `localUsage` 为独立投影，锚点仅进入本地预算。

`peer-core-rpc` 提供按 `groupId` 和账期读取预算、金额、范围、月界、来源、覆盖与截断的有界只读查询。

Desktop 与 Native CLI / TUI 读取同一 Rust Core 配置和账本事实。Desktop 保存成功后原生宿主随下次读取获得同一锚点与增量，无另行复制或计价。RPC 只返回预算所需数据。

### D5 · Gemini 429 按上游证据归因

Rust `peer-runtime` 及 Desktop 诊断消费 Gemini 官方 `error.details[]` 中的 `QuotaFailure`、`RetryInfo`、`ErrorInfo`。只有对应结构化信号或明确的上游描述才区分「速率限制（RPM/TPM 等）」与「项目支出上限／配额耗尽」。`RetryInfo` 只提供重试提示。

裸 `429 RESOURCE_EXHAUSTED` 或信号含混时显示「上游用量限制（原因未确认）」，提供官方入口。本地估算达到 100% 只触发预算提示。 [Google 错误契约](https://google.aip.dev/193) · [AI Studio Spend](https://aistudio.google.com/spend) · [AI Studio Rate Limits](https://aistudio.google.com/rate-limit)

### D6 · Frost v2 设置与候选验收

设置的折叠渠道连接条和展开用量卡独立呈现月度预算，即使远端 `success === false`。复用 Frost v2 现有 4px `role="progressbar"`，沿共享 token、无圆角直条与共享图标。禁止裸 `#hex` 与 emoji。

金额、来源、范围、80% / 95%（可配置）预警、重置日期、锚点时刻以及手工覆盖、未定价或截断均可读。未知用量或上限时用文字，进度与预警均有可访问名称和文本。

Gemini 卡提供「同步 AI Studio 支出」「手动校准」「打开官方支出页」「清除 Google 账单登录态」。预览、取消、重试与保存反馈归原渠道，失败保留可恢复的非敏感输入，写回执后才刷新已保存值。

窗口关闭后回原渠道触发点及读位，后台刷新不打断，减少动效保留静态终态。 [Frost 体验规范](../specifications/peer-product-experience-standard.md) · [人机交互契约](../specifications/peer-human-agent-interaction-contract.md) · [过渡规范](../specifications/transition-system.md)

## 3. 分期与门禁回执

| 分期 | 交付与门禁 |
|---|---|
| Phase 1 · 本次 RC | 交付 D1–D6 闭环。三条生产路径的计价账本、Gemini 阶梯与内置价、`spendBudget` 与 PT 月度 RPC、429 结构化归因、Desktop 隔离同步／手动校准，以及 Frost v2 渠道条与卡片一起进入候选。Native CLI / TUI 共享 Core 只读事实源。 |
| Phase 2 · 可选 | 多渠道批量启用、Native CLI / TUI 顶部预算展示。可另立独立只读 GCP Cloud Billing / BigQuery 适配器，使用独立授权与凭证，普通 AK 继续可独立使用。 |

- **账本与 RPC。** 经真实三宿主入口验证正常、终态报错、有用量的停止与重放只结算一次。固定价例验证 `200000` / `200001`、缓存、思考、实际模型和手工价抗同步覆盖。验证旧 `null`、截断及空窗口，太平洋时夏令时／标准时、锚点边界与跨月自动失效，确认同项目多 key 去重、未知关联和远端失败时本地仍可读。
- **浏览器与诊断。** 验证登录／选项目／确认／重读，反测跨分区、非官方页面及迟到预览的读取和写回，核对清除后重开须重新登录。实测 Google 拒绝、断网和解析失败可走系统浏览器与手动校准。裸 429、RPM/TPM、支出／配额及仅 `RetryInfo` 分别验证归因和链接，达到本地警戒值仍可请求。
- **界面与发布。** 验证窄窗、深浅主题、键盘与读屏、取消归焦、保存冲突重试及减少动效。

分别记录源码、定向验证与最终组合 RC 回执。发布状态由候选证据给出。
