---
title: "ReSFlow: Rectifying Categorical Flows on Statistical Manifolds for One-Step Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13225"
tags: ["ReSFlow", "统计流形", "单步生成"]
---

# ReSFlow: Rectifying Categorical Flows on Statistical Manifolds for One-Step Generation

提出ReSFlow，在统计流形上显式学习测地轨迹并整流，理论保证先验到目标分布的轨迹逼近测地线，实现离散数据的一步生成。

[阅读原文](https://arxiv.org/abs/2610.13225)

## 内容

arXiv:2610.13225v2 Announce Type: replace-cross
Abstract: Generative modeling for discrete data has been significantly advanced by learning continuous vector fields on the statistical manifolds to transport simple priors to target discrete distributions. However, because these continuous-time flows are not constrained to follow geodesics on the statistical manifold, thereby requiring multi-step numerical integration for simulation and leading to substantial computational costs during inference. In this work, drawing inspiration from the "straight and fast" properties of Rectified Flow in continuous Euclidean space, we propose the Rectified Statistical Flow (ReSFlow) model, which enables one-step categorical generation on statistical manifolds by explicitly learning geodesic trajectories that adhere to the intrinsic Riemannian geometry. By rectifying the flow on the statistical manifold, we theoretically guarantee that trajectories between prior and target distributions approximate geodesics. This rectification significantly reduces the transport cost by aligning the learned trajectories directly along geodesics on the statistical manifold, allowing the model to map pure noise to target discrete data in a single step. Through extensive experiments on diverse real-world generative tasks, ranging from image and text to biological domains, we demonstrate ReSFlow's superior one-step generation quality, which truly embodies geodesically optimal and rapid categorical generation. Our code is available at https://github.com/xiaohuanjia/ReSFlow.
