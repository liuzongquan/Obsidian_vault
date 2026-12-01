---
title: "Multiple Treatments Causal Effects Estimation with Task Embeddings and Balanced Representation Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.09814"
tags: ["多治疗因果", "任务嵌入", "平衡表示"]
---

# Multiple Treatments Causal Effects Estimation with Task Embeddings and Balanced Representation Learning

提出结合任务嵌入与平衡表示学习的多治疗因果效应估计框架，提升交互效应精度。

[阅读原文](https://arxiv.org/abs/2511.09814)

## 内容

arXiv:2511.09814v2 Announce Type: replace-cross
Abstract: The simultaneous application of multiple treatments is increasingly common in many fields, such as healthcare and marketing. In such scenarios, it is important to estimate the single treatment effects and the interaction treatment effects that arise from treatment combinations. Previous studies have proposed using independent outcome networks with subnetworks for interactions, or combining task embedding networks that capture treatment similarity with variational autoencoders. However, these methods suffer from a lack of parameter sharing among related treatments, or from estimating unnecessary latent variables that reduce causal effect estimation accuracy. To address these issues, we propose a novel deep learning framework that incorporates a task embedding network and a representation learning network with the balancing penalty. The task embedding network enables parameter sharing across related treatment patterns by capturing treatment-effect-related similarities among treatment patterns. The representation learning network with the balancing penalty learns representations nonparametrically from observed covariates while reducing discrepancies in representation distributions across different treatment patterns. This process reduces estimation error associated with selection bias and reduces the risk of model misspecification. Simulation studies demonstrate that the proposed method outperforms existing baselines, and application to real-world marketing datasets confirms the practical implications and utility of our framework.
