---
title: "PRISM: Causal Counterfactual Minimization of Agent Tool Privileges via Information Bottleneck Role Induction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11539"
tags: ["PRISM", "MCP权限", "因果反事实"]
---

# PRISM: Causal Counterfactual Minimization of Agent Tool Privileges via Information Bottleneck Role Induction

PRISM用沙盒干预学习工具反事实必要性并经信息瓶颈归纳角色，每角色授权工具减少78.3%、任务成功率78.2%。

[阅读原文](https://arxiv.org/abs/2611.11539)

## 内容

arXiv:2611.11539v1 Announce Type: cross
Abstract: This paper shifts the object of role engineering from human users to large language model (LLM) agents, and proposes PRISM to address the over-authorization that arises when an agent obtains full tool privileges through the Model Context Protocol (MCP). PRISM formulates whether a tool is necessary for a task as an intervenable causal proposition, and applies structured interventions in a sandbox to learn a counterfactual necessity model. It then compresses trajectories into discrete latent variables through an information bottleneck, and determines the number of roles from the knee of the rate-distortion curve. Finally, it formalizes pruning as a bilevel Stackelberg game, in which a generative flow network samples diverse near-optimal solutions. On three public benchmarks, AgentDojo, $\tau$-bench and ToolEmu, PRISM compresses the number of authorized tools per role by 78.3%, attains a task success rate of 78.2%, reaches a counterfactual necessity accuracy of 88.7%, and lowers the blast radius to 15.9%.
