---
title: "What Does Multi-Turn Reinforcement Learning Really Improve in LLM Agents?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06483"
tags: ["多轮RL", "智能体", "BudgetMix"]
---

# What Does Multi-Turn Reinforcement Learning Really Improve in LLM Agents?

分析多轮智能体RL的收益依赖交互预算，提出BudgetMix训练以提升不同执行设置下的稳健性。

[阅读原文](https://arxiv.org/abs/2611.06483)

## 内容

arXiv:2611.06483v1 Announce Type: cross
Abstract: While multi-turn agentic reinforcement learning (RL) excels on long-horizon tasks, its performance gains remain highly sensitive to interaction constraints. Evaluating across sampling breadth $K$ and interaction depth $T$ via $Pass@(K,T)$, we show that trajectory-level RL advantages depend on sufficient turn budgets, diminishing significantly when budgets tighten. Besides, agentic RL does not uniformly elevate single-step decision quality; rather, its strength concentrates in error recovery and long-horizon resilience. To mitigate the deployment risks caused by this budget dependence, we provide a preliminary discussion on the benefits and limitations of process supervision signals and introduce BudgetMix RL as an alternative that varies interaction budgets during training. Experiments demonstrate that BudgetMix RL achieves robust performance across diverse execution settings. Project Page: https://rethinking-agentic-rl.github.io/
