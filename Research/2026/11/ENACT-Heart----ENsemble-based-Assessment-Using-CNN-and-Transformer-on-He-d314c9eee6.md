---
title: "ENACT-Heart -- ENsemble-based Assessment Using CNN and Transformer on Heart Sounds"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2502.16914"
tags: ["ENACT-Heart", "心音分类", "ViT+CNN"]
---

# ENACT-Heart -- ENsemble-based Assessment Using CNN and Transformer on Heart Sounds

提出ENACT-Heart双分支心音分类模型，ViT与CNN集成在PASCAL数据集达97.52%准确率。

[阅读原文](https://arxiv.org/abs/2502.16914)

## 内容

arXiv:2502.16914v2 Announce Type: replace-cross
Abstract: ENACT-Heart is a two-branch ensemble for heart-sound classification. A Vision Transformer (ViT) processes spectrogram images, while a convolutional neural network (CNN) processes visualizations of waveforms and spectral centroids derived from the same recordings. The branch predictions are combined by a weighted average with fixed, input-independent weights. On the PASCAL heart-sound dataset, the ensemble achieved an accuracy of 97.52%, compared with 93.88% for the ViT and 95.45% for the CNN. The ensemble achieved a macro-F1 of 0.94 and recall of 0.74 for extra heart sounds. On this dataset, late fusion improved accuracy and macro-F1 relative to both individual branches.
