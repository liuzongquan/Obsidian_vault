---
title: "Advancement or Acceleration? How Data Curation Improves LLM Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.36983"
tags: ["数据策展", "Δ诊断", "训练目标差距"]
---

# Advancement or Acceleration? How Data Curation Improves LLM Training

区分数据策展的提升上限与加速作用，提出Δ诊断以在策展前预测是否带来持续增益。

[阅读原文](https://arxiv.org/abs/2610.36983)

## 内容

arXiv:2610.36983v2 Announce Type: replace-cross
Abstract: While data curation is widely credited with improving large language model training, a basic question remains unresolved: does curation expand what a model can ultimately learn, or reach the same solution faster? In this paper, we formalize this distinction between advancement (improving the attainable performance) and acceleration (reaching the same performance with less data). Through an analytic characterization and real-world LLM experiments, we show that advancement requires a correctable train-target gap. When the baseline training and target objectives coincide, no curation policy improves the endpoint, and its benefit is acceleration. This reframes advancement as a property of the curation task rather than the curation method. Under a common gap-centric view of data mixture and selection, we operationalize this condition as the $\Delta$-diagnostic, an observable discrepancy between the uncurated baseline's training and target losses that is computable prior to expensive curation. Across extensive experiments, an appreciably nonzero $\Delta$ predicts persistent gains, whereas gains near $\Delta=0$ tend to diminish as the training budget grows. Beyond individual methods, our findings recenter data curation on the task itself and point to target-set construction as a promising direction for shaping what curation can achieve.
