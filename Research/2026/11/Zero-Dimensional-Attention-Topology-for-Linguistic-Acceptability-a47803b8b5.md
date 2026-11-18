---
title: "Zero-Dimensional Attention Topology for Linguistic Acceptability"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22312"
tags: ["注意力拓扑", "CoLA", "持续同调"]
---

# Zero-Dimensional Attention Topology for Linguistic Acceptability

研究将BERT注意力图的零维持久同调表示用于语言可接受性分类，未显示优于简单注意力统计。

[阅读原文](https://arxiv.org/abs/2611.22312)

## 内容

arXiv:2611.22312v1 Announce Type: new
Abstract: Topological summaries of Transformer attention provide sentence representations for linguistic acceptability classification. We examine a zero-dimensional persistent-homology ($H\_0$) representation that summarizes minimum-spanning-tree merge values from 144 symmetrized BERT attention graphs into 1,440 features. The retrospective evaluation uses 8,517 downstream training sentences and 521 in-domain and 497 out-of-domain CoLA validation sentences after data-integrity filtering. The recorded out-of-domain Matthews correlation coefficients are 0.438 for the topological representation and 0.508 for attention statistics, compared with 0.545 for BERT. Attention-feature results are retained aggregate measurements; BERT predictions are rescored and length controls are refitted from the accompanying records. Analytical results show that the representation retains token-count information and discards a class of directional attention differences. Source resampling of BERT predictions also demonstrates the sensitivity of uncertainty estimates to the sampling unit. The reported results do not demonstrate a predictive advantage for this fixed topological representation over simpler attention summaries. They identify representation properties and evaluation controls relevant to subsequent studies of attention topology.
