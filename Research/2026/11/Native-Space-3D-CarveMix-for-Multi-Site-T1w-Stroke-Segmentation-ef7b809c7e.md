---
title: "Native-Space 3D CarveMix for Multi-Site T1w Stroke Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.23882"
tags: ["CarveMix", "卒中分割", "MedNeXt"]
---

# Native-Space 3D CarveMix for Multi-Site T1w Stroke Segmentation

用MedNeXt-L结合实时三维CarveMix增广做多中心T1w卒中病灶分割，五折Dice达0.648。

[阅读原文](https://arxiv.org/abs/2608.23882)

## 内容

arXiv:2608.23882v2 Announce Type: replace-cross
Abstract: Segmenting ischemic stroke lesions on T1-weighted (T1w) MRI acquired across different scanners and protocols without intensity standardization is difficult because lesions are subtle and share intensity characteristics with cerebrospinal fluid. Standard deep learning architectures trained across multiple centers plateau around Dice 0.66, with acute lesions ($\le 7$ days post-stroke) performing substantially worse due to severe sample scarcity. We combine a MedNeXt-L ($k=5$) backbone with on-the-fly 3D CarveMix augmentation that pastes real lesion patches into recipient training patches. By generating synthetic lesion placements dynamically within each fold with subject-level split isolation, the model sees more diverse lesion patterns without requiring pre-generated copies on disk. We evaluate on 1,453 native T1w scans from 55 clinical centers in the ISLES 2026 challenge. MedNeXt-L with CarveMix achieved a mean five-fold cross-validation Dice of 0.648 after 500 epochs. For comparison, the estimated Dice for plain MedNeXt-L at epoch 500 was 0.630, obtained by interpolation from its 1,000-epoch training trajectory.
