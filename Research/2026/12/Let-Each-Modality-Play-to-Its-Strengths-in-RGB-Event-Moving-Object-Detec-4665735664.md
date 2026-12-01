---
title: "Let Each Modality Play to Its Strengths in RGB-Event Moving Object Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.01302"
tags: ["AERODet", "RGB-Event", "目标检测"]
---

# Let Each Modality Play to Its Strengths in RGB-Event Moving Object Detection

提出非对称RGB-Event检测Transformer AERODet，分别优化定位与分类融合策略，在FRED上AP50提升7.7点。

[阅读原文](https://arxiv.org/abs/2608.01302)

## 内容

arXiv:2608.01302v2 Announce Type: replace
Abstract: State-of-the-art RGB-Event detectors improve the detection of fast-moving objects by combining complementary RGB and Event features, yet they typically fuse the two modalities into a unified representation for both localization and classification. We propose an Asymmetric Event-RGB Object Detection Transformer (AERODet), which allows localization and classification to adopt different fusion strategies. For localization, we design Supervised Unimodal Response Exploitation (SURE), which independently supervises each modality branch and exploits their responses to calibrate multimodal fusion weights. For classification, we introduce Disentangled Semantic and Objectness Calibration (DSOC), which decouples classification from localization, injects joint RGB-Event semantic features for category prediction, and further exploits the Event RoI responses of SURE to calibrate objectness. The combination of these two components enables each modality to fully play to its strengths. Experiments on FRED and NeRDD demonstrate that AERODet achieves state-of-the-art performance, surpassing the strongest RGB-Event baselines on FRED by 7.7 AP50 points and 4.6 mAP points.
