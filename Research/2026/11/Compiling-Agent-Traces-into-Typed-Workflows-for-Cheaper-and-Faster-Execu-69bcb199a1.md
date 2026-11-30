---
title: "Compiling Agent Traces into Typed Workflows for Cheaper and Faster Execution of Recurring Tasks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36322"
tags: ["Agent轨迹编译", "类型化工作流", "AppWorld"]
---

# Compiling Agent Traces into Typed Workflows for Cheaper and Faster Execution of Recurring Tasks

论文把成功Agent轨迹编译为含执行、决策、生成三类节点的类型化工作流图，AppWorld上成本降98倍、单次运行快76倍，31-50次执行即回本。

[阅读原文](https://arxiv.org/abs/2611.36322)

## 内容

arXiv:2611.36322v1 Announce Type: new
Abstract: LLM agents solve a wide range of digital tasks, and benchmarks now report high success on requests that span several applications and many steps. However, much of that work is repetitive: a user asks for the same kind of change again and again, such as moving an alarm or rescheduling a meeting, with different data but a familiar procedure. Running the full agent for every instance is therefore expensive. To this aim, we propose an intermediate representation for such workflows: a directed graph whose nodes fall into three categories by output space, EXECUTE for computation and tool calls, DECIDE for one bounded choice over candidates the graph declares, and GENERATE for the open-ended rest. The idea is that a compiler agent takes the successful traces and compiles them into such a representation. An engine then runs the graph, calling a model only where a node declares one, so a deployment keeps neither the agent loop nor its context. We evaluate on AppWorld, compiling from one agent's traces and running the result on held-out instances. We show that the compiled workflows solved all instances at 98 times lower cost and 76 times faster per run. Compiling a workflow took three to five minutes and paid for itself after 31 to 50 executions.
