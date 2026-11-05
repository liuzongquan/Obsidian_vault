---
title: "Discovering Phase Space Structure in Learned Hamiltonian Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2509.23003"
tags: ["SPS-GAN", "哈密顿系统", "相空间"]
---

# Discovering Phase Space Structure in Learned Hamiltonian Systems

提出SPS-GAN条件生成框架，从轨迹或视频学习哈密顿系统并发现相空间结构。

[阅读原文](https://arxiv.org/abs/2509.23003)

## 内容

arXiv:2509.23003v4 Announce Type: replace-cross
Abstract: Mechanics-inspired neural networks provide physically structured models of dynamical systems, but typically assume access to the coordinates in which the underlying dynamics are expressed. While recent generative approaches relax this assumption, they remain limited in their ability to jointly model different dynamical regimes and discover interpretable latent structure. We introduce Structured Phase Space GAN (SPS-GAN), a conditional generative framework that learns mechanical dynamics and discovers latent phase-space structure from Cartesian trajectories or video observations. We achieve this by combining adversarial generation with port-Hamiltonian latent dynamics and extending cyclic-coordinate regularization to account for dissipation and forcing. This formulation supports conservative, dissipative, and forced systems while encouraging compact latent representations from which active degrees of freedom can be identified. Experiments on simulated and real-world systems demonstrate improved trajectory accuracy and video generation quality over competitive baselines, while identifying active latent dimensions consistent with the expected effective degrees of freedom and recovering physically interpretable coordinates across observation modalities and dynamical regimes.
