---
title: "MExAS: Measuring Exhaustive Agentic Search"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41869"
tags: ["MExAS", "穷尽检索", "智能体评测"]
---

# MExAS: Measuring Exhaustive Agentic Search

发布MExAS穷尽检索基准，顶级智能体Opus 5.5仅64.4% F1，且常不承认结果不完整。

[阅读原文](https://arxiv.org/abs/2611.41869)

## 内容

arXiv:2611.41869v1 Announce Type: new
Abstract: Language model-powered agents have become a popular approach to querying document corpora, providing users with easy access to vast amounts of data. However, prior work on agentic search has largely overlooked the problem of exhaustive search: identifying every relevant answer within a large-scale corpus. This setting is particularly important in high-stakes domains such as law and medicine, where failing to retrieve even a single relevant legal case or treatment option can have serious consequences. To address this gap, we introduce MExAS, a benchmark for systematically evaluating the exhaustive search capabilities of agents. MExAS introduces exhaustive search tasks over 10 corpora in fact-checking, programming, law, and medicine. Using MExAS, we evaluate the performance of frontier search agents built with the Codex and Claude Code harnesses. Our results show that all agents struggle on exhaustive search tasks, with the top performing Opus 5.5 reaching just 64.4% F1. Importantly, our analysis reveals misleading behavior, as Codex agents rarely acknowledge that their results may be incomplete even when reviewing less than 50% of the corpus. These findings underscore the limitations of existing agents in tackling exhaustive search tasks. Our codebase and data are publicly available at: https://huggingface.co/datasets/CogComp/MExAS
