---
title: "Regularizing Treatment Leakage for LLM-based Uplift Estimation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20794"
tags: ["LULR", "增益建模", "治疗泄漏"]
---

# Regularizing Treatment Leakage for LLM-based Uplift Estimation

提出LULR，在冻结LLM编码器上对因果头表示加CLUB惩罚抑制治疗泄漏；百万级定价RCT线上销量提升5.45%。

[阅读原文](https://arxiv.org/abs/2611.20794)

## 内容

arXiv:2611.20794v1 Announce Type: new
Abstract: Uplift modeling estimates the conditional average treatment effect (CATE) and supports industrial decisions such as promotional pricing. When large language models (LLMs) encode product text, treatment-revealing content can introduce shortcuts that do not transfer to deployment. We propose \emph{LLM-based Uplift Leakage Regularization} (\textsc{LULR}), which uses a CLUB-based penalty on the causal head's trainable shared representation while keeping the LLM encoder frozen. Controlled proxy experiments show a positive ranking-score interaction and higher scores than the tested weight-decay configuration; treatment-dependent evaluation limits their interpretation to exploratory model behavior. Structured-only comparisons provide reference performance, without establishing a general advantage over tree-based estimators. On a million-record industrial pricing RCT, \textsc{LULR} improves offline $\text{lift@}0.3$ in $4/5$ seeds, although the difference is not statistically significant and estimated policy values are near-tied. A separate one-week online A/B experiment records $5.45\%$ higher sales volume and $1.91\%$ higher GMV than the control arm. These aggregate results provide short-term business evidence for the complete deployed pricing policy; they do not isolate the regularizer's contribution.
