---
title: "Muffin - A Shared Memory Buffer for Asynchronous AI Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31355"
tags: ["Muffin", "共享内存缓冲", "异步Agent"]
---

# Muffin - A Shared Memory Buffer for Asynchronous AI Agents

提出Muffin异步多智能体框架，用共享内存缓冲区交换中间发现，20项基准中17项最优，精度提升19.2点且token用量减少77.4%。

[阅读原文](https://arxiv.org/abs/2610.31355)

## 内容

arXiv:2610.31355v1 Announce Type: new
Abstract: The rise of Agentic AI systems has changed the landscape of artificial intelligence by enabling strong reasoning capabilities through specialized multi-agent interaction with structured self-reflection. However, in target-driven reasoning tasks, single- and multi-agent systems are often on par in terms of performance gains. A major challenge is that failures often arise from an ineffective exchange of critical information during inter-agent interaction and coordination. Different from existing multi-agent debate paradigms that rely on synchronous turn-taking and sharing information across different agents, we propose an inter-agent protocol based on shared Memory bUFFer INference - referred to as MUFFIN - in an asynchronous agentic framework. In the first step, an orchestrator routes queries based on their reasoning demands and delegates demanding ones to a multi-agent setting, where a shared memory buffer provides asynchronous exchange of intermediate findings while an agent's private reasoning remains local. Our experiments show that our framework Muffin outperforms established competitors, achieving the best accuracy in 17 out of 20 of our benchmark settings, and provides a better quality-cost trade-off than multi-agent debate: Muffin improves accuracy by 19.2 accuracy points while using 77.4% fewer tokens, without requiring full-trace sharing.
