# Palantir 深度拆解与卫星互联网适配综合报告

## 1. 研究结论

Palantir 的核心价值不是单点数据、BI或大模型能力，而是以 Ontology 将数据、业务对象、逻辑、权限、模型、应用和行动连接成可治理闭环。其优势成立的前提也是主要困难来源：深度实施、领域人才、本体治理、工作流锁定和高成本组织改造。

详见：

- [Palantir深度拆解](../02_palantir/01_DEEP_DIVE.md)
- [困难与潜在风险](../02_palantir/02_RISK_CARDS.md)
- [证据边界](../02_palantir/03_EVIDENCE_BOUNDARIES.md)

## 2. 对标结论

没有公开证据证明一款产品能完整替代 Palantir：

- C3 AI 最接近模型驱动企业应用平台；
- Databricks、Snowflake、Dataiku、SAS 是数据/AI局部替代；
- Microsoft、AWS、Google、IBM 是组合替代；
- Anduril、Scale 是任务行动层近邻；
- 华为、阿里云、腾讯云适合国产底座；
- Hifly、OS/COMET、OpenSpace、Spacetime 是必须协作的卫星专业能力。

详见[竞争格局](../03_benchmarks/01_COMPETITIVE_LANDSCAPE.md)和[能力矩阵](../03_benchmarks/02_CAPABILITY_MATRIX.md)。

## 3. 行业经验

Airbus、陆军、PG&E、NHS、Citi等案例共同表明：价值来自领域所有者掌握语义、流程和责任，而不是简单接入数据。合同和客户陈述不能代替独立效果验证。

详见[跨行业案例](../03_benchmarks/03_INDUSTRY_CASES.md)。

## 4. 卫星适配

四场景均有价值，但自动化边界不同：

- 遥感：高适配，优先PoC；
- 通信：高价值，保留硬实时控制器；
- 碰撞：辅助决策可行，自动机动禁止；
- 星上计算：有界试验，最后推进。

详见[四场景](../04_satellite/03_END_TO_END_SCENARIOS.md)和[适配矩阵](../04_satellite/07_PALANTIR_SATELLITE_FIT_MATRIX.md)。

## 5. 总体设计

目标采用八平面架构、三层部署、零信任、策略即代码、证据链和渐进授权。详见[总体架构](../05_architecture/01_TARGET_ARCHITECTURE.md)。

## 6. 价值—风险

```mermaid
flowchart TB
  V["价值<br/>处置更快｜资源更优｜人员可扩展｜经验沉淀"]
  M["机制<br/>统一语义｜仿真优化｜审批写回｜反馈学习"]
  R["风险<br/>权威侵入｜状态过期｜AI越权｜锁定｜成本"]
  C["控制<br/>专业系统权威｜有效期｜分级授权｜开放出口"]
  D["结论<br/>收益必须在PoC中扣除集成、保障、双轨和退出成本"]
  V --> M --> D
  R --> C --> D
  NOTE["来源：SRC-0001、SRC-0054、SRC-0074/0077/0079；<br/>CLM-0101/0102；RSK-0016至0025"]
  D --> NOTE
```

> 图6-3 价值、机制、风险与控制。来源见图内；登记：`FIG-0032`。

## 7. 最终判断

结论不是“全面复制 Palantir”，而是**借鉴其闭环范式，建设自主可控的卫星领域平台，并用专业系统、公开接口、分级授权和退出设计约束它**。
