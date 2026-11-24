---
title: "Analyzing Image Encoder Choices and Graph Homophily in GCN Frameworks for Breast Ultrasound Classification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.12054"
tags: ["乳腺超声", "GCN", "图同配性"]
---

# Analyzing Image Encoder Choices and Graph Homophily in GCN Frameworks for Breast Ultrasound Classification

系统评估五种图像编码器对GCN乳腺超声分类影响，发现图同配性与准确率强相关（R²=0.875）。

[阅读原文](https://arxiv.org/abs/2607.12054)

## 内容

arXiv:2607.12054v4 Announce Type: replace-cross
Abstract: Breast ultrasound is widely used for screening, yet automated analysis remains challenging due to speckle noise, acquisition variability, and weak separation of benign and malignant cases in standard ultrasound imaging. Graph convolutional networks (GCNs) have recently emerged as a promising approach by leveraging relationships among similar patient samples. However, it remains unclear how the choice of image encoder influences graph construction and downstream classification performance. In this work, we systematically evaluate five image encoders spanning convolutional and transformer-based architectures for GCN-based breast ultrasound classification. Image embeddings are used to construct cosine similarity k-nearest-neighbor graphs, which are classified using a single-layer GCN with a linear classification head. Across three patient-wise cross-validation folds, higher-capacity encoders consistently improve graph homophily and downstream classification performance, yielding gains in accuracy, AUC, sensitivity, specificity, and F1-score. Moreover, test-set graph homophily exhibits a strong linear correlation with classification accuracy (R-squared = 0.875), with higher-capacity encoders consistently occupying the high-homophily, high-accuracy region, suggesting that encoder-driven improvements in graph structure are a key mechanism underlying the observed performance gains. On 798 images from two external sources, the encoder ordering was preserved, but accuracy was 0.13-0.21 lower than in cross-validation and the homophily-accuracy association was weaker (R-squared = 0.759). These findings establish encoder selection as a critical factor in graph-based breast ultrasound classification and identify graph homophily as a key indicator linking representation quality to downstream classification performance.
