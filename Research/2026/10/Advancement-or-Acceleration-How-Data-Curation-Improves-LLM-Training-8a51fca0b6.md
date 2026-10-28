---
title: "Advancement or Acceleration? How Data Curation Improves LLM Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36983"
tags: ["数据策展", "Δ-test", "LLM训练"]
---

# Advancement or Acceleration? How Data Curation Improves LLM Training

区分数据策展的推进与加速效应，提出Δ-test检验训练-目标损失差，实验表明非零Δ预示持续收益而接近零时收益随预算消退。

[阅读原文](https://arxiv.org/abs/2610.36983)

## 内容

arXiv:2610.36983v1 Announce Type: cross
Abstract: While data curation is widely credited with improving large language model training, a basic question remains unresolved: does curation expand what a model can ultimately learn, or merely reach the same solution faster? In this paper, we formalize this distinction between advancement (improving the attainable performance) and acceleration (reaching the same performance with less data). Through an analytic characterization and real-world LLM experiments, we show that advancement requires a correctable train-target gap. When the baseline training and target objectives coincide, no curation policy improves the endpoint, although curation may still accelerate training. This reframes advancement as a property of the curation task rather than the curation method. Under a common gap-centric view of data mixture and selection, we operationalize this condition as the $\Delta$-test, an observable discrepancy between the uncurated baseline's training and target losses that is computable prior to expensive curation. Across extensive experiments, an appreciably nonzero $\Delta$ predicts persistent gains, whereas gains near $\Delta=0$ tend to diminish as the training budget grows. Beyond individual methods, our findings recenter data curation on the task itself and point to target-set construction as a promising direction for shaping what curation can achieve.
