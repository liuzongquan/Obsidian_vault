---
title: "Architectural Limits on Working Memory Make LLMs More Human-Like"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04579"
tags: ["工作记忆", "注意力头剪枝", "人类相似性"]
---

# Architectural Limits on Working Memory Make LLMs More Human-Like

通过降低隐维度与剪枝注意力头限制LLM工作记忆，头剪枝使句子理解更接近人类。

[阅读原文](https://arxiv.org/abs/2612.04579)

## 内容

arXiv:2612.04579v1 Announce Type: new
Abstract: Large language models (LLMs) consistently outperform humans on tasks that strain working memory, a gap commonly attributed to their far larger working memory capacity. To test this hypothesis, we apply interventions to components of the LLM architecture that target working memory: reducing the hidden dimension to limit storage, and pruning attention heads to limit processing. On classic working memory tasks, both interventions reduce performance significantly, compared to a control intervention. On sentence comprehension tasks, attention head pruning selectively impairs comprehension of sentences that strain working memory, relative to sentences that are difficult for reasons unrelated to working memory, and relative to reducing the hidden dimension and our control intervention. We collect new human comprehension data and show that head pruning brings model comprehension accuracy closer to humans, but none of our interventions significantly improves the ability to predict human reading times.
