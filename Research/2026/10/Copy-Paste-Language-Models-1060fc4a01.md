---
title: "Copy-Paste Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19247"
tags: ["Copy-Paste LM", "复制头", "预训练效率"]
---

# Copy-Paste Language Models

提出Copy-Paste语言模型，在LM头外增加轻量复制头，在135M到1.7B参数规模上均提升训练效率与下游性能，且训练与推理开销可忽略。

[阅读原文](https://arxiv.org/abs/2610.19247)

## 内容

arXiv:2610.19247v1 Announce Type: new
Abstract: Transformers are intuitively considered to be efficient at copying from their inputs. We actually show that the ability of LLMs to copy in context can be improved through explicit modeling. We propose Copy-Paste Language Models (CPLMs), which add a lightweight Copy-Paste head to the conventional language modeling (LM) head. CPLMs improve training efficiency, downstream performance, and offer new operating points in long-context and retrieval setups. We validate our approach by pretraining models from 135M to 1.7B parameters, showing improvements across all scales and backbones with negligible training and inference overheads. We explain the success of CPLMs by showing that they partially mitigate the LM head gradient bottleneck through an alternative gradient path.
