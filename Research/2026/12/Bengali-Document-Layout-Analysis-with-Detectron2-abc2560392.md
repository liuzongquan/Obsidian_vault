---
title: "Bengali Document Layout Analysis with Detectron2"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2308.13769"
tags: ["孟加拉语文档版面", "Mask R-CNN", "BaDLAD"]
---

# Bengali Document Layout Analysis with Detectron2

在BaDLAD上训练Detectron2 Mask R-CNN比较三种骨干与两种初始化，ResNet-101配ImageNet初始化在测试集与隐藏集取得最高Dice 0.89191与0.89283。

[阅读原文](https://arxiv.org/abs/2308.13769)

## 内容

arXiv:2308.13769v2 Announce Type: replace
Abstract: Document layout analysis (DLA) splits a page into regions such as paragraphs, text boxes, images and tables before optical character recognition is applied. For Bengali, the BaDLAD dataset now makes it possible to train and compare DLA models at scale. In this work we train Mask R-CNN models in Detectron2 on BaDLAD using three backbones (ResNet-50, ResNet-101 and ResNeXt-101 32x8d, each with a feature pyramid network) and two initializations: an ImageNet-pretrained backbone, and a full model pretrained on the English PubLayNet dataset. All six models were scored with the Dice coefficient on the DL Sprint 2.0 test set (about 3,900 images) and hidden test set (about 9,100 images). ResNet-101 with ImageNet initialization obtained the highest Dice on both sets, 0.89191 and 0.89283. The five models with both scores were ranked in the same order on the two sets. PubLayNet initialization gave higher Dice for ResNet-50 and ResNeXt-101, where both initializations were trained for a similar number of iterations. For ResNet-101 the two runs had different training lengths, so the effect of initialization could not be separated. On one NVIDIA P100 GPU, the ResNet-101 pipeline processed 4.67 images per second including post-processing.
