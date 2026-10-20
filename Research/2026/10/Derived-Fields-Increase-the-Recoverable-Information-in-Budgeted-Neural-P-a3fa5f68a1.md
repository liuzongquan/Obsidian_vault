---
title: "Derived Fields Increase the Recoverable Information in Budgeted Neural PDE Surrogate"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.29224"
tags: ["DerivOpt", "神经PDE代理", "量化误差"]
---

# Derived Fields Increase the Recoverable Information in Budgeted Neural PDE Surrogate

提出DerivOpt，在预算约束下选择原始与派生场及比特分配，降低PDE代理rollout误差。

[阅读原文](https://arxiv.org/abs/2603.29224)

## 内容

arXiv:2603.29224v2 Announce Type: replace-cross
Abstract: For neural surrogates of time-dependent partial differential equations (PDEs), storage and memory budgets require training data to be obtained by coarsening and quantizing very-high-resolution numerical simulations. Fine-scale information can thus be lost before it reaches the model. We analyze this effect in periodic incompressible Navier-Stokes: quantization spreads error evenly over the retained modes, so the finest retained band, which holds the least energy, is the most corrupted, and velocity and vorticity are distorted differently under the same operator. Building on this analysis, we propose Derived-Field Optimization (DerivOpt), which chooses which primitive and derived fields to carry from a supplied library, and how many bits each receives, by exactly minimizing a closed-form posterior risk under a calibrated channel model. This optimization problem always has an optimum and requires no knowledge of the governing equation. On PDEBench, DerivOpt not only lowers the pooled rollout nRMSE but also substantially reduces the fine-band error. These gains are already present in the predictor-free input state and add to those of a multiscale architecture. Which fields are carried, and at what precision, is thus an optimizable design variable upstream of the predictor that determines how much information a fixed budget leaves recoverable.
