---
title: "OccamView: Object-Conditioned View Selection for Frame-Budgeted Active 3D Gaussian Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.16499"
tags: ["OccamView", "主动3DGS", "视角选择"]
---

# OccamView: Object-Conditioned View Selection for Frame-Budgeted Active 3D Gaussian Reconstruction

OccamView基于检测物体构建在线物体记忆并做遮挡感知覆盖评分，帧预算受限下提升重建完成度。

[阅读原文](https://arxiv.org/abs/2608.16499)

## 内容

arXiv:2608.16499v3 Announce Type: replace-cross
Abstract: Active 3D Gaussian reconstruction fundamentally relies on selecting informative next-best views under limited sensing budgets. Existing active 3DGS methods primarily plan viewpoints according to geometric information gain, treating object-induced hidden regions in the same manner as general unexplored space. Under tight frame budgets, such geometry-driven strategies may prioritize global scene coverage while leaving partially observed objects incompletely reconstructed. To address this limitation, we propose OccamView, an object-conditioned view-selection framework for frame-budgeted active 3D Gaussian reconstruction. Rather than predicting unseen object geometry or performing shape completion, OccamView maintains an online object memory from open-vocabulary detections grounded in measured RGB-D observations and represents unresolved local occupancy around detected objects as conservative hidden-region proxies. Candidate viewpoints are then evaluated using an occlusion-aware proxy-coverage score. Furthermore, we introduce a Geo-Floor mechanism that restricts object-conditioned re-ranking to geometrically competitive candidates, allowing object-conditioned cues to guide complementary observations while preserving the geometry-driven exploration behavior of the underlying planner. Experiments on Replica and Matterport3D under a unified frame-budgeted protocol show that OccamView consistently reduces Completion and improves Completion Ratio across five frame budgets, with particularly pronounced gains under limited frame budgets. These results demonstrate that lightweight object-conditioned cues effectively complement geometry-driven active view planning.
