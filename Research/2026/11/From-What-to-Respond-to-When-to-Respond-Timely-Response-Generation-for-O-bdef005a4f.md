---
title: "From What to Respond to When to Respond: Timely Response Generation for Open-domain Dialogue Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2506.14285"
tags: ["Timer", "TimelyChat", "主动对话"]
---

# From What to Respond to When to Respond: Timely Response Generation for Open-domain Dialogue Agents

提出及时响应生成任务与TimelyChat基准，训练Timer代理预测响应时间窗并生成合时回复。

[阅读原文](https://arxiv.org/abs/2506.14285)

## 内容

arXiv:2506.14285v2 Announce Type: replace
Abstract: While research on dialogue response generation has primarily focused on generating coherent responses conditioning on textual context, the critical question of when to respond grounded on the temporal context remains underexplored. To bridge this gap, we propose the task of timely dialogue response generation and introduce the TimelyChat benchmark to evaluate two key aspects: response timing and time-conditioned responses. Additionally, we construct a large-scale training dataset by leveraging unlabeled event knowledge from a temporal commonsense knowledge graph and using a Large Language Model (LLM) to synthesize 55K event-driven dialogues. We then train Timer, a dialogue agent designed to proactively predict time intervals and generate timely responses that align with those intervals. Experimental results show that Timer outperforms instruction-tuned LLMs and other time-aware baselines on response timing and time-specificity in both turn-level and dialogue-level evaluations. We publicly release our data, model, and code.
