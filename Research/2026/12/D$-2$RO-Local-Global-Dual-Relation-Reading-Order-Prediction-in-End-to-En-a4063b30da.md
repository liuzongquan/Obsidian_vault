---
title: "D$^2$RO: Local-Global Dual-Relation Reading Order Prediction in End-to-End Document Layout Analysis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03383"
tags: ["D2RO", "阅读顺序预测", "文档版面"]
---

# D$^2$RO: Local-Global Dual-Relation Reading Order Prediction in End-to-End Document Layout Analysis

论文提出局部-全局双关系阅读顺序框架 D2RO，困难场景下编辑距离较此前最优降低 41.38%。

[阅读原文](https://arxiv.org/abs/2612.03383)

## 内容

arXiv:2612.03383v2 Announce Type: replace
Abstract: End-to-end document layout analysis jointly performs element localization and reading-order prediction (ROP) within a single forward pass and has attracted attention for its simplicity and efficiency. ROP, as a critical subtask, arranges layout elements into an intended sequence with human reading conventions. Existing methods model it in a single flat manner -- as one global permutation, or as a single global relative relation over all element pairs -- collapsing order evidence of different scopes onto one plane. However, reading order is not a single flat relation but a structured one spanning different scopes and semantic levels. We therefore rethink reading-order formulation in end-to-end layout analysis and characterize it hierarchically with two relations -- a local direct-successor and a global relative relation -- capturing local step-by-step continuity and global overall ordering, and thread this local-global dual-relation principle through task formulation, model architecture, and decoding. Building on this, we propose D$^2$RO, a hierarchical dual-relation framework on a purely visual, query-based analyzer: it jointly predicts both relations from shared element queries and coordinates local paths with global order via a Successor-to-Relative (S2R) module, while a four-point box supports relation reasoning under real-world distortions. Across one original and five real-world scenarios, three difficulty levels, and four recognition backends, D$^2$RO consistently attains the lowest reading-order Edit Distance, with its advantage widening as complexity grows -- the Edit Distance reduction over the prior best method rising from 18.99% on Easy to 41.38% on Hard; it also adapts to diverse recognition models and improves their parsing performance.
