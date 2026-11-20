---
title: "Friction-Augmented Drifting Models for Resource-Efficient Domain Translation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.18194"
tags: ["Drifting Models", "域翻译", "摩擦衰减"]
---

# Friction-Augmented Drifting Models for Resource-Efficient Domain Translation

研究摩擦增强漂移模型的训练动力学与Adam交互效应，在FFHQ成人转儿童任务上以约6.85分钟训练取得更低FID。

[阅读原文](https://arxiv.org/abs/2604.18194)

## 内容

arXiv:2604.18194v3 Announce Type: replace-cross
Abstract: Drifting Models (DMs) train a one-step generator by regressing its output towards a target displaced by a kernel drift. DMF (Drifting Model with Friction) scales this displacement linearly from full drift to zero. With plain gradient descent, scaling the drift gives the same updates as linear learning-rate decay. With Adam, it also changes the gradient moments. For a constant multiplier $c>0$, its effect in exact arithmetic is to replace Adam's $\epsilon$ by $\epsilon/c$. In a two-particle model with unnormalised Laplace interactions, we derive the distance at which attraction balances repulsion. On FFHQ adult-to-child translation, DMF lowered FID and CMMD relative to fixed-rate DM in all five seed pairs. In a separate paired comparison, mean FID and CMMD were lower for DM with linear learning-rate decay than for DMF. Both 95% intervals for the paired differences included zero. DMF inherits DM's low training cost. At batch size 32 on one RTX A6000, mean training times were 6.85 minutes for DMF, 6.93 for DM and 133.48 for Optimal Flow Matching (OFM). At this batch size, DMF also achieved lower FID and CMMD than OFM (paired $p=0.002$ and $0.021$, respectively).
