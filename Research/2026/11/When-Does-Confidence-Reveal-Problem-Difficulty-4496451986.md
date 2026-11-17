---
title: "When Does Confidence Reveal Problem Difficulty?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19173"
tags: ["置信度", "问题难度", "语义熵"]
---

# When Does Confidence Reveal Problem Difficulty?

研究多种置信度信号与问题难度的关系，发现扰动不一致、语义熵和解长比Token级不确定性更相关。

[阅读原文](https://arxiv.org/abs/2611.19173)

## 内容

arXiv:2611.19173v1 Announce Type: new
Abstract: While confidence signals are commonly evaluated for their ability to predict a model's own correctness, their relationship with problem difficulty remains less understood. In this work, we investigate a wide range of confidence-related signals and whether they can serve as indicators of problem difficulty across various task domains. We find that perturbation inconsistency, semantic entropy, and solution length exhibit strong associations with population difficulty than token-level uncertainty. Notably, these relationships persist even when restricting the analysis to problems correctly answered by the focal model, suggesting that such signals capture information about difficulty beyond their ability to predict the model's own correctness. We further explore applications of these signals, illustrating the potential and limitations of using confidence-related signals to guide inference-time decisions. Our findings highlight the utility of model-specific signals as imperfect but informative proxies for population-level problem difficulty.
