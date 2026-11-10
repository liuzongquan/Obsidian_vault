---
title: "A Privacy-Aware Deep Learning Benchmark for Facial Emotion Recognition"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10097"
tags: ["面部表情识别", "几何特征", "隐私保护"]
---

# A Privacy-Aware Deep Learning Benchmark for Facial Emotion Recognition

用478关键点与52个blendshape替代原始图像做表情识别，参数量少12至124倍且跨被试表现更优。

[阅读原文](https://arxiv.org/abs/2611.10097)

## 内容

arXiv:2611.10097v1 Announce Type: cross
Abstract: Facial Expression Recognition (FER) traditionally relies on raw RGB images, introducing privacy risks, sensitivity to illumination variations, and susceptibility to identity-confounding visual shortcuts. As an alternative, this work proposes a lightweight, privacy-aware pipeline using exclusively geometric representations-facial landmarks (478 points) and blendshapes (52 coefficients, ARKit standard)-eliminating persistent raw video storage. Six neural architectures trained from scratch on fused CREMA-D and RAVDESS datasets were benchmarked against an ImageNet-pretrained ResNet50 baseline under a 5-fold subject-independent cross-validation protocol. Geometric models consistently outperformed the pixel baseline on unseen subjects with 12-124 times fewer parameters, while demonstrating superior robustness on subtle emotional expressions such as sadness. Ablation studies reveal that blendshapes capture the primary discriminative signal, while landmarks provide essential complementary spatial topology. These results demonstrate that compact geometric representations preserve affective semantics, eliminate downstream transfer learning dependency on visual backbones, and enable efficient, privacy-aware emotion recognition.
