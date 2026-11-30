---
title: "Reg4AD: Learning to Interpret Registration Discrepancies for Multi-Category 3D Anomaly Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37333"
tags: ["Reg4AD", "3D异常检测", "配准残差"]
---

# Reg4AD: Learning to Interpret Registration Discrepancies for Multi-Category 3D Anomaly Detection

提出Reg4AD，学习解释配准残差与多尺度结构差异，用于多类别3D异常检测。

[阅读原文](https://arxiv.org/abs/2611.37333)

## 内容

arXiv:2611.37333v1 Announce Type: new
Abstract: Registration-based 3D anomaly detection aligns test point clouds with normal references to identify anomalies. However, anomaly-induced structural differences can disrupt alignment, and post-registration discrepancies may reflect a combination of anomalies, normal shape variation, and alignment errors. This ambiguity limits the reliability of using geometric distances directly as anomaly scores. To address this problem, we propose Reg4AD, a unified framework that learns to interpret registration discrepancies for multi-category 3D anomaly detection. Reg4AD combines local residual context, which captures spatial patterns in geometric residuals, with multi-scale structural discrepancies derived from local descriptors. A context-structure fusion network integrates these cues to predict pointwise anomaly scores, which are then aggregated for object-level detection. Trained with synthetic anomalies generated from normal point clouds, Reg4AD uses one shared model across all categories within each dataset. On Real3D-AD, Reg4AD achieves mean object-level and point-level AUROC of 92.0% and 95.6%, respectively. On Anomaly-ShapeNet, it achieves 95.7% and 98.2% across 40 categories. Reg4AD achieves state-of-the-art performance on both benchmarks. Ablation studies demonstrate the importance and complementary roles of local residual context and multi-scale structural discrepancies.
