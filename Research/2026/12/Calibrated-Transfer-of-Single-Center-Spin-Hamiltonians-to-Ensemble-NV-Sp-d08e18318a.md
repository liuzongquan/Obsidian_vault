---
title: "Calibrated Transfer of Single-Center Spin Hamiltonians to Ensemble NV Spectroscopy"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.35016"
tags: ["NV色心", "符号回归", "自旋哈密顿量"]
---

# Calibrated Transfer of Single-Center Spin Hamiltonians to Ensemble NV Spectroscopy

提出物理约束的符号回归流程，把单中心自旋哈密顿量结构迁移为系综NV光谱模型，零场系综频率均方根误差降低56.2%。

[阅读原文](https://arxiv.org/abs/2610.35016)

## 内容

arXiv:2610.35016v2 Announce Type: replace-cross
Abstract: Nitrogen-vacancy (NV) centers in diamond are established platforms for room-temperature nanoscale quantum sensing. However, heterogeneous local environments, including variations in strain, magnetic fields, and temperature-dependent resonance shifts, produce broadened, overlapping ensemble spectra that complicate physical characterisation. Here, we develop a physics-constrained symbolic-regression pipeline that transfers experimentally characterised single-center spin-Hamiltonian structures into a calibrated ensemble model. A constrained search identifies Hermitian operator terms from single-center optically detected magnetic resonance (ODMR) spectra, fits their coefficients, and retains the resulting Hamiltonians as physical references for ensemble reconstruction. Individual spectral responses are generated and combined through explicit weighting, while ensemble calibration accounts for resonance shifts, local disorder, crystallographic orientations, and optical readout. Using public experimental data, the approach reduces zero-field ensemble held-frequency root-mean-square error by 56.2% relative to matched uncorrected composition. Independently, controlled QuTiP simulations of 128-site ensembles spanning four NV orientations demonstrate prediction at a withheld magnetic field of 5.17 mT, following calibration at 0 and 3 mT, with errors comparable to the imposed noise level. Noise and spectral sampling benchmarks further show predictive robustness within the model family while revealing the trade-off between spectral prediction and microscopic parameter inference. By preserving experimentally identified local spin structures while accounting for sample-dependent spectral variations, this approach links individual-center physics to collective optical readout, providing an interpretable framework for heterogeneous ensemble characterisation in NV quantum sensing.
