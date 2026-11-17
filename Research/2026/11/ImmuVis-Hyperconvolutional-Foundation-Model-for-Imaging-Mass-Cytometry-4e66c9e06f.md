---
title: "ImmuVis: Hyperconvolutional Foundation Model for Imaging Mass Cytometry"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.04585"
tags: ["ImmuVis", "影像质谱", "基础模型"]
---

# ImmuVis: Hyperconvolutional Foundation Model for Imaging Mass Cytometry

提出标记自适应超卷积的影像质谱基础模型ImmuVis，用IMC17M预训练，在虚拟染色与分类任务上超越基线且算力更低。

[阅读原文](https://arxiv.org/abs/2602.04585)

## 内容

arXiv:2602.04585v3 Announce Type: replace
Abstract: We present ImmuVis, a family of efficient foundation models for imaging mass cytometry (IMC), a high-throughput multiplex imaging technology that handles molecular marker measurements as image channels and enables large-scale spatial tissue profiling. Unlike natural images, multiplex imaging lacks a fixed channel space, as real-world marker sets vary across studies, violating a core assumption of standard vision backbones. To address this, ImmuVis introduces marker-adaptive hyperconvolutions that generate convolutional kernels from learned marker embeddings, enabling a single model to operate on arbitrary measured marker subsets without retraining. We pretrain ImmuVis on the largest dataset to date, IMC17M (28 cohorts, 24,405 images, 265 markers, over 17M patches), using self-supervised masked reconstruction. ImmuVis outperforms state-of-the-art baselines and ablations in virtual staining and downstream classification tasks at substantially lower compute cost than transformer-based alternatives, and is the sole model that provides calibrated uncertainty via a heteroscedastic likelihood objective. These results position ImmuVis as a practical framework for real-world IMC modeling.
