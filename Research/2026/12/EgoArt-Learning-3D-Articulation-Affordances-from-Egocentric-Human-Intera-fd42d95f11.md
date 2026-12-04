---
title: "EgoArt: Learning 3D Articulation Affordances from Egocentric Human Interaction Videos"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04728"
tags: ["EgoArt", "铰接可供性", "自我中心视频"]
---

# EgoArt: Learning 3D Articulation Affordances from Egocentric Human Interaction Videos

提出EgoArt从单张RGB图像定位任务相关部件并预测3D铰接可供性，通过解析轨迹生成器用无3D标注的自我中心视频监督，轴与铰链估计优于图像法。

[阅读原文](https://arxiv.org/abs/2612.04728)

## 内容

arXiv:2612.04728v1 Announce Type: cross
Abstract: Manipulating articulated objects requires identifying the relevant part and predicting how it can move. We present EgoArt, an instruction-conditioned model that grounds the task-relevant part from a single RGB image and predicts its 3D articulation affordance, including the mask, interaction point, motion type, axis, hinge, and motion extent. These predictions directly define a 3D interaction trajectory. To reduce reliance on limited 3D annotations, we bridge 2D human hand trajectories and 3D articulation through an analytic trajectory generator, allowing egocentric videos without 3D labels to supervise explicit articulation parameters. The same formulation also supports joint training with 3D-labelled data, for which we derive a closed-form trajectory loss that requires neither explicit trajectory sampling nor annotated motion extent. Trained jointly on SceneFun3D, HOI4D, EPIC-KITCHENS, and ARCTIC, EgoArt improves axis and hinge estimation over prior image-based articulation methods while generalizing to object categories seen only in 2D human video.
