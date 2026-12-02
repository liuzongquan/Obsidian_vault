---
title: "Ultra-weak separable physics-informed neural networks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02184"
tags: ["SPINN", "超弱形式", "PINN"]
---

# Ultra-weak separable physics-informed neural networks

为可分离PINN引入超弱形式，经分部积分降低导数阶数，多个PDE问题误差降低3.4至35.4倍。

[阅读原文](https://arxiv.org/abs/2612.02184)

## 内容

arXiv:2612.02184v1 Announce Type: cross
Abstract: Separable physics-informed neural networks (SPINNs) represent a PDE solution as a low-rank sum of products of one-dimensional networks. Standard SPINNs minimize pointwise residuals, differentiating each network to the full order of the equation. Here we introduce an ultra-weak formulation for $d$-dimensional SPINNs. We test the equation against tensor products of fixed one-dimensional Fourier, sine, and Legendre-Galerkin functions matched to the boundary conditions. Integration by parts moves every spatial derivative of order two or higher onto the test functions, and each modal residual is weighted to approximate a dual norm. At most first-order spatial derivatives of the network are needed, and linear terms reduce to one-dimensional quadratures without forming $N^d$ grids in memory. We compare the ultra-weak and strong formulations on eight problems with matched networks, parameter counts, optimizers, schedules, and iterations. On 3D+1 Cahn-Hilliard, 2D lid-driven cavity flow ($\mathrm{Re} = 1000$), forced Kolmogorov flow ($\mathrm{Re} = 10^4$), and viscous Burgers, the ultra-weak formulation lowers relative $L^2$ error by factors of $3.4$ to $35.4$. On Rayleigh-B\'enard convection at $\mathrm{Ra} = 10^4$ and $10^5$, it reaches velocity errors below $0.4\%$, whereas balanced strong baselines collapse to a near-conducting state. On Kuramoto-Sivashinsky, advection-diffusion, and Korteweg-de Vries, both formulations yield comparable errors under SOAP, while the ultra-weak formulation lowers error by factors of $4.0$ on Kuramoto-Sivashinsky and $4.8$ on Korteweg-de Vries under Adam. Comparisons with dense Fourier-feature PirateNets confirm that the ultra-weak loss drives the main accuracy gain while separable networks reach lower error without dense $N^d$ evaluations in three dimensions.
