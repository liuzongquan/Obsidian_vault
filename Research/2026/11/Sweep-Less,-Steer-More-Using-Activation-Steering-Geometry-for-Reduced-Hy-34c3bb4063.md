---
title: "Sweep Less, Steer More: Using Activation Steering Geometry for Reduced Hyperparameter Search"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01496"
tags: ["激活引导", "d'指标", "层选择"]
---

# Sweep Less, Steer More: Using Activation Steering Geometry for Reduced Hyperparameter Search

利用可区分性指标d'选择激活引导层，减少超参数搜索，并分析其在开放式生成中的适用性。

[阅读原文](https://arxiv.org/abs/2611.01496)

## 内容

arXiv:2611.01496v1 Announce Type: cross
Abstract: Representation steering methods like difference-in-means (DIM) offer a lightweight approach to controlling LLM behavior, but their effectiveness varies widely across concepts, datasets, and layers, making principled deployment costly without exhaustive hyperparameter sweeps. We build on the discriminability index $d'$, a compute-cheap geometric measure of how well contrastive training activations separate along the steering direction. Across five behaviors on 3 models, we demonstrate uses beyond its established role as a dataset-level steerability predictor. First, in the multiple-choice question answering (MCQA) setting, we show that $d'$ reliably identifies performant layers at which to steer, eliminating the need for a layer-wise sweep. Second, we extend this analysis to open-ended multi-token generation, and find that $d'$ remains successful for layer selection across different settings. Lastly, we test whether the position of a generated token's representation on the DIM line predicts steering success on that individual example. In the MCQA setting, this works for high-$d'$ datasets but is inconsistent across behaviors, models, and training-token choices in open-ended generation. This highlights that methods developed and conclusions drawn in single-token MCQA settings do not necessarily transfer to open-ended generation.
