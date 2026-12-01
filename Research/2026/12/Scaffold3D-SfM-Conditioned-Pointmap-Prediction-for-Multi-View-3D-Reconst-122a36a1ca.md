---
title: "Scaffold3D: SfM-Conditioned Pointmap Prediction for Multi-View 3D Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41905"
tags: ["Scaffold3D", "SfM", "多视图重建"]
---

# Scaffold3D: SfM-Conditioned Pointmap Prediction for Multi-View 3D Reconstruction

将SfM点token注入成对前馈点图预测器，在ScanNet++等基准的低重叠区域提升明显。

[阅读原文](https://arxiv.org/abs/2611.41905)

## 内容

arXiv:2611.41905v1 Announce Type: new
Abstract: Feed-forward models make multi-view 3D reconstruction fast and robust, but their predictions often remain locally inaccurate and geometrically inconsistent across views. Structure-from-motion (SfM) offers a complementary geometric signal through camera poses and 3D points estimated by correspondence filtering and optimization. To propagate this globally consistent SfM scaffold into dense geometry, we introduce Scaffold3D, an SfM-conditioned reconstruction framework that injects image patch-aligned SfM point tokens into a pairwise feed-forward pointmap predictor. Our approach preserves image-token reasoning while using explicit SfM structure to condition dense prediction. Because Scaffold3D predicts pairwise pointmaps in local frames, we fuse them with global alignment and an SfM anchoring term. Scaffold3D achieves stronger overall performance than feed-forward reconstruction models, point-token propagation, depth-completion baselines, and recent geometry-conditioned models on standard benchmarks (ScanNet++, ETH3D, and Tanks&Temples) and out-of-domain MV-dVRK, and is competitive on 4D-DRESS. On standard benchmarks, gains over point-token propagation are especially clear in low- and no-overlap regions. Our pipeline, built around a two-view SfM-conditioned pointmap predictor, outperforms several off-the-shelf multi-view geometry-conditioned baselines. Together, these results establish SfM-scaffold conditioning as a practical interface between learned pointmap prediction and classical geometric optimization. Project page available at https://ethz-vlg.github.io/scaffold3d.
