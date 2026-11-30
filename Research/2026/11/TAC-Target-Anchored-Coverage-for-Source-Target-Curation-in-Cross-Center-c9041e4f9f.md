---
title: "TAC: Target-Anchored Coverage for Source-Target Curation in Cross-Center Medical Image Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36880"
tags: ["TAC", "跨中心分割", "源数据筛选"]
---

# TAC: Target-Anchored Coverage for Source-Target Curation in Cross-Center Medical Image Segmentation

提出目标锚定覆盖框架耦合目标标注采集与源数据筛选，BraTS与MAMA-MIA上分别提升1.8和1.9 Dice。

[阅读原文](https://arxiv.org/abs/2611.36880)

## 内容

arXiv:2611.36880v1 Announce Type: cross
Abstract: Cross-center tumor segmentation is constrained by limited target annotations and heterogeneous labeled source pools whose cases may transfer poorly to a new center. Target acquisition and source selection are often treated as separate decisions, leaving acquired target annotations underused for source curation. We introduce Target-Anchored Coverage (TAC), a data-centric framework that explicitly couples these decisions. TAC acquires an informative, diverse target support set through weighted clustering guided by foreground-aware uncertainty, local prediction inconsistency, and prediction stability. The resulting masks provide not only supervision for final training but also task-specific anchors for source curation. TAC estimates target-conditioned source reliability from distributional similarity, annotation-informed gradient agreement, and annotation-derived prototype compatibility. It then greedily selects a complementary source subset by weighting support-capped facility-location coverage with source reliability. TAC requires no changes to the segmentation architecture, supervised loss, or inference procedure. Under leave-one-center-out evaluation on BraTS 2021 brain-tumor MRI and MAMA-MIA breast-tumor DCE-MRI, TAC achieves 77.3% macro Dice and 68.4% foreground Dice, respectively, at representative budgets of $B\_t=10$ acquired target masks and $B\_s=150$ selected source cases for final training. Against the strongest of 20 acquisition-selection combinations and four domain-adaptation baselines under matched budgets, TAC gains 1.8 Dice points on BraTS and 1.9 on MAMA-MIA. Budget sweeps show higher mean Dice than the strongest plotted comparator across tested source budgets and at 8 to 15 target masks, with mixed results at smaller target budgets. These findings highlight the dual value of target annotations for direct supervision and target-conditioned source curation.
