---
title: "PEAR-MIL: Prototype Evidence Aggregation and Retrieval Multi-Instance Learning for Whole Slide Image Classification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40601"
tags: ["PEAR-MIL", "WSI分类", "原型证据"]
---

# PEAR-MIL: Prototype Evidence Aggregation and Retrieval Multi-Instance Learning for Whole Slide Image Classification

提出PEAR-MIL，用类与背景原型检索WSI证据并与注意力特征融合，提升弱监督分类。

[阅读原文](https://arxiv.org/abs/2611.40601)

## 内容

arXiv:2611.40601v1 Announce Type: new
Abstract: Weakly supervised whole-slide image (WSI) classification is commonly formulated as multiple instance learning (MIL), where slide-level labels supervise the aggregation of thousands of patch features. Attention pooling and prototype-guided aggregation offer different ways to summarize patch evidence. We investigate whether attention-guided class and background prototypes can retrieve evidence that complements an attention-derived slide representation. To this end, we propose PEAR-MIL, a Prototype Evidence Aggregation and Retrieval Multi-Instance Learning framework. PEAR-MIL jointly learns a compact set of class- and background-associated prototypes via an attention-guided objective, and assigns them a distinct functional role: each prototype serves as a slide-internal evidence query that retrieves a prototype-specific evidence token from the WSI bag through similarity-based matching. An evidence router then aggregates these tokens, and the resulting prototype-indexed evidence is fused with an attention-derived slide feature to provide complementary evidence views for classification. PEAR-MIL operates purely on visual patch features, requires only slide-level labels, and adds minimal parameters beyond a standard attention-based MIL backbone. Experiments on Camelyon16, Camelyon17, and TCGA-NSCLC across multiple feature extractors show that PEAR-MIL achieves the best AUC in several settings and remains competitive in saturated feature regimes.
