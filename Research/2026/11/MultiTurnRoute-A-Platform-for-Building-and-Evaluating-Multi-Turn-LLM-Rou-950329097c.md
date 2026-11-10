---
title: "MultiTurnRoute: A Platform for Building and Evaluating Multi-Turn LLM Routers"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10848"
tags: ["多轮路由", "CoR", "成本优化"]
---

# MultiTurnRoute: A Platform for Building and Evaluating Multi-Turn LLM Routers

提出多轮LLM路由平台MultiTurnRoute与Chain-of-Route算法，匹配最强模型质量所需成本最多降20.3%。

[阅读原文](https://arxiv.org/abs/2611.10848)

## 内容

arXiv:2611.10848v1 Announce Type: new
Abstract: In a multi-turn conversation, the choice of language model at one turn can affect which model should answer the next. The selected model's reply shapes the context for the next query, and its cached prompt prefix can reduce the cost of using that model again. We introduce MultiTurnRoute, a platform for building and evaluating multi-turn LLM routers. A shared interface gives built-in and user-defined routers the current query, dialogue history, and an estimate of each model's reusable prefix length. Our routing algorithm, Chain-of-Route (CoR), uses a learned gate over recent and recurrent dialogue history to predict response quality and estimates cost from each model's reusable prefix. MultiTurnRoute Arena ranks routers on recorded conversations and compares session quality and cost in interactive runs where a simulated user responds to each reply. On a benchmark drawn from WildChat and LMSYS-Chat-1M with per-turn quality annotations for five LLMs, CoR reduces the normalized cost required to match the strongest model's quality by up to 20.3% relative to the strongest routing baseline, while matching or improving peak response quality.
