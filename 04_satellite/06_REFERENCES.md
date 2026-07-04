# Checkpoint 4 参考文献

研究截止日与访问日期：**2026-07-03**。完整元数据、证据等级和限制见 [source_register.csv](../01_evidence/source_register.csv)。

## 标准与协议

68. **SRC-0068** — CCSDS. *Mission Operations Services Concept and Active MO Standards*. 包括 CCSDS 520.0-G-3、521.0-B-3、522.0-B-1。[原文](https://ccsds.org/publications/allpubs/)
69. **SRC-0069** — CCSDS. *XML Telemetric and Command Exchange Version 1.2*, CCSDS 660.0-B-2, 2020-02. [原文](https://ccsds.org/searchpubs/)
70. **SRC-0070** — CCSDS. *Conjunction Data Message*, CCSDS 508.0-B-1, 2013-06，含 2018 技术勘误。[原文](https://ccsds.org/publications/allpubs/entry/3064/)
71. **SRC-0071** — CCSDS. *Space Link Services Area and Service Management Working Group*. [原文](https://ccsds.org/publications/sls/)
76. **SRC-0076** — 3GPP. *Non-Terrestrial Networks Overview*, Release 17/18. [原文](https://www.3gpp.org/technologies/ntn-overview)

## 碰撞风险与轨道安全

72. **SRC-0072** — NASA CARA. *Conjunction Assessment*. [原文](https://www.nasa.gov/cara/)
73. **SRC-0073** — NASA. *Spacecraft Conjunction Assessment and Collision Avoidance Best Practices Handbook*, NASA/SP-20230002470, 2023-02-28. [原文](https://ntrs.nasa.gov/citations/20230002470)
74. **SRC-0074** — NASA CARA. *Compendium for Artificial Intelligence and Machine Learning for Satellite Collision Avoidance*, 2025；页面更新 2026-06-09. [原文](https://ntrs.nasa.gov/citations/20250002065)

## 星上 AI

75. **SRC-0075** — European Space Agency. *Φsat-2 — Enhancing onboard AI processing*. [原文](https://www.esa.int/Applications/Observing_the_Earth/Phsat-2)

## 卫星与 AI 安全

77. **SRC-0077** — NIST. *Satellite Ground Segment: Applying the Cybersecurity Framework to Satellite Command and Control*, NIST IR 8401, 2022-12-30. [原文](https://www.nist.gov/publications/satellite-ground-segment-applying-cybersecurity-framework-satellite-command-and-control)
78. **SRC-0078** — NIST. *Cybersecurity Framework Profile for Hybrid Satellite Networks*, NIST IR 8441, 2023-09. [原文](https://csrc.nist.gov/pubs/ir/8441/final)
79. **SRC-0079** — NIST. *AI Risk Management Framework*. AI RMF 1.0 正在修订，2026-04 发布关键基础设施 AI Profile 概念说明。[原文](https://www.nist.gov/itl/ai-risk-management-framework)

## 复用的前阶段资料

- **SRC-0015** 至 **SRC-0017**：Palantir Apollo 的部署、断连与回退模式；
- **SRC-0048**、**SRC-0049**：Hifly、OS/COMET 测运控能力；
- **SRC-0050**、**SRC-0052**：OpenSpace 与 Spacetime 网络编排；
- **SRC-0051**：AWS Ground Station；
- **SRC-0054**、**SRC-0060**：跨行业协同与渐进自动化案例。

完整链接见 [Checkpoint 2 参考文献](../02_palantir/04_REFERENCES.md) 和 [Checkpoint 3 参考文献](../03_benchmarks/06_REFERENCES.md)。

## 使用限制

- 标准说明接口与语义，不证明某实现的性能或合规；
- NASA CARA 是高质量最佳实践，但需映射本地职责、阈值和法规；
- ESA PhiSat-2 是技术示范，不代表大星座星上自治成熟度；
- NIST 为自愿性美国指南，需映射中国密码、数据安全、等级保护和涉密要求；
- 任何公开资料都不能替代目标星座的接口验证、硬件在环和故障注入。
