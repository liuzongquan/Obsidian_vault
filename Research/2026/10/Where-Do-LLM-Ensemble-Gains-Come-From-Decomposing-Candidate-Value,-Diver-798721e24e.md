---
title: "Where Do LLM Ensemble Gains Come From? Decomposing Candidate Value, Diversity, and Aggregation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18786"
tags: ["LLM集成", "候选增益分解", "参照控制"]
---

# Where Do LLM Ensemble Gains Come From? Decomposing Candidate Value, Diversity, and Aggregation

在四种匹配条件下分解LLM集成的候选增益CIV，发现增益解释取决于所选参照控制，MultiHopRAG上重复实验的Rep为-8.33个百分点。

[阅读原文](https://arxiv.org/abs/2610.18786)

## 内容

arXiv:2610.18786v1 Announce Type: cross
Abstract: LLM ensemble gains are often measured against a single baseline, but the value attributed to additional candidates can change with the comparison used. We study an LLM aggregator under four matched conditions: Direct (no candidates), Single-slot (one candidate in a multi-slot interface), Duplicate (one candidate repeated), and Multi-candidate (separately generated candidates). Under either non-diverse control, overall candidate gain (CIV) splits algebraically into an additional-candidate contrast (DSV) and a candidate-context contrast (CCV); the split, but not CIV, depends on the chosen control. On MultiHopRAG model diversity (k=2), the repetition gap Rep=-8.33 pp [-13.25, -3.75] quantifies the difference between gains measured against Duplicate and Single-slot. On a matched FRAMES stronger-panel extension (n=200, k=3, aggregator output limit 4096), paired Delta Rep=+9.67 pp [+6.00, +13.50]; within panels, Rep changes sign (original -6.33; stronger +3.33). In FRAMES evidence aggregation, candidate-context contrasts remain strongly negative under both non-diverse controls. Our results show why ensemble evaluations should state the reference control before attributing gains to additional candidates.
