---
title: "Learning to Generate in the Right Order"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.23531"
tags: ["PONDER", "生成顺序", "视觉数独"]
---

# Learning to Generate in the Right Order

提出学习填充与回改顺序的策略PONDER，MAR-B ImageNet FID由4.09降至2.78，困难视觉数独准确率升至56.6%。

[阅读原文](https://arxiv.org/abs/2610.23531)

## 内容

arXiv:2610.23531v3 Announce Type: replace
Abstract: We introduce PONDER, a method that learns in which order an image generator should fill in content and which of its earlier predictions to revise. Masked generative models construct a sample by repeatedly filling in subsets of missing variables. The order of these partial predictions determines the context available in subsequent steps and therefore affects the quality of the final sample. Common strategies are to choose the order randomly or based on local confidence estimates. Conditioned on the partially generated sample and the generator's features, our policy chooses which positions to fill next and/or which previously filled positions to mask for later regeneration, a mechanism we call rethinking. In this way, the generation process is able to adapt to the evolving context and also to revise earlier predictions. We optimize the policy using group-relative policy gradients, with rewards that measure constraint satisfaction, human preference, or distribution quality. For the latter, we introduce FIDgrad, an image-level reward derived from the (first-order) change in Fr\'echet Inception Distance caused by adding a generated sample to the current feature distribution. With the generators frozen, learned ordering reduces MAR-B ImageNet FID from 4.09 to 2.78, improves MaskGen-KL-XL HPSv2 from 25.05 to 26.50, and raises the accuracy on hard visual Sudokus from 4.5% to 56.6%, surpassing uncertainty-based greedy ordering (41.0%). Rethinking further improves these results to 2.70 FID, 27.80 HPSv2 and 96.7% accuracy.
