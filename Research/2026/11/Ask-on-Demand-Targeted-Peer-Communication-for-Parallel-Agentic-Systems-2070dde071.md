---
title: "Ask on Demand: Targeted Peer Communication for Parallel Agentic Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41378"
tags: ["AOD", "并行智能体", "同伴通信"]
---

# Ask on Demand: Targeted Peer Communication for Parallel Agentic Systems

提出按需提问AOD，让并行智能体在出现信息需求时定向求助同伴，AppWorld与WebShop上优于独立并行且成本更低。

[阅读原文](https://arxiv.org/abs/2610.41378)

## 内容

arXiv:2610.41378v1 Announce Type: new
Abstract: Parallel LLM agents tackle complex tasks by exploring multiple trajectories, yet useful discoveries remain isolated in individual execution histories. Existing sharing methods often select or summarize information before other agents' needs become clear, potentially overlooking details that become important later. We propose Ask on Demand (AOD), a communication framework that enables agents to seek targeted peer assistance when specific information needs arise. Upon an approved request, AOD retrieves relevant evidence from peer execution histories, selects a suitable peer, and generates a response tailored to the request. To determine when such assistance is worthwhile, we train a lightweight gate using paired team continuations, with supervision derived from final team outcomes and inference cost. Experiments on AppWorld and WebShop demonstrate that AOD consistently improves task performance over independent parallel execution while achieving lower inference cost than existing information-sharing baselines. These findings highlight the benefits of aligning peer communication with agents' evolving information needs to achieve more effective and efficient collaboration.
