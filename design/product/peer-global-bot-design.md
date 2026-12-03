# Peer 全局 Bot · Frost v2 与 Native TUI 2.0

创建时间：2026-12-03

最后更新：2026-12-03

状态：Item #138 `e1906` 的产品决定已接受，像素标尺和交互为 Peer-Agent 实施与验收规格。

默认名 **Peer**。它在安装后的第一个对话里承接通用问题和跨项目查询，用户也可给它换名、换头像或从列表隐藏。涉及项目创建或绑定时，先在当前对话说明对象与范围，等待明确的单次批准，完成后交还一个可选的打开入口。[ADR 146](../../knowledge/decisions/146-builtin-global-peer-bot-and-cross-project-concierge.md) · [Frost 统一设计](./peer-frost-unified-design.md) · [任务书与工作现场设计](./peer-matter-brief-and-work-panel-design.md)

> RC.51 衔接。全局 Peer 对话由同事工作台的总管首页承载。D1 接续空闲壳与顶栏组合，继续沿用显隐/置顶、连接、原代建审批与身份。 [ADR 148](../../knowledge/decisions/148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md) · [Desktop / Native TUI 2.0 设计](./peer-persistent-workspace-2-0-design.md)

## 1. Desktop 标尺与主题

默认字号、100% 缩放按 CSS px 核对。字体、表面、焦点、选择和控件消费已存在的 Frost token。下表是 Peer-Agent 固定基线的默认 Frost 值，用于截图和计算样式核对。组件不可硬写这些色值，其他已支持的主题通过同一语义接口渲染。[Desktop 默认浅色 token](https://github.com/ly-ccx/Peer-Agent/blob/12612ab652c65aaab3bfcd89b2ac35109286864b/apps/desktop/renderer/src/styles/tokens.css#L97-L174) · [默认深色 token](https://github.com/ly-ccx/Peer-Agent/blob/12612ab652c65aaab3bfcd89b2ac35109286864b/apps/desktop/renderer/src/styles/tokens.css#L516-L587) · [Frost A × G 规范](../../knowledge/specifications/peer-product-experience-standard.md#411-peer-frost-v2-a--g-哑光表面与门禁契约2026-11-24-生效)

| 语义和 token | Obsidian 深色 | Paper 浅色 |
|---|---|---|
| 侧栏 `--chrome-raised` | `#151518` | `#EFEFF1` |
| 分隔/静态描边 `--chrome-hairline` | `rgba(255,255,255,.085)` | `rgba(0,0,0,.085)` |
| 普通 hover `--chrome-glass-hover` | `rgba(255,255,255,.06)` | `rgba(0,0,0,.048)` |
| A 级选中 `--chrome-glass-row-active` | `rgba(255,255,255,.09)`，侧栏组合沿现有暗色混合，以 `--paper-active: #2E2E34` 为底 | `rgba(255,255,255,.82)` |
| A 级边界 `--chrome-glass-row-border` | `rgba(255,255,255,.09)` | `rgba(0,0,0,.075)` |
| 内联卡 `--paper-raised` / 路径和轻表面 `--paper-hover` | `#212125` / `#26262B` | `#FFFFFF` / `#F2F2F5` |
| 主字 `--graphite-base` / 次字 `--graphite-soft` | `#F2F3F5` / `#A1A5AE` | `#1A1B1E` / `#585B64` |
| G 级主按钮 `--chrome-keycap-bg` / `--chrome-keycap-fg` | `#E6E8EC` / `#121316` | `#1A1B1E` / `#FAFAFB` |
| 键盘焦点 `--ui-focus-color`（`--azure-seal`） | `#5D9CBF` | `#3B7FAB` |
| 待决定 `--state-warning`（`--bot-tone-amber`） | `#E4BE68` | `#8D650C` |
| 初始头像纸面，既有靛蓝主题 | `#243150` | `#DFE8FF` |

正文 14 px、配置与按钮 13 px、元信息 12 px、卡片标题 16 px，分别复用 `--ui-font-body`、`--ui-font-control`、`--ui-font-meta`、`--ui-font-heading-sm`。标题和身份 600，说明 400、短标签和操作 500 至 600。代码/路径用 `--font-mono`。键盘使用共享焦点环 2 px / 外偏 3 px，必要控件及状态线索在实际合成表面达到 3:1，普通文字 4.5:1，主 CTA 7:1。内容用平面原色。禁止 emoji、霓虹渐变、顶部白高光、蓝色大面积填充和装饰性标牌。

## 2. 侧栏与头像

- **结构。** 复用 `BotList` 的搜索、滚动、分组和 `BotRow` 的激活语义。置顶时在搜索/列表控件下、项目列表前放一行。用与列表行外边等齐的 1 px `--chrome-hairline` 分隔，上下各 8 px；项目区无内容时仍与「新建／绑定项目 Bot」分隔。有滚动时，默认置顶行在项目列表滚动容器之外，窄高窗口仍保留项目区滚动。取消置顶后归入相同时间排序并去掉专用分隔。隐藏后没有空壳或占位。搜索时使用现有匹配语义，隐藏偏好仍有效。普通项目之间的排序与展开身份由原列表持有。
- **几何。** 全局行以基线 `bot-list.css` 的 `36px minmax(0,1fr) auto` 和 10 px 列距为准。行高最小 56 px，内边距 9 px / 8 px，预留 1 px 透明边界，圆角 `--ui-radius-panel`（16 px）。同一全局行的 hover、焦点和选中维持这组几何。名称行 13.5 px / 600，预览或元信息 12 px / 400、上距 2 px；没有消息时用「全局助手 / Global assistant」。长名省略并提供完整可访问名称。优先保住名称和状态，窄列再省略时间。A 级选中沿现有深色 mix、边界和轻阴影，点中、打开和键盘聚焦各由真实状态表达。
- **身份。** 复用共享 `PeerIcon` 的 `globe`（14 px，`--graphite-soft`）在行尾做单个低调身份标记，无胶囊底。固定区位置表达置顶，读屏名称补全「全局助手，已置顶」，混排时省略置顶词。图标只作辅助，隐藏于无障碍树。复用列表箭头和 Enter；Tab 可到列表及其项目创建动作。键盘清楚区分高亮和当前已打开项。
- **头像。** 默认使用 `{ kind:"generated", shape:"star", color:"#6474e5", variant:0, head:"none", neck:"moon", backdrop:true }`。`star` 是银猫毛色，专属默认组合由银猫、靛蓝纸面及月亮衣饰辨认。沿已有 SVG 的 `viewBox="0 0 100 100"` 与 `translate(-8, 12) rotate(19 42 62)` 斜探姿态。侧栏 36 × 36 px、圆角 `--ui-radius-avatar`，主回复生成头像 28 × 28 px，自定义图片 32 × 32 px。生成头像使用现有工坊 8 毛色 × 8 底色 × 8 头饰 × 7 颈饰（3,584 组合）及原有本机图片选择/校验。改名、换装与用照片后全局身份指标仍来自 `kind`，头像不会回滚到默认。[侧栏行样式](https://github.com/ly-ccx/Peer-Agent/blob/12612ab652c65aaab3bfcd89b2ac35109286864b/apps/desktop/renderer/src/project-agent/styles/bot-list.css#L512-L570) · [头像尺寸](https://github.com/ly-ccx/Peer-Agent/blob/12612ab652c65aaab3bfcd89b2ac35109286864b/apps/desktop/renderer/src/project-agent/styles/bot-list.css#L792-L801) · [毛色、主题与旧档解析](https://github.com/ly-ccx/Peer-Agent/blob/12612ab652c65aaab3bfcd89b2ac35109286864b/apps/desktop/renderer/src/project-agent/botCatParts.ts#L63-L115) · [19° 插画](https://github.com/ly-ccx/Peer-Agent/blob/12612ab652c65aaab3bfcd89b2ac35109286864b/apps/desktop/renderer/src/project-agent/BotAvatar.tsx#L136-L181)

## 3. 首次使用、顶栏与设置

### 3.1 对话内连接模型

冷启动选中 Peer 后，顶部身份、列表和 Composer 用真实会话身份挂载。仅在 Peer 的新对话且当前无可调用模型时，在对话阅读列展示「连接一个模型 / Connect a model」内联卡。正文「连接后即可和 Peer 对话。 / Connect a model to start chatting with Peer.」随本地化。项目区独立提供低强调的「新建／绑定项目 Bot」，无前置 folder picker。

卡片距顶栏下内容起点 32 px，居中于阅读列，宽 `min(440px, var(--bot-column-width))`。内容 20 px 内边距，16 px 圆角，1 px 发丝边，哑光 `--paper-raised`。标题 16 px / 600、行高 22 px，正文 14 px / 1.5，间距 8 px，按钮上距 16 px。一级按钮「连接模型」高至少 36 px，左右 14 px，10 px 圆角、G 级实色。错误反馈距表单 8 px，使用普通文本及对应状态色，不另叠外层弹窗。窄列填满阅读列，极窄时内距 16 px 且整行按钮可换行。

点击后在同一对话的卡槽打开现有模型渠道连接表单接缝。渠道选择后按支持方式显示 API Key 或 OAuth，复用现有渠道校验、凭据库及 OAuth 状态。API Key 使用密码输入，只向凭据存储提交，禁止进入聊天、草稿或诊断。OAuth 经用户触发打开认证浏览器，等待真实可用模型回执。连接期间保留可编辑草稿，发送控件等待模型真实可用并说明原因；失败或取消保持该线程与修正入口。成功回执一到即可发送，卡片至多 120 ms 局部淡出，先让 Composer 承接可用状态。若焦点在移除的卡内，归 Composer；用户已在其他控件或上滚阅读时保持其焦点和锚点。禁止自动发送草稿或重挂整个对话。配置已有效的首启跳过卡片。[现有 onboarding 分支](https://github.com/ly-ccx/Peer-Agent/blob/12612ab652c65aaab3bfcd89b2ac35109286864b/apps/desktop/renderer/src/project-agent/BotListShell.tsx#L1011-L1041) · [模型设置入口](https://github.com/ly-ccx/Peer-Agent/blob/12612ab652c65aaab3bfcd89b2ac35109286864b/apps/desktop/renderer/src/app/components/SettingsPage.tsx#L185-L231) · [阅读列](https://github.com/ly-ccx/Peer-Agent/blob/12612ab652c65aaab3bfcd89b2ac35109286864b/apps/desktop/renderer/src/project-agent/styles/bot-conversation.css#L1-L17)

### 3.2 会话和设置

| 位置 | 规格 |
|---|---|
| 对话顶栏及 Composer 工具行 | 保持名字、头像、设置入口和实际 Work Panel 状态。全局不显示项目目录及 README 熟悉卡。非 Git 根不挂载 Git 分支胶囊或轮询。基线分支胶囊由 `BotConversationComposer` 装配，Work Panel 亦有独立 Git 读取，两处按同一 Core 能力状态关停。 |
| Bot 详情 → 设置 | 外观组保留名称与头像工坊。在外观组下新增「侧栏 / Sidebar」组，按「在侧栏置顶」「在侧栏隐藏」排序，后者对应 `!globalBot.visible`。隐藏时保留原置顶值，置顶控件禁用并说明「恢复显示后可调整」。移除目录路径、换绑、归档和删除控件；保留「新开对话」作为无损入口。 |
| 全局设置 → 通用 →「机器人」组首部 | 在现有机器人组首行放「在侧栏显示全局 Bot / Show global bot in sidebar」，下一行为「置顶全局 Bot / Pin global bot」。显示开关始终可达，即使没有其他项目或全局已隐藏。说明「隐藏会保留对话与文件」。同一持久快照驱动两端和两处开关。 |
| 全局 Bot → 记忆 | 以「用户记忆 / User memory」解释范围，提供通用设置的总开关入口及此 Bot 的停用状态。关闭或只读受限时给出有效原因和当前允许的治理动作。无项目手册或项目记忆筛选器。 |

开关沿共享设置行，高至少 38 px，标签到开关最小 12 px，可换行。保存中保留原状态和明确回执，冲突重读并显示未应用原因，成功才更新排序/显隐。已打开的 Peer 可以继续对话。隐藏令列表内当前可聚焦行移除时，聚焦最近邻项目行或创建按钮，已打开工具卡和工作区不因列表变动重新挂载。[通用设置已有机器人组](https://github.com/ly-ccx/Peer-Agent/blob/12612ab652c65aaab3bfcd89b2ac35109286864b/apps/desktop/renderer/src/app/components/GeneralPanel.tsx#L184-L236) · [设置抽屉](https://github.com/ly-ccx/Peer-Agent/blob/12612ab652c65aaab3bfcd89b2ac35109286864b/apps/desktop/renderer/src/project-agent/drawer/BotSettingsTab.tsx#L134-L224) · [分支胶囊装配](https://github.com/ly-ccx/Peer-Agent/blob/12612ab652c65aaab3bfcd89b2ac35109286864b/apps/desktop/renderer/src/project-agent/conversation/BotConversationComposer.tsx#L100-L115) · [工作现场 Git 查询](https://github.com/ly-ccx/Peer-Agent/blob/12612ab652c65aaab3bfcd89b2ac35109286864b/apps/desktop/renderer/src/project-agent/state/useBotWorkPanelGitStatus.ts#L15-L66)

## 4. 创建项目的直接审批与交还

卡片绑定当前 `approvalId / turnId / toolCallId`，使用 `CardView` 和 `DirectApprovalReview` 的直接 lane。只在真实待决定时显示，位置在正在产生的回复或该轮回执下，不进入右侧 Work Panel 或 Bot 任务计数。用户收到简短可访问通知，当前焦点留在输入或浏览位置。Tab 按内容及操作顺序可达，键盘激活只能提交当前有效对象。

| 元素 | 默认尺寸与内容 |
|---|---|
| 卡身 | 沿 `.bot-card.bot-direct-approval`，宽不超过同一 `--bot-column-width`，内边距 14 px / 16 px，纵向 10 px 间距，`--ui-radius-sheet` 14 px，`--paper-raised` 和既有行阴影。 |
| 标题与状态 | 14 px / 600。「绑定项目目录？ / Bind project folder?」或「新建托管项目 Bot？ / Create a managed project bot?」。8 px 状态点、8 px 间距，文字「等待批准」承载事实。 |
| 路径 | 第一层显示「实际路径」的完整 canonical 路径。12 px 等宽，1.5 行高，2 px / 7 px 内距，8 px 圆角和 `--paper-hover`。短路径最大 280 px，长路径可换行占全宽。极长路径用可聚焦滚动预览（最大 180 px），全文可核验和复制，省略号不得成为唯一路径表示。避免整个对话横向滚动。 |
| 名称、头像与权限 | 头像预览 24 × 24 px，距拟用名称 8 px；名称 13 px / 600。下一行 12 px 显示「初始权限：使用本机前询问 / Initial access: Ask before local access」。短句「批准仅用于这一次创建」，无需打开技术参数即可理解影响。 |
| 动作 | 「仅此一次批准 / Approve once」「拒绝 / Deny」「取消本次请求 / Cancel request」。32 px 最小高度、8 px 横向间距、8 px 紧凑控件圆角。主按钮用 G 级键帽，拒绝用次级轻描边，取消用文字。窄窗换行，焦点顺序与 DOM 一致。没有会话级批准按钮。 |
| 直接过程 | 保留 `DirectProcess` 28 px 默认折叠步骤、8 px 圆角、10 px 水平内距和 6 px 图文间距。展开后按原调用显示准备、审核、真实结果和可达 Evidence。保存用户折叠意图。 |

审批按钮提交后显示「正在提交决定」，仅收到宿主回执才更新为已批准、已拒绝、已取消、已失效或仍待恢复。批准后显示「正在创建」直到标准落盘与 Evidence 结算。拒绝和取消保留只读卡片终态。过期、路径漂移、租约切换禁用旧决定；挂起和结果未知用来自 Core 的原因和恢复入口。再次展示以同一 `approvalId` 重接当前决定或明确出现新的提案。无效点击、超时和断联不能表示已执行。

收到已验证成功后，在回复或步骤下方 8 px 放「打开 <Bot 名> / Open <Bot name>」轻描边芯片。高至少 28 px，左右 10 px，圆角 `--ui-radius-chip`（8 px），文字 12 px / 500、箭头 `PeerIcon arrowRight` 14 px、间距 6 px。使用真实 UUID，名称为可访问文本。 `ALREADY_BOUND` 用同一芯片打开原项目，并显示「此目录已绑定」而非创建结果。过期引用或读取失败在原位说明。只有点击或键盘激活才导航，回退恢复 Peer 的草稿、锚点、步骤展开和焦点。重复事件不重复插卡，重连只读同一权威结果。[卡片装配](https://github.com/ly-ccx/Peer-Agent/blob/12612ab652c65aaab3bfcd89b2ac35109286864b/apps/desktop/renderer/src/project-agent/conversation/CardView.tsx#L140-L162) · [审批样式](https://github.com/ly-ccx/Peer-Agent/blob/12612ab652c65aaab3bfcd89b2ac35109286864b/apps/desktop/renderer/src/project-agent/styles/bot-direct-tools.css#L1-L104) · [步骤样式](https://github.com/ly-ccx/Peer-Agent/blob/12612ab652c65aaab3bfcd89b2ac35109286864b/apps/desktop/renderer/src/project-agent/styles/bot-direct-tools.css#L106-L136)

## 5. 动效与焦点连续性

- 行和控件的 hover/active 用共享 fast 120 ms、standard；置顶排序直接更新数据和位置，读位按 UUID 锚定。连接卡只在真实承接时淡出；覆盖设置抽屉和披露沿原有共享过渡，局部展开可用 medium 200 ms。审批主操作保持静态，无位移、弹跳或庆祝。
- 切 Bot、重连、主题切换和历史虚拟重挂载继续同一对象，静态重现卡与结果。连续操作走最新的有效代次，旧回执不得污染当前对象。读屏只播报状态变化，不重复播报工作线程输出。输入法候选优先；快捷键与 Escape 不替用户作权限决定。
- 减少动效和无动画 API 时即刻落在可交互终态；减少透明时用同语义实色。无整列换场、无倍速、无后台动画。焦点移回与可访问状态从提交和用户操作得出。[人机交互](../../knowledge/specifications/peer-human-agent-interaction-contract.md) · [动效体系](../../knowledge/specifications/motion-system.md) · [过渡体系](../../knowledge/specifications/transition-system.md)

## 6. Native TUI 2.0

### 6.1 入口与列表

交互式 `peer` 从已绑定项目打开对应 Bot，从无绑定目录打开可见的 Peer。显式 `peer --global` 可任何目录进入，即使已隐藏；`cwd` 不成为 Peer 的工作区。隐藏且隐式启动时进入 Bot 列表，保留显式项目绑定及恢复入口。非 TTY 保持 CLI 的原诊断路径，help/脚本读取不初始化身份。Native 截面按单元格验收，顶部一行标题，内容区、原状态行和输入行，Peer 不占用 Git 页脚格。

`Ctrl+B`（沿已存在的 F2 替代）打开列表选择器。置顶项第一行用现有左侧选择标 `>`，一格间距，常量 `[Global]` 加一格后是显示名。项目列表前占一行细分隔，宽度沿现有最多 72 列的规则。取消置顶跟随时间排序而保留 `[Global]`，隐藏后默认列表无此项、无分隔。↑/↓ 移动，Home/End 到可见首尾，Enter 显式打开，Esc 关列表并还焦。长名由显示宽度测量和 grapheme 边界省略，`[Global]` 与选择标优先保留。窄窗用单列，较宽时沿原 TUI picker。主题或其他宿主同步偏好时保留有效 UUID；已选行隐藏时移至邻近行，并保留会话草稿。

在 `Ctrl+P` 命令面板提供「全局 Bot 设置 / Global bot settings」，可从空列表访问。两行显示与置顶均共用 Core 快照，Space 或 Enter 显式切换，Esc 还焦，关闭显示不会终止正在读的对话。配置模型前在同一对话内提示「连接模型」，复用 F3 的模型入口增加连接动作。OAuth 走现有 `peer models auth` 及真实凭据回执，API Key 由原生凭据表单遮蔽输入，不出现在命令参数、shell 历史或对话输出。回执可用后在同一输入位继续。失败时保留草稿。[现有按键分流](https://github.com/ly-ccx/Peer-Agent/blob/12612ab652c65aaab3bfcd89b2ac35109286864b/crates/peer-cli/src/terminal/bot_shell/frost.rs#L88-L114) · [列表渲染](https://github.com/ly-ccx/Peer-Agent/blob/12612ab652c65aaab3bfcd89b2ac35109286864b/crates/peer-tui/src/bot_view.rs#L702-L773) · [CLI help 与模型授权入口](https://github.com/ly-ccx/Peer-Agent/blob/12612ab652c65aaab3bfcd89b2ac35109286864b/crates/peer-cli/src/main.rs#L63-L68)

### 6.2 决定、结果与无障碍

| 状态或按键 | 终端表达 |
|---|---|
| 等待 | 在当前对话的原生审批区显示一行有文字的「待批准」，以及动作、完整可滚动的 canonical 路径、名称、身份、头像描述及初始档位。默认头像用「银猫 · 靛蓝 · 月亮」文本，图片用「自定义头像」；无需解码色块或终端图片。 |
| 只批准一次 | 沿 once-only 的 `1` / `y` 明确提交。↑/↓ 与 PgUp/PgDn 浏览长路径及对象，状态行明确给出按键。Enter 的输入法提交、粘贴或按键重复不触发授权。只在有效当前提案及已完整渲染的可核验视口受理。 |
| 拒绝、取消与隐藏 | `3` / `n` 拒绝，`2` 取消，`Ctrl+C` 沿原停止/取消语义。Esc 或 F4 只收起 once-only 卡，F4 可重开，未决文字提示仍可见。关闭时归 Composer；开启时保留草稿并落到审阅起点。 |
| 极窄显示 | 小于 30 列或 10 行只给当前原因和扩大窗口、拒绝、取消或收起动作；在 resize 后重绘核验目标并复核提案，不能凭旧画面批准。 |
| 成功与打开 | 直接步骤保留实际结果及 Evidence，`打开 <Bot 名>` 作为该回复可选动作。使用命令面板列出当前对话最近有效的「打开项目 Bot」结果，↑/↓ 选择按 UUID 关联的项，Enter 才切换，Esc 退回原位。重复消息与断联不自动迁移焦点。 |

复用 `crates/peer-tui/src/frost/theme.rs` 的 `frost_palette` 和 `frost_ansi`。以下值以 truecolor / ANSI 256 色索引表示，运行时由 `ThemeScheme` 同一映射渲染。ASCII 回退允许用 `-` 作分隔，状态文字、`>` 选择标、`[Global]` 和快捷键均保留，屏幕阅读与高对比终端无需依赖颜色、圆角字符、SVG 或闪烁。路径文字可按宽度软换行，前导/尾随及 Unicode 分隔不改变批准的真实对象。[主题真源](https://github.com/ly-ccx/Peer-Agent/blob/12612ab652c65aaab3bfcd89b2ac35109286864b/crates/peer-tui/src/frost/theme.rs#L9-L113) · [ANSI 降级](https://github.com/ly-ccx/Peer-Agent/blob/12612ab652c65aaab3bfcd89b2ac35109286864b/crates/peer-tui/src/frost/theme.rs#L125-L146) · [一次性按键](https://github.com/ly-ccx/Peer-Agent/blob/12612ab652c65aaab3bfcd89b2ac35109286864b/crates/peer-cli/src/terminal/bot_shell.rs#L2575-L2695) · [F4 重开](https://github.com/ly-ccx/Peer-Agent/blob/12612ab652c65aaab3bfcd89b2ac35109286864b/crates/peer-cli/src/terminal/bot_shell.rs#L3036-L3048)

| TUI 语义 | Obsidian | Paper |
|---|---|---|
| `background` | `#141417 / 233` | `#F5F5F7 / 255` |
| `panel` | `#19191D / 234` | `#FFFFFF / 231` |
| `selection` | `#202026 / 235` | `#EFEFF3 / 255` |
| `text` / `text_soft` | `#ECEEF2 / 255` · `#9EA3B0 / 247` | `#17171B / 233` · `#555865 / 240` |
| `border` / `border_focus` | `#2A2A33 / 236` · `#4E5A72 / 60` | `#DFDFE7 / 254` · `#5570A8 / 61` |
| `warning` | `#E5B567 / 179` | `#9A6208 / 94` |

## 7. 验收与登记

Desktop Phase 2 用隔离数据和实际 Electron 捕获 Obsidian/Paper 标准桌面 1440 × 900，以及可用对话列 390 px 的窄态。两主题分别覆盖置顶/混排/隐藏恢复、空库连接卡/已连接、等待批准/长路径、真实成功/拒绝/失效，并核对 DOM `workspaceId` 归属、布局像素、计算样式、真实焦点、滚动和数据回执。另测大字号、键盘、IME、减少动效、缩放/透明切换和网络重连。观察零 Git 状态查询以及右侧零直接审批条目。

Native Phase 3 用 PTY 捕获 120 × 34、80 × 24 和低于批准最小尺寸的布局，覆盖 truecolor、256 色、ASCII、长中文路径与键盘。真实两端互切显隐、审批拒绝与重连，记录已批准执行及拒绝零效果。L0 证据与候选 SHA 绑定，最终 L2 完成标准 `qa:product:capture` 与回归矩阵。[ADR 146 D7–D8](../../knowledge/decisions/146-builtin-global-peer-bot-and-cross-project-concierge.md#d7--自动化及实机验收) · [交互覆盖矩阵](./peer-interaction-standardization-matrix.md#adr-146-内置全局-bot2026-12-03待实现与验收) · [动效与过渡覆盖表](./peer-ui-motion-transition-matrix.md#adr-146-全局-bot-的首屏审批与导航2026-12-03待实现与验收) · [产品改造计划](./peer-product-renovation-plan.md#adr-146-内置全局-bot2026-12-03待实现) · [发布流程](../../playbook/release-process.md)
