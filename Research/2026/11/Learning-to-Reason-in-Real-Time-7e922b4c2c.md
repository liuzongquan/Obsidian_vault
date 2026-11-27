---
title: "Learning to Reason in Real-Time"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33513"
tags: ["实时推理", "RRT", "Frogger"]
---

# Learning to Reason in Real-Time

论文提出实时推理训练RRT，通过实时数据、动作观察解耦和时间课程，在Frogger与Snake上平均奖励超强基线33%/55%。

[阅读原文](https://arxiv.org/abs/2611.33513)

## 内容

arXiv:2611.33513v1 Announce Type: new
Abstract: AI agents that operate in the real world must reason correctly and on-time, yet they currently do not account for how time should alter their reasoning. Modern agents learn to do tasks in environments that are entirely synchronous: where the world waits for the agent to act before changing. A real-time environment, by contrast, changes independent of the agent. Existing approaches try to bridge this gap by imposing a ratio of thinking to acting. However, for an agent to succeed in real-time it must learn to act quickly when delay is costly and to reason longer when the benefit outweighs the missed opportunities. To this end, we introduce real-time reasoning training (RRT) as the class of training techniques for real-time reasoning agents. We develop three standard RRT techniques: (1) using real-time data, (2) decoupling acting and observing, and (3) curriculum learning in time. Together, these simple techniques substantially outperform strong baselines. Across time pressures, we outperform the strongest non-RRT baseline by an average of 33% reward on in-distribution and 55% reward on out-of-distribution tasks in two real-time environments: Frogger and Snake. These results demonstrate that we can teach agents to balance reasoning and responsiveness under real-time constraints, and that RRT opens a broad, new set of capabilities for real-time agents.
