---
title: "Training-Free Anonymization of Driving Data with Promptable Segmentation and 3D Human Mesh Recovery"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20412"
tags: ["FM-Anonymize", "驾驶数据脱敏", "SAM 3"]
---

# Training-Free Anonymization of Driving Data with Promptable Segmentation and 3D Human Mesh Recovery

结合可提示分割与3D人体网格恢复的免训练脱敏流程，PP4AV上保护97.8%人脸与95.5%车牌。

[阅读原文](https://arxiv.org/abs/2611.20412)

## 内容

arXiv:2611.20412v1 Announce Type: new
Abstract: Camera recordings for autonomous driving contain faces and license plates that should be anonymized before labeling, sharing, or training. Dedicated detectors can miss small plates and faces behind vehicle glass. We present FM-Anonymize, a training-free anonymization pipeline that combines promptable segmentation, 3D human mesh recovery, and generative replacement. SAM 3 locates people, faces, and vehicles and searches zoomed vehicle crops for plates, occupants, and windows. SAM 3D Body assesses face visibility from head orientation and projects head regions for blurring. Optional diffusion inpainting replaces eligible blurred heads with synthetic faces, guided by estimated pose and keypoints. On PP4AV, the blur pipeline protects 97.8% of faces and 95.5% of plates, the highest privacy recall of all compared methods at their default settings. On our recordings, where the localization thresholds were set, it protects 97.1% of faces and 93.4% of plates, compared with 93.7%/73.0% for UrbanAnonymizer, 42.7%/40.7% for EgoBlur, and 96.6% of faces for deface. Synthetic replacement raises full-body keypoint average precision over blurring from 54.1% to 79.6% on our recordings and from 39.9% to 68.3% on PP4AV. Code and configurations are available on https://github.com/max-a-ai/FM-Anonymize
