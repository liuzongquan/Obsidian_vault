---
title: "Tool Pose Estimation and Tracking Needs a Helping Hand"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36594"
tags: ["工具位姿估计", "手物交互", "渲染比对"]
---

# Tool Pose Estimation and Tracking Needs a Helping Hand

利用手部遮挡作为信息，通过迭代渲染比对与轮廓约束提升手持工具6-DoF位姿估计和时序一致性。

[阅读原文](https://arxiv.org/abs/2611.36594)

## 内容

arXiv:2611.36594v1 Announce Type: new
Abstract: Estimating the pose of a hand-held tool is particularly challenging: the hand occludes much of the tool, and the visible geometry of the tool is often insufficient to determine its 6-DoF pose due to symmetry and planar structures. Existing pose estimation methods primarily rely on the object's visual appearance and geometry, while the relationship between the hand and tool remains underutilized. We address this problem by turning the hand from a source of occlusion into a source of information for object pose estimation. Given an RGB-D sequence, our method refines the object pose through an iterative render-and-compare process that leverages object and hand masks as additional inputs, and is supervised by a loss that keeps the object's projected silhouette within the hand and object regions. We evaluate our approach on existing object pose estimation benchmarks and a newly collected motion-capture dataset of tool use. Our method consistently outperforms existing approaches across a broad range of metrics, demonstrating robust temporal consistency on challenging tool-use sequences.
