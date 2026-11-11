---
title: "How Many Demonstrations Does a VLA Need? On the Sample Efficiency of VLA Finetuning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09964"
tags: ["VLA", "样本效率", "LIBERO"]
---

# How Many Demonstrations Does a VLA Need? On the Sample Efficiency of VLA Finetuning

论文比较六种VLA在LIBERO上的微调样本效率，发现π_0.5所需示范数量比π_0少2-5倍，全数据微调下两点的差距在50条示范下可放大3倍。

[阅读原文](https://arxiv.org/abs/2611.09964)

## 内容

arXiv:2611.09964v2 Announce Type: replace
Abstract: Pretrained vision language action (VLA) models show strong zero-shot performance but they are rarely deployed directly and are often first post-trained on demonstrations from the target setting. Yet VLAs are typically compared by zero-shot or full-data fine-tuned success which reveals little about the data and compute required for downstream adaptation. We study adaptation efficiency for six VLAs ($\pi\_0$, $\pi\_{0.5}$, and GR00T N1-N1.7) on four LIBERO suites, varying both demonstrations and training steps. This reveals differences hidden by full-data fine-tuning: models which are within two points on the full LIBERO-Spatial dataset differ by up to 3$\times$ in success with 50 demonstrations. $\pi\_{0.5}$ needs 2-5$\times$ fewer demonstrations than $\pi\_0$ and is the most sample-efficient model at every budget, with the largest gap on the long-horizon suite. Within GR00T, N1.5 adapts more efficiently than N1.6 and N1.7 on three of four suites, despite their stronger zero-shot performance. We also study one pretraining factor behind these differences by freezing the VLM during finetuning: this severely degrades the $\pi$ models whose VLM is jointly trained with the action expert during pretraining, but barely affects GR00T models.
