---
title: "UnMixMamba: Unmixing Guided State Space Subpixel Mapping of Crops from MODIS Time Series"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38507"
tags: ["UnMixMamba", "作物制图", "亚像元"]
---

# UnMixMamba: Unmixing Guided State Space Subpixel Mapping of Crops from MODIS Time Series

提出融合解混与Mamba的亚像元作物制图方法，在MODIS时序到田块尺度的映射上总体精度为0.8397。

[阅读原文](https://arxiv.org/abs/2610.38507)

## 内容

arXiv:2610.38507v1 Announce Type: new
Abstract: Subpixel mapping (SPM) of crop types from \SI{250}{m} Moderate Resolution Imaging Spectroradiometer (MODIS) time series to field-scale Agriculture and Agri-Food Canada (AAFC) labels supports acreage estimation and agricultural monitoring. Three difficulties remain: (i)~spectral-temporal coupling and mixed pixels that break direct coarse-to-fine classifiers; (ii)~intra-class endmember variability that a single spectrum per crop cannot capture; and (iii)~uniform refinement on the high-resolution (HR) grid, which treats every subpixel the same, so most of the effort goes to easy pixels while errors remain in the minority class. UnMixMamba addresses them as follows. For~(i), a temporal-spectral-spatial decoupled (TSSD) factorization estimates simplex fractions and drives AAFC classification from the same mixture field, instead of mapping low-resolution (LR) observations directly to HR logits. For~(ii), \(\times 8\) abundance super-resolution and a learnable per-crop variant endmember bank reconstruct the MODIS cube at LR and HR under a linear mixing model. For~(iii), the predicted crop fractions decide where a fixed Mamba token budget is spent, so HR refinement focuses on the minority class instead of the full grid. On Alberta 2015 under a fixed spatial-block protocol, UnMixMamba reaches OA 0.8397, mIoU 0.6640, AA 0.7837, and Kappa 0.7715, ahead of ST-DRes, ESPCN, FineCrop, AgriFM, and classical SPM baselines. The task is closed-set four-crop mapping inside a known agricultural mask.
