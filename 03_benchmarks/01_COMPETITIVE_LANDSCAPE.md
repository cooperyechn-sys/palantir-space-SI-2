# 竞争格局：谁在什么层面与 Palantir 对标

## 1. 分类原则

本研究不以“功能名称相似”判定竞争关系，而看是否同时覆盖：

1. 多源数据及实时状态；
2. 稳定的领域语义/对象关系；
3. 模型、仿真与 Agent；
4. 业务流程、人工权限和行动写回；
5. 安全、审计、部署与持续交付；
6. 行业应用和实施方法。

由此分成直接竞争、组合替代、局部替代、专业互补和自主集成五类。

```mermaid
flowchart TB
  P["参考范式：Palantir<br/>数据—语义—AI—工作流—行动"]
  D["直接/近邻竞争<br/>C3 AI｜Anduril Lattice｜Scale Donovan"]
  L["数据与AI局部替代<br/>Databricks｜Snowflake｜Dataiku｜SAS"]
  C["云组合替代<br/>Microsoft｜AWS｜Google Cloud｜IBM"]
  I["工业语义互补<br/>Siemens Xcelerator｜SAP"]
  CN["国产组合底座<br/>华为｜阿里云｜腾讯云"]
  S["卫星专业系统<br/>Hifly｜OS/COMET｜OpenSpace｜Spacetime"]
  O["自主集成<br/>开源组件 + 自研卫星语义/决策层"]
  P --- D
  P --- L
  P --- C
  P --- I
  P --- CN
  P --- S
  P --- O
  X["来源：SRC-0031至SRC-0052、SRC-0065至SRC-0067；<br/>分类为研究判断 CLM-0053至CLM-0062；访问日期：2026-07-03"]
  O --> X
```

> 图3-1 对标产品分层地图。来源：研究团队根据 `SRC-0031` 至 `SRC-0052`、`SRC-0065` 至 `SRC-0067` 重绘并分类；完整链接见[参考文献](06_REFERENCES.md)。图表登记：`FIG-0008`。分类是研究判断，不代表厂商自我定位。

## 2. 直接或近邻竞争

### 2.1 C3 Agentic AI Platform

