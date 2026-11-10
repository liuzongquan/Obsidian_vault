---
title: "Quality-Governed Deep Learning Network for Brain Tumor MRI Segmentation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09998"
tags: ["QGDL-Net", "脑肿瘤分割", "质量门控"]
---

# Quality-Governed Deep Learning Network for Brain Tumor MRI Segmentation

提出质量门控网络QGDL-Net用于FLAIR脑肿瘤分割，BraTS 2021上Dice达0.9747，优于U-Net类基线。

[阅读原文](https://arxiv.org/abs/2611.09998)

## 内容

arXiv:2611.09998v1 Announce Type: cross
Abstract: The segmentation of brain tumors from magnetic resonance imaging (MRI) is an essential step for computer-aided neuro-oncology, treatment planning and follow-up. While effective encoder-decoder representations are achieved by U-Net and Attention U-Net, the skip sections of the network can generate weak-contrast or noisy responses in the case of heterogeneous boundaries of the tumor. In this paper, we introduce a Quality-Governed Deep Learning Network (QGDL-Net) that can be used for binary tumor segmentation from FLAIR MRI slices. The proposed model is able to predict the slice quality based on contrast and SNR statistics and to fine-tune the encoder features prior to decoding by learnable quality gates. We used the 80:20 train-validation split for experiments with BraTS 2021. QGDL-Net achieved a Dice of 0.9747, IoU of 0.9506, precision of 0.9755, recall of 0.9739, F1 of 0.9747 and accuracy of 0.9982, outperforming U-Net and Attention U-Net. The EigenCAM maps and segmentation overlays provide better tumor localization and interpretable activation around the lesion regions.
