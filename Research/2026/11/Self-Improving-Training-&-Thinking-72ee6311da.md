---
title: "Self-Improving Training & Thinking"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.21343"
tags: ["自改进训练", "后思考", "LLM预训练"]
---

# Self-Improving Training & Thinking

提出在预训练和中训练阶段引入强模型改写数据与评判 rollout，并用生成后推理提升推理和自评判。

[阅读原文](https://arxiv.org/abs/2601.21343)

## 内容

arXiv:2601.21343v5 Announce Type: replace-cross
Abstract: Large language models are classically trained in stages: pretraining on raw text followed by post-training for instruction following and reasoning. However, this separation creates a fundamental limitation: many desirable behaviors such as safety, factuality, overall generation quality, and reasoning ability are only added at a late stage, even though the patterns learned earlier strongly shape a model's capabilities. To tackle this issue, we introduce a new way to pretrain and mid-train models that incorporates these behaviors earlier. We utilize an existing strong, post-trained model to both rewrite data and to judge policy model rollouts, thus introducing thinking and reinforcement earlier in training. We further improve reasoning at all stages by introducing the concept of self-improving post-thinking: improving the model's reasoning and self-judging ability by reasoning after generation. In our experiments, we show these approaches can give strong gains across multiple axes.
