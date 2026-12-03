---
title: "Personalization of Machine Learning Fear Predictions for Exposure Therapy"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00115"
tags: ["TabICL", "恐惧预测", "暴露疗法"]
---

# Personalization of Machine Learning Fear Predictions for Exposure Therapy

研究用TabICL预测蜘蛛恐惧个体对视觉刺激的恐惧评分，仅需5-10条低强度校准即可显著提升准确率。

[阅读原文](https://arxiv.org/abs/2612.00115)

## 内容

arXiv:2612.00115v2 Announce Type: replace-cross
Abstract: Specific phobias are highly prevalent and impose substantial individual and socioeconomic burden. Although exposure-based cognitive behavioral therapy is effective, it remains underutilized and resource-intensive due to high therapist workload. To address these challenges, machine learning was investigated to predict individual fear responses as a basis for automated, personalized exposure stimuli selection. We applied machine learning to predict fine-grained fear ratings to visual stimuli in 241 spider-fearful individuals (29,908 ratings), focusing on Tabular In-Context Learning (TabICL), a foundation model that incorporates individual calibration ratings without requiring retraining. To assess clinical feasibility, we examined how predictive accuracy improves with increasing calibration data and whether performance is maintained when restricting calibration to low-intensity stimuli to avoid distressing pre-therapy exposure, or when using a small set of readily available predictors, such as age and questionnaire-based spider fear severity. Individual calibration substantially improved predictive accuracy, with marked gains from just 5-10 ratings. These gains were preserved when restricting calibration to low-intensity stimuli or using only a small set of readily available predictors. Benefits of low-intensity calibration were also observed in an independent holdout cohort, supporting generalization to unseen individuals. Explainability analyses identified visual stimulus properties as the strongest predictor, followed by spider-fear severity. These findings demonstrate that TabICL accurately predicts individual fear responses using minimal, low-intensity pre-assessments, reducing clinical burden without requiring costly retraining or distressing pre-treatment exposure. This provides a foundation for AI-assisted tools supporting clinicians in planning and personalizing exposure therapy.
