---
title: "Readout Geometry and Velocity Risk in Rolling-Shutter Rigs under Clock Uncertainty"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 65
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10774"
tags: ["卷帘快门", "速度估计", "时钟不确定"]
---

# Readout Geometry and Velocity Risk in Rolling-Shutter Rigs under Clock Uncertainty

分析卷帘快门读出模式在时钟不确定下的速度估计极小极大风险，指出互补读出可降低误差。

[阅读原文](https://arxiv.org/abs/2611.10774)

## 内容

arXiv:2611.10774v2 Announce Type: replace
Abstract: We study how rolling-shutter readout changes velocity estimation with unknown auxiliary poses and clocks. Two moving anchors have known relative calibration and share per-point exposure times. On a fixed local class around lateral mounts with an acceleration cone, repeated readout has minimax squared velocity risk at least of order $\sigma\rho\_{\mathrm{eff}}$ and complementary readout has risk of order $\sigma^2$, as noise $\sigma\to0$ at fixed admissible clock displacement $\rho\_{\mathrm{eff}}>0$. A finite compensation path and a nonlinear inverse establish this separation at equal observation budgets with all nuisances retained. At $.1$ px, the same 62-parameter estimator gives $.227$ m/s RMSE for complementary readout versus $.356/.354$ across 256 worlds from a specified mixture. Simultaneous $95\%$ bounds put both mean squared-error reductions above $.0389$ (m/s)$^2$. Over the mixture support, exact aliases with 12 uniformly spaced rows per camera give equal minimax root risk $.4$ m/s for all layouts.
