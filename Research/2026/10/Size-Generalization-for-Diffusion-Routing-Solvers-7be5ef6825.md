---
title: "Size Generalization for Diffusion Routing Solvers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17192"
tags: ["ResizeCO", "扩散路由求解", "TSP 万节点"]
---

# Size Generalization for Diffusion Routing Solvers

提出免标签尺寸泛化的ResizeCO，用GRPO适配小规模训练的扩散模型并结合GPU束搜索k-opt，在万节点TSP/CVRP上取得新SOTA。

[阅读原文](https://arxiv.org/abs/2610.17192)

## 内容

arXiv:2610.17192v1 Announce Type: new
Abstract: Routing problems, like the Traveling Salesman Problem (TSP) and the Capacitated Vehicle Routing Problem (CVRP), are NP-hard and slow to solve for large instances. Diffusion-based solvers can be trained in a supervised way using sets of optimal solutions, and then quickly solve new test instances. However, for large instances, optimal solutions are hard to find, and diffusion models fail to generalize to instance sizes outside their training distribution. Here we describe ResizeCO, a label free size-generalization approach that addresses both the change in statistical properties of larger instances, and the computational challenge of solving them quickly. It uses reinforcement learning on large-scale instances to adapt a diffusion model trained on small instances. Specifically, we adapt GRPO to this problem, using route length as the training signal. ResizeCO also formulates k-opt as a tree search, solved by a beam search on the GPU. In size-generalization experiments on TSP and CVRP instances with up to 10000 nodes, ResizeCO achieves a Pareto front over route quality and time that dominates learned solvers, and also outperforms other solvers at short run times, setting a new state of the art.
