# ADR 135 工程实施文档：自然绘本猫形象、直观 Bot ↔ Worker 流转与可插拔 CLI 执行器

> 创建时间：2026-11-25  
> 最后更新：2026-12-05（§7 衔接 ADR 152 的宿主结算来源）。前次为 §7 的 ADR 150 衔接\
> 状态：可执行实施规范（供 Codex 直接按模块落地与验收）  
> 对应决策：[ADR 135：自然绘本猫形象体系、主对话内联任务流与可插拔 CLI 执行器](../decisions/135-editorial-cat-avatars-inline-worker-stream-and-pluggable-cli-executors.md)  
> 关联代码仓：`/Users/yinliang/.codex/worktrees/native-rust-cli/Peer-Agent`（本地分支 `codex/native-rust-cli`）  
> 视觉参考与交互基线：
> - M1 的方案 A 探头猫已随 Peer-Agent [PR #418](https://github.com/ly-ccx/Peer-Agent/pull/418) 合入 `c530d16861e6c5b5765fdc772a7f83fc66b5a054`。§0 留存原 Phase 1 的工作树记录。
> - Item #130（`e1652`）批准 `cat-avatar-workshop-v2.html` 的背景联动分支和配饰工坊。§2 与 §8.2.1 规定本次升级的实现和验收。
> - 交互流转目标：侧栏树直出活跃任务（红框 1）+ 主对话流无边框单行任务动态与输入框上方汇总条（红框 2）

---

## 0. 原 Phase 1 工作树基线（2026-11-25）

原 Phase 1 从本地 `codex/native-rust-cli` 的 `e4e6e85b` 起步。当时有以下六处未提交修改，抽屉修复已验收。

| 文件路径 | 当前状态 | Codex 处理指令 |
|---|---|---|
| `apps/desktop/renderer/src/project-agent/styles/bot-drawer.css` | **已完成并视觉验收**：移除 `.bot-overview-details` 内部多余竖线与嵌套边框按钮；`.bot-model-settings-head` 右对齐「跟随全局」 | **保留，不要回滚** |
| `apps/desktop/renderer/src/project-agent/drawer/BotPolicyFields.tsx` | **已完成并视觉验收**：渲染 `.bot-model-settings-head`（左侧角色名、右侧「跟随全局」）并传 `hideSource` | **保留，不要回滚** |
| `apps/desktop/renderer/src/project-agent/BotModelControls.tsx` | **已完成并视觉验收**：新增 `hideSource?: boolean`，避免 `tier` 模式重复文案 | **保留，不要回滚** |
| `apps/desktop/renderer/src/project-agent/styles/bot-model-controls.css` | **已完成并视觉验收**：单列 `.bot-model-settings-row` 与 `.bot-model-settings-head` 样式 | **保留，不要回滚** |
| `apps/desktop/renderer/src/project-agent/BotAvatar.tsx` | 旧草稿（被用户否决的高饱和糖果色几何猫） | **按当时的路线 A 草图重绘** |
| `apps/desktop/renderer/src/project-agent/styles/bot-list.css` | 包含旧糖果猫样式草稿 | **按本文 §2 + §4 完整更新** |

> **Git / PR 纪律**：
> - 所有改动在本地 `codex/native-rust-cli` 提交并验证后，**切勿直接 `git push origin codex/native-rust-cli`**；请单独切功能分支（如 `feat/editorial-cat-avatars-and-worker-stream`）推送并提 PR 指向 `codex/native-rust-cli`。
> - 全程严禁修改用户真实的 `~/.peer-agent/` 目录，所有 E2E / 截图验证必须使用隔离临时 `PEER_AGENT_HOME`。
> - Rust 代码严格遵守 **零 `unsafe`** 铁律。

---

## 1. Phase 1（当前交付）文件变更总览

原 Phase 1 聚焦桌面端体验与 `ExecutorIcon` 微标。Item #130 在 M1 增加 `avatar.neck = "none"` 的跨端校验，沿用现有档案格式和宿主更新入口。

| 模块 | 文件路径（相对 `Peer-Agent/`） | 动作 | 核心职责 |
|---|---|---|---|
| **M1 头像** | `apps/desktop/renderer/src/project-agent/BotAvatar.tsx`、`botCatParts.ts`、`state/botAvatarState.ts` | 生成态渲染 | 共用 `100 × 100` 探头 SVG、八种毛色、联动底色、19° 配饰与五种运行时眼神，沿用执行器微标插槽 |
| **M1 头像样式** | `apps/desktop/renderer/src/project-agent/styles/bot-list.css` | 修改 `.bot-avatar*` | 主题底色、圆角裁切与内描边，生成态微动受工作状态、可见性和减少动效偏好控制 |
| **M1 外观设置** | `apps/desktop/renderer/src/project-agent/drawer/BotSettingsTab.tsx`、`styles/bot-drawer.css` | 更新外观工坊 | 大预览、八宫格与配饰选择，联动主题色、随机组合与一键清空 |
| **M1 协议与档案** | `packages/protocol/src/project.ts`、`crates/peer-project-agent/src/profile.rs`、`crates/peer-core-rpc/src/project_bot.rs`、`packages/runtime-node/src/project-agent/bot-profile-store.mjs` | 扩展颈饰枚举 | 允许 `neck: "none"`，沿既有入口合并并保存档案 |
| **M1 回复头像** | `apps/desktop/renderer/src/project-agent/conversation/BotConversation.tsx`、`styles/bot-conversation.css` | 复用共享头像 | 生成态回复身份行 `28px`，静态消息预览使用同一绘制组件 |
| **M2 执行器微标** | `apps/desktop/renderer/src/project-agent/ExecutorIcon.tsx` | **新建** | `ExecutorKind` 类型与 `ExecutorIcon` 组件；默认 `'peer'` 渲染自家 14px 极简小猫 CLI 微标，预留 `claude-code`/`codex`/`opencode`/`gemini-cli` |
| **M3 侧栏红框1** | `apps/desktop/renderer/src/project-agent/BotRow.tsx` | 修改 | 工作态副标题展示 `{running} 个工作中` / `{running} working`；去冗余噪音标签；保持安静时间/状态节奏 |
| **M3 侧栏红框1** | `apps/desktop/renderer/src/project-agent/BotSidebarTasks.tsx` | 修改 | 极细竖向引导线 + `[状态微标] + [ExecutorIcon] + [完整任务标题]`；移除行内「重验」按钮；默认 4 条 + `再显示 N 个任务` |
| **M3 侧栏红框1** | `apps/desktop/renderer/src/project-agent/BotListShell.tsx` | 修改 | 默认隐藏常驻大灰 `.bot-search-frame`，点击顶栏搜索图标或按 `⌘F`/`⌘K` 展开轻量内联过滤条（query 非空时自动保持可见） |
| **M3 侧栏样式** | `apps/desktop/renderer/src/project-agent/styles/bot-list.css` | 修改 `.bot-sidebar-task*` / `.bot-search*` | 废止纯黑 keycap 选中块，改用柔和霜纸选中态；增加竖向引导线与状态弧/点样式 |
| **M4 对话流红框2** | `apps/desktop/renderer/src/project-agent/conversation/ReplyTaskReferences.tsx` | 重构 | 无边框单行内联任务动态行：`[ExecutorIcon] 任务标题   [实时状态/短结论] ›`；保留 `data-session-id` 契约 |
| **M4 对话流样式** | `apps/desktop/renderer/src/project-agent/styles/bot-conversation.css` | 修改 `.bot-reply-task-references*` | 无边框无底色静息态、负水平出血左对齐正文、柔和 hover 态、语义状态文字色 |
| **M4 汇总条红框2** | `apps/desktop/renderer/src/project-agent/conversation/ComposerTouchBar.tsx` + `styles/bot-touchbar.css` | 微调 | 左侧融入轻量 `ExecutorIcon` / 状态微标与简洁 `{total} 个任务 · {running} 个运行中` 文案，视觉更轻盈 |
| **M5 抽屉修复** | `bot-drawer.css`, `BotPolicyFields.tsx`, `BotModelControls.tsx`, `bot-model-controls.css` | **保留现状** | 概况卡去多余线条 + `任务执行 · 跟随全局` 右对齐 |
| **单测与验收** | `apps/desktop/renderer/src/project-agent/**/*.test.ts` + E2E 脚本 | 补充与运行 | 补齐 `ExecutorIcon`、侧栏任务投影与内联任务流单测 + 亮/暗双主题实机截图验收 |

---

## 2. M1 详细规格：路线 A · 8 只自然毛色绘本猫（`BotAvatar.tsx`）

### 2.1 协议映射与向后兼容契约

`projects/<workspaceId>/profile.json` 中的 `avatar` 是已保存外观真源。品种槽位、八色色板、浅深底色与配饰枚举以 [ADR 135 §2.1](../decisions/135-editorial-cat-avatars-inline-worker-stream-and-pluggable-cli-executors.md#21-美学准则强制) 为准。沿用 `schemaVersion`、`BOT_AVATAR_SHAPES`、`BOT_AVATAR_COLORS` 和确定性生成，沿用照片头像的受限读取、渲染和显式换回生成头像入口。

| 边界 | 实现要求 |
|---|---|
| TS `packages/protocol/src/project.ts` | `BOT_AVATAR_NECKS` 增加 `"none"`。由该常量派生的 `BotAvatarNeck` 同步覆盖已存档案与 `BotAvatarPartsPatch`。 |
| Rust `crates/peer-project-agent/src/profile.rs` 与 `crates/peer-core-rpc/src/project_bot.rs` | 档案写入校验与 `project.profile.update` 的 `avatarParts` 解析接受 `neck: "none"`，继续拒绝非法枚举、类型和未注册 patch 键。按现有档案更新接缝一次合并并保存完整组合，返回已提交的 `BotProfile`。 |
| 兼容 Node `packages/runtime-node/src/project-agent/bot-profile-store.mjs` | 同一颈饰白名单、部分更新、清空和档案读回语义。 |
| 旧配饰值 | 缺失、`null`、空字符串或未知配饰字符串在显示时按 `none` 处理。读到合法旧枚举就按新几何绘制。显式选择「无」或清空时写入字符串 `"none"`。省略某个 patch 字段表示沿用该字段，`null`、空字符串和未知枚举仍属于非法写入。 |
| 旧品种和底盘 | `resolveCatAvatarConfig` 按 `generateAvatar(workspaceId).variant` 和 `LEGACY_ROTATION_ORDER` 解析缺失 `variant` 的旧毛色。选色提交同时携带解析后的 `shape`。Rust 和 Node 在 `shape` 缺省的部分更新中使用同一历史轮转顺序，确保只选配饰或清空时首次保存的品种与预览相同。`backdrop` 值随档案往返，生成头像始终绘制主题底色。 |

升级直接读取旧档案，无需批量改写。降级时，修订前的 Rust 读盘将 `head` 和 `neck` 读为可选字符串，兼容 Node 读盘接受已有头像对象。旧 UI 以其既有行为展示档案，旧宿主在更新无关字段时须保留已保存的 `"none"` 与合法旧值供再次升级读取。旧 RPC 的写入白名单仍可能拒绝显式发送 `neck: "none"`，混用新客户端与旧宿主时按既有保存失败处理。未知的配饰字符串在保留原字段的更新里沿用原值，未知的嵌套头像键按现有反序列化和重建行为处理，兼容承诺限于已有字段。

### 2.2 主题色映射与 SVG 配饰

**配色。** `botCatParts.ts` 按 ADR 色表集中解析主题项。先用 `botAvatarDisplayColor` 归一既有旧色别名（含 `#0891b2` → `#55bac7`），再按八个协议值查表。无法匹配的存量颜色沿用首个色板作为显示回退。设置色板与配饰强调色使用表中的原型显示色，保存使用同一行的协议值。这样既有 TS/Rust/Node 颜色写入白名单和哈希生成保持兼容。数据只保存一次 `avatar.color`，`CAT_COATS` 负责毛色、花纹和虹膜，头像底色始终从主题项取得。

`BotAvatar` 从主题项读取浅色 / 深色柔彩底，按应用主题填充底层 `<rect>`。生成头像所在的 `BotConversation` 用同一主题项的强调色设置 `--bot-message-accent`。实际气泡沿既有 Frost 混色规则，以浅色 16%、深色 22% 混入 `--paper-hover`，适用原有 Bot 气泡范围。照片头像继续使用现有工作区默认气泡色路径，用户气泡与聊天画布沿用中性 token。

**构图。** `BotAvatar.tsx` 的 `CatPortrait` 使用 `viewBox="0 0 100 100"`。保留现有 **左下 19° 探头**、自然花纹、墨褐色 `#241F1E` 描边、亮眼和短胡须。按原型的 `renderHead` 与 `renderNeck` 重绘配饰轮廓与细节，并把锚点适配到现有猫头几何。背景在最底，猫头组内部在脸部及表情之后先绘颈饰、再绘头饰，两个配饰层随猫头组 `translate(-8, 12) rotate(19 42 62)` 一同变换。圆眼镜对准生产 SVG 的两眼，帽饰和耳饰对准额顶或耳缘，领口沿下颌。右下角小肉垫在猫头组之外，保持独立旋转和可见。配饰使用猫头同系的圆润墨褐描边与色板强调色，辅以原型的布料、金属和珍珠色。既有 SVG 基线见 [BotAvatar.tsx](https://github.com/ly-ccx/Peer-Agent/blob/c530d16861e6c5b5765fdc772a7f83fc66b5a054/apps/desktop/renderer/src/project-agent/BotAvatar.tsx)。

| 配饰层 | 与猫头贴合的绘制规则 |
|---|---|
| 头饰 | `none` 为空。贝雷帽与毛线帽坐在额顶，贝雷帽保留帽梗、毛线帽保留翻边和浅色绒球。圆眼镜以两眼为中心，用半透镜面保留瞳孔、高光与闭眼线。珍珠耳饰贴近左耳缘。草帽保留草色帽冠和帽檐，以主题色绘帽带。耳机沿头侧定位两侧耳罩。小皇冠保留金色轮廓及主题色宝石。 |
| 颈饰 | `none` 为空。以倾斜下颌和领口为共同锚点，绘制蝴蝶结的双翼和结心、小围巾的颈圈与垂片、针织领的罗纹、月亮铃铛的领带与金色吊坠、水手领的 V 形浅色嵌线及小披风的扩展下摆与扣件。下摆可按头像边界裁切，领口和识别细节保持可见。 |

**表情。** 沿用九个 `mood` 输入对应的五种运行时眼神。设置预览使用 `idle`。

| `mood` | `data-avatar-expression` | 表情 |
|---|---|---|
| `idle` | `round` | 亮圆眼 |
| `working`、`thinking` | `gaze` | 视线微偏。调用方传入 `animate`、头像可见且当前环境允许动效时，眼睛可微动 |
| `waiting_provider`、`needs_you`、`error` | `alert` | 睁大眼睛与高光 |
| `reply` | `smile` | 微笑的闭眼弧 |
| `sleeping`、`paused` | `asleep` | 向下的闭眼短弧 |

眼神继续由既有 Bot 状态驱动，微动由 `botAvatarMotion` 与 `useAvatarMotion` 门控。闲置和启用减少动效时，头像动画数均为 `0`。可沿用 `data-avatar-kind`、`data-avatar-shape`、`data-avatar-breed`、`data-avatar-mood`、`data-avatar-animated` 与 SVG 上的 `data-avatar-expression` 核验。

### 2.3 外观工坊、随机组合与保存

`BotSettingsTab` 的「外观」沿原型联动状态排布。顶部用 `82 × 82px` 大预览显示当前品种和组合摘要（如「松石青底 · 贝雷帽 · 小围巾」），并列「随机换猫（组合）」与「清空配饰」轻按钮。下方依次为「主题颜色（同步头像背景与聊天气泡）」八色色板、「毛色花纹」四列两行八宫格（`48 × 48px` 缩略图）、「头饰」八选一胶囊、「颈饰」七选一胶囊。八宫格复用 `BotAvatar`，每格只代入对应 `shape`，共用当前主题底与配饰。使用现有 Frost 控件、焦点与选中 token，提供可访问名称、键盘操作和明确选中态。原型的主题与旧底色对比控件供视觉核对，应用直接消费当前主题。

| 操作 | 单次 `avatarParts` 提交 |
|---|---|
| 选主题颜色 | `{ color, shape }`，以协议值写入并保留当前解析出的毛色。大预览、八格、配饰强调色和 Bot 主对话气泡同步取色。 |
| 直选毛色、头饰或颈饰 | 提交所选字段，其他字段沿用档案。 |
| 随机换猫（组合） | 排除当前解析出的 `shape`，在其余七个槽位等概率抽取一个。独立从完整头饰八项与颈饰七项各等概率抽取一个，允许抽到当前配饰或 `none`。只提交 `{ shape, head, neck }`，保留 `color`。 |
| 清空配饰 | 一次提交 `{ head: "none", neck: "none" }`，保留 `shape` 与 `color`。 |

手动选色覆盖全部 **8 × 8 × 8 × 7 = 3,584** 种组合。一次随机在当前色下可达 **7 × 8 × 7 = 392** 种结果。继续通过既有 `projectAgentUpdateProfile` → `project.profile.update` / 兼容 Node 路径合并保存。界面可立即显示待保存预览，控件内表达忙态并防止重复提交，宿主回执到达后将同一档案应用到各处。失败保留已提交外观并在设置组内提供重试，重试同一组合而非再次抽样，焦点和视口保留在原操作处。

侧栏、聊天顶栏、生成式回复身份行分别沿用 `36px`、`32px`、`28px`，照片回复头像沿用 `32px`。回复和静态消息预览复用 `BotAvatar`。正式实现按[产品体验开发流程](../../playbook/product-experience-development.md#8-全产品矩阵如何进入实际任务)同步对应产品矩阵和改造任务，以候选回执更新验收状态。

---

## 3. M2 详细规格：`ExecutorIcon.tsx`（自家小猫 CLI 执行器微标）

新建文件：`apps/desktop/renderer/src/project-agent/ExecutorIcon.tsx`

### 3.1 接口与默认语义
```ts
export type ExecutorKind = 'peer' | 'claude-code' | 'codex' | 'opencode' | 'gemini-cli';

export interface ExecutorIconProps {
  readonly kind?: ExecutorKind;
  readonly size?: number;
  readonly className?: string;
  readonly title?: string;
}
```
- `kind` 缺省时恒为 `'peer'`。
- 导出辅助函数 `executorDisplayName(kind: ExecutorKind, isZh: boolean): string`：
  - `'peer'` → `isZh ? 'Peer 小猫 CLI' : 'Peer Native CLI'`
  - `'claude-code'` → `'Claude Code'`
  - `'codex'` → `'Codex CLI'`
  - `'opencode'` → `'OpenCode'`
  - `'gemini-cli'` → `'Gemini CLI'`

### 3.2 自家「Peer 小猫 CLI」16×16 单色剪影微标规范
设计原则：**极简、高辨识、14px 下不糊成一团、与 Peer 黑猫望月 Logo 同源、自适应浅/深主题（使用 `currentColor`）**：
```tsx
// viewBox="0 0 16 16" — 简洁圆润猫耳 + 侧坐/头像剪影 + 两点镂空微眼
<svg viewBox="0 0 16 16" width={size} height={size} fill="none" aria-hidden="true" className={cls}>
  <path
    d="M3.2 6.8 C2.9 4.7 3.5 2.5 4.6 2.4 C5.6 2.3 6.5 3.6 7.0 4.3 C7.6 4.1 8.4 4.1 9.0 4.3 C9.5 3.6 10.4 2.3 11.4 2.4 C12.5 2.5 13.1 4.7 12.8 6.8 C13.3 7.7 13.5 8.7 13.3 9.7 C12.9 12.1 10.9 13.6 8.0 13.6 C5.1 13.6 3.1 12.1 2.7 9.7 C2.5 8.7 2.7 7.7 3.2 6.8 Z"
    fill="currentColor"
  />
  {/* 两颗极简镂空微眼（用 paper/surface 背景色或 mask 切出，14px 依然清晰灵动） */}
  <rect x="5.4" y="7.5" width="1.15" height="2.0" rx="0.58" fill="var(--executor-icon-cutout, var(--paper-sheet, #ffffff))" />
  <rect x="8.8" y="7.5" width="1.15" height="2.0" rx="0.58" fill="var(--executor-icon-cutout, var(--paper-sheet, #ffffff))" />
</svg>
```
> 建议优先用 SVG `<mask>`（带 `useId()` 唯一 mask ID）镂空两颗微眼，这样无论底色是白色、浅灰 hover、深色侧栏还是毛玻璃背景，眼睛都真正透明透底，完全不依赖 `--paper-sheet` 猜测背景色！

### 3.3 后续外部 CLI 图标占位
- 在同一文件内预先定义 `'claude-code'`（暖珊瑚 8 向星芒 `#D97757`）、`'codex'`（简洁双环结 `currentColor`）、`'opencode'` / `'gemini-cli'`（简洁菱星/终端符号），便于 Phase 3 直接复用而无需改任何前端组件签名。

---

## 4. M3 详细规格：红框 1 · 侧栏「Bot → 活跃子任务树」升级

### 4.1 `BotRow.tsx` 改造细节
1. **工作态副标题优先**：
   - 计算 `const activeCount = item.state.running;`
   - 当 `activeCount > 0` 时，副标题位显示简洁的 **`{activeCount} 个工作中`**（英文 `{activeCount} working`），视觉使用轻柔 `--graphite-soft`（不叠加噪杂动画点或鲜艳文字）；
   - 当 `activeCount === 0` 时，保持现有最近回复 `preview` 与右侧时间 `timeLabel`。
2. **头像与状态点**：
   - `BotAvatar` 保持 `34px`–`36px` 尺寸；
   - 移除此前贴在头像角落多余的 `.bot-avatar-pip`（当子任务已直接展示在 Bot 下方或 Bot 副标题已显示 `N 个工作中` 时，角落圆点显得重复；保留右侧安静的 `needsYou` 小徽章或 `bot-unread` 6px 实心圆点）。

### 4.2 `BotSidebarTasks.tsx` 重构细节
1. **默认展示条数**：`const DEFAULT_VISIBLE = 4;`（兼顾 3–5 个并行 worker 一屏可见又不拉爆侧栏）。
2. **单行 DOM 结构（彻底移除 `.bot-sidebar-task-tag` 胶囊！）**：
   ```tsx
   <button
     key={task.sessionId}
     type="button"
     className={`bot-sidebar-task${selected ? ' is-selected' : ''}`}
     data-session-id={task.sessionId}
     data-task-tone={visual.tone}
     aria-current={selected ? 'page' : undefined}
     title={`${task.title} · ${visual.label}`}
     onClick={(event) => {
       event.stopPropagation();
       onOpenTask(workspaceId, task.sessionId);
     }}
   >
     <span className={`bot-sidebar-task-state${visual.spin ? ' is-spinning' : ''}`} data-tone={visual.tone} aria-hidden="true" />
     <ExecutorIcon kind={task.executorKind ?? 'peer'} size={14} className="bot-sidebar-task-cli" />
     <span className="bot-sidebar-task-title">{task.title}</span>
   </button>
   ```
   - **状态微标视觉映射（`.bot-sidebar-task-state`）**：
     - `running / starting / verifying / result_ready(owner=bot)`：10px 轻柔半弧旋转环（`border: 1.5px solid transparent; border-top-color: #d9822b; border-right-color: #d9822b;` 暖琥珀色，对齐参考图里的橙黄小旋转弧，柔和耐看）。
     - `waiting_user / followUp.owner === 'user' / verification_failed / failed`：6px 实心点（待用户确认用暖琥珀 `#d96b27`，核验失败/执行失败用克制砖红 `var(--state-danger)`）。
     - `result_ready`（已完成待交接 / 正常就绪）：6px 柔和翡翠绿点 `var(--state-success)`。
     - `queued`：6px 浅灰空心环 `border: 1.4px solid var(--graphite-fade)`。
   - **彻底移除**：
     - 移除右侧的 `.bot-sidebar-task-tag`（不再在侧栏塞「待批」「重验」「失败」「核验」文字块；完整状态通过 `title` tooltip、状态点语义和右侧主舞台呈现）；
     - 绝对不加项目文件夹 `📁 xxx` 胶囊，把所有水平宽度留给 `.bot-sidebar-task-title`！
3. **溢出折叠行**：
   - 文案统一为轻盈风格：`isZh ? \`再显示 ${hiddenCount} 个任务\` : \`Show ${hiddenCount} more\``；展开后提供 `isZh ? '收起部分任务' : 'Show fewer'`。

### 4.3 `bot-list.css` 侧栏任务与选中态精确样式
- **极细竖向引导线**：
  ```css
  .bot-sidebar-tasks {
    position: relative;
    display: flex;
    flex-direction: column;
    gap: 1px;
    padding: 2px 4px 6px 32px;
  }
  .bot-sidebar-tasks::before {
    content: '';
    position: absolute;
    left: 24px;
    top: 2px;
    bottom: 10px;
    width: 1px;
    background: color-mix(in srgb, var(--graphite-base) 8%, transparent);
    pointer-events: none;
  }
  ```
- **三列紧凑网格 + 柔和霜纸选中态（彻底废止 `--chrome-keycap-bg` 黑块！）**：
  ```css
  .bot-sidebar-task {
    display: grid;
    grid-template-columns: 12px 15px minmax(0, 1fr);
    align-items: center;
    gap: 6px;
    width: 100%;
    min-height: 28px;
    padding: 4px 8px;
    border: 0;
    border-radius: var(--ui-radius-row, 8px);
    background: transparent;
    color: var(--graphite-soft);
    font: inherit;
    font-size: 12.2px;
    text-align: left;
    cursor: pointer;
    transition: background var(--za-motion-fast) ease, color var(--za-motion-fast) ease;
  }
  .bot-sidebar-task:hover:not(.is-selected) {
    background: var(--chrome-glass-hover, var(--chrome-hover));
    color: var(--graphite-base);
  }
  .bot-sidebar-task.is-selected {
    background: color-mix(in srgb, var(--graphite-base) 8%, transparent);
    color: var(--graphite-base);
    font-weight: 560;
  }
  [data-theme="dark"] .bot-sidebar-task.is-selected {
    background: color-mix(in srgb, #ffffff 11%, transparent);
    color: var(--graphite-base);
  }
  .bot-sidebar-task-cli {
    color: var(--graphite-soft);
    opacity: 0.85;
  }
  .bot-sidebar-task.is-selected .bot-sidebar-task-cli,
  .bot-sidebar-task:hover .bot-sidebar-task-cli {
    color: var(--graphite-base);
    opacity: 1;
  }
  ```

### 4.4 `BotListShell.tsx` 侧栏搜索框降噪（兼容全部快捷键与测试）
- 新增本地状态 `const [searchOpen, setSearchOpen] = useState(false);`，`const showSearchInput = searchOpen || list.query.length > 0;`。
- 静息态（`!showSearchInput`）不渲染占空间的 `.bot-search-frame` 大灰框，仅由 `.bot-sidebar-utilbar` 中的搜索按钮触发（点击展开并 `focus()`；若外部传了 `onOpenSearch` 则走全局搜索面板，否则展开侧栏内联过滤框）；快捷键 `list-search` 触发时同样先 `setSearchOpen(true)` 再聚焦 `searchRef`；按 `Escape` 且输入为空时自动收起。
- 核对已有前端测试（`botVersionPlacement.test.ts` 等），确保顶栏 `Peer` + 版本号与右侧 `+` 新建按钮 DOM 位置契约保持 100% 通过。

---

## 5. M4 详细规格：红框 2 · 主对话流内联无边框任务动态 & Touch Bar 打磨

### 5.1 `ReplyTaskReferences.tsx` 重构（主对话流内联单行动态）
在 `ContinuousReply.tsx` 中紧跟回复正文（与 `InlineInteractiveReplies` 之后、`ReplyPresence` 之前/附近）渲染，彻底告别重底色块：

```tsx
export function ReplyTaskReferences({ messages, workIndex, i18n, onOpen }: {
  readonly messages: readonly BotChatMessage[];
  readonly workIndex: BotWorkIndex;
  readonly i18n: I18nRuntime;
  readonly onOpen: (sessionId: string) => void;
}) {
  const references = replyTaskReferences(messages, workIndex);
  if (!references.length) return null;
  const isZh = Boolean(i18n.locale?.startsWith('zh'));

  return (
    <div
      className="bot-reply-task-references bot-inline-worker-feed"
      role="group"
      aria-label={i18n.t('projectAgent.chat.work.heading')}
    >
      {references.map((row) => {
        const title = row.session?.title && row.session.title !== row.id
          ? row.session.title
          : i18n.t('projectAgent.chat.work.related');
        const statusInfo = inlineWorkerStatus(row, i18n, isZh);
        return (
          <button
            type="button"
            className="bot-inline-worker-row"
            key={row.id}
            data-session-id={row.id}
            data-tone={statusInfo.tone}
            title={`${title} · ${statusInfo.text}`}
            onClick={() => onOpen(row.id)}
          >
            <ExecutorIcon kind="peer" size={14} className="bot-inline-worker-cli" />
            <span className="bot-inline-worker-title">{title}</span>
            <span className="bot-inline-worker-status">{statusInfo.text}</span>
            <PeerIcon name="chevronRight" size={13} className="bot-inline-worker-arrow" />
          </button>
        );
      })}
    </div>
  );
}
```

- **`inlineWorkerStatus(row, i18n, isZh)` 精确状态文案与语义色**：
  - `row.session?.followUp?.owner === 'user' || row.status === 'waiting_user'` → `{ text: isZh ? '待你确认' : 'Needs decision', tone: 'warn' }`
  - `row.status === 'result_ready' && row.session?.followUp?.reason === 'verification_failed'` → `{ text: isZh ? '核验未通过' : 'Verification failed', tone: 'danger' }`
  - `row.status === 'failed'` → `{ text: isZh ? '执行失败' : 'Execution failed', tone: 'danger' }`
  - `row.status === 'verifying'` → `{ text: isZh ? '核验中' : 'Verifying', tone: 'active' }`
  - `row.status === 'running' || row.status === 'starting'` → `{ text: isZh ? '执行中' : 'Running', tone: 'active' }`
  - `row.status === 'accepted'` → `{ text: isZh ? '已完成' : 'Completed', tone: 'good' }`
  - `row.status === 'cancelled' || row.status === 'superseded'` → `{ text: isZh ? '已停止' : 'Stopped', tone: 'muted' }`
  - 兜底：复用 `i18n.t('projectAgent.chat.sessionState.' + row.status)`，`tone: 'muted'`。

### 5.2 `bot-conversation.css` 内联单行任务动态样式
```css
.bot-reply-task-references.bot-inline-worker-feed {
  display: flex;
  flex-direction: column;
  gap: 2px;
  margin-top: 8px;
  min-width: 0;
  max-width: min(680px, 100%);
}

.bot-inline-worker-row {
  display: flex;
  align-items: center;
  gap: 8px;
  width: calc(100% + 12px);
  margin-inline: -6px;
  min-height: 30px;
  padding: 4px 6px;
  border: 0;
  border-radius: var(--ui-radius-control-compact, 7px);
  background: transparent;
  color: var(--graphite-base);
  font: inherit;
  font-size: 13px;
  line-height: 1.45;
  text-align: left;
  cursor: pointer;
  transition: background var(--za-motion-fast) var(--za-ease-standard);
}

.bot-inline-worker-row:is(:hover, :focus-visible) {
  background: var(--chrome-hover);
}

.bot-inline-worker-row:focus-visible {
  outline: 1.5px solid var(--azure-seal);
  outline-offset: -1px;
}

.bot-inline-worker-cli {
  flex: none;
  color: var(--graphite-soft);
}

.bot-inline-worker-title {
  flex: 0 1 auto;
  min-width: 0;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  color: var(--graphite-base);
  font-weight: 520;
}

.bot-inline-worker-status {
  flex: none;
  font-size: 12px;
  font-weight: 450;
  color: var(--graphite-fade);
  white-space: nowrap;
}

.bot-inline-worker-row[data-tone="warn"] .bot-inline-worker-status { color: var(--state-confirm); }
.bot-inline-worker-row[data-tone="danger"] .bot-inline-worker-status { color: var(--state-danger); }
.bot-inline-worker-row[data-tone="active"] .bot-inline-worker-status { color: var(--graphite-soft); }
.bot-inline-worker-row[data-tone="good"] .bot-inline-worker-status { color: var(--state-success); }

.bot-inline-worker-arrow {
  flex: none;
  color: var(--graphite-fade);
  transition: transform var(--za-motion-fast) ease, color var(--za-motion-fast) ease;
}

.bot-inline-worker-row:hover .bot-inline-worker-arrow {
  color: var(--graphite-base);
  transform: translateX(2px);
}
```
> **注意**：不要删除 `.bot-reply-bar` 通用样式，因为引用气泡（`ReplyAnchors` / `.bot-reply-source` / `.bot-user-quote`）仍在复用 `.bot-reply-bar`！只针对 `.bot-reply-task-references` 切换到 `.bot-inline-worker-feed` + `.bot-inline-worker-row`。

### 5.3 `ComposerTouchBar.tsx` + `bot-touchbar.css` 轻量化打磨
- 在 `props.kind === 'bot'` 分支中：
  - 当 `summary.total > 0` 时，左侧按钮采用轻盈的 **`[ExecutorIcon (13px) 或状态微标] {summary.total} 个任务 · {summaryText} ⌄`**（英文 `{summary.total} workers · {summaryText}`），去掉多余冗余括号与生硬分割，贴合参考图里 `3 workers · 3 running ⌄` 的直观节奏；
  - 当 `isIdle` 且 `props.historyTotal === 0` 时，维持安静低存在感浅色文案（`--graphite-fade`），不抢输入区焦点。

---

## 6. M5：已验收抽屉修复清单（保持完整，勿回滚）

1. `bot-drawer.css`：
   - `.bot-overview-tab .bot-overview-details`：无内部竖线、`gap: 14px 20px; padding: 15px 16px;`；
   - `.bot-overview-tab .bot-overview-details .bot-overview-cap-link`：无边框、全宽 hover 悬停行、右侧 `chevronRight`；
   - `.bot-drawer-body .bot-model-settings-head`：`display: flex; justify-content: space-between; align-items: baseline;`。
2. `BotPolicyFields.tsx` + `BotModelControls.tsx` + `bot-model-controls.css`：
   - 全部 7 个模型角色行（对话模型、任务执行、复核及折叠的高级角色）均将「跟随全局 / 自动选择」移至角色标题行右侧，下拉框下方零悬空文案。

---

## 7. Phase 2–4 完整技术蓝图：可插拔多 CLI 执行器架构

本节留存 2026-11-25 的 Phase 2–4 蓝图。自 2026-12-03 起，直聊与 Worker 双驱动、外部协议、用量与验收按 [ADR 150](../decisions/150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md) D1–D8 实施。Phase 1 的头像与流转基线继续适用。

### 7.1 Protocol 层扩展（`packages/protocol/src/executor.ts`）
```ts
export type WorkerExecutorKind = 'peer' | 'claude-code' | 'codex' | 'opencode' | 'gemini-cli';

export interface WorkerExecutorRef {
  readonly kind: WorkerExecutorKind;
  /** 可选：该 CLI 下的预设档案或模型覆盖（仅透传给对应适配器） */
  readonly profile?: string;
}

export interface BotExecutorPolicy {
  /** Bot 委派子任务时的默认执行器，缺省等同于 'peer' */
  readonly defaultWorkerExecutor?: WorkerExecutorRef;
  /** 明确禁止该 Bot 使用的外部 CLI（安全策略收窄） */
  readonly deniedExecutorKinds?: readonly WorkerExecutorKind[];
}

export interface DetectedCliExecutor {
  readonly kind: WorkerExecutorKind;
  readonly available: boolean;
  readonly binaryPath?: string;
  readonly version?: string;
  readonly authState: 'ready' | 'unauthenticated' | 'unknown' | 'unavailable';
  readonly reason?: string;
}
```
- `BotProfile` 新增可选字段 `readonly executorPolicy?: BotExecutorPolicy | null;`
- `BotListSession` / `WorkSession` 新增可选字段 `readonly executor?: WorkerExecutorRef;`（未显式记录的历史会话在投影层统一归为 `{ kind: 'peer' }`）。

### 7.2 Rust `WorkerExecutor` Trait 定义（`crates/peer-project-agent/src/executors/mod.rs`，零 `unsafe`）

```rust
use peer_protocol::LocalAccessLevel;
use peer_runtime::CancellationToken;
use serde::{Deserialize, Serialize};
use std::path::PathBuf;
use tokio::sync::mpsc;

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "kebab-case")]
pub enum WorkerExecutorKind {
    Peer,
    ClaudeCode,
    Codex,
    Opencode,
    GeminiCli,
}

#[derive(Debug, Clone)]
pub struct ExecutorSpawnContext {
    pub workspace_id: String,
    pub session_id: String,
    pub plan_id: String,
    /// 始终由 GoalWorktreeAdapter 分配的隔离工作目录，外部 CLI 不可越界
    pub working_dir: PathBuf,
    pub prompt: String,
    pub access_level: LocalAccessLevel,
    /// 若支持续跑，传入上轮外部 CLI 会话句柄
    pub resume_handle: Option<String>,
    /// 仅包含该执行器白名单允许的环境变量，禁止透传无关 Vault 密钥
    pub env_overrides: Vec<(String, String)>,
    pub cancel: CancellationToken,
}

#[derive(Debug, Clone)]
pub enum ExecutorEvent {
    PhaseChanged { phase: String, summary: Option<String> },
    ToolActivity { name: String, summary: String, status: String },
    OutputDelta { text: String },
    /// 桥接回 Peer ApprovalStore 审批卡
    PermissionRequested { request_id: String, capability: String, summary: String },
    SessionHandle { external_session_id: String },
    Completed { final_report: String, exit_code: i32 },
    Failed { code: String, message: String, retryable: bool },
}

pub trait WorkerExecutor: Send + Sync {
    fn kind(&self) -> WorkerExecutorKind;
    fn run_episode(
        &self,
        ctx: ExecutorSpawnContext,
        events: mpsc::Sender<ExecutorEvent>,
    ) -> Result<(), String>;
}
```

### 7.3 `SessionSupervisor` 替换点与统一核验闭环
1. **抽出 `PeerNativeExecutor`**：将当前 `crates/peer-project-agent/src/supervisor.rs` 中直接调用 `peer_runtime::native_exec::execute_plan` / `recover_plan` 的逻辑封装为 `PeerNativeExecutor`，零行为变更通过全部既有 Rust 100+ 单测与 `ts_rust_parity` 测试。
2. **注册表分发**：`SessionSupervisor` 持有 `Arc<ExecutorRegistry>`，依据 `session.executor.kind` 路由至对应 `WorkerExecutor`。
3. **统一核验与收口（不信任外部 CLI 自报成功）**：
   - `ExecutorEvent::Completed { final_report, .. }` 返回后，写入规范 `workerOutput` 与会话状态 `result_ready`，**触发同一条 `finish_verifier_run` 核验链**，产物核对读取宿主记录，见 [ADR 152 D1](../decisions/152-runtime-simplification-retire-evidence-ledger-stall-driven-execution-and-bot-autonomy.md#d1--退役全局-evidence-账本)；
   - 核验器读取 `GoalWorktreeAdapter` 内的真实 `git diff`、文件变更清单与校验命令结果，决定自动签收（`accepted`）、人工确认（`waiting_user`）还是核验未通过（`verification_failed` + 支持 1/3..3/3 重验）。

### 7.4 外部 CLI 适配协议矩阵（Phase 3–4 参考）

| 执行器 | 启动与流式协议 | 续跑句柄 | 权限 / 沙箱映射 | 进程清理与取消 |
|---|---|---|---|---|
| **Peer Native (`peer`)** | 进程内 `peer_runtime::native_exec` | `GoalPlan` + `ConversationStore` | 原生 `PermissionGrant` + `ApprovalStore` | 原生 `CancellationToken` |
| **Claude Code (`claude-code`)** | `claude -p --output-format stream-json --verbose` | `--resume <session_id>` | PreToolUse hook 桥接 `ApprovalStore`；按 `LocalAccessLevel` 设 `--allowedTools` / `--permission-mode` | `kill_on_drop(true)` + 独立进程组终止 |
| **Codex CLI (`codex`)** | `codex exec --json --cd <worktree>` | `codex exec resume <id>` | 严格按 `LocalAccessLevel` 映射 `--sandbox read-only \| workspace-write` | `kill_on_drop(true)` + 独立进程组终止 |
| **OpenCode / Gemini CLI (ACP)** | 标准 `ACP`（JSON-RPC over stdio，复用 ADR 76 协议经验） | ACP `session/load` | 原生 ACP `session/request_permission` 桥接 `ApprovalStore` | ACP `session/cancel` + 超时强杀 |

---

## 8. Phase 1 交付验收清单

### 8.1 自动化测试与构建门禁
下列为原 Phase 1 的验收命令。Item #130 使用 §8.2.1 的定向验收和 Plan A 门禁。

```bash
export PATH="$HOME/.nvm/versions/node/v25.9.0/bin:$HOME/.cargo/bin:$PATH"
node --test "packages/protocol/src/project.test.ts"
node --test "apps/desktop/renderer/src/project-agent/**/*.test.ts"
pnpm --filter @peer-agent/desktop typecheck
pnpm --filter @peer-agent/desktop exec vite build
node apps/desktop/scripts/verify-overlay-backdrop-filter.mjs
```

全部命令必须退出码 `0`、零新增告警。

### 8.2 实机 Electron 视觉截图验收矩阵（Light + Dark 必须逐图肉眼审查）

原 Phase 1 视觉验收矩阵如下。Item #130 的新增场景见 §8.2.1。

使用隔离临时 `PEER_AGENT_HOME` 启动真实 Electron 窗口（`1280×860`），构造 8 个 Bot（覆盖全部 8 个 `BOT_AVATAR_SHAPES`），为第 1 个 Bot 构造 4 个活跃子任务（覆盖：运行中、待你确认、核验未通过、排队中）及 1 条含 3 个 `ReplyTaskReferences` 的 Bot 回复，**必须截取并实际查看以下 8 张图**：

| 截图 | 验证核心要点 |
|---|---|
| `verify-home-light.png` / `verify-home-dark.png` | 8 只方案 A 探头猫，逐图核对左下角 `19°` 探头、墨褐描边、亮眼短须、右下角小肉垫与两主题品种底色；静息侧栏无厚灰大搜索框 |
| `verify-sidebar-tasks-light.png` / `verify-sidebar-tasks-dark.png` | 工作中 Bot 副标题显示 `N 个工作中`；下挂任务带极细竖向引导线 + 状态弧/点 + 自家小猫 CLI 微标 + 完整可读任务标题（无 `📁` 胶囊挤标题）；选中某子任务为柔和霜纸底（**绝非纯黑块**），无行内「重验」按钮；超过 4 条显示 `再显示 N 个任务` |
| `verify-inline-stream-light.png` / `verify-inline-stream-dark.png` | Bot 主对话回复下方渲染无边框单行任务动态流（`[小猫 CLI 微标] 任务标题 + 语义状态 ›`），与正文严格左对齐、hover 柔和；输入框上方 Touch Bar 简洁呈现活跃任务与历史任务入口 |
| `verify-drawer-light.png` / `verify-drawer-dark.png` | 概况页 2×2 卡片零多余竖线、「挂载能力」无嵌套边框；设置页 `对话模型 / 任务执行 / 复核` 右侧行内对齐「跟随全局」且下拉框下零悬空文案；外观区 `68px` 大预览与八个 `42px` 品种缩略图清晰，可直选并读回品种 |

**M1 历史实测回执（PR #418）**。候选 `6f29305a8e5a68319f2cd44cd2f9efb8e7988c3c` 的隔离 Electron 的 Paper / Frost 六张截图覆盖八个品种的侧栏、聊天顶栏与 `28px` 生成式回复头像、`68px` 大预览与八宫格。核对品种换选后保存、Renderer 重载后品种一致和独立点缀色。九个 `mood` 由 SVG 模板单测覆盖。DOM 实测闲置态和开启减少动效后的活跃回复均为 `0` 个 CSS / Web 动画。截图为实现者自审，最终发布验收按组合候选执行。[PR #418](https://github.com/ly-ccx/Peer-Agent/pull/418)

#### 8.2.1 Item #130 实施验收矩阵

覆盖 §2 的路径，证据绑定到同一个 Peer-Agent 候选提交。用隔离的 `PEER_AGENT_HOME` 启动真实 Electron，在应用浅色和深色主题分别截图，与 `cat-avatar-workshop-v2.html` 联动状态逐图 1:1 对照。

| 验证面 | 通过条件 |
|---|---|
| TS / Rust / Node 白名单与宿主保存 | TS 的档案类型与 patch 类型接受 `neck: "none"`，Rust RPC、Rust profile 与兼容 Node 写入测试覆盖选择、随机和清空。每个操作一次更新、原子读回对应组合，保留未提交字段。非法枚举或类型拒绝后重读档案，原组合完整。 |
| 升级与降级往返 | 用缺失、`null`、空字符串、合法旧配饰及未知配饰字符串的老档验证渲染和无关字段更新。验证首次保存保留旧 `variant` 缺失档案的已解析毛色，旧 `backdrop: false` 可往返且仍显示主题底色。新宿主保存显式 `"none"` → 修订前 Rust/兼容 Node 读盘并改写无关字段 → 新宿主重读，验证 `"none"`、合法旧值和旧色兼容。覆盖旧 RPC 对显式新枚举的拒绝、未知嵌套头像键的既有往返行为，以及旧照片引用与生成回退。 |
| 联动色表 | 更新 `apps/desktop/scripts/bot-message-color-checks.mjs` 与 `BotAvatar.test.ts`，断言切换颜色同步更新头像柔彩底、配饰强调色与聊天气泡，保持当前毛色。验证八个协议色到显示色及浅深底色的映射，包括旧青色别名。覆盖正常、停止/不可用以及现有适用的 Bot 回复段落。 |
| 实机色板与构图（浅 / 深各一套） | 三花猫从另一色切到松石青，核对预览、八宫格与主对话。浅底为 `#DCF3F6`，深底为 `#1F373B`，主对话 Bot 气泡同步换色。比对有代表性的头饰、颈饰组合（至少覆盖镜框对眼、帽子贴额、耳饰贴耳和领口贴下颌），确认小爪可见、眼神可辨、描边与裁切符合原型。覆盖大预览、缩略图及 `28px` 回复头像，模板回归覆盖全部五种眼神。 |
| 随机、清空与恢复 | 用可控随机输入验证排除当前毛色、完整头颈饰选项（含 `none`）和保留主题色。两主题的真实交互截图记录「随机换猫（组合）」和「清空配饰」保存回执后的摘要与八宫格，重开设置或重载后读回同一组合。注入保存失败，验证设置组反馈和同一组合可重试，并复核键盘焦点与减少动效。 |
| Plan A 三端 CI | L0 做变更范围内的协议、Rust、Node、Desktop 测试与定向实机核验。L1 在同一代码 PR 上取得 `ci-macos-14`、`ci-ubuntu-latest`、`ci-windows-rust` 全绿。L2 在最终组合候选集中跑完整三端检查、Desktop 分片和标准 `qa:product:capture`，逐图复核后运行 `qa:product:verify`。详见[分层验证与发版流程](../../playbook/release-process.md)。 |

### 8.3 本地打包与 PR 收口
1. 打包并校验本地 macOS 安装包（供用户实机试测）：
   ```bash
   CSC_IDENTITY_AUTO_DISCOVERY=false pnpm --filter @peer-agent/desktop dist:mac
   pnpm --filter @peer-agent/desktop verify:packaged
   ```
2. 本地 `codex/native-rust-cli` 提交后，另建功能分支推送并开启指向 `codex/native-rust-cli` 的独立 PR（**不得直接 push `codex/native-rust-cli`**）。
