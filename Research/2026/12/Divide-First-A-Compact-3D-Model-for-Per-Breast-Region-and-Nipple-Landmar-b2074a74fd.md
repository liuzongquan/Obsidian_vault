---
title: "Divide First: A Compact 3D Model for Per-Breast Region and Nipple Landmark Segmentation in Breast DCE-MRI"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37468"
tags: ["乳腺MRI", "乳头分割", "轻量模型"]
---

# Divide First: A Compact 3D Model for Per-Breast Region and Nipple Landmark Segmentation in Breast DCE-MRI

提出分侧处理的紧凑3D模型联合分割乳腺区域与乳头，灵敏度96.1%并开源模型与推理代码。

[阅读原文](https://arxiv.org/abs/2611.37468)

## 内容

arXiv:2611.37468v2 Announce Type: replace
Abstract: Together with breast-region segmentation, nipple po- sition is essential for any breast MRI AI product. We present a model and inference code for joint breast- region and nipple segmentation in DCE-MRI. We trained deep learning models on a nipple-labelled MRI dataset derived from the BreastDivider dataset and compared them under two different setups: bilateral and per-breast. The divide-first strategy processes each breast separately and restores laterality geometri- cally. The compact per-breast model achieves a sensi- tivity of 96.1% with 0.104 false-positive nipple com- ponents per bilateral volume (FP). We release the model, inference code and BreastDivider nipple pre- diction masks to support reuse in breast MRI analy- sis. This release represents an initial effort to make AI models for potential production workflows easier to reproduce and accessible to the wider community. Evaluation on 65 unseen sagittal cases is presented in Appendix A.
