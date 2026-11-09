---
title: "Spectral Transformer Neural Processes"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.09498"
tags: ["神经过程", "频谱聚合", "周期性建模"]
---

# Spectral Transformer Neural Processes

提出频谱Transformer神经过程，通过经验频谱混合注入周期先验，改善强周期数据的预测与泛化。

[阅读原文](https://arxiv.org/abs/2605.09498)

## 内容

arXiv:2605.09498v2 Announce Type: replace-cross
Abstract: Time series, spatial data, and images are natural applications of Neural Processes. However, when such data exhibit strong periodicity and quasi-periodicity, existing methods often suffer from underfitting and generalise poorly beyond the training distribution. In this work, we propose Spectral Transformer Neural Processes (STNPs), a frequency-aware extension of Transformer Neural Processes (TNPs). STNPs introduce a Spectral Aggregator that estimates an empirical context spectrum, compresses it into a spectral mixture, samples task-adaptive spectral features, and concatenates them with time-domain embeddings, thereby injecting a spectral-mixture-kernel bias into TNPs. This design reshapes the similarity geometry, allowing inputs that are distant in Euclidean space to remain close in an induced periodic manifold while enhancing time-frequency interactions. Extensive experiments on synthetic regression tasks, real-world time-series datasets, and an image dataset demonstrate that STNPs consistently improve predictive performance over existing baselines, extending Neural Processes beyond translation equivariance towards effective modelling of periodicity and quasi-periodicity.
