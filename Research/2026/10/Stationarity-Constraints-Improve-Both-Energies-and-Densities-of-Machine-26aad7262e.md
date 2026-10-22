---
title: "Stationarity Constraints Improve Both Energies and Densities of Machine-Learned Exchange-Correlation Functionals"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30022"
tags: ["交换关联泛函", "神经网络meta-GGA", "密度泛函"]
---

# Stationarity Constraints Improve Both Energies and Densities of Machine-Learned Exchange-Correlation Functionals

以Brillouin残差作为免自洽正则训练神经meta-GGA，在原子化能与分子密度上同时超过SCAN。

[阅读原文](https://arxiv.org/abs/2610.30022)

## 内容

arXiv:2610.30022v1 Announce Type: cross
Abstract: Empirical exchange-correlation functionals are fitted on fixed orbitals but used self-consistently, so better energies often come with worse densities. We show that the Brillouin residual of a trained functional on the Kohn-Sham orbitals of an accurate density controls, to first order, both the self-consistent density shift and the gap between fitted and self-consistent energies. Penalizing it requires no self-consistent-field solution during training. Trained on 6 energies and 11 CCSD densities, a neural meta-GGA surpasses SCAN in both atomization energies and densities of unseen molecules.
