---
title: "Recurrent Point Transformer via Test-Time Training"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29059"
tags: ["PoinTTT", "测试时训练", "点云分割"]
---

# Recurrent Point Transformer via Test-Time Training

提出递归点云编码器PoinTTT，用大块测试时训练层维护快权重做任意范围序列处理，森林分割达87.9 mIoU。

[阅读原文](https://arxiv.org/abs/2611.29059)

## 内容

arXiv:2611.29059v1 Announce Type: new
Abstract: Real-world point clouds are not naturally bounded: 3D scans grow as sensors move through rooms, LiDAR surveys extend across forest plots, and 4D captures can span thousands of frames. Yet most point-cloud encoders are designed for fixed-size inputs, forcing inference-time cropping or tiling that loses long-range context and requires ad-hoc output stitching. We formulate arbitrary-extent point-cloud segmentation as recurrent sequence-of-chunks processing and introduce PoinTTT, a recurrent point-cloud encoder built on Point Transformer V3 (PTv3). PoinTTT augments PTv3 with residual Large Chunk Test-Time Training (LaCT) layers in both the encoder and decoder. Each LaCT layer maintains compact fast weights as recurrent state: tokens from each chunk update the fast weights, which are then applied to produce chunk features and passed to the next chunk. This design allows PoinTTT to train on fixed-size chunks while processing scenes of arbitrary spatial or temporal extent, with activation memory bounded by the chunk size. A pilot study on ScanNet and nuScenes shows that recurrent TTT improves segmentation over PTv3 baselines. On FOR-instanceV2, PoinTTT achieves state-of-the-art forest semantic segmentation of 87.9 mIoU with nearly constant memory. On HOI4D, online full-sequence recurrent inference carries state across clips rather than resetting at benchmark boundaries, reaching 42.6 mIoU; a matched full-sequence Mamba control reaches approximately 39.9. These results suggest that test-time training is a practical primitive for scalable spatial and temporal point-cloud understanding.
