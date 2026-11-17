---
title: "MI-Pruner: Crossmodal Mutual Information-guided Token Pruner for Efficient MLLMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.03072"
tags: ["MI-Pruner", "视觉token剪枝", "MLLM加速"]
---

# MI-Pruner: Crossmodal Mutual Information-guided Token Pruner for Efficient MLLMs

提出用互信息相关度打分的免训练视觉token剪枝器MI-Pruner，LLaVA1.5-7B剪枝88.9%仍保留97%以上性能。

[阅读原文](https://arxiv.org/abs/2604.03072)

## 内容

arXiv:2604.03072v2 Announce Type: replace
Abstract: The redundancy of visual tokens in multimodal large language models (MLLMs) motivates training-free token pruning techniques for efficient inference. Existing methods typically rank visual tokens by attention salience and retain only the most salient ones. However, salience-based pruning is susceptible to sink tokens and positional bias, overlooking the diversity of the selected set. Moreover, extracting attention maps incurs additional overhead. In this paper, we propose MI-Pruner, which derives Pointwise Mutual Information (PMI) based relevance scores in the projection space to reflect crossmodal relevance and intra-modal redundancy. Grounded in information theory, our approach identifies the most informative tokens by explicitly measuring feature-level dependency. Without reliance on internal attention maps or architectural modifications, MI-Pruner can be seamlessly applied to any pretrained MLLMs for inference acceleration. Extensive experiments on LLaVA1.5 and Qwen-series demonstrate that our approach achieves a favorable performance-efficiency trade-off. Specifically, we preserve ${>}97\%$ performance on LLaVA1.5-7B at a pruning rate of 88.9\%.
