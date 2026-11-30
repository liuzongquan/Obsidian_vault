---
title: "The Dynamics of Spectral Bias in Operator Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34988"
tags: ["谱偏差", "算子学习", "特征基"]
---

# The Dynamics of Spectral Bias in Operator Learning

分析神经算子训练动力学，指出谱偏差由训练更新核的特征基决定而非波数基。

[阅读原文](https://arxiv.org/abs/2611.34988)

## 内容

arXiv:2611.34988v1 Announce Type: cross
Abstract: Spectral bias is the phenomenon where neural networks learn the low-wavenumber content of a target before its high-wavenumber content. We analyze the training dynamics of neural operators on the discrete Poisson problem and find that the bias is a property of the eigenbasis of the kernel that governs the training update, not of the wavenumber basis in which it is usually reported. A model that does not learn the operator retains its error in the eigendirections of this kernel with small eigenvalues, the rates at which training contracts the error. Under smooth forcing, which places little variance at high wavenumbers, every model, linear or nonlinear, has small eigenvalues along eigenvectors with high-wavenumber content. Under white forcing the linear models learn the operator, while the nonlinear models retain error in slow directions that depend on the coupling between training samples in the kernel and, for the GELU dense network, vanish when that coupling is removed. A representation that omits a set of modes has a zero eigenvalue for each of them. How the retained error appears in wavenumber then depends on how these eigendirections project onto the sine modes. When they are the sine modes, as for a spectral operator or a linear Fourier neural operator under smooth forcing, each wavenumber has its own rate and the error concentrates at high wavenumbers. When they are delocalized, as for dense networks under both forcings, the error has the same magnitude at every wavenumber. The spectrum of the true solution falls with wavenumber, so the relative error grows once the true solution drops below the error, and spectral bias appears without any mode being learned more slowly than another. The eigenvalues decide how much error remains and the eigenvectors decide where it appears in wavenumber. The high-wavenumber bias usually reported is this retained error seen in the sine basis.
