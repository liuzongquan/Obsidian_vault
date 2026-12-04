---
title: "DexNDF: Object-Aware Geometric Dexterous Hand Priors"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06306"
tags: ["DexNDF", "灵巧手先验", "神经距离场"]
---

# DexNDF: Object-Aware Geometric Dexterous Hand Priors

提出跨具身、物体感知的几何神经距离场DexNDF，用TorusHand表示旋转关节并以能量模型连接距离场梯度与黎曼分数，在六种训练手与一种未见手上验证。

[阅读原文](https://arxiv.org/abs/2612.06306)

## 内容

arXiv:2612.06306v1 Announce Type: cross
Abstract: Learning dexterous manipulation priors requires modeling object-dependent robot-hand configuration spaces from sparse demonstrations. We introduce DexNDF, a cross-embodiment, object-aware geometric neural distance field. We represent revolute joints on a product of circles via our TorusHand. Through embodiment-specific embeddings, object-aware grasp pooling, and negative sampling, we learn a shared conditional field, which is formulated as an energy-based model, that connects distance-field gradients to the Riemannian score, yielding a score direction supervision alongside distance regression. Our novel stochastic tempered geodesic projection unifies denoising and sampling. To zero-shot generalize to unseen hands, we train only a lightweight adapter using kinematic correspondences, requiring no target-hand interaction data. Over six training embodiments and one unseen hand, we demonstrate improved denoising and manipulation performance across pose denoising, pose generation, dexterous grasping, RL-based imitation learning, and model predictive control.
