---
title: "Multi-Modal Environment-Aware Beam Management for Massive MIMO: A Geometry-Driven Virtual Base Station Framework"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 69
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.26567"
tags: ["波束管理", "大规模MIMO", "DD3QN"]
---

# Multi-Modal Environment-Aware Beam Management for Massive MIMO: A Geometry-Driven Virtual Base Station Framework

提出几何驱动虚拟基站框架，用LiDAR点云与位置信息构建离线数据库，并以双智能体强化学习协调波束选择。

[阅读原文](https://arxiv.org/abs/2606.26567)

## 内容

arXiv:2606.26567v2 Announce Type: replace-cross
Abstract: High-frequency massive multiple-input multiple-output (MIMO) systems promise ultra-high data rates. However, efficient beam management remains challenging due to the prohibitive beam training overhead and intricate coordination required in multi-user MIMO (MU-MIMO) scenarios. To address these bottlenecks, environment-aware communications have emerged as a promising paradigm, leveraging site-specific knowledge to circumvent exhaustive pilot-based beam training and streamline multi-user communications. In this paper, we propose a geometry-driven framework that utilizes multi-modal environmental data, specifically regional 3D light detection and ranging (LiDAR) point clouds and location information, to construct an offline virtual base station (VBS) database. By modeling dominant reflection paths via mirror symmetry across building facades reconstructed from the point clouds, the VBS database provides a compact and sparse description of the wireless propagation environment. Given a user location, the VBS representation supports online coarse channel reconstruction and the generation of a beamspace prior. To refine the coarse estimates, we design a VBS-assisted orthogonal-pilot (VOP)-based partial beam training scheme with limited online measurements. Finally, to coordinate beam selection under inter-user interference, we develop a hierarchical dual-agent dueling double deep Q-network for coordinated beam selection (DD3QN-CBS). Simulation results show that the proposed framework improves effective spectral efficiency over the evaluated stochastic, heuristic, and conventional learning-based baselines, while achieving competitive performance with fewer online beam measurements.
