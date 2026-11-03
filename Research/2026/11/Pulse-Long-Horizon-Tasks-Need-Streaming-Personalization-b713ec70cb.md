---
title: "Pulse: Long-Horizon Tasks Need Streaming Personalization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00988"
tags: ["Pulse", "流式个性化", "长期记忆"]
---

# Pulse: Long-Horizon Tasks Need Streaming Personalization

提出Pulse流式个性化方法，独立记忆智能体在执行中适时干预，π-Bench达71.9%。

[阅读原文](https://arxiv.org/abs/2611.00988)

## 内容

arXiv:2611.00988v1 Announce Type: new
Abstract: Large language model agents increasingly undertake complex, long-horizon tasks that benefit from sustained personalized support through long-term memory. Existing memory-augmented methods retrieve and use memory primarily from the initial request, with limited awareness of ongoing execution and emerging personalization needs. Agents may therefore overlook user preferences and project constraints during multistep tasks. We propose Pulse, a streaming personalization method for long-horizon tasks. An independent, lightweight memory agent continuously monitors execution, identifies emerging personalization needs and potential preference conflicts, and uses user and project memories to provide targeted interventions at appropriate stages. Reinforcement learning optimizes when and how the memory agent intervenes, improving the timeliness and accuracy of personalized support. Pulse scores 71.9% on $\pi$-Bench and 46.4% on MCP-Persona, achieving the highest overall scores among the compared methods on both datasets while improving task execution efficiency.
