---
title: "LLM-based User-Product Relevance Evaluation for Dynamic Product Advertising"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14550"
tags: ["DPA检索评估", "用户-商品相关性", "LLM裁判"]
---

# LLM-based User-Product Relevance Evaluation for Dynamic Product Advertising

提出动态商品广告检索的用户-商品相关性离线指标，用语义ID分组事件分层压缩行为历史，并以LLM作为语义相关性裁判，指标与线上线下业务指标强相关。

[阅读原文](https://arxiv.org/abs/2610.14550)

## 内容

arXiv:2610.14550v1 Announce Type: cross
Abstract: Dynamic Product Advertising (DPA) retrieval systems are a core component of modern e-commerce advertising; however, their evaluation remains challenging. Conventional offline engagement metrics are limited by sparse, biased feedback, while online evaluation is costly and time-consuming. In this work, we propose a user--product relevance metric for offline evaluation of DPA retrieval systems. The metric first compresses the engagement history into a compact set of intent representatives via Semantic-ID-grouped, event-stratified segmentation, then assesses the relevance of a recommended product to each individual intent and aggregates them as a user-level relevance score, yielding a stable and interpretable measure of retrieval quality. To compute this metric at scale, we leverage large language models (LLMs) as semantic relevance judges, capturing nuanced functional and semantic relationships that heuristic methods often miss. We propose an agentic, human-aligned prompting framework that generates multi-category relevance guidelines and distills teacher-model judgments into an efficient student model for scalable evaluation. The resulting metric strongly correlates with offline and online business metrics, enabling faster and more reliable DPA retrieval iteration before A/B testing.
