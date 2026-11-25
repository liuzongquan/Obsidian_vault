---
title: "CoMNO: Commutator Memory Neural Operators for Long-Horizon PDE Prediction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32274"
tags: ["CoMNO", "神经算子", "PDE长期预测"]
---

# CoMNO: Commutator Memory Neural Operators for Long-Horizon PDE Prediction

通过交换下采样与rollout识别细尺度细节，并用记忆模块生成空间自适应校正提升长期预测稳定性。

[阅读原文](https://arxiv.org/abs/2611.32274)

## 内容

arXiv:2611.32274v1 Announce Type: cross
Abstract: Solving nonlinear partial differential equations (PDEs) over long time horizons is computationally expensive using traditional numerical methods. While neural operators provide an efficient alternative, they suffer from the accumulation of approximation errors along the predicted trajectory, typically caused by the failure to capture fine-scale details. In this work, we design a Commutator Memory Neural Operator that identifies fine-scale dynamical details by commuting two operations and leverages these details to enhance the neural operator's capability in capturing fine-scale features over long time horizons. Specifically, we identify a performance gap between two operations: downsampling the high-resolution field before rollout prediction versus performing rollout prediction before downsampling. We observe that fine-scale dynamical details are often encoded in this gap. By commuting these two operations, the fine-scale details removed during downsampling can be captured. Furthermore, we employ a memory module to store these fine-scale features along the trajectory and retrieve them during rollout, generating spatially adaptive corrections that enhance long-horizon fidelity. Empirical results across five systems demonstrate that CoMNO improves prediction accuracy and long-horizon rollout stability.
