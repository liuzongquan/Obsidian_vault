---
title: "MultiControl: A Geometry-Aware Multi-Agent Egocentric Video World Model with 3D Full-Body Pose Control"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38893"
tags: ["MultiControl", "多智能体", "世界模型"]
---

# MultiControl: A Geometry-Aware Multi-Agent Egocentric Video World Model with 3D Full-Body Pose Control

提出首个带3D全身姿态控制的多智能体第一视角视频世界模型，用跨视角注意力与Body-Ray保持视图一致。

[阅读原文](https://arxiv.org/abs/2611.38893)

## 内容

arXiv:2611.38893v1 Announce Type: new
Abstract: Video world models are capable of generating and exploring new worlds mostly through the perspective of a single agent. These isolated worlds do not take into account the other agents that may share the same world and interact with it and with one another. We introduce MultiControl, the first multi-agent egocentric video world model with 3D full-body pose control, as a step toward shared worlds where people can act and interact. To keep the views of agents mutually consistent, we introduce cross-view attention blocks with URoPE as the geometric positional embedding. We also propose Body-Ray, a second branch that conditions each view on the 3D joints of the other agents. We design a training recipe that makes MultiControl flexible. The same model handles a variable number of agents, takes any available context views as input, and works whether or not an agent's full-body pose is given. Finally, we propose an evaluation based on counterfactual edits of the body poses, which tests whether the generated views follow changes in each agent's motion. MultiControl outperforms all compared multi-agent baselines in visual quality and in reproducing the poses of other agents across views.
