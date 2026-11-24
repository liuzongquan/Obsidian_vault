---
title: "CIS-Transolver: A neural operator for fine-scale automotive aerodynamic flow prediction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.26337"
tags: ["CIS-Transolver", "神经算子", "汽车气动"]
---

# CIS-Transolver: A neural operator for fine-scale automotive aerodynamic flow prediction

提出结合局部多尺度矩与跨层状态的神经算子，五个气动预测任务相对误差平均降8.72%。

[阅读原文](https://arxiv.org/abs/2610.26337)

## 内容

arXiv:2610.26337v4 Announce Type: replace-cross
Abstract: Automotive aerodynamic optimization requires accurate predictions of both vehicle-scale pressure and velocity distributions and local fine-scale spatial variations near complex geometries. Spectral bias in neural operators hinders the fitting of high-frequency spatial components, limiting fine-scale flow prediction. To mitigate this bias, we propose CIS-Transolver, an automotive flow prediction method that combines spatial representations of local multiscale variations with cross-layer state updates. Geometric moments of orders zero through two encode local feature increments and their spatial correlations, while current observations are combined with states retained from preceding layers to form cross-layer memory. This memory is fed back through the value branch of Physics-Attention at each layer, allowing local fine-scale variations to continually inform the prediction of the overall flow field. CIS-Transolver is evaluated on three public automotive flow datasets, ShapeNet-Car, AhmedML, and DrivAerNet++, for predicting vehicle surface pressure and surrounding three-dimensional pressure and velocity fields. Across all five prediction tasks, it achieves the lowest mean relative L2 errors and corresponding high-frequency spectral errors among the methods compared. Relative to the best-performing baseline for each task and metric, the relative reductions, averaged across the five tasks, are 8.72% and 16.06%, respectively. Spatial increment analysis further demonstrates improved prediction of local pressure and velocity variations. These improvements in overall flow accuracy and high-frequency prediction provide more accurate flow information for automotive aerodynamic performance assessment and design optimization.
