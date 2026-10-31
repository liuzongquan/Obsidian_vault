---
title: "Beyond Region Memory: Local Point Tracking for Vocal Cord Localization in Video Laryngoscopy"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38830"
tags: ["LPT", "声带定位", "点跟踪"]
---

# Beyond Region Memory: Local Point Tracking for Vocal Cord Localization in Video Laryngoscopy

提出先定位后贴合的点跟踪框架LPT用于视频喉镜声带定位，在两个数据集上取得最佳mAP_50与缺失率。

[阅读原文](https://arxiv.org/abs/2610.38830)

## 内容

arXiv:2610.38830v1 Announce Type: new
Abstract: Reliable vocal-cord localization in emergency video laryngoscopy remains visually challenging due to rapid tissue deformation, specular highlights, and instrument occlusions. We propose Local Point Tracking (LPT), a robust framework that combines a single-frame detector, local point propagation, and stateless mask refinement. LPT follows a localize first, snap second pipeline. First, a single-frame semantic detector generates sparse anchors, within which LPT initializes local query points (SAM-supported by default, with a regular grid as fallback). A point-propagation module tracks these points through detector-missed frames and recovers temporal bounding boxes from their geometry. Second, because point-derived boxes can be loose around the visible boundary, a box-snap step refines the selected box to the target boundary. This decomposition keeps temporal state in local point coordinates rather than a stateful mask or whole-region representation, while the spatial refinement module handles single-frame boundary precision without feeding mask errors back into temporal memory. Extensive evaluations on two distinct datasets demonstrate that our proposed LPT method achieves strong overall performance against existing baselines, with the best mAP\_50, success AUC, and missing rate on both datasets. Furthermore, ablation studies confirm that point tracking primarily enhances temporal tracking robustness, while box-snap refinement effectively improves boundary tightness.
