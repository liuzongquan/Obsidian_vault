---
title: "Strategist: Evolving Reasoning with Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03618"
tags: ["Strategist", "推理策略进化", "元智能体"]
---

# Strategist: Evolving Reasoning with Agents

提出元智能体Strategist自动进化可复用推理策略库，30个基准中24个超越最强基线且推理成本低39%。

[阅读原文](https://arxiv.org/abs/2611.03618)

## 内容

arXiv:2611.03618v1 Announce Type: new
Abstract: A model is only half of an AI agent system. The other half is the inference strategy: the reasoning procedure that turns model calls into a response. Today that second half is written by hand, and the experience of building one strategy never carries to the next. We introduce Strategist, a meta-agent that evolves inference strategies across tasks. Each strategy is written as a blueprint,executable code that other strategies can reuse, and together the blueprints form a library. Given a task and a small development set, Strategist retrieves related blueprints, writes candidate strategies, tests them on real samples, and revises them from the results. Every candidate then enters the library, so later tasks build on earlier discoveries. On 30 benchmarks, Strategist beats the strongest baseline on 24 and matches its average accuracy (74.7% vs.74.0%) at 39% lower inference cost. Its strategies also transfer to unseen tasks and other models without further search. The part of an AI system that is not improved on its own now does.
