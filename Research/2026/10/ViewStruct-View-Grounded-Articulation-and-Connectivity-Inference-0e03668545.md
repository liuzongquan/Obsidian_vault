---
title: "ViewStruct: View-Grounded Articulation and Connectivity Inference"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16793"
tags: ["ViewStruct", "关节推断", "机器人操作"]
---

# ViewStruct: View-Grounded Articulation and Connectivity Inference

提出ViewStruct，从RGB图像联合预测物体连接、铰接分组与关节参数，并用于机器人轨迹生成。

[阅读原文](https://arxiv.org/abs/2610.16793)

## 内容

arXiv:2610.16793v1 Announce Type: new
Abstract: Interacting with unfamiliar objects requires understanding how their parts connect and move. We introduce ViewStruct, a framework for jointly predicting connectivity and articulation in objects and scenes. Given an RGB image with aligned part segmentation and depth, optionally supplemented by images or video, ViewStruct predicts rigid-body groupings, attachments, and joint parameters. Its view-grounded representation links predictions to observed regions and expresses joint geometry in a gravity-aligned, view-relative frame, without requiring category-specific canonical orientations. A pretrained vision--language model is adapted to predict structure in seconds, without requiring observed articulation motion or per-instance optimisation. Experiments demonstrate improved structural prediction over evaluated baselines and transfer to unseen categories, asset sources, and real-world human-interaction videos, despite task-specific training exclusively on synthetic data. Simulated manipulation experiments further demonstrate the utility of predicted joints for generating robot motion trajectories.
