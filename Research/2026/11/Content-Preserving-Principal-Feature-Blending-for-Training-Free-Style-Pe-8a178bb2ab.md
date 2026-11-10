---
title: "Content-Preserving Principal Feature Blending for Training-Free Style Personalization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00683"
tags: ["CoPFB", "风格个性化", "特征混合"]
---

# Content-Preserving Principal Feature Blending for Training-Free Style Personalization

提出CoPFB免训练主特征混合，在视觉自回归模型中保持内容并个性化风格。

[阅读原文](https://arxiv.org/abs/2611.00683)

## 内容

arXiv:2611.00683v2 Announce Type: replace
Abstract: Reference-based style personalization should reproduce the appearance of a style reference while preserving the subject specified by a content prompt. In visual autoregressive models, dominant reference features can also carry object and spatial information, causing content leakage. We propose Content-Preserving Principal Feature Blending (CoPFB), a training-free method that estimates a low-rank content basis from a clean generation branch and removes the content-aligned component of the style residual. CoPFB applies rank-one blending at the first two autoregressive scales, followed by weaker content-projected refinement at the next three scales. On 1,900 combinations of Parti content prompts and FineStyle reference images, CoPFB improves text alignment from 0.293 to 0.297 and the harmonic score from 0.391 to 0.393 over PFB+SAC, while style similarity decreases from 0.590 to 0.577. CoPFB requires no fine-tuning or learnable parameters.
