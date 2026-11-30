---
title: "TAPe+ML v3.5: A Compact Structured Representation for Multi-Task Computer Vision"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.20869"
tags: ["TAPe+ML", "轻量架构", "COCO检测"]
---

# TAPe+ML v3.5: A Compact Structured Representation for Multi-Task Computer Vision

提出参数量不足10万的多任务视觉架构，COCO上box AP 71.1并在单核CPU上取得数十至数百倍加速。

[阅读原文](https://arxiv.org/abs/2609.20869)

## 内容

arXiv:2609.20869v3 Announce Type: replace
Abstract: We present TAPe+ML v3.5, a compact multi-task computer vision architecture based on TAPe (Theory of Active Perception), a structured representation that encodes relations among perceptual elements before recognition. Unlike scaling paradigms reliant on billion-parameter foundation models and GPU clusters, TAPe+ML uses a unified core with fewer than 100,000 parameters and a complete deployment footprint of 4.2 MB. In this release, we report gains in object detection and instance segmentation, and single-core CPU latency against YOLO26s and RF-DETR-S. On COCO val2017, TAPe+ML v3.5 achieves 71.1 box AP (86.6 AP50) and 60.3 mask AP (82.8 mask AP50), outperforming DINOv3 Plain-DETR (66.1 box AP) and YOLO26x (57.5 box AP). On RF100-VL, it reaches 69.7 box AP. It also achieves 88.0% top-1 accuracy on ImageNet-1k, 79.5% on ObjectNet, and 75.7% on ImageNet-Sketch within the same shared backbone. Under strict single-core CPU constraints across seven processor configurations, the model processes frames in 8.6-34.7 ms (29-116 FPS), a 27 to 120x speedup over YOLO26s and up to 477x over RF-DETR-S. In related experiments, TAPe also proved effective for scene detection in video: indexing one hour of video took 10-11 seconds with an index size under 1 MB, and new tasks were learned from dozens of images instead of thousands.
