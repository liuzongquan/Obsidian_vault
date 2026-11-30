---
title: "From Visual Similarity to Exact Match: Joint Mining of Product and User Interactions for VLM Ranking in E-commerce Multimodal Search"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35508"
tags: ["电商检索", "VLM重排", "多模态"]
---

# From Visual Similarity to Exact Match: Joint Mining of Product and User Interactions for VLM Ranking in E-commerce Multimodal Search

提出商品与用户交互联合挖掘框架，用VLM做电商多模态检索重排，GMV提升4.11%。

[阅读原文](https://arxiv.org/abs/2611.35508)

## 内容

arXiv:2611.35508v1 Announce Type: cross
Abstract: Image-based product search often retrieves visually similar items that differ in identity-critical specifications. Existing methods optimize visual similarity or reason over predefined attributes, but rarely learn item-specific, behavior-informed representations for query interpretation and ranking. We represent decision-relevant attributes as schema-valid keys and catalog-supported values selected using behavioral signals. Query-product agreement on these attributes provides factor-level compatibility evidence for exact-match reranking. We propose a three-stage framework. First, an offline teacher uses product content and privileged evidence from historical search and filtering interactions to train a content-only student, which infers behavior-informed attributes without interaction features at serving time. These attributes are validated against multiple catalog sources for compatibility scoring. Second, a retrieval-augmented multimodal large language model performs schema-grounded visual reasoning to predict visually supported query attributes in the same catalog schema. Third, an offline ranking policy adapts attribute weights and hierarchical fusion priorities to query intent, aligning queries and products through visual fidelity and factor-level compatibility. On a large-scale e-commerce platform, our framework improves human-evaluated Top-1 exact-match relevance by 5.54 percentage points. Online A/B testing increases transactions by 2.16% and GMV by 4.11%, demonstrating the effectiveness of behavior-informed product representations, query-side visual reasoning, and SKU-level ranking.
