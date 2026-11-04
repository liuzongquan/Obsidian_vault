---
title: "From AutoResearch to Continual AutoResearch: Do Agents Learn Across Tasks?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05108"
tags: ["持续研究Agent", "经验迁移", "记忆消融"]
---

# From AutoResearch to Continual AutoResearch: Do Agents Learn Across Tasks?

提出持续AutoResearch环境对比持久与重置会话，发现保留状态提升五个代理的研究效率但未稳定改善最终解。

[阅读原文](https://arxiv.org/abs/2611.05108)

## 内容

arXiv:2611.05108v1 Announce Type: new
Abstract: Autoresearch has shown that agents can autonomously write code, run experiments, and iteratively improve machine learning solutions. Yet most evaluations start a new agent session from scratch for each new problem, making them costly and leaving unclear whether agents can retain and apply prior insights when adapting to new tasks. We introduce CONTINUAL AUTORESEARCH, an open-ended environment that compares persistent and reset instances of the same agent under matched task streams, data, and time budget. Continual AutoResearch covers nine task families, spanning synthetic tasks, symbolic regression, time-series forecasting, and tabular AutoML. Across five frontier agents, we measure first-solution quality, research efficiency, and final held-out performance. To distinguish insight transfer from session continuity, we run a memory ablation that vary what information agents retain from prior tasks. We show that persistent state improves research efficiency of all five agents, allowing them to find stronger solutions sooner. However, these gains do not consistently translate into better final solutions. Overall, our findings suggest that retaining experience and utilizing it effectively are distinct capabilities.
