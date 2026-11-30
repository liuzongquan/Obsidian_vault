---
title: "WorldOcc: A Real-Time Occupancy Simulator Towards Closed-Loop Evaluation with Diverse and Learnable Traffic Behaviors"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36881"
tags: ["WorldOcc", "占用栅格仿真", "自动驾驶"]
---

# WorldOcc: A Real-Time Occupancy Simulator Towards Closed-Loop Evaluation with Diverse and Learnable Traffic Behaviors

提出不依赖世界模型的占用仿真器WorldOcc，用策略-场景解耦与误差有界刚体算子实现1270FPS、16秒池化IoU 75.6%，并给出闭环基准。

[阅读原文](https://arxiv.org/abs/2611.36881)

## 内容

arXiv:2611.36881v1 Announce Type: new
Abstract: Closed-loop simulation for autonomous driving has garnered widespread attention in recent years, yet, to our knowledge, no occupancy simulator is at once real-time, high-fidelity, long-horizon, and able to exercise diverse, learnable traffic. This shortfall stems largely from the prevailing practice of building occupancy simulators on a learned world model, which entangles scene evolution with the decision making of traffic participants (i.e., actors). We therefore rethink whether an occupancy simulator must rely on a learned world model, and propose WorldOcc, an occupancy simulator that is fast, faithful, and sustained over long rollouts, without a learned world model. At its core is a policy-scene disentangled architecture that models the scene transition and the actor policy independently, so each serves its own end, the transition for fidelity and the policy for diversity and flexibility. For high fidelity over a long horizon, we design an error-bounded rigid-operator transition, Ego Warp-Recenter and Actor Erase-Print, that reconstructs each occupancy state from its same-time recorded reference rather than recursively forecasting voxel labels. For diverse traffic behaviors, we tailor a plug-and-play actor policy network that learns and deploys behaviors, from normal to adversarial, effectively inside the simulator. WorldOcc's ego transition runs at about 1270 FPS on an RTX 4090 GPU with pooled IoU 75.6% over 16 s (the log-replay ceiling is 100%). Beyond simulation, we introduce WorldOcc-Bench, to our knowledge the first closed-loop benchmark for occupancy planners with diverse traffic, benchmarking six recent planner families. WorldOcc not only reveals the vulnerability of occupancy planners under closed-loop conditions with diverse traffic, but also shows potential as an effective post-training environment.
