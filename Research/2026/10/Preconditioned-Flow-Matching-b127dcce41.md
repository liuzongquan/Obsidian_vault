---
title: "Preconditioned Flow Matching"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.02337"
tags: ["预条件流匹配", "病态协方差", "FID"]
---

# Preconditioned Flow Matching

分析流匹配回归的几何优化瓶颈，提出预条件流匹配，改善低特征值恢复与FID等指标。

[阅读原文](https://arxiv.org/abs/2603.02337)

## 内容

arXiv:2603.02337v3 Announce Type: replace-cross
Abstract: Flow matching (FM) learns vector fields by regressing stochastic velocity targets along intermediate distributions $p\_t$. We identify a geometric optimization bottleneck in this regression problem: when the covariance $\Sigma\_t$ of $p\_t$ is ill-conditioned, gradient-based training rapidly fits high-variance directions while making slow progress along low-variance ones. In an exactly solvable Gaussian setting, we prove that the excess risk is weighted by $\Sigma\_t$, and that both gradient descent and stochastic gradient descent inherit condition-number-dependent convergence. We then extend the analysis to Gaussian mixtures, showing that multimodality does not average away this effect; instead, the slowest and worst-conditioned component can control optimization. Motivated by this analysis, we propose $\textit{preconditioned flow matching}$, a precondition-then-match framework that transforms the target distribution into a more isotropic representation, trains the main flow in the transformed space, and maps generated samples back through the inverse transformation. We show theoretically that preconditioning reshapes the intermediate FM path and improves its conditioning. Across controlled Gaussian and Gaussian-mixture experiments, latent MNIST and other high resolution image datasets up to $512{\times}512$ resolution, preconditioning improves path-conditioning diagnostics, low-eigenvalue recovery, FID, MMD, precision, and recall. Compute-matched baselines and preconditioner-quality ablations further show that the gains are not explained merely by additional preconditioner parameters, but by improved geometry of the downstream flow matching problem. GitHub: https://github.com/ahxmeds/preconditioned-flow-matching.git.
