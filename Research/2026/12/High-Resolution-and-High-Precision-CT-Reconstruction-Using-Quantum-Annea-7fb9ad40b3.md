---
title: "High-Resolution and High-Precision CT Reconstruction Using Quantum Annealing under a Limited Qubit Budget"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03117"
tags: ["DeQuR", "量子退火", "CT重建"]
---

# High-Resolution and High-Precision CT Reconstruction Using Quantum Annealing under a Limited Qubit Budget

提出DeQuR决策编码量子重建，将量子比特用于更新决策，在有限量子比特预算下实现512×512高分辨率高精度CT重建。

[阅读原文](https://arxiv.org/abs/2612.03117)

## 内容

arXiv:2612.03117v1 Announce Type: cross
Abstract: The use of Ising hardware, such as quantum annealers and coherent Ising machines, represents an emerging paradigm for computed tomography (CT) reconstruction. However, these devices are currently limited to solving quadratic unconstrained binary optimization (QUBO) problems of restricted size. Existing methods encode the intensity of each pixel with multiple qubits, so the required number of qubits is the product of the number of pixels and the number of intensity bits, and a limited qubit budget makes it difficult to achieve both high image resolution and high intensity precision. We propose Decision-encoded Quantum Reconstruction (DeQuR), in which qubits represent update decisions instead of intensities: at each iteration, continuous pixel updates are generated on the classical side, and a QUBO of fixed size decides which of them are applied together. This decision encoding makes the size of each solve independent of the image size and keeps intensities continuous, thereby achieving both high resolution (up to 512x512 pixels in this work) and high precision under a limited qubit budget. Moreover, because each qubit decides only whether one pixel is updated, pairwise regularizers such as anisotropic total variation (TV) can be written into the QUBO exactly, without approximation or auxiliary variables. Systematic experiments on simulated and measured CT data, covering reconstruction quality, the effects of the solver and the initialization, and scaling with image size, show that DeQuR reliably achieves high-resolution, high-precision CT reconstruction and that the resulting QUBOs can be solved in closed loop on a coherent Ising machine.
