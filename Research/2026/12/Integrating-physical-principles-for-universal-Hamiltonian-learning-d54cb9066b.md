---
title: "Integrating physical principles for universal Hamiltonian learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.36135"
tags: ["UniTB", "哈密顿量", "材料模拟"]
---

# Integrating physical principles for universal Hamiltonian learning

提出融合紧束缚物理先验的通用E(3)等变哈密顿量学习框架UniTB，跨68元素达亚meV精度。

[阅读原文](https://arxiv.org/abs/2610.36135)

## 内容

arXiv:2610.36135v2 Announce Type: replace-cross
Abstract: Universal machine-learned Hamiltonians directly bypass time-consuming iterative Kohn-Sham calculations for electronic-structure prediction. However, achieving transferability across chemical space alongside accuracy and efficiency remains a fundamental challenge. Here we introduce UniTB, a universal E(3)-equivariant Kohn-Sham Hamiltonian learning framework that integrates physical principles inspired by tight-binding theory. UniTB routes experts via neutral-atom priors, captures long-range electrostatics through charge equilibration and suppresses spurious states by spectral projection. To improve efficiency, we develop fused SO(2) kernels and UniTB-Flash, which builds priors from $O(N)$ two-center rather than $O(N\log N)$ real-space grid integrals. Trained on crystals spanning 68 elements, UniTB reaches sub-meV matrix-element accuracy on out-of-distribution compounds. Beyond crystals, both models accurately predict optics and conductivity of unseen amorphous solids without fine-tuning. A two-stage screen of 16,195 crystals across five industrial domains yields promising candidates, including experimentally reported thermoelectrics. These results establish UniTB as a physically grounded, transferable framework for materials simulation and discovery.
