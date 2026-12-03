---
title: "Search-Based Context Engineering for AI Agents: Optimizing Token Usage and Task Performance"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02484"
tags: ["上下文工程", "NSGA-II", "Token节省"]
---

# Search-Based Context Engineering for AI Agents: Optimizing Token Usage and Task Performance

将Agent上下文工程建模为多目标搜索，事实核查场景Token用量降8%-27%且精度无显著损失。

[阅读原文](https://arxiv.org/abs/2612.02484)

## 内容

arXiv:2612.02484v1 Announce Type: cross
Abstract: LLM-based agents rely on tools to retrieve the information needed to solve complex tasks. However, every retrieved token enlarges the context, increasing cost and energy consumption. Context engineering addresses this trade-off, yet its design space is too large to explore manually, and existing search-based approaches optimize only isolated aspects of an agent rather than its entire context. To fill this gap, we approach context engineering as a multi-objective search problem and use NSGA-II with accuracy and token usage as objectives to simultaneously optimize an agent's system prompt, its tool-call budget, and the parameters controlling how much content its tools return. We evaluate our approach with two open-weight LLMs on fact verification and question-answering benchmarks against the baseline configuration. On fact verification, NSGA-II finds configurations that reduce token usage by 8%-27% without any significant loss in accuracy. On question answering, token usage is reduced by up to 23%, and in most cases NSGA-II again finds configurations that reduce token usage without sacrificing accuracy. These results show that search-based optimization is an effective approach to design agents that are both accurate and efficient.
