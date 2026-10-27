---
title: "Robust Single-Parameter Point Cloud Registration using Truncated Lp Functions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34271"
tags: ["点云配准", "截断Lp", "单参数"]
---

# Robust Single-Parameter Point Cloud Registration using Truncated Lp Functions

提出仅一个可调参数的截断Lp点云配准方法TLP，精度超现有单参数方法，千级对应关系下亚秒求解。

[阅读原文](https://arxiv.org/abs/2610.34271)

## 内容

arXiv:2610.34271v1 Announce Type: new
Abstract: We propose a novel method for robust point cloud registration with only one tunable parameter. Our method, dubbed TLP, uses truncated $L\_p$ functions with different values of $p$ to assign priority scores to correspondences, select the hypothesis, and refine the final model. By leveraging the robustness of truncated functions, TLP effectively handles the high outlier rates commonly encountered in real-world 3D feature matching. We also exploit GPU parallelization to evaluate hypotheses efficiently, enabling registration from thousands of correspondences in under a second on average. With only one tunable parameter, our method offers greater practicality than multi-parameter methods that require dataset-specific tuning of several parameters. Evaluations on public benchmark datasets demonstrate that TLP achieves higher accuracy than state-of-the-art single-parameter methods. Furthermore, it outperforms two widely used multi-parameter methods on three of the four evaluated datasets while maintaining competitive runtime.
