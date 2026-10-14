---
title: "CrystalJev: calibrated foundation-model probabilities decide what to compute next in materials discovery"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.06985"
tags: ["材料发现", "校准概率", "DFT"]
---

# CrystalJev: calibrated foundation-model probabilities decide what to compute next in materials discovery

提出CrystalJev，用一次前向给出校准稳定概率与是否升级到DFT的决策规则。

[阅读原文](https://arxiv.org/abs/2610.06985)

## 内容

arXiv:2610.06985v2 Announce Type: replace-cross
Abstract: Atomistic foundation models screen hypothetical crystals by thresholding predicted energies, an output that states neither how likely a candidate is to be stable nor whether more computation would change the decision. CrystalJev reads one forward pass of a frozen potential on the unrelaxed structure and returns calibrated probabilities, conformal guarantees and a rule for escalating candidates to relaxation or density-functional theory (DFT). Across 65 Matbench Discovery models, threshold calls hide cost assumptions, and ordering slower computation by its value for the decision, rather than by probability, recovers most of its benefit at a tenth of its cost. In a registered prospective test with 2,100 DFT calculations on ionic substitutions, forecasts calibrated on existing data over-stated the stable fraction of new candidates by 0.9--2.2 percentage points, because the population had shifted, not the labelling protocol; a few hundred labels from the new pool removed this bias more reliably than label-free corrections.
