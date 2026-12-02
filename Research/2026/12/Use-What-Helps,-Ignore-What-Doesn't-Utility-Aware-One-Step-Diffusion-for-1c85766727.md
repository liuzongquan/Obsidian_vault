---
title: "Use What Helps, Ignore What Doesn't: Utility-Aware One-Step Diffusion for Reference-Based Super-Resolution"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01952"
tags: ["URefSR", "参考超分", "单步扩散"]
---

# Use What Helps, Ignore What Doesn't: Utility-Aware One-Step Diffusion for Reference-Based Super-Resolution

提出效用感知训练与单步扩散模型URefSR，按参考图相关性增益并忽略无关参考。

[阅读原文](https://arxiv.org/abs/2612.01952)

## 内容

arXiv:2612.01952v1 Announce Type: cross
Abstract: Reference-based super-resolution (RefSR) restores a low-quality (LQ) image with an auxiliary reference image. In practice, references are often retrieved and vary in relevance, and some are unrelated distractors. Existing RefSR methods handle such references poorly: they gain little from relevant references, even from the ground truth itself, and irrelevant references degrade the diffusion-based ones. We call this failure reference collapse and quantify it with reference utility, the relative output quality change that the reference brings. A RefSR model should instead gain more from a more relevant reference and completely ignore an irrelevant one. Our utility-aware training takes one expectation-maximization step: it trains every target with the candidate reference that most lowers the model's denoising loss. The model thus selects its own training references and needs no labels of which candidates are relevant. The output of our one-step model URefSR improves as the reference becomes more relevant and is not degraded by irrelevant references. Across four RefSR benchmarks, it also outperforms state-of-the-art methods on most metrics.
