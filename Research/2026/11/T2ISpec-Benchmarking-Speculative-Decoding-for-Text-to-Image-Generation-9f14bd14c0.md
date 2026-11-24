---
title: "T2ISpec: Benchmarking Speculative Decoding for Text-to-Image Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29029"
tags: ["T2ISpec", "投机解码", "文生图加速"]
---

# T2ISpec: Benchmarking Speculative Decoding for Text-to-Image Generation

发布T2ISpec基准（1400条提示）评测文生图投机解码，并提出TopicRoute插件取得1.03倍几何平均加速。

[阅读原文](https://arxiv.org/abs/2611.29029)

## 内容

arXiv:2611.29029v1 Announce Type: new
Abstract: Text-to-image (T2I) generators produce detailed images but remain slow at inference. Speculative decoding can reduce this cost, yet its behavior across the rendering requirements of T2I prompts remains insufficiently understood. We introduce T2ISpec, a benchmark of 1,400 prompts balanced across seven rendering topics and two difficulty levels. It evaluates autoregressive and diffusion/flow accelerators by latency, work performed by the target model, and image quality. Our study reveals three key findings: (1) aggregate results hide large differences between topics, (2) alignment and preference scores can disagree with prompt constraint satisfaction, and (3) large reductions in target work can yield limited latency gains. Motivated by these findings, we propose TopicRoute, a plugin that combines prompt routing with speculative and cache controls without retraining the generator. Across six model--method pairs, it achieves a geometric mean speedup of 1.0308x over the native methods, and the speedup carries over to external prompts with the same settings, while quality gains and losses vary across configurations.
