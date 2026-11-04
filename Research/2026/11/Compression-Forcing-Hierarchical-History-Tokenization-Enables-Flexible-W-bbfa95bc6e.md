---
title: "Compression Forcing: Hierarchical History Tokenization Enables Flexible World Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04028"
tags: ["Compression Forcing", "世界模型", "动态分词"]
---

# Compression Forcing: Hierarchical History Tokenization Enables Flexible World Models

提出面向世界模型的压缩强制框架，用动态感知分词和层级历史引导改善预测。

[阅读原文](https://arxiv.org/abs/2611.04028)

## 内容

arXiv:2611.04028v1 Announce Type: new
Abstract: Effective world modeling requires compressing salient history information that facilitates future prediction. However, most existing approaches inherit tokenization and conditioning mechanisms from video generation, where objectives are centered around perceptual realism rather than predictive utility. This discrepancy limits the world model's effectiveness, especially in environments dominated by visual nuisances or task-irrelevant background details. To this end, we introduce Compression Forcing (CF), a general framework that aligns history compression with the predictive objective of world modeling. Compression Forcing features Dynamics-Aware Tokenization (DAT), a novel tokenization method that compresses history observations into a sequence ordered by decreasing dynamics saliency. Built on a diffusion backbone, this structure enables Hierarchical History Guidance (HG-H), allowing selective amplification of dynamics-salient information during inference. Extensive experiments across various environments demonstrate improved prediction fidelity, physical realism, and downstream decision-making performance, establishing Compression Forcing as a highly flexible and effective approach for world modeling.
