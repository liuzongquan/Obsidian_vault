---
title: "DORMS: Image Segmentation via Depth-Ordered Region Merge Trees"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23958"
tags: ["DORMS", "深度图分割", "合并树"]
---

# DORMS: Image Segmentation via Depth-Ordered Region Merge Trees

论文提出无学习参数的深度序区域合并树分割DORMS，在Cityscapes超越所有零样本模型。

[阅读原文](https://arxiv.org/abs/2611.23958)

## 内容

arXiv:2611.23958v2 Announce Type: replace
Abstract: We introduce DORMS (Depth-Ordered Region Merging for Segmentation), a purely algorithmic approach to image segmentation from monocular depth maps, requiring no neural networks or learned parameters in the segmentation process. An off-the-shelf monocular depth estimator provides the input depth maps. Our method constructs depth-ordered merge trees through a deterministic union-find sweep, combining component area, depth persistence, and spatial contact constraints to guide region merging. A threshold search determines the segmentation granularity according to a specified target region count, while global depth detrending improves the separation of local geometric structures. Extensive experiments on COCO Panoptic, Cityscapes, and ADE20K demonstrate consistent improvements over classical segmentation baselines and competitive performance against zero-shot neural segmentation models. Notably, our method outperforms all evaluated zero-shot models on Cityscapes, while remaining competitive with several approaches on COCO and ADE20K. These results highlight the potential of purely algorithmic geometric reasoning for image segmentation without learned segmentation models.
