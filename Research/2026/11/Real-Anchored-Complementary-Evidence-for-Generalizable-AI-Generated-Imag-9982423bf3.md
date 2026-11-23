---
title: "Real-Anchored Complementary Evidence for Generalizable AI-Generated Image Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27161"
tags: ["AI生成图检测", "真实图像锚定", "AUROC 96.59"]
---

# Real-Anchored Complementary Evidence for Generalizable AI-Generated Image Detection

提出仅用真实图像训练的检测框架RACE，六个基准平均AUROC达96.59%。

[阅读原文](https://arxiv.org/abs/2611.27161)

## 内容

arXiv:2611.27161v1 Announce Type: new
Abstract: Evolving generative models challenge detector generalization, as methods trained on generated examples may rely on generator-specific cues. By contrast, authentic photographs share regularities rooted in physical image formation and acquisition, providing a common reference beyond individual generators. Building on these regularities, we propose Real-Anchored Complementary Evidence (RACE), which learns complementary global and local detection evidence using only authentic training images. First, the global pathway combines frozen and learned representations to assess proximity to authentic references. Next, it incorporates responses to controlled perturbations, complementing static compatibility with representation sensitivity. The local pathway then reconstructs complete trace descriptors, using intermediate features and signed perturbation responses as context while restricting detection evidence to static terminal-residual reconstruction errors. Finally, authentic-image statistics align the global and local scores for fusion, and an independent authentic set calibrates a decision threshold held fixed across test generators. Across six benchmarks, RACE achieves the highest average AUROC of 96.59% among the compared methods, reaching 97.18% on five out-of-domain benchmarks. Together with robustness to image perturbations and variation in authentic-image sources, these results support authentic-image regularities as a transferable basis for detection across diverse generators and image conditions.
