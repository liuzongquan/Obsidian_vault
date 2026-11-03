---
title: "Circumventing Magnitude Collapse via Modular Two-Stage Open-Set Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03421"
tags: ["开放集识别", "幅度坍塌", "两阶段流水线"]
---

# Circumventing Magnitude Collapse via Modular Two-Stage Open-Set Recognition

系统研究开放集识别中表征与后处理交互，揭示幅度坍塌并提出K+1分类器配幅度感知后处理。

[阅读原文](https://arxiv.org/abs/2611.03421)

## 内容

arXiv:2611.03421v1 Announce Type: new
Abstract: Open-set recognition (OSR) requires neural networks to classify known classes while rejecting unknown samples, which is critical for real-world deployment. So far, OSR research studied and developed representation learning and postprocessing methods independently and their interactions remain unexplored. In this paper, we reconsider OSR as a modular two-stage pipeline and present the first systematic study of interactions between representation learning and postprocessing methods across dataset scales and usage of known unknown data. First, we discover a failure mode we term \emph{magnitude collapse}, where representation learning methods that utilize known unknown data can suffer performance degradation at large scale and irreversibly destroy discriminative information, despite excelling at small scale. Second, we study the modular interactions and reveal when they can be leveraged for modular performance gains via two-stage processing and where interaction effects amplify performance degradation due to magnitude collapse. Third, we show how these findings can be used to achieve state-of-the-art performance with a simple $K+1$ class classifier baseline and magnitude-aware postprocessing while circumventing magnitude collapse. Finally, our results demonstrate that small-scale evaluations with known unknown data are not predictive of large-scale performance, invalidating current best practices in OSR research. Code available at https://github.com/TwoDigitsOneNumber/Two-Stage-OSR.
