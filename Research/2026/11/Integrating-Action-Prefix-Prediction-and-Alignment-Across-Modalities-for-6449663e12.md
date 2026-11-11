---
title: "Integrating Action Prefix Prediction and Alignment Across Modalities for Multimodal Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13782"
tags: ["IPR", "多模态强化学习", "动作前缀预测"]
---

# Integrating Action Prefix Prediction and Alignment Across Modalities for Multimodal Reinforcement Learning

提出改进预测表示IPR，从观测锚点与动作前缀直接预测未来表示，DeepMind Control五项任务平均回报提升10.0%。

[阅读原文](https://arxiv.org/abs/2611.13782)

## 内容

arXiv:2611.13782v1 Announce Type: new
Abstract: Learning representations from multimodal observations is difficult in reinforcement learning with limited interaction data. Multimodal Joint Predictive Representation combines multimodal latent prediction with contrastive learning across modalities, but its recursive rollout depends on earlier predictions and its pairwise alignment focuses on correspondence between modalities. We propose Improved Predictive Representation, which combines prediction from action prefixes with alignment at the observed anchor based on Contrastive Multimodal learning. At each horizon, it predicts future representations directly from the observed anchor and the corresponding sequence of actions. We evaluate two crop configurations: IPR-S with a minimum retained crop area of 10%, and IPR-H with 50%. Across five DeepMind Control Suite tasks, IPR-H achieves an average return across tasks that is 10.0% higher than the baseline with visual and depth images and 3.4% higher with visual images and position vectors. The relative performance of the two configurations varies across tasks. In Webots, both IPR configurations achieve higher mean final returns than the baseline without LiDAR, but not when LiDAR is available.
