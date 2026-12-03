---
title: "s$^3$: Simple Scaling of Swarms via Cooperative Multi-agent RL"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08615"
tags: ["s^3", "多智能体RL", "涌现分工"]
---

# s$^3$: Simple Scaling of Swarms via Cooperative Multi-agent RL

提出s^3多智能体强化学习，让智能体自学工作与共享节奏，2倍规模下解决协调问题提升25倍。

[阅读原文](https://arxiv.org/abs/2611.08615)

## 内容

arXiv:2611.08615v2 Announce Type: replace-cross
Abstract: Groups can achieve more than individuals in the same amount of time, but only if their members coordinate: they must decide who works on what and what to share. However, this organization in multi-agent systems today usually comes from arbitrary, static harnesses designed a priori without adapting to agent behaviors or task specifications. We ask whether agents can instead learn to organize themselves. We introduce s$^3$, the first multi-agent reinforcement learning method in which agents decide for themselves how long to work alone and when to share findings or read teammates' messages, with no predefined organization or roles. Our s$^3$ agents learn to take different approaches, read each other's work, exhibit emergent roles that complement each other in the swarm, and generalize to bigger teams. We study both coordination, where agents must combine private information, and parallel exploration, where sharing discoveries can make search more efficient. With matched training and inference budgets, s$^3$, swarms evaluated with twice as many agents as in training solve over 25$\times$ more coordination problems than the strongest baseline, and in exploration, communicating agents reduce repeated work by nearly 50% and outperform best-of-N by up to 9.4 percentage points. Rather than being designed in advance, s$^3$ enables organization to emerge from a shared goal. This opens the door to capable systems built from many models that learn to work together.
