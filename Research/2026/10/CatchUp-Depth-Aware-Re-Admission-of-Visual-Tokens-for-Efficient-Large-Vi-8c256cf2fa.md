---
title: "CatchUp: Depth-Aware Re-Admission of Visual Tokens for Efficient Large Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23324"
tags: ["CatchUp", "视觉token", "免训练推理"]
---

# CatchUp: Depth-Aware Re-Admission of Visual Tokens for Efficient Large Vision-Language Models

提出免训练框架CatchUp做深度感知视觉token再准入，64 token预算下保留92.17%性能并降低8%端到端延迟。

[阅读原文](https://arxiv.org/abs/2610.23324)

## 内容

arXiv:2610.23324v1 Announce Type: new
Abstract: Large Vision-Language Models (LVLMs) repeatedly process hundreds of visual tokens across decoder layers, incurring substantial computation and memory costs. Existing inference-time visual token pruning methods often irreversibly remove low-ranked tokens, although the set of visual tokens receiving high query-conditioned attention can change across decoder depth. Recoverable routing preserves skipped tokens for later reconsideration, but re-admits them with stale representations after bypassing intermediate transformations. We further find that replacing stale re-admitted states with their current-depth oracle states from a full-token reference trajectory substantially improves grounding performance. We therefore propose CatchUp, a training-free framework for depth-aware visual-token re-admission. CatchUp repeatedly re-evaluates query-conditioned visual relevance, processes only selected visual tokens through each decoder interval, and preserves deferred tokens for later re-admission. Upon re-admission, CatchUp approximates missed representation evolution using reference-to-current transition signals from semantically and spatially related visual tokens. Across three referring-expression grounding datasets and six multimodal benchmarks, CatchUp achieves the highest average relative retention in both benchmark groups at 64-, 128-, and 192-token budgets. At a 64-token budget with 88.9% fewer active visual tokens, CatchUp retains 92.17% of the full model's performance on average across six multimodal benchmarks while reducing end-to-end latency by 8.0%. Code is available at https://github.com/pej0918/CatchUp
