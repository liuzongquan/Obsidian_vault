---
title: "CrossWeave: Cross-Modal Scene and Instance Retrieval from Sparse 2D-3D Alignment"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.40525"
tags: ["CrossWeave", "跨模态检索", "稀疏对齐"]
---

# CrossWeave: Cross-Modal Scene and Instance Retrieval from Sparse 2D-3D Alignment

提出CrossWeave，用稀疏2D-3D对应监督训练单模型，在ScanNet和3RScan场景与实例检索达SOTA。

[阅读原文](https://arxiv.org/abs/2610.40525)

## 内容

arXiv:2610.40525v1 Announce Type: new
Abstract: Cross-modal scene and instance retrieval aims to retrieve a corresponding 3D environment or object given query 2D images, serving as a foundational mechanism for spatial reasoning in robotics and AR/VR. Existing methods achieve this by learning alignment only at the level of whole scenes or objects, which provides no supervision for the fine-grained local structure within them. In this work, we show that supervision on a set of sparse 2D-3D correspondences, without scene- or instance-level contrastive objectives, is sufficient to train a single model for both scene- and instance-level retrieval. Specifically, we propose $\textbf{CrossWeave}$, a novel framework for cross-modal retrieval that learns sparse patch-point alignment, which alone outperforms existing methods. An optimal transport-based aggregator over the aligned features gives further gains by clustering structurally redundant regions, freeing descriptor capacity for semantically distinct local features. CrossWeave achieves state-of-the-art performance on both scene- and instance-level retrieval on ScanNet and 3RScan with a $\textit{single model}$, whereas existing methods require separate models for each task. Our results suggest that whole-scene encoding is unnecessary for cross-modal retrieval and that sparse local correspondence supervision is a more effective and flexible alternative.
