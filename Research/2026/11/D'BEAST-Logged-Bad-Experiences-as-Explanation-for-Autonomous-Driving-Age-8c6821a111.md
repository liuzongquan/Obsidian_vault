---
title: "D'BEAST: Logged Bad Experiences as Explanation for Autonomous Driving Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20019"
tags: ["D'BEAST", "驾驶智能体", "经验解释"]
---

# D'BEAST: Logged Bad Experiences as Explanation for Autonomous Driving Agents

提出用训练中的坏经验解释RL驾驶智能体决策，移除少量坏经验即使其在47个决策中46个选择失败动作。

[阅读原文](https://arxiv.org/abs/2611.20019)

## 内容

arXiv:2611.20019v1 Announce Type: cross
Abstract: Reinforcement learning agents learn from mistakes, yet their decisions can be difficult to trace back to those experiences. We investigate whether a tabular agent's decisions can be explained by its bad experiences, defined as the training transitions associated with safety or task events. A fixed training log is replayed from the same initial Q-table under three conditions. FULL retains all updates, SKIP omits bad-experience updates, and NEUTRALIZE retains those updates without their event penalties. We illustrate the method on six classic Markov decision processes and evaluate it in closed-loop driving in CARLA. On the full driving task, FULL reached the goal from 33 of 40 test starts, whereas SKIP and NEUTRALIZE reached it from none, indicating that the bad experiences carry decision-relevant information. At the local level, for 47 decisions shortly before a failure of SKIP or NEUTRALIZE, removing or neutralizing a small group of bad experiences, with a median size of one, caused the trained agent to select the failing policy's action in 46 cases. For this agent, the results indicate that its decisions can be explained by its bad experiences.
