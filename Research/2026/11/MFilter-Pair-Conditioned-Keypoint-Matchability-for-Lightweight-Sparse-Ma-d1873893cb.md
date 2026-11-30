---
title: "MFilter: Pair-Conditioned Keypoint Matchability for Lightweight Sparse Matching"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37076"
tags: ["MFilter", "稀疏匹配", "关键点筛选"]
---

# MFilter: Pair-Conditioned Keypoint Matchability for Lightweight Sparse Matching

提出MFilter成对条件关键点可匹配性过滤，在固定稀疏候选集上提升对应点筛选可靠性。

[阅读原文](https://arxiv.org/abs/2611.37076)

## 内容

arXiv:2611.37076v1 Announce Type: new
Abstract: Lightweight sparse matching produces compact correspondences for geometric estimation, but descriptor similarity and per-image detector confidence do not fully capture reliability for a particular image pair. We introduce MFilter, a pair-conditioned keypoint matchability filter for a fixed sparse candidate set. A shared head predicts keypoint-side scores and symmetrically fuses them with descriptor similarity before ranking and selection, leaving feature extraction, MNN matching, and geometric estimation unchanged. Controlled XFeat experiments show a modest aggregate pose-AUC gain over similarity filtering at the same retention ratio. Additional experiments retrain the same formulation on SuperPoint, ALIKED, and DISK: retained-set inlier ratios improve, while pose gains depend on the backbone and strong handcrafted controls remain competitive. Sequence-disjoint HPatches retraining improves correspondence statistics, while homography-AUC changes remain small and mixed. The small scoring head adds modest measured latency, while the full pairwise-similarity workspace remains a memory limitation. These results support a compact reliability module while highlighting a distinction between correspondence quality and downstream geometric utility.
