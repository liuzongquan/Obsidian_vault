---
title: "Unlocking Structured Pruning for Reasoning Language Models via Attention-Preserving MLP Trimming"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19121"
tags: ["LayerTrim", "结构化剪枝", "推理模型"]
---

# Unlocking Structured Pruning for Reasoning Language Models via Attention-Preserving MLP Trimming

提出免训练结构化剪枝LayerTrim，保留注意力与深度仅裁剪MLP特征，平均准确率最多超RESP 21.4个百分点。

[阅读原文](https://arxiv.org/abs/2610.19121)

## 内容

arXiv:2610.19121v1 Announce Type: cross
Abstract: Structured pruning reduces LLM inference costs by removing model components to produce smaller dense models. However, existing methods can cause reasoning performance to collapse on long-form reasoning tasks such as AIME. We propose \textit{LayerTrim}, a training-free structured pruning method that identifies redundant decoder layers and selectively trims their MLP features while preserving attention and decoder depth. LayerTrim is the first training-free structured pruning method designed to preserve long-form reasoning without gradients or recovery training. Across three reasoning language models and five benchmarks, LayerTrim outperforms existing structured pruning methods in most evaluated settings, improving average accuracy by up to 21.4 percentage points over RESP. On \texttt{Qwen3-14B}, LayerTrim achieves 1.24$\times$ faster prefill and 19.7\% lower peak GPU memory than the dense model, while better preserving reasoning ability. It also achieves the shortest average generation length among evaluated pruned models, while retaining the highest average accuracy. These results demonstrate that LayerTrim improves reasoning efficiency through both structural compression and reduced token generation.
