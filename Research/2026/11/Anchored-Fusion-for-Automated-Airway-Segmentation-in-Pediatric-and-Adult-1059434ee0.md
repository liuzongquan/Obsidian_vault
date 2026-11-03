---
title: "Anchored Fusion for Automated Airway Segmentation in Pediatric and Adult CT"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.40702"
tags: ["A-Fuse", "气道分割", "胸部CT"]
---

# Anchored Fusion for Automated Airway Segmentation in Pediatric and Adult CT

提出A-Fuse融合多模型气道分割结果，成人CT Dice 93.24%、儿童94.15%，并开源为Web应用。

[阅读原文](https://arxiv.org/abs/2610.40702)

## 内容

arXiv:2610.40702v1 Announce Type: cross
Abstract: Airway segmentation from chest CT enables branch-level measurement of airway size and growth, but peripheral bronchi remain hard to segment, particularly in children, whose airways are smaller and for whom few annotated scans exist. Different models recover complementary branches of the airway tree. Their union improves overall tree coverage but also introduces disconnected non-airway objects. We propose anchored fusion (A-Fuse), which takes the voxel-wise union of TfeNet, a retrained MEDPSeg and a reimplemented AirMorph and retains the connected component with greatest overlap with the AirMorph mask. On 30 held-out adult CTs from the ATM'26 training set, A-Fuse reaches a Dice score of 93.24% and the highest branch detection rate among compared methods (92.05%). On nine pediatric scans, it reaches 94.15% Dice and 68.79% branch detection. A-Fuse retains the airway tree in all 39 test scans, whereas keeping the largest component selects a non-airway object in four. A-Fuse is deployed as an automated web application and we release all code, trained weights and an open-source ITK-SNAP extension for 3D tubular segmentation editing.
