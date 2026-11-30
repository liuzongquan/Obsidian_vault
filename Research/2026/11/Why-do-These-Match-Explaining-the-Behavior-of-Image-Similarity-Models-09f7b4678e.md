---
title: "Why do These Match? Explaining the Behavior of Image Similarity Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/1905.10797"
tags: ["SANE", "图像相似度", "可解释性"]
---

# Why do These Match? Explaining the Behavior of Image Similarity Models

提出SANE解释图像相似度模型，结合显著图与属性解释匹配原因，并提升属性识别。

[阅读原文](https://arxiv.org/abs/1905.10797)

## 内容

arXiv:1905.10797v2 Announce Type: cross
Abstract: Explaining a deep learning model can help users understand its behavior and allow researchers to discern its shortcomings. Recent work has primarily focused on explaining models for tasks like image classification or visual question answering. In this paper, we introduce Salient Attributes for Network Explanation (SANE) to explain image similarity models, where a model's output is a score measuring the similarity of two inputs rather than a classification score. In this task, an explanation depends on both of the input images, so standard methods do not apply. Our SANE explanations pairs a saliency map identifying important image regions with an attribute that best explains the match. We find that our explanations provide additional information not typically captured by saliency maps alone, and can also improve performance on the classic task of attribute recognition. Our approach's ability to generalize is demonstrated on two datasets from diverse domains, Polyvore Outfits and Animals with Attributes 2. Code available at: https://github.com/VisionLearningGroup/SANE
