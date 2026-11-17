---
title: "Specificity-Guided Knowledge Diversion for Decomposable Generative Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21352"
tags: ["SGKDiv", "知识复用", "可分解预训练"]
---

# Specificity-Guided Knowledge Diversion for Decomposable Generative Models

提出SGKDiv，以成对前馈通道构造知识单元并做条件路由正则，生成质量与下游适配均优于稠密与MoE基线。

[阅读原文](https://arxiv.org/abs/2611.21352)

## 内容

arXiv:2611.21352v1 Announce Type: cross
Abstract: Generative model pre-training typically optimizes a model as a whole without explicitly organizing its parameters for selective reuse. Decomposable pre-training instead learns reusable components for downstream adaptation while retaining strong generative performance. However, existing knowledge diversion methods incur substantial parameter overhead through weight factorization and rely on fixed component assignments to induce specialization, potentially compromising in-distribution generation quality. We therefore propose Specificity-Guided Knowledge Diversion (SGKDiv), which learns how generative knowledge is shared and specialized for effective generation and selective downstream reuse. SGKDiv constructs Knowledge Units from paired feed-forward channels, preserving native computational structure without SVD-based reparameterization. Calibrated condition-wise routing combines a shared usage prior with conditional adjustments, while complementary regularization shapes their allocation, diversity, and magnitude. Together, these designs replace predefined component assignments with adaptively learned and explicitly regulated knowledge specialization. Experiments across diverse model and training settings demonstrate better in-distribution generation than dense and MoE baselines, alongside stronger downstream adaptation than representative PEFT methods across eight datasets.
