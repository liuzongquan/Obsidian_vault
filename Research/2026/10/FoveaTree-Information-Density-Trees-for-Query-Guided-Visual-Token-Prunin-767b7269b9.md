---
title: "FoveaTree: Information-Density Trees for Query-Guided Visual Token Pruning in Video Large Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16744"
tags: ["FoveaTree", "视觉令牌剪枝", "视频LLM"]
---

# FoveaTree: Information-Density Trees for Query-Guided Visual Token Pruning in Video Large Language Models

提出FoveaTree两阶段无训练视觉令牌剪枝，在高保留率下取得SOTA精度效率权衡。

[阅读原文](https://arxiv.org/abs/2610.16744)

## 内容

arXiv:2610.16744v1 Announce Type: new
Abstract: Video large language models (Video LLMs) encode each frame into hundreds of visual tokens, making video inference expensive. Existing methods reduce this cost through similarity-based merging or attention-based selection but face two challenges: Hierarchy-blind Pruning, which overlooks regional compressibility and can discard critical evidence, and Attention Drift, where positional effects and attention sinks shift text-to-vision attention away from task relevance. We propose FoveaTree, a two-stage, training-free visual-token pruning framework. First, Merge-Gain Density Estimation measures the feature distortion caused by regional merging and constructs a quadtree-derived density map to guide token dropping, merging, and retention. Second, Attention Tree Pruning uses the surviving units and inherited tree topology to refine text-to-vision attention in intermediate LLM layers, preserving relevant regional evidence while removing low-relevance content. We evaluate FoveaTree on InternVL3.5-8B and Qwen3-VL-8B across five video question-answering benchmarks and one captioning benchmark at 50%, 30%, and 10% visual-token retention. FoveaTree consistently achieves overall state-of-the-art performance across the evaluated settings, offering a strong accuracy-efficiency trade-off.
