---
title: "StateLoop: Persistent State for Looped Transformers"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.35544"
tags: ["StateLoop", "循环Transformer", "持久状态"]
---

# StateLoop: Persistent State for Looped Transformers

提出为每个token维护额外持久状态的StateLoop，用学习门控控制状态保留与融合，降低Pile困惑度并提升八个零样本任务平均准确率。

[阅读原文](https://arxiv.org/abs/2610.35544)

## 内容

arXiv:2610.35544v1 Announce Type: new
Abstract: Looped Transformers offer a parameter-efficient approach to language modeling by repeatedly applying a shared backbone. Vanilla looped Transformers use each backbone output directly as the input to the next iteration. These outputs may contain information useful several iterations later, but retaining it across the loop depends entirely on the single hidden state. We introduce StateLoop, which maintains one additional persistent state per token to retain information across iterations. At each iteration, a learned gate controls how much of the previous state is retained and how much information from the backbone output is incorporated. The updated state is projected back and added to the backbone output for subsequent iterations and final prediction. This design reduces Pile perplexity and improves average accuracy across eight zero-shot tasks over Vanilla Looped. Its perplexity advantage over Vanilla Looped grows with trained loop depth, consistent with persistent state becoming increasingly useful as recurrent computation deepens.
