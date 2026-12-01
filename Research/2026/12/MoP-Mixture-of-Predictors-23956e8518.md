---
title: "MoP: Mixture of Predictors"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39820"
tags: ["MoP", "吞吐提升18%", "跨层KV共享"]
---

# MoP: Mixture of Predictors

提出Mixture of Predictors，用路由选择位置交由蒸馏小解码器预测，吞吐提升13.7-18.2%且精度损失极小。

[阅读原文](https://arxiv.org/abs/2611.39820)

## 内容

arXiv:2611.39820v1 Announce Type: new
Abstract: Cross-layer key--value sharing lets a language model construct the history of a sequence before its final layers predict the next token. We use this separation to reduce the average cost of generating tokens. In \emph{Mixture of Predictors} (MoP), the original prefix updates the shared state at every step. A learned router selects positions for a distilled two-layer decoder with a 512-token attention window, bypassing the full decoder. Low confidence predictions by the small decoder are rerouted back to the full decoder, which makes predictions together with the non-selected tokens. We evaluate four pretrained models on 1,260 questions from five benchmarks. At 512--800 resident requests on GH200 GPUs, the short decoder supplies 36.5--48.9\% of decoded tokens and throughput rises by 13.7--18.2\% over each model's full-depth decoder. This speedup comes with minimal accuracy penalty, differences range from $-0.64$ to $+2.13$ percentage points. On Bolt, for example, throughput rises from 11,622 to 13,222 tokens/s at 600 requests, and the two systems answer 676 and 675 of their 1,253 jointly completed questions correctly.
