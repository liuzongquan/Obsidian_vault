---
title: "Automated Platelet Subpopulation Analysis Using Deep Learning and Stability-Aware Clustering: Preliminary Study in Hemodialysis Patients"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03664"
tags: ["血小板亚群", "稳定性聚类", "深度学习"]
---

# Automated Platelet Subpopulation Analysis Using Deep Learning and Stability-Aware Clustering: Preliminary Study in Hemodialysis Patients

提出稳定性感知框架，用深度学习分割血小板并结合k-means/Leiden聚类发现亚群，在透析患者与健康人对比中显示亚群比例差异。

[阅读原文](https://arxiv.org/abs/2612.03664)

## 内容

arXiv:2612.03664v1 Announce Type: cross
Abstract: Structural abnormalities of platelets, visible in microscopy images, could serve as biomarkers. Existing studies quantify such abnormalities with automated image analysis, but treat each subject's platelets as a single population, which may hide clinically relevant differences confined to subpopulations. To address this, we present a new stability-aware framework that discovers platelet subpopulations in phase-contrast microscopy images without using the diagnosis. The framework segments platelets using deep learning, extracts their morphological and textural features, and clusters them into subpopulations with k-means and Leiden algorithms. Unlike common clustering practice, which often chooses hyperparameters arbitrarily, the framework selects the clustering granularity systematically to maximize clustering quality and stability, and evaluates its finding on unseen subjects through circular cross-validation. Applied to 18 hemodialysis patients and 18 healthy volunteers, low-granularity clustering (k-means, k = 2) yields subpopulation proportions that differ significantly between the groups in most test sets. High-granularity clustering (k-means, k = 8; Leiden, r = 0.6) reveals features that discriminate the groups only within subpopulations. Subpopulation-level analysis therefore reveals differences that are missed when each subject's platelets are treated as a single population, supporting its use in biomarker discovery.
