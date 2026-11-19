---
title: "Multi-Agent Memory Inconsistency: Where Factual Conflicts Disappear in LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22245"
tags: ["多Agent记忆", "事实冲突", "检出率"]
---

# Multi-Agent Memory Inconsistency: Where Factual Conflicts Disappear in LLM Agents

论文构建基准分析多Agent记忆不一致：委派使冲突事实检索率从50.2%升至68.7%，检出率从16.2%降至13.2%。

[阅读原文](https://arxiv.org/abs/2611.22245)

## 内容

arXiv:2611.22245v2 Announce Type: replace
Abstract: Multi-agent delegation lets LLM systems distribute evidence collection across workers with separate contexts. This creates a consistency challenge: facts retrieved by workers may be missing from the evidence available to the lead for a joint conclusion. We introduce a benchmark and evidence-flow profiler for studying multi-agent memory inconsistency through controlled factual conflicts in Harvey LAB document-review tasks. Pooled across three models with comparable generation spending, requiring delegation increases retrieval of both conflicting claims from 50.2% to 68.7% relative to single-agent execution, yet conflict detection falls from 16.2% to 13.2%. Within this setting, workers report both claims for only 35.2% of retrieved pairs, and pooled matched comparisons show higher detection than single-agent execution when one worker reads both claims but lower detection when the claims are split across workers. Worker-to-lead handoffs are a central target for improving conflict detection in multi-agent LLMs.
