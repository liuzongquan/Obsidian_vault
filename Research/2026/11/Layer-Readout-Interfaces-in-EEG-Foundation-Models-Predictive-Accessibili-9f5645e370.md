---
title: "Layer-Readout Interfaces in EEG Foundation Models: Predictive Accessibility and Cross-Dataset Transfer"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31320"
tags: ["EEG基础模型", "层读出", "跨数据集迁移"]
---

# Layer-Readout Interfaces in EEG Foundation Models: Predictive Accessibility and Cross-Dataset Transfer

研究EEG基础模型中间层读出优势来源，发现改进末层读出可恢复大部分性能，且源数据集选出的层可跨五个数据集对复用。

[阅读原文](https://arxiv.org/abs/2611.31320)

## 内容

arXiv:2611.31320v1 Announce Type: cross
Abstract: Intermediate layers often outperform final layers when foundation models are used as frozen feature extractors, but the source of this advantage is unclear. We study this question in EEG foundation models by separating three factors: how representations are read out, whether intermediate layers provide predictive utility beyond the final-layer interface, and whether useful depth structure transfers across datasets. Across five models and three tasks, improving the final-layer readout consistently recovers substantial predictive performance, yet intermediate layers remain advantageous within frozen extraction. We also find that layers selected on one dataset remain useful on another across five dataset pairs and four task families, and that a compact set of source-derived task directions retains predictive value after transfer in sleep staging. Together, these results show that predictive utility varies across depth, and its usefulness depends on how representations are read out and transferred. More crucially, source-selected layers provide a reusable feature interface across datasets, reducing the need for target-side layer search while outperforming final-layer baselines on target datasets.
