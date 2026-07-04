# Palantir 技术、优势与困境深度拆解

研究截止日期：2026-07-03  
证据口径：公开资料；事实、厂商表述、第三方评价、推断和情景分离。

## 1. 研究判断

Palantir 的架构可以压缩为五层：

1. **多模态数据与计算平面**：连接、转换、虚拟化和运行批/流/交互计算；
2. **Ontology 决策模型**：把数据映射为现实对象、关系、规则、状态、行动和权限；
3. **分析、应用与 AI**：让人和模型在同一业务上下文中分析、推演和协作；
4. **行动与反馈闭环**：把决定写回 Ontology 或外部系统，并保留审计和后续反馈；
5. **跨环境运行控制面**：用 Apollo 与 Rubix 管理软件、配置、健康和安全基线。

真正的产品壁垒是这五层之间的连续性，而不是其中任一单点组件。它把通常由数据平台、知识图谱、MLOps、低代码、工作流、安全系统和 DevSecOps 分别完成的工作，组织成一个一致的操作模型。这种集成既减少“最后一公里”的拼装，也把更大的责任和依赖集中到平台。

## 2. 产品演化与边界

### 2.1 演化

- 2003年：公司成立，最初面向美国情报体系的反恐工作。
- 2008年：发布 Gotham。
- 2016年：发布 Foundry，面向商业机构的数据与运营问题。
- 2020年前后：Apollo 已作为 Foundry/Gotham 的持续交付基础设施公开；2021年开始作为商业解决方案对外提供。
- 2023年：AIP 发布，把第三方大模型、已有机器学习和 Foundry/Gotham 的数据与行动能力连接起来。
- 2026年：官方架构以 AIP + Foundry + Apollo 为标准共性平台，Gotham 被表述为建立在 Foundry-managed Ontology 上的国防任务应用体系。

