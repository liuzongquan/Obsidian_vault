---
title: "RouterWorld: Scaling Conversational AI with Latency-Aware LLM Routing"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26511"
tags: ["RouterWorld", "LLM路由", "延迟感知"]
---

# RouterWorld: Scaling Conversational AI with Latency-Aware LLM Routing

发布RouterWorld路由基准，含37.1万单轮与7.6万多轮轨迹，强调延迟为首要指标。

[阅读原文](https://arxiv.org/abs/2610.26511)

## 内容

arXiv:2610.26511v1 Announce Type: cross
Abstract: Conversational AI systems built on Large Language Models (LLMs) require routing mechanisms that balance answer quality and response latency at scale. However, existing LLM routing benchmarks assume full observability of all candidate model outcomes, under-emphasize latency as a first-class metric, and fragment evaluation across heterogeneous protocols misaligned with real-world settings. We introduce RouterWorld, a comprehensive benchmark for LLM routing in conversational GenAI. RouterWorld unifies 371k single-turn responses and 76k multi-turn agentic trajectories, adopts natural user interactions with a standardized LLM-as-a-judge protocol, and decouples efficiency from transient pricing via hardware-grounded latency annotations. Crucially, RouterWorld formalizes routing under partial observability through two setups: Cold-Start, which restricts learning to sparse, static logs, and Voyager, which models continuous data streams where routing decisions shape future training distributions. Evaluating 13 routing baselines, we find that most routers over-emphasize accuracy while ignoring latency under partial observability. Code and benchmark data are publicly available.
