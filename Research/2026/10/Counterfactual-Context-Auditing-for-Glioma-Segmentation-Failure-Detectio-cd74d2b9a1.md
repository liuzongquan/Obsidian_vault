---
title: "Counterfactual Context Auditing for Glioma Segmentation Failure Detection Across MRI Datasets"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.07038"
tags: ["胶质瘤分割", "失败检测", "反事实审计"]
---

# Counterfactual Context Auditing for Glioma Segmentation Failure Detection Across MRI Datasets

提出反事实上下文替换方法，结合不确定性排序需人工复核的胶质瘤分割失败病例。

[阅读原文](https://arxiv.org/abs/2607.07038)

## 内容

arXiv:2607.07038v2 Announce Type: replace
Abstract: Glioma segmentation models can lose accuracy across MRI datasets, while identifying the cases that require correction remains difficult. In this study, we introduce counterfactual context transport (CCT), which replaces a scan's feature statistics with those from training scans and measures the resulting changes in tumor masks. We combine this sensitivity with prediction uncertainty to rank cases for review without retraining or additional segmentation networks. Experiments on BraTS and UTSW show that context sensitivity provides evidence of segmentation failure that uncertainty in the original prediction alone does not consistently capture. Combining both signals gives the strongest average failure detection among the evaluated methods, including an ensemble of separately trained networks. These findings support using changes in tumor predictions under context replacement to help identify cases that require expert review.
