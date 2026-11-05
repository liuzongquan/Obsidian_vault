---
title: "Driving Video Retrieval for Complex Queries with Structured Grounding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 67
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.09109"
tags: ["STRIVE-D", "驾驶视频检索", "规则校准"]
---

# Driving Video Retrieval for Complex Queries with Structured Grounding

提出数据校准的驾驶视频检索框架STRIVE-D，融合规则、视觉语言与关键词信号，Top-1精度相对提升最高84%。

[阅读原文](https://arxiv.org/abs/2606.09109)

## 内容

arXiv:2606.09109v4 Announce Type: replace
Abstract: Video retrieval at scale is central to data curation and safety validation in autonomous driving, where users want to find not only scenes but also dynamic events such as cut-ins and hard braking. Existing vision-language and keyword-based retrieval methods often miss these events because the relevant motion may not be explicitly described in text or captured by lexical overlap. Rule-based retrieval can encode such events more directly, but it is brittle: generated or hand-written rules often fail when their assumptions do not match real driving data. We propose STRIVE-D, a data-calibrated retrieval framework for driving videos. It uses weakly labeled in-domain videos to estimate when a query rule is reliable, adapt rules that mismatch observed data, and fuse calibrated rule scores with vision-language and keyword-based retrieval signals. Across three driving benchmarks, including newly released human-annotated event data on DrivingDojo, STRIVE-D delivers up to 84% relative improvement in top-1 accuracy over state-of-the-art methods.
