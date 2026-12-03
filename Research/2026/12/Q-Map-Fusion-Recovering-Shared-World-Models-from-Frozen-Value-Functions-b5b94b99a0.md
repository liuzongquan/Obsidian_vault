---
title: "Q-Map Fusion: Recovering Shared World Models from Frozen Value Functions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02901"
tags: ["Q-Map Fusion", "值函数", "世界模型"]
---

# Q-Map Fusion: Recovering Shared World Models from Frozen Value Functions

Q-Map Fusion把冻结Q函数当作转移律测量，无需轨迹即可融合出共享动力学模型用于新奖励规划。

[阅读原文](https://arxiv.org/abs/2612.02901)

## 内容

arXiv:2612.02901v1 Announce Type: new
Abstract: Value functions in reinforcement learning are tied to specific rewards and termination rules, yet tasks within the same environment share the underlying transition dynamics. We study how value functions learned separately across tasks can be consolidated after training to support planning for new objectives. Building on Bellman inversion, we treat frozen Q-functions as complementary linear measurements of the unknown transition law and propose Q-Map Fusion to jointly fit a single shared dynamics model. Model recovery relies only on the source Q-functions and known task specifications, requiring no training trajectories, no updates to the source networks, and no additional environment interaction. Once recovered, the shared model supports multi-step planning under unseen rewards, new safety or termination constraints, and shifted state coordinates. For finite-state recovery, our theoretical analysis establishes two properties of multi-task value inversion. First, accurate planning does not require uniquely identifying the full transition matrix: a one-step backup for a new task is controlled whenever its next-state value function is well approximated by the source Bellman measurements and a constant offset. Second, because value estimation errors enter both current and successor states, redundant or nearly collinear tasks can amplify noise through large representation coefficients, whereas diverse tasks resolve transition ambiguities with better-conditioned representations. Experiments across FourRooms (deterministic, windy, and nonlocal teleporting dynamics) and continuous control (MountainCar, Pendulum, and Reacher) show effective dynamics recovery and planning on held-out tasks. Matched-budget and controlled perturbation studies further verify that task complementarity and robustness to value errors jointly govern the benefit of fusing additional Q-functions.
