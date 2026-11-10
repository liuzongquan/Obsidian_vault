---
title: "Animation2Code: Evaluating Temporal Visual Reasoning in Video-to-Code Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.28593"
tags: ["Animation2Code", "视频转代码", "时序推理"]
---

# Animation2Code: Evaluating Temporal Visual Reasoning in Video-to-Code Generation

发布1069个网页动画视频到代码基准，现有VLM外观相似但时序一致性差。

[阅读原文](https://arxiv.org/abs/2606.28593)

## 内容

arXiv:2606.28593v2 Announce Type: replace-cross
Abstract: While recent vision-language models (VLMs) have achieved significant improvements on static visual-to-code tasks such as generating code for webpages, charts, or SVGs, it remains unclear whether they can recover temporal dynamics when motion is present. To this end, we introduce Animation2Code, a benchmark for evaluating temporal visual reasoning via reconstructing executable web animation code from videos. Animation2Code consists of 1,069 web animation videos with diverse visual appearances and motion patterns, paired with corresponding HTML/CSS/JavaScript implementations. We propose two human-aligned metrics, appearance similarity and temporal similarity, which allow us to disentangle visual fidelity from temporal alignment when comparing rendered animations against ground-truth samples. Benchmarking state-of-the-art VLMs on this dataset shows that current VLMs struggle to maintain temporal consistency in reconstruction, even when achieving high appearance similarity, including under finetuning and iterative refinement settings. Code and data are available at https://anya-ji.github.io/animation2code-website .
