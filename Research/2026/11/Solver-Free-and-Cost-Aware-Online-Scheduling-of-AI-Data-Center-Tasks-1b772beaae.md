---
title: "Solver-Free and Cost-Aware Online Scheduling of AI Data Center Tasks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22239"
tags: ["在线调度", "AI数据中心", "无求解器"]
---

# Solver-Free and Cost-Aware Online Scheduling of AI Data Center Tasks

提出受对偶分解启发的无求解器在线调度规则，在A100 GPU轨迹（3456卡、1343任务）仿真中保持容量约束并较多次时间尺度优化成本更低、计算更快。

[阅读原文](https://arxiv.org/abs/2611.22239)

## 内容

arXiv:2611.22239v1 Announce Type: cross
Abstract: AI data centers receive computing tasks continuously, whereas solver-based optimization takes time to run and electricity is priced per settlement period. This paper bridges this timing gap through a solver-free online optimization rule inspired by dual decomposition. The rule assigns each task a start period upon arrival to optimize energy cost subject to operational constraints, shifting flexible tasks toward low-price periods while keeping high-priority tasks on schedule. Simulations on the A100 GPU trace (3,456 GPUs, 1,343 tasks) show that the proposed rule keeps GPU and CPU use within capacity while scheduling tasks at low cost. Compared with a multi-timescale optimization benchmark, it achieves a lower cost and, because it needs no solver, much less computation time.
