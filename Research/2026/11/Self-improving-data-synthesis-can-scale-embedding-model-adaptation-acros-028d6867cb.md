---
title: "Self-improving data synthesis can scale embedding-model adaptation across domains and tasks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.14730"
tags: ["SYNTRA", "嵌入适配", "数据合成"]
---

# Self-improving data synthesis can scale embedding-model adaptation across domains and tasks

提出SYNTRA，自改进智能体数据合成框架，从少量检索样例推断需求并优化指令，在24数据集15领域提升嵌入模型适配。

[阅读原文](https://arxiv.org/abs/2610.14730)

## 内容

arXiv:2610.14730v3 Announce Type: replace-cross
Abstract: AI agents require specialised retrieval across domains and tasks, but adapting embedding models is constrained by costly manual training-data design. Here we introduce SYNTRA, a self-improving agentic data synthesis framework that turns a few retrieval examples into reusable synthesis instructions. Given an unlabelled corpus and a few relevant query-document pairs, SYNTRA infers implicit information needs and relevance criteria, then uses feedback on trial outputs to refine instructions for query generation and relevance assessment. Experiments across 24 datasets spanning 15 domains demonstrate that the same synthesis workflow produces effective training data, benefiting even strong embedding models with and without existing labelled training sets. Self-improvement strengthens this supervision on all six evaluated tasks, yielding better retrieval than human calibration on four. The training value persists at larger scales: on MS MARCO, retrieval gains continue across a 32-fold range of synthetic training-data sizes. SYNTRA thus enables scalable embedding-model adaptation with minimal human intervention.
