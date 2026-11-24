---
title: "Neural Field Thermal Tomography: A Differentiable Physics Framework for Non-Destructive Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.11045"
tags: ["NeFTY", "热层析成像", "神经场"]
---

# Neural Field Thermal Tomography: A Differentiable Physics Framework for Non-Destructive Evaluation

提出NeFTY硬约束神经场框架，用可微热求解器做三维逆热传导，在合成与真实热成像上优于基线。

[阅读原文](https://arxiv.org/abs/2603.11045)

## 内容

arXiv:2603.11045v3 Announce Type: replace-cross
Abstract: Inverse problems for stiff parabolic partial differential equations (PDEs), such as the inverse heat conduction problem (IHCP), are severely ill-posed: the forward map rapidly damps high-frequency interior structure before it reaches the boundary. Soft-constrained physics-informed neural networks (PINNs), which embed the PDE as a residual penalty, decouple the diffusivity from the surface data in their standard two-network inverse formulation, and the evaluated variants fit boundary measurements while leaving the interior field essentially untouched. We propose Neural Field Thermal Tomography (NeFTY), a hard-constrained neural field framework for label-free three-dimensional inverse heat conduction. NeFTY represents the unknown diffusivity as a continuous coordinate-based neural network, and at every optimization step passes the candidate field through a differentiable implicit-Euler heat solver with harmonic-mean interface flux, so that the simulated temperature satisfies the discretized heat equation up to the solver tolerance. Adjoint gradients propagate the surface reconstruction error back to the network weights at solver-level memory cost, making test-time inversion tractable on a single GPU. Across synthetic 3D benchmarks, NeFTY outperforms soft-constrained PINN variants, a voxel-grid baseline, and classical L-BFGS voxel inversion through the same solver on label-free volumetric recovery, and it transfers to real thermography data, surpassing classical signal-processing baselines in both defect segmentation and depth estimation. Additional details at https://cab-lab-princeton.github.io/nefty/
