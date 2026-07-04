# 证据边界：我们知道什么，不知道什么

## 1. 可高置信确认

### 产品与业务事实

- Palantir 当前公开四个主要平台：Gotham、Foundry、Apollo、AIP。[SRC-0001](https://www.sec.gov/Archives/edgar/data/1321655/000132165526000011/pltr-20251231.htm)
- 公司成立、Gotham 与 Foundry 的历史发布时间可以从 SEC 文件确认。[SRC-0003](https://www.sec.gov/Archives/edgar/data/1321655/000119312520230013/d904406ds1.htm)
- FY2025 和 Q1 2026 的财务、客户和收入结构来自监管披露。[SRC-0001](https://www.sec.gov/Archives/edgar/data/1321655/000132165526000011/pltr-20251231.htm) [SRC-0002](https://www.sec.gov/Archives/edgar/data/1321655/000132165526000028/pltr-20260331.htm)
- 公司明确披露复杂实施、长销售周期、持续服务、第三方依赖、AI、监管和人才风险。

### 公开产品行为

- Ontology 的对象、关系、函数、Action 和权限概念；
- MMDP 公开支持的数据格式、接口和计算引擎；
- AIP Evals 的测试与比较模型；
- webhook 的写回和 side-effect 语义；
- Apollo 的 Plan、约束、渠道、健康、召回、回滚与审批；
- Markings、审计日志和分支机制。

这些内容可用于接口和架构层判断，但仍是厂商公开文档描述。

## 2. 属于厂商表述

以下内容不能仅凭官方文档写成独立事实：

- “任意数据、任意计算、任意模型、任意环境”的完整程度；
- “零停机”“军用级”“最严格环境”等泛化效果；
- Ontology 相对所有知识图谱或语义平台的领先程度；
- AIP 在生产环境的准确率和安全效果；
- Apollo 在所有客户环境的升级成功率；
- FDE 对客户收益的因果贡献。

报告对这些内容使用“Palantir 描述”“官方文档称”等归因。

## 3. 有独立证据但结论存在争议

### 锁定与主权

- 英国议会委员会将 Palantir 依赖视为公共系统的薄弱点并建议退出计划。[SRC-0020](https://publications.parliament.uk/pa/cm5902/cmselect/cmsctech/61/report.html)
- Palantir 文档同时公开多种开放格式、API 和计算接口。[SRC-0006](https://www.palantir.com/docs/foundry/architecture-center/multimodal-data-plane)

可确认的是“锁定风险引发正式政策担忧”和“平台提供开放接口”，不能仅据其中一方证明完全开放或完全封闭。

### NHS 价值

- NHS England 报告采用和收益，也承认需要加强独立验证与采用支持。[SRC-0022](https://www.england.nhs.uk/long-read/federated-data-platform-programme-board-minutes-26-march-2026/)
- BMJ 对一个主要试点的收益证据提出质疑。[SRC-0023](https://www.bmj.com/content/393/bmj.s680)

可确认的是收益归因仍需更强评估，不能外推为全部 FDP 无效。

### 数据控制与信任

- NHS England 说明 NHS 机构保持 controller 身份，供应商不能为自身目的使用数据。[SRC-0030](https://www.england.nhs.uk/digitaltechnology/nhs-federated-data-platform/fdp-faqs/)
- 议会、人权组织和员工团体仍然提出主权、用途和信任担忧。

法律控制、技术权限和社会信任是三个不同问题。

## 4. 研究推断

以下判断由公开机制推导，不声称是 Palantir 内部事实：

- Palantir 的主要壁垒更可能位于“共享 Ontology + 行动模型 + 交付能力”，而不是数据存储或基础模型。
- 开放数据格式只能缓解底层锁定，无法自动消除语义、应用、流程和人才锁定。
- FDE 同时是产品反馈优势和规模扩张瓶颈。
- Ontology 若缺乏 owner、版本与退役机制，会形成语义和变更债务。
- AIP 连接 Action 后，模型风险会从信息质量升级为行动安全。
- 卫星真实指令不能直接依赖普通 webhook 语义。

这些结论均可被后续竞品研究、产品试用或 PoC 反证。

## 5. 当前无法公开确认

- Palantir 所有后端服务、数据库和消息系统的完整拓扑；
- 具体客户环境的真实性能、容量上限和单位成本；
- 所有安全认证范围与每个产品功能的覆盖关系；
- AIP 在不同模型、语言和任务上的统一准确率；
- 客户从 Palantir 完整迁出的实际工作量分布；
- FDE 在每个项目中的人员规模和定制代码占比；
- Gotham 当前全部任务模块和涉密能力；
- Apollo 断连环境的全部同步、密钥和故障细节；
- 对卫星在轨飞行软件和安全关键控制的适用性。

## 6. 对后续阶段的要求

Checkpoint 3 对标研究必须：

- 使用相同证据标准验证竞品，不因资料多寡产生偏差；
- 区分原生、组合、合作伙伴与定制能力；
- 重点寻找退出、迁移、定价和真实实施证据；
- 不把产品功能表当作生产可行性；
- 对国内方案单独验证私有化、信创、离线和国产算力。

