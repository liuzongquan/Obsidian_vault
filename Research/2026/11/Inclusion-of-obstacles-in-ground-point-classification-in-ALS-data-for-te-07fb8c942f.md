---
title: "Inclusion of obstacles in ground point classification in ALS data for terrain models used for analysis of vehicle traversability"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 67
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30471"
tags: ["ALS点云", "地面分类", "障碍物"]
---

# Inclusion of obstacles in ground point classification in ALS data for terrain models used for analysis of vehicle traversability

评估ALS点云地面分类算法在纳入障碍物时的表现，CSF地形模型平均RMSE为0.08米。

[阅读原文](https://arxiv.org/abs/2611.30471)

## 内容

arXiv:2611.30471v1 Announce Type: new
Abstract: Classification of ALS point clouds has been studied for decades, but it remains challenging in forest contexts due to the great variety of terrain types, sensor equipment, flight parameters, and resulting point densities. Point cloud density has increased significantly in recent years, and existing algorithms, developed for lower density point clouds, may no longer be effective. It is beyond the scope of most existing algorithms to classify obstacles, such as boulders, while also distinguishing non-obstacles, such as bushes and undergrowth. We evaluate the performance of different algorithms for ground point classification in ALS data in a context where obstacles are included in the ground class, resulting in terrain models useful for offroad machinery route planning and navigation. The evaluation is performed using metrics directly on the point clouds (Precision, Recall, $F\_1$-score) and on resulting terrain models (RMSE and maps of differences). The results show that there are several algorithms that perform well, but performance is highly affected by the parameters used. The best results in terms of terrain model RMSE are obtained with the CSF-algorithm, with an average RMSE of 0.08 meters. The results indicate that existing algorithms can be adapted to include obstacles in the ground class under the tested conditions.
