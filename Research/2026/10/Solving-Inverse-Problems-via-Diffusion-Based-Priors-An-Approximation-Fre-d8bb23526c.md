---
title: "Solving Inverse Problems via Diffusion-Based Priors: An Approximation-Free Ensemble Sampling Approach"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2506.03979"
tags: ["扩散先验", "逆问题", "集成采样"]
---

# Solving Inverse Problems via Diffusion-Based Priors: An Approximation-Free Ensemble Sampling Approach

提出免启发式近似的集成式后验采样算法，推导修正PDE并用随机加权粒子法模拟，理论上给出后验误差界，成像逆问题重建更准确。

[阅读原文](https://arxiv.org/abs/2506.03979)

## 内容

arXiv:2506.03979v3 Announce Type: replace-cross
Abstract: Diffusion models (DMs) have proven to be effective in modeling high-dimensional distributions, leading to their widespread adoption for representing complex priors in Bayesian inverse problems (BIPs). However, current DM-based posterior sampling methods proposed for solving common BIPs rely on heuristic approximations to the generative process. To exploit the generative capability of DMs and avoid the usage of such approximations, we propose an ensemble-based algorithm that performs posterior sampling without the use of heuristic approximations. Our algorithm is motivated by existing work that combines DM-based methods with the sequential Monte Carlo (SMC) method. By examining how the prior evolves through the diffusion process encoded by the pre-trained score function, we derive a modified partial differential equation (PDE) governing the evolution of the corresponding posterior distribution. This PDE includes a modified diffusion term and a reweighting term, which can be simulated via stochastic weighted particle methods. Theoretically, we prove that the error between the true posterior and the empirical distribution of the generated samples can be bounded in terms of the training error of the pre-trained score function and the number of particles in the ensemble. Empirically, we validate our algorithm on several inverse problems in imaging to show that our method gives more accurate reconstructions compared to existing DM-based methods. Our code is available at the following Github repository~\url{https://github.com/HaoxuanSteveC00/AFDPS-TMLR}.
