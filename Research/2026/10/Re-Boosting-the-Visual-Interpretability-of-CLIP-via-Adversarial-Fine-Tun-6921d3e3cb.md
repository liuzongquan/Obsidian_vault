---
title: "[Re] Boosting the Visual Interpretability of CLIP via Adversarial Fine-Tuning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14832"
tags: ["CLIP", "可解释性", "可复现研究"]
---

# [Re] Boosting the Visual Interpretability of CLIP via Adversarial Fine-Tuning

论文复现CLIP对抗微调提升可解释性工作，并提出显著性引导正则扩展。

[阅读原文](https://arxiv.org/abs/2610.14832)

## 内容

arXiv:2610.14832v1 Announce Type: new
Abstract: This paper presents a reproducibility study of ``Boosting the Visual Interpretability of CLIP via Adversarial Fine-Tuning'', published at ICLR 2025, which proposes an unsupervised adversarial fine-tuning (AFT) method with norm regularisation to enhance the visual interpretability of CLIP's image encoder. We attempt to reproduce the key claims regarding improved saliency map quality, increased concept alignment, transferability to out-of-distribution datasets, and the trade-off with zero-shot accuracy. Beyond reproduction, we propose a saliency-guided regularisation extension that introduces an Energy Pointing Game loss, directly supervising the spatial alignment of Simple Gradient saliency maps with target objects. We evaluate our extension across a range of saliency-loss weights and show that explicit saliency supervision \rev{substantially} improves localisation metrics at a modest cost: the reduction in zero-shot accuracy and adversarial robustness is small at the lowest saliency-loss weight ($w\_s=0.2$) and moderate at the strongest setting ($w\_s=0.6$). We restructure the codebase for configurable, systematic experimentation.
