---
title: "Privacy-Preserving Personalization in Education: A Federated Recommender System for Student Performance Prediction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2509.10516"
tags: ["联邦学习", "教育推荐", "隐私保护"]
---

# Privacy-Preserving Personalization in Education: A Federated Recommender System for Student Performance Prediction

提出联邦教育推荐系统，在ASSISTments上仅损失约0.01 AUC并保持89%推荐一致。

[阅读原文](https://arxiv.org/abs/2509.10516)

## 内容

arXiv:2509.10516v4 Announce Type: replace-cross
Abstract: Adaptive learning platforms personalize instruction by predicting which skills each student has mastered and recommending what to practice next, but the interaction records underlying these predictions constitute personal data, often from minors, protected by laws such as Brazil's LGPD. This study asks whether federated learning, which trains a model without collecting students' records, can preserve both the quality and the personalization of such recommendations. Methods. We propose a federated recommender in which each of 1,159 students is a client that keeps its own interaction history and shares only model updates, and we evaluate it on the ASSISTments tutoring data against an identical centralized recommender, XGBoost and logistic regression, under a leakage-free protocol with comparable tuning and an ablation of the model's personalized components. Results. Keeping the data on the students' devices cost only about one hundredth of AUC, and the decision that matters in practice, choosing each student's next skill, was practically unaffected: the two recommenders selected the same skill first for 89% of students. Standard federated averaging did not learn each student's representation because each contributes too few examples; an aggregation scheme that did learn it did not improve predictions, and a logistic model on the aggregate features lost nothing to federation. How each device trains its local copy mattered more than the choice between FedAvg and FedProx. Discussion. We conclude that privacy-preserving personalization is feasible at a small cost: the individual student representation can be removed, thereby removing the most identifying parameter from the exchange, and federated educational models should be evaluated on the recommendations they would make to each student, with safeguards against leakage.
