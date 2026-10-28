---
title: "GAUGE: Group-Wise View-Inconsistency Rectification for Feed-Forward 4D Tracking"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.32596"
tags: ["GAUGE", "4D追踪", "视角不一致"]
---

# GAUGE: Group-Wise View-Inconsistency Rectification for Feed-Forward 4D Tracking

提出免训练后处理模块GAUGE，用少量度量锚点校正分组视角不一致，端点误差降15.1%-62.6%。

[阅读原文](https://arxiv.org/abs/2609.32596)

## 内容

arXiv:2609.32596v2 Announce Type: replace-cross
Abstract: Feed-forward models regress dense 3D point trajectories directly from monocular video, yet the residual after global alignment is substantial and lacks a structural explanation. Measured on dynamic query points across models and datasets, the error concentrates along the view direction, while the scale correction each motion group requires differs. The predicted displacement direction nevertheless supports reliable grouping, with a median angle far below the 90{\deg} random baseline. The systematic part of the residual is therefore a family of radial degrees of freedom per motion group, along directions 2D observations cannot constrain. We call it group-wise view inconsistency. We present GAUGE (Group-wise Adaptive Unsupervised Gauge Estimation), a training-free and model-agnostic post-hoc module. It recovers motion groups from direction consistency and spatial connectivity, then estimates a per-frame radial scale and group-level translation from 1% to 5% metric anchors, four degrees of freedom per group and frame. On dynamic query points of eight trackers, including D4RT, 4RC and SM4RT, our correction lowers endpoint error by 15.1% to 62.6% over the uncorrected predictions, while spending the same anchors on gradient fine-tuning improves the same models by only -1.1% to 15.2%. Code is publicly available at https://github.com/HCPLab-SYSU/GAUGE.
