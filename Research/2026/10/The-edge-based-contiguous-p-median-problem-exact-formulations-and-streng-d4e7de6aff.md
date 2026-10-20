---
title: "The edge-based contiguous p-median problem: exact formulations and strengthening inequalities"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 66
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.11230"
tags: ["ECpM", "p-median", "网络分区"]
---

# The edge-based contiguous p-median problem: exact formulations and strengthening inequalities

提出边基连续p-median问题及两种二进制规划形式，证明最短路径连续性约束不损失最优值，并在14个真实路网84个实例上加速求解。

[阅读原文](https://arxiv.org/abs/2608.11230)

## 内容

arXiv:2608.11230v2 Announce Type: replace
Abstract: This paper introduces the edge-based contiguous p-median (ECpM) problem, which partitions the roads in a network into a given number of compact and contiguous territories. We develop two binary programming formulations that minimize the total network distance from each road to its assigned center node. The first uses an exponential number of cut-set contiguity (CSC) constraints and is solved with a branch-and-cut (B&C) algorithm that checks incumbent solutions for contiguity and adds violated CSC constraints as needed. The second is a compact formulation that imposes a stronger form of contiguity through shortest-path contiguity (SPC) constraints. These constraints are added up front, and the formulation is solved directly with an off-the-shelf solver. Despite this stronger requirement, we show that SPC-based ECpM has the same optimal objective value as ECpM with general contiguity and even the relaxed edge-based p-median (EpM). As a result, the SPC constraints preserve at least one optimal EpM solution and can therefore strengthen the EpM formulation. We also establish three structural properties of ECpM solutions and use them to derive three families of inequalities that further strengthen these formulations. Computational experiments on 84 instances from 14 real-world road networks show that adding the SPC constraints to EpM enables all instances to be solved to optimality and reduces solution times. In contrast, EpM without these constraints and CSC-based ECpM reach the time limit on six and eight instances, respectively. The proposed inequalities reduce both counts to one and further reduce solution times.
