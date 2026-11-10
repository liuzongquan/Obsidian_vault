---
title: "NuJEV: Structured Visual Judgments for Consistent Nuclei Quantification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11359"
tags: ["NuJEV", "细胞核量化", "Qwen3-VL"]
---

# NuJEV: Structured Visual Judgments for Consistent Nuclei Quantification

在Qwen3-VL-2B上联合训练视觉LoRA与核检测头，实现结构化细胞核定位、分型与计数。

[阅读原文](https://arxiv.org/abs/2611.11359)

## 内容

arXiv:2611.11359v1 Announce Type: new
Abstract: Nuclear quantification requires locating and typing nuclei, beyond generating a count. Inspired by Jev's structured decisions in place of free-form generation, we introduce NuJEV for nuclear perception in Qwen3-VL-2B. We jointly train visual LoRA and a parallel head to predict nuclear presence, centers, and types. One image encoding feeds both the nuclear head and original language decoder. The decoder interprets region and type requests, with counts computed from the predicted nuclei. On 2,732 PanNuke test images, NuJEV achieves a five-query mean absolute error ($\mathrm{MAE}\_5$) of 1.844 overall and 5.268 on dense images, with localization/typed F1 of 0.816/0.682. A matched encoder ablation shows 41.0\% lower dense error with visual adaptation. For language requests, NuJEV reduces request MAE by 76.2\% relative to direct generation. Our code will be released as open source.
