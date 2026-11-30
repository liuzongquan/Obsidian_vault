---
title: "A Physical Response-and-Memory Model for Muon Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.22994"
tags: ["PhysMuon", "Muon优化器", "分子动力学"]
---

# A Physical Response-and-Memory Model for Muon Optimization

提出PhysMuon物理解释Muon优化，在GPT-2与原子势任务中加速收敛并降低力误差。

[阅读原文](https://arxiv.org/abs/2608.22994)

## 内容

arXiv:2608.22994v2 Announce Type: replace-cross
Abstract: The Muon optimizer performs strongly in practice, but why its semi-orthogonalized update works and how long a history its momentum should retain lack a physical explanation. Here we model each weight matrix as a responsive medium with memory, from which both components follow directly. Semi-orthogonalization gives the update direction that dissipates loss fastest under a per-step output-perturbation bound, while momentum is an internal stress that relaxes exponentially. Because both reflect the simplest idealized medium, we obtain PhysMuon by calibrating output bounds to channel-wise gradient fluctuations and combining fast and slow relaxation modes. PhysMuon reaches the target loss earlier than tuned Muon on the GPT-2 benchmark, lowers force errors by 7% to 21% across interatomic-potential tasks, and cuts unstable 2100 K molecular-dynamics trajectories from 66.7% to 48.8%. On Matbench Discovery, PhysMuon raises DPA4-Pro's combined performance score from 0.865 to 0.876 and establishes the model as a state-of-the-art MPtrj-trained universal atomistic potential.
