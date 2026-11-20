---
title: "Driver Gaze Target Identification via Gaze Estimation and Structured Driving Scene Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25771"
tags: ["驾驶员注视目标", "FiLM", "LBW"]
---

# Driver Gaze Target Identification via Gaze Estimation and Structured Driving Scene Understanding

提出模块化框架从车内图像与前方路景识别注视目标，实验室Top-1达96.27%。

[阅读原文](https://arxiv.org/abs/2611.25771)

## 内容

arXiv:2611.25771v1 Announce Type: new
Abstract: Identifying a driver's gaze target provides object-level information for visual attention monitoring in intelligent vehicles. Gaze-zone classification and continuous attention localization provide limited information about the identity of the attended scene target. This paper proposes a modular framework that identifies object- or region-level gaze targets from synchronized in-cabin driver images and forward-view road images. The framework comprises four components: MFGaze, which combines a Vision Transformer pretrained with a masked autoencoder (MAE) and head-pose conditioning through feature-wise linear modulation (FiLM); panoptic scene understanding, which constructs a structured candidate set; polynomial ridge regression, which maps gaze features to 2D scene-image coordinates through individualized calibration; and entropy-driven target inference, which adaptively fuses boundary-distance geometry with class-level semantic priors. Experiments evaluate the framework using three public gaze datasets, a laboratory test using Cityscapes road scenes and self-collected gaze data, and the Look Both Ways (LBW) dataset. The complete framework achieves an overall Top-1 gaze target identification accuracy of 96.27% in the laboratory experiment. After sequence-specific calibration, it achieves Top-1 accuracies of 79.92% for task-relevant objects and 85.58% for the road class on LBW. MFGaze achieves the lowest mean angular errors among the compared methods, with 4.06$^\circ$, 4.23$^\circ$, and 10.52$^\circ$ on MPIIFaceGaze, ETH-XGaze, and Gaze360, respectively, and demonstrates strong cross-dataset generalization. Sensitivity analyses show stable performance under hyperparameter perturbations. These results support the framework as a source of object-level gaze information for driver monitoring.
