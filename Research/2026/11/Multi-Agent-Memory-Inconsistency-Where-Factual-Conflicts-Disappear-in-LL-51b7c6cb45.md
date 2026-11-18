---
title: "Multi-Agent Memory Inconsistency: Where Factual Conflicts Disappear in LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22245"
tags: ["多Agent记忆", "事实冲突", "委派"]
---

# Multi-Agent Memory Inconsistency: Where Factual Conflicts Disappear in LLM Agents

论文构建多Agent记忆不一致基准，发现强制委派使冲突主张检索率升至68.7%但检出率反降至13.2%。

[阅读原文](https://arxiv.org/abs/2611.22245)

## 内容

arXiv:2611.22245v1 Announce Type: new
Abstract: Multi-agent delegation lets LLM systems distribute evidence collection across workers with separate contexts. This creates a consistency challenge: facts retrieved by workers may be missing from the evidence available to the lead for a joint conclusion. We introduce a benchmark and evidence-flow profiler for studying multi-agent memory inconsistency through controlled factual conflicts in Harvey LAB document-review tasks. Pooled across three models with comparable generation spending, requiring delegation increases retrieval of both conflicting claims from 50.2% to 68.7% relative to single-agent execution, yet conflict detection falls from 16.2% to 13.2%. Within this setting, workers report both claims for only 35.2% of retrieved pairs, and pooled matched comparisons show higher detection than single-agent execution when one worker reads both claims but lower detection when the claims are split across workers. Worker-to-lead handoffs are a central target for improving conflict detection in multi-agent LLMs.
