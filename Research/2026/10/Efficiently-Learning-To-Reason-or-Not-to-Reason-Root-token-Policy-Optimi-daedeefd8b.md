---
title: "Efficiently Learning To Reason or Not to Reason: Root-token Policy Optimization for Adaptive Thinking"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17767"
tags: ["RPO", "自适应思考", "根token策略"]
---

# Efficiently Learning To Reason or Not to Reason: Root-token Policy Optimization for Adaptive Thinking

RPO仅训练根token决定是否推理，用群相对奖励实现自适应思考，训练算力约2%。

[阅读原文](https://arxiv.org/abs/2610.17767)

## 内容

arXiv:2610.17767v1 Announce Type: cross
Abstract: Large reasoning models (LRMs) achieve strong performance by externalizing explicit reasoning traces before producing the answer, yet suffer from overthinking challenge that allocates uniformly heavy computation to queries of varying difficulty. While proprietary models mitigate this via opaque routing, open-source LRMs still lack an efficient mechanism to internalize adaptive reasoning due to both expensive training cost and limited disclosure of training recipes. In response, we introduce RPO (Root-token Policy Optimization), a framework that enables LRMs to self-determine when to reason by training only the initial root token (e.g., whether to invoke the tag) via group relative reward and group-wise advantages. By focusing on this pivotal branching point, RPO drastically reduces training overhead and VRAM usage. Across multiple model families and scales, RPO learns difficulty-aware adaptive thinking at just ~2% of the training compute of prior adaptive-reasoning methods.
