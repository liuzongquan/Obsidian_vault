---
title: "Steerable Pluralistic Policy Alignment from Anonymized Crowd Feedback"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26914"
tags: ["P3L", "多元对齐", "PCA"]
---

# Steerable Pluralistic Policy Alignment from Anonymized Crowd Feedback

P3L在无标注者身份条件下用PCA分解学习偏好方向基，支持快速个性化的多元对齐。

[阅读原文](https://arxiv.org/abs/2610.26914)

## 内容

arXiv:2610.26914v1 Announce Type: cross
Abstract: Pluralistic alignment requires AI systems to learn from diverse populations whose preferences may reflect heterogeneous or even conflicting objectives, and to personalize their behavior to individual users. Existing approaches in pluralistic alignment often assume access to annotator identities and rely on powerful pretrained representations to model individual preference variations. We propose Preference-PCA Pluralistic Learning (P3L), a novel framework for pluralistic alignment that jointly learns trajectory embeddings and the shared basis of preference directions via PCA decomposition from heterogeneous crowd feedback without requiring annotator identities. At test time, our approach enables rapid and accurate personalized reward learning and downstream policy optimization. Experiments across multiple embodied control tasks demonstrate that P3L enables steerable personal alignment that generalizes beyond the offline dataset to out-of-distribution new users and attains competitive RL and test performance, while substantially reducing computational cost and supporting variable adaptation query budgets.
