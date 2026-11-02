---
title: "Logic Hijacking of RAG: Single-Document Poisoning via Local Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.34829"
tags: ["MONOLOGUE", "RAG投毒", "逻辑劫持"]
---

# Logic Hijacking of RAG: Single-Document Poisoning via Local Optimization

MONOLOGUE提出不直接反驳事实的逻辑劫持单文档投毒，离线多维度门控优化载荷，在三基准四生成器上取得最强单文档攻击效果。

[阅读原文](https://arxiv.org/abs/2610.34829)

## 内容

arXiv:2610.34829v2 Announce Type: replace
Abstract: Single-document corpus poisoning under black-box access poses a severe threat to Retrieval-Augmented Generation (RAG). However, existing attacks predominantly rely on explicit factual refutations or imperative instruction overrides. Modern aligned LLMs often arbitrate such conflicts conservatively, rejecting overt contradictions in favor of parametric memory or clean retrieved context while triggering input guardrails. We propose MONOLOGUE, a single-document poisoning framework based on Logic Hijacking without explicit refutation. Rather than disputing the ground truth, our method concedes it as an authoritative historical baseline before introducing the update, weaving a grounded record-correction narrative (e.g., dated institutional reattributions) that presents the counterfactual target as the most recent update. To prevent suspicious live writes, payloads are refined entirely offline via local multi-dimensional gated optimization, coupling automated text quality audits with surrogate behavioral verification. Evaluations across three benchmarks, three retrieval backends, and four open-weight generator regimes show that our method achieves the strongest overall attack efficacy among the evaluated single-document poisoning attacks.
