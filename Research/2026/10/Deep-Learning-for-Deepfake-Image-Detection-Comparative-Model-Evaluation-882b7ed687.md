---
title: "Deep Learning for Deepfake Image Detection: Comparative Model Evaluation and Gradient-Based Visual Attribution"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 64
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22676"
tags: ["深度伪造检测", "Grad-CAM", "MobileNetV2"]
---

# Deep Learning for Deepfake Image Detection: Comparative Model Evaluation and Gradient-Based Visual Attribution

比较从零训练CNN与两阶段迁移的MobileNetV2在14万张人脸上的深度伪造检测，后者验证准确率95.90%，并用Grad-CAM做可视化。

[阅读原文](https://arxiv.org/abs/2610.22676)

## 内容

arXiv:2610.22676v1 Announce Type: new
Abstract: Synthetic facial imagery has made the distinction between authentic and generated content increasingly important for digital forensics and online trust. This study examines an explainable deep-learning workflow for image-level deepfake detection using two contrasting classification strategies: a compact convolutional model trained from scratch and an ImageNet-pretrained MobileNetV2 model adapted through two-stage transfer learning. Experiments were conducted with the balanced 140k Real and Fake Faces dataset, comprising 140,000 facial images. Under the recorded validation protocol, the augmented from-scratch model reached 84.15% accuracy (loss 0.3625), compared with 95.90% accuracy (loss 0.1074) for the fine-tuned pretrained model. Gradient-weighted class activation mapping (Grad-CAM) was used to visualize image regions associated with predictions, and a Flask-based prototype was developed for side-by-side inspection. These observations support the practical value of pretrained visual representations in the studied setting while underscoring the need to interpret validation performance alongside dataset provenance, explanation limitations, and evaluation scope. The reported results are validation results, not held-out test estimates.
