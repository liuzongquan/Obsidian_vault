---
title: "TokenGate: Adapting LLMs for Fast and Memory-Efficient Prefill with Learned Token Pruning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26754"
tags: ["TokenGate", "token剪枝", "prefill加速"]
---

# TokenGate: Adapting LLMs for Fast and Memory-Efficient Prefill with Learned Token Pruning

提出TokenGate，可学习token剪枝，prefill首token时间快1.4–11.3倍、峰值内存降1.5–3.4倍。

[阅读原文](https://arxiv.org/abs/2610.26754)

## 内容

arXiv:2610.26754v1 Announce Type: cross
Abstract: Expert human readers process large inputs (e.g., code repositories and long documents) by skimming to closely read only what matters. On the other hand, language models process all input tokens through each model layer, resulting in significant processing costs for long-context inputs. We introduce TokenGate, a small, drop-in component that extends existing trained models to enable end-to-end learnable token pruning over long-context inputs for fast and memory-efficient prefill. To enable end-to-end learning despite the non-differentiable top-K operator for token pruning, we introduce token-gated attention, a mechanism inspired by Mixture-of-Experts that re-weights attention logits using token importance scores. Across diverse tasks, TokenGate achieves $1.4$-$11.3\times$ faster time-to-first token (TTFT) and $1.5$-$3.4\times$ lower peak memory at no accuracy degradation for prefill in transformers. Compared to the best-performing prior methods for token-pruning, TokenGate gives up to $6.4\times$ faster prefill and $2\times$ lower peak memory. TokenGate natively extends both standard transformers (e.g., Qwen3) and hybrid-attention models (e.g., Qwen3.5) with simple lightweight adaptation comparable to standard parameter-efficient fine-tuning. We make our code available at: https://github.com/tokengate-models/TokenGate.
