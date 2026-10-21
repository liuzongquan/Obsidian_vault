---
title: "Perceives but Doesn't Brake: A Perception-Action Binding Gap in Reasoning Driving VLAs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28184"
tags: ["VLA驾驶", "感知行动绑定", "安全制动"]
---

# Perceives but Doesn't Brake: A Perception-Action Binding Gap in Reasoning Driving VLAs

揭示推理型VLA驾驶模型存在感知-行动绑定缺口： hazards已被编码但纵向规划受自身车速历史主导，向冻结采样器注入危害条件能量后碰撞全部消除。

[阅读原文](https://arxiv.org/abs/2610.28184)

## 内容

arXiv:2610.28184v1 Announce Type: cross
Abstract: Reasoning-augmented vision-language-action (VLA) driving models can perceive and reason about safety-critical hazards yet fail to translate that evidence into safe actions. We characterize this failure as a perception-action binding gap: hazard information is available inside the model but exerts insufficient control over trajectory generation. Using matched simulated counterfactuals and logged driving replay, we show that in-path hazards are actually encoded in the visual representation, but longitudinal plans are dominated by ego-speed history and respond only weakly to hazard proximity or the model's own reasoning trace. Further analysis shows that the trajectory generator is capable of braking but sometimes fails to do so due to the perception-action binding gap. Without retraining or modifying any weights, we inject a hazard-conditioned energy into the frozen flow-matching sampler of Alpamayo-1.5, restoring the missing coupling at generation time. With exact obstacle geometry, guidance cuts footprint intrusion from 58.1% to 14.5% and recovers safe braking whenever sufficient stopping distance remains, eliminating collisions entirely in our braking-relevant closed-loop battery. It also reverses the diagnosed dependence of the plan, from tracking ego speed to responding to obstacle range. These results separate hazard perception from hazard control in driving VLAs, show that unsafe behavior can arise even when the model has both the evidence and the ability to act on it, and propose a simple fix for bridging this binding gap.
