---
title: "To Imagine Is to Decide: Post-Training World-Action Models with Hierarchical Credit Assignment"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03011"
tags: ["WACA", "世界动作模型", "信用分配"]
---

# To Imagine Is to Decide: Post-Training World-Action Models with Hierarchical Credit Assignment

WACA把世界动作模型后训练视为两级信用分配，按执行成功度重估未来想象，RoboTwin2.0平均成功率70.0%。

[阅读原文](https://arxiv.org/abs/2612.03011)

## 内容

arXiv:2612.03011v1 Announce Type: cross
Abstract: World-action models (WAMs) place a generative model of the future inside the policy: before acting, they imagine what will happen and then act under that imagination. This turns the world model from a predictor into a decision maker, and post-training has not yet followed this shift. We argue that to imagine is to decide: the generated future is a policy choice, so imagination should be trained by the task success it leads to. A future should be judged not only by how faithfully it predicts what will be seen, but by the success it enables for the current Actor, and post-training that adapts only the Actor leaves half of the policy untouched. We formalize a WAM as a two-step policy that first chooses a future and then acts under it, and cast post-training as hierarchical credit assignment across the two steps. The resulting procedure, WACA (World-Action Credit Assignment), values candidate futures by executing them from the same history, shifts the World toward futures that the current Actor turns into success while keeping it grounded in what that Actor actually causes, and then aligns the Actor to the futures the improved World produces. On RoboTwin2.0, WACA attains the highest mean success on four nominal tasks (70.0%, against 61.3% for the strongest of PPO, FPO and WAM-RL and 52.5% for Actor-only training), keeps its advantage over Actor-only training when each task is evaluated on 50 scenes, and generalizes to different WAMs and different datasets. Our analysis shows why the World must be trained as a decision maker: futures sampled from the same history are almost indistinguishable in appearance, yet where the outcome is still open their success rates differ by 21 percentage points (standard deviation), a difference that only execution reveals.
