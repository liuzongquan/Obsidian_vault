---
title: "Prediction-Powered Data Fusion for Treatment Effect Estimation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12332"
tags: ["AIPW-Fusion", "数据融合", "治疗效应"]
---

# Prediction-Powered Data Fusion for Treatment Effect Estimation

提出融合RCT与观察数据的治疗效应估计框架，构建AIPW-Fusion与两个CATE学习器，在保留无偏性同时借力大样本。

[阅读原文](https://arxiv.org/abs/2610.12332)

## 内容

arXiv:2610.12332v2 Announce Type: replace-cross
Abstract: Randomized controlled trials (RCTs) identify treatment effects without confounding but are often small, whereas observational studies (OBS) are large but may be confounded. Many estimators combining a small RCT with a large OBS have been developed for the average treatment effect (ATE) and the conditional ATE (CATE). However, existing ATE estimators either make assumptions on the OBS or do not borrow enough power from them. The CATE has been studied less than the ATE. Existing CATE methods either assume the OBS are unconfounded, rely on a model of the confounding function, or accept bias in exchange for lower variance. We therefore propose a framework that, without special assumptions on the OBS, fuses the OBS and the RCT by preserving the unbiasedness of RCT-based estimation while borrowing power from the large OBS to boost precision. Applying this principle, we build an ATE estimator, AIPW-Fusion, with closed-form weights and confidence intervals, and two CATE learners, DR-Fusion and R-Fusion. Experiments corroborate our findings.
