---
title: "CLIVO: Differentiable Cluster-Based Instruction Mixing with Learned Validation Objectives"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16876"
tags: ["CLIVO", "指令数据选择", "多模态"]
---

# CLIVO: Differentiable Cluster-Based Instruction Mixing with Learned Validation Objectives

CLIVO结合语义聚类配额、可学习验证目标与可微混合搜索，从800万指令中选10万即达全量97.2%得分。

[阅读原文](https://arxiv.org/abs/2610.16876)

## 内容

arXiv:2610.16876v2 Announce Type: replace
Abstract: Data selection turns large multimodal instruction pools into compact training subsets tailored to a vision-language model's target capabilities. Effective selection requires both useful examples and an appropriate balance of supervision. Sample-level rankings can overrepresent similar content without optimizing this balance, while group-level methods are constrained by coarse allocation units, predefined validation sets, and costly or inaccurate mixture search. We propose CLIVO, a target-aware framework that connects fine-grained semantic allocation, automatically learned validation objectives, and differentiable mixture search. Specifically, semantic clusters define independently adjustable training shares, and merged cluster experts provide reusable proxies for evaluating mixtures. We select validation examples by correlating their proxy losses with real probe performance, then learn nonnegative weights to form a target-specific objective. With experts and validation weights fixed, a single backward pass supplies gradients for all shares, avoiding an additional mixture-response regression model. Selecting 100K instructions from an 8M pool, CLIVO attains 97.2% of the full-data four-target average score using only 1.25% of the data. At this budget, it outperforms the strongest evaluated selection baseline by 1.16 points with random within-cluster sampling; combining learned quotas with sample ranking increases this advantage to 1.55 points. CLIVO further supports interpretable, flexible, and reusable data curation through semantic visualization, modular selectors, and shared experts.
