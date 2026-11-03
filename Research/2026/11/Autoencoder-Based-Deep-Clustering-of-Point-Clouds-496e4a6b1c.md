---
title: "Autoencoder Based Deep Clustering of Point Clouds"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01594"
tags: ["点云聚类", "FoldingNet", "无监督"]
---

# Autoencoder Based Deep Clustering of Point Clouds

研究FoldingNet自编码器加K-means++的无监督点云聚类，在ModelNet10/40上报告ACC、NMI和ARI。

[阅读原文](https://arxiv.org/abs/2611.01594)

## 内容

arXiv:2611.01594v1 Announce Type: cross
Abstract: Motivated by a problem in Generative Specification-Producing AIs (SPAIs), we focus on a problem of deep clustering of three-dimensional shapes specified by point clouds. After reviewing clustering and deep clustering, we study the fully unsupervised pipeline in which a FoldingNet autoencoder is first trained for reconstruction and then K-means++ is then applied to the resulting codewords. We report clustering accuracy (ACC), normalized mutual information (NMI) and adjusted Rand index (ARI) on ModelNet10 and ModelNet40 datasets, as a function of the number of clusters K. We also provide t-SNE visualizations of the codewords, and discuss the choice of K.
