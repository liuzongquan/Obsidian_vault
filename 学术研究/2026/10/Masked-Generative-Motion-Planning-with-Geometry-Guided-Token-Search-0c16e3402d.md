---
title: "Masked Generative Motion Planning with Geometry-Guided Token Search"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 77
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.10646"
tags: ["MGMP", "运动规划", "几何引导搜索"]
---

# Masked Generative Motion Planning with Geometry-Guided Token Search

MGMP用掩码生成transformer并行产出离散轨迹并由几何引导token搜索修复，Ring Maze成功率96%。

[阅读原文](https://arxiv.org/abs/2610.10646)

## 内容

arXiv:2610.10646v1 Announce Type: cross
Abstract: Generative motion planners typically use learned trajectory priors for initial generation, while leaving test-time repair to local continuous refinement. We introduce Masked Generative Motion Planning (MGMP), which extends the learned prior from efficient parallel generation to structural repair. A masked generative transformer generates discrete trajectory candidates in parallel, and Geometry-Guided Token Search (GGTS) uses scene geometry to target where to edit and which prior-supported alternatives to evaluate. This turns refinement into an efficient search over discrete motion alternatives, enabling route-level restructuring beyond local trajectory deformation. MGMP achieves 96% success on Ring Maze and 82% repair success on Controlled Route Invalidation on Kuka, exceeding the strongest external baselines by 23 and 25 percentage points, respectively. It further generalizes to unseen layouts, additional obstacles, unseen geometries, single- and dual-arm planning, and real-world Baxter tasks.
