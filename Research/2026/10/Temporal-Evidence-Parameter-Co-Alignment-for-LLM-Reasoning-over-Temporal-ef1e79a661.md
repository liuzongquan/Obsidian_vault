---
title: "Temporal Evidence-Parameter Co-Alignment for LLM Reasoning over Temporal Knowledge Graphs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28176"
tags: ["TEPCA", "时序知识图谱", "动态LoRA"]
---

# Temporal Evidence-Parameter Co-Alignment for LLM Reasoning over Temporal Knowledge Graphs

提出TEPCA框架，在证据层做时间约束的动态相关性路径剪枝，在参数层引入时间戳条件化的动态门控LoRA，在两个时序知识图谱基准上取得最优表现。

[阅读原文](https://arxiv.org/abs/2610.28176)

## 内容

arXiv:2610.28176v1 Announce Type: cross
Abstract: Large Language Models (LLMs) often struggle with temporally grounded reasoning because their static parametric memory is misaligned with the dynamic evolution of real-world knowledge. Although RAG and Parameter-Efficient Fine-Tuning (PEFT) provide practical ways to enhance LLMs, they remain insufficient for temporal reasoning. Existing retrieval methods typically prioritize semantic relevance while overlooking temporal validity, event order, and evolutionary dependencies, resulting in evidence that is relevant in isolation but temporally fragmented. Meanwhile, conventional PEFT methods usually employ fixed and input-agnostic low-rank updates, making it difficult to capture time-dependent entity semantics and relation drift. To address these limitations, we propose Temporal Evidence-Parameter Co-Alignment (TEPCA), a framework for LLM reasoning over TKGs. TEPCA aligns LLM reasoning with temporal knowledge at both the evidence and parameter levels. At the evidence level, it introduces time-constrained Dynamic Relevance-Guided Path (DRGP) pruning to preserve globally coherent temporal paths, together with Mutual-Information (MI)-based pruning to retain query-informative local facts under temporal constraints. At the parameter level, it integrates Dynamic-Gated LoRA (DG-LoRA), a timestamp-conditioned low-rank adaptation mechanism that dynamically modulates the effective adaptation subspace according to temporal context. This design enables LLMs to better capture fine-grained entity evolution and time-dependent relation semantics while preserving parameter efficiency. Experimental results on two TKG benchmarks demonstrate that TEPCA achieves state-of-the-art performance. Additional evaluations of DG-LoRA on eight commonsense QA datasets further verify its general input-adaptive capacity, scalability across LLM backbones, and interpretability.
