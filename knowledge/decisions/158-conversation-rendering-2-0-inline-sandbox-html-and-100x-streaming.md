# ADR 158 · Peer 会话区渲染 2.0：四层异构渲染与百倍流式引擎

创建时间：2026-12-07

最后更新：2026-12-20（Item #593 `e10438` 补充指向 Accepted ADR 166 交叉引用：纯 Rust NSH 桌面壳以 `nsh-base::TextView` 与隔离无桥 `web_view_html` 承载四层渲染、KaTeX、Mermaid 与离线 HTML/SVG Canvas，本篇沙箱安全红线与原生决策卡边界保持不变）。前次 2026-12-10（Item #327 对齐 ADR 154 修订：用户对话线程改为原地无缝切换引擎 + 后台静默续接，仅单次 Worker Run 保持冻结；`::peer-canvas` 与 `report.md` 正文仍留在文件里，不内联进 ≤ 8 KB 静默摘要或 Matter 指针包。更早 2026-12-08 ADR 159。本文仍不登记已测帧时间。）

状态：Accepted（架构已定案。项目主人于 2026-12-07 批准 Peer 会话区渲染 2.0。Phase 1、Phase 2、Phase 3 的代码实现与发版验收进行中，待合入。页头 Accepted 只表示本架构决定已被接受。）

级别：A。新增会话区渲染分层、内联沙箱的安全边界、流式性能契约，以及 Desktop / iOS / Android 共用的块与画布指令。审批权限、Evidence、WorkspacePages 右侧全宽画布的所有权、全局 Evidence 账本和 ADR 155 的原生应用壳保持原契约。

