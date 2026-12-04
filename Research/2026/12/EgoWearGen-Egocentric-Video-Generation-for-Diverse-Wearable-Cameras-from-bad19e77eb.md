---
title: "EgoWearGen: Egocentric Video Generation for Diverse Wearable Cameras from Third-Person Videos"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05088"
tags: ["EgoWearGen", "第一视角生成", "可穿戴相机"]
---

# EgoWearGen: Egocentric Video Generation for Diverse Wearable Cameras from Third-Person Videos

提出EgoWearGen，将第三人称视频转换为指定穿戴相机位姿的第一视角视频，覆盖头、脸、胸、腕六种位姿。

[阅读原文](https://arxiv.org/abs/2612.05088)

## 内容

arXiv:2612.05088v1 Announce Type: cross
Abstract: Egocentric video is valuable for training embodied agents, but collecting it at scale is expensive, and each recording is tied to a fixed camera placement. We present EgoWearGen, a framework that converts third-person videos into egocentric videos conditioned on explicit target camera poses, and we demonstrate it on six wearable camera placements across the head, face, chest, and wrists. We first estimate depth from the exocentric video and render the resulting point cloud from the target camera. This render provides camera motion and coarse scene layout, but under large viewpoint changes it is sparse and incomplete, weakening both scene content and camera control. To address both issues, we condition explicitly on Pl\"ucker embeddings of the target camera and introduce Cross-View Predictive Embedding (CVPE), which combines the exocentric video with the render to predict a dense semantic representation of the target view. By predicting features, not pixels, the model focuses on high-level content and layout and leaves ambiguous appearance to the generator. We inject this representation into a video diffusion model in a noise-dependent manner, guiding generation from global viewpoint and layout to local appearance and details. For in-the-wild videos without camera annotations, we further estimate the target camera trajectories from the exocentric video, extending the framework beyond calibrated datasets. Our method outperforms state-of-the-art baselines in video quality and camera accuracy. EgoWearGen opens a path to generating egocentric data for diverse wearable cameras from widely available third-person videos.
