---
title: "A Self-Supervised Framework for Automated Mouse Brain Extraction in Data-Constrained MRI Studies"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04663"
tags: ["自监督预训练", "小鼠脑提取", "MRI"]
---

# A Self-Supervised Framework for Automated Mouse Brain Extraction in Data-Constrained MRI Studies

在小鼠脑MRI上用掩码图像建模预训练编码器再微调，Dice从0.80提升到0.88，边界更清晰。

[阅读原文](https://arxiv.org/abs/2612.04663)

## 内容

arXiv:2612.04663v1 Announce Type: cross
Abstract: The objective of this study is to develop an efficient framework for 2D mouse brain extraction in MRI using self-supervised learning (SSL) on unlabeled datasets. We hypothesize that SSL enables the model to learn meaningful anatomical representations that significantly improve brain extraction performance when limited labeled data are available. We used an in-house mouse brain dataset consisting of 21 subjects with varying numbers of 2D slices per subject. We compare a standard UNet architecture trained from scratch with a two-stage UNet-style SSL framework wherein in the first stage, the encoder was pretrained using masked image modeling (MIM) on the unlabeled training images divided into patches with random masking, and then the pretrained encoder was fine-tuned for supervised segmentation using the same training settings as the baseline UNet. Performance was evaluated using L1 loss for reconstruction during the first stage and the Dice similarity coefficient (DSC) for the precision of brain extraction. We evaluated multiple combinations of patch sizes (8, 16, 32) and masking ratios (0.4 to 0.9) during the SSL pretraining stage. A patch size of 32x32 with a masking ratio of 0.5 achieved the lowest reconstruction error, which is the most effective learning of image representations. Compared with a baseline UNet trained from scratch under the same labeling budget, the model trained after SSL-pre-training improves the DSC from 0.80 to 0.88 and yields qualitatively sharper boundary delineation and improved robustness. The experimental results suggest that SSL pretraining can improve 2D mouse brain segmentation in data-constrained environments.
