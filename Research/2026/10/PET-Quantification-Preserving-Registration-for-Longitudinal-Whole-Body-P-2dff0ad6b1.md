---
title: "PET Quantification-Preserving Registration for Longitudinal Whole-Body PSMA PET/CT"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21451"
tags: ["PSMA PET/CT", "可变形配准", "生物标志物保留"]
---

# PET Quantification-Preserving Registration for Longitudinal Whole-Body PSMA PET/CT

论文将LapIRN用于全身PSMA PET/CT配准，引入MTV和TLG保留损失，达到81% DSC。

[阅读原文](https://arxiv.org/abs/2610.21451)

## 内容

arXiv:2610.21451v1 Announce Type: new
Abstract: We adapt the diffeomorphic coarse-to-fine LapIRN architecture for longitudinal whole-body PSMA PET/CT registration in the Learn2Reg 2026 PSMAReg challenge. The method combines affine pre-registration, multi-modal deformable registration, and test-time instance optimization. We further introduce PET biomarker preservation losses for metabolic tumor volume (MTV) and total lesion glycolysis (TLG), including Jacobian-based constraints, and a per-structure rigidity regularization for skeletal structures. The submitted configuration achieved 81.0% DSC and 6.17 mm HD95, with MTV and TLG errors of 3.3% and 3.3%, respectively, on our evaluation protocol. Code is available at https://github.com/koegl/psmareg.
