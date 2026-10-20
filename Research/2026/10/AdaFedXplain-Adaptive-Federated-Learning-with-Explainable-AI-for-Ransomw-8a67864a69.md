---
title: "AdaFedXplain: Adaptive Federated Learning with Explainable AI for Ransomware Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25318"
tags: ["联邦学习", "勒索软件检测", "SHAP"]
---

# AdaFedXplain: Adaptive Federated Learning with Explainable AI for Ransomware Detection

AdaFedXplain以可解释自适应联邦学习检测勒索软件，准确率99.59%。

[阅读原文](https://arxiv.org/abs/2610.25318)

## 内容

arXiv:2610.25318v1 Announce Type: cross
Abstract: Attacks using ransomware have developed into complex multiphase campaigns that target vital infrastructure, resulting in annual damages of billions of dollars. Conventional detection techniques are ineffective against zero-day variations, and privacy issues are raised by centralized machine learning algorithms. Federated learning allows for cooperative model training without data sharing, however current FL approaches suffer from explainability issues, high communication cost, and non-IID data heterogeneity. In this study, we present AdaFedXplain, an explainable AI-based adaptive federated learning system for ransomware detection. Our approach includes progressive XGBoost complexity to avoid overfitting, a decaying learning rate schedule for stable convergence, and dynamic client grading based on ransomware prevalence and data sufficiency. Using 62,485 real-world ransomware samples from four OS-based non-IID clients, we compare AdaFedXplain against FedAvg, FedProx, and SCAFFOLD. According to experimental data, AdaFedXplain outperforms all baselines with 99.59% detection accuracy and 99.64% F1-score while cutting energy usage by 75%, latency by 65%, and communication overhead by 75%. The ablation investigation demonstrates that every element enhances performance. Security analysts can use SHAP explainability to identify important PE header characteristics that influence detection decisions. Our system provides a collaborative ransomware detection solution that is efficient and interpretable, while reducing privacy risks through federated learnings data-local training paradigm.
