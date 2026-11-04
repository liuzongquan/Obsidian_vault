---
title: "The Evolution Strategies Paradox: Better Models from Worse Perturbations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04113"
tags: ["进化策略", "扰动优化", "LLM微调"]
---

# The Evolution Strategies Paradox: Better Models from Worse Perturbations

论文刻画进化策略微调LLM时子代更差但父代持续改善的悖论，并分析其优化机制。

[阅读原文](https://arxiv.org/abs/2611.04113)

## 内容

arXiv:2611.04113v1 Announce Type: new
Abstract: How is it possible for perturbation-based methods like Evolution Strategies (ES) to optimize billion-parameter large language models (LLMs)? Classical search methods are highly dependent on finding good candidates within generated populations. However, when using ES to fine-tune LLMs, a phenomenon can occur where all offspring models consistently perform worse than the parent model, yet during training, the parent model consistently improves. This paradox occurs across models, tasks, and even modalities. This paper characterizes the paradox, then examines how the local reward landscape and properties of the ES estimator contribute to it: in high-dimensional spaces, exploration leads to worse performance, yet still highlights good directions; aggregating those directions then allows for making local improvements. The result can be seen as a new optimization paradigm where a principled interaction of noise and curvature produces the paradox as a byproduct of effective optimization. These findings provide guidance for taking advantage of perturbation-based methods in LLM fine-tuning and in high-dimensional optimization in general.
