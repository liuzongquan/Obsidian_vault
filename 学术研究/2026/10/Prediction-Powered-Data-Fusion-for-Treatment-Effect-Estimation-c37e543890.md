---
title: "Prediction-Powered Data Fusion for Treatment Effect Estimation"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 82
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12332"
tags: ["数据融合", "因果推断", "AIPW-Fusion"]
---

# Prediction-Powered Data Fusion for Treatment Effect Estimation

提出数据融合框架，在保留RCT无偏性同时借用观察研究精度，给出AIPW-Fusion等估计器。

[阅读原文](https://arxiv.org/abs/2610.12332)

## 内容

arXiv:2610.12332v1 Announce Type: cross
Abstract: Randomized controlled trials (RCTs) identify treatment effects without confounding but are often small, whereas observational studies (OBS) are large but may be confounded. Many estimators combining a small RCT with a large OBS have been developed for the average treatment effect (ATE) and the conditional ATE (CATE). However, existing ATE estimators either make assumptions on the OBS or do not borrow enough power from them. The CATE has been studied less than the ATE. Existing CATE methods either assume the OBS are unconfounded, rely on a model of the confounding function, or accept bias in exchange for lower variance. We therefore propose a framework that, without special assumptions on the OBS, fuses the OBS and the RCT by preserving the unbiasedness of RCT-based estimation while borrowing power from the large OBS to boost precision. Applying this principle, we build an ATE estimator, AIPW-Fusion, with closed-form weights and confidence intervals, and two CATE learners, DR-Fusion and R-Fusion. Experiments corroborate our findings.
