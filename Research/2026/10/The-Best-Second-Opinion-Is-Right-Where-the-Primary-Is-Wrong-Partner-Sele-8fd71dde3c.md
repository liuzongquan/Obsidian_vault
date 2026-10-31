---
title: "The Best Second Opinion Is Right Where the Primary Is Wrong: Partner Selection for Selective Span Tagging"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37678"
tags: ["选择性标注", "搭档模型", "span标注"]
---

# The Best Second Opinion Is Right Where the Primary Is Wrong: Partner Selection for Selective Span Tagging

提出按主模型错误率挑选第二模型，可回收82%最优增益，并在第四个数据集上复现。

[阅读原文](https://arxiv.org/abs/2610.37678)

## 内容

arXiv:2610.37678v1 Announce Type: new
Abstract: A span tagger that ranks its outputs by risk can defer the riskiest ones to a person, and a second model can sharpen this ranking. Which second model should it be? Partner selection is conditional, not global: the best second opinion is the model that is right where the primary is wrong. Across eight tagger types, three seeds and three English benchmarks (576 evaluated primary-partner pairings), choosing the partner by held-out accuracy on the primary's errors recovers 82% of the best partner's gain, against 69-70% for span F1 or a random pick. Frozen before a fourth dataset was chosen, the rule replicated there (Spearman 0.40 vs. 0.04 for span F1). Partner value is also directional. The predictive distribution is the second opinion: hard labels discard half of a partner's value, and scoring the served label improves 94% of pairings. Fixed before the fourth dataset was chosen, this score also replicated there. For LoRA-tuned decoders, independently trained partners beat every readout of the primary network. Applied zero-shot to 51 MASSIVE locales, every primary has a helpful trained partner in every locale, and the preferred partner follows competence.
