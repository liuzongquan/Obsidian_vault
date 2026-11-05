---
title: "Learning When Human Decisions Matter: Executor-Relative Consultation Value for LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05814"
tags: ["CVD", "人工咨询价值", "预算分配"]
---

# Learning When Human Decisions Matter: Executor-Relative Consultation Value for LLM Agents

提出咨询价值蒸馏CVD，用蒙特卡洛执行器回报离线估计并蒸馏，实现预算受限的人工咨询分配。

[阅读原文](https://arxiv.org/abs/2611.05814)

## 内容

arXiv:2611.05814v1 Announce Type: cross
Abstract: Large language models increasingly automate complex tasks, but human decision capacity does not scale with their capabilities. In many applications, humans remain essential for providing private context, authority, or judgments unavailable to the agent. We formulate human decision capacity allocation: given multiple consultation opportunities and a limited budget, at which decisions should an LLM agent consult a human? The central challenge is estimating consultation value, which is executor-dependent because the same human input may benefit different downstream agents differently. We introduce Consultation Value Distillation (CVD), which estimates consultation values offline using Monte Carlo executor rollouts and distills these values into lightweight predictors for budgeted allocation, requiring no rollout-based value estimation at deployment. Across five batch and three sequential settings with two frontier executors, CVD improves allocation through joint and continuation-aware value learning, while independent consultation values remain competitive in several settings. CVD also broadly outperforms direct prompting and Value of Information where applicable, remains robust with substantially less rollout supervision, and enables nearly lossless approximate allocation at low search cost.
