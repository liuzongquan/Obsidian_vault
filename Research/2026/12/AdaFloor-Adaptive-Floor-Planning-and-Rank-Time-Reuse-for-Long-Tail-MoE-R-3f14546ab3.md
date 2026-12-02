---
title: "AdaFloor: Adaptive Floor Planning and Rank-Time Reuse for Long-Tail MoE RL Rollouts"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06984"
tags: ["AdaFloor", "MoE", "RL rollout"]
---

# AdaFloor: Adaptive Floor Planning and Rank-Time Reuse for Long-Tail MoE RL Rollouts

AdaFloor优化MoE模型RL rollout调度，提升rank-time资源效率65.4%、吞吐52.7%。

[阅读原文](https://arxiv.org/abs/2611.06984)

## 内容

arXiv:2611.06984v3 Announce Type: replace
Abstract: Reinforcement learning post-training improves the capabilities of large language models, but generating training responses (rollouts) is a major computational bottleneck. In synchronous rollouts for mixture-of-experts models, a few long responses can keep an entire expert-parallel group occupied. Because experts are distributed across accelerators, devices that finish their local rollouts must continue serving expert requests from devices that are still generating. In our measurements, this interval accounts for approximately one-third of total allocated accelerator time during rollouts. We present AdaFloor, a system that shortens these intervals and releases accelerators early during synchronous rollouts. AdaFloor combines an offline planner with a graph-enabled runtime executor. The planner uses historical rollout lengths to form batches and set output-length limits. It coordinates prompt placement so enough accelerators finish early to leave the group together, while selecting group sizes that fit device memory. The executor monitors completion, releases finished accelerators for other tasks while preserving expert availability and communication correctness, and returns them to the group before policy updates. Compared with the verl baseline, AdaFloor improves rank-time resource efficiency by approximately 65.40% and rollout throughput by 52.74%, with little observed variation in rollout reward. By making reinforcement learning post-training more efficient, AdaFloor supports faster development and improvement of large language models and artificial intelligence agents.
