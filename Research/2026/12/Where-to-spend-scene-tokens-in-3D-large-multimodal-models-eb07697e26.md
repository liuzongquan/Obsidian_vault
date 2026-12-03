---
title: "Where to spend scene tokens in 3D large multimodal models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03825"
tags: ["Fovea3D", "3D tokenizer", "场景token"]
---

# Where to spend scene tokens in 3D large multimodal models

提出Fovea3D指令条件场景分词器，在固定token预算下保留更多任务相关细节。

[阅读原文](https://arxiv.org/abs/2612.03825)

## 内容

arXiv:2612.03825v1 Announce Type: cross
Abstract: 3D large multimodal models compress dense point clouds into a limited number of scene tokens. Geometry- and objectness-based tokenizers allocate these tokens independently of the instruction, although different instructions require detail in different regions. Inspired by foveal vision, we introduce Fovea3D, an instruction-conditioned scene tokenizer that preserves fine detail in relevant regions while retaining the surrounding scene as coarse context. A lightweight steering stream estimates region relevance from the instruction and frozen multiscale 3D features. This relevance guides the merging of whole superpoints along a Hilbert curve, adapting the spatial extent of scene tokens to the instruction within a fixed budget. During training, object annotations supervise both relevance prediction and the language model's attention to tokens containing the related objects, with targets computed from the superpoints grouped into each token. Experiments on six benchmarks show that Fovea3D achieves superior performance in referring segmentation, dense captioning, and question answering. Detailed ablations validate the efficacy of our designs, demonstrating that under a fixed token budget, Fovea3D retains more instruction-relevant scene information, with gains widening as the budget shrinks.
