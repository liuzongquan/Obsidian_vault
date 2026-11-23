---
title: "GRACE: Controlled Evidence Interventions for Diagnosing and Improving Knowledge Integration in GraphRAG"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27350"
tags: ["GRACE", "GraphRAG", "证据干预"]
---

# GRACE: Controlled Evidence Interventions for Diagnosing and Improving Knowledge Integration in GraphRAG

论文提出GRACE基准，对证据子图施加四类受控干预诊断GraphRAG失败来源，并给出QCFSE-SA将断链状态准确率由55.41%提升至67.85%。

[阅读原文](https://arxiv.org/abs/2611.27350)

## 内容

arXiv:2611.27350v1 Announce Type: new
Abstract: GraphRAG combines a language model's parametric knowledge with retrieved graph evidence, yet aggregate accuracy cannot show whether failures stem from missing paths, distractors, or conflicts with model knowledge. We introduce GRACE, a benchmark built by executing LC-QuAD 2.0 queries over Wikidata and applying four controlled interventions to each evidence subgraph: severing a support path, adding type-compatible distractors, attaching high-degree hubs, and replacing the supported answer with a counterfactual entity. Questions and option positions remain fixed across the five states. The validated benchmark contains 4,028 questions and 20,140 question-graph pairs. These comparisons reveal that question-only routing cannot distinguish evidence states, while relevance guidance can improve answerable states yet hurt when the support path is severed: relevant facts may not jointly suffice to answer. We propose QCFSE-SA, which combines typed local attention, global graph attention, and question-conditioned evidence guidance with a calibrated graph-support gate. With the factual context and generator held fixed, it improves controlled-state accuracy from 57.17% to 62.78% (+5.61 points; question-clustered 95% CI [+5.04, +6.17]) and broken-state accuracy from 55.41% to 67.85%. Over-abstention on semantic distractors remains an open challenge.
