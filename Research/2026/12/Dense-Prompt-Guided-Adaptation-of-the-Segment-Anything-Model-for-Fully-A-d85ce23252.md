---
title: "Dense-Prompt-Guided Adaptation of the Segment Anything Model for Fully Automatic Multiple Sclerosis Lesion Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01435"
tags: ["SAM", "多发性硬化", "密集提示"]
---

# Dense-Prompt-Guided Adaptation of the Segment Anything Model for Fully Automatic Multiple Sclerosis Lesion Segmentation

用密集提示分支与轻量适配器改造SAM做全自动多发性硬化病灶分割，MSSEG 2016上平均DSC为71.49%。

[阅读原文](https://arxiv.org/abs/2612.01435)

## 内容

arXiv:2612.01435v1 Announce Type: cross
Abstract: Multiple sclerosis (MS) lesion segmentation in magnetic resonance imaging (MRI) is challenging due to the small size, irregular shape, and low contrast of lesions. Although the Segment Anything Model (SAM) has strong generalization ability in natural image segmentation, its direct use in medical imaging is limited by manual prompt dependence and the domain gap between natural and medical images. We propose a fully automatic dense-prompt-guided framework that adapts SAM to multimodal MRI without full fine-tuning. Fluid-attenuated inversion recovery (FLAIR), T1-weighted, and T2-weighted images are processed by the SAM image encoder and a parallel HarDNet-85-based dense-prompt branch with a lightweight Small Decoder, whose output is fused with the SAM image embedding for automatic mask prediction. Lightweight adapters are incorporated into the image encoder and mask decoder, while a query-conditioned HyPAdapter dynamically generates projection weights from decoder query tokens. A two-stage training strategy progressively activates encoder-side adaptation while keeping the original encoder parameters frozen. On the MSSEG 2016 test set, the proposed framework achieved a mean Dice similarity coefficient (DSC) of 71.49% and a mean intersection over union (mIoU) of 62.12% over lesion-containing slices. Adding the query-conditioned HyPAdapter increased mean DSC by 9.87 percentage points compared with the configuration using dense guidance and standard adapters.
