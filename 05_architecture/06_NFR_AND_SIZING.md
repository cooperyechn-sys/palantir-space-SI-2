# 非功能指标与容量方法

完整要求见 [nfr_register.csv](../01_evidence/nfr_register.csv)。

## 参数化容量

不假设真实星数，使用以下变量：

- `N_sat` 卫星数；
- `P_sat` 每星遥测参数数；
- `F_event` 平均/峰值事件频率；
- `N_link` 活跃链路数；
- `N_task` 日任务数；
- `R_retention` 原始/聚合保留期；
- `C_model` 模型调用成本；
- `B_contact` 联系窗口带宽。

基本估算：

`ingest_rate = N_sat × P_sat × F_event + network_events + task_events`

`storage = raw_rate × raw_retention + aggregate_rate × aggregate_retention + evidence`

必须分别测试平均、峰值、突发、回放和断链补传，不能只测稳定流。

## 指标组

- 可用性：综合平台故障不影响基本 TT&C；
- 新鲜度：按对象定义有效期；
- 时延：分接入、状态、优化、审批、执行、回执；
- 恢复：每个平面独立 RTO/RPO；
- 一致性：行动证据追加不可改；
- 安全：逐请求授权和跨域显式发布；
- 可解释：高影响建议显示数据、模型、约束和替代；
- 可移植：干净栈恢复；
- 成本：按事件、任务、卫星和场景归因。

数值阈值在 PoC 基线后锁定，验收脚本和数据集同时版本化。
