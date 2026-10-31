---
title: "CALM: Conflict-Aware Lifecycle Memory Governance for Long-Horizon Language Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38573"
tags: ["CALM", "长期记忆", "冲突感知"]
---

# CALM: Conflict-Aware Lifecycle Memory Governance for Long-Horizon Language Agents

CALM将记忆有效期、冲突与依赖信号纳入生命周期治理，并按查询时间适用性准入，在LongMemEval-S和LoCoMo上领先。

[阅读原文](https://arxiv.org/abs/2610.38573)

## 内容

arXiv:2610.38573v1 Announce Type: new
Abstract: A memory can be outdated for present-day reasoning yet indispensable for reconstructing the past. Relevance-based retrieval overlooks this tension: semantic relevance, evidence-grounded validity, and query-specific eligibility are distinct. We propose CALM, a conflict-aware lifecycle memory governance framework that decouples persistent memory preservation from query-time admission. CALM converts heterogeneous records into evidence-grounded memory cells, updates validity and lifecycle states using support, conflict, and dependency signals, and admits query-appropriate evidence through training-free or learned gating informed by temporal applicability. Across LongMemEval-S and LoCoMo with Qwen and GPT backbones, CALM outperforms state-of-the-art baselines, achieving the best overall accuracy. Compared with simple filtering and reranking, query-conditioned admission further improves evidence selection. Conflict-blocking and robustness analyses show CALM suppresses erroneous retrieved memories while retaining useful evidence. Historical-reconstruction experiments demonstrate that preserving superseded records supports accurate earlier-state reasoning without compromising current-state answers.
