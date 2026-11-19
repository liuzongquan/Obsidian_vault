---
title: "Elysium: Simulation-Free Unbalanced Schr\\\"odinger Bridges"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24763"
tags: ["Elysium", "薛定谔桥", "单细胞动力学"]
---

# Elysium: Simulation-Free Unbalanced Schr\"odinger Bridges

提出免模拟的Elysium求解非平衡薛定谔桥，从端点耦合直接构造回归目标，在模拟基准与单细胞时序数据上重建状态转移与种群变化。

[阅读原文](https://arxiv.org/abs/2611.24763)

## 内容

arXiv:2611.24763v1 Announce Type: cross
Abstract: Reconstructing cellular dynamics from snapshots is challenging because the destructive nature of single-cell measurements makes tracking the same cells over time impossible. Cellular dynamics are inherently stochastic and involve changes in population size through proliferation and apoptosis. Growth-based methods represent population change as a rate on the density, which does not assign exits and entries to individual cells. Unbalanced Schr\"odinger bridges model individual events, but neural solvers for killed diffusion bridges simulate trajectories during training. We introduce Elysium, a simulation-free solver that jointly learns state transition and mass change. Using a killed Brownian reference and its time reversal, Elysium constructs direct regression objectives from an optimal endpoint coupling and conditional bridge distributions, without simulating trajectories during training. We show that the minimizers of the expected training objectives recover the optimal unbalanced Schr\"odinger bridge. Empirically, Elysium reconstructs state transitions, population size, and event distributions on simulated benchmarks with known killed-diffusion ground truth, outperforming existing deterministic and bridge-based solvers. On single-cell time courses, it interpolates cell state distributions at unobserved time points, tracks population expansion and contraction, and captures biphasic drug-response dynamics.
