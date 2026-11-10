---
title: "Rescaling confidence: What scale design reveals about LLM metacognition"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.09309"
tags: ["置信度量表", "0-20刻度", "元认知"]
---

# Rescaling confidence: What scale design reveals about LLM metacognition

发现LLM言语化置信度高度离散，逾78%回答集中在三个整数值；0-20量表比0-100更能提升元认知效率。

[阅读原文](https://arxiv.org/abs/2603.09309)

## 内容

arXiv:2603.09309v5 Announce Type: replace
Abstract: Verbalized confidence, in which LLMs report a numerical certainty score, is widely used to estimate uncertainty in black-box settings, yet the confidence scale itself (typically 0--100) is rarely examined. We show that this design choice is not neutral. Across six LLMs and three datasets, verbalized confidence is heavily discretized, with more than 78\% of responses concentrating on just three round-number values. To investigate this phenomenon, we systematically manipulate confidence scales along three dimensions: granularity, boundary placement, and range regularity, and evaluate metacognitive sensitivity using $meta\text{-}d'$. We find that a 0--20 scale consistently improves metacognitive efficiency over the standard 0--100 format, while boundary compression degrades performance and round-number preferences persist even under irregular ranges. These results demonstrate that confidence scale design directly affects the quality of verbalized uncertainty and should be treated as a first-class experimental variable in LLM evaluation.
