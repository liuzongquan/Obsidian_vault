---
title: "What Remains and What Is Missing? Learning Point Cloud Semantic Representations for Partial Observations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37348"
tags: ["Lacuna", "点云自监督", "部分观测"]
---

# What Remains and What Is Missing? Learning Point Cloud Semantic Representations for Partial Observations

提出Lacuna自监督点云预训练框架，移除掩码点并从可见上下文预测其潜在特征。

[阅读原文](https://arxiv.org/abs/2611.37348)

## 内容

arXiv:2611.37348v1 Announce Type: new
Abstract: Self-supervised learning (SSL) yields strong 3D point cloud representations, yet models are primarily evaluated on complete scenes. Robotic agents, by contrast, observe partial scenes due to limited viewpoints and occlusions, raising two questions: can these models (1) understand visible regions in partial inputs, and (2) infer what lies where points are missing without costly 3D completion? Because state-of-the-art 3D SSL methods rely on masked pretraining, one might expect them to handle incomplete point clouds naturally. Surprisingly, performance degrades sharply once points are absent. We show this stems from pretraining design rather than model or data scale: mask tokens reveal the geometry they should hide, compounded by suboptimal backbones and learning frameworks. We propose Lacuna, an SSL point cloud pretraining framework that addresses these issues by removing masked points and predicting their latent features directly from visible context. Using up to $4.8\times$ fewer parameters and less pretraining data, Lacuna remains far more robust under missing points and predicts dense semantic features in unobserved regions without explicit completion.
