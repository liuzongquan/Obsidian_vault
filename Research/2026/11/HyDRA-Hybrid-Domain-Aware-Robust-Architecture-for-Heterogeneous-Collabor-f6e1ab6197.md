---
title: "HyDRA: Hybrid Domain-Aware Robust Architecture for Heterogeneous Collaborative Perception"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.23975"
tags: ["HyDRA", "协同感知", "域感知融合"]
---

# HyDRA: Hybrid Domain-Aware Robust Architecture for Heterogeneous Collaborative Perception

提出免训练框架HyDRA，用轻量域分类器自适应选择中融合或后融合，潜在域异质下AP@0.7提升近25%。

[阅读原文](https://arxiv.org/abs/2603.23975)

## 内容

arXiv:2603.23975v2 Announce Type: replace
Abstract: Collaborative perception assumes that participating agents share compatible feature representations, yet this assumption often fails in practice. Beyond explicit differences in backbone architecture or sensor modality, independently trained models can exhibit latent domain shifts and cause naive feature fusion to contaminate rather than complement each agent's representation. To address this, we propose HyDRA (Hybrid Domain-Aware Robust Architecture), a training-free framework that uses a lightweight domain classifier to identify whether each agent shares a compatible feature domain, and adaptively select the fusion strategy. Homogeneous agents are combined through intermediate fusion to maximize information gain, whereas heterogeneous agents are routed to late fusion to avoid contamination. To further mitigate localization errors inherent in late fusion, HyDRA incorporates anchor-guided pose graph optimization. Extensive experiments show that HyDRA matches state-of-the-art methods under architecture heterogeneity, and improves overall AP@0.7 over late fusion by nearly 25% under latent domain heterogeneity.
