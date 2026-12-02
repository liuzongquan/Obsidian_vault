---
title: "Benchmarking Neural Moment Closures for Landau Damping across Physical Conditions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00815"
tags: ["ARMC", "Landau阻尼", "矩闭合"]
---

# Benchmarking Neural Moment Closures for Landau Damping across Physical Conditions

构建Vlasov-Poisson神经矩闭合基准，ARMC将轨迹场能误差中位数降21.4%。

[阅读原文](https://arxiv.org/abs/2612.00815)

## 内容

arXiv:2612.00815v1 Announce Type: cross
Abstract: Neural moment closures model kinetic effects without explicitly evolving the velocity distribution, but their ability to generalize across physical conditions remains unclear. We introduce a benchmark for the one-dimensional Vlasov--Poisson system, built from a dataset of 326 kinetic simulation cases covering variations in perturbation amplitude, wavenumber, spatial mode composition, and background velocity distribution. The benchmark provides common low-order inputs and evaluation metrics for separate tests of prediction within the single-mode Maxwellian family and transfer to different physical conditions. The proposed Analytic-Residual Memory Closure (ARMC) combines the Hammett--Perkins response with a learned correction based on Fourier features and continuous-time memory. Physical fields and memory evolve jointly, and their predicted states at the end of each training window initialize the next. On the 32 core test cases completed by both ARMC and the history-based closure of Burles et al., ARMC achieves a $21.4\%$ reduction in median full-trajectory field-energy $\log\_{10}$-RMSE. ARMC completes all 36 core and 28 extension trajectories to $T=80$, whereas some baselines fail to complete the full test set. In paired training studies, carrying predicted physical fields and memory between windows lowers full-trajectory field-energy error. Fixed-weight interventions examine the roles of memory and the learned correction, as well as sensitivity to the integration step size. Both the benchmark dataset and source code will be released at https://github.com/Event-AHU/OpenFusion
