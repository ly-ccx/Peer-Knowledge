# Peer Frost 2.0：全端视觉设计与底层因子规范

创建时间：2026-11-14
最后更新：2026-11-29（对齐 2026-11-24 生效的 A × G 哑光表面与对比度门禁）
状态：已定稿实施规范（C 级界面表达基线）
适用范围：Peer Desktop（`apps/desktop/renderer/`）、Peer CLI/TUI（`crates/peer-tui/`）、Peer 官网文档（`docs/`）
权威关联：
- 产品北极星：[peer-product-alignment.md](../product/peer-product-alignment.md)
- 体验基线：[peer-product-experience-standard.md](../../knowledge/specifications/peer-product-experience-standard.md)
- 壳层与交互：[14-product-design-language.md](../../knowledge/specifications/14-product-design-language.md)、[peer-frost-unified-design.md](../product/peer-frost-unified-design.md)
- 动效体系：[motion-system.md](../../knowledge/specifications/motion-system.md)
- CLI/TUI 主题治理：[cli-theme-governance.md](../../knowledge/specifications/cli-theme-governance.md)
- 代码 Token 真源：`apps/desktop/renderer/src/styles/tokens.css`；终端映射见 CLI/TUI 主题治理

> [产品体验规范 §4.1.1](../../knowledge/specifications/peer-product-experience-standard.md#frost-v2-matte-surface) 是默认深浅主题表面、A × G 激活、键帽对比度、白高光与蓝底限制的单一权威。2026-11-24 生效的中性哑光黑曜石修订取代 11-14 初版的深色冷石板色相与控件数值。本文保留层级、排版、空间栅格和跨端映射的选型说明。

---

## 一、设计气质与三大铁律

以哑光表面、石墨字阶和少量 Azure 印记组织层级。

1. **阅读面与结构卡严格二分**：Bot 的自然语言简报直接落在安静的阅读纸面上，不套全幅彩色气泡；只有结构化动作（权限审批、计划批准、结果确认、失败阻断、原消息引用、展开的过程时间线）才拥有容器边界与凹槽。
2. **五级表面明度阶梯**：禁止把所有区域刷成同一块灰或同一块黑。从下沉代码槽（L0）→ 环境壳（L1）→ 主阅读纸面（L2）→ 抬升卡片/指令台（L3）→ 控件交互面（L4），用语义底面区分层级，默认深色取中性黑曜石明度阶。
3. **跨端同源表达**：Desktop、TUI 与官网共享表面层级、文字对比与焦点印记语义，按各宿主已有 token 映射。

---

## 二、九大底层视觉因子规范

### 因子 1：中性表面与五级语义

默认深色的 `--chrome-*`、`--paper-*`、`--control-*` 底面使用纯中性哑光黑曜石，RGB 通道差 `<= 7`。以下为 [产品体验规范 §4.1.1](../../knowledge/specifications/peer-product-experience-standard.md#frost-v2-matte-surface) 的典型阶梯与角色映射。组件通过正名 token 消费数值，冻结别名通过 `var(...)` 指向正名 token。

| 层级 | 适用对象 | 默认深色典型值与 token |
|---|---|---|
| L0 凹槽层 | 代码槽、搜索输入、工具输出槽 | 消费 `--paper-sunken` / `--chrome-sunken` |
| L1 环境壳层 | 侧栏、内联工作面板底 | `#151518`，如 `--chrome-canvas` |
| L2 浮起阅读纸面 | 对话、文档、阅读底 | `#19191C`，如 `--paper-base` |
| L3 抬升卡片与输入框 | 抬升内容、Composer | `#212125`，如 `--paper-raised` / `--control-composer` |
| L4 内嵌与悬停面 | 内嵌控件、悬停表达 | `#26262B`，如 `--paper-hover`，控件交互消费对应 `--control-*` |

### 因子 2：材质与降级

- 壳层和临时浮层通过 `--glass-chrome` / `--glass-popover` 使用共享材质。默认深色采用中性底，长阅读面使用实色。
- 两套默认主题的 `--glass-edge-highlight` 均为 `0 0 0 0 transparent`。组件禁止绘制顶部白色 inset 高光。
- `prefers-reduced-transparency: reduce` 或 `data-window-material="solid"` 下回退至已有实色面，清除 `backdrop-filter`。模糊只用于共享壳层或临时浮层。

### 因子 3：石墨字阶、A × G 激活与对比度

普通正文与控件用共享 `--graphite-*` 字阶；一般可读文本与底面应达到 4.5:1，大字达到 3:1。键帽采用 [产品体验规范 §4.1.1](../../knowledge/specifications/peer-product-experience-standard.md#frost-v2-matte-surface) 的更高门槛。

- **A 级**用于侧栏 Bot 等多行高卡。使用 `--chrome-glass-row-active` 与 `--chrome-glass-row-border`，底面保持纯平哑光。
- **G 级**用于单行导航、子任务行、分段切换与主 CTA。使用 `--chrome-keycap-bg` 和 `--chrome-keycap-fg`，深色为粉笔键帽 `#E6E8EC / #121316`，浅色为石墨键帽。文字与键帽底面须达到 WCAG AAA `>= 7:1`。

### 因子 4：Azure 印记与状态

Azure 只用于焦点环、少量状态印记和透明度 `<= 12%` 的小徽标。卡片、面板和状态块背景禁止使用 `--azure-trace` 或 `--za-accent-soft` 大面积铺底。状态消费既有 `--state-*`，与 SVG 和文案一起表达。

### 因子 5：三语境排版系统与字号阶梯

- **双字体栈**：
  - `--font-sans`: `"Inter", -apple-system, "PingFang SC", "Noto Sans SC", "Hiragino Sans GB", system-ui, sans-serif`（全站统一 Sans，废除过时 Serif 要求；`--font-serif-zh` 仅保留为指向 `--font-sans` 的兼容别名）。
  - `--font-mono`: `"IBM Plex Mono", "JetBrains Mono", "SF Mono", Menlo, Consolas, monospace`（强制用于文件路径、分支/worktree 名、Shell 命令、能力 ID、核验计数、时间戳、版本号、键帽）。
- **字重与数字纪律**：只使用 `400` / `500` / `600`，**新增组件禁止写 `700 / bold`**；数字计数字段统一启用 `font-variant-numeric: tabular-nums`。
- **8 档标准化字阶**（`100%` 根字号 `16px`，随 `data-font-scale` 等比缩放）：
  - `heading-lg`：`1.625rem`（26px）/ 600 / `-0.03em`（页内二级大标题；页面级主 H1 仍维持 ≥ 30px）
  - `heading-md`：`1.25rem`（20px）/ 600 / `-0.025em`（模态与任务详情标题）
  - `heading-sm`：`1rem`（16px）/ 500–600 / `-0.015em`（分组标题、抽屉标题）
  - `body-lg`：`0.9375rem`（15px）/ `1.68` 行高 / 500（主会话阅读正文与用户指令正文）
  - `body`：`0.875rem`（14px）/ `1.5` 行高 / 500–600（列表项主名、设置行名、卡片标题）
  - `control`：`0.8125rem`（13px）/ `1.35` 行高 / 400–500（按钮、下拉、抽屉明细）
  - `meta`：`0.75rem`（12px）/ `1.5` 行高 / 400（说明文字、副路径、引用来源标签、行内 `code`）
  - `caption`：`0.6875rem`（11px）/ `1.35` 行高 / 400–500（状态胶囊、时间戳、角标、微标签）

### 因子 6：几何曲率与同心圆角

连续曲率复用 `--control-corner` / `--surface-corner`，不支持时保留普通圆角。圆角消费 [产品体验规范 §4.1.1](../../knowledge/specifications/peer-product-experience-standard.md#frost-v2-matte-surface) 的 `--ui-radius-*` 同心阶梯 `4 / 8 / 10 / 12 / 16 / 18 / 20px`，语义依次为细节、标签/紧凑控件、控件/行、内嵌、面板、浮层/输入框/模态、对话框。内嵌组件随容器留白使用较小圆角。

### 因子 7：五级纵深阶梯（Z-Elevation）

| 级 | 名称 | 边框 / 投影 / 材质 | 典型对象 |
|---|---|---|---|
| **E0** | 凹槽层 | 0 投影，`1px solid var(--chrome-hairline)`（或无描边），L0 底 | 搜索槽、代码块、命令行预览槽、Switch 轨道 |
| **E1** | 结构平铺层 | 0 投影，`1px solid var(--chrome-hairline)`，L3 底 | SettingsGroup、审批/确认卡、抽屉任务列表、选中 Bot 行 |
| **E2** | 主壳牌 / 指令台 | `1px hairline` + `--shadow-card` / `--shadow-composer` | Vibrancy 下的主工作区、第四栏纸面、Composer 指令台 |
| **E3** | 锚定浮层 | `1px hairline` + `--shadow-popover` + `--glass-popover` | Dropdown、ModelPicker、OverflowMenu、窄窗 WorkPanel |
| **E4** | 模态遮罩层 | `--glass-modal-scrim` + `--glass-modal-background` + `--glass-modal-shadow` | Overlay 统一承接的全部模态对话框 |

### 因子 8：空间栅格与紧凑密度因子

- **基础栅格**：`4 / 8 / 12 / 16 / 20 / 24 / 32 / 40 / 64px`（`--space-*`）。
- **主壳三栏尺寸**：
  - 左栏 Bot List：默认 `292px`（范围 `240–360px`），darwin 顶部安全距 `40px`（非 darwin `12px`）。
  - 中栏主线程：顶栏锁定 **`52px`**（含项目名 + 单行 mono 绑定路径提示 + 右侧图标按钮）；可读列宽上限 `800px`（`--bot-column-gutter: 28px`）。
  - 宽屏 Work Panel（`wide="true"`）：作为 `.bot-main` 右侧 **内联分栏**（`326px` 宽，L1 `--chrome-canvas` 底 + 左侧 `1px hairline`，零外投影与嵌套圆角）；窄屏（`wide="false"`）转为 E3 浮起抽屉。
- **`[data-density="compact"]` 生效尺度**：覆盖 `--ui-control-height: 2rem`、`--ui-control-height-compact: 1.75rem`、`--space-3: 10px`、`--space-4: 12px`、`--space-5: 16px`、`--space-6: 20px`。

### 因子 9：跨端映射与组件语法

1. **TUI 对齐**：原生 Ratatui 按 CLI/TUI 主题治理映射中性表面与语义焦点，文本和选区须保持 ≥ 4.5:1 对比度。
2. **禁止未定义变量与硬编码**：Renderer 业务 CSS 使用已注册的正名 token。新增 CSS 实施 §4.1.1 的四项零违约门禁（裸 hex、冻结的旧颜色别名、大面积蓝底、顶部白高光），存量违约只能维持或减少。
3. **动作卡与引用条语法**：
   - 引用条（`ReplyAnchors` / `QuoteChip`）保持在 `.bot-reply-body` 上方内部对齐，L0 柔底 + 无边框 + **禁止左侧装饰竖线**。
   - 动作卡（`CardView`：审批/计划/确认/阻断）采用 E1 容器 + 4 段式结构；停止与未完成反馈（`agent_stopped` / `agent_unavailable`）保留紧贴文本流的 8px 节奏。
