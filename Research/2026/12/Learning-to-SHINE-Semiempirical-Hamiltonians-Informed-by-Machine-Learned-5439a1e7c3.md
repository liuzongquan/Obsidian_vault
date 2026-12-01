---
title: "Learning to SHINE: Semiempirical Hamiltonians Informed by Machine-Learned Neighborhood Environments for Excited States"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38322"
tags: ["SHINE", "半经验哈密顿", "激发态"]
---

# Learning to SHINE: Semiempirical Hamiltonians Informed by Machine-Learned Neighborhood Environments for Excited States

用冻结MACE表示学习半经验PPP哈密顿量修正，跨未见分子骨架预测S1、T1激发能误差约0.13eV。

[阅读原文](https://arxiv.org/abs/2611.38322)

## 内容

arXiv:2611.38322v1 Announce Type: cross
Abstract: Despite advances in machine learning for molecular spectroscopy, predicting excitation energies and transition moments across unseen molecular scaffolds remains challenging. We introduce SHINE (Semiempirical Hamiltonians Informed by Machine-Learned Neighborhood Environments for Excited States), a machine learning model which uses frozen MACE representations and rotation-invariant descriptors of local chemical environments to learn bounded corrections to semiempirical Hamiltonians. Using the simplified Pariser--Parr--Pople (PPP) $\pi$-electron Hamiltonian, we train corrections through restricted Hartree--Fock and configuration interaction singles calculations and evaluate predictions against Tamm--Dancoff time dependent density functional theory references on molecular scaffolds excluded from training. Joint training on optical and spin targets improves excitation energies, the singlet--triplet gap, oscillator strengths, and transition moment magnitudes relative to fixed PPP. These gains hold in both the favorable population, drawn from the top 15% by reference $S\_1$ local $\pi$ character, and the broader population without that cutoff. In the favorable population, the joint model reaches $S\_1$, $T\_1$ and signed gap mean absolute errors of 0.127, 0.118 and 0.105 eV, respectively. Within the same Hamiltonian, electric and magnetic transition moment magnitude errors are 0.270 $e\,a\_0$ and 0.231 $\mu\_{\mathrm{B}}$. Single-target supervision more than halves the joint model's $S\_1$ and $T\_1$ mean absolute errors, bringing them to 0.060 and 0.041 eV, respectively. The electric and magnetic specialists also lower their respective transition moment magnitude errors to 0.256 $e\,a\_0$ and 0.224 $\mu\_{\mathrm{B}}$. Together, these results show that learned corrections improve predictions within a reduced electronic description and motivate extending SHINE to richer semiempirical Hamiltonians.
