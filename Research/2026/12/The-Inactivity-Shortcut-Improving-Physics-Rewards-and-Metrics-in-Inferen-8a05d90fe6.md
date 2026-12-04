---
title: "The Inactivity Shortcut: Improving Physics Rewards and Metrics in Inference-Time Scaling for Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04640"
tags: ["静止捷径", "物理奖励", "PhysicsIQ*"]
---

# The Inactivity Shortcut: Improving Physics Rewards and Metrics in Inference-Time Scaling for Video Generation

揭示视频生成best-of-N物理奖励存在静止捷径，提出PhysicsIQ*与Motion-Texture Reward修正。

[阅读原文](https://arxiv.org/abs/2612.04640)

## 内容

arXiv:2612.04640v1 Announce Type: new
Abstract: Best-of-N selection with a physical-plausibility reward is a common inference-time scaling strategy for video generation: a pretrained generator samples candidate videos, and a reward model keeps the most plausible one. We show that this pipeline is vulnerable to an inactivity shortcut: videos with less motion can score higher without being more physically plausible, a bias that affects both the reward that selects videos and the metric that evaluates them. First, PhysicsIQ's spatiotemporal IoU gives full credit when both generated and reference frames lack detected motion, explaining most of the score increase under WMReward selection in our diagnostic experiment. We introduce PhysicsIQ\*, which removes this credit, updates reference normalization, and agrees more closely with blinded human judgments. Second, WMReward, based on V-JEPA 2 prediction error, favors blurred estimates and completed videos with less detected motion. We propose the Motion-Texture Reward (MTR), a training-free rule that screens candidates for motion and texture before ranking them with WMReward. The inference-time scaling experiment results show MTR achieves the highest PhysicsIQ\* scores compared with the baseline methods for three tested generators. We further demonstrate its generalizability through direct transfer from PhysicsIQ to VideoPhy without hyperparameter retuning, improving semantic adherence over WMReward on two text-to-video generators. These findings motivate joint audits of selection rewards and evaluation metrics when assessing physical improvements.
