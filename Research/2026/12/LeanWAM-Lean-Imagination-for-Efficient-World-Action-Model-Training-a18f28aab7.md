---
title: "LeanWAM: Lean Imagination for Efficient World Action Model Training"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02077"
tags: ["LeanWAM", "世界动作模型", "训练加速"]
---

# LeanWAM: Lean Imagination for Efficient World Action Model Training

提出LeanWAM以边界锚定稀疏深度路由，将世界动作模型训练成本最高降低2.04倍并提升成功率。

[阅读原文](https://arxiv.org/abs/2612.02077)

## 内容

arXiv:2612.02077v1 Announce Type: new
Abstract: World action models (WAMs) typically leverage pretrained video generation backbones to couple robot action prediction with future visual dynamics modeling, enabling policies to anticipate how the environment may evolve. Although WAMs differ in how predicted futures are used at inference, future visual prediction remains a common training objective that encourages the model to learn how the scene may evolve from the current observation. We argue that, since scene evolution is inferred from the current observation and the observation stream is already updated throughout the video backbone to support action prediction, future tokens can leverage its progressively refined representations through attention to predict future frames without being updated at every layer. However, existing WAMs largely inherit full-depth future-token processing from pretrained video generators, incurring substantial training cost. Building on this insight, we introduce LeanWAM, an efficient imagination framework that employs boundary-anchored sparse depth routing to enable asymmetric computation within a shared backbone. LeanWAM preserves the original video prediction objective and supervision while substantially reducing training cost. Experiments across three action-future coupling schemes, including joint prediction, inverse-dynamics modeling, and representation-only designs, on LIBERO, RoboTwin 2.0, and real-world robotic manipulation tasks show that LeanWAM can reduce the computational cost of training by up to 2.04$\times$ while improving task success.
