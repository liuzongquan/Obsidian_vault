---
title: "Argos: Adapt Rich Geometric Priors for Generalizable Online Scene-Change-Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.10181"
tags: ["Argos", "场景变化检测", "几何基础模型"]
---

# Argos: Adapt Rich Geometric Priors for Generalizable Online Scene-Change-Detection

基于几何基础模型特征联合做场景变化检测与3D重建，并发布大规模基准与实时在线系统Argos-SLAM。

[阅读原文](https://arxiv.org/abs/2610.10181)

## 内容

arXiv:2610.10181v2 Announce Type: replace
Abstract: Robots operating in dynamic environments require reliable detection of how their surroundings change over time. Existing learning-based methods largely rely on pairwise 2D image features, which struggle under large viewpoint changes and occlusions, are sensitive to noise, and show limited generalization across domains, while explicit 3D approaches typically require costly offline optimization. We show that the implicit 3D knowledge of Geometric Foundation Models (GFMs) provides a strong basis for addressing these limitations. We introduce Argos, which adapts GFM features for joint scene change detection and 3D reconstruction. To address data scarcity and take a step toward a foundation model for scene change detection, we introduce a large-scale benchmark comprising two synthetic datasets and one real-world dataset, and train jointly across diverse datasets to improve cross-domain generalization. We further introduce Argos-SLAM, a real-time system designed for robotics, which performs online change detection and change-aware 4D mapping. Across benchmarks, our framework substantially outperforms existing baselines, with gains of up to 42.01% in change IoU and 27.91% in F1, while supporting scalable deployment in changing real-world environments.
