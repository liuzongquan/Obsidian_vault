---
title: "ShoWorld: Shape-Faithful Multi-Hypothesis Occupancy World Model"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24457"
tags: ["ShoWorld", "占用世界模型", "多假设预测"]
---

# ShoWorld: Shape-Faithful Multi-Hypothesis Occupancy World Model

提出ShoWorld分离运动与形状表示，预测概率轨迹并渲染多假设占用，Occ3D-nuScenes上整体mIoU和IoU提升6.56和9.16分。

[阅读原文](https://arxiv.org/abs/2611.24457)

## 内容

arXiv:2611.24457v1 Announce Type: new
Abstract: Occupancy world models struggle to forecast moving objects due to motion uncertainty and shape distortion. A single trajectory can average plausible futures into an implausible path, and repeated re-voxelization can erode or inflate object shape even under correct motion. We introduce ShoWorld to address these challenges through separate motion and shape representations. The motion forecaster predicts probabilistic trajectories conditioned on scene layout, nearby agents and the future ego trajectory. Each hypothesis is rendered into occupancy and fused according to its probability to retain alternative futures. The shape component predicts sub-voxel points with occupancy probabilities and offsets from local geometry. These points move rigidly with the object, and voxel occupancy follows the probability that at least one occupied point falls within it. This representation reduces shape distortion under motion. ShoWorld achieves state-of-the-art results on Occ3D-nuScenes. With ground-truth occupancy and ego trajectory, it improves mIoU and IoU by 6.56 and 9.16 points overall and by 6.06 and 5.53 points on dynamic classes.
