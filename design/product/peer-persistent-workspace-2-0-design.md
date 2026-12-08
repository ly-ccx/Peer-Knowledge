# Peer 持久化同事工作台 · Frost v2 Desktop 与 Native TUI 2.0

创建时间：2026-12-03

最后更新：2026-12-08（ADR 159 不改五个产品原语。协同记录改读 `matter_events` 与文件指针。前次 2026-12-03 登记 Browser Use 2.0）

状态：Item #150 `e2073` 批准立项。本页给出 RC.51 双宿主实施标尺。实现与实机验收待登记。

看同事现在在做什么，进入同一条对话，下钻当前工作，回到原位置。用户选择观察深度。Bots、Chats、Pages、Routines & Skills、Vault 共用导航。这五个产品原语不改名。ADR 159 的五个协作原语只描述任务书上的派发、阅读、回帖、交卷和收口。决定和动作用 [ADR 148](../../knowledge/decisions/148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md) 的事实与权限。Matter 正文、输入和逐项核对沿用 [Matter 2.0 设计](./peer-matter-dossier-2-0-design.md)，全局身份和连接入口沿用 [全局 Bot 设计](./peer-global-bot-design.md)。遵守 [Frost v2](../visual/peer-frost-2-design-system.md)、[产品体验](../../knowledge/specifications/peer-product-experience-standard.md)、[人机交互](../../knowledge/specifications/peer-human-agent-interaction-contract.md)、[动效](../../knowledge/specifications/motion-system.md)和[过渡](../../knowledge/specifications/transition-system.md)。

## 1 · Paper 与 Obsidian 标尺

尺寸采用 100% UI 缩放的 CSS px，border-box，含边线。字体档跟随默认根字号等比放大。纵 × 横为 padding。CJK 沿系统字体回退。字重 400 为正文、500 为动作、600 为标题／身份，编码、时间、路径与编号沿共享等宽或 tabular numerals。数值用于实测断言，生产消费 [RC.51 tokens.css](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/apps/desktop/renderer/src/styles/tokens.css)。

| 用途 / token | Paper | Obsidian |
|---|---|---|
| 侧栏壳 `--chrome-raised` | `#EFEFF1` | `#151518` |
| 主阅读 `--paper-base` | `#FAFAFB` | `#19191C` |
| 卡、Composer 抬升面 `--paper-raised` | `#FFFFFF` | `#212125` |
| 轻交互面 `--paper-hover` | `#F2F2F5` | `#26262B` |
| 正文 / 次文 `--graphite-base` / `--graphite-soft` | `#1A1B1E` / `#585B64` | `#F2F3F5` / `#A1A5AE` |
| 壳分隔 `--chrome-hairline` | `rgba(0,0,0,.085)` | `rgba(255,255,255,.085)` |
| A 级 `--chrome-glass-row-active` / `--chrome-glass-row-border` | `rgba(255,255,255,.82)` / `rgba(0,0,0,.075)` | `rgba(255,255,255,.09)` / `rgba(255,255,255,.09)`，沿侧栏现有 `--paper-active` 混合 |
| G 级 `--chrome-keycap-bg` / `--chrome-keycap-fg` | `#1A1B1E` / `#FAFAFB` | `#E6E8EC` / `#121316` |
| 焦点与印记 `--ui-focus-color` / `--azure-seal` | `#3B7FAB` | `#5D9CBF` |
| 警示 `--state-warning` / 成功 `--state-success` | `#8D650C` / `#3E7A6B` | `#E4BE68` / `#6EAA9B` |
| 工作叠层线 `--ui-work-panel-border` | `rgba(15,15,22,.09)` | `rgba(255,255,255,.09)` |
| 工作叠层阴影 `--ui-work-panel-shadow` | `0 12px 32px rgba(15,15,22,.10), 0 2px 6px rgba(15,15,22,.04)` | `0 16px 40px rgba(0,0,0,.48), 0 2px 8px rgba(0,0,0,.24)` |

