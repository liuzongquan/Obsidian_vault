---
title: "Learning Quality-Controllable Robot Policies with Iterative Hindsight Relabeling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37393"
tags: ["QCP", "质量可控", "后见重标注"]
---

# Learning Quality-Controllable Robot Policies with Iterative Hindsight Relabeling

提出质量可控策略QCP通过迭代后见重标注扩展可控质量范围，在Robomimic、RoboEval与真实操作中提升执行质量与成功率。

[阅读原文](https://arxiv.org/abs/2610.37393)

## 内容

arXiv:2610.37393v1 Announce Type: cross
Abstract: Robot policy evaluation often relies on a binary success signal for task completion. In real-world deployment, however, desired execution behaviors are also defined by quality attributes such as execution speed and motion smoothness, which need to be dynamically controlled according to task requirements. To address this, we introduce Quality-Controllable Policy (QCP), a robot policy that enables inference-time control over both individual quality attributes and their combinations. To extend the controllable quality range beyond initial demonstrations, we further propose an iterative hindsight relabeling loop: QCP collects online rollouts under target quality labels, adds successful trajectories to the dataset, relabels the accumulated trajectories in hindsight according to their measured quality, and fine-tunes the policy. Experiments on Robomimic and RoboEval demonstrate that QCP consistently improves both task execution quality and success rates across iterations, producing successful rollouts that exceed the quality of the initial demonstrations. Finally, we validate QCP on real-world manipulation tasks, where controlling speed increases throughput in conveyor operations and controlling transport stability improves success when carrying wine glasses, demonstrating that quality-controllable policies yield practical gains in physical deployment.
