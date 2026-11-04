---
title: "SLogic: Subgraph-Informed Logical Rule Learning for Knowledge Graph Completion"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.00279"
tags: ["SLogic", "知识图谱补全", "逻辑规则"]
---

# SLogic: Subgraph-Informed Logical Rule Learning for Knowledge Graph Completion

提出按查询子图给逻辑规则打分的知识图谱补全框架SLogic，可生成查询相关的可读规则。

[阅读原文](https://arxiv.org/abs/2510.00279)

## 内容

arXiv:2510.00279v4 Announce Type: replace-cross
Abstract: Logical rule-based methods offer an interpretable approach to knowledge graph completion (KGC) by capturing compositional relationships in the form of human-readable inference rules. While existing logical rule-based methods learn rule confidence scores, they typically assign a global weight to each rule schema, applied uniformly across the graph. This is a significant limitation, as a rule's importance often varies depending on the specific query instance. To address this, we introduce SLogic (Subgraph-Informed Logical Rule learning), a novel framework that assigns query-dependent scores to logical rules. The core of SLogic is a context-aware scoring function. This framework is in line with the specificity principle in commonsense reasoning. This function determines the importance of a rule by analyzing the subgraph locally defined by the query's head entity, thereby enabling a differentiated weighting of rules specific to their local query contexts. Extensive experiments on benchmark datasets show that SLogic achieves competitive performance among rule-based methods. It also generates query-dependent, human-readable logical rules that serve as explicit explanations for its inferences.
