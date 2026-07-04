# Palantir 与卫星互联网智能运营研究

> 首次阅读推荐从长篇书稿 [《把星座变成可以理解的世界》](BOOK.html) 开始。它用连续叙事、文中图像、原始视频和就地引文解释整项研究；需要复核结论时，再进入下方研究库。

书稿面向大众、决策者与跨专业团队，不要求读者预先理解 Palantir、知识图谱或卫星测运控。原有 [HTML 阅读引导](READING_GUIDE.html) 保留为研究资料导航。

本目录用于管理 Palantir 技术拆解、跨行业案例、对标产品、卫星互联网适配、总体架构与立项建议。

## 当前状态

- 当前阶段：Checkpoint 6 — 综合结论与最终交付
- 研究基准日期：2026-07-03
- 交付语言：中文
- 资料范围：中英文公开、可核验资料
- 研究边界：中国大型民商星座及重大任务；不依赖未公开的真实星座参数
- 阶段门禁：每一阶段经用户确认后，才进入下一阶段

## 目录

| 目录 | 用途 |
|---|---|
| `00_charter` | 研究 Spec、研究问题、证据规则、价值指标与阶段门禁 |
| `01_evidence` | 来源台账、主张台账及证据卡模板 |
| `02_palantir` | Palantir 产品、技术、优势、困难与潜在风险 |
| `03_benchmarks` | 对标产品、替代路线与跨行业案例 |
| `04_satellite` | 卫星业务场景、领域模型与适配评估 |
| `05_architecture` | 目标架构、接口、安全、PoC 与建设路线 |
| `06_deliverables` | 决策摘要、最终报告、技术 Spec 与附件 |

## 使用原则

1. 先登记来源，再建立可引用的事实主张。
2. 严格区分厂商表述、已验证事实、第三方评价、研究推断和未来情景。
3. 每个关键结论必须能回溯至 `source_id` 和 `claim_id`。
4. 不用客户名单、营销图或单一厂商材料替代效果证据。
5. 每项能力、困难和行业经验最终都要映射至卫星场景。
6. 高风险指令链路默认保留人工审批、仿真验证、审计和回退机制。
7. 主要章节必须图文结合，图表承担解释任务并保留可编辑源文件。
8. 每张图、每个数据表和每个关键事实均提供完整来源与原文定位。

## Checkpoint 1 评审入口

- [研究章程](00_charter/01_RESEARCH_CHARTER.md)
- [研究问题](00_charter/02_RESEARCH_QUESTIONS.md)
- [证据协议](00_charter/03_EVIDENCE_PROTOCOL.md)
- [价值指标](00_charter/04_VALUE_METRICS.md)
- [阶段门禁](00_charter/05_CHECKPOINTS.md)
- [决策记录](00_charter/06_DECISION_LOG.md)
- [图表与参考信息规范](00_charter/07_VISUAL_AND_REFERENCE_STANDARD.md)

## Checkpoint 2 评审入口

- [阶段摘要](02_palantir/00_CHECKPOINT_2_SUMMARY.md)
- [深度拆解报告](02_palantir/01_DEEP_DIVE.md)
- [困难与潜在风险卡](02_palantir/02_RISK_CARDS.md)
- [证据边界](02_palantir/03_EVIDENCE_BOUNDARIES.md)
- [参考文献](02_palantir/04_REFERENCES.md)
- [图表索引](02_palantir/FIGURE_INDEX.md)

## Checkpoint 3 评审入口

- [阶段摘要](03_benchmarks/00_CHECKPOINT_3_SUMMARY.md)
- [竞争格局](03_benchmarks/01_COMPETITIVE_LANDSCAPE.md)
- [统一能力矩阵](03_benchmarks/02_CAPABILITY_MATRIX.md)
- [跨行业案例](03_benchmarks/03_INDUSTRY_CASES.md)
- [建设方式决策](03_benchmarks/04_BUILD_BUY_DECISIONS.md)
- [证据边界](03_benchmarks/05_EVIDENCE_BOUNDARIES.md)
- [参考文献](03_benchmarks/06_REFERENCES.md)
- [图表索引](03_benchmarks/FIGURE_INDEX.md)

## Checkpoint 4 评审入口

- [阶段摘要](04_satellite/00_CHECKPOINT_4_SUMMARY.md)
- [星座上下文与边界](04_satellite/01_CONTEXT_AND_BOUNDARIES.md)
- [领域对象与责任模型](04_satellite/02_DOMAIN_AND_RESPONSIBILITY_MODEL.md)
- [四个端到端场景](04_satellite/03_END_TO_END_SCENARIOS.md)
- [数据、AI与自动化边界](04_satellite/04_DATA_AI_AUTOMATION_RULES.md)
- [可行性与风险](04_satellite/05_FEASIBILITY_AND_RISKS.md)
- [参考文献](04_satellite/06_REFERENCES.md)
- [Palantir—卫星适配矩阵](04_satellite/07_PALANTIR_SATELLITE_FIT_MATRIX.md)
- [图表索引](04_satellite/FIGURE_INDEX.md)

## Checkpoint 5 评审入口

- [阶段摘要](05_architecture/00_CHECKPOINT_5_SUMMARY.md)
- [目标架构](05_architecture/01_TARGET_ARCHITECTURE.md)
- [接口与本体契约](05_architecture/02_INTERFACES_AND_ONTOLOGY.md)
- [安全、韧性与交付](05_architecture/03_SECURITY_RESILIENCE_DELIVERY.md)
- [PoC与验收](05_architecture/04_POC_AND_ACCEPTANCE.md)
- [建设路线与组织](05_architecture/05_ROADMAP_AND_ORGANIZATION.md)
- [非功能指标](05_architecture/06_NFR_AND_SIZING.md)
- [参考文献](05_architecture/07_REFERENCES.md)
- [图表索引](05_architecture/FIGURE_INDEX.md)

## 最终交付

- [决策层摘要](06_deliverables/00_EXECUTIVE_DECISION.md)
- [综合研究报告](06_deliverables/01_COMPREHENSIVE_REPORT.md)
- [可立项总体设计Spec](06_deliverables/02_PROJECT_SPEC.md)
- [可行性评级与决策](06_deliverables/03_FEASIBILITY_AND_DECISION.md)
- [路线、风险与退出](06_deliverables/04_ROADMAP_RISK_EXIT.md)
- [参考资料与图表索引](06_deliverables/05_REFERENCE_AND_FIGURE_INDEX.md)
