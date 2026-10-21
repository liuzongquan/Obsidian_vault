---
title: "Joint Constraint Aggregation for Qualifier-Sensitive Retrieval-Augmented QA"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27114"
tags: ["JCA", "检索增强QA", "约束聚合"]
---

# Joint Constraint Aggregation for Qualifier-Sensitive Retrieval-Augmented QA

提出联合约束聚合JCA，用同一组问题要求比对候选，缓解检索偏向导致的错误选择。

[阅读原文](https://arxiv.org/abs/2610.27114)

## 内容

arXiv:2610.27114v1 Announce Type: cross
Abstract: Retrieval-augmented QA can fail even when the correct answer is in the retrieved evidence. This can happen when a competing answer satisfies some, but not all, of the question's requirements and is mentioned frequently in the retrieved documents, which can make it appear to be the best-supported answer. To test whether this retrieval skew actually affects the decision, we manipulate it directly: increasing the prevalence of passages that favor the competing answer makes the model more likely to select it. This points to a decision problem that candidate-level support alone cannot resolve. We therefore introduce Joint Constraint Aggregation (JCA), which compares candidates against the same question-derived requirements using the retrieved evidence. Across three evaluation settings and three instruction-tuned backbones, JCA improves overall accuracy, and its advantage grows when retrieval favors a competing answer. Together, these results suggest that when partial matches and retrieval prominence pull models toward a competing answer, comparing candidates against the question's full requirements can make selection more reliable.
