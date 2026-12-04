---
title: "Intensity-Constrained Markov Random Field Maximum A Posteriori Estimation on Extended Bose-Hubbard Lattices"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04400"
tags: ["Bose-Hubbard", "MRF MAP估计", "量子优化"]
---

# Intensity-Constrained Markov Random Field Maximum A Posteriori Estimation on Extended Bose-Hubbard Lattices

用扩展Bose-Hubbard模型的Fock空间编码MRF最大后验估计，粒子数守恒实现强度约束，7x7格点TDVP模拟逼近约束最优但未见量子优势证据。

[阅读原文](https://arxiv.org/abs/2612.04400)

## 内容

arXiv:2612.04400v1 Announce Type: cross
Abstract: Current qubit-based encodings of maximum a posteriori (MAP) estimation problems on Markov random fields (MRFs) use multiple qubits to encode the multi-level pixel values of an image. We use a Fock-space encoding on the extended Bose-Hubbard Hamiltonian, in which each pixel is represented by a single bosonic site whose occupation is its label. Quadratic data and smoothness terms map exactly onto the extended Bose-Hubbard model, with site-dependent on-site repulsion, attractive pairwise interactions, and an external chemical potential representing a noisy data term. In practice, we use a zero-padding uniform on-site potential for hardware realism. Starting with a fixed particle number N, particle-number conservation enforces the total-intensity constraint throughout the evolution. Hopping dynamics are utilized for an adiabatic quantum algorithm, producing an atomic ground-state filling approximating the MAP labeling for fixed N. We present two-site time-dependent variational principle (TDVP) simulations on 7x7 lattices benchmarked against number-conserving classical algorithms. The simulations approximate the constrained optimum, with accuracy improving with longer ramps, but provide no evidence of quantum advantage. The mapping offers a hardware-native testbed for constrained analog quantum optimization.
