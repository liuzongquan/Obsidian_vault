---
title: "Reciprocal World Models: Mutual Refinement of Planning and Imagination"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41827"
tags: ["RecWM", "世界模型", "规划-想象互修"]
---

# Reciprocal World Models: Mutual Refinement of Planning and Imagination

提出RecWM让规划与想象在rollout内相互修正，规划成功率从70.9%提升至79.1%。

[阅读原文](https://arxiv.org/abs/2611.41827)

## 内容

arXiv:2611.41827v1 Announce Type: new
Abstract: World models support decision-making by predicting the consequences of actions. In sequential action-then-observation generation, however, the action remains fixed as its imagined outcome unfolds, preventing emerging visual evidence from revising that decision. To address this, we introduce the Reciprocal World Model (RecWM), which enables planning and imagination to refine each other within a rollout step. RecWM jointly generates reasoning, actions, and observations through masked discrete diffusion. To support reciprocal refinement, two-stage training first develops action-conditioned observation prediction and action inference from visual context, then learns joint generation. At inference, Reciprocal Decoding (RecD) brings these capabilities together to reassess committed actions and visual tokens under modified masks, selectively re-masking unsupported predictions for regeneration. Experiments on instruction-guided world modeling across grid-based gaming and egocentric navigation show improvements in planning, visual prediction, action-observation consistency, and reasoning grounding. Adding reciprocal checks to joint decoding raises average planning success from 70.9% to 79.1% and reduces final-frame DreamSim from 0.155 to 0.130. A paired step-level analysis further shows that triggered revisions yield a net improvement in action-observation consistency.
