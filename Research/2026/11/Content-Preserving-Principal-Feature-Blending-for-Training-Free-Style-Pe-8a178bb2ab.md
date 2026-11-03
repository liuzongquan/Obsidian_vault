---
title: "Content-Preserving Principal Feature Blending for Training-Free Style Personalization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00683"
tags: ["CoPFB", "风格个性化", "免训练"]
---

# Content-Preserving Principal Feature Blending for Training-Free Style Personalization

论文提出免训练内容保持主特征混合方法CoPFB，在自回归图像模型中抑制参考风格的内容泄漏并提升文本对齐。

[阅读原文](https://arxiv.org/abs/2611.00683)

## 内容

arXiv:2611.00683v1 Announce Type: new
Abstract: Reference-based style personalization should reproduce the appearance of a style reference while preserving the subject specified by a content prompt. In visual autoregressive models, dominant reference features can also carry object and spatial information, causing content leakage. We propose Content-Preserving Principal Feature Blending (CoPFB), a training-free method that estimates a low-rank content basis from a clean generation branch and removes the content-aligned component of the style residual. CoPFB applies rank-one blending at the first two autoregressive scales, followed by weaker content-projected refinement at the next three scales. On 1,900 combinations of Parti content prompts and FineStyle reference images, CoPFB improves text alignment from 0.293 to 0.297 and the harmonic score from 0.391 to 0.393 over PFB+SAC, while style similarity decreases from 0.590 to 0.577. CoPFB requires no fine-tuning or learnable parameters. Project page: https://vdkhoi20.github.io/CoPFB/.
