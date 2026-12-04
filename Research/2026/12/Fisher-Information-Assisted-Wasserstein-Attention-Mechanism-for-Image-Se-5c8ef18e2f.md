---
title: "Fisher Information-Assisted Wasserstein Attention Mechanism for Image Segmentation in Multiclass Fundus Lesion"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05156"
tags: ["Wasserstein注意力", "病灶分割", "Fisher信息"]
---

# Fisher Information-Assisted Wasserstein Attention Mechanism for Image Segmentation in Multiclass Fundus Lesion

提出Fisher信息辅助的Wasserstein注意力机制，嵌入U-Net提升眼底多类病灶分割性能且不增加可训练参数。

[阅读原文](https://arxiv.org/abs/2612.05156)

## 内容

arXiv:2612.05156v1 Announce Type: cross
Abstract: The computer-aided diagnosis framework for the early identification of diabetic retinopathy is reliant on robust automatic lesion segmentation for the accurate delineation of lesion boundaries. To address this challenging segmentation task in fundus images, we propose a novel attention mechanism that aims to enhance the dissimilarity between salient and background feature distributions in the convolutional feature space. Our approach establishes the connection between the optimal separability characteristics of Fisher information and the salient feature space associated with the complex lesions in fundus images. The finding of an optimum threshold parameter signifies that the discriminative feature locations are most accurately identifiable by maximizing the cumulative Fisher information of the salient and background feature spaces. The Wasserstein distance facilitates the derivation of a closed-form expression for attention weights by measuring the separability of intrinsic salient and background feature distributions. The symmetrical combination of the attention weights increases the Wasserstein distance by displacing the intrinsic feature distributions in opposite directions, thereby highlighting the important features while suppressing the irrelevant background information. The proposed Fisher information-assisted Wasserstein attention mechanism is seamlessly integrated into the U-Net backbone, leading to the improved segmentation performance without increasing the deep network's trainable parameters. The proposed attention network's superiority over the existing state-of-the-art methods for multiclass lesion segmentation has been demonstrated by extensive experimental evaluations on the benchmark E-Ophtha and IDRiD fundus image datasets, by using the common evaluation metrics AUC, mAUC, Dice score and IoU.
