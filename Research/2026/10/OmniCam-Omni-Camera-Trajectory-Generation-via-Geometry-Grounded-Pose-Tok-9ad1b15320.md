---
title: "OmniCam: Omni-Camera Trajectory Generation via Geometry-Grounded Pose Token Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.09513"
tags: ["OmniCam", "相机轨迹生成", "全景"]
---

# OmniCam: Omni-Camera Trajectory Generation via Geometry-Grounded Pose Token Learning

提出OmniCam自回归模型，从单张全景图与文本描述生成相机位姿序列，并构建含267,700条轨迹的OmniCaT数据集，轨迹误差降低28-47%、碰撞率降低65.8%。

[阅读原文](https://arxiv.org/abs/2610.09513)

## 内容

arXiv:2610.09513v2 Announce Type: replace-cross
Abstract: Camera trajectories control viewpoint changes in video generation, scene reconstruction, and robotic perception. Generating them from language requires both scene geometry and target-aware framing. We introduce OmniCam, an autoregressive model that generates camera pose sequences from a single panorama and textual trajectory descriptions. Its geometry-grounded pose token learning combines three components: a panoramic point-cloud encoder for omnidirectional geometric context; hybrid absolute-rotation and relative-translation tokenization with temporally consistent quaternion signs; and separate geometric and semantic conditioning streams with an explicit 3D target anchor. We also construct OmniCaT, containing 267,700 trajectories across four camera behaviors. On the reported OmniCaT evaluation, OmniCam reduces trajectory errors by 28--47% and collision rate by 65.8% relative to GenDoP retrained on OmniCaT. Against the best baseline for each metric, the ATE and collision reductions are 43.0% and 62.3%, respectively. Component ablations support the use of geometric and target-aware conditioning, while downstream experiments examine camera-controlled video generation and robotic active perception.
