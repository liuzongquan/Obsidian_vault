---
title: "MindEye2: Shared-Subject Models Enable fMRI-To-Image With 1 Hour of Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2403.11207"
tags: ["MindEye2", "fMRI", "图像重建"]
---

# MindEye2: Shared-Subject Models Enable fMRI-To-Image With 1 Hour of Data

通过跨被试共享潜空间与SDXL微调，仅用1小时fMRI训练数据即实现高质量的脑活动到图像重建。

[阅读原文](https://arxiv.org/abs/2403.11207)

## 内容

arXiv:2403.11207v3 Announce Type: replace-cross
Abstract: Reconstructions of visual perception from brain activity have improved tremendously, but the practical utility of such methods has been limited. This is because such models are trained independently per subject where each subject requires dozens of hours of expensive fMRI training data to attain high-quality results. The present work showcases high-quality reconstructions using only 1 hour of fMRI training data. We pretrain our model across 7 subjects and then fine-tune on minimal data from a new subject. Our novel functional alignment procedure linearly maps all brain data to a shared-subject latent space, followed by a shared non-linear mapping to CLIP image space. We then map from CLIP space to pixel space by fine-tuning Stable Diffusion XL to accept CLIP latents as inputs instead of text. This approach improves out-of-subject generalization with limited training data and also attains state-of-the-art image retrieval and reconstruction metrics compared to single-subject approaches. MindEye2 demonstrates how accurate reconstructions of perception are possible from a single visit to the MRI facility. All code is available on GitHub.
