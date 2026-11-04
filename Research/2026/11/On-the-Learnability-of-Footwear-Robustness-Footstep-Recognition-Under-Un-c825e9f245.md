---
title: "On the Learnability of Footwear Robustness: Footstep Recognition Under Unseen Conditions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05049"
tags: ["BiStepNet", "足迹识别", "跨鞋型"]
---

# On the Learnability of Footwear Robustness: Footstep Recognition Under Unseen Conditions

提出时空解耦双流网络，实现未注册鞋型下的零样本足迹生物识别。

[阅读原文](https://arxiv.org/abs/2611.05049)

## 内容

arXiv:2611.05049v1 Announce Type: new
Abstract: Footstep patterns, captured using pressure or force-sensitive walkways during natural walking, offer a convenient and passive approach to biometric recognition. However, footwear variability poses a major challenge to practical deployment, as it impacts both the foot-sensor interface and the user's underlying gait mechanics. This study considers the particularly difficult scenario where users enroll under one fixed footwear condition but must later be recognized in arbitrary, unseen footwear. Using the StepUP-P150 dataset, we show that footwear-induced shift, while substantial and heterogeneous across individuals, contains shared structure that can be learned from a training population and transferred, zero-shot, to previously unseen users and footwear styles. We do this using BiStepNet, a novel architecture that decomposes spatial and temporal identity cues into independently trainable streams and outperforms compact 3D spatiotemporal baselines for cross-footwear recognition. We demonstrate that cross-footwear recognition performance scales systematically with the volume and diversity of footwear representation in the training set, with gains transferring to footwear styles not directly observed during training. Moreover, we show that auxiliary gait datasets with only partial modality overlap (incorporated through the architecture's decomposed design) can be leveraged to further improve robustness to unseen footwear conditions.
