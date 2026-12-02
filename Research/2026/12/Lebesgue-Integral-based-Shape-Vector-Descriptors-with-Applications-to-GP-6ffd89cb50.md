---
title: "Lebesgue Integral-based Shape Vector Descriptors with Applications to GPS-Denied UAV Localization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00006"
tags: ["形状描述子", "UAV定位", "无GPS"]
---

# Lebesgue Integral-based Shape Vector Descriptors with Applications to GPS-Denied UAV Localization

定义基于Lebesgue积分的形状向量描述子并证明连续性，用于无GPS无人机地图定位，候选匹配数从3.42降至2.83。

[阅读原文](https://arxiv.org/abs/2612.00006)

## 内容

arXiv:2612.00006v1 Announce Type: new
Abstract: Map-based localization of a UAV without GPS compares a descriptor computed from the onboard view with the descriptors of a reference map. Let $\Omega,\mathcal{O}\subset\mathbb{R}^d$ be bounded sets, the environment and the obstacles. At a point $x^\*\in\Omega\setminus\mathcal{O}$ we define a shape vector $W(x^\*)$ whose components are Lebesgue integrals of a weight function over the parts of a fixed partition of a neighborhood of $x^\*$ that are visible from $x^\*$. Under two hypotheses, continuous observability and local Lipschitz continuity of the visible set in the symmetric-difference measure, we prove that $x^\*\mapsto W(x^\*)$ is lower semicontinuous, continuous and locally Lipschitz, and we give $L^p$ bounds. Both hypotheses hold at every point of $\Omega\setminus\mathcal{O}$ when $\Omega$ and $\mathcal{O}$ are finite unions of polygons, which is the case for building maps. We also prove that refining the partition makes the cell-averaged descriptor converge in $L^p$ to the exact shape density, so two configurations that differ on a set of positive measure are eventually distinguished. With a uniform weight the descriptor reduces to an existing polygon-based descriptor, and a decaying weight separates configurations that the uniform weight cannot. On aerial imagery near Gia Dinh Park, Ho Chi Minh City, refining the partition reduces the average number of matching candidates from 3.42 to 2.83 while the true building stays among the candidates.
