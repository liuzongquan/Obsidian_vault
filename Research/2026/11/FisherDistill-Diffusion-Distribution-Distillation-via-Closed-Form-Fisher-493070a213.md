---
title: "FisherDistill: Diffusion Distribution Distillation via Closed-Form Fisher Critics"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.07604"
tags: ["FisherDistill", "扩散蒸馏", "Fisher判别"]
---

# FisherDistill: Diffusion Distribution Distillation via Closed-Form Fisher Critics

FisherDistill用冻结教师特征估计闭式Fisher方向替代对抗判别器，提升蒸馏生成质量。

[阅读原文](https://arxiv.org/abs/2611.07604)

## 内容

arXiv:2611.07604v2 Announce Type: replace
Abstract: Recent advances in diffusion distillation have enabled high-quality image generation in only one or a few network function evaluations (NFEs). Despite their efficiency, aggressively distilled generators often retain a residual distribution gap from their multi-step teachers, motivating recent methods to introduce adversarial refinement with a learned discriminator. In this work, we ask whether such refinement necessarily requires a learned adversarial discriminator. We introduce \textbf{FisherDistill}, a simple alternative based on Fisher linear discriminant analysis. Using intermediate representations from the frozen teacher, we estimate the first- and second-order statistics of real and generated samples and derive a closed-form Fisher direction that maximally separates their feature distributions relative to within-class variation. This direction provides a lightweight refinement signal that complements the original distillation objective without requiring an additional adversarial discriminator or its optimization loop. Across multiple distillation frameworks, our approach consistently improves generation quality over their respective distilled baselines and substantially closes the gap to adversarially refined counterparts. Code: https://bhosalems.github.io/FisherDistill/
