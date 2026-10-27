---
title: "Does VGGT Know What It Does Not Know?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.35806"
tags: ["VGGT", "位姿不确定性", "线性探针"]
---

# Does VGGT Know What It Does Not Know?

在VGGT冻结特征上加线性探针预测位姿失败，ROC-AUC达93.5%，优于其自带置信度。

[阅读原文](https://arxiv.org/abs/2610.35806)

## 内容

arXiv:2610.35806v1 Announce Type: new
Abstract: Feed-forward 3D reconstruction models such as VGGT regress cameras and geometry in a single forward pass, but they report no uncertainty for the camera poses they predict: an incorrect relative pose looks no different from a correct one. We ask whether the frozen model nonetheless knows when its pose is wrong. On HardMatch, a benchmark of 1,000 deliberately difficult image pairs on which VGGT fails on 35% of pairs, a linear probe on VGGT's frozen features predicts pose failure on held-out categories with ROC-AUC 93.5%, compared with 79.7% for VGGT's own point-map confidence and 77.7% for a classifier trained on all of VGGT's outputs. The probe catches failures VGGT is confident about, lets a downstream system abstain on the pairs it distrusts, and transfers without retraining to rotation failures on PhotoTourism and ScanNet-1500, beyond what co-visibility explains. This knowledge is absent from the per-image encoder: it is computed partway through the layers that fuse the two views, and the same holds for a second model, $\pi^3$. In essence, we find that VGGT knows more about its own failures than it reports.
