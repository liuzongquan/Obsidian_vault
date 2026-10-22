---
title: "A Generalisation Signal Need Not Be a Model-Selection Signal"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.39099"
tags: ["泛化信号", "模型选择", "Hessian"]
---

# A Generalisation Signal Need Not Be a Model-Selection Signal

研究比较Hessian等几何泛化信号与验证集选择，发现泛化信号并不总能可靠选出部署最优模型。

[阅读原文](https://arxiv.org/abs/2609.39099)

## 内容

arXiv:2609.39099v2 Announce Type: replace-cross
Abstract: Model selection in computational biology often relies on validation data drawn from the training regime, even when deployment lies outside it. When validation no longer preserves which model is best, a natural alternative is to rank candidates using properties of the trained network itself. We test this idea using a novel, forward-only proxy motivated by the norm of the Hessian, alongside common Hessian measures, across molecular property, protein fitness, and drug-response tasks. Contrary to our hypothesis, geometry does not become more useful as validation Spearman correlation deteriorates: augmenting validation helps some shifts but significantly harms others. More surprisingly, the proxy still correlates with generalisation gap on most tasks even when Hessian trace and top-eigenvalue relationships are weak or reversed, yet this signal does not reliably identify the deployment-best model. A curvature bound need not preserve cross-model rankings, and low geometric scores can even favour collapsed predictors. Thus, a generalisation signal need not be a model-selection signal.
