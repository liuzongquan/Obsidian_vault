---
title: "When Models Disagree with the Majority: Human-Supported Errors in Dynamic Facial Expression Recognition"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36984"
tags: ["DFEW", "面部表情识别", "标注分歧"]
---

# When Models Disagree with the Majority: Human-Supported Errors in Dynamic Facial Expression Recognition

在DFEW与MAFW上分析动态表情识别错误，发现多数零样本误判实际匹配少数派标注，建议保留个体标注。

[阅读原文](https://arxiv.org/abs/2611.36984)

## 内容

arXiv:2611.36984v1 Announce Type: cross
Abstract: Annotators can assign different emotion labels to the same facial expression in a video. Yet dynamic facial expression recognition benchmarks typically score each prediction against a single reference label. A prediction may therefore be marked incorrect even when some annotators chose the same emotion. We examine how often these errors match an annotated alternative and whether the matches can be explained by the emotions each model commonly confuses. We evaluate Qwen3-VL-8B-Instruct and Gemma4-12B-IT using zero-shot inference on 11,697 DFEW test videos and 9,172 MAFW videos. To estimate the expected match rate, we shuffle incorrect predictions among videos with the same reference label and similar annotation characteristics. On DFEW videos where annotators disagreed, 61.69\% of the incorrect zero-shot predictions from Qwen3-VL matched a minority vote, compared with 43.13\% after shuffling. Across three fine-tuned Qwen3-VL methods, the observed rates ranged from 69.45\% to 70.51\%, compared with shuffled baselines of 40.83--43.69\%. For Gemma~4, the observed rate was 64.33\%, compared with 50.78\% after shuffling. On MAFW videos with multiple valid emotion labels, Qwen3-VL and Gemma~4 matched an annotated alternative in 29.73\% and 19.44\% of their errors, respectively. The corresponding shuffled baselines were 14.75\% and 11.64\%. We therefore recommend retaining individual annotations and reporting how often benchmark errors match an annotated alternative alongside standard accuracy.
