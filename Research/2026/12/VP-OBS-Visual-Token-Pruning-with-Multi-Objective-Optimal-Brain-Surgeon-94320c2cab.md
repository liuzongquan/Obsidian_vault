---
title: "VP-OBS: Visual Token Pruning with Multi-Objective Optimal Brain Surgeon"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03959"
tags: ["VP-OBS", "视觉token剪枝", "最优脑外科"]
---

# VP-OBS: Visual Token Pruning with Multi-Objective Optimal Brain Surgeon

VP-OBS将视觉token剪枝建模为选择与补偿耦合，Qwen3-VL-30B在50%保留率下TextVQA仅降0.36点。

[阅读原文](https://arxiv.org/abs/2612.03959)

## 内容

arXiv:2612.03959v1 Announce Type: new
Abstract: Visual token pruning reduces the prefill computation and KV-cache cost of multimodal language models, but selecting a compact subset alone does not account for changes in visual coverage and attention aggregation. We propose VP-OBS, which models visual token pruning as coupled selection and compensation through its structural correspondence with the deletion--compensation principle of Optimal Brain Surgeon (OBS). A shared reconstruction objective captures visual coverage, attention normalization, and the fixed-reference output response. For selection, conditional kernel coverage iteratively favors information not yet represented by the retained tokens and reduces the influence of dense, redundant visual directions. For compensation, a bound-constrained quadratic program computes positive reweighting coefficients that adjust attention contributions while preserving the original retained embeddings. We evaluate VP-OBS across model families, model sizes, and visual-token retention rates, with task comparisons and targeted analyses of selection and compensation. On Qwen3-VL-30B-A3B, VP-OBS achieves 84.36% TextVQA accuracy at 50% visual-token retention, compared with 84.72% for the dense model, and 88.01% POPE F1 at 25% retention, compared with 88.60% for the dense model. These results highlight the value of coupling token selection and compensation through a shared reconstruction objective for retaining useful visual information under limited token budgets.