字号／行高为状态 11/16、次文 12/18、动作 13/20、正文 14/23.52（共享 `--ui-line-body`）、卡标题 16/22、顶层标题 20/28、首屏问候 26/34。分别消费 `--ui-font-caption/meta/control/body/heading-sm/heading-md/heading-lg`。焦点环 2px、外偏 3px，必要图形 3:1、文字 4.5:1、G 级 7:1，强制颜色用系统高亮。4 / 8 / 10 / 12 / 16 / 18 / 20px 沿共享曲率，14px 用 `--ui-radius-sheet`。图标走 [PeerIcon](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/apps/desktop/renderer/src/ui/icons/PeerIcon.tsx) 或共享 SVG。正式 UI 禁用 Emoji、字符代图标、蓝底铺面、白高光、冻结颜色别名及组件裸 hex。侧栏 G 级锚点、A 级多行 Bot。主阅读用实色，主操作用 G 级填充。

## 2 · Desktop 主壳与三层工作台

Browser 沿用本节容器和原小猫头像。Tier 2 展示目标与可见回执，Tier 3 的放大和控制交接各自独立；停稳后才允许手动操作，交还后重取快照。元素批注进入原 Bot 草稿。专项验收见 [ADR 149](../../knowledge/decisions/149-unified-rust-cdp-browser-use-2-0-and-multimodal-verification.md) D6/D8。

### 2.1 坐标与断点

`W` 为扣除系统窗框后的内容宽，`S` 为左栏实际宽，`M = W − S`。中央列以实际聊天空间居中，两边各 24px，聊天空间 <680px 时各 16px，<420px 时各 12px。容器和正文实例按稳定目标保留，主区各自独立滚动。

| 场景 | 左栏 | 对话正文列 | 右栏 |
|---|---:|---|---|
| `W ≥ 1100` | 236，可折叠为 64 | 排除 Tier 2 后最大 `clamp(680px,56vw,740px)` 并取可用宽 | 空闲 0；打开默认 400，拖拽 340–560，且剩余聊天宽 ≥440 |
| `900 ≤ W < 1100` | 64，按需抽屉 236 | 同上 | `M ≥ 780` 可分栏，最大 `min(560px,M−440px)` |
| `640 ≤ W < 900` | 64，抽屉 236 | 取可用宽 | Tier 2 主区覆盖，宽 `min(400px,M)`，聊天视口位置保留 |
| `W < 640` | 0，顶栏外宿主导航按钮打开抽屉 | 取可用宽 | Tier 2 全主区覆盖，关闭回原聊天 |
| Tier 3 任意宽 | 原偏好 | 全主区 Page、Matter 或 Run；文档最大 740，Run 可全宽 | 0 |

夹紧不写回用户偏好。抓手可见线 1px、控件 5px、命中盒 12px；键盘方向键 ±16px、Home/End 两端。拖动用 pointer capture，Esc 中断保持原宽，同键不再关栏。宽窗核对 380/400/460，拖动全范围含 340/560。

