---
title: "LiteStage: Latency-aware Layer Skipping for Multi-stage Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.14211"
tags: ["LiteStage", "层跳过", "多阶段推理"]
---

# LiteStage: Latency-aware Layer Skipping for Multi-stage Reasoning

LiteStage为多阶段推理想象stage级层预算与置信度早停，在OBQA等基准优于免训练层跳过方法。

[阅读原文](https://arxiv.org/abs/2510.14211)

## 内容

arXiv:2510.14211v3 Announce Type: replace-cross
Abstract: Multi-stage reasoning has emerged as an effective strategy for improving the reasoning capability of small language models by decomposing complex problems into sequential sub-stages. However, this comes at the cost of increased latency. We observe that existing adaptive acceleration techniques, such as layer skipping, struggle to balance efficiency and accuracy in this setting due to two key challenges: (1) stage-wise variation in skip sensitivity, and (2) extra generation of output tokens. To address these, we propose LiteStage, a latency-aware layer skipping framework for multi-stage reasoning. LiteStage combines a stage-wise offline search that allocates optimal layer budgets with an online confidence-based generation early exit to suppress redundant decoding. Experiments on three benchmarks, e.g., OBQA, CSQA, and StrategyQA, show LiteStage outperforms prior training-free layer skipping methods.
