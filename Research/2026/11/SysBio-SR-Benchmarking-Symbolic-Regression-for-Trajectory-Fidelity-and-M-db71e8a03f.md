---
title: "SysBio-SR: Benchmarking Symbolic Regression for Trajectory Fidelity and Mechanism Recovery in Systems Biology"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34106"
tags: ["符号回归", "系统生物学", "KineSelect"]
---

# SysBio-SR: Benchmarking Symbolic Regression for Trajectory Fidelity and Mechanism Recovery in Systems Biology

发布SysBio-SR基准，指出现有评价高估机制恢复程度，KineSelect使OOD外推R²提升19.2%。

[阅读原文](https://arxiv.org/abs/2611.34106)

## 内容

arXiv:2611.34106v1 Announce Type: cross
Abstract: Symbolic regression seeks to discover interpretable governing equations for dynamical systems from data. In systems biology, however, accurately reproducing system trajectories does not necessarily imply recovery of the underlying reaction mechanisms. Existing benchmarks evaluate numerical accuracy, expression complexity, or equation-level similarity, but not agreement between recovered reactions and reference mechanisms in biological systems. We introduce SysBio-SR, a benchmark of 198 literature-based biological ODE systems with reaction annotations spanning mass action, Michaelis--Menten, Hill, and complex kinetics. Trajectory fidelity is evaluated across all systems under in-distribution reconstruction and out-of-distribution (OOD) extrapolation, while mechanism recovery is assessed on the subset of 161 systems. We evaluate trajectory fidelity across 11 symbolic-discovery methods and assess mechanism recovery for three reaction-based methods. Joint analysis across systems highlights how severely trajectory-based evaluation overestimates true mechanism recovery. Motivated by these findings, we develop KineSelect, a framework that searches candidate reaction topologies under biologically grounded kinetic laws to select optimal mechanisms that balance trajectory fidelity with structural parsimony. Compared with the strongest baseline, KineSelect improves aggregate OOD extrapolation \(R^2\) by 19.2\% and overall reaction F1 score by 14.3\%.
