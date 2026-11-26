---
title: "Quantum Machine Learning for Signature Forgery Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33163"
tags: ["量子机器学习", "签名伪造", "EfficientNet"]
---

# Quantum Machine Learning for Signature Forgery Detection

研究量子机器学习离线签名伪造检测，混合EfficientNetB0与量子投影流程五折平均准确率91.26%。

[阅读原文](https://arxiv.org/abs/2611.33163)

## 内容

arXiv:2611.33163v1 Announce Type: cross
Abstract: Offline handwritten signatures remain a primary behavioural biometric in legal and financial documents. Detecting skilled forgeries from a static raster image is hard because pen pressure, timing and stroke order are missing. This work studies a family of quantum machine learning pipelines for offline signature forgery detection on a public Kaggle corpus of images split into two classes. We pair a ZZ feature map quantum kernel with three classical learners: K-Nearest Neighbours, Support Vector Machine and Random Forest. We then propose a deeper hybrid that uses EfficientNetB0 as a frozen feature extractor, reduces the resulting 1280 dimensional representation to a qubit register sized subspace through a quantum compatible principal component projection and decides class membership with a nearest neighbour rule. On a single held out test fold the proposed hybrid reaches 92.62 percent accuracy. On stratified five fold cross validation the same pipeline yields a mean accuracy of 91.26 percent with a standard deviation of 1.13 percent. The pipeline keeps a quantum embedding step that is portable to NISQ hardware. We report a controlled ablation across six quantum variants, confusion matrices, a t SNE projection and per class precision, recall and F1 score.
