---
title: "Order Matters: Competition-Guided Query Ordering for RNN-Based Object Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.05191"
tags: ["DETRNN", "查询排序", "DETR"]
---

# Order Matters: Competition-Guided Query Ordering for RNN-Based Object Detection

提出DETRNN即插即用模块，将无序对象查询转为竞争感知序列，提升DETR式检测器精度。

[阅读原文](https://arxiv.org/abs/2610.05191)

## 内容

arXiv:2610.05191v2 Announce Type: replace
Abstract: DETR-style detectors use one-to-one bipartite matching during training to assign object queries to ground-truth objects, enabling end-to-end set prediction without non-maximum suppression (NMS). However, without an explicit de-duplication procedure, multiple queries can still produce highly similar hypotheses for the same object, making training unstable and predictions less decisive. Inspired by the sequential ordering of NMS, we propose DETRNN, a plug-and-play module that turns unordered object queries into a competition-aware sequence for recurrent refinement. DETRNN builds an explicit confidence-and-similarity based order from prior predictions, then refines queries with an RNN along this order to model competition inside the decoder. This ordered recurrent refinement reduces redundant predictions, stabilizes optimization, and improves final detection accuracy. Experiments on multiple DETR-style detectors show consistent gains with comparable efficiency. Code repository: https://github.com/nigelwoo2008-coder/DETRNN.
