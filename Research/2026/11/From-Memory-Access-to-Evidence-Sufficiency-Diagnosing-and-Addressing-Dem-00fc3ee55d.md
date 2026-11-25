---
title: "From Memory Access to Evidence Sufficiency: Diagnosing and Addressing Demand--Evidence Misalignment"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32088"
tags: ["BiDE-Mem", "长期记忆", "证据充分性"]
---

# From Memory Access to Evidence Sufficiency: Diagnosing and Addressing Demand--Evidence Misalignment

BiDE-Mem将问题表示为类型化需求以对齐证据，LongMemEval达91.80%。

[阅读原文](https://arxiv.org/abs/2611.32088)

## 内容

arXiv:2611.32088v1 Announce Type: new
Abstract: Long-term memory retrieval often returns query-relevant records, but relevance does not guarantee sufficient evidence: answering requires a set of records that jointly satisfies a question's factual, relational, temporal, and state constraints. We study this demand--evidence misalignment through MemPath, an interventional framework that diagnoses failures in memory access, demand coverage, and evidence utilization. Guided by this diagnosis, we propose BiDE-Mem, which represents questions as typed demands and uses them to guide retrieval and evidence organization. We formalize demand--evidence support; in the evaluated compact path, it is conveyed through provenance-aware evidence organization and Reader guidance rather than a separate generative four-state verification step. On LoCoMo, BiDE-Mem improves accuracy by 6.23 percentage points over Mnemis; on LongMemEval, it achieves 91.80%, with strong multi-hop and temporal performance. Supplementary Qwen-Reader evaluations place it first among seven systems on LoCoMo and LongMemEval-S under two judging protocols. Ablations and evidence-level analyses show that demand representation, retrieval, and evidence presentation each contribute to answer quality.
