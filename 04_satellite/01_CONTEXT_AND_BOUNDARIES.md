# 星座上下文与系统边界

## 1. 平台定位

类 Palantir 平台位于客户任务、星座专业系统和执行设施之间，提供：

- 跨域对象和状态的共同语义；
- 数据质量、血缘、版本、时间和权限；
- 预测、仿真、优化与候选方案；
- 策略检查、人工审批和责任记录；
- 对专业系统发出受控意图/计划请求；
- 汇聚执行回执并复盘。

它**不承担**：

- 飞行状态的唯一权威；
- 硬实时无线资源控制；
- 轨道传播、姿轨控制和指令编码的替代实现；
- 载荷底层驱动；
- 未经验证的星上通用 Agent。

```mermaid
flowchart TB
  USERS["客户/任务方<br/>通信需求｜遥感订单｜计算任务"]
  GOV["监管与治理<br/>频谱｜安全｜数据｜任务规则"]
  PLATFORM["星座综合决策层<br/>统一对象｜状态｜仿真优化｜审批｜审计"]
  TTC["测运控/飞行动力学<br/>飞行状态与指令权威"]
  NET["网络与地面系统<br/>波束｜链路｜网关｜RF"]
  PAY["载荷与处理系统<br/>采集｜处理｜产品交付"]
  EDGE["地面边缘<br/>联系期缓存｜协议适配｜本地降级"]
  SPACE["星座<br/>卫星｜载荷｜星间链路｜星上计算"]
  USERS --> PLATFORM
  GOV --> PLATFORM
  PLATFORM -->|"意图/计划/审批请求"| TTC
  PLATFORM --> NET
  PLATFORM --> PAY
  TTC -->|"状态/回执"| PLATFORM
  NET -->|"拓扑/容量/执行状态"| PLATFORM
  PAY -->|"任务/产品状态"| PLATFORM
  TTC --> EDGE
  NET --> EDGE
  PAY --> EDGE
  EDGE <--> SPACE
  NOTE["来源：SRC-0048至SRC-0052、SRC-0068至SRC-0078；<br/>研究边界：CLM-0090至CLM-0092；访问日期：2026-07-03"]
  SPACE --> NOTE
```

> 图4-1 星座综合运营平台上下文。来源：根据 `SRC-0048` 至 `SRC-0052`、`SRC-0068` 至 `SRC-0078` 重绘；平台边界为研究判断 `CLM-0090` 至 `CLM-0092`。图表登记：`FIG-0013`。

## 2. 标准和专业系统提供什么

### 3GPP NTN

3GPP Release 17 首次给出 NTN 规范性要求，覆盖卫星接入与地面网络之间的业务连续性、网络选择等；Release 18 继续增强覆盖和移动性。[SRC-0076](https://www.3gpp.org/technologies/ntn-overview) 这为网络对象和策略提供标准基础，但不解决跨任务资源优化或组织审批。

### CCSDS

- Mission Operations 标准提供服务、消息抽象和共同对象思路；[SRC-0068](https://ccsds.org/publications/allpubs/)
- XTCE 提供遥测与指令定义的交换模型；[SRC-0069](https://ccsds.org/searchpubs/)
- CDM 提供会合信息交换格式；[SRC-0070](https://ccsds.org/publications/allpubs/entry/3064/)
- SLE/服务管理覆盖地面交叉支持的安排、调度、控制和监视问题。[SRC-0071](https://ccsds.org/publications/sls/)

这些标准应该成为接口契约输入，不能直接等同于企业本体。

### 专业系统

Hifly、OS/COMET 等已经覆盖卫星监视控制、指令序列、自动化、护栏和人工介入。[SRC-0048](https://www.gmv.com/en/products/space/hifly) [SRC-0049](https://www.peraton.com/capabilities/operations/os-comet) OpenSpace 和 Spacetime 分别覆盖软件定义地面与多网络资源编排。[SRC-0050](https://www.kratosdefense.com/newsroom/kratos-introduces-openspace-platform-supporting-dynamic-software-defined-satellite-ground-systems) [SRC-0052](https://docs.spacetime.aalyria.com/api/federation/)

因此综合层应通过版本化接口协作，而不是复制它们的底层能力。

## 3. 三层责任

```mermaid
flowchart TB
  subgraph CLOUD["地面私有云：全局但非硬实时"]
    A["全星座状态与历史"]
    B["跨域仿真/优化"]
    C["策略、审批、审计"]
  end
  subgraph EDGE["地面边缘：联系期与局部韧性"]
    D["协议适配与缓存"]
    E["数据质量/时间校验"]
    F["批准计划的本地续行"]
  end
  subgraph ONBOARD["星上：安全优先的有界自治"]
    G["本地状态估计"]
    H["资源准入与安全护栏"]
    I["预装策略/任务包执行"]
    J["安全模式与故障处置"]
  end
  A --> B --> C --> D
  D --> E --> H
  F <--> I
  G --> H --> I
  J --> G
  I -->|"回执/摘要/数据"| D
  NOTE["来源：SRC-0015、SRC-0048、SRC-0049、SRC-0075、SRC-0077；<br/>研究推断 CLM-0090、CLM-0095；访问日期：2026-07-03"]
  J --> NOTE
```

> 图4-2 地面私有云—地面边缘—星上责任。来源：`SRC-0015`、`SRC-0048`、`SRC-0049`、`SRC-0075`、`SRC-0077`；研究推断 `CLM-0090`、`CLM-0095`。图表登记：`FIG-0015`。

## 4. 权威系统矩阵

| 信息/动作 | 综合平台 | 专业权威 | 原则 |
|---|---|---|---|
| 卫星健康与模式 | 读取、关联、解释 | TT&C | 不覆盖原始遥测与状态判定 |
| 轨道状态与协方差 | 读取版本化估计 | 飞行动力学 | 保留历元、坐标系和不确定度 |
| 网络拓扑与链路 | 形成跨域视图 | 网络控制器 | 硬实时状态由控制器维护 |
| 客户需求与SLA | 统一建模 | 业务/服务系统 | 需求变更需版本和审批 |
| 资源计划 | 候选、优化、解释 | 规划授权角色 | 计划不等于指令 |
| 机动方案 | 比较任务影响 | 飞行动力学 | 方案生成使用验证软件 |
| 飞行指令 | 无权创建/发送 | TT&C | 综合层只提交指令请求 |
| 执行结果 | 汇聚和复盘 | 执行系统 | 回执不可由综合层伪造 |

## 5. 断链和中心失效

- 星上以最后批准且未过期的策略包继续；
- 本地护栏优先于中心计划；
- 边缘缓存按事件时间和序列号去重；
- 恢复连接后先对账事实，再接受新计划；
- 冲突期间禁止高风险自动写回；
- 中心失效不影响 TT&C 的基本安全操作；
- 回执采用追加记录，补传不能重写历史。
