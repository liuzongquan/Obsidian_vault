---
title: "Learning Interaction Kernels for Nonlocal Bacterial Growth Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37992"
tags: ["细菌生长模型", "交互核学习", "非局部方程"]
---

# Learning Interaction Kernels for Nonlocal Bacterial Growth Models

从菌落生长视频提取轮廓，用约束优化学习非局部方程的自交互与交叉交互核。

[阅读原文](https://arxiv.org/abs/2611.37992)

## 内容

arXiv:2611.37992v1 Announce Type: cross
Abstract: A previously developed system of geometric nonlocal differential equations models the growth of Paenibacillus dendritiformis bacterial colonies by tracking their boundaries using a Lagrangian approach. This model contains self-interaction and cross-interaction kernels which are difficult to derive from first principles. We consider the problem of using data to learn these interaction kernels. Image processing and segmentation techniques are employed to extract contours from videos of growing bacterial colonies, and interaction kernels are modeled using simple parametrized functions. Model parameters are trained using a constrained optimization approach with the Nelder-Mead simplex method and L-BFGS-B to minimize the error between simulated and target contours. The fitted interaction kernels accurately predict the evolution of P. dendritiformis colonies and reproduce the "stationary fronts" phenomenon whereby two nearby colonies inhibit each other's growth. We compare models using shared interaction kernels and colony growth rates with those using distinct self- and cross-interaction kernels and varying per-colony growth rates. We also introduce a nonlocal transport mechanism directed along the intercolony center-of-mass axis.
