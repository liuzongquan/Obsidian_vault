---
title: "Depth-guided Geometric Adaptation for Few-shot Image Classification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28856"
tags: ["DAFIC", "少样本分类", "深度引导"]
---

# Depth-guided Geometric Adaptation for Few-shot Image Classification

提出引入单目深度的DAFIC框架，通过几何引导适配与双向块匹配提升少样本图像分类的判别能力。

[阅读原文](https://arxiv.org/abs/2610.28856)

## 内容

arXiv:2610.28856v1 Announce Type: new
Abstract: Few-shot image classification (FSIC) frequently suffers from visual ambiguity, where background clutter and RGB appearance similarities hinder discriminative feature matching in data-scarce settings. To mitigate this, we propose DAFIC, a geometry-guided framework that incorporates monocular depth into representation learning, episodic adaptation, and dense support-query matching. DAFIC first learns geometry-aware token representations through RGB-D self-supervised pre-training. Subsequently, the Depth-guided Geometric Adaptation (DGA) module uses depth-derived geometry to refine patch representations with geometry-enriched class context while suppressing background interference. Spatial Bidirectional Patch Matching (SBiM) then performs bidirectional dense matching on the refined features, reducing sensitivity to spurious correspondences and background clutter. Extensive experiments on four benchmarks show that DAFIC achieves strong performance against existing methods, with ablation and robustness analyses supporting the effectiveness of coupling geometry-conditioned episodic adaptation with bidirectional matching for few-shot visual recognition.
