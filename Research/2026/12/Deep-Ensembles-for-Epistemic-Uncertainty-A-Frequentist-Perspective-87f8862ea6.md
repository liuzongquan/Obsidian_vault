---
title: "Deep Ensembles for Epistemic Uncertainty: A Frequentist Perspective"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.22063"
tags: ["深度集成", "认知不确定性", "Bootstrap"]
---

# Deep Ensembles for Epistemic Uncertainty: A Frequentist Perspective

从频率派视角证明深度集成主要捕获训练随机性，并解释其在认知不确定性估计中的有效性。

[阅读原文](https://arxiv.org/abs/2510.22063)

## 内容

arXiv:2510.22063v4 Announce Type: replace-cross
Abstract: Decomposing prediction uncertainty into aleatoric (irreducible) and epistemic (reducible) components is critical for the reliable deployment of machine learning systems. While the mutual information between the response variable and model parameters is a principled measure for epistemic uncertainty, it requires access to the parameter posterior, which is computationally challenging to approximate. Consequently, practitioners often rely on probabilistic predictions from deep ensembles to quantify uncertainty, which have demonstrated strong empirical performance. However, a theoretical understanding of their success from a frequentist perspective remains limited. We address this gap by first considering a bootstrap-based estimator for epistemic uncertainty, which we prove is asymptotically correct. Next, we connect deep ensembles to the bootstrap estimator by decomposing it into data variability and training stochasticity; specifically, we show that deep ensembles capture the training stochasticity component. Through empirical studies, we show that this stochasticity component constitutes the majority of epistemic uncertainty, thereby explaining the effectiveness of deep ensembles.
