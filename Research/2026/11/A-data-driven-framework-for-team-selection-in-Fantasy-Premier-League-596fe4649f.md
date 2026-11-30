---
title: "A data-driven framework for team selection in Fantasy Premier League"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.02170"
tags: ["FPL", "混合整数规划", "选队优化"]
---

# A data-driven framework for team selection in Fantasy Premier League

用混合整数线性规划联合优化梦幻英超15人阵容与替补预算分配，ARIMA预测下联合模型静态得分743分，显著高于启发式两阶段的643分。

[阅读原文](https://arxiv.org/abs/2505.02170)

## 内容

arXiv:2505.02170v4 Announce Type: replace-cross
Abstract: Fantasy Premier League (FPL) requires managers to allocate a \pounds 100m budget across a 15-player squad and choose a legal starting eleven, captain, and bench under uncertainty about future player points. We integrate player-level forecasts with mixed-integer linear programming (MILP) and compare a two-stage heuristic, which selects starters before reserves, with a joint 15-player model that allocates expenditure endogenously between starters and the bench. An epsilon-constraint frontier characterizes the predicted starter--bench trade-off. Using Gameweeks (GWs) 1--26 of the 2023/24 season for model construction and GWs 27--38 for evaluation, the static policy retains the initial lineup and bench order, whereas the fixed-squad sequential policy updates only the starting eleven and bench order; squad membership and captaincy remain fixed. Under autoregressive integrated moving average (ARIMA) forecasts with order $(1,0,0)$, joint selection scores 743 static and 741 sequential points, compared with 643 under both policies for the heuristic \pounds 83.5m/\pounds 16.5m split. Under weighted averaging, the joint and actual-remainder two-stage designs coincide, scoring 721 static and 728 sequential points. Additional analyses examine robust objectives, regularization, coefficient stability, and player availability. The framework supports transparent one-time squad construction and fixed-squad lineup management rather than season-long transfer planning.