| 元素 | 精确规格 |
|---|---|
| 对话顶栏 | y=0、高 50、横 padding 16、底线 1。左侧身份按钮最小 36 高，头像 28（照片 32），图文 gap 8，名称 14/18、角色 11/15 两行行距 1。右侧「新对话」高 30、图标 14、横 padding 8、内部 gap 6；状态按钮 28×28，间距 8。计数 99+ 时 accessible name 保实际数。极窄省略「新对话」可见文字，保留 accessible name。点身份打开资料/外观/设置。 |
| 侧栏 | x=0、宽 236 含右线，横 padding 12。顶部距 12，四锚点高 32、gap 4、横内距 10、8 圆角、图标 16、图文距 8。顶部末与团队标题距 16。区段标题 24 高、11/16，右侧新增 24×24。团队组行高 28、图标 12；Bot 行高至少 52、padding 7×8、圆角 16、头像 36、行距 4；群行高 44、圆角 12。rail 保留图标/头像及状态。分组折叠保选中对象和读位。 |
| 冷启动 | 滚动区猫起点 `max(24px,(availableHeight−296px)/2)`。猫 96×96，问候「今天想交给我什么？」／“What can I take on today?” 上距 16，快捷卡上距 24。卡 2×2，最大宽 520、gap 8，高 56、圆角 12、线 1、内距 12，图标 16、图文 gap 8。可用宽 <420 时单列、高 48。跨项目晨报预填只读指令，任务手册打开 Pages 筛选，拉群打开名单草稿，新建 Bot / 定时巡检打开两项菜单。模型未连接时显示原内联连接卡，导航卡仍可用。 |
| Composer | 同一阅读列，底距 16（窄 12）。圆角 14、1px 线、内距 8×10。文本最小 36、最大 144 高，右下发送/停止 32×32。工具行高 32、gap 6，附件和引用位于输入上方换行 gap 6。空闲和空会话旧工程条卸载；运行态可显示来源、取消／排队的真实回执。IME 组合按 Enter 仅确认输入法。 |
| Composer「＋」 | 28×28；弹层宽 232，离锚 8，离窗口边 ≥8、圆角 12。依次「@同事」「沉淀为 Skill」「设为 Routine」「挂载 Page」「附加文件」；行高 32、图标 16、gap 8，受限动作给原因。群外 @ 打开建群入口，不改变当前收件人。方向键、Enter、Esc，关闭回原按钮。 |
| Tier 2 | 标题栏 50 高、横 padding 12、底线 1，标题 14/20、次文 11/16，展开与关闭均 28×28、gap 6，`.pa-overlay-close` 方形。正文 padding 12（宽 ≥460 为 16），修订信息行高 24，独立滚动。Matter 保原窄版重排，Run 工具条折叠次级项，完整 Diff/Terminal 可升级 Tier 3。 |
| Tier 3 | 同 50px 顶栏，左为 28 高「回到分栏」，右为关闭。正文横 padding 24（窄 12）。Esc 按内部小层、接管、分栏依次退出；关闭按钮直接关工作台。 |

Tier 2 复用共享 inline-slide：边缘位移 ≤24px，进入 220ms `cubic-bezier(0.2,0.8,0.2,1)`，退出 120ms；终态宽 0。Tier 3 空间交接 200ms。允许反向、中断和无动画降级。并排时聊天仍可操作，覆盖时主区底面 inert。进入时焦点落标题或显式目标锚，退出后恢复原焦点、读位、展开项和草稿。Tier 1 多目标显示 44px「当前工作」行，按待决、在做、更新与 ID 排序，零目标链接 Pages 历史并保持右侧 0px。后台通知只更新信号。路由保存 `surface + entityId + pageId? + anchorId?`；历史入口可固定修订。Run 路由另带 `sessionId+followUpEpoch`，返回原手册胶囊。撤权时清除缓存正文并保留返回，重连按原指针有界查询。聊天跟随态只在用户已接近底端时继续。

## 3 · 探头猫与探视卡

复用 [BotAvatar](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/apps/desktop/renderer/src/project-agent/BotAvatar.tsx) 与[换装组合](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/apps/desktop/renderer/src/project-agent/botCatParts.ts)。生成猫保持 19° 姿态、底色、毛色与服饰，自定义照片静态。36px 头像点中心 (31,31)，28px 为 (24,24)，点有 2px 背景分隔。组叠头像只在右端显示组级点。缺少数据时显示「正在连接」。

| 状态 / 文字 | 视觉与时间 |
|---|---|
| `idle` / 空闲 | 无点，首屏或聚焦的生成猫自然眨眼 160ms、间隔 ≥6s。 |
| `working` / 正在工作 | 6px `--azure-seal` 实点，1px 环每 1600ms 从 8→12px、opacity .26→0，只在可见且选中或探视的对象循环。目光位移 <1px，240ms 一次。 |
| `needs_you` / 需要你 | 8px `--state-warning` 实点，首次 120ms 淡入，读屏给待决数。 |
| `blocked` / 已受阻 | 8px 琥珀 2px 空心环，静态，带原因。 |
| `done_recent` / 刚完成 | 7px `--state-success` 实点，200ms 一次淡入；按 Core 已阅或 60s 到期。 |

Reduce Motion 保相同静态轮廓，取消眨眼、扫视、脉冲和入场。探视 Popover 宽 268、高 76–128、padding 12、圆角 12、1px 线、工作叠层阴影。默认位于行右 8、顶边对齐，窗口边留 8；空间不足翻左，再尝试行下。首行名称和状态 14/20 600；距 4 为步骤 13/18（允许两行），再距 6 为来源与计数 11/16。鼠标进入/键盘聚焦 200ms 出现，离开 120ms 收起，Esc 立即关且同焦点不重播。只读、`pointer-events:none`、无 Tab 项，tooltip 和 `aria-describedby`；无 hover 设备从行内状态获得同一事实。局部滚动和权限变化时隐藏旧卡。

