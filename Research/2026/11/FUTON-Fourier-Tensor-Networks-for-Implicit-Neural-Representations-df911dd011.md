---
title: "FUTON: Fourier Tensor Networks for Implicit Neural Representations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.13414"
tags: ["FUTON", "隐式神经表示", "傅里叶基"]
---

# FUTON: Fourier Tensor Networks for Implicit Neural Representations

提出FUTON用低秩张量分解参数化傅里叶级数，图像拟合等任务上比12种等规模INR更快达到同等质量。

[阅读原文](https://arxiv.org/abs/2602.13414)

## 内容

arXiv:2602.13414v2 Announce Type: replace-cross
Abstract: Implicit neural representations (INRs) have emerged as powerful tools for encoding signals, yet dominant MLP-based designs often suffer from slow convergence, and how their accuracy depends on their size is known only empirically. We introduce FUTON (Fourier Tensor Network), which models signals as generalized Fourier series whose coefficients are parameterized by a low-rank tensor decomposition, read out by a linear or MLP head. FUTON combines complementary inductive biases: Fourier bases capture smoothness and periodicity, while the low-rank parameterization enforces low-dimensional spectral structure. Beyond universal approximation, we show that with a linear head, the best FUTON's error splits exactly into the truncation of the signal's series and the best low-rank error of its coefficients, which we bracket from the samples before training, with a FUTON that attains the upper bound. On image fitting, occupancy volumes, and novel view synthesis, against twelve INRs of matched size, FUTON achieves the best average quality, reaches the final quality of each task's strongest baseline 4-34x sooner than that baseline, infers fastest, and trains in the least memory.
