---
title: "PiHand: Latent Hand-Object Interaction Priors for Physics-Based Policy Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31299"
tags: ["PiHand", "手物交互", "物理策略"]
---

# PiHand: Latent Hand-Object Interaction Priors for Physics-Based Policy Learning

蒸馏专家策略为手物交互潜先验，经潜空间残差探索学习灵巧操作策略。

[阅读原文](https://arxiv.org/abs/2610.31299)

## 内容

arXiv:2610.31299v1 Announce Type: new
Abstract: Synthesizing physically grounded dexterous hand-object interactions is important for VR/AR, gaming, and robotics, yet remains challenging because subtle contact dynamics, diverse object geometries, and target trajectories must be jointly respected while maintaining natural grasps. Existing methods either track mocap trajectories with limited transfer to novel objects, or rely on hand-only generative priors that fail to capture coupled hand-object motion, sacrificing contact fidelity and sample efficiency. To tackle these challenges, we introduce PiHand, a Physically grounded Interaction-aware Hand motion synthesis framework. PiHand first trains expert policies that track mocap demonstrations in simulation, distills them into a unified hand-object interaction prior using a goal-conditioned VAE, and finally solve diverse dexterous manipulation tasks through bounded residual exploration in its latent space. With only a single reward and no complex curriculum training, this yields general tabletop manipulation policies that generalize to unseen objects and trajectories on GRAB and DexYCB. The same prior transfers to object catching and bimanual handover, two tasks that are rarely seen in its training data. Across all tasks, PiHand consistently outperforms baselines in all metrics. We will release the processed data and model checkpoints.
