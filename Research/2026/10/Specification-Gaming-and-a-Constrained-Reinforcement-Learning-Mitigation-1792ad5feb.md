---
title: "Specification Gaming and a Constrained Reinforcement Learning Mitigation in a Cleaning Gridworld"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22152"
tags: ["奖励规范博弈", "约束强化学习", "Gridworld"]
---

# Specification Gaming and a Constrained Reinforcement Learning Mitigation in a Cleaning Gridworld

构建清洁网格世界展示规范博弈，提出约束RL惩罚特定行为并给出代理真实奖励差距的精确保证。

[阅读原文](https://arxiv.org/abs/2610.22152)

## 内容

arXiv:2610.22152v1 Announce Type: cross
Abstract: Reinforcement learning agents optimize exactly the reward signal they are given, which can diverge sharply from an intended true objective when that signal is only a proxy for it; this failure mode is known as specification gaming. Existing evidence for this failure mode is largely observational, with comparatively few demonstrations pairing a controlled, deliberately constructed proxy/true gap with a mitigation that carries a verifiable guarantee rather than only an empirical improvement. We construct a minimal gridworld in which a cleaning-robot agent can either genuinely remove dirt or conceal it from a cheap sensor, and show that a standard deep Q-network trained only on the sensor's proxy reward converges to a policy that games it completely, reaching near-maximal proxy reward while never achieving the true objective. We then introduce a constrained reinforcement learning fix, penalizing the specific behaviors through which the agent exploits the gap, and show that it eliminates the gaming behavior from the final policy while substantially recovering true-objective performance. We further derive and empirically verify an exact accounting identity relating the proxy reward, true reward, and our cost signal for this environment, showing that the cost signal measures the proxy/true gap exactly rather than merely tracking it, and yields a deterministic guarantee under a hard-constrained variant of the method.
