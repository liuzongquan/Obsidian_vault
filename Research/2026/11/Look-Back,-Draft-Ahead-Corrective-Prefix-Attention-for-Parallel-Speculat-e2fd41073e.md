---
title: "Look Back, Draft Ahead: Corrective Prefix Attention for Parallel Speculative Decoding"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31112"
tags: ["CPA", "投机解码", "并行草稿"]
---

# Look Back, Draft Ahead: Corrective Prefix Attention for Parallel Speculative Decoding

提出纠正性前缀注意力CPA改进并行投机解码，在Qwen3-4B/8B上验证轮次多接受13-15%token，平均加速最高3.37倍。

[阅读原文](https://arxiv.org/abs/2611.31112)

## 内容

arXiv:2611.31112v1 Announce Type: new
Abstract: Parallel speculative decoders propose an entire token block at once, yet one early inconsistency can cause the target to reject its remaining suffix. We introduce Corrective Prefix Attention (CPA), which combines prefix-aware selection with autoregressive supervision to improve these parallel drafts. CPA lets each candidate attend to earlier choices within the block. Fixed candidate shortlists allow all pairwise interactions to be computed before selection, reducing the sequential walk to table lookups, accumulation and lightweight scoring rather than repeated neural evaluations. An auxiliary autoregressive loss trains the shared backbone on clean prefixes without adding an inference pass. Across eight math, code and dialogue benchmarks with Qwen3-4B and Qwen3-8B targets on Ascend NPUs, CPA commits 13--15\% more tokens per verification round than DSpark and 25--26\% more than DFlash. Its mean speedups reach $3.35\times$ and $3.37\times$ under greedy decoding and $2.86\times$ under sampling for both targets. Ablations support both components, while capacity sweeps demonstrate that greater acceptance alone does not guarantee faster decoding. These results motivate correcting parallel proposals with causal information while keeping sequential computation inexpensive.
