# 跨行业案例与卫星迁移

## 1. 迁移方法

案例不以客户名单计数，而拆成：

`原问题 → 原系统约束 → 采用能力 → 组织条件 → 可核验效果 → 局限 → 卫星迁移`

```mermaid
flowchart LR
  A["行业问题<br/>碎片数据、跨组织协同、关键资产"]
  B["共同机制<br/>语义对象 + 状态 + 关系"]
  C["决策闭环<br/>检测—推演—审批—行动—反馈"]
  D["行业所有者<br/>规则、责任、效果基线"]
  E["卫星迁移<br/>星座实时运营图与受控编排"]
  A --> B --> C --> E
  D --> B
  D --> C
  N["不能直接迁移<br/>飞行安全认证｜硬实时控制｜真实在轨参数｜指挥责任"]
  C -.边界.-> N
  X["来源：Airbus SRC-0053/0054；Army SRC-0055/0057；PG&E SRC-0058/0059；<br/>NHS SRC-0020/0022/0030；Citi SRC-0060/0061；综合判断 CLM-0072/0077"]
  E --> X
```

> 图3-3 跨行业机制向卫星互联网迁移。来源：依据 `SRC-0053` 至 `SRC-0061`、`SRC-0020`、`SRC-0022`、`SRC-0030` 综合绘制；研究判断见 `CLM-0072`、`CLM-0077`。图表登记：`FIG-0011`。

## 2. 国防：美国陆军数据与 AI 采购

### 问题与机制

