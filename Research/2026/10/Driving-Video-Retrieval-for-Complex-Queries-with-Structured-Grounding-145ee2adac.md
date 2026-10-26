---
title: "Driving Video Retrieval for Complex Queries with Structured Grounding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.09109"
tags: ["STRIVE-D", "驾驶视频检索", "规则校准"]
---

# Driving Video Retrieval for Complex Queries with Structured Grounding

STRIVE-D用弱标注视频校准检索规则并融合视觉语言与关键词信号，Top-1准确率最高提升84%。

[阅读原文](https://arxiv.org/abs/2606.09109)

## 内容

arXiv:2606.09109v3 Announce Type: replace
Abstract: Video retrieval at scale is central to data curation and safety validation in autonomous driving, where users want to find not only scenes but also dynamic events such as cut-ins and hard braking. Existing vision-language and keyword-based retrieval methods often miss these events because the relevant motion may not be explicitly described in text or captured by lexical overlap. Rule-based retrieval can encode such events more directly, but it is brittle: generated or hand-written rules often fail when their assumptions do not match real driving data. We propose STRIVE-D, a data-calibrated retrieval framework for driving videos. It uses weakly labeled in-domain videos to estimate when a query rule is reliable, adapt rules that mismatch observed data, and fuse calibrated rule scores with vision-language and keyword-based retrieval signals. Across three driving benchmarks, including newly released human-annotated event data on DrivingDojo, STRIVE-D delivers up to 84% relative improvement in top-1 accuracy over state-of-the-art methods.
