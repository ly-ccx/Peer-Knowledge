# ADR 153 · 统一模型定价目录与多币种账本

- 日期：2026-12-05
- 状态：已采纳，Item #185，rc.52
- 衔接：[ADR 25](25-runtime-usage-ledger.md)、[ADR 142](142-channel-local-monthly-spend-budget-and-isolated-sync.md)、[ADR 150](150-pluggable-multi-runtime-harness-and-unified-usage-monitoring.md) D6

Rust Core 负责模型归一化和结算。随包目录保存可审计的构建来源、版本与内容哈希。目录编译时合并 models.dev、genai-prices 和已核实的国内官方人民币价格。查询先按渠道精确匹配，再按精确模型、日期去尾及等价分隔符匹配。保留模型版本、定价生效窗口与适用渠道。不猜测跨代模型和汇率。启动和空闲只用本地数据。显式刷新如提供，需要独立节流并校验磁盘快照。

请求依次采用服务商实付、用户配置、官方阶梯/生效期和目录参考价。缺少适用费率的剩余用量计入缺价。原有 Gemini 官方规则和 USD 预算对旧读端继续兼容。L1 写入时冻结金额、币种、定价来源、目录版本与费用性质。requests.jsonl 继续使用 schema v2，历史 USD 字段仍可读取，USD 写入保留兼容字段。

L2 继续只在启用后读本机日志。Claude 使用消息模型，Codex 使用同文件最近已知模型，仅对原合同承认的确认差量定价。使用观察时间选择费率，标为订阅折算，并通过已有可验证 upstream key 避免 L1/L2 重算。索引在投影或目录版本变化时事务重建，源日志保持原字节。快照按币种和费用性质提供独立合计。桌面展示可标明 L1 估算和 L2 参考值，官方窗口、渠道账单和 USD 预算保留各自口径。
