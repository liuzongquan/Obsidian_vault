---
title: "When Faster Decisions Do Not Make Better Agents: An Empirical Study of Jev in Agent Workflows"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13092"
tags: ["Jev", "智能体工作流", "决策成本"]
---

# When Faster Decisions Do Not Make Better Agents: An Empirical Study of Jev in Agent Workflows

在ALFWorld与AndroidWorld共4500次任务执行中评估Jev对智能体工作流的影响，发现决策成本与延迟显著下降但任务成功率在移动端智能体上明显下滑，单次成功成本反升。

[阅读原文](https://arxiv.org/abs/2610.13092)

## 内容

arXiv:2610.13092v1 Announce Type: new
Abstract: AI agents depend on repeated decisions to accomplish tasks, with large language models (LLMs) commonly serving as their core decision makers. The recent emergence of Jev offers an opportunity to make these decisions faster and at lower cost. However, it remains unclear whether such local savings can be translated into efficient and reliable task completion. In this paper, we investigate this efficiency transfer across five agents in two representative application settings, embodied tasks in ALFWorld and mobile app use in AndroidWorld. Across 4,500 task executions, we jointly evaluate task effectiveness, decision-level and task-level resource use, and execution behavior. Experimental results show that Jev integration substantially reduces decision cost and latency across all five agents, with task-level gains varying by workflow. Task success remains close to baseline levels on ALFWorld and declines more substantially in two mobile agents. Auxiliary reasoning and additional interactions absorb decision savings, while failed recovery and premature completion limit successful delivery. Mean cost per successful outcome increases in one agent even as spending per attempt falls. These findings highlight the importance of preserving progress, supporting recovery, and verifying completion when integrating efficient decision models into agent workflows. Their practical value should be assessed through successful task delivery, recovery behavior, and resources per delivered outcome.
