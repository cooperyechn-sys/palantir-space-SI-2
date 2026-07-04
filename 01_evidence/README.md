# 证据台账

## 文件

- `source_register.csv`：来源级信息，一条记录对应一个网页、文档、论文、合同或访谈。
- `claim_register.csv`：原子主张，一条记录对应一个可验证命题。
- `figure_register.csv`：图表引用与来源台账，一条记录对应一张正式图表。
- `product_register.csv`：对标产品与建设路线台账。
- `case_register.csv`：跨行业案例台账。
- `capability_matrix.csv`：统一口径的产品能力评分。
- `satellite_object_register.csv`：卫星领域对象、状态、时间尺度和权威系统。
- `satellite_scenario_register.csv`：四个端到端卫星场景及自动化上限。
- `interface_register.csv`：目标架构核心接口及失败语义。
- `nfr_register.csv`：参数化非功能要求与验证方法。
- `poc_acceptance.csv`：PoC价值、安全、韧性和退出验收。
- `templates/EVIDENCE_CARD.md`：复杂证据的详细摘录与解释。
- `templates/DIFFICULTY_CARD.md`：现实困难或潜在风险。
- `templates/CASE_CARD.md`：产品、客户或跨行业案例。
- `templates/FIGURE_CARD.md`：图表目的、来源、处理过程和图下注明文字。

## 编号

- 来源：`SRC-0001`
- 主张：`CLM-0001`
- 证据卡：`EVD-0001`
- 困难/风险：`RSK-0001`
- 案例：`CASE-0001`
- 图表：`FIG-0001`

编号永久保留。删除记录时标记 `status=retired`，不重新分配编号。
