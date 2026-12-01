---
title: "LightSEAD: Lightweight SE(3)-Aware Keypoint Detector through Selective Knowledge Distillation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23661"
tags: ["LightSEAD", "关键点检测", "知识蒸馏"]
---

# LightSEAD: Lightweight SE(3)-Aware Keypoint Detector through Selective Knowledge Distillation

提出仅6层卷积、约8.4万参数的轻量SE(3)关键点检测器LightSEAD，在多个数据集保持竞争力并实现高帧率推理。

[阅读原文](https://arxiv.org/abs/2611.23661)

## 内容

arXiv:2611.23661v2 Announce Type: replace
Abstract: The pursuit of improved performance in deep learning has often been accompanied by increasing architectural complexity and computational demands. We explore an alternative direction: achieving more with less through structured supervision. We introduce LightSEAD, a lightweight SE(3)-aware keypoint detector initialised with calibrated Harris pseudo-labels and enriched through viewpoint-aware and appearance-aware supervision and selective knowledge distillation. LightSEAD comprises only six convolutional layers and 84,289 learnable parameters, achieving competitive repeatability across HPatches, KITTI 06 and 4Seasons while demonstrating its downstream applicability to relative pose estimation on MegaDepth-1500. Further optimised for mixed-precision inference, LightSEAD Coarse achieves approximately 909 FPS on an NVIDIA RTX 4090 and 139 FPS on a Jetson Orin Nano Super.
