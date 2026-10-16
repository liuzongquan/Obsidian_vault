---
title: "TimeES: Probabilistic and Deterministic Time Series Forecasting via Evolutionary Spectra"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.32384"
tags: ["TimeES", "演化谱", "非平稳时间序列"]
---

# TimeES: Probabilistic and Deterministic Time Series Forecasting via Evolutionary Spectra

基于演化谱理论提出TimeES，把非平稳随机过程建模为受随机变量调制的演化表示，复杂度降至O(NK)。

[阅读原文](https://arxiv.org/abs/2609.32384)

## 内容

arXiv:2609.32384v2 Announce Type: replace-cross
Abstract: Real-world time series are inherently non-stationary, with trends, periodic patterns, and uncertainty evolving over time. While the Fourier domain offers a natural lens to model time series, current deep learning approaches do not explicitly model evolution and randomness in the Fourier spectra, which limits their ability to accurately predict both the expected trajectory and its uncertainty in non-stationary time series. Motivated by Evolutionary Spectra (ES) theory, we propose TimeES, a general framework that enables probabilistic and deterministic forecasting via the evolutionary spectra theory. Specifically, we derive a parameterizable evolutionary spectra formulation, recasting non-stationary random process modeling as learning an evolving representation modulated by random variables. Furthermore, we reduce the complexity of the estimated spectra from O(NM) to O(NK), where K << M/2, by exploiting Hermitian symmetry and spectral energy sparsity for frequency selection. Based on a simple linear backbone, our proposed TimeES achieves consistent state-of-the-art performance across both deterministic and probabilistic forecasting tasks, with high efficiency and interpretability. Code is available at: https://github.com/wwy155/TimeES.
