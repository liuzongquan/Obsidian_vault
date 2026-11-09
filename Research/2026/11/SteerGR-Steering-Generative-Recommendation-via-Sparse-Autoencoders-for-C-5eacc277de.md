---
title: "SteerGR: Steering Generative Recommendation via Sparse Autoencoders for Controllable Game Discovery"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08790"
tags: ["SteerGR", "稀疏自编码器", "生成式推荐"]
---

# SteerGR: Steering Generative Recommendation via Sparse Autoencoders for Controllable Game Discovery

提出SteerGR用稀疏自编码器发现并干预概念相关特征，无需重训即可把游戏推荐导向或远离目标概念。

[阅读原文](https://arxiv.org/abs/2611.08790)

## 内容

arXiv:2611.08790v1 Announce Type: cross
Abstract: Generative recommendation aims to predict item identifiers from user interaction histories, but explicit control over the properties of recommended items remains underexplored. A key challenge is to connect human-readable concepts to internal features whose interventions effectively change the recommended items. To address this, we propose Steerable Generative Recommender (SteerGR), a framework that uses sparse autoencoders for concept-level control in game discovery. SteerGR proceeds through three stages: (i) Concept Definition and Grounding for defining play concepts with an LLM; (ii) Feature Discovery and Selection for discovering candidate features by their concept associations and selecting one by its steering effect; and (iii) Sparse Feature Intervention for amplifying or suppressing selected features to steer recommendations without retraining the recommender. Extensive experiments with two industrial generative recommendation models on a real-world game dataset show that the selected features successfully steer recommendations toward or away from target concepts. We believe this work takes a first step to extend SAE-based steering from LLMs to industrial generative recommendation.
