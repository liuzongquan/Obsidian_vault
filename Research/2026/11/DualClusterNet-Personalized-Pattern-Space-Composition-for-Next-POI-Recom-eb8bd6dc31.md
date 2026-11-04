---
title: "DualClusterNet: Personalized Pattern-Space Composition for Next-POI Recommendation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03726"
tags: ["POI推荐", "原型字典", "因果序列模型"]
---

# DualClusterNet: Personalized Pattern-Space Composition for Next-POI Recommendation

提出组合群体共享原型字典的因果序列推荐模型DualClusterNet，用于下一兴趣点推荐，纽约与东京数据上全候选排序具竞争力。

[阅读原文](https://arxiv.org/abs/2611.03726)

## 内容

arXiv:2611.03726v1 Announce Type: cross
Abstract: Next point-of-interest (POI) recommendation supports personalized place discovery on location-based Web platforms. Mobility routines can recur across users while being realized at different places and adapted to individual preferences. We present DualClusterNet, a causal sequential recommender that composes two population-shared prototype dictionaries. At each observed prefix, soft routers retrieve pattern and spatial mixtures; a factorized multiplicative interaction couples them, feature-wise affine modulation adapts the shared representation, and a separate user-conditioned branch with an additive--projective gate retains individual variation. The prediction head combines this representation with a learned first-order transition term and ranks the complete training POI vocabulary. We evaluate on NYC and TKY using a training-only vocabulary and an original-final-target protocol that neither bridges unknown POIs nor substitutes earlier targets. The available single-seed results show competitive full-candidate ranking, while controlled analyses support the contribution of the compositional and personalized branches. Code is available at https://anonymous.4open.science/r/DualClusterNet-F4EE/.
