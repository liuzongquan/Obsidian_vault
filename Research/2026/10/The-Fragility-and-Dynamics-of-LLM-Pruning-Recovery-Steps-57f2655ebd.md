---
title: "The Fragility and Dynamics of LLM Pruning-Recovery Steps"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15574"
tags: ["剪枝恢复", "指令跟随", "能力崩溃"]
---

# The Fragility and Dynamics of LLM Pruning-Recovery Steps

研究LLM结构剪枝与恢复阶段的相互作用，发现指令跟随能力最先崩溃。

[阅读原文](https://arxiv.org/abs/2610.15574)

## 内容

arXiv:2610.15574v1 Announce Type: new
Abstract: Structural pruning followed by a recovery stage is the standard recipe for compressing large language models (LLMs), yet the two stages are typically designed and tuned in isolation. In this work, we study how their interaction shapes the compressed model, sweeping ordering, the data that drives each stage, and the alignment of their training objectives. We find that instruction-following is the first capability to collapse under pruning, well before knowledge, reasoning, or core language modeling, and that much of the pruning in-domain loss is likely not knowledge loss but a domain-agnostic failure to respond coherently to the prompt. We find in our setting that in-domain data is the strongest pruning signal, whereas instruction-style data recovers the most. Stage order matters little, but only marginally. We further analyze how the importance ranking drifts before and after pruning. Together these results give practitioners a concrete recipe for composing pruning and recovery.
