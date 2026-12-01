---
title: "TopologyUnderstandingNet (TUN): Geometry-Conditioned Classification of Persistence Diagram Points"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.14274"
tags: ["TUN", "持续同调", "拓扑"]
---

# TopologyUnderstandingNet (TUN): Geometry-Conditioned Classification of Persistence Diagram Points

提出多模态网络TUN对一维持续同调图条目做显著性分类，F1优于经典选择规则。

[阅读原文](https://arxiv.org/abs/2512.14274)

## 内容

arXiv:2512.14274v3 Announce Type: replace
Abstract: Persistence diagrams (PDs) provide a compact description of the topology underlying a point cloud. However, identifying which diagram entries correspond to features of the source shape remains challenging, limiting their use in downstream geometric tasks. In this paper, we study automatic significance detection for degree-one persistence diagrams and propose TopologyUnderstandingNet (TUN), a multimodal network for classifying individual diagram entries. TUN combines enhanced birth-death descriptors and self-attention with a PointNet-style point-cloud encoder. A geometry-conditioned correction module adjusts the decision threshold and individual entry scores, allowing the predicted significant set to depart from lifetime ranking. We evaluate TUN on four geometric categories using reviewed entry-level labels. It achieves higher F1 averaged across categories than classical selection rules and PD-only set models. We further evaluate the selected intervals through CAD source-identity retrieval. At matched selection counts, TUN improves retrieval over lifetime ranking for queries with added outliers, demonstrating the downstream value of selecting diagram entries beyond persistence order.
