---
title: "ViT-Up: Faithful Feature Upsampling for Vision Transformers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.14024"
tags: ["ViT-Up", "特征上采样", "DINOv3"]
---

# ViT-Up: Faithful Feature Upsampling for Vision Transformers

提出无外部图像引导的隐式特征上采样ViT-Up，Cityscapes mIoU较基线提升3.08。

[阅读原文](https://arxiv.org/abs/2606.14024)

## 内容

arXiv:2606.14024v2 Announce Type: replace
Abstract: Vision Transformers (ViTs) have become a dominant architecture for visual representation learning, providing exceptionally strong and broadly reusable backbone features. However, ViTs are commonly operated on relatively small patch-token grids due to the quadratic cost of global self-attention, which creates a persistent bottleneck for dense prediction tasks such as semantic segmentation and depth estimation. This has motivated the development of task-agnostic feature upsamplers. While recent state-of-the-art methods produce visually sharp dense representations, their reliance on shallow image encoders for guided upsampling can introduce feature leakage, fragmentation, and blur. We introduce ViT-Up, an implicit feature upsampling framework that replaces external image guidance with layer-wise query construction from intermediate ViT hidden states. This enables feature prediction at arbitrary continuous image coordinates while preserving alignment with the backbone feature space. Training combines multi-scale feature supervision in Stage 1 with offset-guided self-distillation in Stage 2 for increased sharpness and detail. Experiments demonstrate that ViT-Up consistently outperforms state-of-the-art image-guided upsamplers in dense linear probing and semantic correspondence. On DINOv3-S+, the Stage 2 model improves over the strongest evaluated baselines by +3.08 mIoU on Cityscapes and +5.12 PCK@0.10 points on SPair-71k. With the larger DINOv3-B backbone, these gains increase to +3.47 mIoU and +8.79 PCK@0.10 points, demonstrating that ViT-Up scales favorably with backbone capacity.
