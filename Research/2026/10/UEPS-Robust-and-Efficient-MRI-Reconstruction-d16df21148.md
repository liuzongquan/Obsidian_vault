---
title: "UEPS: Robust and Efficient MRI Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.18572"
tags: ["UEPS", "MRI重建", "展开模型"]
---

# UEPS: Robust and Efficient MRI Reconstruction

UEPS去除线圈灵敏度依赖，在10个分布外测试集上取得最优鲁棒重建。

[阅读原文](https://arxiv.org/abs/2603.18572)

## 内容

arXiv:2603.18572v2 Announce Type: replace-cross
Abstract: Deep unrolled models (DUM) have become the state-of-the-art for accelerated MRI reconstruction, yet their robustness under domain shift remains a critical barrier to clinical adoption. In this work, we identify coil sensitivity map (CSM) estimation as the primary bottleneck limiting generalization. To address this, we propose UEPS, a novel DUM architecture featuring three key designs: (i) an Unrolled Expanded (UE) design that eliminates CSM dependency by reconstructing each coil independently; (ii) progressive resolution, which leverages k-space-to-image mapping for efficient coarse-to-fine refinement; and (iii) sparse attention tailored to MRI's 1D undersampling nature. These physics-grounded designs enable gains in robustness and computational efficiency. We construct a large-scale zero-shot transfer benchmark comprising 10 out-of-distribution (OOD) test sets spanning diverse clinical shifts, anatomy, view, contrast, vendor, field strength, and coil configurations. Extensive experiments demonstrate that UEPS consistently and substantially outperforms existing DUM, end-to-end, diffusion, and untrained methods across all OOD tests, achieving state-of-the-art robustness with low-latency inference suitable for real-time deployment.
