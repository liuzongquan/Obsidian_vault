---
title: "Towards Anatomically Plausible Human Image Generation via Synthetic Localized Preferences"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.25759"
tags: ["ASAP", "解剖对齐", "DPO"]
---

# Towards Anatomically Plausible Human Image Generation via Synthetic Localized Preferences

提出ASAP用合成局部解剖偏好对与局部化DPO提升人体图像解剖合理性。

[阅读原文](https://arxiv.org/abs/2605.25759)

## 内容

arXiv:2605.25759v2 Announce Type: replace
Abstract: Large-scale text-to-image foundation models have achieved remarkable visual realism, yet generating human images with correct anatomical structures remains challenging. Existing approaches enforce anatomical constraints through part-specific modules or localized loss weighting during supervised fine-tuning on high-quality human photos, but such datasets are limited and often provide ambiguous optimization signals due to confounding factors such as lighting, pose, and background. Preference-based alignment offers an alternative, but standard Direct Preference Optimization (DPO) treats all pixels equally and therefore fails to exploit the localized nature of anatomical artifacts. To address this, we propose the framework of Alignment via Synthetic Anatomical Preference (ASAP), which constructs controlled preference pairs through a localized degradation mechanism applied to high-fidelity human images. This mechanism performs a controlled experiment on images by introducing explicit anatomical errors in targeted regions while preserving the remaining content. With this mechanism, we create the Human Anatomical Preference (HAP) dataset with over 10K curated pairs for effective anatomical alignment of text-to-image human image generative models. To better leverage the locality of these controlled preference pairs, we introduce a localized and margin-bounded variant of DPO that prioritizes optimization in targeted anatomical regions while enforcing a finite preference margin to prevent over-optimization and preserve global semantics. We further introduce HAF-Bench, a benchmark for systematic evaluation of anatomical fidelity. Extensive experiments demonstrate that ASAP consistently reduces anatomical errors across multiple foundation models while maintaining overall image quality.
