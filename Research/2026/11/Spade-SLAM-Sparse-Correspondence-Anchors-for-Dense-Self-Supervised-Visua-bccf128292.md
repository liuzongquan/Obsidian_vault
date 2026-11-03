---
title: "Spade-SLAM: Sparse Correspondence Anchors for Dense Self-Supervised Visual SLAM"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01937"
tags: ["Spade-SLAM", "自监督SLAM", "稀疏对应"]
---

# Spade-SLAM: Sparse Correspondence Anchors for Dense Self-Supervised Visual SLAM

提出稀疏到稠密的自监督稠密视觉SLAM，用特征匹配稀疏对应损失稳定训练，缩小与监督方法差距。

[阅读原文](https://arxiv.org/abs/2611.01937)

## 内容

arXiv:2611.01937v1 Announce Type: new
Abstract: We introduce Spade-SLAM, a self-supervised dense visual SLAM framework that substantially narrows the long-standing performance gap to supervised methods in a zero-shot setting. By demonstrating that high-fidelity tracking can be achieved without explicit ground-truth pose and depth labels, our approach offers a highly effective and label-efficient alternative to fully supervised pretraining. Our core contribution is a complementary sparse-to-dense training regime: While a warping-based photometric loss provides a dense training signal, we stabilize the optimization and suppress drift in ambiguous regions using a sparse correspondence loss derived from image feature matches. Extensive experiments demonstrate that Spade-SLAM significantly improves robustness and accuracy compared to existing self-supervised baselines, closely rivaling SLAM systems trained with explicit pose and depth supervision. The code will be made publicly available at https://github.com/JulianPSchmitt/Spade-SLAM.
