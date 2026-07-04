# 安全、韧性与交付

## 1. 零信任与策略

```mermaid
flowchart LR
  SUB["主体<br/>人/服务/Agent/设备"]
  ID["身份与姿态"]
  PDP["策略决策<br/>对象+动作+环境"]
  PEP["执行点<br/>API/工具/行动网关"]
  RES["资源<br/>数据/模型/对象/动作"]
  LOG["不可篡改证据<br/>策略版本+理由+结果"]
  SUB --> ID --> PDP --> PEP --> RES
  PDP --> LOG
  PEP --> LOG
  SUP["供应链<br/>签名+SBOM+来源"]
  SUP --> PEP
  NOTE["来源：SRC-0077至0079、SRC-0080/0081/0084/0085；<br/>研究设计 CLM-0103/0104/0107/0108"]
  LOG --> NOTE
```

> 图5-5 安全架构。来源见图内；登记：`FIG-0024`。

每次访问按主体身份、设备/工作负载姿态、对象、属性、动作、工具、数据标签、时间和事件状态授权，不因位于内网而默认可信。[SRC-0080](https://csrc.nist.gov/pubs/sp/800/207/a/final)

## 2. 韧性状态

```mermaid
stateDiagram-v2
  [*] --> Normal
  Normal --> Degraded: 延迟/质量下降
  Degraded --> Disconnected: 链路中断
  Disconnected --> Reconciling: 恢复连接
  Reconciling --> Normal: 事实与计划对账完成
  Reconciling --> Degraded: 冲突未解决
  Degraded --> SafeStop: 权威/安全证据缺失
  Disconnected --> SafeStop: 本地策略过期
  SafeStop --> Reconciling: 授权恢复
  note right of Disconnected
    仅执行未过期预批准策略
    来源：SRC-0016/0017、SRC-0077
  end note
```

> 图5-6 运行韧性状态机。来源见图内；登记：`FIG-0027`。

## 3. 安全交付链

遵循 SSDF 思路，将平台、模型、策略、适配器和星上包统一纳入：[SRC-0081](https://csrc.nist.gov/pubs/sp/800/218/final)

`源代码/模型 → 审查 → 构建 → 测试 → SBOM → 签名 → 隔离仓 → 分级批准 → 灰度 → 健康门禁 → 回滚`

每个制品必须：

- 可重建、可追溯；
- 有 SPDX 等机器可读 SBOM；[SRC-0085](https://www.linuxfoundation.org/press/spdx-3-revolutionizes-software-management-in-systems-with-enhanced-functionality-and-streamlined-use-cases)
- 包含依赖、许可证、漏洞和来源；
- 与目标环境、策略和测试证据绑定；
- 失去签名、过期或姿态异常时拒绝运行。

## 4. 可观测与证据

OpenTelemetry 可提供跨服务 traces、metrics、logs 的共同规范。[SRC-0083](https://opentelemetry.io/docs/specs/otel/) 本项目要求 trace ID 贯穿：

`源事件 → 状态 → 模型运行 → 计划 → 策略 → 审批 → 请求 → 专业命令 → 回执`

审计证据与普通运维日志分开保存，独立归档并定期验证恢复。

## 5. 威胁与控制

| 威胁 | 控制 |
|---|---|
| 提示/间接注入 | 内容与指令分离、工具白名单、参数验证 |
| Agent越权 | 每次工具调用重新授权、短期凭证 |
| 数据投毒 | 来源签名、质量规则、异常基线 |
| 模型/策略被换 | 签名、双人批准、版本固定 |
| 适配器供应链 | SBOM、隔离构建、最小权限 |
| 内部人员滥用 | 职责分离、行为审计、破窗复核 |
| 中心失陷 | 专业系统独立、星上本地护栏 |
| 审计删除 | 追加存储、外部锚定、独立导出 |
