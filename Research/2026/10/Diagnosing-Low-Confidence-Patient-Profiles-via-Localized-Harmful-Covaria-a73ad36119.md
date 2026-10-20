---
title: "Diagnosing Low-Confidence Patient Profiles via Localized Harmful Covariate Shift Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19178"
tags: ["临床预测", "协变量偏移", "MIMIC-IV"]
---

# Diagnosing Low-Confidence Patient Profiles via Localized Harmful Covariate Shift Detection

提出结合低置信患者画像发现与协变量偏移检测的管线，在MIMIC-IV三项任务中定位局部性能退化。

[阅读原文](https://arxiv.org/abs/2610.19178)

## 内容

arXiv:2610.19178v2 Announce Type: replace-cross
Abstract: Before deploying clinical prediction models, their reliability must be assessed to ensure safe use. Errors may arise from distribution shifts between training and deployment or from heterogeneous performance where the model systematically underperforms for certain patient subgroups. Yet most post-hoc diagnostic methods evaluate reliability only at the population level, checking whether the deployment data resemble the training data and whether the model performs well on average, without accounting for heterogeneity that may cause some patients to be disproportionately affected. We propose a unified diagnostic pipeline that combines both perspectives. MED3pa first discovers interpretable low-confidence patient profiles, and Detectron is then applied within each profile to test whether its degradation is associated with a detectable harmful covariate shift. Across three clinical prediction tasks and three injected subgroup shifts in MIMIC-IV, we find that shift detectability itself is informative. An injected age shift, undetectable at the population level, was nonetheless localized to specific degraded profiles, whereas sex- and race-related shifts were detected broadly and therefore offered little guidance for identifying the most affected patients.
