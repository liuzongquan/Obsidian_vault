---
title: "Neighbor Crowding Predicts Feature Stability in Sparse Autoencoders"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33182"
tags: ["稀疏自编码器", "邻居拥挤", "特征稳定性"]
---

# Neighbor Crowding Predicts Feature Stability in Sparse Autoencoders

研究TopK稀疏自编码器跨种子特征稳定性，发现邻居拥挤是最强的单一预测统计量，可免多种子训练识别稳定特征。

[阅读原文](https://arxiv.org/abs/2611.33182)

## 内容

arXiv:2611.33182v1 Announce Type: cross
Abstract: Sparse Autoencoders (SAEs) offer an approach to identify language model representations by breaking apart polysemantic features into more sparse, interpretable ones. Yet, it is challenging to identify which of the learned features are actually stable, rather than artifacts of initialization. One approach is to train multiple SAE seeds, and compare the learned features across seeds by cosine similarity, but this is notably costly. This raises the question of whether stable features can be identified without the computational expense of training multiple seeds. In this work, we examine cross-seed feature stability across differing levels of training tokens, and demonstrate that in TopK SAEs, it is highly predictable using six computationally cheap statistics derived from a single training run. Neighbor crowding, a geometric property of the dictionary, is the strongest single predictor, with features that sit in dense regions of the unit sphere more likely to be stable than isolated ones.
