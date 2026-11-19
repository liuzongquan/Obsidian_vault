---
title: "Angular Conditional Distillation: Overcoming Classifier Geometry Mismatch"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23941"
tags: ["ACD", "知识蒸馏", "角度坐标"]
---

# Angular Conditional Distillation: Overcoming Classifier Geometry Mismatch

提出角度条件蒸馏ACD，通过角度坐标接口与尺度不变条件蒸馏缓解分类器几何不匹配。

[阅读原文](https://arxiv.org/abs/2611.23941)

## 内容

arXiv:2611.23941v1 Announce Type: cross
Abstract: Classifier outputs provide a fundamental and univer- sally available knowledge interface for knowledge distil- lation (KD). However, standard logit objectives entangle transferable semantic relations with architecture-dependent parameterization artifacts, causing a classifier geometry mismatch that makes direct knowledge transfer unreliable. To address this, we propose Angular Conditional Distilla- tion (ACD). First, the Angular Coordinate Interface (ACI) reconstructs the student classifier using angular coordi- nates, suppressing magnitude and bias effects to provide a geometry-compatible space. Then, Scale-Invariant Condi- tional Distillation (SICD) standardizes outputs and exclu- sively transfers conditional non-target relations, filtering out untransferable absolute confidence. Together, ACI de- fines where to transfer, while SICD defines what to transfer. Extensive experiments show that ACD achieves state-of-the- art performance over existing KD methods. Moreover, as a universal drop-in replacement, it consistently improves existing distillation pipelines while requiring no feature adapters or additional inference-time cost. Code is avail- able at https://github.com/laniusnan/ACD.
