# 接口与本体契约

## 1. 接口原则

完整接口见 [interface_register.csv](../01_evidence/interface_register.csv)。共同事件包络参考 CloudEvents 的跨平台互操作思想，[SRC-0082](https://github.com/cloudevents/spec) 至少包含：

`event_id, source, type, subject, event_time, ingest_time, schema_version, trace_id, security_label, quality, payload`

领域载荷采用 CCSDS/3GPP 或专业系统模型映射，不把 CloudEvents 当作领域标准。

## 2. 行动接口时序

```mermaid
sequenceDiagram
  participant U as 操作员/Agent
  participant W as 工作流
  participant S as 仿真服务
  participant P as 策略引擎
  participant G as 行动网关
  participant X as 专业系统
  participant E as 证据库
  U->>W: 提交候选计划
  W->>S: 验证目标、约束和影响
  S-->>W: 签名仿真结果
  W->>P: 请求策略决策
  P-->>W: allow/deny + obligations
  W->>U: 需要时人工审批
  W->>G: 已批准指令请求
  G->>X: 幂等意图请求
  X-->>G: 接受/拒绝
  X-->>E: 执行状态与遥测引用
  G-->>W: 回执/unknown
  Note over U,E: 来源：SRC-0049、SRC-0077、SRC-0084；研究设计 CLM-0092、CLM-0107
```

> 图5-4 受控行动时序。来源见图内；登记：`FIG-0026`。

## 3. 本体治理

- 核心对象由领域委员会批准；
- 字段有语义、单位、时间、质量、主责和废弃策略；
- 关系和动作版本化；
- 专业系统映射与核心本体分离；
- 兼容变更自动测试，破坏性变更并行版本迁移；
- 每个动作定义前置条件、权限、影响、补偿和证据；
- 禁止用自然语言同义词自动合并安全关键对象。

## 4. 接口错误语义

所有写接口必须区分：

- `rejected`：明确未接受；
- `accepted`：已接收但未执行；
- `executing`；
- `succeeded`；
- `failed`；
- `unknown`：超时或失联，必须对账。

客户端重试使用幂等键；不得把超时当失败后重复发出不可逆命令。
