---
title: "Simple Baselines for Fetal Brain Unsupervised Anomaly Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28505"
tags: ["胎儿脑MRI", "无监督异常检测", "体素年龄"]
---

# Simple Baselines for Fetal Brain Unsupervised Anomaly Detection

提出体素级脑龄估计的无监督异常检测，在1317例胎儿脑MRI上实现定位与跨域泛化。

[阅读原文](https://arxiv.org/abs/2611.28505)

## 内容

arXiv:2611.28505v1 Announce Type: new
Abstract: Unsupervised anomaly detection (UAD) offers a promising approach to fetal brain magnetic resonance imaging (MRI) analysis, where pathological data are scarce. Existing methods rely mainly on brain age prediction or image reconstruction, but are limited by noisy gestational age (GA) labels, lack of lesion localization, or poor cross-domain generalization. We propose FetalBUAD, a UAD framework based on voxel-level brain age estimation. A joint multi-task network predicts global brain age, voxel-level brain age maps, and brain segmentation to establish an internal biological brain age reference, reducing reliance on clinically recorded GA. Uncertainty-aware voxel-level brain age gap maps are then used for anomaly localization. Experiments on 1,317 internal fetal brain MRI volumes and an external benchmark demonstrate state-of-the-art anomaly detection performance and improved cross-domain generalization. FetalBUAD also generates anatomically interpretable maps that localize diverse fetal brain abnormalities. Our code is publicly available at: https://github.com/birthlab/FetalBUAD.
