---
title: "Similarity Is Not Recurrence: Self-Normalized Occupancy Routing for Continual Offline Navigation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05201"
tags: ["OccRoute", "持续离线RL", "占用路由"]
---

# Similarity Is Not Recurrence: Self-Normalized Occupancy Routing for Continual Offline Navigation

论文提出自归一化占用路由，凭紧凑空间统计判断应复用还是新增策略容量。

[阅读原文](https://arxiv.org/abs/2612.05201)

## 内容

arXiv:2612.05201v1 Announce Type: new
Abstract: Continual offline reinforcement learning needs to address whether an incoming dataset should reuse protected policy capacity or receive a new allocation, without online interaction or trajectory replay. Behavioral affinity can guide this decision, but a shared similarity scale often conflates transferable behavior with task recurrence. In this paper, we introduce self-normalized Occupancy Routing (OccRoute), a parameter-free boundary rule that compares where demonstrations travel against their task-internal coverage variation. The router keeps only compact spatial statistics and retains no trajectories, yet it recovers exact maze partitions across three standard full-batch navigation streams while allocating fewer policy copies than per-task expansion and outperforming adapted behavioral affinity criteria on partition recovery. Allocation and matched-copy controls separate the protection provided by copy diversity from the gain of recurrence-aware routing on occurrence-disjoint data, while a 25-task stream separates policy-copy scaling from per-occurrence mask growth in the protected backend. Together, these results establish occupancy routing as a lightweight recurrence statistic and clarify the coverage and backend conditions required for reliable long-horizon reuse.
