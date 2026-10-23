---
title: "FedBST: Bilateral Self-Training for Unsupervised Federated Classification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30634"
tags: ["FedBST", "联邦学习", "CLIP"]
---

# FedBST: Bilateral Self-Training for Unsupervised Federated Classification

提出双边自训练框架，同时利用高置信与模糊样本改进无监督联邦分类。

[阅读原文](https://arxiv.org/abs/2610.30634)

## 内容

arXiv:2610.30634v1 Announce Type: new
Abstract: Unsupervised federated learning with Vision-Language Models (e.g., CLIP) offers a promising solution for label-free classification, yet its performance often degrades under severe non-IID shifts. A pioneering method, FedCoPL, typically relies on self-training strategies that exclusively prioritize high-confidence predictions for pseudo-labeling. However, this selective approach neglects the information of ambiguous samples (often referred to as ``waist" samples), leading to the underutilization of data and biased decision boundaries. To address this limitation, we propose FedBST, a bilateral self-training framework that effectively exploits both high-confidence and ambiguous data. Specifically, for local optimization, we introduce uncertainty-aware confidence penalization (UACP). UACP targets ambiguous samples by penalizing overconfident predictions to implicitly promote higher uncertainty, thereby preventing erroneous pseudo-labeling. At inference, we employ a visual-text ensemble strategy. This approach aggregates uncertainty-aware local visual prototypes and ensembles them with textual prototypes, achieving lightweight adaptation to local distributions via prototype-based calibration. Experiments demonstrate that FedBST achieves consistent improvements over existing methods with standard federated aggregation protocols.
