---
title: "MedFL-Stress: A Systematic Robustness Evaluation of Federated Brain Tumor Segmentation under Cross-Hospital MRI Appearance Shift"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.09025"
tags: ["联邦学习", "脑肿瘤分割", "鲁棒性"]
---

# MedFL-Stress: A Systematic Robustness Evaluation of Federated Brain Tumor Segmentation under Cross-Hospital MRI Appearance Shift

提出MedFL-Stress协议，系统评估跨医院MRI外观偏移下联邦脑肿瘤分割的鲁棒性。

[阅读原文](https://arxiv.org/abs/2605.09025)

## 内容

arXiv:2605.09025v2 Announce Type: replace
Abstract: Federated learning lets hospitals train segmentation models without sharing patient data, but standard evaluation reports one number: mean Dice across all sites. That number can look competitive while one hospital runs far behind the rest. Our results suggest this gap is not primarily a federation problem. Under controlled MRI appearance shift on BraTS 2020, even a centralised model trained on all data (single seed) shows a 0.055 best-worst client gap. Under FedAvg, federation adds a further 0.030 on top of that. In our setup, appearance shift accounts for most of the gap and federation widens it. We test five methods - centralised, FedAvg, FedProx, FedBN, and q-FedAvg - under this protocol. q-FedAvg achieves the best worst-client Dice in both full-data and subsampled regimes while also maintaining the highest mean Dice among FL methods: no accuracy-fairness tradeoff in our setting, though its margin over FedAvg is not significant at five seeds (p=0.436). FedProx significantly lowers the worst client across five seeds (p=0.019). Worst-client rankings are identical across both evaluation regimes, but FedBN's worst-client spread across seeds is nearly double FedAvg's - a reliability gap that single-seed evaluation cannot see. MedFL-Stress packages this stress test as a reproducible protocol. The main practical message: report worst-client Dice and confirm rankings across evaluation regimes before drawing conclusions from any FL benchmark.
