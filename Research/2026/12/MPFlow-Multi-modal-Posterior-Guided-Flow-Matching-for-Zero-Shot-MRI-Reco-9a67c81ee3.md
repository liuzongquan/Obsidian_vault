---
title: "MPFlow: Multi-modal Posterior-Guided Flow Matching for Zero-Shot MRI Reconstruction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.03710"
tags: ["MPFlow", "MRI重建", "多模态先验"]
---

# MPFlow: Multi-modal Posterior-Guided Flow Matching for Zero-Shot MRI Reconstruction

提出MPFlow，用跨模态先验引导零样本MRI重建，采样步数降至20%并减少肿瘤幻觉。

[阅读原文](https://arxiv.org/abs/2603.03710)

## 内容

arXiv:2603.03710v5 Announce Type: replace-cross
Abstract: Zero-shot MRI reconstruction relies on generative priors, but single-modality unconditional priors produce hallucinations under severe ill-posedness. In many clinical workflows, complementary MRI acquisitions (e.g. high-quality structural scans) are routinely available, yet existing reconstruction methods lack mechanisms to leverage this additional information. We propose MPFlow, a zero-shot multi-modal reconstruction framework built on rectified flow that incorporates auxiliary MRI modalities at inference time without retraining the generative prior to improve anatomical fidelity. Cross-modal guidance is enabled by our proposed self-supervised pretraining strategy, Patch-level Multi-modal MR Image Pretraining (PAMRI), which learns shared representations across modalities. Sampling is jointly guided by data consistency and cross-modal feature alignment using pre-trained PAMRI, systematically suppressing intrinsic and extrinsic hallucinations. Extensive experiments on HCP and BraTS show that MPFlow matches diffusion baselines on image quality using only 20% of sampling steps while reducing tumor hallucinations by more than 15% (segmentation dice score). This demonstrates that cross-modal guidance enables more reliable and efficient zero-shot MRI reconstruction.