## 4 · 对话内控件

卡在所属正文下距 8，多个产物纵向 gap 8。 [PR #463](https://github.com/ly-ccx/Peer-Agent/pull/463) 的 [Bot MessageActionBar](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/apps/desktop/renderer/src/project-agent/conversation/MessageActionBar.tsx) 保留其后的独立 28px 区域，复制、引用、详情互不抢占焦点。

| 控件 | 结构、尺寸和动作 |
|---|---|
| Page / Matter | 100% 正文宽、最小高 64、内距 12、圆角 12、抬升底 1px 线。左图标盒 32×32、图标 18、gap 10，标题 14/20 600，次行类型和真实状态 11/16。Matter 显示「已核验 n/t」，文档显示格式/修订。pill 高 20、横 7。右侧「分栏打开」高 28、图标 14；卡只有一个 Tab 入口。可用宽 <360 时按钮移到下行。 |
| 同事交接 | 28 高、14px 图标、身份 12/18 500、横 9、gap 6、圆角 8。保留实际来源、目标和回执类型，长理由在同一行省略。展开后距 8 的 12px 圆角阅读框显示准入范围内的原结构化回执、原因、时间与深链。 |
| 待审批 | 占满正文、14×16 内距、gap 8、圆角 14、警示线 1、抬升实底。首行头像 20、动作 14/20 600、风险 11/16；次行执行者与来源 12/18。范围区 8×10 内距、圆角 8、paper-hover；标签 11/16、值 12/18 等宽，路径可完整换行/复制，超过 180 高的局部可聚焦滚动。底行依次「允许本次」「同类总是允许」「拒绝」，32 高、gap 8、圆角 8。第一项 G 级，第二项轻线且先显示规则范围，第三项普通文字加线。可用宽 <360 逐项纵排。 |
| 已允许本次 | 「已允许本次」，成功语义，保留原范围和实际执行独立状态。 |
| 已记入 Vault | 「已允许 · 已记入 Vault」，次行提交范围，28 高「查看规则」定位 ruleId；撤销后原回执保留，规则显示撤销。 |
| 已拒绝 | 「已拒绝」，保留原范围和拒绝事实。 |
| 临时状态 | 正在提交禁重入；过期/失权给原因；失败恢复原选择和位置；宿主决定后焦点归当前卡摘要。不可持久许可时第二动作「仅支持本次」禁用并说明原因。原全局代建保留单次审批与独立取消。 |

## 5 · 群聊与成员管理

- **群入口与顶栏。** 44 高侧栏行，52 宽叠头像区，头像 18×18、偏移 12、最多三枚，其余 `+N` 占 12×18。顺序为协调者再名单。组名 13/18 600、活动 11/16。群顶栏仍 50 高，左 56 宽头像区、名字 14/18、成员数与协调者 11/15，右栏沿 §2。「新对话」作用于群，点身份进入管理。
- **成员在线条。** 顶栏后 36 高、横 16、gap 8、底线 1。chip 24 高、头像 16、文字 12/16。窄窗先露两个及「余下成员」，余项可滚动或进入原名单。成员焦点提供独立在线态。群发言头像 28（照片 32）、姓名 14/20 600、角色胶囊高 18、横 6、字号 11；协调者明确标名。段间距 16，身份距正文 8。交接和批准归原作者，系统终止摘要 12/18，静默无空气泡。已归档身份原位可读。
- **@ 补全。** 锚定输入光标，宽 264、最多 6×36 行、纵 padding 4、边缘 8，不足翻上。头像 20、名字 13/18、项目 11/16。按名字或可读项目匹配，稳定顺序，重名带项目。上下键/Enter 选择结构化 ID，Esc 保原文字，IME 优先原编辑器。群外只打开显式名单入口。
- **建群/管理。** 共用 Dialog，宽 480 或 `viewport−24`、内距 20、圆角 20。标题 20/28、关闭 28×28、控件纵距 12。名称/搜索高 36，成员行高 40、checkbox 16、头像 24，已选成员出现主持 radio。底部显示「已选 n/6」，确认/取消各高 32、gap 8，人数不合法禁保存并说明。保存落至群管理标题，取消回原焦点。活跃成员 <2 提示「至少保留两位可用同事」和「管理成员／归档」，历史保留。并发修改和在途运行展示 Core 实际回执。

## 6 · Pages、Routines 与 Vault

三页使用共同框架。横向内距宽端 24、中 16、窄 12，内容最大宽 1080。顶栏高 50，标题 20/28；筛选/标签区域高 ≥40、上距 12、gap 8；操作高 32、图标 16。独立列表随正文滚动，顶部保选择和筛选。首次零条显示一句说明及新建入口，加载沿原几何，错误/失效保留筛选，返回复位选中行。全键盘可达。

| 页面 | 行、卡片、工具 |
|---|---|
| Pages | 分段「全部 / 任务手册 / 活文档与画布 / 已置顶」，搜索 224×32 可收为单按钮。列表/卡片切换高 28，默认列表高 48、内距 10、左 SVG 18、gap 10；标题 14，状态/格式/版本 12，时间与 pin 置右。卡片模式每列最小 248（不超过可用宽）、等宽填充、gap 12、高 ≥104、内距 14、圆角 12；标题、来源、状态顺序相同。激活开分栏。历史版本比较/恢复接同一 Page，Matter 条目只走原手册动作。 |
| Canvas | Tier 2/3 顶栏下 32 高「预览 / 源码」及版本。预览边距 12、圆角 12、线 1、隔离容器可用高至少 180（较矮窗允许外层滚动），长内容局部滚动。Tier 3 取剩余高度。Shell 提供具名 iframe、受控初始尺寸、双侧可键盘离开。须退出时使用宿主关闭/返回动作，脚本消息无宿主指令。隔离不可用或异常停止显示 12/18 原因及受准源码。 |
| Routines | Tabs「例行 / 可复用技能」，选中为 G 级。例行行高 ≥48，列为 `minmax(140px,1fr) 72px 136px 120px 88px`，依次名字/目标、启停、下次、最近状态、立即运行。列距 8、横 padding 10。时间含实际时区，待批准点原对话，失败点原因。内容宽 <720 双行，启停在右上，时间与状态下行。Watch 投影行链接原管理；Skill 行 48，显示名称、来源、范围和挂载状态。 |
| Routines 新建 | 共享 480 Dialog，顺序「指令」「触发与收件人」「产物与确认」。编辑区 min 96，触发/时区高 36。预览下次执行时间、misfire 规则、目标与输出 Page，说明实际高风险动作仍需批准。确认收到定义回执后回到该行。「立即运行」等 runId。 |
| Vault | 「全局常驻规则」「审批规则」「Bot 记忆与共享模板」三分区。主列最大 880，内容宽 ≥1020 右锚栏宽 160，窄时用上方 32 高锚。分区间 24、标题 16/22、距内容 8。全局编辑器高 160 至 max(160px,40vh)、内距 12、圆角 12，底部左右为修订及保存。账本行 ≥52（窄屏 2–3 行），依次 Bot、能力与范围、决定、命中/时间、操作；「编辑」「撤销」高 28。完整范围可审阅，撤销真实确认与提交、在原位结算并可在历史筛选访问。Bot 记忆点入原范围，模板与参考资料行高 40、次文 12/18；按受准引用进入。秘密准入反馈标位置，不回显内容。 |

关闭工作页恢复同一原卡或筛选行，保留查询、显示模式及滚动。顶路径及可访问名称包含 Bot/群和对象。后台事件不移动正在查阅的固定版本。实际时间使用宿主时区，给可复制绝对时间。

## 7 · Native TUI 2.0 交互

按实际终端 cell 宽和 grapheme 排版，复用 [Matter TUI 标尺与 ANSI 映射](./peer-matter-dossier-2-0-design.md#5--native-tui-20)。区块顺序是导航、主标题/在线态、消息/当前工作、底部收件人及编辑。Ctrl+B 名单含四锚点、Bot 组与群名单；恢复隐藏 Peer 用全局设置或命令面板。目录保留 Desktop 顺序与 scope。Canvas 显示版本、受准源码和实际宿主能力说明。

| 终端 | 几何与切换 |
|---|---|
| 宽 ≥120 列 | 1 行顶栏、1 行状态，主区左右 padding 2。Tier 1 右栏 0，Tier 2 固定 30（含 1 分隔），Tier 3 主区全宽。名单 picker 可全宽，关闭回原区域。对话阅读列最大 104。 |
| 中 80–119 列 | 顶部同样 2 行、左右 padding 2。Tier 2 为 26（含 1 分隔），主区 ≥54，拆分时两侧独立滚动。 |
| 窄 30–79 列且 ≥10 行 | 左右各 1，顶部身份、状态各 1 行；Tier 2/3 同栈全宽。高 10–11 时合并身份与状态一行。底部收件人 1 行、输入 1–3 行。审批选项竖排，完整范围滚动。 |
| 极小 <30 列或 <10 行 | 一屏提示「扩大终端后审阅范围」。1/2 失效，3 拒绝、Esc 收起、Ctrl+C 取消继续可用。Resize 后重新核验可见范围、审批 ID 与修订才开放批准。原普通卡 <12 行渲染降级继续适用。 |

```text
160x40 / Tier 2
Peer > RC.51 群      正在工作 · 2              | [Matter #42] [Expand] [Close]
[@Peer] [@Core] [@Desktop]                     | 统一任务手册
Core (项目同事)                                  | [2/4] 已核验
必要的交付已加入任务手册。                      | > Run #1  Diff
[打开 Matter #42]                              | | 活动与证据
发给 RC.51 群                                    | F6 Focus
> _                                             |

48x16 / 当前审批
RC.51 群 > Core · 需要你
读取受准目录 [受控风险]
范围 /work/... (PgDn 查看完整)
[1] 允许本次
[2] 同类总是允许
[3] 拒绝
Esc 收起 | Ctrl+C 取消
```

| 快捷键 | 作用域 |
|---|---|
| Ctrl+B / F2；Ctrl+P | 前者打开 Bot/群导航，后者继续命令面板。新增「Pages / Routines / Vault」「展开 / 回到分栏」「管理群成员」「查看规则」动作。 |
| F3；F4 / F6 | F3 原模型连接。F4 显隐 Tier 2、F6 聚焦工作区；窄屏 F6 打开后聚焦。原 ADR 146 卡 F4 收起/重开语义持续。 |
| F5 / Shift+F5 | 主 Bot 对话沿原过程显示与反向选项；Run 焦点 F5 保留协同记录，群主视图不夺取快捷键。 |
| /new | 当前 Bot 或群追加无损边界。在途提示可取消或等停稳，保原输入及引用。 |
| Tab / Shift+Tab，↑↓、PgUp/PgDn | 在导航、阅读、动作、Composer 之间移动；范围与长选项可滚动。Enter 打开对象，或编辑区发送已提交输入。 |
| 1/2/3 | 通用待批准卡焦点中单次键入分别为 once / always / deny。键重复、粘贴、IME 和其他焦点无批准效果。核验范围、过期或失效原因原位提示。原全局代建专属卡保留 1/3 和 2 取消，屏上给实际键义。 |
| Esc / Ctrl+C | Esc 关最上层并恢复焦点、读位与草稿。Ctrl+C 按原取消语义，停稳前显示「正在取消」。 |

真彩、ANSI 256 沿共享配色；无色保持文本与焦点反显。ASCII 用 `>`、`|`、`[OK]`、`[?]`、`[!]`。中文输入、审批与收件人共享 Core 状态。无安全打开能力时给可达的受准路径和来源。PTY 至少测 29×12、30×9、40×16、79×24、80×24、119×30、120×30、160×40。

**原生 CLI 对等表。** 沿 long option 与 `--json`，读取可分页，变更支持显式 revision，回执返操作／运行 ID。正文可从明确的参数或 stdin 输入。批准必须走已认证的人类动作。 `peer matter` 与 `peer bots matter` 共用解析、当前工作区默认及输出。

| 命令族 | 操作 |
|---|---|
| `peer matter` | `list/show/comment/send/answer/open` 沿 ADR 147，保留 `#N`、ID 与 workspace。 |
| `peer group` | `list/create/get/update/archive/window/send/cancel/new-conversation`；参数含成员、主持、结构化 mention、取消范围与游标。 |
| `peer page` | `list/get/create/update/revisions/pin/archive`；期望版本与显式恢复历史修订，Matter 仍用原入口。 |
| `peer routine` | `list/create/update/toggle/run-now/runs/delete`；有时区、目标与输出模式，等待批准显示运行身份与可达对话。 |
| `peer vault` | `summary/global-rules/templates/rules`；子动作匹配 ADR 148 协议，与 TUI/Desktop 共用权限。 |

## 8 · 1:1 验收画板与源码接缝

| 画板 | 截图及同次断言 |
|---|---|
| 1440×960 | Paper、Obsidian 冷启动、5+1、空右 0px、50px 顶栏、四卡。其后同对话并排，核对 236/400px，再接管和返回同对象。 |
| 1100×800、900×720 | 340/380/460/560 的夹紧规则，拖动中断，Tier 2 已开后缩放，活跃与待决状态，真实反向切层。 |
| 768×700、380×720 | 单面叠层、长中文名/路径、探视贴边、群管理与审批长文本。覆盖 200% Zoom、强制颜色、触摸和减少动效。 |
| 双主题全场景 | 5 在线态、200/120ms 探视，Page/Matter、审批四态和交接、群收敛、Pages 过滤/画布、Routines 向导及挂起、Vault 编辑与撤销。±1 CSS px 舍入，默认画板的 0px、28×28、32px 和 50px 精确。 |
| Native | §7 真实 PTY 多宽，录制群、目录／工作台、三键审批、无损 /new、回链、Resize 与 ANSI 256 / ASCII。 |

截图与 DOM、计算样式、焦点、事件、候选 SHA 及流程 ID 同次对齐。联合 [ADR 148 D8](../../knowledge/decisions/148-persistent-teammate-workspace-disappearing-shell-group-chat-pages-routines-vault.md#d8--rc51-合批双端入口与候选硬门) G01–G14 和 ADR 147 既有门验证候选。

| 宿主 | RC.51 当前可复用入口 |
|---|---|
| Desktop 壳、Composer、浮层 | [BotListShell](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/apps/desktop/renderer/src/project-agent/BotListShell.tsx) · [BotWorkPanel](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/apps/desktop/renderer/src/project-agent/conversation/BotWorkPanel.tsx) · [BotConversationComposer](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/apps/desktop/renderer/src/project-agent/conversation/BotConversationComposer.tsx) · [ComposerTouchBar](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/apps/desktop/renderer/src/project-agent/conversation/ComposerTouchBar.tsx) · [文档预览](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/apps/desktop/renderer/src/project-agent/conversation/BotDocumentPreview.tsx) · [关闭样式](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/apps/desktop/renderer/src/styles/overlay.css#L95-L130) |
| Desktop 卡、Run 与门禁 | [DirectToolApprovalCards](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/apps/desktop/renderer/src/project-agent/conversation/DirectToolApprovalCards.tsx) · [回复操作栏样式](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/apps/desktop/renderer/src/project-agent/styles/message-action-bar.css) · [TaskWorkspaceView](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/apps/desktop/renderer/src/project-agent/task-workspace/TaskWorkspaceView.tsx) · [UI 门禁](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/scripts/check-ui-conventions.mjs) · [架构门禁](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/scripts/check-architecture-governance.mjs) |
| 原生与文档 | [CLI Matter](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-cli/src/bots/matter.rs) · [Frost 键位](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-cli/src/terminal/bot_shell/frost.rs) · [Matter F4/F6](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-cli/src/terminal/bot_shell/matter.rs) · [BotView](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-tui/src/bot_view.rs) · [Run 协同](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/crates/peer-tui/src/coordination.rs) · [README](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/README.md) · [README.zh-CN](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/README.zh-CN.md) · [双语站点词条](https://github.com/ly-ccx/Peer-Agent/blob/8ab7595fd5ff241ddb391ef52c85b74ed8285a3c/docs/site/docs-copy.mjs) |
