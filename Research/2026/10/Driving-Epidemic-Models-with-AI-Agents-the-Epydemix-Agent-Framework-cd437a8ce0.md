---
title: "Driving Epidemic Models with AI Agents: the Epydemix Agent Framework"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.28692"
tags: ["Epydemix", "疫情建模", "Agent框架"]
---

# Driving Epidemic Models with AI Agents: the Epydemix Agent Framework

Epydemix Agent框架为随机传染病建模库加上模型发现、校验、执行与可审计输出，多数任务减少轮次与成本。

[阅读原文](https://arxiv.org/abs/2609.28692)

## 内容

arXiv:2609.28692v2 Announce Type: replace
Abstract: Artificial Intelligence agents based on large language models provide convenient natural language interfaces to scientific software, but reliability is not automatic. Here we introduce the Epydemix Agent Framework, an additive layer over Epydemix, an open-source Python library for stochastic compartmental epidemic modeling. The framework extends the library with four capabilities to facilitate interaction with an AI agent: discovery of available models and parameters, preventive validation of a declarative scenario specification, execution through tested library code, and inspectability of results. These capabilities let an agent handle the entire modeling process, from the natural-language description of the scenario to quantitative results, figures, and interpretation of findings without writing custom code. Each step reads input files and saves results in a separate output bundle, making the process auditable and reproducible. First, we show the end-to-end workflow with a case study comparing vaccination strategies for a novel respiratory virus. Second, we assessed the framework across 50 agent sessions and five modeling tasks by comparing the agent use of the framework against the direct use of the Python interface. The framework reduced turns, output tokens, and cost on most tasks, unless it trades resources for per-point reproducibility.
