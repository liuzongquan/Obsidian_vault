---
title: "Seeing the Small: Deformable Duality Mamba for Retinal Lesion Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 67
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13514"
tags: ["D²Mamba", "视网膜病变", "可变形扫描"]
---

# Seeing the Small: Deformable Duality Mamba for Retinal Lesion Segmentation

提出D²Mamba结合状态空间对偶与可变形扫描，DDR上mIoU 33.87%，微动脉瘤Dice提升10.06个百分点。

[阅读原文](https://arxiv.org/abs/2611.13514)

## 内容

arXiv:2611.13514v1 Announce Type: new
Abstract: Diabetic retinopathy (DR) lesions vary widely in shape, and microaneurysms (MAs) span only a few pixels. We hypothesize that modeling the spatial organization of lesion regions, with global context and shape-adaptive scanning, improves the segmentation of such small and irregular lesions. To test this, we propose D$^2$Mamba, which couples non-causal state space duality with deformable Mamba scanning. We evaluate it with five-fold cross-validation on the DDR dataset, comparing against representative segmentation baselines under an identical training protocol, and conduct ablations on each component. D$^2$Mamba achieved the best overall performance, with 33.87% mIoU, 2.99 percentage points above the strongest baseline. The largest gain appeared on MAs, the smallest and most easily missed lesions, where Dice improved by 10.06 percentage points. These results confirm our hypothesis that spatially adaptive state space modeling benefits tiny-lesion segmentation. Code and pretrained weights are available at https://github.com/PUREPANEL1/D2Mamba.
