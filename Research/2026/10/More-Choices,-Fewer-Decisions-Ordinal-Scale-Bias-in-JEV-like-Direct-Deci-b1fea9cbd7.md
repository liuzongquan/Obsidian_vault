---
title: "More Choices, Fewer Decisions: Ordinal-Scale Bias in JEV-like Direct-Decision Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.38827"
tags: ["序数偏差", "量表利用", "评估"]
---

# More Choices, Fewer Decisions: Ordinal-Scale Bias in JEV-like Direct-Decision Models

在40个数据集与9个模型上发现序数量表利用偏差，决策集中于少于金标准的有效标签，且随量表细化而加剧。

[阅读原文](https://arxiv.org/abs/2609.38827)

## 内容

arXiv:2609.38827v2 Announce Type: replace
Abstract: Direct-decision models enable efficient classification and evaluation by selecting from predefined candidates, but their reliability depends on more than prediction accuracy. Across 40 datasets and nine models from the JEV, KEV, and StartLux Decision families, we identify a systematic tendency to underuse ordinal rating scales. We call this phenomenon ordinal scale-utilization bias: final decisions concentrate on fewer effective labels than the gold distribution. The bias is substantially weaker on tasks with unordered semantic categories. Evaluating the same items on finer ordinal scales strengthens compression despite controls for gold imbalance and candidate position. Randomizing candidate order reduces but does not eliminate compression, while widening ordinal gaps at fixed candidate count can improve accuracy without restoring utilization. For most models, concentrated decisions coexist with broad average candidate probabilities. Greater model size improves accuracy without consistently restoring scale utilization. Together, these findings characterize compression as strongly associated with ordinal structure and intensified by scale refinement, rather than fully explained by presentation position or local spacing. This bias can be effectively mitigated through targeted training, making scale utilization an actionable reliability target alongside accuracy. The code and data are available at https://anonymous.4open.science/r/jev\_ordinal\_scale\_bia/.
