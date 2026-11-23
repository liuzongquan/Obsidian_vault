---
title: "BioEmu2: Scalable Emulation of Biomolecular Dynamics"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27924"
tags: ["BioEmu2", "生物分子动力学", "生成模型"]
---

# BioEmu2: Scalable Emulation of Biomolecular Dynamics

发布BioEmu2生成模型，统一结构预测、平衡采样与时间演化，自由能误差约1 kcal/mol且比分子动力学快数个数量级。

[阅读原文](https://arxiv.org/abs/2611.27924)

## 内容

arXiv:2611.27924v1 Announce Type: new
Abstract: Despite major advances in structure prediction, modelling the motions and interactions that drive biomolecular function at scale remains a central challenge. We introduce BioEmu2, a generative model for atomically resolved biomolecular structures combining static structure prediction, equilibrium sampling and time evolution, that samples orders of magnitude faster than molecular dynamics (MD). Trained on experimental and synthetic structures and extensive MD data, it supports multi-component systems containing proteins, nucleic acids, modified residues, ligands and ions. Structure-prediction accuracy is comparable to top open-weight biomolecular folding models, and a context parallel mode enables prediction of megadalton complexes. Equilibrium distributions approximate MD references with free-energy errors near 1 kcal/mol across tested proteins and complexes. Time propagation predicts long-timescale dynamical trajectories and kinetics of binding and conformational changes. Generated structures can be controlled by conditioning on residue contacts or steering with user-defined bias potentials. Enhanced sampling enables free energy calculation involving rare states. BioEmu2 makes the study of biomolecular ensembles and dynamics scalable.
