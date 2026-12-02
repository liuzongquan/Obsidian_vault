---
title: "AA-OCTSeg: An Anatomy-Aware Framework for Cross-Device Optical Coherence Tomography Segmentation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40119"
tags: ["OCT分割", "跨设备", "半监督"]
---

# AA-OCTSeg: An Anatomy-Aware Framework for Cross-Device Optical Coherence Tomography Segmentation

开源AA-OCTSeg框架，在MICCAI 2026跨设备OCT分割挑战赛隐藏测试集排名第一。

[阅读原文](https://arxiv.org/abs/2611.40119)

## 内容

arXiv:2611.40119v2 Announce Type: replace-cross
Abstract: Retinal layer segmentation in optical coherence tomography (OCT) is essential for quantitative assessment of ocular anatomy and disease but remains challenging across imaging devices and complex retinal anatomies. We developed AA-OCTSeg (Anatomy-Aware OCT Segmentation), an open-source framework for cross-device 2D OCT segmentation. AA-OCTSeg incorporates anatomy-aware augmentations to model variations in retinal morphology and anatomy-aware perturbations to simulate local signal degradation. A semi-supervised cross-teaching strategy enables a SAM-based network and a U-Net to learn from labeled and unlabeled OCT scans from the AI-READI, JHU HC-MS, Duke DME, and OCT5k datasets. At inference, predictions are fused and refined using Viterbi decoding to enforce anatomical ordering of retinal layers. AA-OCTSeg ranked first in the MICCAI 2026 Domain Adaptation for OCT Segmentation Challenge, achieving a score of 0.8068 on the hidden test set. On an external Duke AMD dataset from an unseen Bioptigen device, AA-OCTSeg achieved the lowest mean absolute error of 2.49 pixels among the evaluated methods and a Dice score of 84.0%. Ablation studies demonstrated that anatomy-aware augmentation and anatomical post-processing improved segmentation robustness. Cross-device OCT segmentation is particularly challenging around complex anatomical and pathological structures, including the fovea, optic disc, and retinal lesions. Incorporating anatomical priors throughout augmentation, semi-supervised learning, and post-processing improves segmentation robustness across devices and scan types while reducing reliance on manual annotations. AA-OCTSeg provides an openly available framework and trained models for retinal layer segmentation across OCT devices, supporting research and clinical applications that rely on quantitative retinal measurements.
