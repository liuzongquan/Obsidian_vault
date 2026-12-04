---
title: "SonoMeasure: Beyond Visual Recognition Toward Quantitative Ultrasound Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04991"
tags: ["超声定量", "SonoMeasure", "空间引导"]
---

# SonoMeasure: Beyond Visual Recognition Toward Quantitative Ultrasound Understanding

SonoMeasure含33577张超声图像与14万连续问答，空间引导使GPT-6-Sol几何误差由23.0%降至4.5%。

[阅读原文](https://arxiv.org/abs/2612.04991)

## 内容

arXiv:2612.04991v1 Announce Type: new
Abstract: Vision-language models (VLMs) have shown promising performance in ultrasound understanding, yet existing benchmarks primarily assess categorical recognition and reasoning, leaving their quantitative measurement capabilities largely unexplored. We introduce SonoMeasure, a benchmark comprising 33,577 ultrasound images from 22 public datasets and 140,552 continuous question-answer pairs. SonoMeasure evaluates two complementary task families: radiomic-style lesion quantification, covering geometric and regional intensity-based features, and anatomical biometry across diverse clinical applications. To investigate the role of localization in quantitative measurement, we evaluate each question with and without expert-provided spatial guidance (segmentation masks or measurement overlays). Across 15 general-purpose and medical VLMs, spatial guidance substantially improves geometric quantification for stronger models, reducing GPT-6-Sol's geometry error from 23.0% to 4.5%, while intensity-based errors remain largely unchanged. Medical domain adaptation provides inconsistent benefits, and models frequently produce prompt-driven numerical defaults rather than image-grounded estimates. These findings reveal that accurate localization does not necessarily translate into reliable quantitative measurement, particularly for regional intensity statistics, highlighting persistent limitations in VLMs' quantitative ultrasound understanding. Data and code will be publicly released.
