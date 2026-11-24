---
title: "Demographic Encoding is Not Exposure: Fairness and Privacy in Chest X-ray Foundation Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31014"
tags: ["BiomedCLIP", "成员推断", "公平性"]
---

# Demographic Encoding is Not Exposure: Fairness and Privacy in Chest X-ray Foundation Models

在三个冻结模型上测量人口属性编码、诊断公平性与成员推断，发现属性编码几乎不解释患者脆弱性差异。

[阅读原文](https://arxiv.org/abs/2611.31014)

## 内容

arXiv:2611.31014v1 Announce Type: cross
Abstract: Medical foundation models encode patient demographics and can reveal whether a patient was in the training set, and these properties are often treated as one problem. We tested whether they are aligned by measuring demographic encoding, diagnostic fairness gaps and membership-inference vulnerability on the same models. We trained 200 linear or multilayer-perceptron (MLP) heads on frozen BiomedCLIP, DINOv2 and RAD-DINO embeddings, with three seeds, and audited them on CheXpert and NIH ChestX-ray14. Demographic encoding explained almost no variance in patient vulnerability, and all 72 CheXpert associations were statistically equivalent to zero. Erasing linearly decodable demographics left leakage unchanged but reduced age-related underdiagnosis gaps. Leakage depended instead on head capacity and training length. On RAD-DINO, a linear head reached a membership-inference area under the curve (AUC) of 0.694, compared with 0.907 for a 30-epoch MLP, at similar test performance. Fairness and privacy should therefore be audited separately, and linear heads or shorter training reduce leakage with little or no loss of utility. The code is available on GitHub for public use.
