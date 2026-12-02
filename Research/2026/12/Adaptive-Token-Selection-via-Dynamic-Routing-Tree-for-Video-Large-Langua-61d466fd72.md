---
title: "Adaptive Token Selection via Dynamic Routing Tree for Video Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01154"
tags: ["AdaInfoSelector", "视频token压缩", "动态路由树"]
---

# Adaptive Token Selection via Dynamic Routing Tree for Video Large Language Models

提出免训练自适应视频token压缩框架AdaInfoSelector，Qwen2.5-VL上压缩92.2%token仍保留96.1%性能。

[阅读原文](https://arxiv.org/abs/2612.01154)

## 内容

arXiv:2612.01154v1 Announce Type: cross
Abstract: While Video Large Language Models (Video LLMs) have demonstrated remarkable capabilities in video understanding, they face significant computational bottlenecks due to overwhelming amount of video tokens. Existing token compression methods, whether applying uniform compression or distributing varying budgets across segments, remain constrained by a predetermined global budget. Consequently, they fail to adapt to the diverse video content, resulting in either redundancy or information loss. Motivated by rate-distortion theory, we propose AdaInfoSelector, a novel training-free, adaptive token compression framework. Specifically, to adaptively capture key visual information, we design a top-down Information-Density-based Dynamic Routing Tree (DRT) to partition video tokens into subsets of descending priority. We further develop an Information-Theory-Guided Adaptive Selection strategy (IAS), which dynamically constructs a compact and representative token subset across the prioritized subsets within a prescribed information loss tolerance. Finally, the remaining unselected tokens are merged into the subset based on feature similarity, substantially eliminating spatiotemporal redundancy. Extensive experiments demonstrate that AdaInfoSelector achieves superior performance across representative Video LLMs and comprehensive video benchmarks, including VideoMME, MLVU, LongVideoBench, and EgoSchema. Notably, AdaInfoSelector retains 96.1% of the original performance on Qwen2.5-VL while compressing tokens by 92.2%. Furthermore, it preserves 95.2% relative accuracy on Qwen3-VL with 90.3% token reduction.
