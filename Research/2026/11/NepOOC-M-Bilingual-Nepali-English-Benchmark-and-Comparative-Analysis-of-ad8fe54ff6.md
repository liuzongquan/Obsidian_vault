---
title: "NepOOC-M: Bilingual Nepali-English Benchmark and Comparative Analysis of Multimodal Architectures for OOC Detection"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.19212"
tags: ["NepOOC", "尼泊尔语", "图文错配"]
---

# NepOOC-M: Bilingual Nepali-English Benchmark and Comparative Analysis of Multimodal Architectures for OOC Detection

发布首个尼泊尔语图文错配基准NepOOC含1090对样本，实验显示纯文本mBERT即达94.65% Macro-F1，提示基准存在标题判别捷径。

[阅读原文](https://arxiv.org/abs/2608.19212)

## 内容

arXiv:2608.19212v2 Announce Type: replace
Abstract: Out-of-context (OOC) misinformation pairs authentic images with misleading captions to construct false narratives without image manipulation, making detection a problem of multimodal alignment rather than image forensics. Despite the prevalence and consequences of OOC misinformation in Nepal, no public benchmark exists for Nepali. We introduce NepOOC, the first publicly available Nepali-dominant multilingual OOC benchmark, comprising 1,090 image-caption pairs (545 pristine, 545 OOC) annotated across five typologies (fabricated, miscaptioned, temporal mismatch, geographic mismatch, identity mismatch) with inter-annotator agreement kappa = 0.84. Systematic evaluation of five multimodal architectures alongside text-only and image-only baselines shows that text-only models perform strongly on the current benchmark: a text-only mBERT model reaches 94.65 +/- 0.20% Macro-F1, with no statistically detectable difference from the best multimodal system (ResNet-50+mBERT, 94.56 +/- 0.24%). Image-only models perform near chance, as expected because the two captions of each item share one image. Caption-only baselines show that terminal punctuation and caption length separate the classes to a large degree, and retraining the neural models on captions without punctuation lowers Macro-F1 by about 21 points. We therefore interpret the reported scores as caption discrimination on this paired benchmark, and recommend text-only and caption-style baselines as a standard check for OOC benchmarks.
