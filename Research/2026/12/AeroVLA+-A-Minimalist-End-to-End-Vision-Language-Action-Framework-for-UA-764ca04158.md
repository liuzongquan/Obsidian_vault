---
title: "AeroVLA+: A Minimalist End-to-End Vision-Language-Action Framework for UAV Navigation with Onboard Deployment"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03001"
tags: ["AeroVLA", "无人机导航", "端侧部署"]
---

# AeroVLA+: A Minimalist End-to-End Vision-Language-Action Framework for UAV Navigation with Onboard Deployment

提出极简端到端VLA框架AeroVLA，量化策略在Jetson Orin NX达1.17Hz并验证迁移。

[阅读原文](https://arxiv.org/abs/2612.03001)

## 内容

arXiv:2612.03001v1 Announce Type: cross
Abstract: Vision-language navigation for unmanned aerial vehicles requires visual interpretation and continuous control in three-dimensional environments. Existing hierarchical approaches often rely on dense oracle guidance or auxiliary object detectors, limiting navigation autonomy and potentially creating semantic gaps between multimodal perception and action. To address these limitations, we propose AeroVLA, a minimalist end-to-end vision-language-action framework. First, we introduce a dual-view perception strategy that reduces visual redundancy while preserving cues for forward navigation and precise grounding. Second, to improve navigation autonomy, we replace step-by-step oracle guidance with fuzzy hints that convey the approximate relative direction of the target. Finally, we unify continuous 3-degree-of-freedom kinematic commands and an intrinsic landing signal in a single control space, allowing the policy to decide when to stop without an external object detector. On TravelUAV, AeroVLA performs well in seen environments and shows strong generalization to unseen maps. We further examine the empirical basis of directional hint design, compare hint granularities and representations in closed loop, and probe policy attention and responses to textual edits. A Q8-quantized policy deployed on a Jetson Orin NX achieves an inference rate of 1.17 Hz, with real-world trials providing preliminary evidence of sim-to-real transfer without real-world fine-tuning.
