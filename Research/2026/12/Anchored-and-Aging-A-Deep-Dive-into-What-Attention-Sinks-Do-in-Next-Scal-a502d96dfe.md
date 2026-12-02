---
title: "Anchored and Aging: A Deep Dive into What Attention Sinks Do in Next-Scale Visual Autoregression"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01437"
tags: ["注意力汇", "Infinity-2B", "视觉自回归"]
---

# Anchored and Aging: A Deep Dive into What Attention Sinks Do in Next-Scale Visual Autoregression

系统剖析下一尺度视觉自回归中的注意力汇，在Infinity-2B全部512个头上发现汇点锚定网格并随尺度老化。

[阅读原文](https://arxiv.org/abs/2612.01437)

## 内容

arXiv:2612.01437v1 Announce Type: cross
Abstract: Attention sinks are tokens that draw a disproportionate share of attention. Frontier LLMs now handle them by design, after their sinks were dissected. Next-scale visual autoregression, a leading route to image generation, needs the same groundwork. It also makes sinks easier to isolate. A 1D sequence ties position, write time and content together. Next-scale prediction separates them: each scale occupies a 2D grid whose cells are free to hold different image content, and its KV cache is written once and read by every finer scale. Prior studies locate sinks and test how generation reacts to perturbations. Caching methods keep the earliest scales, but why this works remains open. Tools built for LLM sinks can mislead here because one softmax normalizes over scales of very different sizes. We build an analysis lens with separate controls for position, write time and content. Across all 512 heads of Infinity-2B, it shows that sinks are anchored and aging. Early sinks follow the model's grid when the image content moves, and they still carry image content. As finer scales are added, each frozen cache we follow, from 4x4 to 24x24, shifts step by step from synthesizing new content to serving as a coarse reference to what the image already contains. The same pattern holds in four further next-scale models (Infinity-8B, STAR, Switti and the autoregressive-diffusion hybrid HART), with a model-specific grid beyond which the sinks no longer lead in carrying the reference. Sinks in next-scale models are thus not idle outlets but where the model reads back its own past, a prior that future architectures for next-scale prediction should build on.
