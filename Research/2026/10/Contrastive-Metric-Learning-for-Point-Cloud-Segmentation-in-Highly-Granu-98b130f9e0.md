---
title: "Contrastive Metric Learning for Point Cloud Segmentation in Highly Granular Detectors"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.23356"
tags: ["对比度量学习", "点云分割", "量热器"]
---

# Contrastive Metric Learning for Point Cloud Segmentation in Highly Granular Detectors

提出基于监督对比度量学习的点云分割方法，在高粒度量热器数据上优于对象凝聚方法。

[阅读原文](https://arxiv.org/abs/2603.23356)

## 内容

arXiv:2603.23356v2 Announce Type: replace-cross
Abstract: We propose a novel clustering approach for point-cloud segmentation based on supervised contrastive metric learning (CML). Rather than predicting cluster assignments or object-centric variables, the method learns a latent representation in which points belonging to the same object are embedded nearby while unrelated points are separated. Clusters are then reconstructed using a density-based readout in the learned metric space, decoupling representation learning from cluster formation and enabling flexible inference. The approach is evaluated on simulated data from a highly granular calorimeter, where the task is to separate highly overlapping particle showers represented as sets of calorimeter hits. A direct comparison with object condensation (OC) is performed using identical graph neural network backbones and equal latent dimensionality, isolating the effect of the learning objective. The CML method produces a more stable and separable embedding geometry for both electromagnetic and hadronic particle showers, leading to improved local neighbourhood consistency, a more reliable separation of overlapping showers, and better generalization when extrapolating to unseen multiplicities and energies. This translates directly into higher reconstruction efficiency and purity, particularly in high-multiplicity regimes, as well as improved energy resolution. In mixed-particle environments, CML maintains strong performance, suggesting robust learning of the shower topology, while OC exhibits significant degradation. These results demonstrate that similarity-based representation learning combined with density-based aggregation is a promising alternative to object-centric approaches for point cloud segmentation in highly granular detectors.
