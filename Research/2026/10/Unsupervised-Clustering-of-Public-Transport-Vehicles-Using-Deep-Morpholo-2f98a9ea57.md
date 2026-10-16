---
title: "Unsupervised Clustering of Public Transport Vehicles Using Deep Morphological Features and Color Histograms"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22270"
tags: ["DINOv2", "公交聚类", "颜色直方图"]
---

# Unsupervised Clustering of Public Transport Vehicles Using Deep Morphological Features and Color Histograms

论文用冻结DINOv2形态特征与HSV颜色直方图无监督聚类墨西哥城公交，分离不同线路。

[阅读原文](https://arxiv.org/abs/2610.22270)

## 内容

arXiv:2610.22270v1 Announce Type: new
Abstract: Surveillance cameras along urban roads produce large volumes of unlabeled video that could support the monitoring of public transport, but grouping the observed vehicles into meaningful categories without manual annotation remains challenging, since buses from different routes often share the same body structure and differ mainly in their color schemes. This study presents an unsupervised clustering methodology for public transport vehicles that combines morphological features extracted with a frozen DINOv2 Vision Transformer and handcrafted HSV color histograms through weighted early fusion, followed by UMAP projection and K-Means clustering. The method was evaluated on 7,972 bus images extracted from about 1,460 hours of video of an arterial road in Mexico City, with the goal of isolating the buses of the city's public bus network (RTP) without supervision. With a fusion of 65\% morphological and 35\% color features, the pipeline produced 14 clusters that separate distinct routes and vehicle types, and it increased the precision of the target cluster with respect to morphological features alone. These results show that color complements self-supervised features for route-level clustering, provided that it does not dominate the representation.
