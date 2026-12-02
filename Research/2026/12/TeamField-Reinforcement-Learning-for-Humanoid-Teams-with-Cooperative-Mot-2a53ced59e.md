---
title: "TeamField: Reinforcement Learning for Humanoid Teams with Cooperative Motion Fields"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01924"
tags: ["TeamField", "人形协作", "强化学习"]
---

# TeamField: Reinforcement Learning for Humanoid Teams with Cooperative Motion Fields

提出人形团队协同运动场与两阶段训练，并发布搬运基准CarryBench，在狭窄空间等未见布局上超越基线。

[阅读原文](https://arxiv.org/abs/2612.01924)

## 内容

arXiv:2612.01924v1 Announce Type: cross
Abstract: As a human needs collaboration to complete challenging tasks, a humanoid also needs collaboration to expand its individual capabilities. Despite its importance, such collaboration remains underexplored in challenging environments. Existing methods focus on cooperation in open spaces or obstacle avoidance by a single humanoid. We present TeamField, a reinforcement learning framework that orchestrates the motion of an entire humanoid team in challenging environments. TeamField models the object and all humanoids as a single rigid body and introduces a novel field that jointly guides the team's translation and rotation toward the goal through collision-free space. TeamField converts this motion into distinct commands for individual humanoids. Through two-stage training, the policy first learns to follow diverse team commands in open space, then learns to execute TeamField's commands in cluttered environments. To evaluate humanoid collaboration, we also introduce CarryBench, a benchmark for cooperative carrying through narrow passages, sharp corners, and cluttered environments. TeamField outperforms existing methods on unseen layouts and course types, particularly in confined spaces that require precise team motion. See https://jinxxo-j.github.io/TeamField/ for more information.