源码审计基线：[Peer-Agent `origin/PeerAgent/dev/0.1.0` · `213953a46073b6c024985f6ae84d849730fd6b2e`](https://github.com/ly-ccx/Peer-Agent/tree/213953a46073b6c024985f6ae84d849730fd6b2e)。知识库基线为登记时的 `origin/main` `51878cbaa9a365a7de2be0d099df40563dcf7bc0`。诊断绑定该代码树。其后的开发线提交不自动改写本契约；实现候选要在自己的树上复核下列接缝仍然成立。本篇没有把后续提交里的未发布分支写成已完成。

> **2026-12-20 · 纯 Rust NSH 渲染落点交叉引用（Item #593 `e10438`）**：[ADR 166](./166-pure-rust-nsh-desktop-electron-retirement-and-cross-shell-upgrade.md) 在 `v0.2.0-rc.1` 移除 Electron 后，将本篇会话区四层渲染落地至纯 Rust `nsh-base::TextView`（流式增量 Markdown、CJK、原生 RaTeX/KaTeX 与主题驱动代码高亮）及按需隔离无桥 `web_view_html`（`incognito(true)` + `allow_navigation(vec![])` + 每帧 128-bit CSPRNG CSP nonce + `512 KiB` 上限，承载离线 HTML/SVG Canvas 与 Mermaid 缓存渲染）；审批、提问与权限决策卡继续 100% 由宿主原生绘制，本篇零联网/零同源/零宿主桥安全红线保持不变。

## 1. 现状诊断

Item #236 对上述代码树做了只读审计。本节只记录已经在该树上核对过的接缝。

### 1.1 会话气泡不能直渲 HTML、SVG、Mermaid 与 KaTeX

主会话的 `MarkdownMessage` 使用自研行扫描解析器。`markdownTypes.ts` 的 `MarkdownBlock` 只有七种静态块：`paragraph`、`heading`、`list`、`code`、`quote`、`table`、`rule`。围栏 `html`、`svg` 和裸 HTML 都落到 `code`。`codeHighlighter.ts` 把 `html`、`xhtml`、`svg`、`vue` 注册成 highlight.js 的 `xml` 别名，输出转义后的源码。仓库里没有会话气泡内的 KaTeX 或 Mermaid 渲染接缝。

仓库里唯一具备进程与源隔离的 HTML 沙箱是 `apps/desktop/electron/main/page-canvas-host.mjs`。它只服务 `page.get` 且 `format === html_canvas` 的页面，也就是右侧 WorkspacePages 画布，没有接入会话气泡。该宿主的已核对基线是：

| 基线 | 该提交中的事实 |
| --- | --- |
| 内层 iframe | `sandbox="allow-scripts"`，没有 `allow-same-origin`。另有 `referrerpolicy="no-referrer"`。 |
| 外层载体 | 右侧画布用隔离 partition 的 `<webview>`，再在访客文档里放入上述 iframe。`will-navigate`、下载、弹窗和权限请求均拒绝。 |
| CSP | `default-src 'none'; connect-src 'none'; style-src 'unsafe-inline'; script-src 'unsafe-inline'; img-src data:; base-uri 'none'; form-action 'none'; object-src 'none'; frame-src 'none'`。 |
| 体积 | `Buffer.byteLength(content) > 512 * 1024` 时返回 `PAGE_UNAVAILABLE`。 |
| 主窗口 | `apps/desktop/index.html` 没有内容安全策略。 |

`InlineInteractiveReplies` 只消费当前工作区宿主确认过的 `interactive-result://`。`@openuidev/react-lang` 运行在特权主 Renderer 的交互工作台（`InteractiveSurface.tsx`）。消息正文里的 HTML 围栏到不了这个组件。它不能充当任意 HTML 的执行面。[ADR 118](./118-openui-interactive-results-and-runtime-boundaries.md) 禁止在 OpenUI 运行时里执行任意 HTML 或脚本，本篇不放宽该禁令。

### 1.2 流式渲染与长会话的五重热路径

1. `useBotConversation.ts` 订阅 preload 的 `project-agent:activity`。每条活动事件直接 `setActivity`。这条路径上没有 16ms `requestAnimationFrame` 合批。
2. `streamingMarkdownSlot.ts` 已能给出稳定的已闭合块和未闭合尾部。`MarkdownMessage` 在收到 `openSlot` 时渲染 `ClosedMarkdownBlocks` 与 `OpenMarkdownTail`，并对未闭合围栏调用 `highlightClosedCode(..., closed=false)`，跳过高亮且不写 LRU。该槽经 `AssistantContent` 挂在旧转录 `ChatSurface`。主会话 `BotConversation`、`ContinuousReply`、`ReplyBubble`、`BotNarration` 调用 `MarkdownMessage` 时都不传 `openSlot`。
3. 因此主会话生长中的代码围栏走闭合高亮路径。`highlightCode` 在主线程同步调用 highlight.js，缓存键是语言加整段源码。源码每变一次就缓存未命中，并重新高亮整段。未闭合跳过只存在于已经传入 `openSlot` 的路径。
4. `conversationWindow.ts` 的默认 `virtualizeAfter` 为 40 行。消息行没有 `content-visibility: auto`。长代码块、大表格和未来的内联画布不能按内容重量提前开窗。
5. `useConversationWindow.ts` 已用 `ResizeObserver` 和一帧一计的 `requestAnimationFrame` 调度测量，但回调不读取 `ResizeObserverEntry.borderBoxSize`。每次测量对全部可见的 `[data-conversation-row]` 同步调用 `getBoundingClientRect()`。流式长高期间这是整表强制同步布局。

这五条合在一起，构成「能力上不能直渲富媒体、速度上主线程被整段快照和高亮反复占住」的根因。Phase 1 先拆速度，Phase 2 再加直渲。两段都不把当前代码树的行为改写成已经达标。

## 2. 四层异构会话渲染

会话正文按块落入四层。层号是契约，不是组件文件名。同一块只属于一层。审批、提问和权限决定永远停在 Layer 1。不可信的可执行 HTML 只进入 Layer 2 的隔离沙箱。

### 2.1 Layer 0 · 极速增量富文本

Layer 0 渲染可信的展示标记，不执行文档里的脚本。

- 标题、列表、表格、引用、分割线。表格保持水平滚动，单元格文本可以复制。
- 代码块。已闭合块交给 §3 Cut 2 的 Worker 高亮，并按内容哈希做块级缓存；实现可以再缓存未改动的行。未闭合围栏保持等宽纯文本。
- 数学。行内 `$...$` 与块级 `$$...$$` 懒加载 KaTeX。公式解析失败时保留源文本。KaTeX 不取得网络、宿主或文件系统能力。
- Mermaid。流程图、时序图和架构图懒加载，在离屏表面或 Worker 中渲成静态 SVG。输出经净化后才进入气泡。净化去掉脚本、事件处理和会发请求的外部引用。Mermaid 源图不在会话里执行脚本。
- 静态 SVG。Layer 0 只预览净化后的静态 SVG。带脚本、事件处理或可执行 `foreignObject` 的 SVG 留在源码，或在满足 §2.3 启发式时升到 Layer 2。

Layer 0 的增量身份沿用 `streamingMarkdownSlot.ts` 的已闭合块。已闭合块的引用在后续 token 到来时保持稳定，跳过重解析和重渲染。

### 2.2 Layer 1 · 跨端原生声明式交互卡

下列表面直接触发宿主动作或权限决定，由 Desktop React、原生 iOS SwiftUI 和原生 Android Compose 绘制。三端消费 `peer-client-core` 的同一份卡片 schema。键盘焦点、读屏名称和点击命中都落在原生控件上。

- 审批卡：`approval`、`plan_approval`。
- 提问拍板卡：`question`。
- 状态卡与停止卡。
- 任务书内联行。
- 已经过 schema 校验的 OpenUI / A2UI 声明式组件。

硬约束：这些卡不得放进 Layer 2 的 HTML 沙箱，也不得靠沙箱里的 `postMessage` 完成批准、拒绝、停止或提问答复。点击卡片只调用既有宿主入口。卡片的出现、消失和结果文本都不能冒充权限、执行成功或 Evidence。[ADR 118](./118-openui-interactive-results-and-runtime-boundaries.md) 的 `interactive-result://` 仍是宿主已确认的结构化交互结果的唯一内联入口。模型正文里的声明式卡片必须先变成宿主校验过的卡片记录，才能绘制。

### 2.3 Layer 2 · 会话内联沙箱 HTML 画布

Layer 2 让不可信、自包含的 HTML 或 SVG 在气泡里执行，同时把宿主、网络和文件系统留在沙箱外面。右侧全宽 WorkspacePages 画布继续存在。内联层复用它的安全基线，并增加会话场景必须有的主题、高度和冻结规则。

#### 两条入口，一块画布

1. 首选是文件引用指令，单独占一行：

   ```text
   ::peer-canvas{file="..." title="..." height="auto"}
   ```

   `file` 必填，是工作区或指定 scratch 授权目录内的相对路径。`title` 可选，只作纯文本标题。`height` 可选，缺省 `auto`；显式像素仍要经过下面的高度门禁。Bot 或 Worker 把完整、自包含、不超过 512 KB 的 HTML 写入该文件，正文只留这一行。这样对话上下文不被整页 HTML 撑开，流式生成不被大段标记阻塞，文件可以复用和持久化，Peer、Codex、Claude 与 ACP 都只需要原样保留这一行。~~[ADR 154](./154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md) 的显式交接包不超过 8192 字节 UTF-8。交接包携带这一行指令、文件身份和内容摘要，不内联 HTML 正文。~~ 2026-12-08 ADR 159：Matter/Worker Run 交接包携带文件相对路径与 SHA-256，不内联 HTML 或 `report.md` 正文。2026-12-10 Item #327：用户对话线程改为原地无缝切引擎后，外部引擎首轮静默拼入的 `≤ 8 KB` 脱敏可读上下文摘要同样只保留指令/文件引用，不内联整页 HTML 正文。会话转录仍保存用户可见的原文；缺正文时从已授权文件读取，不从模型记忆补造页面。

2. 兼容入口是已闭合的 `html` 或 `svg` 围栏。流式未闭合阶段显示源码或轻量骨架，不挂 iframe。闭合后，同时满足下面条件才升级出顶栏：围栏语言是 `html` 或 `svg`；正文不超过 512 KB；并且要么信息串含显式标记 `canvas`，要么通过「有效文档 / 独立视觉」启发式。启发式对 `html` 要求去掉首尾空白后以 `<!doctype html`、`<html` 或 `<svg` 开头（ASCII 大小写不敏感）；对 `svg` 要求存在单一顶层 `<svg`。不满足的围栏保持代码块，可以复制。

升级后的顶栏是 Frost v2 的无硬框分段，选项为 `预览`、`源码`、`全宽`。激活项是纯色块，使用现有语义 token，不新造一套颜色，也不加硬描边外框。流式闭合后默认可停留在源码；产品设置可以把默认改成展开预览。单条消息随时切回源码并复制。`全宽` 把同一份画布文件交给右侧 Work Panel，不重新生成文档。

Phase 2 的这套可见表面遵守主人 2026-12-01、2026-12-04、2026-12-07 的审美铁律：主理人先交出 1:1 Frost v2 高保真交互稿，主人签收之后才写对应的渲染代码。Phase 1 不改变像素。

#### 安全红线

内联沙箱继承 `page-canvas-host.mjs` 的拒绝默认，并补上会话内联需要的图像和字体来源。规范 CSP 是下面这一整句。它包含本次批准的 `img-src data: blob:` 与 `font-src data:`，并保留审计基线里已经更严的 `base-uri`、`form-action`、`object-src`、`frame-src`。实现不得删掉其中任何一条来“对齐”更短的子集。

```text
default-src 'none'; connect-src 'none'; img-src data: blob:; style-src 'unsafe-inline'; script-src 'unsafe-inline'; font-src data:; base-uri 'none'; form-action 'none'; object-src 'none'; frame-src 'none'
```

- iframe 的沙箱属性只有 `allow-scripts`。同一元素不得出现 `allow-same-origin`、`allow-top-navigation`、`allow-popups`、`allow-forms`。表单不能把数据提交到沙箱外；CSP 的 `form-action 'none'` 与这个限制同时生效。
- 零外网请求，零向宿主偷发数据，零访问宿主 IPC、preload 和文件系统。`connect-src 'none'` 覆盖脚本发起的网络。
- 单画布硬上限 512 KB，按 UTF-8 字节计。超限的文件和围栏保持源码或错误态，不截断后执行。
- 文件引用只接受工作区根或指定 scratch 授权目录内的规范化路径。宿主做真实路径规范化，拒绝 `..`、越出授权根的绝对路径，以及指向授权根之外的符号链接。沙箱不接收文件系统路径。
- 本地图片由宿主在边界校验后转成 `data:` 或隔离的 `blob:` 再注入。沙箱不得使用 `file://`。
- Desktop 主窗口 `apps/desktop/index.html` 补上基础 CSP。会话气泡里的画布使用沙箱 iframe，不使用可导航的 `<webview>`。一条消息一个画布 iframe。右侧全宽画布可以继续走现有 page canvas 宿主，但不得因为内联预览再叠一个可导航访客。

Layer 2 的宿主到沙箱消息只用于主题同步。沙箱到宿主的 Layer 2 消息只用于高度报告。其他消息类型丢弃。Layer 3 的动作桥是单独通道，见 §2.4。

#### 体验桥

- 主题。宿主注入 `<style data-peer-theme>`，并用 `postMessage` 同步 `tokens.css` 里 Paper 与 Obsidian 的语义变量：背景、主次字色、分割线、中性强调色、字体栈、圆角。用户切换主题时，沙箱内页面在同一次更新里改色，不先闪一帧旧主题。
- 高度。沙箱内置小于 1 KB 的引导脚本。`ResizeObserver` 节流后发送 `{ type: 'peer-canvas:resize', height }`。宿主只接受有限数值。合法区间是 80px 到 1600px。低于 80px 时容器保持 80px；高于 1600px 时容器停在 1600px，由 iframe 内部滚动，或由用户显式展开。容器高度只跟已校验的值走，气泡外不再出现第二根纵向滚动条。
- 懒挂载。`IntersectionObserver` 以视口上下各 400px 为根边距。进入该范围才创建 iframe。离开之后，若活跃实例将超过 6 个，就把最久不可见的实例冻住，或换成记住高度的轻量占位。占位保留上次校验高度，避免阅读位置跳动。单会话内嵌 20 个交互画布时，滚动与流式的目标是稳定 60–120 FPS。这是 Phase 2 的测量目标。
- 弹出。顶栏 `全宽` 用同一文件身份和同一修订打开右侧 Work Panel Canvas，不重新生成，不另写一份副本。

### 2.4 Layer 3 · MCP Apps 与受控动作桥

Layer 3 对齐 MCP Apps（SEP-1865）：外部 MCP Server 和 Peer 内置工具可以返回 `ui://` 资源，在沙箱里跑交互微应用。沙箱与宿主之间的双向通道是 JSON-RPC over `postMessage`。反向动作，包括写文件、执行、批准和任何副作用，都要经过宿主的 `PermissionGate` 与 `BotAccessPolicy`。桥本身不签发授权。未知方法、过期代次和与当前卡片身份不符的请求直接拒绝。

Layer 3 仍使用 §2.3 的沙箱、CSP、体积、路径和懒挂载限制。它不把 Layer 1 的审批卡搬进 `ui://`。

## 3. 五刀流式提速

五刀是速度契约。前三刀构成 Phase 1，不改可见样式。第四刀与 Layer 2 一起落地。第五刀是 Phase 3 的协议演进。在第五刀之前，客户端仍可能收到整段活动快照，但必须先按第一刀合批。

### 3.1 Cut 1 · 帧合批、主会话增量槽、未闭合语法稳态

- `useBotConversation` 对 `project-agent:activity` 做 16ms 帧合批。空闲时的第一条事件立即冲刷，首字不等待一帧。同一帧里的后续快照只保留最新一份，一帧最多一次提交。
- `ContinuousReply`、`ReplyBubble`、`BotNarration` 把 `openSlot` 传入 `MarkdownMessage`，接上 `ClosedMarkdownBlocks` 与 `OpenMarkdownTail`。已闭合块身份稳定，跳过重解析和重渲染。
- 视图层增加流式未闭合语法的稳态化，做法同类 `remend`：只为展示温和补全未闭合的 `**`、`*`、`__`、`~~`、行内代码、链接和表格行。它不补闭合围栏，不发明 HTML 标签，不改写已保存的模型原文。转录里的字节仍是模型输出。

### 3.2 Cut 2 · 高亮离开主线程

新增专用代码高亮 Web Worker。生产路径同时覆盖 Electron Renderer。Vitest 与 Node 使用明确的降级：可以同步高亮或退回纯文本，但测试降级不是桌面生产路径。

已闭合代码块异步提交 Worker。主线程先画零开销纯文本，并用锁定的等宽行高占住高度，避免高亮 HTML 换入时跳动。Worker 返回后在原节点换入高亮结果。缓存是 LRU，键是语言与文本的哈希。未闭合流式围栏不提交高亮。这样主会话写代码时不再每帧在主线程同步重跑 `hljs.highlight`。闭合前的重复高亮复杂度从随整段长度增长的二次扫描，收成「不扫描」。

### 3.3 Cut 3 · 更早开窗、跳过屏外布局、按行测量

- 收紧 `virtualizeAfter`。长代码块、大表格和内联画布按内容重量提前进入窗口化，不必等满 40 条短消息。
- 消息行使用 `content-visibility: auto`，并用 `contain-intrinsic-size` 记住高度。视口外子树不做布局和绘制。
- `useConversationWindow.ts` 优先消费 `ResizeObserverEntry.borderBoxSize`，只更新发生变化的那一行。流式长高期间不再每帧对全部可见行调用 `getBoundingClientRect()`。宽度变化导致的阅读位置修正仍只作用于当前锚点行。

### 3.4 Cut 4 · 内联画布的并发上限

与 §2.3 的 `IntersectionObserver` 共用活跃实例池。同时活着的内联 iframe 不超过 6 个。超出的离屏画布冻结或换成等高占位。长对话里的多个画布因此有内存和帧率上界。

### 3.5 Cut 5 · 稳定块身份与增量补丁

Phase 3 把 `project-agent:activity` 从整段活动快照演进为稳定 `block_id` 加增量 `BlockDelta`。操作四种：`append_text`、`close_block`、`attach_canvas`、`upsert_card`。跨进程 JSON-RPC 和前端应用补丁的热路径都按块成为常数时间。未知 `block_id` 的 `append_text` 创建该块；重复的 `close_block` 幂等。`upsert_card` 只更新 Layer 1 的宿主卡片，不把卡片载荷送进沙箱。旧客户端在协议版本完成迁移前继续接受整段快照，并由 Cut 1 合批。

## 4. 三阶段与验收指标

指标是实现候选的验收目标。本篇登记时没有这些基准的测量结果。

| 阶段 | 交付 | 离开条件 |
| --- | --- | --- |
| Phase 1 · 纯提速 | Cut 1、Cut 2、Cut 3。零视觉改动。 | 自动化基准：500 行流式代码块，以及 200 条重型历史。主线程单帧 P95 ≤ 8ms，相对本审计基线至少 10 倍到 30 倍。滚动和流式输出稳定不低于 60 FPS。现有会话像素与交互无回归。 |
| Phase 2 · 内联直渲 | 先有主人签收的 1:1 Frost v2 交互稿，再落地 Layer 2 与 Layer 0 的懒加载 Mermaid、KaTeX。含 `::peer-canvas`、围栏顶栏、沙箱红线、主题桥、自动高度、懒挂载和 Cut 4。 | 安全红线有单测：无 `allow-same-origin`、无网络、无路径穿越、超限不执行。Paper 与 Obsidian 做像素验收。设计稿未签收时，本阶段的可见表面不开工。 |
| Phase 3 · 生态与协议 | Layer 3 的 `ui://` 与 JSON-RPC 桥，Cut 5 的块增量，以及 iOS / Android 对 Layer 0、1、2 的呈现。 | 反向动作在未授权时计数为 0。移动端要么证明与 §2.3 等价的离线沙箱，要么显示 §5 的降级卡。协议迁移期间旧快照仍可显示。 |

回退时关闭内联 iframe 和 Worker 高亮，会话回到纯文本与现有同步高亮。已写入的画布文件保留。不删除转录，不把沙箱执行过的页面改记成已批准动作。

## 5. 三端同一契约

`::peer-canvas` 与 `BlockDelta` 是跨端契约。Desktop Electron、原生 iOS SwiftUI、原生 Android Compose 识别同一行指令和同一块 schema。

Layer 0 在移动端可以降级为原生富文本：代码保持等宽，数学和 Mermaid 在能力不足时显示源码或静态图。Layer 1 必须是各端原生控件。Layer 2 在移动端使用断网、离线、不可导航的受限沙箱预览，iOS 可以是单个 WKWebView，Android 可以是单个 WebView，限制与 §2.3 相同。证明不了隔离时，显示原生降级卡：标题、源码摘要，以及在桌面打开的动作。

这层预览不是应用壳。[ADR 155](./155-native-mobile-apps-shared-rust-client-core-and-zero-trust-multi-host-remote.md) 禁止用 Mobile PWA 或 WebView 套壳替代原生 App。移动端的画布预览只承载一份已授权文档，不承载导航、登录或审批。

## 6. 与既有决定的关系

本篇是增量扩展，不整篇取代下列决定。

| 既有决定 | 本篇怎么接 |
| --- | --- |
| [ADR 134](./134-sidebar-tasks-fullwidth-workspace-and-composer-touchbar.md)、[ADR 135](./135-editorial-cat-avatars-inline-worker-stream-and-pluggable-cli-executors.md) | 会话区的 Frost v2 交互与视觉继续以这两篇为桌面信息架构基线。本篇只增加气泡内的四层渲染和围栏顶栏。不恢复主对话顶栏任务书条，也不把任务总账移回会话。 |
| [ADR 147](./147-unified-matter-dossier-default-intake-and-verified-closure.md)、[ADR 148](./148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md) | 任务书与右侧工作现场保持原所有权。`html_canvas` 全宽页继续由 WorkspacePages 持有。本篇把同一安全沙箱泛化到会话内联，并允许弹出到右侧同一画布。不废除右侧全宽画布。 |
| [ADR 118](./118-openui-interactive-results-and-runtime-boundaries.md) | `interactive-result://` 与 OpenUI 特权渲染器保持原边界。任意 HTML 不进入该渲染器。 |
| [ADR 87](./87-user-turn-live-process-presentation.md) | 过程时间轴、连续回复和「全部事件」开关仍归 ADR 87。本篇不把执行过程画进 HTML 沙箱。 |
| [ADR 149](./149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md) | 网页执行仍走 Rust CDP。画布 HTML 是不可信展示，不是浏览器工具，也不能发外网请求。 |
| [ADR 154](./154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md) | ~~单线程或单个 Run 仍锁定执行引擎。跨引擎交接包不超过 8 KB UTF-8，画布正文留在文件里。~~ 2026-12-08 ADR 159：Matter 交接包不超过 8192 字节 UTF-8，只含路径与 SHA-256。2026-12-10 Item #327：用户对话线程废除强锁定并改为原地无缝切换引擎 + 后台静默续接（仅单次后台子 Worker Run/Attempt 冻结引擎）；静默摘要（≤ 8 KB）与 Matter 指针包均不内联画布正文与 `report.md`。 |
| [ADR 155](./155-native-mobile-apps-shared-rust-client-core-and-zero-trust-multi-host-remote.md) | 移动应用壳保持原生。Layer 2 的系统 WebView 只作单文档离线预览。 |
| [ADR 156](./156-os-level-execution-sandbox-and-deterministic-hooks.md) | OS 执行沙箱约束命令进程。iframe 沙箱约束不可信页面。两者不互相替代，也不共享放行名单。 |
| [ADR 157](./157-computer-use-hybrid-cua-driver-and-peer-control-plane.md) | 画布内的点击不是 OS 桌面操作。Computer Use 仍只走 ADR 157 的授权、租约和熔断。 |

体验规范仍以 [产品体验标准](../specifications/peer-product-experience-standard.md)、[人机交互契约](../specifications/peer-human-agent-interaction-contract.md)、[动效](../specifications/motion-system.md) 和 [过渡](../specifications/transition-system.md) 为准。高度动画只发生在单个画布容器上，可被打断，并服从减少动效。动效结束不表示沙箱、权限或执行已经成功。

## 7. 尚未发生的事

截至本篇写入：Phase 1 的帧合批、Worker 高亮和测量改造没有作为已验收候选合入；Phase 2 的 1:1 交互稿没有主人签收记录，内联沙箱也没有会话气泡实现；Phase 3 的 `ui://` 桥、`BlockDelta` 和移动端画布预览没有实现。§4 的毫秒、倍数和帧率是目标，不是本知识库提交的实测值。后续代码 PR 必须把自己的证据绑定到当时的代码树，不能引用本篇的 Accepted 代替基准或像素验收。

<a id="adr159-revision-2026-12-08"></a>

## 2026-12-08 · ADR 159：报告的渲染层

[ADR 159](./159-matter-first-collaboration-bus-and-file-backed-handoff.md) 的 `report.md` 使用本节 Layer 0。可执行 HTML/SVG 使用 Layer 2，沙箱只有 `allow-scripts`。审批、提问、停止和验收按钮留在 Layer 1。本节不因这份报告放宽网络、`file://` 或 `allow-same-origin`。

<a id="item-327-seamless-runtime-switch-2026-12-10"></a>

## 2026-12-10 · Item #327 修订：对话原地切引擎下的画布边界

[ADR 154 · 2026-12-10 Item #327 修订](./154-equal-multi-runtime-manifest-heterogeneous-workers-and-zero-leak-release-gates.md#item-327-seamless-runtime-switch-2026-12-10) 废除用户对话级引擎强锁定与拆分只读新线程，改为原地无缝切引擎与后台静默上下文续接（单次后台子 Worker Run/Attempt 仍冻结引擎）。本篇四层渲染、安全红线（仅 `sandbox="allow-scripts"`、零网络、零 `file://`、零 `allow-same-origin`、审批与决策卡留在 Layer 1）和五刀流式提速保持不变。对话内原地切引擎时，外部引擎首轮静默拼入的 `≤ 8 KB` 脱敏可读上下文摘要只携带 `::peer-canvas` 指令或受权文件引用，不内联画布 HTML/SVG 正文，也不把沙箱页面状态冒充为宿主授权。
