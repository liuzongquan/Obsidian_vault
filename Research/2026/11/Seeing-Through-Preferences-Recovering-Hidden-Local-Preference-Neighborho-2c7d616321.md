---
title: "Seeing Through Preferences: Recovering Hidden Local Preference Neighborhoods for Text-to-Image Alignment"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29436"
tags: ["PrefLens", "偏好对齐", "文生图"]
---

# Seeing Through Preferences: Recovering Hidden Local Preference Neighborhoods for Text-to-Image Alignment

PrefLens从稀疏人类反馈恢复局部偏好邻域，用信息量更高的比较增强文生图偏好对齐。

[阅读原文](https://arxiv.org/abs/2611.29436)

## 内容

arXiv:2611.29436v1 Announce Type: new
Abstract: Aligning text-to-image (T2I) diffusion models with human preferences typically relies on large-scale pairwise annotations, which are expensive to obtain and provide only sparse supervision. Moreover, not all preference comparisons contribute equally to learning: comparisons between semantically distant images often reveal little about the fine-grained perceptual factors underlying human judgments. We argue that informative supervision can arise from local preference neighborhoods surrounding human-preferred images, where semantically aligned alternatives expose meaningful perceptual and structural differences. Motivated by this observation, we propose PrefLens, a framework that recovers local preference neighborhoods from sparse human feedback. Specifically, PrefLens generates controlled perceptual variations around preferred images that largely retain semantic identity and selects compact sets of informative neighbors in a reward-defined preference space induced by pretrained reward models. By transforming each human preference annotation into a structured neighborhood of informative comparisons, PrefLens enriches supervision without requiring additional human labeling. Our experiments and diagnostic evaluations show that the recovered neighborhoods capture human-relevant preference characteristics and provide effective supervision for preference alignment across diverse settings.
