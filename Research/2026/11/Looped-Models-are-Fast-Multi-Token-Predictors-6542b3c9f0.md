---
title: "Looped Models are Fast Multi-Token Predictors"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33896"
tags: ["Floodgates", "循环模型", "多token预测"]
---

# Looped Models are Fast Multi-Token Predictors

提出Floodgates自投机解码，用循环模型浅层并行草拟多个未来token，在七个模型与五个基准上最高加速7.5倍。

[阅读原文](https://arxiv.org/abs/2611.33896)

## 内容

arXiv:2611.33896v1 Announce Type: cross
Abstract: Looped language models can adapt computation for predicting a token without a proportional rescaling in unique model parameters by adjusting the number of loops. This property has been used for self-speculative decoding, taking shallow loops as fast drafters and deep loops as verifiers, which is effective since drafting still uses full parameters. In this paper, we show that shallow loops can be also predictive of several future tokens and leverage this to drastically accelerate the inference of looped language models. To that end, we present Floodgates, a simple self-speculative decoding method that appends a block of mask tokens as a suffix and learns via low-rank adaptation to draft these tokens in parallel. Across seven models, five benchmarks, a range of batch sizes, and both greedy and sampled decoding, Floodgates is the fastest lossless decoding method in most cases, attaining up to 7.5x acceleration. Through analysis, we show that this speedup is enabled by all-depth training of looped models, with the shallow drafter's ability to leverage full-depth computation by conditioning on deep prefix cache evaluated during verification.
