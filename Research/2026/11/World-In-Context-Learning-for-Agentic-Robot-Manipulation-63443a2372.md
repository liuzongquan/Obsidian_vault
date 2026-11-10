---
title: "World In-Context Learning for Agentic Robot Manipulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 85
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12885"
tags: ["WICL", "RoboScript", "上下文学习"]
---

# World In-Context Learning for Agentic Robot Manipulation

提出WICL与RoboScript，通过仿真试错写入上下文，RoboTwin 2.0平均成功率83.4%。

[阅读原文](https://arxiv.org/abs/2611.12885)

## 内容

arXiv:2611.12885v1 Announce Type: new
Abstract: Trained action policies write manipulation skill into network weights, tying what is learned to the distribution it is learned from. In-context learning (ICL) avoids this coupling but has not matched trained policies, because a demonstration recorded in another scene carries no feedback from the world the robot currently faces. We observe that what an agent learns in context is semantic, recording task steps and object roles rather than visual appearance, so experience gathered in one world transfers to another. Based on this insight, we propose World In-Context Learning (WICL), a paradigm in which a frozen model starts from a demonstration, rehearses the task in a world such as a simulator, and writes the feedback into its context rather than its weights. We build RoboScript, a modular infrastructure that implements WICL for agentic manipulation. From a single demonstration, RoboScript learns each task through rehearsal in simulation, freezes the learned knowledge as a Task Memory, and deploys the frozen memory on new scenes with data isolation that ensures every deployment input is available on a real robot. On all 50 tasks of RoboTwin 2.0, RoboScript reaches 83.4% mean success across clean and randomized settings with one demonstration per task and no gradient updates, exceeding the strongest trained action policy by over 20 points. The method generalizes across visual distributions, improves through reflection, scales with the foundation model, and transfers to a physical dual-arm robot through cross-embodiment memory adaptation. With a world in the loop, a robot can learn a manipulation task in its context as well as it learns one in its weights. All code is available at https://github.com/ArcheOne-AI/RoboScript
