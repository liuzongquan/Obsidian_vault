---
title: "TabAgent: Distilling LLM Agent Components into Cheap Classifiers"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.16429"
tags: ["TabAgent", "分类器蒸馏", "Agent加速"]
---

# TabAgent: Distilling LLM Agent Components into Cheap Classifiers

论文提出 TabAgent，用文本表格分类器替代 Agent 闭环决策中的 LLM 调用，延迟降约 95%。

[阅读原文](https://arxiv.org/abs/2602.16429)

## 内容

arXiv:2602.16429v3 Announce Type: replace
Abstract: Agentic systems, AI architectures that autonomously execute multi-step workflows to achieve complex goals, are often built using repeated large language model (LLM) calls for closed-set decision tasks such as routing, shortlisting, gating, and verification. While convenient, this design makes deployments slow and expensive due to cumulative latency and token usage. We propose TabAgent, a framework for replacing generative decision components in closed-set selection tasks with a compact textual-tabular classifier trained on execution traces. TabAgent (i) extracts structured schema, state, and dependency features from trajectories (TabSchema), (ii) augments coverage with schema-aligned synthetic supervision (TabSynth), and (iii) scores candidates with a lightweight classifier (TabHead). On the long-horizon AppWorld benchmark, TabAgent maintains task-level success while eliminating shortlist-time LLM calls, reducing latency by approximately 95% and inference cost by 85-91%. Beyond tool shortlisting, TabAgent generalizes to other agentic decision heads, establishing a paradigm for learned discriminative replacements of generative bottlenecks in production agent architectures.
