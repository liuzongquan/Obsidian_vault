---
title: "Automated Numerical Stability Analysis of Deep Learning Operators"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.25494"
tags: ["数值稳定性", "算子验证", "CESTAC"]
---

# Automated Numerical Stability Analysis of Deep Learning Operators

提出统一软件工具对深度学习算子做随机数值验证，可单次计算检测不稳定来源并监控训练推理。

[阅读原文](https://arxiv.org/abs/2607.25494)

## 内容

arXiv:2607.25494v4 Announce Type: replace-cross
Abstract: Finite-precision arithmetic unavoidably introduces numerical approximation errors. Numerical computations may use insufficient precision or an improper formulation, which leads to numerical instability. In this paper, we introduce a unified software tool for stochastic numerical validation of deep-learning operators. The tool follows CESTAC on supported exposed operations and uses an operator-level data-perturbation approximation for GEMM-like kernels. Our developed software not only enables numerical validation with a single computation pass but also detects the sources of numerical instability and provides numerical stability monitoring during deep learning training and inference. We verified its effectiveness on the detection of polluted operators with injected numerical instabilities across various tasks. We believe that our developed method and tools provide valuable insights into developing numerically stable computing kernels, which are particularly critical for numerically stable and efficient deep learning training and inference.
