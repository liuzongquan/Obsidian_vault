---
title: "PnP-Transformer: A Neural Pose Solver for 6D Object Pose Estimation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 63
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26096"
tags: ["PnP-Transformer", "6D位姿估计", "BOP基准"]
---

# PnP-Transformer: A Neural Pose Solver for 6D Object Pose Estimation

论文提出免迭代可微神经位姿求解器PnP-Transformer，零样本6D位姿流程在BOP七数据集平均AR达41.2%，但低于RANSAC组合。

[阅读原文](https://arxiv.org/abs/2610.26096)

## 内容

arXiv:2610.26096v1 Announce Type: new
Abstract: We present PnP-Transformer, a neural pose solver designed as an iterative-free, differentiable alternative to classical PnP-RANSAC algorithms. PnP-Transformer regresses the 6D object pose by processing predicted semi-dense 2D-3D correspondence fields alongside confidence scores, while mapping geometric inputs into a continuous latent space. To evaluate its practical utility, we integrate PnP-Transformer into a zero-shot 6D pose estimation pipeline, where the correspondence module and pose solver are trained separately. PnP-Transformer achieves a 41.2% mean AR score with low latency (0.46 s/obj) on seven core BOP benchmark datasets, surpassing all prior baselines (such as RayPose with 39.1% AR) but one (Co-op with 58.4% AR). When the pose solver is replaced with EPnP-RANSAC (similar to Co-op) while keeping the correspondence module unchanged, the RANSAC alternative outperforms PnP-Transformer on six of the seven datasets by reaching 52.2% mean AR at a cost of an additional 60 ms per object, revealing an accuracy-latency trade-off. Code and pretrained models are available: https://github.com/ebylmz/pnp-transformer
