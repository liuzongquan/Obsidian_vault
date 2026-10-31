---
title: "Domain-Specific Self-Supervised Representation Learning for Retinal Fundus Classification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.26686"
tags: ["视网膜SSL", "SimSiam", "CLAHE"]
---

# Domain-Specific Self-Supervised Representation Learning for Retinal Fundus Classification

控制实验比较SimSiam与SimCLR在视网膜眼底分类中的表现，发现专用增强收益不一致。

[阅读原文](https://arxiv.org/abs/2608.26686)

## 内容

arXiv:2608.26686v2 Announce Type: replace
Abstract: Annotated medical images remain scarce and costly to obtain, which motivates self-supervised learning (SSL). We present a controlled empirical study of two SSL frameworks, SimSiam and SimCLR, for retinal fundus classification, asking whether retina-specific augmentations (Graham's local-mean subtraction and CLAHE) improve representations beyond standard augmentation and grayscale conversion. ResNet-18 backbones are pretrained on 48K unlabeled fundus images and evaluated by linear probing and fine-tuning on EDID (multi-disease) and RetinaMNIST (DR grading). On EDID, grayscale conversion accounts for most of SimSiam's linear-probe gain, and Graham or CLAHE add little on top of it. After fine-tuning, SimSiam with Graham+Gray exceeds an ImageNet-supervised baseline on RetinaMNIST (+3.0 accuracy points) but only matches it on EDID. Retina-specific augmentation therefore helps inconsistently and should be validated per SSL method and task.
