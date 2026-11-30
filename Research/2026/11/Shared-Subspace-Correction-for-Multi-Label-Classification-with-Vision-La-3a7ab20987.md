---
title: "Shared Subspace Correction for Multi-Label Classification with Vision-Language Encoders"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35132"
tags: ["多标签分类", "子空间校正", "视觉语言编码器"]
---

# Shared Subspace Correction for Multi-Label Classification with Vision-Language Encoders

提出共享子空间校正SSC，用少量标注校准文本原型，多标签分类mAP优于各基线。

[阅读原文](https://arxiv.org/abs/2611.35132)

## 内容

arXiv:2611.35132v1 Announce Type: new
Abstract: Multi-label classification (MLC) with vision-language encoders scores each concept against text-derived prototypes, making an independent binary decision per concept along a discrimination axis defined by those prototypes. We show that when this zero-shot scoring struggles, the text-derived axes are directionally misaligned with the empirically optimal separating directions, yet existing methods leave this axis geometry untouched. The per-concept corrections are correlated and concentrate in a low-rank subspace that tracks label co-occurrence. We exploit this structure with Shared Subspace Correction (SSC), an evolution strategy that uses a small labeled calibration set to correct the text prototypes, letting the effective rank emerge from the data. SSC outperforms all baselines in mAP across a suite of datasets and encoders. Because the correction is shared, it also transfers zero-shot, from text descriptions alone, to novel concepts within a task and to entirely unseen diagnostic categories, which we evaluate with a new cross-task protocol in a clinical radiology case study.
