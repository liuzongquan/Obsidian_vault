---
title: "FDAM: A Frequency-Direction-Aware Multi-Task Framework for Pavement Crack Grid Localization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 69
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19089"
tags: ["FDAM", "路面裂缝", "频域增强"]
---

# FDAM: A Frequency-Direction-Aware Multi-Task Framework for Pavement Crack Grid Localization

提出频域方向感知多任务框架FDAM，用频域增强与方向细化定位细小路面裂缝。

[阅读原文](https://arxiv.org/abs/2611.19089)

## 内容

arXiv:2611.19089v1 Announce Type: new
Abstract: Pavement crack grid localization remains challenging for thin and tiny cracks due to weak visual cues and background interference. Box detection often misses these cracks, while supervised semantic segmentation faces limited pixel-wise annotations and high labeling costs. In this paper, we propose a Frequency-Direction-Aware Multi-Task framework (FDAM) with box detection and grid classification branches. The core grid classification branch comprises Frequency-Domain Enhancement (FDE) and Directional Feature Refinement (DFR). FDE adaptively weights spectral bands and fuses reconstructed features with spatial features. DFR captures thin crack patterns through multi-scale strip convolutions, direction-sensitive modulation, and feature recalibration. Sparse positive cells and ambiguous local predictions motivate adaptive grid supervision. Adaptive Importance Reweighting emphasizes uncertain predictions and local label transitions, with focal supervision for all cells. Our contribution is to couple the box detection and grid classification branches through shared feature learning for pavement crack grid localization. We validate FDAM on our RoadDistress2026 dataset of thin and tiny cracks and further evaluate it on public datasets Crack500 and DeepCrack. The code is available at https://github.com/Lab-PANbin/FDAM
