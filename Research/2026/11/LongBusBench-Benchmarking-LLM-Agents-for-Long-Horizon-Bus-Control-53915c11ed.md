---
title: "LongBusBench: Benchmarking LLM Agents for Long-Horizon Bus Control"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35645"
tags: ["LongBusBench", "长程控制", "MEMBus"]
---

# LongBusBench: Benchmarking LLM Agents for Long-Horizon Bus Control

论文推出公交长程控制基准LongBusBench及记忆增强Agent MEMBus，在稳态与工况切换协议下验证选择性记忆更新对服务表现的帮助。

[阅读原文](https://arxiv.org/abs/2611.35645)

## 内容

arXiv:2611.35645v1 Announce Type: new
Abstract: Large language model (LLM) agents are increasingly capable of multi-step decision-making, yet their ability to sustain long-horizon control in real-world dynamic systems has received limited study. In public transit, control actions have delayed and interacting consequences: for example, bus holding changes vehicle headways and passenger queues, thereby altering the conditions encountered by subsequent vehicles and the future validity of past experience. We introduce LongBusBench, a data-grounded benchmark for evaluating LLM agents in long-horizon bus control under evolving operating conditions. We further propose MEMBus, a memory-augmented LLM agent that structures experience into episodic and procedural memories and selectively retrieves, consolidates, revises, and forgets information for transit control. Experiments across steady-state and shifting operating protocols compare MEMBus with memory-free LLM agents, alternative memory designs, and classical control baselines. Results show that operational memory improves public transit service, and that selective memory updating, suspension, and reactivation sustain control performance across shifting operating regimes. These results demonstrate how long-horizon public-transit control evaluates LLM agents in persistent operational systems. The benchmark will be open-sourced upon publication.
