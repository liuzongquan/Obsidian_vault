---
title: "Effects of Laser Beam Width and Measurement Noise on Tree Diameter Estimation in Laser Scanning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13739"
tags: ["激光扫描", "树径估计", "测量噪声"]
---

# Effects of Laser Beam Width and Measurement Noise on Tree Diameter Estimation in Laser Scanning

研究激光束宽与测量噪声对树干直径估计的影响，并提出偏差补偿使RMSE达亚厘米级。

[阅读原文](https://arxiv.org/abs/2611.13739)

## 内容

arXiv:2611.13739v1 Announce Type: new
Abstract: Laser scanning has been utilized for decades to measure tree structure and geometry. Despite continuous advances in sensor technology, uncertainties arising from scanner characteristics and measurement conditions has remained relevant sources of error. In particular, factors such as laser beam diameter can introduce both systematic and random errors in the reconstructed tree geometry. This study investigates the main sources of these errors in mobile laser scanning (MLS) and quantifies their effects on stem curve (stem diameter) estimation. We discovered through simulations and experiments that the heteroscedasticity (difference in variance in ranging and scan angle) in the measurement noise is a key factor along with the beam width of the lidar, which cause the bias of the diameter estimates to depend not only on distance, but also on the tree diameter. We demonstrated that this bias can be reliably predicted and negated for trees with a diameter at the breast height greater than 10 cm using technical specifications of the sensor without any additional calibration. In experiments, the proposed bias compensation method reduced the root-mean-square error of stem diameter estimates to sub-centimeter level on boreal forest test sites. However, for small trees with diameter below 10 cm, the diameter bias becomes sensitive to the diameter of the tree$\unicode{x2013}$an unknown factor$\unicode{x2013}$and other factors, such as different bark and out-of-roundness of the stem, limiting the precision of lidar for measuring geometry of trees and applicability of the presented method.
