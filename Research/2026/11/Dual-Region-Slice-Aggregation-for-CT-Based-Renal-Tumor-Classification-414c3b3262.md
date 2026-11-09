---
title: "Dual-Region Slice Aggregation for CT-Based Renal Tumor Classification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09599"
tags: ["DINOv3", "肾肿瘤分类", "切片聚合"]
---

# Dual-Region Slice Aggregation for CT-Based Renal Tumor Classification

基于冻结DINOv3特征做肿瘤与瘤周区域分别池化并聚合切片，外部AUC达0.9094。

[阅读原文](https://arxiv.org/abs/2611.09599)

## 内容

arXiv:2611.09599v1 Announce Type: new
Abstract: Clear cell renal cell carcinoma (ccRCC) is the most common kidney cancer in adults. We present a region-aware architecture for CT-based ccRCC classification. Tumor and 0--10 mm peritumoral context are pooled separately from shared frozen DINOv3 feature maps. A shared position-aware slice aggregator precedes fixed training-only principal component analysis (PCA). The resulting representations are fused with radiomics using two scalar feature gates. Evaluation on KiTS23 and 111 external cases yields internal test and external AUCs of 0.8078\pm0.0154 and 0.9094\pm0.0015. Compared with matched single-tumor readout, mean AUC increases by 1.50 and 2.34 percentage points, respectively. Early-PCA and reconstruction controls yield lower internal mean AUCs, while external AUC is similar for early and late PCA. These findings highlight the joint role of regional readout and slice aggregation in adapting frozen visual features to renal CT.
