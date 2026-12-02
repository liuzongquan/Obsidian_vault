---
title: "MESH: Co-Evolving Beliefs and Solutions for Recursively Self-Improving Discovery"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00733"
tags: ["MESH", "信念引导搜索", "MLE-bench"]
---

# MESH: Co-Evolving Beliefs and Solutions for Recursively Self-Improving Discovery

提出MESH让候选解与显式信念共进化，在19个MLGym与MLE-bench任务中17个取得最佳分数。

[阅读原文](https://arxiv.org/abs/2612.00733)

## 内容

arXiv:2612.00733v1 Announce Type: new
Abstract: Language-model agents increasingly automate discovery by iteratively proposing, implementing, and evaluating candidate solutions. Each execution consumes part of a limited budget and reveals information about the task, and using this information to choose subsequent executions enables recursive self-improvement. An evaluation outcome not only measures the quality of a candidate but also provides evidence about the hypothesis that motivated it. However, existing tree-search agents rely primarily on scores and overlook how outcomes support or challenge the underlying hypotheses. To address this limitation, we propose MESH, a framework in which candidate solutions co-evolve with the explicit beliefs that direct them. At the high level, an agent maintains a global belief state of working hypotheses, each specifying a target candidate, a mechanism grounded in prior evidence, an intervention, and an expected outcome. At the low level, a search process develops candidate solutions. Beliefs compete for the execution budget according to the improvements they have produced. Each selected belief directs a bounded sequence of executions that iteratively apply and refine its intervention, allowing a promising idea to develop beyond a weak initial implementation. The high-level agent periodically revises all beliefs jointly based on the shared search history, so that even failed executions can refine, retarget, or replace hypotheses across the search. The resulting belief-guided recursive loop operates within a single discovery run and is grounded in realized progress rather than the agent's self-assessment. Experiments on 19 tasks from MLGym and MLE-bench show that MESH attains the best score on 17 of them, when compared with linear, tree-structured, and graph-structured search controllers under the same worker models and execution budgets.
