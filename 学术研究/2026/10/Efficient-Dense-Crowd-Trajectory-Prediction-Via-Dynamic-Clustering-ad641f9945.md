---
title: "Efficient Dense Crowd Trajectory Prediction Via Dynamic Clustering"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 80
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.18166"
tags: ["人群轨迹", "动态聚类", "预测"]
---

# Efficient Dense Crowd Trajectory Prediction Via Dynamic Clustering

提出基于动态聚类的密集人群轨迹预测方法，可插拔加速并降低内存，保持精度。

[阅读原文](https://arxiv.org/abs/2603.18166)

## 内容

arXiv:2603.18166v2 Announce Type: replace
Abstract: Crowd trajectory prediction plays a crucial role in public safety and management, where it can help prevent disasters such as stampedes. Recent works address the problem by predicting individual trajectories and considering surrounding objects based on manually annotated data. However, these approaches tend to overlook dense crowd scenarios, where the challenges of automation become more pronounced due to the massiveness, noisiness, and inaccuracy of the tracking outputs, resulting in high computational costs. To address these challenges, we propose and extensively evaluate a novel cluster-based approach that groups individuals based on similar attributes over time, enabling faster execution through accurate group summarisation. Our plug-and-play method can be combined with existing trajectory predictors by using our output centroid in place of their pedestrian input. We evaluate our proposed method on several challenging dense crowd scenes. We demonstrated that our approach leads to faster processing and lower memory usage when compared with state-of-the-art methods, while maintaining the accuracy
