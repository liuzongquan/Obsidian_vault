---
title: "SegmentAnyTreeV2: Scaling Transformer-Based Tree Instance Segmentation Across Sensors, Platforms, and Forests"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.08206"
tags: ["SegmentAnyTreeV2", "树木实例分割", "点云"]
---

# SegmentAnyTreeV2: Scaling Transformer-Based Tree Instance Segmentation Across Sensors, Platforms, and Forests

提出传感器与平台无关的森林点云分割框架SegmentAnyTreeV2并构建FOR-instance v3数据集，FOR-instance v2测试集F1 90.2%，较ForestFormer3D高6.3点。

[阅读原文](https://arxiv.org/abs/2606.08206)

## 内容

arXiv:2606.08206v3 Announce Type: replace
Abstract: We present SegmentAnyTreeV2, a sensor- and platform-agnostic framework for semantic and instance segmentation of forest point clouds. The model combines a serialization-based Point Transformer v3 backbone with a lightweight semantic head and a tree-focused cross-attention mask decoder. Semantic predictions restrict instance decoding to tree-class voxels, while instance-aware query initialization and one-to-many seed supervision, adapted from ForestFormer3D, separate trees in dense stands. Training crops are sampled in proportion to tree density, the input is voxelized at 0.1 m, and the predictions of overlapping windows are fused by their agreement. We further introduce FOR-instance v3, a curated and standardized integration of existing public datasets and newly annotated plots, comprising 428 scenes and 27,033 annotated trees across diverse biomes, forest structures, and light detection and ranging (LiDAR) platforms. On the FOR-instance v2 test split, SegmentAnyTreeV2 achieves 91.9% precision, 88.5% recall, 90.2% F1, 92.3% weighted coverage, and 87.9% mean semantic IoU. Re-scored with a single evaluator, it exceeds ForestFormer3D by 6.3 percentage points of F1, with a bootstrap interval that excludes zero. Controlled ablations show that instance-aware query seeding with one-to-many supervision is the decisive design choice, whereas the backbone, the semantic filter and the embedding loss each contribute about one F1 point, and the training and inference recipe adds 4.9 points with the same network and makes inference five times faster. A failure analysis attributes the remaining misses to closely spaced trees with shared crowns. On two sites absent from training, Wytham Woods and LAUTx, the model reaches 89.6% and 94.7% F1 without fine-tuning.
