---
title: "Unified 4D Reconstructor: Feed-Forward Dynamic Scene Reconstruction from Monocular Video with State Space Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01487"
tags: ["U4DR", "4D重建", "状态空间模型"]
---

# Unified 4D Reconstructor: Feed-Forward Dynamic Scene Reconstruction from Monocular Video with State Space Models

提出统一4D重建器U4DR，单次前向从单目视频预测深度、相机、语义、光流与运动掩码，用状态空间层跨帧交互，深度误差低于对比方法。

[阅读原文](https://arxiv.org/abs/2612.01487)

## 内容

arXiv:2612.01487v1 Announce Type: new
Abstract: Reconstructing a dynamic scene from video is usually split across separate systems for camera pose, depth, optical flow and segmentation, whose outputs must then be reconciled. We present the Unified 4D Reconstructor (U4DR), a feed-forward network that reads a video clip and predicts, in one pass and in a shared world frame, everything a 4D reconstruction needs: metric depth, per-pixel viewing rays from which camera intrinsics and poses follow in closed form, semantic segmentation, optical flow and a moving-object mask. All outputs are read from one frozen DINOv3 encoder and one shared decoder, and geometry is a single ray-depth representation, which makes the recovered cameras consistent with the predicted depth by construction. Information is exchanged across frames by state-space layers instead of softmax attention. Because their state has a fixed size, a model trained on short clips runs over an entire video one frame at a time, without windowing or retraining. Because no dataset labels all five tasks, U4DR is trained on an 18-dataset mixture in which each dataset supervises only the labels it has, with the loss weights set automatically by gradient-norm balance. On eight test datasets, against Depth-Anything-3, MoGe-3, Any4D and a public reimplementation of D4RT, U4DR attains the lowest mean absolute relative depth error (0.175, against 0.253 for the strongest competitor) and the most accurate point clouds.
