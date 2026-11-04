---
title: "Fitting Conventional and Neural Exchange-Correlation Functionals to Accurate Densities without Self-Consistent Fields"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.30022"
tags: ["交换关联泛函", "密度拟合", "DFT"]
---

# Fitting Conventional and Neural Exchange-Correlation Functionals to Accurate Densities without Self-Consistent Fields

提出无需自洽场求解的泛函密度拟合流程，拟合的混合泛函与神经meta-GGA在能量与密度上均优于基线。

[阅读原文](https://arxiv.org/abs/2610.30022)

## 内容

arXiv:2610.30022v2 Announce Type: replace-cross
Abstract: Exchange-correlation functionals are usually fitted with energy-only losses, so better energies often bring worse densities. We introduce a workflow that predicts in closed form, from one Fock build on inverse Kohn-Sham orbitals of any accurate density, a functional's self-consistent density, and fits it to that density with no self-consistent-field solution. Fitted convexly, a CF22D-form hybrid beats CF22D and MN15 on unseen energies, dipole moments, and unfitted densities (6.8- and 22-fold lower density error). A neural meta-GGA fitted to 6 energies and 11 densities beats SCAN in both.
