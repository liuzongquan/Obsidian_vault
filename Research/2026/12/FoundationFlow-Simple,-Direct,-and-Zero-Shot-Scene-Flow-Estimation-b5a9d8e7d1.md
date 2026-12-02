---
title: "FoundationFlow: Simple, Direct, and Zero-Shot Scene Flow Estimation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02196"
tags: ["FoundationFlow", "场景流", "零样本泛化"]
---

# FoundationFlow: Simple, Direct, and Zero-Shot Scene Flow Estimation

提出FoundationFlow，基于冻结视觉基础模型在仿真数据上训练，跨域场景流估计领先且快1.7倍。

[阅读原文](https://arxiv.org/abs/2612.02196)

## 内容

arXiv:2612.02196v1 Announce Type: new
Abstract: Scene flow for embodied systems has to be precise, metric, and generalizable. Currently, no method achieves all three. We present FoundationFlow, a scene-flow model that, trained only on simulated data, performs strongly on out-of-distribution (OOD) benchmarks it was never trained on. To achieve this, we build the recurrent coarse-to-fine refinement over correlation volumes on top of frozen vision foundation models. To close the data gap in the missing regimes, we create the FoundationFlow Synthetic Dataset (FFSD), which covers robot manipulation and moving people. Together, this model and data let FoundationFlow predict each pixel's image motion and depth change directly, instead of the per-pixel rigid-body motion that previous methods estimate. The result is simpler and faster, with no loss in accuracy or generalization. To thoroughly evaluate the generalization of our model, we introduce a benchmark suite that covers domains including egocentric video, autonomous driving, robotics and human motion. Across the existing and additional benchmarks, FoundationFlow achieves leading performance, outperforming previous baselines while running 1.7x faster than MS-RAFT-3D. We will release the code, the model, and the dataset. Project page: https://nvidia-isaac.github.io/FoundationFlow/
