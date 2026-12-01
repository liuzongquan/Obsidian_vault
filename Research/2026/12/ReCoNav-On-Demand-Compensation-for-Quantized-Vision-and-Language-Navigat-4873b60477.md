---
title: "ReCoNav: On-Demand Compensation for Quantized Vision-and-Language Navigation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39103"
tags: ["ReCoNav", "量化VLN", "低秩补偿"]
---

# ReCoNav: On-Demand Compensation for Quantized Vision-and-Language Navigation

提出ReCoNav，对量化VLN按决策不确定性选择性启用低秩补偿，仅补偿39.8%决策并降低Jetson上的延迟与存储。

[阅读原文](https://arxiv.org/abs/2611.39103)

## 内容

arXiv:2611.39103v1 Announce Type: cross
Abstract: Deploying vision-and-language navigation (VLN) models on resource-constrained robots requires balancing inference cost with navigation performance. Low-bit quantization reduces model storage, but numerical approximation can alter actions and subsequent trajectories. Low-rank residual compensation can restore model fidelity, yet applying it at every decision incurs persistent computation. We observe that action disagreement between uncompensated and compensated predictions increases with action uncertainty across navigation backbones, motivating selective fidelity recovery at the decision level. Based on this observation, we introduce ReCoNav, a decision-aware fidelity recovery framework for quantized VLN. ReCoNav augments a fixed low-bit backbone with activation-weighted low-rank corrections, allocating ranks across projections under a fixed storage budget. An uncertainty-guided controller recomputes uncertain action candidates with compensation before execution. When compensated predictions remain uncertain, a stateful continuation mechanism starts the next decision with compensation enabled, avoiding redundant uncompensated inference. Across five model configurations spanning diverse action interfaces, ReCoNav retains near-full-precision navigation success on R2R and RxR in closed-loop simulation. On StreamVLN, it approaches always-on compensation performance while compensating only 39.8% of decisions and reducing mean decision latency from 2.89 to 2.59~s on an NVIDIA Jetson Orin NX 16GB. The complete quantized StreamVLN deployment reduces model storage from 14.96 to 5.58~GiB and achieves approximately 20\times faster inference than its full-precision deployment baseline. ReCoNav also enables on-device inference of SimpleVLN-9B, which exceeds the device's memory at full precision. Code is available at eatsolx.github.io/ReCoNav/.
