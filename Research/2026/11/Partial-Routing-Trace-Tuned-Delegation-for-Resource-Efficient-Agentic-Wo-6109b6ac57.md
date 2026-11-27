---
title: "Partial Routing: Trace-Tuned Delegation for Resource-Efficient Agentic Workflows"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33402"
tags: ["部分路由", "子任务委派", "Agent工作流"]
---

# Partial Routing: Trace-Tuned Delegation for Resource-Efficient Agentic Workflows

论文提出部分路由，让前沿模型将合适子任务委派给廉价模型，在ViBench和Terminal-Bench上以更低成本提升表现。

[阅读原文](https://arxiv.org/abs/2611.33402)

## 内容

arXiv:2611.33402v1 Announce Type: new
Abstract: AI models vary enormously in capability and price. Model routing exploits this by sending easier tasks to cheaper models. However, a single agentic task often combines easy and difficult subtasks, making one model choice for the entire task inefficient. We introduce partial routing, which guides a frontier lead model to delegate suitable subtasks to a cheaper worker model. From both models' past runs, we identify recurring subtasks and measure each model's quality and cost on them. These measurements produce delegation guidance, with a parameter, $\delta$, controlling how much is delegated. The lead decides when and what to delegate during execution, without training either model. On held-out tasks from ViBench and Terminal-Bench 4.0, partial routing achieves higher mean task performance than the lead alone and task-level routing. With $\delta = 0.75$, it raises the lead's ViBench score from 70.2 to 78.5 at 19% lower cost, and its Terminal-Bench pass rate from 54% to 61% at similar cost. Giving the lead only the subtask breakdown, without a worker, also reduces cost on both benchmarks and raises the Terminal-Bench pass rate. These results show that analysis of past runs can support more efficient planning and more effective delegation, with little cost and implementation overhead.
