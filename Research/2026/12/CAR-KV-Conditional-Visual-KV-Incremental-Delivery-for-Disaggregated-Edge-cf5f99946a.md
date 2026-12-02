---
title: "CAR-KV: Conditional Visual KV Incremental Delivery for Disaggregated Edge VLM Serving"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01105"
tags: ["CAR-KV", "VLM边缘服务", "KV缓存"]
---

# CAR-KV: Conditional Visual KV Incremental Delivery for Disaggregated Edge VLM Serving

提出CAR-KV免训练视觉KV增量传输框架，跨轮复用缓存；实验传输降40.74%、内存降89.3%。

[阅读原文](https://arxiv.org/abs/2612.01105)

## 内容

arXiv:2612.01105v1 Announce Type: new
Abstract: Disaggregated vision-language model (VLM) serving over bandwidth-limited edge networks incurs substantial inter-node key-value (KV) transfer overhead and decoding-node memory pressure due to large visual KV caches. Existing visual KV eviction methods rank KV entries by static importance scores, overlooking semantic redundancy among retained entries. In multi-turn conversations, this forces a rigid trade-off between repeated KV re-transmission and coarse-grained cache retention, severely straining limited edge bandwidth and decoding memory. To overcome these limitations, we shift from static per-request eviction to state-aware KV selection and cross-turn reuse. Within each request, Conditional Attention Reconstruction (CAR) iteratively selects visual KV entries based on their marginal attention-reconstruction gain conditioned on already retained states, dynamically adapting candidate priorities as the retained set grows. Across multi-turn queries sharing a visual prefix, Task-Conditional KV Reuse (TCR) builds directly upon this selection by reusing valid KV states already cached at the decoding node and transmitting only missing task-relevant entries, reconstructing exact task-specific KV views without additional approximation. Together, these mechanisms form CAR-KV, a training-free framework for incremental KV cache delivery. Experiments on Qwen2.5-VL-7B and LLaVA-NeXT-7B across four visual question-answering benchmarks show that CAR-KV improves accuracy under tight KV budgets, gaining up to 3.26 points over TGV-KV. Across multi-turn queries over shared visual contexts, TCR cuts cumulative logical KV transfer by up to 40.74% while preserving exact decoding outputs. System prototypes further achieve up to 973 ms in median follow-up latency savings over independent sparse-KV delivery and reduce persistent KV memory by 89.3% relative to dense prefix reuse.
