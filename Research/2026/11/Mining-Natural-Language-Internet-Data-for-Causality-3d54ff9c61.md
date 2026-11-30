---
title: "Mining Natural Language Internet Data for Causality"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37077"
tags: ["因果声明", "知识图谱", "Reddit"]
---

# Mining Natural Language Internet Data for Causality

从Reddit r/science的80余万条标题构建含19.8万条因果与反因果关系的分层因果声明图，并保留文本溯源。

[阅读原文](https://arxiv.org/abs/2611.37077)

## 内容

arXiv:2611.37077v1 Announce Type: new
Abstract: Observational data alone often cannot distinguish between competing causal structures. Background knowledge can help constrain causal discovery and inform the formulation and evaluation of causal hypotheses. Much of this knowledge, however, is expressed in natural language, where causal relationships are reported as claims rather than established facts. Such claims may be incomplete, conflicting, and expressed at different levels of specificity. We introduce a large-scale hierarchical graph of causal claims that makes this information accessible without imposing a single causal model. We propose a modular pipeline for constructing the graph from 807335 submission titles from Reddit's r/science community. The pipeline extracts causal claims and counterclaims, canonicalizes event descriptions into self-contained representations, and organizes related events hierarchically at different levels of abstraction. Each claim retains its textual provenance, allowing assertions to be traced to their sources. The resulting graph contains 198641 causal and countercausal relationships across scientific domains. We evaluate the quality of extraction, canonicalization, and hierarchical organization. By making reported causal relationships retrievable and comparable while preserving disagreement and provenance, the graph provides a basis for acquiring candidate background knowledge, investigating competing causal hypotheses, and developing methods for reasoning over incomplete or conflicting causal information.
