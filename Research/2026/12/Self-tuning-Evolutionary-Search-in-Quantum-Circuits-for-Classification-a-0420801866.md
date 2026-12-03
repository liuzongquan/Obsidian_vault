---
title: "Self-tuning Evolutionary Search in Quantum Circuits for Classification and Continuous Control"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02645"
tags: ["量子电路", "进化搜索", "超参优化"]
---

# Self-tuning Evolutionary Search in Quantum Circuits for Classification and Continuous Control

将单纯形超参优化扩展到量子电路进化搜索，分类与强化学习任务上损失与回报改善。

[阅读原文](https://arxiv.org/abs/2612.02645)

## 内容

arXiv:2612.02645v1 Announce Type: cross
Abstract: Evolutionary quantum architecture search can discover compact variational circuits, but its performance depends on how circuits are trained and how crossover and mutation generate new candidates. We extend simplex hyperparameter optimization (SHO) in EXAQC to evolve the settings that govern quantum circuit search alongside the circuits and their training hyperparameters. In island populations, SHO uses settings from donor genomes to propose crossover rates, mutation counts, and selection weights for eight mutation operators. Each proposal governs how the next circuit is generated. Drawing donors from the target island allows different operator settings to be explored in parallel. We evaluate SHO on four UCI classification datasets and five reinforcement learning environments. In classification, after 2,000 genome evaluations, SHO reduces mean final loss by 20% on Iris and 48% on Wine relative to fixed island settings. In reinforcement learning, after 10,000 evaluations, CartPole reaches a return of 500 in every run, and Walker2d achieves a mean weighted return of $1069 \pm 294$ across island topologies. Learning rates change most consistently across tasks, while crossover and mutation settings generally stay near their initial values. The results show which settings change when SHO uses fitness to guide updates and how islands can adapt the rules they use to generate new circuits.
