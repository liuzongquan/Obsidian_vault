---
title: "Personalized and Adaptive Federated Learning for Canine Cardiomegaly Keypoint Prediction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18789"
tags: ["联邦学习", "犬心脏病", "关键点预测"]
---

# Personalized and Adaptive Federated Learning for Canine Cardiomegaly Keypoint Prediction

面向犬胸片心脏增大的个性化联邦框架，先做解剖关键点预测再算VHS，参数分解加质量感知聚合应对非IID。

[阅读原文](https://arxiv.org/abs/2611.18789)

## 内容

arXiv:2611.18789v1 Announce Type: cross
Abstract: In the field of medical imaging, limited data and cross-institutional heterogeneity remain major challenges for training robust deep learning models. Federated learning (FL) has emerged as a promising approach that enables collaborative training across institutions while preserving data privacy by keeping datasets local. In this work, we propose a structure-aware personalized and adaptive federated learning framework, PAFL, for automatic vertebral heart score (VHS) estimation and cardiomegaly classification from canine thoracic X-rays. Our method treats the task as anatomical keypoint prediction followed by geometry-based VHS computation, introducing implicit structural consistency and improving interpretability. To address cross-institutional heterogeneity, we adopt a parameter-decomposed architecture that separates shared feature representations from client-specific adaptation modules. Furthermore, we introduce an adaptive, quality-aware aggregation strategy that dynamically weights client contributions based on both dataset size and model quality, thereby enhancing robustness to non-IID data distributions. Experimental results demonstrate that the proposed PAFL framework improves models' predictive performance compared to isolated training and to conventional and existing personalized federated learning (PFL) methods. Our results demonstrate the potential of integrating structure-aware modeling with PFL for reliable and interpretable medical image analysis.
