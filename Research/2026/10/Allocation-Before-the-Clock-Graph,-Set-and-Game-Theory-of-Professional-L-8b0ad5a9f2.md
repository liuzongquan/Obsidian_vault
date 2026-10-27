---
title: "Allocation Before the Clock: Graph, Set and Game Theory of Professional League of Legends Objective Setups"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 65
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33626"
tags: ["英雄联盟", "分配博弈", "战术分析"]
---

# Allocation Before the Clock: Graph, Set and Game Theory of Professional League of Legends Objective Setups

将职业比赛目标前站位建模为图上分配与分配博弈，基于MSI与S赛2025的2994次队伍站位检验承诺差距。

[阅读原文](https://arxiv.org/abs/2610.33626)

## 内容

arXiv:2610.33626v1 Announce Type: new
Abstract: Before every neutral objective in professional League of Legends, each team decides which of its five players walk to the pit, which hold a lane, and when to commit. The leading analysis of such setups, TAGNet for Counter-Strike 2, clusters graph-network embeddings of player positions and reads cluster win rates as tactical quality. We treat a setup as an allocation on a walled map: formations are set partitions on the lattice $\Pi\_5$, control is a geodesic Voronoi split of a navigation graph, and commitment is an allocation game solved as a quantal response equilibrium priced in win probability. On all 164 games of MSI and Worlds 2025 (2,994 team-setups, minimap tracks validated against Riot positions), trailing teams leave the pit empty far more often than leading teams, by +34.8 percentage points at the first baron and +30.4 percentage points at Atakhan. Our model, HASSE-QRE, finds six setup patterns that whole-model series-bootstrap refits reproduce (ARI 0.819, comparable to 0.813 for TAGNet's $K$-Means step alone) and indicates that teams price fights, travel and committed players, not the objective itself (weight 0.018; fixing it to one costs 59.9 log-likelihood points). The equilibrium reproduces a quarter of the commitment gap, almost all of it through state variables rather than its strategic channels. Weighting a team-level contrast by exposure moves it across $p=0.05$ (0.046 against 0.052). We release the tracks, setups and code.
