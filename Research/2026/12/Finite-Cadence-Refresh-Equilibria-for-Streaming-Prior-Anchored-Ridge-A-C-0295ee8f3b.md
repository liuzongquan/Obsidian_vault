---
title: "Finite-Cadence Refresh Equilibria for Streaming Prior-Anchored Ridge: A Closed-Form Forgetting Window and Spectral Correction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.14586"
tags: ["SPAR", "在线学习", "岭回归"]
---

# Finite-Cadence Refresh Equilibria for Streaming Prior-Anchored Ridge: A Closed-Form Forgetting Window and Spectral Correction

推导有限刷新频率下先验锚定岭回归的闭式遗忘窗与谱修正，提出在线校准窗口与强度的SPAR方法。

[阅读原文](https://arxiv.org/abs/2611.14586)

## 内容

arXiv:2611.14586v2 Announce Type: replace-cross
Abstract: Recursive estimators on drifting streams must forget stale data fast enough to track the target, yet slowly enough to average out noise. In prior-anchored ridge regression, this trade-off admits a closed-form spectral decomposition in which each eigen-direction interpolates between the data solution and the prior with pull weight $s\_i = \rho / (\mu\_i + \rho)$. When the anchor is refreshed every $k$ steps, we show that the moving-frame offset converges to a finite-cadence equilibrium that lags the pure-leaky path by an explicit $\Delta\_k(s)$ while reducing estimation variance by a factor $\Psi(s, r\_k)$. Minimizing the cycle-averaged risk gives $\omega^\* = (4\nu^2 \Sigma / c')^{1/3}$, $c' = \sigma^2 d\_{\mathrm{eff}}(\rho)$, and the plug-in strength $\rho^\* = \sigma^2 / (n\delta^2)$. A random-matrix deterministic equivalent extends both laws to finite dimension, renormalizing the anchor to $\rho\_{\mathrm{eff}} = \rho (e^{\zeta q} - 1) / (\zeta q)$; it matches simulation within 5% at fixed operating points and within 13% at the method's own, and rank-deficient populations reduce exactly to their active subspace. The resulting method, SPAR, calibrates window and strength online from residuals. On a 27-configuration grid the calibrated window opens on drift without divergence, and the grid defaults transfer to an hourly electricity stream and to BCI IV 2b. The core algebra, refresh chain, and regret bounds are formalized in Lean 4.
