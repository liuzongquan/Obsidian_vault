---
title: "Censoring-Aware In-Context Learning for Generalized Supplier Lead Time Estimation in Supply Chain Planning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.18530"
tags: ["LT-ICL", "供应链", "删失数据"]
---

# Censoring-Aware In-Context Learning for Generalized Supplier Lead Time Estimation in Supply Chain Planning

提出删失感知上下文学习模型LT-ICL，为供应链供应商交期提供概率预测。

[阅读原文](https://arxiv.org/abs/2607.18530)

## 内容

arXiv:2607.18530v2 Announce Type: replace-cross
Abstract: Supplier lead time forecasting is a central input to material requirements planning, inventory optimization, and supply chain risk management. Industrial lead time data are naturally right-censored: when forecasts are needed, some orders have not yet arrived. Regression and classification approaches discard this information. We propose LeadTime-ICL (LT-ICL), a censoring-aware in-context learning model for probabilistic lead time forecasting. LT-ICL combines a transformer backbone with a conditional normalizing-flow head, producing a full predictive distribution over lead times. The model is pretrained on synthetic right-censored lead time tasks, enabling in-context adaptation to new industrial datasets without task-specific parameter updates. A general risk decomposition bounds excess CRPS by prior misspecification and amortized approximation errors, identifying two levers for improvement. We evaluate LT-ICL on 24 proprietary supply-chain datasets spanning seven industries that share one input schema, with censoring introduced retrospectively through historical cutoff dates. LT-ICL achieves the lowest point-forecasting error on 13 of the 24 datasets, and the lowest probabilistic forecasting error on 12 datasets, yielding the best average rank across both. These results support right-censored probabilistic forecasting as a practical formulation for supplier lead time prediction and demonstrate that pretrained in-context models can provide accurate, low-adaptation-cost forecasting for industrial planning systems.
