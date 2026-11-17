---
title: "Newton-PINet: A fast physics-informed neural network with Newton linearization for meta-learning nonlinear PDEs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20609"
tags: ["Newton-PINet", "PINN", "非线性PDE"]
---

# Newton-PINet: A fast physics-informed neural network with Newton linearization for meta-learning nonlinear PDEs

提出带Newton线性化的物理信息网络元学习框架，非线性反应扩散基准上相对误差低至三个数量级。

[阅读原文](https://arxiv.org/abs/2611.20609)

## 内容

arXiv:2611.20609v1 Announce Type: cross
Abstract: Scientific machine learning has opened new avenues for solving parameterized partial differential equations (PDEs), enabling models to learn a family of PDEs and generalize to unseen instances. In this context, data-driven operator learning methods typically require large training datasets, while physics-informed neural networks (PINNs) suffer from difficult optimization and limited generalization, especially for nonlinear PDEs. We propose Newton-PINet, a physics-informed network enhanced by Newton linearization, offering an effective meta-learning framework for nonlinear PDEs. Newton-PINet (i) employs a physics-informed multilayer network with skip connections, where the output-layer weights are solved by least squares; (ii) adopts a two-stage learning strategy that first leverages gradient-based training to learn robust representations from the available training tasks, and then performs gradient-free fine-tuning on the output layer for fast task-specific generalization; and (iii) incorporates a Newton linearization method to speed up the least-squares iteration for nonlinear PDE problems. On a challenging nonlinear reaction-diffusion benchmark, Newton-PINet achieves up to three orders of magnitude lower relative error than recent neural solvers, while using 16x fewer training tasks and over an order of magnitude less training time (about 5 minutes versus several hours). This work advances the meta-learning of PINNs toward data-efficient, fast, and generalizable physics solvers. The code and datasets are publicly available at: https://github.com/fycAIwj/Newton-PINet.
