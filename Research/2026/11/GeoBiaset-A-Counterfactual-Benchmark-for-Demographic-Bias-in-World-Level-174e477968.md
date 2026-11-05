---
title: "GeoBiaset: A Counterfactual Benchmark for Demographic Bias in World-Level Geolocalization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06085"
tags: ["GeoBiaset", "地理定位偏差", "反事实基准"]
---

# GeoBiaset: A Counterfactual Benchmark for Demographic Bias in World-Level Geolocalization

提出GeoBiaset基准，用插入不同种族人物的反事实图像评测地理定位模型的群体偏差，发现洲级精度下降16-47%。

[阅读原文](https://arxiv.org/abs/2611.06085)

## 内容

arXiv:2611.06085v1 Announce Type: new
Abstract: World-level image geolocalization is an increasingly important task, yet the biases of current models remain poorly understood. Prior work has identified coarse dataset imbalances noting, for instance, that some cities are absent from training sets and that models tend to perform better in wealthier regions. However, no one has yet examined which visual cues drive these disparities. To do so, we introduce GeoBiaset, the first benchmark designed to measure how geolocalization models are influenced by the apparent race of a person inserted into the image foreground. The dataset consists of 9,541 images, pairing existing geotagged background images with counterfactual edits spanning seven races, holding the ground-truth coordinates fixed. Controlled masking experiments show that occlusion and background drift do not fully explain geolocalization degradation. Alongside the benchmark, we introduce the Person-Origin Perturbation Indicators (POPI), novel metrics that quantify model resilience to these demographic perturbations by measuring whether predictions are pulled toward the region associated with the inserted group. Our evaluation of state-of-the-art geolocalization and multimodal large language models reveals a 16-47% drop in continent-level performance when a subject from a demographically mismatched group is inserted. A landmark versus no-landmark analysis and gradient-weighted heatmaps show that models preferentially attend to geographic landmarks when present, but shift attention to facial features in their absence.
