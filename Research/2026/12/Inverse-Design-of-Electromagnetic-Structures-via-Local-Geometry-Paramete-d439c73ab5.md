---
title: "Inverse Design of Electromagnetic Structures via Local Geometry Parameterization and Latent Space Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39965"
tags: ["电磁结构", "逆向设计", "潜空间优化"]
---

# Inverse Design of Electromagnetic Structures via Local Geometry Parameterization and Latent Space Optimization

提出几何参数化加潜空间优化的两步逆设计框架，仿真次数较直接优化少3.9倍。

[阅读原文](https://arxiv.org/abs/2611.39965)

## 内容

arXiv:2611.39965v2 Announce Type: replace
Abstract: Conventional optimization of integrated electromagnetic (EM) structures is limited by the geometric flexibility of predefined topologies, whereas pixel-based inverse design explores a much larger design space at the expense of numerous EM simulations. This work presents a two-step inverse design framework that combines local geometry parameterization with latent-space optimization. First, a constrained geometry generator enables independent variation of conductor widths, positions, metal layers, and surrounding ground structures while enforcing electrical connectivity and geometric constraints. Second, an autoencoder trained on generated layouts without EM simulation learns a continuous representation of these geometric variations. Optimization is performed in this latent space, with each candidate reconstructed into a valid multilayer layout and evaluated through full-wave EM simulation and circuit-level optimization. The proposed approach is compared with conventional parameter optimization, direct optimization of the local geometry parameters, and pixel-based direct binary search. For a quadrature-coupler design, latent-space optimization reaches a specified objective value with approximately 3.9 times fewer EM simulations than direct local-parameter optimization and 45 times fewer than direct binary search. Three broadband quadrature couplers were fabricated in 65-nm CMOS for the 10-20, 25-50, and 30-60 GHz bands, achieving measured insertion losses below 1.5 dB, amplitude imbalances below 1 dB, and phase imbalances below 2 degrees, in active areas of 0.16, 0.067, and 0.044 mm2, respectively.
