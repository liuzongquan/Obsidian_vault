---
title: "Patients-like-me: A Variational LM--GNN Framework for Explainable Clinical Prediction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.04193"
tags: ["Patients-like-me", "LM-GNN", "临床预测"]
---

# Patients-like-me: A Variational LM--GNN Framework for Explainable Clinical Prediction

提出LM-GNN混合框架Patients-like-me，用变分EM交替更新，在MIMIC-III/IV上超越SOTA并提供相似患者解释。

[阅读原文](https://arxiv.org/abs/2608.04193)

## 内容

arXiv:2608.04193v2 Announce Type: replace-cross
Abstract: Language models (LMs) offer strong textual representations for electronic health records (EHRs), but they encode patient sequences in isolation and provide limited explainability. Graph neural networks (GNNs) complement LMs by incorporating inter-patient relationships and enabling reference-patient attribution, yet they rely on high-quality patient representations. We propose Patients-like-me (PLM), a unified LM--GNN framework that integrates local patient semantics with global cohort structure. To train PLM efficiently, we introduce a Variational Expectation-Maximization algorithm that alternates LM and GNN updates under a supervised variational objective. Extensive experiments on MIMIC-III and MIMIC-IV show that PLM consistently outperforms state-of-the-art methods, with improvements generalizing across encoder-only and decoder-only LM backbones. These gains are achieved with only modest additional computational overhead. PLM also provides reference-patient explanations by retrieving influential similar patients, while edge-masking experiments confirm that the highest-ranked references have the greatest impact on model predictions.
