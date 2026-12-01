---
title: "EgoM3: Multi-View Multi-Human Mesh Reconstruction from Egocentric Videos"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38950"
tags: ["EgoM3", "第一视角", "多人网格重建"]
---

# EgoM3: Multi-View Multi-Human Mesh Reconstruction from Egocentric Videos

提出EgoM3三阶段方法，从第一视角视频重建多人网格，在EgoHumans上WA-MPJPE_100降低34.1%。

[阅读原文](https://arxiv.org/abs/2611.38950)

## 内容

arXiv:2611.38950v1 Announce Type: new
Abstract: We address the problem of reconstructing a group of people using only egocentric videos, without any stationary or third-person cameras. Several participants wear egocentric cameras and perform a group activity while moving freely. The participants cannot see their own bodies, but can see the others, and we aim to reconstruct the body meshes of all participants in a shared coordinate system. This setting is challenging because the cameras are constantly moving, the same person must be matched across views, and participants may temporarily go out of view. We address these challenges by proposing a three-stage method, EgoM3. Given RGB videos, EgoM3 first estimates the camera poses and per-view human meshes in a shared coordinate system. Second, EgoM3 matches body meshes across views and time, and associates each participant to their camera, both by considering geometric consistency. Third, with the associated meshes as guidance, EgoM3 uses a pretrained diffusion model to produce a single, complete motion for each participant. We evaluate EgoM3 on 34 sequences from the EgoHumans dataset, using the individual-level metric (WA-MPJPE\_100) and a new group-level metric. Our method reduces WA-MPJPE\_100 by 34.1% and the group-level error by 23.3% compared to the baseline that conditions EgoAllo on the camera trajectories estimated by Pi3X.
