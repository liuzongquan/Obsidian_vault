---
title: "PARSEC: An Agentic Harness for Air Traffic Control"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00879"
tags: ["PARSEC", "空管", "安全RL"]
---

# PARSEC: An Agentic Harness for Air Traffic Control

提出PARSEC空管Agent框架，在BlueSky Gym两环境中验证安全RL。

[阅读原文](https://arxiv.org/abs/2612.00879)

## 内容

arXiv:2612.00879v1 Announce Type: cross
Abstract: We envision automated air traffic control as a system of complementary components that together enable aircraft to safely navigate and coordinate through shared airspace. In this submission to the 2026 BlueSky Gym competition, we present a preliminary design for such a system and evaluate it in two 2D environments: a single-agent (SA) setting with only one cooperative aircraft and a multi-agent (MA) setting in which all aircraft cooperate. Our proposal centers on a harness that defines how the reinforcement learning (RL) agent observes the airspace, proposes trajectories, and evaluates them against aircraft separation requirements and no-fly zone (NFZ) boundaries. The harness integrates a router, an analytical probing mechanism, and a coordination system to implement our safe RL method. We solve both environments for seed 42, achieving clean flight rates of 89.20% in SA and 99.51% in MA. In SA, our model records an average inter-aircraft intrusion duration of 4.8 seconds, an average NFZ infringement duration of 0.2 seconds, and a flight time of 1,037 seconds. In MA, the corresponding values are 0.0 seconds, 0.3 seconds, and 954 seconds.
