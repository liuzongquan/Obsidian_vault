---
title: "Scaling Laws of Ensemble Uncertainty in Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32801"
tags: ["集成不确定性", "缩放定律", "LLM"]
---

# Scaling Laws of Ensemble Uncertainty in Language Models

提出三条幂律刻画LLM集成不确定性随模型规模与共享训练比例的变化，指出多样化集成可扩展。

[阅读原文](https://arxiv.org/abs/2611.32801)

## 内容

arXiv:2611.32801v1 Announce Type: cross
Abstract: Many use cases for large language models (LLMs)---from AI safety to exploration and human interaction---can benefit from epistemic uncertainty estimates. We argue that existing Bayesian Deep Learning solutions, which are often restricted to a fixed model family, fail to capture the full epistemic uncertainty at practical LLM scales. This is because the error due to the bounded capacity of the model family remains invisible to disagreement among models supported by the prior. We relate this error to the well-known power-law scaling of LLM loss with model size. We then show that a second power law quantifies the shrinking disagreement within ensembles as model size increases. Its slower decay relative to the capacity law above suggests that ensembles capture a growing share of epistemic uncertainty and become more competitive as an axis for scaling, compared to a single larger model. Finally, a third power law quantifies the loss of ensemble diversity as members share a larger fraction of training before branching, and therefore identifies a further limitation, beyond the capacity error, for LoRA ensembles and optimization-based or second-order methods that approximate uncertainty around a single training solution. At a high level, these findings suggest diverse ensembles can be a promising axis, both for scaling and uncertainty quantification at larger scales.
