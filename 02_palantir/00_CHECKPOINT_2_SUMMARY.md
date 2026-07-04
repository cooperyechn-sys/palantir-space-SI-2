# Checkpoint 2 摘要：Palantir 深度拆解

研究截止日期：2026-07-03

## 一句话判断

Palantir 最值得卫星互联网借鉴的不是某个数据库、LLM 或可视化工具，而是把**数据、领域语义、确定性逻辑、AI、人员权限和受控行动**放进同一套运行与治理模型；它最危险的地方也恰好在这里——平台一旦承载组织的共同语义和行动流程，其价值与替换成本会同时增长。

## 核心结论

1. **产品边界已经融合。** Foundry 是数据与业务应用底座，AIP 将模型和 Agent 接入 Ontology，Apollo 管理跨环境软件生命周期，Gotham 是面向国防情报任务的应用体系；四者并非四套平行孤岛。[SRC-0001](https://www.sec.gov/Archives/edgar/data/1321655/000132165526000011/pltr-20251231.htm) [SRC-0004](https://www.palantir.com/docs/foundry/architecture-center/platforms)
2. **Ontology 是技术重心。** 它不只是知识图谱或语义层，还同时表达对象、关系、函数、行动和安全，并把分析结果连接回业务系统。[SRC-0005](https://www.palantir.com/docs/foundry/architecture-center/ontology-system) [SRC-0029](https://www.palantir.com/docs/foundry/ontology/overview)
3. **“闭环”不等于强一致控制系统。** 官方文档明确说明：外部 writeback 成功后，Ontology 更新仍可能失败；异步 side effect 也不保证顺序。因此安全关键指令必须通过独立的命令授权、幂等、状态机与回执网关。[SRC-0012](https://www.palantir.com/docs/foundry/action-types/webhooks)
4. **AIP 的优势来自上下文和治理，而非独占模型。** AIP 支持多模型、工具、Ontology、评估和应用集成；模型本身来自多家供应商，差异化主要在企业上下文、行动接口和运行治理。[SRC-0009](https://www.palantir.com/docs/foundry/architecture-center/aip-architecture) [SRC-0010](https://www.palantir.com/docs/foundry/aip-evals/overview)
5. **Apollo 是经常被低估的能力。** Plan、约束、健康晋级、召回、回滚、审批和断连环境支持，为多环境持续演进提供了统一控制面。[SRC-0015](https://www.palantir.com/docs/apollo/core/introduction) [SRC-0016](https://www.palantir.com/docs/apollo/core/plans-and-constraints) [SRC-0017](https://www.palantir.com/docs/apollo/core/how-apollo-works)
6. **开放接口并不自动消除锁定。** Iceberg、Parquet、REST、JDBC、容器计算和外部引擎降低数据与计算层锁定，但 Ontology、应用、工作流、权限策略、人员技能和行动接口仍会积累高迁移成本。[SRC-0006](https://www.palantir.com/docs/foundry/architecture-center/multimodal-data-plane) [SRC-0007](https://www.palantir.com/docs/foundry/architecture-center/interoperability) [SRC-0020](https://publications.parliament.uk/pa/cm5902/cmselect/cmsctech/61/report.html)
7. **实施复杂性是公司自己承认的现实问题。** 2025年10-K称平台复杂、实施可能漫长，客户需要培训、技术人员及持续 O&M；服务团队会随着客户增长承压。[SRC-0001](https://www.sec.gov/Archives/edgar/data/1321655/000132165526000011/pltr-20251231.htm)
8. **不能把 Palantir 简化成咨询公司。** 专业服务依赖真实存在，但 FY2025 的 GAAP 毛利率为82%、营业利润率为32%，说明产品化和软件经济性也真实存在。[SRC-0001](https://www.sec.gov/Archives/edgar/data/1321655/000132165526000011/pltr-20251231.htm)
9. **信任与主权是技术以外的硬约束。** 英国议会委员会没有否认产品质量，却把关键公共系统对 Palantir 的依赖视为不可接受的薄弱点；NHS England 则强调 NHS 保持数据控制权。这种对立说明合同、退出能力和公众信任必须和功能一起设计。[SRC-0020](https://publications.parliament.uk/pa/cm5902/cmselect/cmsctech/61/report.html) [SRC-0030](https://www.england.nhs.uk/digitaltechnology/nhs-federated-data-platform/fdp-faqs/)
10. **当前困难不等于经营危机。** 截至2026年一季度，Palantir 仍处于高增长和盈利状态；研究应关注复杂实施、责任、锁定、监管和规模化，而不是套用已过时的“持续亏损”叙事。[SRC-0001](https://www.sec.gov/Archives/edgar/data/1321655/000132165526000011/pltr-20251231.htm) [SRC-0002](https://www.sec.gov/Archives/edgar/data/1321655/000132165526000028/pltr-20260331.htm)

## 对卫星互联网的初步启示

- 借鉴 Ontology，但必须设置领域 owner、兼容策略、变更提案和退役机制，预防本体债务。
- 借鉴 AIP 的上下文、评估和审计模式，但 Agent 只能提出或编排方案，不能绕过专业仿真和指令授权。
- 借鉴 Apollo 的跨环境交付模式，但星载软件还需独立满足飞行软件、适航/鉴定、窗口和回退约束。
- 保留开放数据与计算接口，同时把 Ontology、工作流、模型、审计和行动记录纳入可导出、可替换的退出设计。
- 不复制高成本 FDE 依赖；需要把领域工程、模板、测试集和治理规则产品化。

## 本阶段文件

- [深度拆解报告](01_DEEP_DIVE.md)
- [困难与风险卡](02_RISK_CARDS.md)
- [证据边界](03_EVIDENCE_BOUNDARIES.md)
- [图表索引](FIGURE_INDEX.md)
- [来源台账](../01_evidence/source_register.csv)
- [主张台账](../01_evidence/claim_register.csv)
- [风险台账](../01_evidence/risk_register.csv)
- [图表台账](../01_evidence/figure_register.csv)

