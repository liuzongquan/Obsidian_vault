---
title: "Manekko: Training Small but Foundational 3D Medical Models by Mimicking Natural Vision Model Features"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37538"
tags: ["Manekko", "3D医学模型", "自然图像特征"]
---

# Manekko: Training Small but Foundational 3D Medical Models by Mimicking Natural Vision Model Features

提出Manekko，以自然图像模型特征为回归目标，训练更小参数量的3D医学基础模型。

[阅读原文](https://arxiv.org/abs/2611.37538)

## 内容

arXiv:2611.37538v1 Announce Type: new
Abstract: Self-supervised learning (SSL) for 3D medical imaging typically learns representations directly from unlabelled volumes. We study whether features from pretrained 2D natural-image models provide effective targets to train 3D medical vision foundation models. Our method, Manekko, extracts features from axial, coronal, and sagittal slices, normalizes them using foreground statistics, and trains a 3D encoder to regress to the resulting patch and affinity statistics. We pretrain separate models on brain MRI and multi-anatomy CT and evaluate over various anatomies, modalities and tasks. Across 15 segmentation datasets, Manekko achieves matches or exceeds in mean DSC among the evaluated encoders, both frozen and after full fine-tuning, with approximately 8x fewer encoder parameters and 18x fewer medical pretraining volumes compared to larger encoders. Additional frozen classification, regression, and retrieval evaluations demonstrate the utility of Manekko's global representations. We find that across seven reference models to regress from, in-context scene understanding on natural images strongly correlates with frozen segmentation evaluation providing a recipe to choose a reference model pre-hoc. These results support natural-image features as effective targets for training 3D medical foundation models.
