# Peer 架构决策记录

创建时间：2026-12-04

最后更新：2026-12-16

[ADR 文档图谱](00-adr-map.md)是动态权威目录。它维护完整目录、接受状态、历史同号文件、编号统计与下一可用编号。新增或修订决策按[变更入口](../../playbook/change-intake.md)同步图谱。本页不再写死最新 ADR 编号。

方案 B 架构决定见 [ADR 163](./163-single-logical-conversation-unified-sqlite-kernel-and-worker-mailbox.md)（Accepted，Item #530）。单逻辑主会话、单一 SQLite 任务真值与轻量 Worker 邮箱部分替代 ADR 159–162，三项边界与 Frost v2 原型已冻结，在线替换随 Wave 4 完成。

主会话编排专题见 [ADR 162 · 主会话静默编排时间轨、NO_REPLY 静默轮、活体守望行与内联实体深链](162-quiet-orchestration-rail-silent-turns-and-inline-entity-links.md)（Accepted，Item #504）。[Item #523](./162-quiet-orchestration-rail-silent-turns-and-inline-entity-links.md#item-523-quiet-rail) 补充活动主聊静默轨资格与[核验受阻回执](./159-matter-first-collaboration-bus-and-file-backed-handoff.md#item-523-receipt)。
