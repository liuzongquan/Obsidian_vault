---
title: "Towards Accelerated SCF Workflows with Equivariant Density-Matrix Learning and Analytic Refinement"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.27256"
tags: ["dm-PhiSNet", "密度矩阵", "SCF加速"]
---

# Towards Accelerated SCF Workflows with Equivariant Density-Matrix Learning and Analytic Refinement

提出等变密度矩阵预测模型结合解析修正，使自洽场迭代步数减少49%至81%。

[阅读原文](https://arxiv.org/abs/2604.27256)

## 内容

arXiv:2604.27256v2 Announce Type: replace-cross
Abstract: We present \textsc{dm-PhiSNet}, a physically constrained \textsc{PhiSNet}-based equivariant model that predicts one-electron reduced density matrices (1-RDMs) directly from molecular geometries in an atomic-orbital (AO) basis for accelerated self-consistent field (SCF) workflows. Training follows a two-stage schedule with progressively introduced physically motivated objectives, and the resulting predictions are refined by a lightweight analytic block. This block enforces electron-number conservation, drives the 1-RDM toward generalized idempotency in the AO metric, and regularizes the occupation spectrum of the L\"owdin-orthogonalized density. Across six closed-shell systems -- H$\_2$O, CH$\_4$, NH$\_3$, HF, ethanol, and NO$\_3^-$ -- the refined 1-RDMs provide SCF initial guesses that substantially reduce iteration steps by 49--81\% relative to standard initializations. Beyond SCF acceleration, the learned 1-RDMs yield accurate one-shot total energies and Hellmann--Feynman atomic forces without force supervision, indicating that the model captures chemically meaningful electronic structure. These results demonstrate that combining equivariant learning with analytic constraint enforcement provides a simple, general route to solver-ready density-matrix initializations and accelerated SCF workflows.
