---
title: "SIEVE: Overcoming Topological Obstruction in Equivariant Self-Supervised Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21087"
tags: ["SIEVE", "SE(3)等变", "点云MAE"]
---

# SIEVE: Overcoming Topological Obstruction in Equivariant Self-Supervised Learning

论文指出点云掩码自编码与SE(3)等变网络存在拓扑冲突，提出SIEVE用球面投影掩码规避坍缩。

[阅读原文](https://arxiv.org/abs/2610.21087)

## 内容

arXiv:2610.21087v1 Announce Type: cross
Abstract: We identify a theoretical incompatibility between 3D point cloud masked autoencoding and SE(3)-equivariant networks. We prove that standard masking triggers a topological collapse, effectively forcing the model to hallucinate orientation without a reference frame. To resolve this, we introduce SIEVE (Scalar Invariant Extraction Via Equivariance), an SE(3)-equivariant self-supervised framework that compresses point cloud geometry into invariant scalar embeddings. At its core is the spherical projection mask, which preserves global pose while obfuscating local semantics, sidestepping the obstruction by construction. Experiments confirm that SIEVE circumvents the predicted collapse where constant and noise masks fail. On downstream point cloud tasks, the resulting embeddings improve over coordinate-based baselines and hand-crafted geometric descriptors, with the largest gains on generalization to unseen shape categories.
