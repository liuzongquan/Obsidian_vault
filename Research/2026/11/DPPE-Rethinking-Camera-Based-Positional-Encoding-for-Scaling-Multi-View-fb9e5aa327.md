---
title: "DPPE: Rethinking Camera-Based Positional Encoding for Scaling Multi-View Transformers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.31585"
tags: ["DPPE", "位置编码", "新视角合成"]
---

# DPPE: Rethinking Camera-Based Positional Encoding for Scaling Multi-View Transformers

指出相机位姿编码中旋转与平移同维存储导致训练后期停滞，提出解耦位姿位置编码DPPE改善扩展性。

[阅读原文](https://arxiv.org/abs/2606.31585)

## 内容

arXiv:2606.31585v2 Announce Type: replace-cross
Abstract: The remarkable scalability of Transformers has expanded their application to 3D computer vision, where camera-aware positional encoding is crucial for providing spatial cues in multi-view geometry. Recent advancements have established the practice of using camera parameters---such as extrinsics or projection matrices---as relative positional encoding into the query, key, and value vectors of the attention mechanism. However, when scaling up the training recipe of novel view synthesis (NVS) models with the camera-based positional encoding, we observe a significant issue: model performance stagnates in the late stages of training.
In this paper, we investigate the cause of the performance bottleneck when scaling up and demonstrate that storing rotation and translation given by the positional encoding in the same dimensions of the value vector causes indeterminacy in their independent identification, hindering training scalability. To address this, we propose Decoupled Pose Positional Encoding (DPPE), a novel camera-based positional encoding that explicitly decouples rotation and translation. Extensive evaluations on NVS tasks demonstrate that DPPE enables stable long-term training even in scaled-up training setup. Furthermore, it exhibits superior generalization performance in extrapolation settings, such as handling an increased number of viewpoints and zoom-in scenarios. Code is available at https://github.com/sbintuitions/dppe.
