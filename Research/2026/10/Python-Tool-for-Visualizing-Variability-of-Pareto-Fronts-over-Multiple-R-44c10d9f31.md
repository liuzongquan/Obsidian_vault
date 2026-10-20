---
title: "Python Tool for Visualizing Variability of Pareto Fronts over Multiple Runs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 69
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2305.08852"
tags: ["Pareto前沿", "可视化工具", "超参优化"]
---

# Python Tool for Visualizing Variability of Pareto Fronts over Multiple Runs

发布Python包绘制多次运行的经验达成面，用于可视化多目标优化中随机种子带来的波动。

[阅读原文](https://arxiv.org/abs/2305.08852)

## 内容

arXiv:2305.08852v2 Announce Type: replace
Abstract: Hyperparameter optimization is crucial to achieving high performance in deep learning. On top of the performance, other criteria such as inference time or memory requirement often need to be optimized due to some practical reasons. This motivates research on multi-objective optimization (MOO). However, Pareto fronts of MOO methods are often shown without considering the variability caused by random seeds and this makes the performance stability evaluation difficult. Although there is a concept named \emph{empirical attainment surface} to enable the visualization with uncertainty over multiple runs, there is no major Python package for empirical attainment surface. We, therefore, develop a Python package for this purpose and describe the usage. The package is available at https://github.com/nabenabe0928/empirical-attainment-func. OptunaHub now provides our implementation at https://hub.optuna.org/visualization/plot\_empirical\_attainment\_surface/.
