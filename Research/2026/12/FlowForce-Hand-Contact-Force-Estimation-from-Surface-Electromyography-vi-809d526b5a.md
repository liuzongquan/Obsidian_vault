---
title: "FlowForce: Hand Contact Force Estimation from Surface Electromyography via Conditional Flow Matching"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05279"
tags: ["FlowForce", "sEMG", "流匹配"]
---

# FlowForce: Hand Contact Force Estimation from Surface Electromyography via Conditional Flow Matching

FlowForce用条件流匹配估计手部接触力，在三套sEMG基准上点精度与概率评分均领先。

[阅读原文](https://arxiv.org/abs/2612.05279)

## 内容

arXiv:2612.05279v1 Announce Type: new
Abstract: Hand contact force is fundamental to grasping and manipulation, and its estimation supports prosthetic control, immersive interaction, and robot learning. Forearm surface electromyography (sEMG) offers a non-invasive alternative to instrumented gloves and force plates. However, surface electrodes record mixed motor-unit activity and only partially observe the physiological state that generates force. Thus, an sEMG observation can be compatible with multiple per-region force outcomes, whereas existing deterministic regressors return only a single estimate. To address this, we present \textbf{FlowForce}, a conditional flow-matching framework that jointly trains an sEMG encoder and a velocity field for stochastic force estimation. A locally consistent mean-velocity head retains stochastic sampling while reducing each prediction to a single forward pass. Across three public benchmarks spanning 8 to 64 sEMG channels, FlowForce outperforms all evaluated sEMG-only baselines in both point accuracy and probabilistic scoring. The improvement extends to cross-subject and cross-task transfer. On the PiMForce benchmark, FlowForce also surpasses the camera-assisted baseline under the standard evaluation protocol. Per-region analysis further shows that gains concentrate at palm regions, where forearm muscle activation is especially spatially mixed in surface recordings. Overall, learning force distributions better accommodates the variability of sEMG-to-force mapping while maintaining point accuracy and inference speed. Code is available at https://github.com/QIFENGA/FlowForce
