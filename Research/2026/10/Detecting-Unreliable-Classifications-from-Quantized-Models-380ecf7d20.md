---
title: "Detecting Unreliable Classifications from Quantized Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18575"
tags: ["量化模型", "无标签检测", "输出一致性"]
---

# Detecting Unreliable Classifications from Quantized Models

提出无标签方法，比较FP32与INT8模型输出相似度以识别不可靠分类预测。

[阅读原文](https://arxiv.org/abs/2610.18575)

## 内容

arXiv:2610.18575v1 Announce Type: new
Abstract: Post-training INT8 quantization is typically validated by checking accuracy retention, which requires ground-truth labels often unavailable in low-resource clinical settings. We show a label-free alternative: comparing a model's own output before and after quantization. We compute cosine similarity between the FP32 and INT8 models' output probability vectors for each prediction, which requires only a single forward pass. This output-agreement similarity separates lower-accuracy predictions across four evaluated architectures (ResNet-50, VGG-16-BN, Wide ResNet-50, and ViT-B/16) under fixed-percentile splits, outperforming a confidence-only baseline for all four. These results show that quantized models can be compared to their baselines to assess their drift and determine whether they are well suited for clinical deployment.
