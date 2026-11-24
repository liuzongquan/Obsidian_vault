---
title: "FlowPlan-G2P: A Structured Generation Framework for Transforming Scientific Papers into Patent Descriptions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.02589"
tags: ["FlowPlan-G2P", "专利生成", "概念图"]
---

# FlowPlan-G2P: A Structured Generation Framework for Transforming Scientific Papers into Patent Descriptions

提出FlowPlan-G2P，从论文构建发明概念图并分节生成专利描述，专家合规评分4.7对1.5。

[阅读原文](https://arxiv.org/abs/2601.02589)

## 内容

arXiv:2601.02589v5 Announce Type: replace-cross
Abstract: Researchers routinely publish inventions as scientific papers, yet turning them into patent descriptions remains difficult because statutory enablement demands rigid, legally structured disclosure. Prior patent drafting methods either assume patent-native inputs such as claims or generate sections from outline chunks via local retrieval without an explicit document-level representation of technical dependencies. We propose FlowPlan-G2P, a graph-mediated framework that (1) induces a directed concept graph of invention elements and functional relations, (2) partitions it into ordered section subgraphs scored by connectivity, homogeneity, and domain-constraint penalties, and (3) synthesizes patent descriptions using section-specific drafting strategies. On Pap2Pat-EvalGold, Zero-Shot achieves the highest BERTScore at 0.87 yet receives only 1.5 out of 5 on expert legal compliance compared to 4.7 for FlowPlan-G2P, where lexical overlap and expert ratings rank systems in opposite order. Under expert-aligned Pat-DEVAL evaluation, open-weight Llama-4-Scout with \textsc{FlowPlan-G2P} reaches an overall score of 4.3 compared to 2.3 for Few-Shot Sonnet-4.5. We release our code publicly at https://github.com/repoofideas/flowplan\_g2p.
