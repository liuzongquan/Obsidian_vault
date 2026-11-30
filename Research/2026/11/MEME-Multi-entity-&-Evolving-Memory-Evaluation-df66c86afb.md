---
title: "MEME: Multi-entity & Evolving Memory Evaluation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.12477"
tags: ["MEME", "记忆评测", "多实体更新"]
---

# MEME: Multi-entity & Evolving Memory Evaluation

发布MEME多实体演化记忆评测，六个记忆系统在依赖推理任务上平均准确率仅约3%与2%。

[阅读原文](https://arxiv.org/abs/2605.12477)

## 内容

arXiv:2605.12477v3 Announce Type: replace-cross
Abstract: LLM-based agents increasingly operate in persistent environments where they must store, update, and reason over information across many sessions. While prior benchmarks evaluate only single-entity updates, MEME defines six tasks spanning the full space defined by the multi-entity and evolving axes, including three not scored by prior work: Cascade and Absence (dependency reasoning) and Deletion (post-removal state). Evaluating six memory systems spanning three memory paradigms on 100 controlled episodes, we find that all systems collapse on dependency reasoning under the default configuration (Cascade: 3%, Absence: 2% in average accuracy) despite adequate static retrieval performance. Prompt optimization, deeper retrieval, reduced filler noise, and most stronger LLMs fail to close this gap. The largest gain comes from a file-based agent paired with Claude Opus 4.7 as its internal LLM, which partially closes the gap at roughly 23x the baseline cost. Code and data are available on the project page: https://seokwonjung-jay.github.io/meme-eval/
