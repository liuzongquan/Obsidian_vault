---
title: "GUIDE: Guided Unbiased Image Diffusion for Endoscopy"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35317"
tags: ["GUIDE", "内窥镜", "扩散增强"]
---

# GUIDE: Guided Unbiased Image Diffusion for Endoscopy

提出GUIDE，用类别条件扩散与不确定性引导增强内窥镜数据，准确率最高提升9.8%。

[阅读原文](https://arxiv.org/abs/2611.35317)

## 内容

arXiv:2611.35317v1 Announce Type: cross
Abstract: Deep learning has shown strong promise in gastrointestinal (GI) imaging, but progress is often limited by scarce and imbalanced datasets, leading to poor generalization and potential diagnostic errors. To address these challenges, we propose GUIDE: Guided Unbiased Image Diffusion for Endoscopy, a targeted data augmentation framework that combines uncertainty-based sample selection with class- and image-conditioned diffusion-based generation to improve downstream classification using only sparse class labels. GUIDE is built on a class-conditioned latent diffusion model with class conditioning and a guided sampling strategy that injects a reference image at a tunable denoising extent to control the fidelity-diversity trade-off. An uncertainty-guided augmentation strategy identifies training samples where a baseline classifier is most uncertain, and generates multiple synthetic variations of these hard examples. We validate GUIDE on two datasets across complementary modalities: a public RGB colonoscopy dataset of colorectal polyps and a vision-tactile dataset of gastric cancer lesion phantoms. Three classifier architectures were evaluated under low-data regimes. Across both domains, GUIDE achieves high generative quality, preserves clinically relevant structures under limited data, and provides controllable diversity for augmentation. Uncertainty-guided augmentation yielded statistically significant improvements (p < 0.05) across multiple architectures, with gains of up to 9.8% in accuracy and 0.086 in F1-score, consistently outperforming real-only training, non-generative augmentation, and class-only guided synthetic data augmentation. GUIDE thus establishes a data-efficient and broadly applicable framework for generating diagnostically useful synthetic images, mitigating class imbalance and hard-example scarcity, and enhancing generalization in GI imaging.
