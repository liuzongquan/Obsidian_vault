---
title: "EPR-NF: Simulation-Free Learning of Non-Equilibrium Energy Landscapes with Self-Bootstrapping Normalizing Flows"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35996"
tags: ["EPR-NF", "归一化流", "能量景观"]
---

# EPR-NF: Simulation-Free Learning of Non-Equilibrium Energy Landscapes with Self-Bootstrapping Normalizing Flows

提出EPR-NF自举归一化流方法，无需模拟轨迹学习非平衡能量景观。

[阅读原文](https://arxiv.org/abs/2611.35996)

## 内容

arXiv:2611.35996v1 Announce Type: cross
Abstract: The non-equilibrium landscape $U=-D\log p\_{\mathrm{ss}}$ provides a global characterization and a stability measure of a stochastic dynamical system. However, numerical construction of the landscape itself is challenging for high dimensional systems. Based on previously designed EPR-Net formulation, which learns the landscape by a force projection strategy through the entropy production rate (EPR) variational principle, we introduce EPR-NF, a self-bootstrapping normalizing-flow method that learns from a prescribed drift without precomputed stationary trajectories. In EPR-NF, a single normalized density model represents the landscape, generates training samples, and provides the spatial derivatives required by the governing equation. Better accuracy is achieved by using the enhanced EPR, which combines a self-sampled EPR loss with the viscous Hamilton--Jacobi--Bellman (HJB) residual of the stationary Fokker--Planck equation evaluated at enhanced points covering poorly sampled regions. For pure self-bootstrap EPR, we prove local convergence of the population iteration to the true stationary distribution under mild conditions. Experiments cover multistable and oscillatory systems, including a twelve-dimensional Gaussian mixture and full-dimensional models of three- and fifty-two-dimensional biological networks. We also present strategies to learn reduced landscapes through a reduced-force learning. Neither full-dimensional training nor dimensionality reduction requires simulated stationary samples. These results support normalized, self-sampling PDE solvers as an alternative to trajectory-based landscape reconstruction.
