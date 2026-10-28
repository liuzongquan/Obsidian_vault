---
title: "Ground-to-Satellite Knowledge Distillation for Crop Classification under Temporal and Geographic Shift"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37021"
tags: ["地面-卫星蒸馏", "作物分类", "CLIP"]
---

# Ground-to-Satellite Knowledge Distillation for Crop Classification under Temporal and Geographic Shift

用地面照片教师监督卫星嵌入分类器，17类作物数据上优于仅卫星分类，时间偏移下最高提升5.5。

[阅读原文](https://arxiv.org/abs/2610.37021)

## 内容

arXiv:2610.37021v1 Announce Type: new
Abstract: Continuous and up-to-date crop type mapping is essential for agricultural monitoring but is often hampered by limited reference data. The growing availability of ground-level field photographs offers a promising way to address this challenge. When combined with satellite time series, these images provide complementary perspectives on the same parcel, capturing crop characteristics from distinctly different perspectives. However, field photographs are not always available for each satellite pixel at inference time, limiting their potential in scalable crop type mapping. We investigate whether ground photographs can provide privileged supervision for crop classification built on pretrained satellite embeddings. A photo teacher based on frozen CLIP features supervises classifiers trained on AlphaEarth and TESSERA representations; photographs are used only during training. On a paired field photo and satellite imagery dataset with 17 crop classes, knowledge distillation consistently improves over satellite-only classification; for frozen embeddings the margin grows under temporal shift, reaching up to +5.5 macro-F1 points, and widens in geographic holdouts (+3.7 vs +3.0 in-distribution). These results show that ground-view supervision can complement satellite embeddings and improve their robustness without changing inference requirements.
