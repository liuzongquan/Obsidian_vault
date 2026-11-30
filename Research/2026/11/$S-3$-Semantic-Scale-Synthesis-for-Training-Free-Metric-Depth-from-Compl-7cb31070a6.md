---
title: "$S^3$: Semantic Scale Synthesis for Training-Free Metric Depth from Complementary Foundation Models in Monocular 3DGS SLAM"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35174"
tags: ["S3-SLAM", "单目3DGS", "UniDepthV2"]
---

# $S^3$: Semantic Scale Synthesis for Training-Free Metric Depth from Complementary Foundation Models in Monocular 3DGS SLAM

提出免训练单目3DGS SLAM系统S^3-SLAM，按深度频率融合UniDepthV2与VGGT并加入语义地标纠正漂移。

[阅读原文](https://arxiv.org/abs/2611.35174)

## 内容

arXiv:2611.35174v1 Announce Type: cross
Abstract: Monocular depth foundation models can predict metric depth from individual images, but these predictions vary in scale and do not provide the multi-view geometric consistency required for estimation of motion while building a map. We introduce $S^3$-SLAM, a training-free monocular 3D Gaussian Splatting SLAM system that synthesizes two complementary foundation models: UniDepthV2, which infers single-frame metric depth, and VGGT, which infers multi-view-consistent but scale-free geometry. We show that their depth errors are complementary across spatial depth frequencies, introducing an online method of frequency-based fusion that exploits this structure while decoupling the mapping and tracking steps of SLAM. We use persistent semantic object landmarks to further correct frame-to-frame drift on short timescales, and to provide long-term geometric consistency when revisiting previously observed regions. By evaluating this approach across a range of indoor SLAM benchmarks, we recover near-metric-scale depth and trajectory estimates on most sequences, and identify the VGGT motion-degeneracy failure mode responsible for the sequences where tracking diverges.