历史节点来源为 SEC 注册文件、年度报告和 AIP 发布说明。[SRC-0003](https://www.sec.gov/Archives/edgar/data/1321655/000119312520230013/d904406ds1.htm) [SRC-0026](https://www.palantir.com/newsroom/letters/our-new-platform/) [SRC-0001](https://www.sec.gov/Archives/edgar/data/1321655/000132165526000011/pltr-20251231.htm)

```mermaid
timeline
    title Palantir 产品重心演化
    2003 : 公司成立
         : 反恐与情报场景
    2008 : Gotham 发布
         : 情报分析与任务协同
    2016 : Foundry 发布
         : 商业数据与运营平台
    2020 : Apollo 作为跨环境交付底座公开
    2021 : Apollo 对外商业化
    2023 : AIP 发布
         : LLM/Agent 接入数据与行动
    2026 : AIP + Foundry + Apollo 共性架构
         : Gotham 作为任务应用体系
```

> 图 2-1 Palantir 产品重心演化  
> 来源：根据 `SRC-0003`、`SRC-0026`、`SRC-0001` 重绘；原始资料为 Palantir SEC S-1、FY2025 10-K 及 AIP 发布信，访问日期：2026-07-03。  
> 图表登记：`FIG-0002`。图中“产品重心”是研究归纳，不代表产品之间存在严格替代关系。

### 2.2 当前边界

| 平台 | 核心职责 | 不应误解为 |
|---|---|---|
| Foundry | 数据连接、转换、治理、Ontology、分析、应用与工作流 | 只有数据湖、ETL 或 BI |
| AIP | 模型目录、LLM/Agent 构建、评估、观测和 Ontology 工具调用 | 自研基础模型公司 |
| Apollo | 软件产品、版本、配置、升级、健康、回滚和跨环境治理 | 仅一套普通 CI/CD |
| Gotham | 面向国防、情报与多模态任务的应用和工具 | 与 Foundry 完全隔离的另一套底座 |

这个边界来自 Palantir 当前官方架构和 FY2025 10-K；它是产品自我描述，不等同于独立验证的竞争优势。[SRC-0004](https://www.palantir.com/docs/foundry/architecture-center/platforms) [SRC-0001](https://www.sec.gov/Archives/edgar/data/1321655/000132165526000011/pltr-20251231.htm)

```mermaid
flowchart TB
    U["业务用户 / 分析师 / 工程师 / 指挥人员"]
    G["Gotham 与行业任务应用"]
    A["AIP：模型、Agent、Evals、自动化"]
    F["Foundry：数据、逻辑、Ontology、应用、工作流"]
    O["Ontology：对象、关系、函数、行动、安全"]
    M["MMDP：多模态数据 / 批流计算 / 外部引擎"]
    R["Rubix：加固 Kubernetes 运行底座"]
    P["Apollo：版本、配置、计划、升级、回滚、审批"]
    E["云 / 私有云 / 本地 / 断连与边缘环境"]

    U --> G
    U --> A
    U --> F
    G --> O
    A --> O
    F --> O
    O --> M
    M --> R
    P --> R
    R --> E
```

> 图 2-2 Palantir 当前平台关系  
> 来源：根据 `SRC-0004`、`SRC-0005`、`SRC-0006`、`SRC-0008` 重绘；原始资料为 Palantir Architecture Center，访问日期：2026-07-03。  
> 图表登记：`FIG-0001`。箭头表示主要依赖关系，不代表完整内部调用拓扑。

## 3. 多模态数据与计算平面

### 3.1 数据层

Palantir 将 MMDP 描述为开放数据和计算架构：

- 表格数据以 Apache Iceberg 为主要表格式，并支持 Parquet；
- 可用 REST、JDBC、S3-compatible 接口访问；
- Virtual Tables 可引用其他平台的数据而不强制复制；
- 支持文档、媒体、流、地理空间和时序/传感器关联数据；
- 可通过 export、webhook 和 source-based transforms 向外同步。

这些接口降低了“数据必须被封闭存入 Palantir 专有格式”的风险，但不能据此推导零迁移成本。[SRC-0006](https://www.palantir.com/docs/foundry/architecture-center/multimodal-data-plane) [SRC-0007](https://www.palantir.com/docs/foundry/architecture-center/interoperability)

### 3.2 计算层

公开文档列出：

- Spark 批计算；
- Flink 流计算；
- DataFusion、Polars、DuckDB 等单节点引擎；
- Compute Modules 容纳客户自己的容器化执行单元；
- 对外部模型服务、HPC、Spark 集群及云端引擎进行编排或计算下推。

因此，Palantir 更像是统一管理多种执行方式的控制与治理层，而不是要求所有逻辑迁移到单一运行时。仍需验证的部分包括：特定客户规模下的性能、成本、跨引擎语义一致性，以及故障模式。[SRC-0006](https://www.palantir.com/docs/foundry/architecture-center/multimodal-data-plane)

## 4. Ontology：从语义层到行动层

### 4.1 四类元素

| 类别 | 主要内容 | 作用 |
|---|---|---|
| Data | 对象、属性、关系、状态和事件 | 建立共享的现实世界表示 |
| Logic | 函数、规则、模型和优化器 | 计算派生状态与候选方案 |
| Action | 事务、审批、写回、通知与自动化 | 让决定影响系统和现实流程 |
| Security | 身份、角色、标记、用途和审计 | 约束谁能看、算、建议和执行 |

Palantir 将其进一步拆成 Language、Engine 和 Toolchain：Language 定义可表达的对象与行动；Engine 提供查询、订阅、事务和物化；Toolchain 让开发者与业务构建者创建应用和工作流。[SRC-0005](https://www.palantir.com/docs/foundry/architecture-center/ontology-system)

```mermaid
flowchart LR
    S["源系统与传感器"] --> D["Data：对象、属性、关系、状态"]
    D --> L["Logic：规则、模型、仿真、优化"]
    L --> H["Human + AI：分析、比较、审批"]
    H --> A["Action：事务、写回、通知、编排"]
    A --> X["外部业务/任务系统"]
    X --> S
    SEC["Security：身份、标记、用途、审计"] -.约束.-> D
    SEC -.约束.-> L
    SEC -.约束.-> H
    SEC -.约束.-> A
```

> 图 2-3 Ontology 的数据—逻辑—行动—安全闭环  
> 来源：根据 `SRC-0005`、`SRC-0011`、`SRC-0029` 重绘；原始资料为 Palantir Ontology 文档，访问日期：2026-07-03。  
> 图表登记：`FIG-0003`。外部系统反馈路径为研究归纳。

### 4.2 Ontology 为什么可能形成壁垒

当多个应用复用同一对象、关系、函数、行动与安全策略时：

- 新应用不用重新解释全部源系统；
- 同一规则可跨界面、分析和 Agent 复用；
- 业务决策以结构化 Action 留下反馈；
- 权限和审计可以跟随对象与行动，而不仅跟随文件；
- 数据、模型和业务人员在同一领域语言上协作。

壁垒不是“有一个知识图谱”，而是语义模型已经连接到生产数据、确定性逻辑、用户界面、权限和写回流程。这也是迁移最困难的部分。

### 4.3 关键限制：行动不等于分布式事务

官方 webhook 文档揭示了一个重要边界：

- writeback webhook 先调用外部系统；调用失败时不修改 Ontology；
- 但外部调用成功后，Ontology 修改仍可能失败；
- side effect 在 Ontology 修改后执行，用户看到成功时它可能尚未完成；
- 多个 side effect 不保证执行顺序。

这意味着它提供的是实用的业务编排语义，而不是跨外部系统的严格原子事务。[SRC-0012](https://www.palantir.com/docs/foundry/action-types/webhooks)

对卫星互联网而言：

- Action 可以创建“候选机动方案”“批准请求”或“执行工单”；
- 真实遥控指令必须经过独立指令网关；
- 指令网关负责幂等键、状态机、双人授权、时效检查、链路确认和最终回执；
- Ontology 用回执对账，不把 UI 成功提示当作星上执行成功。

## 5. AIP：把生成式 AI 放入运营上下文

### 5.1 能力构成

AIP 的公开能力包括：

- 多模型选择与自有模型注册；
- AIP Logic、Chatbot Studio、代码函数和 Agent；
- Ontology 对象、函数与 Action 工具；
- 检索、应用与开发工具链；
- Evals、运行比较、观测与资源治理；
- 与 Workshop、Pipeline Builder、代码仓库和 SDK 的结合。

因此 AIP 的定位不是训练一个“万能大模型”，而是让不同模型在现有数据、安全和行动框架中工作。[SRC-0009](https://www.palantir.com/docs/foundry/architecture-center/aip-architecture) [SRC-0028](https://www.palantir.com/docs/foundry/aip/aip-features)

```mermaid
flowchart LR
    Q["任务 / 用户请求 / 事件"] --> C["受权限约束的 Ontology 上下文"]
    C --> M["模型选择与提示/Agent 逻辑"]
    M --> T["调用查询、函数、仿真或 Action 工具"]
    T --> V["确定性校验与政策约束"]
    V --> H{"风险等级"}
    H -->|低风险| EX["受控执行"]
    H -->|高风险| AP["人工审批 / 专业仿真"]
    AP --> EX
    EX --> O["观测、审计、结果反馈"]
    O --> E["Evals 与版本比较"]
    E --> M
```

> 图 2-4 AIP 在生产闭环中的建议生命周期  
> 来源：根据 `SRC-0009`、`SRC-0010`、`SRC-0011`、`SRC-0013` 重绘；访问日期：2026-07-03。  
> 图表登记：`FIG-0004`。“风险分级—人工审批—专业仿真”是研究建议，不代表所有 AIP 部署默认如此配置。

### 5.2 Evals 的价值与边界

AIP Evals 可以：

- 建立输入和期望输出测试集；
- 定义评价函数；
- 比较函数、提示和模型版本；
- 重复运行以观察随机波动。

这比只做一次演示更接近生产工程，但仍不能消除：

- 未覆盖场景；
- 数据漂移；
- 工具副作用；
- 权限配置错误；
- 模型或提示注入；
- 组织将建议误当确定事实。

Palantir 的 FY2025 10-K 也明确披露模型缺陷、数据质量、偏差、幻觉、法律责任和声誉风险。[SRC-0010](https://www.palantir.com/docs/foundry/aip-evals/overview) [SRC-0001](https://www.sec.gov/Archives/edgar/data/1321655/000132165526000011/pltr-20251231.htm)

## 6. Apollo、Rubix 与跨环境运行

### 6.1 Apollo 的控制模型

Apollo 的基本结构是：

- Hub 维护产品、版本、渠道、配置和策略；
- 每个 Spoke/环境的 Agent 汇报实际状态与健康；
- Orchestration Engine 计算 Plan；
- Plan 必须满足维护窗口、依赖、工件、健康和审批等约束；
- 失败或不健康版本可停止晋级、召回和回滚。

```mermaid
flowchart LR
    DEV["代码与产品发布"] --> CH["Release Channels / 晋级策略"]
    CH --> HUB["Apollo Hub：期望状态、约束、审批"]
    HUB --> PLAN["Plan：安装、升级、配置、密钥、卸载"]
    PLAN --> C{"约束全部通过?"}
    C -->|否| HOLD["阻断 / 等待 / 人工处理"]
    C -->|是| S1["云环境 Spoke"]
    C -->|是| S2["私有云/本地 Spoke"]
    C -->|是| S3["断连/边缘 Spoke"]
    S1 --> STATE["健康与实际状态"]
    S2 --> STATE
    S3 --> STATE
    STATE --> HUB
    STATE --> R{"达到健康阈值?"}
    R -->|是| CH
    R -->|否| RB["召回 / 回滚 Plan"]
```

> 图 2-5 Apollo 跨环境交付与反馈闭环  
> 来源：根据 `SRC-0015`、`SRC-0016`、`SRC-0017`、`SRC-0018` 重绘；原始资料为 Palantir Apollo 文档，访问日期：2026-07-03。  
> 图表登记：`FIG-0005`。图中断连环境的具体同步方式未由公开资料完全展开。

### 6.2 Rubix

Rubix 被描述为加固、弹性伸缩、高可用的 Kubernetes 实现，向 Foundry、AIP 和 Apollo 提供一致运行底座。公开文档强调：

- 工作负载隔离、认证、授权、加密和日志；
- 短生命周期节点和故障恢复；
- 多云、私有云和本地的一致运行特征；
- 与 Apollo 配合实施蓝绿发布和 Day-2 运维。

这些内容支持“部署范式”判断，但公开资料不足以独立验证全部性能和安全声明。[SRC-0008](https://www.palantir.com/docs/foundry/architecture-center/rubix)

### 6.3 对星地边协同的意义

Apollo 值得借鉴的是：

- 期望状态与实际状态分离；
- 软件版本、配置、依赖、工件和健康统一判断；
- 不同风险环境订阅不同发布渠道；
- 失败版本自动阻断扩散；
- 断连后允许环境自治执行已获授权的 Plan。

不能直接照搬的是：

- 星载飞行软件的鉴定与在轨升级规则；
- 实时控制器和安全核的认证；
- 极低带宽、超长断连和不可逆硬件状态；
- 在轨回滚失败后的生存性策略。

## 7. 安全与治理

### 7.1 多层控制

公开资料可以确认 Palantir 至少提供以下机制：

- 资源/项目角色；
- Markings 资格约束；
- purpose-based access 的用途与审批理由；
- Ontology 对象和属性安全；
- Action 权限和提交条件；
- 结构化审计日志及向外部 SIEM 导出；
- Apollo 变更审批、合规角色和 break-glass。

[SRC-0013](https://www.palantir.com/docs/foundry/security/audit-logs-overview) [SRC-0014](https://www.palantir.com/docs/foundry/security/markings/index.html) [SRC-0027](https://www.palantir.com/purpose-based-access-controls/) [SRC-0018](https://www.palantir.com/docs/apollo/managing-changes/required-approvers/)

### 7.2 安全功能不等于安全结果

最终结果仍依赖：

- 数据分类是否正确；
- 身份和组织关系是否及时更新；
- Action 是否按最小权限建模；
- break-glass 是否被严格审计；
- 外部系统是否执行同等强度控制；
- 客户是否持续维护规则和人员培训。

这也是 Palantir 自己在10-K中反复强调客户配置、培训、误用和第三方组件风险的原因。[SRC-0001](https://www.sec.gov/Archives/edgar/data/1321655/000132165526000011/pltr-20251231.htm)

## 8. 优势、成立条件和反面风险

| 优势 | 价值机制 | 成立条件 | 反面风险 |
|---|---|---|---|
| 统一 Ontology | 复用领域语义与行动 | 稳定 owner、兼容与退役治理 | 本体债务和大范围耦合 |
| 数据到行动闭环 | 缩短分析到执行距离 | 权限、验证、回执与对账 | 错误被更快放大 |
| 多模态/多计算 | 减少工具孤岛 | 性能、成本与语义可控 | 运维复杂度被平台吸收但未消失 |
| 细粒度治理 | 跨组织共享敏感数据 | 分类、身份和用途持续准确 | 配置错误造成虚假安全感 |
| AIP + Ontology | 模型获取受控上下文与工具 | Evals、监控、确定性护栏 | 幻觉、注入与越权行动 |
| Apollo/Rubix | 多环境持续更新与回滚 | 工件、健康与网络模型可靠 | 控制面和供应商依赖集中 |
| FDE | 快速理解复杂现场并反馈产品 | 领域专家与核心研发闭环 | 人才瓶颈和客户依赖 |

```mermaid
flowchart LR
    A["集成优势"] --> C1["条件：统一治理与产品化"]
    C1 --> V1["价值：更快形成跨域闭环"]
    C1 --> R1["风险：耦合与锁定同步增加"]
    O["Ontology 优势"] --> C2["条件：owner、版本、兼容、退役"]
    C2 --> V2["价值：语义和行动复用"]
    C2 --> R2["风险：本体债务扩大变更影响"]
    AI["AIP 优势"] --> C3["条件：Evals、权限、确定性校验"]
    C3 --> V3["价值：受治理的人机协作"]
    C3 --> R3["风险：错误建议转成错误行动"]
    D["Apollo/FDE 优势"] --> C4["条件：平台模板化与人才供给"]
    C4 --> V4["价值：复杂环境持续演进"]
    C4 --> R4["风险：供应商与专家依赖"]
```

> 图 2-6 Palantir 优势—成立条件—反面风险  
> 来源：研究团队根据 `CLM-0021` 至 `CLM-0043` 综合整理；事实来源包括 `SRC-0001`、`SRC-0005`、`SRC-0010`、`SRC-0012`、`SRC-0017`、`SRC-0020`，访问日期：2026-07-03。  
> 图表登记：`FIG-0006`。本图属于研究推断。

## 9. 现实困难

### 9.1 实施、采用和持续运营

Palantir 在10-K中直接承认：

- 平台复杂，因客户环境差异而可能实施漫长；
- 客户需要培训、技术人员和持续 O&M；
- 配置、培训或使用不当会带来低于预期的结果；
- 客户人员流失可能造成平台闲置或采用范围收缩；
- 客户增长对服务团队形成压力。

这组证据比“Palantir 很难用”的传闻更可靠，因为它来自公司监管披露。[SRC-0001](https://www.sec.gov/Archives/edgar/data/1321655/000132165526000011/pltr-20251231.htm)

### 9.2 销售周期与产品采购模式

公司披露销售周期通常为6至9个月，部分客户一年以上；购买涉及多层管理者和显著财务承诺。短期 bootcamp 或低价试用也不保证转成长期合同。政府合同还可能便利终止。[SRC-0001](https://www.sec.gov/Archives/edgar/data/1321655/000132165526000011/pltr-20251231.htm)

### 9.3 客户与政府暴露

FY2025：

- 客户数954；
- 前三大客户占收入16%；
- 政府客户占收入54%；
- 前20大客户平均收入显著增长。

因此，集中度是现实暴露，但客户基础已经比上市初期广。它不应被写成“少数客户一走就必然崩溃”，也不应被忽视。[SRC-0001](https://www.sec.gov/Archives/edgar/data/1321655/000132165526000011/pltr-20251231.htm)

### 9.4 锁定、退出与主权

Palantir 的开放数据接口和英国议会的锁定担忧可以同时成立：

- 数据可以使用开放格式和 API；
- 但业务对象、函数、权限、应用、Action、运维习惯和人员能力仍可能深度绑定；
- 对关键公共基础设施，退出成本本身就是风险。

英国议会委员会在2026年建议政府制定 FDP 退出计划，并将对少数供应商的依赖视为主权和韧性问题；NHS England 则强调本地机构仍是数据控制者、Palantir 不能为自身目的使用数据。[SRC-0020](https://publications.parliament.uk/pa/cm5902/cmselect/cmsctech/61/report.html) [SRC-0030](https://www.england.nhs.uk/digitaltechnology/nhs-federated-data-platform/fdp-faqs/)

### 9.5 伦理、公众信任与声誉

Palantir 的国防、移民执法和公共服务项目持续引起人权与监控争议。学术研究把其视为通过数据集成和元数据结构参与监控实践的平台；Amnesty 对移民执法相关使用提出人权担忧。[SRC-0024](https://www.amnesty.org/en/latest/news/2025/08/usa-global-tech-made-by-palantir-and-babel-street-pose-surveillance-threats-to-pro-Palestine-student-protestors-migrants/) [SRC-0025](https://doi.org/10.1080/01972243.2022.2100851)

研究不能由此推导“软件本身必然违法”，但可以确认：供应商声誉、用途合法性、公众同意和制度监督会影响平台采用，特别是在健康、执法和关键基础设施中。

### 9.6 价值归因

NHS England 公开报告采用和收益，也在2026年项目委员会纪要中承认需要加强独立验证、处理数据质量和采用支持问题；BMJ 对一个被广泛宣传的试点收益证据提出质疑。[SRC-0022](https://www.england.nhs.uk/long-read/federated-data-platform-programme-board-minutes-26-march-2026/) [SRC-0023](https://www.bmj.com/content/393/bmj.s680)

正确结论不是“FDP 无效”或“收益已经证实”，而是：

- 运营平台的收益高度依赖流程改变和采用；
- 供应商与项目方自报指标需要独立评估；
- 单个试点不能外推到全部组织；
- 必须保存基线、反事实、时间窗口和归因方法。

## 10. 潜在困难

以下属于情景，不是已发生事实：

1. **本体债务**：对象、关系、Action 和函数不断增加，兼容包袱和变更影响扩大。
2. **能力商品化**：湖仓、云和 Agent 平台逐步提供语义、治理与工具调用，缩小单点差异。
3. **AI 行动风险**：模型错误通过工具转成真实操作，事故责任从“答案质量”升级为“行动后果”。
4. **供应链与出口限制**：云、模型、芯片和开源依赖叠加区域监管。
5. **实时成本边界**：高频遥测、地理空间、图关系和仿真共同进入在线闭环后，延迟与成本可能失控。
6. **FDE 人才瓶颈**：复杂项目依赖少量懂平台又懂领域的人，规模扩张时交付质量分化。
7. **主权反弹**：关键基础设施客户要求本地控制、开源替代或强退出能力，完整平台采购阻力增加。

```mermaid
quadrantChart
    title Palantir 风险对中国卫星互联网的放大
    x-axis 影响较低 --> 影响极高
    y-axis 可能性较低 --> 可能性较高
    quadrant-1 优先治理
    quadrant-2 持续监测
    quadrant-3 接受或观察
    quadrant-4 红线预案
    复杂实施与采用: [0.72, 0.82]
    服务与人才瓶颈: [0.76, 0.78]
    伦理与公众信任: [0.78, 0.75]
    锁定与主权: [0.90, 0.78]
    AI行动责任: [0.96, 0.86]
    外部写回一致性: [0.92, 0.88]
    供应链与出口: [0.98, 0.82]
    Ontology债务: [0.72, 0.56]
    实时性能与TCO: [0.74, 0.54]
    能力商品化: [0.58, 0.58]
```

> 图 2-7 Palantir 风险对中国卫星互联网的放大  
> 来源：研究团队根据 `RSK-0001` 至 `RSK-0015` 定性评估；事实基础来自 `SRC-0001`、`SRC-0012`、`SRC-0020`、`SRC-0024`、`SRC-0025`，访问日期：2026-07-03。  
> 图表登记：`FIG-0007`。坐标用于相对优先级比较，不代表统计概率。

详细触发条件、领先指标和卫星放大效应见 [困难与风险卡](02_RISK_CARDS.md)。

## 11. 对卫星互联网的设计约束

### 可以借鉴

- 统一领域对象和跨系统关系；
- 数据、仿真、优化、AI、审批与行动的同一上下文；
- 安全标记、用途限制和全链路审计；
- Apollo 式跨环境版本与配置控制；
- Evals、分支、回放和仿真先行。

### 必须改造

- Ontology Action 与真实遥控指令之间增加安全命令网关；
- 将轨道动力学、姿态控制、频谱与网络优化保持为确定性专业服务；
- 星上仅部署最小必要模型、规则、缓存与自治状态机；
- 将本体、Action、应用和权限配置纳入开放导出与退出测试；
- 建立星座级领域工程团队，减少对单一供应商 FDE 的持续依赖。

### 不应照搬

- 由生成式 AI 直接批准或执行不可逆安全关键动作；
- 把统一平台等同于替换所有测运控、网管和仿真系统；
- 在没有基线与反事实的情况下宣传效率收益；
- 用开放数据格式掩盖应用、语义和运维层的锁定；
- 先建设全域本体，再寻找业务价值。

## 12. 阶段结论

Palantir 范式对卫星互联网具有较高研究与借鉴价值，尤其适合解决跨域状态、跨系统资源和跨组织行动问题。但它不是一个可以通过采购数据平台就自动获得的能力。成功需要同时建设：

- 领域模型与治理；
- 可靠的数据和专业算法；
- 人机责任与行动安全；
- 跨环境软件运维；
- 可量化的业务闭环；
- 可替换、可退出的自主控制边界。

Checkpoint 3 应进一步回答：这些能力中哪些可由国内数据/AI平台、卫星专业系统和开源组件组合实现，哪些必须自研为卫星运营核心。
