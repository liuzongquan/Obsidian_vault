---
title: "4Sight: Feed-Forward 4D Reconstruction in the Dark"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04715"
tags: ["4Sight", "低光4D重建", "Clean-Twin蒸馏"]
---

# 4Sight: Feed-Forward 4D Reconstruction in the Dark

4Sight仅训练9.6M参数适配预训练4D重建模型到低光视频，十个基准上跟踪误差降28–45%。

[阅读原文](https://arxiv.org/abs/2612.04715)

## 内容

arXiv:2612.04715v1 Announce Type: new
Abstract: Feed-forward 4D reconstruction remains vulnerable to low light, particularly in 3D tracking. Although enhancement can improve visibility and depth estimation, it does not consistently restore accurate camera poses or 3D trajectories. We therefore introduce 4Sight, a parameter-efficient framework that adapts a pretrained 4D reconstruction model (4RC) to low-light videos while keeping its backbone and prediction heads frozen. With only 9.6M trainable parameters, 4Sight combines a Degradation-Conditioned Encoder (DCE), integrating low-rank updates with degradation-conditioned feature modulation, and Feature Refinement (FR) that refines the features read by the prediction heads. We further propose Clean-Twin Distillation, which transfers feature relations, camera geometry, and 3D motion from a frozen clean-video teacher, alongside ground-truth depth supervision. Across ten benchmarks, 4Sight reduces 4RC's tracking error by 28-45% and pose error by 29%. On real low-light data, it reduces pose error by 39%, while a two-stage enhancement-and-reconstruction pipeline worsens it.
