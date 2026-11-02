---
title: "BDNet: Fast-slow thinking is all you need"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41485"
tags: ["BDNet", "快速慢思考", "ImageNet"]
---

# BDNet: Fast-slow thinking is all you need

提出BDNet分层分类骨干，用快速特征与慢统计参考，并在ImageNet做消融和扰动实验。

[阅读原文](https://arxiv.org/abs/2610.41485)

## 内容

arXiv:2610.41485v1 Announce Type: new
Abstract: We present BDNet, a hierarchical image-classification backbone built around fast image features and slow statistical references. Its baseline deformation operator (BDO) transforms the deviation of a feature from a stage-specific reference through a low-rank projection and a learned channel scale. Rather than computing pairwise token similarity, the branch operates directly on baseline-relative residuals with complexity linear in the token count. Each of four reference buffers accumulates detached stage statistics during training and remains frozen at inference. A four-stage pyramid with depths $(2,2,6,2)$ and widths $(96,192,384,768)$ yields a 20.70M-parameter classifier at $224\times224$ resolution. We organize an ImageNet-1K study around clean classification, eight controlled ablations, and Gaussian-noise, contrast, and brightness perturbations. The central hypothesis is that a slow reference can improve the robustness of a compact representation while retaining a simple tensor implementation. We distinguish this training-time statistical mechanism from input-dependent attention and make its linear inference behavior explicit.
