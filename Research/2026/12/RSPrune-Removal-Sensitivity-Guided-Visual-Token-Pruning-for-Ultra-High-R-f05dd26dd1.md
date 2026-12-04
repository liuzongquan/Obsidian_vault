---
title: "RSPrune: Removal-Sensitivity-Guided Visual Token Pruning for Ultra-High-Resolution Remote Sensing MLLMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06109"
tags: ["RSPrune", "视觉token剪枝", "遥感MLLM"]
---

# RSPrune: Removal-Sensitivity-Guided Visual Token Pruning for Ultra-High-Resolution Remote Sensing MLLMs

提出免训练的移除敏感性引导视觉token剪枝RSPrune，在ViT中间层剪枝，Qwen3-VL-8B三数据集平均准确率由41.6%升至47.1%，XLRS-Bench剪80%token获6.43倍加速。

[阅读原文](https://arxiv.org/abs/2612.06109)

## 内容

arXiv:2612.06109v1 Announce Type: new
Abstract: Processing ultra-high-resolution remote sensing images with multimodal large language models incurs substantial computational overhead due to long visual token sequences. Existing pruning methods typically remove visual tokens after the vision encoder, reducing the cost of downstream reasoning while leaving the visual encoding stage intact. Pruning at an intermediate vision encoder layer could further reduce this cost, but removing tokens at this stage may disrupt subsequent feature interactions. To investigate this issue, we conduct a layer-wise group-removal analysis and make three observations: (1) text-vision relevance alone can overlook visual groups whose removal substantially affects subsequent feature encoding; (2) these removal-sensitive groups often correspond to task-relevant visual regions; and (3) their relative removal sensitivity is consistent across layers. Motivated by these findings, we propose RSPrune, a training-free method for removal-sensitivity-guided visual token pruning at an intermediate ViT layer. RSPrune simulates group removal to estimate query-conditioned removal sensitivity, which guides token selection. We further formulate fixed-budget selection as a spatially constrained evidence coverage problem that jointly preserves semantic relevance and removal-sensitive contextual information. Compared with unpruned Qwen3-VL-8B, RSPrune improves average accuracy across three datasets from 41.6% to 47.1%. On XLRS-Bench, it prunes 80% of visual tokens, achieving a 6.43x inference speedup and reducing FLOPs by 55.8% relative to the same baseline.
