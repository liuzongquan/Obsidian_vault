---
title: "VERVE: Verified Visual Search"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00589"
tags: ["VERVE", "视觉搜索", "幻觉抑制"]
---

# VERVE: Verified Visual Search

提出VERVE框架与VERVE-MCQ基准，用GRPO训练模型先验证目标是否存在，减少视觉搜索中的幻觉。

[阅读原文](https://arxiv.org/abs/2612.00589)

## 内容

arXiv:2612.00589v1 Announce Type: new
Abstract: Recent visual search methods improve perception in high-resolution images, but these gains can come at a cost: reduced ability to recognize when no target satisfies the query (hallucination). We introduce Verified Visual Search (VERVE), a framework for measuring and mitigating this perception-hallucination trade-off. Our VERVE-MCQ benchmark pairs positive visual search queries with minimally edited negative counterparts for which no matching target exists, testing both target identification and query verification. We find that state-of-the-art visual search methods surprisingly underperform their own base models on VERVE-MCQ. To diagnose the root cause, VERVE-Binary simplifies the queries into a yes/no task. Yet the failure persists for open methods, indicating a broader loss of discriminativeness. To tackle this, we propose VERVE-Train, a GRPO-based method that trains models to verify rather than assume target existence, adding negative queries (plain mode) and further on-policy self-verification rewards (OPSV mode). Notably, our trained Qwen3.5-9B surpasses Gemini-3.7-Flash by 13.8% on VERVE-MCQ. Crucially, VERVE-Train effectively reduces hallucinations across six benchmarks and remains competitive on eight perception benchmarks. Furthermore, these improvements broadly extend to seven external benchmarks across tasks, domains, and modalities. Code and data are available at our project page: https://sean-xr.github.io/verve\_project/.
