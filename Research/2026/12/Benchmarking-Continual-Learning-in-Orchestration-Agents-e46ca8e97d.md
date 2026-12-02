---
title: "Benchmarking Continual Learning in Orchestration Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00604"
tags: ["持续学习", "编排Agent", "基准"]
---

# Benchmarking Continual Learning in Orchestration Agents

提出Continual Orchestration Bench，测试Agent在重复跨服务工作流中学习并适应组织策略变化。

[阅读原文](https://arxiv.org/abs/2612.00604)

## 内容

arXiv:2612.00604v1 Announce Type: new
Abstract: Enterprise LLM agents complete requests by orchestrating across services that different teams own. Many of those requests repeat a similar workflow with different inputs, so an agent that continually learns from its past requests can complete tasks faster and more reliably. Meanwhile, service owners independently change the organizational rules governing these workflows, so agents must recognize when what they learned from earlier requests no longer applies and adapt. Recent benchmarks study continual learning in LLM agents or adaptation to evolving tools, but not a distinct, practically important challenge: learning to orchestrate repeated cross-service workflows while detecting changes in the organizational policies that govern them. To study this challenge, we introduce Continual Orchestration Bench, a benchmark that tests whether an agent can learn from repeated similar requests while adapting when service policies change. Built on AutomationBench, it covers eight enterprise workflow families with 128 validated requests. We compare a memoryless agent with memory methods based on in-context learning over past requests and on external memory, alongside a privileged control that retrieves the most relevant prior success. Across models, the memory methods we evaluate close at most 30% of the gap between the memoryless agent and maximum reward. The privileged control closes more than half of that gap, showing that current models can use relevant past experience when it is supplied; what is missing is a way to select and preserve that experience from the agent's own history. Yet even the privileged control's reward falls sharply when the policies change and does not regain its pre-change level within the evaluated requests, so reusing past experience is not enough. These results motivate continual-learning methods that can retain relevant past experience while adapting to policy changes.
