---
title: "Linearized Face Representations for Open-Set Identity Unlearning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37152"
tags: ["人脸遗忘", "线性化表示", "开放集识别"]
---

# Linearized Face Representations for Open-Set Identity Unlearning

提出线性化人脸表示与闭式身份遗忘策略，用于开放集人脸识别的身份级机器遗忘。

[阅读原文](https://arxiv.org/abs/2611.37152)

## 内容

arXiv:2611.37152v1 Announce Type: new
Abstract: Machine unlearning aims to remove the influence of selected training data without the computational cost of retraining a model from scratch. It has emerged as an important way to address data removal requests and to fulfill data-protection regulations. This is particularly relevant to face recognition systems, where models are trained on large-scale identity datasets to learn highly discriminative, nonlinear face embeddings, making targeted modifications to identity information difficult. Previous work on machine unlearning has focused mainly on unrealistic closed-set settings with small-scale datasets and architectures, leaving identity-level unlearning in real-world open-set face recognition underexplored. In this work, we introduce a linearizer framework that maps face embeddings into a transformed representation space in which a learnable linear transformation enables a direct modification of identity information. Building on this framework, we develop two closed-form unlearning strategies, Identity Singular Subspace Suppression (IS$^3$) and Regularized Identity Suppression (RIS). IS$^3$ identifies the dominant directions that encode a forgotten identity in the linearized representation space and suppresses them, so that the subject's representations collapse toward the subspace shared by all identities. RIS instead redirects forgotten representations toward a predefined target while preserving the original transformation of retained representations. Both strategies are computed in closed form and handle individual as well as simultaneous multi-identity removal requests. We evaluate the linearizer and unlearning pipeline in extensive experiments across multiple face recognition architectures, training objectives, and testing datasets.