陆军将多个数据与软件需求整合进企业协议，并扩大 Maven Smart System 软件许可。2025 年陆军说明该协议合并 75 个合同，期限最多十年、上限 100 亿美元；上限不是承诺支出。[SRC-0055](https://www.army.mil/article/287506/u_s_army_awards_enterprise_service_agreement_to_enhance_military_readiness_and_drive_operational_efficiency) 国防部合同公告记录 Maven 许可修改，但合同金额只证明采购规模。[SRC-0056](https://www.defense.gov/News/Contracts/Contract/Article/4194643/)

### 证据边界

GAO 对国防 AI 的一般审计指出可用训练数据、技能、采购周期和从研发向项目过渡是持续挑战。[SRC-0057](https://www.gao.gov/products/gao-22-104765) 因而不能从合同扩张推断模型可靠、用户采用或任务优势。

### 卫星迁移

- 可迁移：跨安全域数据、统一任务对象、模型服务、战术边缘和采购整合；
- 需改造：星地断链、通信窗口、轨道力学、频谱和确定性安全；
- 不可照搬：作战指挥权、目标规则和外国供应链。

**失败教训：** 若数据准备、用户训练和系统过渡未纳入计划，平台许可会先于可用能力扩张。

## 3. 航空：Airbus Skywise

### 问题与机制

Skywise 由 Airbus 的 OEM 知识与 Palantir 平台能力结合，把工程、维修和运营数据置于共同上下文。Airbus 2026 年称近 12,000 架飞机已连接，并把 Skywise 与 Navblue 整合，覆盖飞行、技术和地面运行。[SRC-0053](https://www.airbus.com/en/newsroom/stories/2026-04-with-skywise-airbus-is-re-imagining-the-digital-sky)

### 效果和限制

连接规模是采用证据，不是所有应用的效果证据。真正可迁移的结构是：

- 领域所有者掌握对象语义；
- 平台连接机队、运营商、维修和供应商；
- 形成可复用应用，而非一次性分析；
- OEM 全局经验与单个运营商数据结合。

### 卫星迁移

星座运营方应扮演 Airbus 的角色：掌握卫星、载荷、链路、任务、资源和风险语义，平台厂商只提供通用能力。若本体与核心应用由外部集成商永久控制，无法形成自主行业平台。

## 4. 制造与供应链：Airbus 供应商协同

Airbus 2018 年披露 Skywise Dispatch 用共同事实源协调需求、装配配置和供应商计划；Premium Aerotec 的五个职能报告节省 25% 时间。质量应用在 Thales 的特定部件上报告减少约 30% 非符合项导致的拆卸。[SRC-0054](https://www.airbus.com/en/newsroom/press-releases/2018-07-airbus-extends-skywise-to-suppliers)

### 迁移机制

- 需求、资源、计划、例外和原因必须成为共同对象；
- 参与方保留本地系统，但共享状态与责任；
- 指标精确到流程和对象，而不是笼统“效率提升”。

### 限制

这是早期参与者自述，范围窄且没有独立审计。卫星项目不能直接套用 25%/30% 为收益假设。

### 卫星迁移

对应星座的地面站、测控、网络、载荷、客户任务和安全团队协同，尤其适合通信容量与遥感任务两个闭环。

## 5. 能源与关键基础设施：PG&E

PG&E 与 Palantir 的公告及 CPUC 材料证明 Foundry 被用于电网和野火风险相关数据与决策流程。[SRC-0058](https://investors.palantir.com/news-details/2021/Palantir-Providing-Technology-to-Enhance-Safety-and-Reliability-of-Electric-Grid-in-California/) [SRC-0059](https://docs.cpuc.ca.gov/PublishedDocs/SupDoc/A2306008/7771/542129095.pdf)

### 可迁移模式

- 把资产、环境、风险模型和操作状态置于同一风险图；
- 面向事件进行影响范围和方案比较；
- 决策保留运营审批和监管证据。

### 关键反例

公共安全结果由传感器、气象、植被管理、设备改造、风险模型、流程和平台共同产生，公开资料无法隔离 Palantir 的因果贡献。卫星方案同样不能把“碰撞减少”或“SLA 提升”全部归因于平台。

## 6. 医疗：NHS Federated Data Platform

Checkpoint 2 已形成双面证据：

- NHS 报告平台产品与采用带来运营收益，同时记录数据质量、采用支持和独立验证需求。[SRC-0022](https://www.england.nhs.uk/long-read/federated-data-platform-programme-board-minutes-26-march-2026/)
- BMJ 对部分显著效果的因果证据提出质疑。[SRC-0023](https://www.bmj.com/content/393/bmj.s680)
- NHS 强调本地机构保持数据控制者身份；英国议会委员会则建议准备退出计划。[SRC-0030](https://www.england.nhs.uk/digitaltechnology/nhs-federated-data-platform/fdp-faqs/) [SRC-0020](https://publications.parliament.uk/pa/cm5902/cmselect/cmsctech/61/report.html)

### 卫星迁移

- 可迁移：中央标准、共同产品、本地责任、分级权限；
- 必须增加：保密域、断链副本、指挥责任、专业系统执行边界；
- 失败条件：没有独立效果评估、退出能力或公众/组织信任。

## 7. 金融：Citi Wealth

Citi 公开讨论与 Palantir 的合作，强调 AI 只在流程中按价值逐步插入，并通过持续监控与信任建设扩大使用，而非一次性全自动化。[SRC-0060](https://www.citigroup.com/global/insights/revolutionizing-and-disrupting-wealth-management)

Palantir 页面称 Global Federated Customer Master 将所选开户过程从九天缩到秒级，并减少参与人员；这些是合作方自述，公开范围和独立验证不足。[SRC-0061](https://www.palantir.com/offerings/financial-services/)

### 卫星迁移

- 对象统一：客户/账户对应卫星/任务/资源；
- 策略即代码：KYC/合规对应频谱、任务、安全和审批规则；
- 渐进自动化：先建议，再半自动，最后只对低风险动作自动执行；
- 全程审计：每次数据、模型、规则和人工决定可追溯。

## 8. 跨案例综合

| 模式 | 适用卫星问题 | 成立条件 | 常见失败 |
|---|---|---|---|
| OEM/运营方主导语义 | 全部四场景 | 领域团队长期负责本体 | 外包团队掌握语义资产 |
| 共同事实源 + 本地权责 | 多部门/多站点 | 数据契约、主责和冲突规则 | “统一平台”掩盖责任不清 |
| 风险图 + 推演 + 审批 | 碰撞、故障、重大事件 | 模型验证和责任签署 | 把相关性误当因果 |
| 渐进自动化 | 调度、资源重分配 | 动作分级和回滚 | 从聊天助手直接跳到自动控制 |
| 指标到具体流程 | 所有收益 | 有实施前基线 | 只有宣传口号和累计客户数 |
| 退出与可移植 | 关键基础设施 | 持续导出和替代演练 | 建成后才讨论锁定 |

## 9. 证据阶梯

```mermaid
flowchart TB
  A["1 合同/采用<br/>证明被采购，不证明有效"]
  B["2 厂商或客户效果表述<br/>可说明机制与候选指标"]
  C["3 监管/审计/独立评价<br/>校验边界、风险与因果"]
  D["4 可复算基线与对照<br/>才能支持投资回报判断"]
  A --> B --> C --> D
  U["本阶段证据分布<br/>Army：1+3｜Airbus：2｜PG&E：1+3｜NHS：2+3｜Citi：2"]
  B --> U
  X["来源：SRC-0054至SRC-0061、SRC-0020至SRC-0030；<br/>证据协议：00_charter/03_EVIDENCE_PROTOCOL.md；访问日期：2026-07-03"]
  D --> X
```

> 图3-4 行业案例证据阶梯。来源：`SRC-0054` 至 `SRC-0061`、`SRC-0020` 至 `SRC-0030`，并遵循[证据协议](../00_charter/03_EVIDENCE_PROTOCOL.md)。图表登记：`FIG-0012`。
