---
title: "Fast Reaction Energetics and Pathway Ranking at Coupled-Cluster Accuracy"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05372"
tags: ["PARC", "势函数", "耦合簇精度"]
---

# Fast Reaction Energetics and Pathway Ranking at Coupled-Cluster Accuracy

发布PARC原子间势，在9534个小分子反应上微调后势垒MAE低于1 kcal/mol，并比DFT快至多5900倍。

[阅读原文](https://arxiv.org/abs/2612.05372)

## 内容

arXiv:2612.05372v1 Announce Type: cross
Abstract: Predicting kinetics and selectivity across competing reaction pathways demands accurate relative transition-state energies, as small barrier errors can invert pathway ordering and shift rate constants by orders of magnitude. Coupled-cluster theory delivers the required accuracy, yet its steep computational cost prohibits routine evaluation across reaction networks and large organic molecules. Here we present PARC (Pathway Ranking at Coupled-Cluster Accuracy), an interatomic potential fine-tuned from the pretrained UMA model solely on CCSD(T)-F12a total energies of 9,534 small gas-phase reactions from the revisited RDB7 dataset. PARC predicts thermodynamically consistent forward barriers, backward barriers, and reaction energies, achieving mean absolute errors (MAEs) below 1 and 0.3 kcal/mol for barriers and reaction energies, respectively. For reactants excluded from training, PARC correctly ranks 97% of competing pathway pairs separated by 2-5 kcal/mol. Moreover, the signed barrier difference between pretrained UMA and PARC provides a reference-free diagnostic that identifies transition states with difficult electronic structure from geometries alone. Despite training exclusively on reactions with at most seven heavy atoms, PARC transfers to 224 external barriers with transition states of up to 63 atoms, outperforming {\omega}B97M-V/def2-TZVPD while running up to 5,900 times faster. Paired with published thermal and solvent corrections, PARC reproduces experimental solution-phase activation free energies with an MAE of 1.92 kcal/mol (vs 2.97-4.47 kcal/mol for four density functionals) and predicts an 81% Diels-Alder endo fraction (vs 51% for B3LYP), closely matching experiment (79%). PARC thus breaks the density-functional accuracy ceiling of foundation interatomic potentials, making coupled-cluster-level reaction kinetics and selectivity practical across realistic molecular scales.
