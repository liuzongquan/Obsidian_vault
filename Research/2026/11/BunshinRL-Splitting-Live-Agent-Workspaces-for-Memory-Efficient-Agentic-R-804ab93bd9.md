---
title: "BunshinRL: Splitting Live Agent Workspaces for Memory-Efficient Agentic RL"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10453"
tags: ["BunshinRL", "智能体RL", "内存优化"]
---

# BunshinRL: Splitting Live Agent Workspaces for Memory-Efficient Agentic RL

BunshinRL通过工作区共享、工具前缀缓存与投机执行降低智能体RL内存。

[阅读原文](https://arxiv.org/abs/2611.10453)

## 内容

arXiv:2611.10453v1 Announce Type: new
Abstract: Agentic reinforcement learning (RL) rollouts interleave model reasoning with tool calls in persistent workspaces. Scaling these rollouts incurs substantial memory costs for concurrent environments, while slow tool calls delay entire rollout batches. We present BunshinRL, an agentic RL rollout system that exploits shared environment state and recurring tool calls through three techniques: memory sharing across environments, tool-prefix caching, and speculative tool execution. These techniques build on BunshinFork, a novel live whole-workspace forking mechanism for containers. BunshinFork reconstructs process trees, shares memory copy-on-write, and preserves file, communication, and GUI state, enabling cached-state reuse and rollback after incorrect speculation. We implement BunshinRL and BunshinFork through Linux kernel module and CRIU modifications. BunshinRL reduces peak memory by up to 43%, total memory consumption by up to 51%, and end-to-end rollout latency by 23%.
