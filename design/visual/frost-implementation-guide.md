# Peer Frost 实现入口与速查

创建时间：历史版本未标注
最后更新：2026-11-29（同步 A × G 哑光表面、对比度与验证门禁）

> 状态：现行规范导航。旧指南已由统一体验规范收敛，避免宋体标题、旧圆角、旧动画名与逐次测试要求继续传播；底层光学色阶、纵深阶梯、字阶与跨端映射见 [Peer Frost 2.0 规范](peer-frost-2-design-system.md)。
> 适用范围：代码仓 `apps/desktop/renderer`、`crates/peer-tui` 与 `docs/` 的 UI、样式与视觉表达。

## 1. 先读什么

| 内容 | 当前入口 |
|---|---|
| 产品身份与委托链 | [产品北极星](../product/peer-product-alignment.md) |
| 默认深浅主题表面、激活与对比度单一权威 | [产品体验规范 §4.1.1](../../knowledge/specifications/peer-product-experience-standard.md#frost-v2-matte-surface) |
| 视觉、组件、token、密度和可用性 | [Frost 产品体验规范](../../knowledge/specifications/peer-product-experience-standard.md) |
| 底层色阶、材质、字阶、纵深与跨端映射 | [Peer Frost 2.0 规范](peer-frost-2-design-system.md) |
| 输入、焦点、滚动、授权、结果和恢复 | [人机交互契约](../../knowledge/specifications/peer-human-agent-interaction-contract.md) |
| 动画选型、编排、降级和实际治理覆盖 | [动效体系](../../knowledge/specifications/motion-system.md) |
| 开发、内容/diff 审阅与发布验收 | [开发执行规程](../../playbook/product-experience-development.md) |
| 已批准的部件关系与历史证据 | [统一设计](../product/peer-frost-unified-design.md)、[连续曲线方案](../product/peer-frost-radius-rc6-design-qa.md) |

## 2. 代码速查

- token 真源：`apps/desktop/renderer/src/styles/tokens.css`。优先已有 `--ui-*` 语义与 Frost 正名颜色/材质；现行动效接口 `--za-motion-* / --za-ease-*` 继续有效。
- 标题和正文统一 sans；mono 用于代码。`--font-serif-zh` 是兼容别名，不要求宋体。
- 常规几何沿 §4.1.1 的 `4 / 8 / 10 / 12 / 16 / 18 / 20px` 同心阶梯，使用对应 `--ui-radius-*`。连续曲率消费 `--control-corner / --surface-corner`，不支持时保留普通圆角。
- 深色用纯中性哑光黑曜石阶梯 `#151518 → #19191C → #212125 → #26262B`，底面 RGB 通道差 `<= 7`。2026-11-24 的 A × G 修订已取代 11-14 初版深色冷石板参数。
- 多行或高卡激活走 A 级纯平哑光 `--chrome-glass-row-active` / `--chrome-glass-row-border`；单行导航、子任务行、分段与主 CTA 走 G 级 `--chrome-keycap-bg` / `--chrome-keycap-fg`，对比度 `>= 7:1`。深色用粉笔键帽 `#E6E8EC / #121316`，浅色用石墨键帽。
- `--glass-edge-highlight` 固定为 `0 0 0 0 transparent`，禁用顶部白高光。Azure 仅用于焦点环、少量状态印记和透明度 `<= 12%` 的小徽标。卡片、面板和状态块禁用 `--azure-trace` / `--za-accent-soft` 大面积蓝底。状态附文字与 SVG。
- 一层主要分组边界，内部留白/细分隔；必要的独立字段和代码/预览保留边界。普通组不自造阴影；使用既有 card/popover/drag/composer 语义。
- 外壳和临时浮层可用玻璃，长阅读面实色；不嵌套 blur、不对列表项逐个 blur，有关闭透明和不支持时的实色路径。[旧毛玻璃推演](frost-glassmorphism-spec.md)不是当前参数清单。
- SVG 复用 `ui/icons/PeerIcon.tsx`；设置组复用 `ui/settings/SettingsGroup.tsx`；通用动画复用 `styles/motion.css`；退场与焦点使用既有共享 helper。

以上为导航摘要，详细例外、可访问性和状态契约以统一规范为准；不复制另一套数值到组件。token 数值变化在代码仓集中修改，并同步相关规范中的快照，不以修改文档冒充生产落地。

## 3. 交付纪律

纯文档改动执行内容、引用与 diff 审阅。代码改动按代码仓 AGENTS 执行相称的定向验证，CSS 按 §4.1.1 的 `frostTokenContract.test.ts` 门禁校验。RC 发布候选执行完整 release gate 与产品回归。

触及的旧路径逐步向共享 seam 收敛。界面不新增执行、授权、Evidence 或存储真源；需要移动这些边界时先按 A/B 级治理，不用“设计统一”扩大本次范围。
