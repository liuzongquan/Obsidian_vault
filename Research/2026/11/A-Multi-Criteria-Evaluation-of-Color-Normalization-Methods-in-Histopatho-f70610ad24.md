---
title: "A Multi-Criteria Evaluation of Color Normalization Methods in Histopathology: Nuclei Preservation, Artifact Sensitivity, Background Fidelity, and Downstream Performanc"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 66
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29348"
tags: ["颜色归一化", "病理切片", "评测基准"]
---

# A Multi-Criteria Evaluation of Color Normalization Methods in Histopathology: Nuclei Preservation, Artifact Sensitivity, Background Fidelity, and Downstream Performanc

系统评测11种颜色归一化方法与7种输入色彩空间对细胞核检测分类的影响，未发现全准则最优方法。

[阅读原文](https://arxiv.org/abs/2611.29348)

## 内容

arXiv:2611.29348v1 Announce Type: new
Abstract: Deep learning models for nuclei detection and classification may generalize poorly across medical centers because of variations in staining and scanning. Although color normalization aims to reduce these variations, its effects on nuclear structure, background preservation, artifact sensitivity, and nuclei detection and classification performance have not been systematically evaluated. We present a procedure to benchmark 11 classical and deep learning normalization methods using 7 public and private nuclei datasets. Additionally, we investigate the effect of 7 input color spaces. The normalization methods differed in their effects on nuclear structure, background, and sensitivity to artifacts. However, detection and classification performance varied more across datasets than across normalization methods, and the input color space had limited influence. No single method performed best on all criteria, and image-level metrics did not reliably predict downstream performance, highlighting the need for nuclei- and structure-aware normalization methods. To support this work, we introduce WSI Quality Control and Normalization (WSI-QCN), a publicly available pipeline for robust whole-slide image quality assessment and color normalization; the source code is available on GitHub.
