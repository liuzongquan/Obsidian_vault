---
title: "MA-SafeDiffuser: Safe Multi-Agent Planning with Diffusion Probabilistic Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05524"
tags: ["MA-SafeDiffuser", "扩散规划", "控制屏障函数"]
---

# MA-SafeDiffuser: Safe Multi-Agent Planning with Diffusion Probabilistic Models

论文将SafeDiffuser扩展到多智能体，为联合安全规格提供有限时间扩散不变性保证。

[阅读原文](https://arxiv.org/abs/2611.05524)

## 内容

arXiv:2611.05524v1 Announce Type: new
Abstract: We propose MA-SafeDiffuser, a multi-agent extension of SafeDiffuser that equips diffusion-based trajectory planners with finite-time diffusion invariance guarantees for joint-agent safety specifications. Building on the single-agent construction that embeds control barrier function (CBF) constraints into reverse-diffusion updates, we: (i) formalize joint safe sets as intersections of per-agent and pairwise barrier sets; (ii) derive centralized and decentralized (communication-aware) constrained denoising procedures with provable invariance under mild assumptions; (iii) address local-trap and deadlock phenomena via time-varying specifications and liveness CBFs; and (iv) develop a lightweight benchmarking suite including a multi-agent Maze2D domain. Empirically, MA-SafeDiffuser reduces violation counts relative to unconstrained diffusion baselines, while retaining planning quality. We provide algorithms, proofs, and reference implementations.
