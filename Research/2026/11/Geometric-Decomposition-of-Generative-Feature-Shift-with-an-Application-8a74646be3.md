---
title: "Geometric Decomposition of Generative Feature Shift with an Application to Classifier-Free Guidance Scheduling"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36791"
tags: ["BW距离分解", "特征偏移", "CFG调度"]
---

# Geometric Decomposition of Generative Feature Shift with an Application to Classifier-Free Guidance Scheduling

将特征二阶矩的Bures-Wasserstein距离分解为谱与组织能量，并用于CFG调度改进SDXL类别检测。

[阅读原文](https://arxiv.org/abs/2611.36791)

## 内容

arXiv:2611.36791v1 Announce Type: new
Abstract: Generative interventions reshape feature distributions in ways that distance alone does not capture: two image collections can lie equally far from a reference yet redistribute feature variation differently. We decompose the squared Bures-Wasserstein (BW) distance between feature second-moment operators into spectral and organizational energies. These measure displacement within and across reference eigenspaces, respectively, and sum exactly to the squared distance. For trace-one operators, we derive a lower bound on spectral energy determined by distance alone. In controlled Gaussian mixtures at comparable BW distances, coverage imbalance produces predominantly spectral displacement, while mode merging and spurious-mode addition produce predominantly organizational displacement at the tested bandwidth. On CIFAR-10, we predict whether incoming images belong to a class already present in the reference collection or to a previously absent class. At fixed replacement fractions, adding spectral allocation features to a DINOv2 baseline with BW distance, Vendi diversity, Gaussian MMD$^2$, and replacement-weighted CMMD reduces held-out Brier error by 16.6%, with only a small predictive gain at matched BW distance. Spectral share also falls as the reference contains more distinct images per class, under both fixed replacement and matched BW distance. In SDXL, tracking spectral energy above the lower bound identifies an early response to classifier-free guidance and suggests a schedule to test. With only five guided updates in each schedule, applying guidance at the start rather than the end of the middle-noise interval increases final requested-category detection from 43.9% to 68.2%. Code is available at https://github.com/jihyoungyi/bw-geometry.
