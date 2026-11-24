---
title: "Econometric vs. Causal structure learning for time-series data: Implications for policy interventions using COVID-19 data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.00041"
tags: ["因果结构学习", "COVID-19", "政策干预"]
---

# Econometric vs. Causal structure learning for time-series data: Implications for policy interventions using COVID-19 data

比较计量经济与因果结构学习在COVID-19数据上的时序依赖恢复，指出学习结构不宜直接作政策因果模型。

[阅读原文](https://arxiv.org/abs/2603.00041)

## 内容

arXiv:2603.00041v3 Announce Type: replace-cross
Abstract: This study compares regression-based and causal structure-learning approaches to recovering temporal dependencies in UK COVID-19 data and assesses their suitability for policy analysis. We evaluate four econometric methods and eleven structure-learning algorithms using a common lag-expanded dataset that permits edges only from past to current variables. The dataset comprises 866 daily observations and 45 variables, represented by 55 numeric series after categorical encoding. Maximum lags of 1, 7, 14, 17 and 21 days are examined; all four econometric methods and ten structure-learning algorithms successfully return structures at every lag specification.
We compare graph structure, complexity, fit and temporal-edge stability across lag specifications. The resulting graphs vary substantially in density, complexity, fit and stability. Agreement with the knowledge graph is limited, while low structural Hamming distance sometimes reflects sparsity rather than recovery of known relationships. Edge recurrence also varies markedly by method, revealing sensitivity to the allowed history window. Diagnostics for VAR models using all lagged predictors indicate residual dependence, non-normality and instability; estimation becomes infeasible at longer lag orders. Policy evaluation raises further concerns: few mobility-to-infection links emerge, few meet the empirical coverage criterion, and none do so in longer-lag analyses. Common temporal constraints therefore do not resolve methodological disagreement. Learnt dependency structures should not be treated as policy-ready causal models without stronger identification assumptions, robustness checks and sufficient empirical support for the interventions assessed.