C3 8.9 文档把 Type System 描述为统一定义数据关系、工作流、分析甚至 UI 行为的模型驱动架构，并覆盖数据接入、批流处理、ML/LLM、部署和应用套件。这与 Palantir Ontology 及应用闭环最接近。[SRC-0031](https://docs.c3.ai/docs/platform/8.9/topic/platform-overview)

**差异和待验证：**

- C3 的公开资料强于企业 AI 应用与资产/供应链套件；
- Palantir 的公开资料强于细粒度对象权限、行动类型、跨环境 Apollo 运维和高敏任务案例；
- 公开资料无法比较真实实施周期、性能、总成本和断链运行。

结论：**直接竞争候选，必须 PoC，不能凭文档判胜负。**

### 2.2 Anduril Lattice 与 Scale Donovan

两者不是传统企业数据平台，却在传感器—决策—执行、任务 Agent、隔离部署和模型评估上更接近高强度任务行动层。[SRC-0042](https://www.anduril.com/lattice/) [SRC-0043](https://scale.com/donovan)

结论：**任务层近邻**。其缺点是公开接口、数据治理细节、许可和中国可用性不足，不构成现实国内采购路线，但值得研究设计模式。

## 3. 数据与 AI 局部替代

### Databricks

Unity Catalog 把数据与 AI 资产作为可授权对象，提供访问控制、血缘、审计、质量、共享和 AI 治理；还存在开源实现。[SRC-0034](https://docs.databricks.com/gcp/en/data-governance/unity-catalog) 优势是开放数据生态和工程底座，缺口是业务对象行为、审批流程和对外行动的统一运行时。

### Snowflake

Horizon Catalog 已强调跨引擎 Iceberg、语义视图、血缘、查询层策略和 AI 护栏；Cortex Agents 负责结构化/非结构化检索与工具编排。[SRC-0035](https://docs.snowflake.com/en/user-guide/snowflake-horizon) [SRC-0036](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents) 优势是治理一致性，缺口是私有/断链部署和专业行动控制。

### Dataiku 与 SAS

Dataiku DSS 14 具有 AI 治理、部署审批、LLM Mesh、RAG、评估和 Kubernetes 部署能力。[SRC-0032](https://doc.dataiku.com/dss/latest/governance/index.html) SAS Viya 以 Kubernetes 为部署基线，在分析、模型管理和决策方面成熟。[SRC-0033](https://documentation.sas.com/doc/nl/sasadmincdc/v_039/viyaov/n00000sasviya000architecture.htm)

结论：这四类平台都能替代 Palantir 的部分数据/AI能力；只有增加领域模型、应用、工作流和执行适配后，才可能成为整体替代路线。

## 4. 云厂商组合

Microsoft Fabric 将数据接入、工程、实时、数仓、BI 和 OneLake 汇合，并与 Microsoft Foundry 连接模型和 Agent。[SRC-0037](https://learn.microsoft.com/en-us/fabric/fundamentals/microsoft-fabric-overview) AWS 可用数据服务、Bedrock、IoT TwinMaker 和 Ground Station 组合数据、AI、数字孪生和卫星接入。[SRC-0062](https://docs.aws.amazon.com/bedrock/latest/userguide/agents.html) [SRC-0064](https://docs.aws.amazon.com/iot-twinmaker/latest/guide/what-is-twinmaker.html) Google Cloud 可由 BigQuery/Knowledge Catalog 与 Vertex AI Agent Engine 组合数据治理、Agent 运行、评估和可观测，但同样不原生提供卫星任务闭环。[SRC-0066](https://docs.cloud.google.com/bigquery/docs/data-governance) [SRC-0067](https://cloud.google.com/vertex-ai/generative-ai/docs/agent-engine/overview)

组合路线的关键风险：

- 权限语义跨多个服务复制；
- 计费和版本变化分散；
- 故障定位与责任边界变复杂；
- 产品生命周期会变化。AWS 当前文档对 Bedrock Agents Classic 的新客户迁移提示，就是易变性的直接例子。[SRC-0062](https://docs.aws.amazon.com/bedrock/latest/userguide/agents.html)

## 5. 工业语义和数字孪生

Siemens Xcelerator 把工程、生产和运行的数字线程、仿真和 OT 集成作为核心，适合补足卫星制造/设备工程语义。[SRC-0040](https://www.siemens.com/en-us/company/digital-transformation/) SAP Datasphere 更适合连接 ERP 业务语义和企业流程。[SRC-0041](https://help.sap.com/docs/r/product/SAP_DATASPHERE)

它们的价值是**深领域互补**，不是替换 TT&C 或形成全星座任务控制。

## 6. 中国自主技术栈

华为 DataArts/ModelArts、阿里云 DataWorks/PAI、腾讯 WeData/TI 可以构成国产数据与 AI 底座。公开资料覆盖接入、开发、治理、安全、模型训练和部署；腾讯 TI 明确列出私有化和专属云部署。[SRC-0044](https://support.huaweicloud.com/intl/en-us/productdesc-dataartsstudio/dataartsstudio_07_001.html) [SRC-0045](https://support.huaweicloud.com/intl/en-us/productdesc-modelarts/modelarts_01_0001.html) [SRC-0046](https://help.aliyun.com/en/dataworks/user-guide/what-is-dataworks) [SRC-0047](https://cloud.tencent.com/product/ti)

必须在采购前验证：

- 私有化版本与公有云版本的功能差；
- 国产 CPU/GPU、数据库、中间件和操作系统兼容清单；
- 离线升级、漏洞修复和长期支持；
- 行列/对象/动作级权限是否能统一；
- 数据和模型格式能否完整导出；
- 实时流、时空数据和跨域优化的性能。

## 7. 卫星专业平台

| 产品 | 权威能力 | 与类 Palantir 层的关系 |
|---|---|---|
| GMV Hifly | 卫星监视控制、自动化、舰队扩展、API/SDK | 保留为飞行操作权威系统 |
| Peraton OS/COMET | TT&C、指令序列、护栏、审批、审计、I&T | 保留为指令和遥测权威系统 |
| Kratos OpenSpace | RF虚拟化、VNF服务链、地面网络控制 | 接收资源意图并返回执行状态 |
| AWS Ground Station | 地面站联系、调度、云处理 | 可作为接入组件，不作为主权平台 |
| Aalyria Spacetime | 多域网络拓扑与资源编排 | 与通信资源优化层互补 |

来源：[SRC-0048](https://www.gmv.com/en/products/space/hifly)、[SRC-0049](https://www.peraton.com/capabilities/operations/os-comet)、[SRC-0050](https://www.kratosdefense.com/newsroom/kratos-introduces-openspace-platform-supporting-dynamic-software-defined-satellite-ground-systems)、[SRC-0051](https://docs.aws.amazon.com/ground-station/latest/ug/what-is.html)、[SRC-0052](https://docs.spacetime.aalyria.com/api/federation/)。

## 8. 竞争格局最终判断

- **完整直接竞争**：C3 AI 是主要候选，但需实测。
- **任务行动层近邻**：Anduril、Scale。
- **数据/AI 局部替代**：Databricks、Snowflake、Dataiku、SAS。
- **组合替代**：Microsoft、AWS、Google Cloud、IBM；国内为华为、阿里云、腾讯云。
- **领域互补**：Siemens、SAP。
- **必须保留的专业系统**：TT&C、飞行动力学、RF/地面网、载荷处理。
- **推荐自主部分**：卫星领域本体、跨域资源决策、策略/审批/责任模型、开放适配层。
