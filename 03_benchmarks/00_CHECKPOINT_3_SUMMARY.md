# Checkpoint 3 评审摘要

## 一句话结论

不存在一款经公开证据证明可在中国大型星座中“直接复制 Palantir 全栈”的产品。最可行的候选路线是：**国产数据/AI底座 + 自主卫星语义与决策层 + 成熟测运控、飞行动力学、地面网络和载荷专业系统**。这是阶段性建议，必须在 Checkpoint 4 的四个端到端场景中证伪或确认。[CLM-0073](../01_evidence/claim_register.csv) [CLM-0074](../01_evidence/claim_register.csv)

## 十项关键结论

1. **C3 AI 是公开资料中最接近的企业级直接对标。** 它同样以类型系统承载数据关系、流程、分析和应用逻辑，但公开资料不足以证明其在高敏任务、跨环境交付和复杂行动治理上达到 Palantir 的成熟度。[SRC-0031](https://docs.c3.ai/docs/platform/8.9/topic/platform-overview)
2. **湖仓平台不是完整替代。** Databricks 和 Snowflake 已覆盖治理、语义、AI/Agent 等大量能力，但从“受治理数据”走到“跨系统行动闭环”仍需领域应用、流程、审批、仿真和执行适配。[SRC-0034](https://docs.databricks.com/gcp/en/data-governance/unity-catalog) [SRC-0035](https://docs.snowflake.com/en/user-guide/snowflake-horizon)
3. **云厂商可以组合出宽能力面，但组合责任不会消失。** Microsoft Fabric/Foundry/Purview/Power Platform 或 AWS 数据/AI/IoT 服务可覆盖多数模块，架构一致性、跨服务权限、版本变化和退出能力由建设方承担。[SRC-0037](https://learn.microsoft.com/en-us/fabric/fundamentals/microsoft-fabric-overview) [SRC-0062](https://docs.aws.amazon.com/bedrock/latest/userguide/agents.html)
4. **任务级平台是行动层近邻。** Anduril Lattice 和 Scale Donovan 更接近实时态势、任务 Agent 和受控行动，但公开技术细节少，不能以营销页面完成采购判断。[SRC-0042](https://www.anduril.com/lattice/) [SRC-0043](https://scale.com/donovan)
5. **工业平台贡献领域深度。** Siemens Xcelerator 的数字孪生、数字线程和 OT 集成，SAP Datasphere 的业务语义，可作为工程/企业域互补层，不宜被视为统一星座任务平台。[SRC-0040](https://www.siemens.com/en-us/company/digital-transformation/) [SRC-0041](https://help.sap.com/docs/r/product/SAP_DATASPHERE)
6. **国产平台适合做底座，不自动产生卫星决策操作系统。** 华为、阿里云、腾讯云公开资料支持数据治理、AI生命周期和私有/专属部署等能力，但共享卫星本体、跨域优化、责任模型和指令闭环仍需自研或深度集成。[SRC-0044](https://support.huaweicloud.com/intl/en-us/productdesc-dataartsstudio/dataartsstudio_07_001.html) [SRC-0046](https://help.aliyun.com/en/dataworks/user-guide/what-is-dataworks) [SRC-0047](https://cloud.tencent.com/product/ti)
7. **专业卫星系统不是被替换对象。** Hifly、OS/COMET 在 TT&C、指令序列、自动化和人工审批上有长期积累；OpenSpace、Spacetime 分别覆盖软件定义地面和多网络编排。类 Palantir 层应通过意图、计划、审批请求和回执与它们协作。[SRC-0048](https://www.gmv.com/en/products/space/hifly) [SRC-0049](https://www.peraton.com/capabilities/operations/os-comet) [SRC-0050](https://www.kratosdefense.com/newsroom/kratos-introduces-openspace-platform-supporting-dynamic-software-defined-satellite-ground-systems) [SRC-0052](https://docs.spacetime.aalyria.com/api/federation/)
8. **跨行业成功的共同机制不是“大数据”，而是领域所有权。** Airbus Skywise 的持久性来自 OEM 语义、应用和生态治理；星座方案也必须由卫星运营方掌握领域模型与责任规则。[SRC-0053](https://www.airbus.com/en/newsroom/stories/2026-04-with-skywise-airbus-is-re-imagining-the-digital-sky)
9. **合同规模不能替代效果证据。** 美军协议证明采购扩张，不能单独证明任务效果；PG&E、NHS 和 Citi 案例同样需要区分部署、厂商/客户效果表述和独立验证。[SRC-0055](https://www.army.mil/article/287506/u_s_army_awards_enterprise_service_agreement_to_enhance_military_readiness_and_drive_operational_efficiency) [SRC-0057](https://www.gao.gov/products/gao-22-104765)
10. **当前不能给出可信 TCO 数字。** 许可、适配、数据清理、保密认证、运行保障、迁移和退出成本取决于配置。Checkpoint 3 只给成本驱动因素与相对负担，不伪造报价。[CLM-0075](../01_evidence/claim_register.csv)

## 建议带入 Checkpoint 4 的假设

- H1：统一语义层应自主掌控，底层数据/AI平台可以替换。
- H2：专业控制系统保持飞行与网络执行权；综合平台只发受约束意图或计划。
- H3：通信资源协同和遥感任务编排适合先进入辅助决策；碰撞机动执行保持更强人工与专业软件边界。
- H4：每个场景必须同时比较“组合建设”和“维持现状”，否则无法证明平台化收益。
- H5：若无法建立跨部门对象主责、数据授权和指标基线，则暂停建设统一行动层。

## 本阶段完成度

- 23 条产品/路线记录；
- 23×9 维能力矩阵；
- 6 个行业案例卡；
- 37 条新增来源、26 条新增主张；
- 5 张带图内来源标识的可编辑图；
- 购买、集成、二开、自研和暂缓边界。

## 评审请求

请确认以下任一结论：

- **通过**：进入 Checkpoint 4，按四个卫星闭环验证上述组合路线；
- **修改后通过**：指出需增加的产品、国家/地区或行业案例；
- **不通过**：重做对标口径或证据范围。
