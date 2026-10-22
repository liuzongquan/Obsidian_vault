---
title: "SAM-DCE: Decoupled Context Enhancement for Prompt-Free Medical Image Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2509.16886"
tags: ["SAM-DCE", "免提示分割", "医学分割"]
---

# SAM-DCE: Decoupled Context Enhancement for Prompt-Free Medical Image Segmentation

提出SAM-DCE解耦上下文增强框架，用空间表征补偿与语义token校准实现免提示医学分割，Synapse平均Dice 83.86%。

[阅读原文](https://arxiv.org/abs/2509.16886)

## 内容

arXiv:2509.16886v3 Announce Type: replace
Abstract: The Segment Anything Model (SAM) is a promising foundation model for medical image segmentation, but its prompt-driven design is not directly suitable for fully automatic multi-class anatomical segmentation. Without manual point, box, or mask prompts, SAM faces a dual over-smoothing problem: deep image features may lose fine local structural evidence, while mask tokens may become semantically ambiguous. We propose SAM-DCE, a decoupled context enhancement framework for prompt-free medical image segmentation. SAM-DCE introduces Spatial Representation Compensation (SRC) to recover anatomical evidence from intermediate ViT features and Semantic Token Calibration (STC) to improve the category consistency of foreground mask tokens. Rather than replacing the pretrained decoder or fusing output masks, SAM-DCE refines the spatial and semantic representations before recombining them through SAM's original token-to-mask mechanism. On the Synapse multi-organ CT segmentation dataset, SAM-DCE achieved a mean Dice score of 83.86\% and an HD95 of 16.04 mm, outperforming the representative CNN-, Transformer-, and SAM-based baselines evaluated here. Ablation experiments further showed that SRC and STC provide complementary improvements, supporting the proposed spatial--semantic factorization for prompt-free SAM adaptation.
