---
title: "BEVVoting: Multi-View Voting for Weakly Supervised 3D Pedestrian Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01752"
tags: ["BEVVoting", "弱监督", "3D行人检测"]
---

# BEVVoting: Multi-View Voting for Weakly Supervised 3D Pedestrian Detection

提出BEVVoting，用自动生成的2D检测替代BEV标注训练多视角3D行人检测，WILDTRACK达84.8% MODA。

[阅读原文](https://arxiv.org/abs/2612.01752)

## 内容

arXiv:2612.01752v1 Announce Type: new
Abstract: Multi-view pedestrian detection (MV-MOD) combines observations from multiple cameras to localize pedestrians in 3D, especially crowded scenes, where occlusions often limit single-view detection. Most existing methods rely on manually annotated pedestrian positions in the bird's-eye view (BEV) for training. Obtaining these annotations is labor-intensive and time-consuming, while large amounts of multi-camera video are available without labels. In this work, we introduce BEVVoting a novel framework for training MV-MOD networks using automatically generated 2D pedestrian detections instead of BEV annotations. We represent pedestrians as 3D cylinders and project the predicted volumes into the camera images, where they are compared with 2D detections. A visibility-aware geometric matching procedure then associates these projections with the 2D detections across cameras, accounting for occlusions and detections missing in individual views. The resulting training objective can be applied to existing MV-MOD architectures, both for training without BEV annotations and for pretraining on unlabeled multi-camera video. Without requiring any BEV annotations, our method achieves state-of-the-art for weakly supervised and self-supervised methods on both WILDTRACK and MultiviewX, reaching 84.8% and 81.6% MODA, respectively. Furthermore, fine-tuning the pretrained model using only 10% of the available BEV annotations achieves 89.8% MODA, approaching the 91.0% obtained when training from scratch on the fully annotated dataset. These results highlight the effectiveness of our approach in reducing annotation requirements while achieving performance close to fully supervised training.
