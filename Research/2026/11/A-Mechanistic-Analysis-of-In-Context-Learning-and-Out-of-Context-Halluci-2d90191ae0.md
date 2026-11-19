---
title: "A Mechanistic Analysis of In-Context Learning and Out-of-Context Hallucination"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24000"
tags: ["ICL", "OOC幻觉", "机制分析"]
---

# A Mechanistic Analysis of In-Context Learning and Out-of-Context Hallucination

从动态上下文功能角色统一分析上下文学习与越上下文幻觉，提出角色效应分解并做因果验证。

[阅读原文](https://arxiv.org/abs/2611.24000)

## 内容

arXiv:2611.24000v1 Announce Type: cross
Abstract: Large language models can infer and follow specific rules through in-context learning (ICL), yet may fail to remain faithful to provided evidence, giving rise to out-of-context (OOC) hallucination. Existing work has largely investigated the underlying mechanisms of ICL and OOC hallucination along separate lines. However, this separation obscures the mechanistic basis for these seemingly opposing outcomes. In this work, we study this contrast through the unified view of functional roles in dynamic context. The key observation is that role information can be internally represented without reliably constraining output. We derive a first-order decomposition to characterize the role effect, showing that its substantial influence depends on two necessary conditions, namely sufficient contribution magnitude and coherent signed aggregation. Causal analysis further shows that role span contributions affect key token choices involving response structure, content selection, and factual values. We further show that role-consistent choices depend on sufficient role span support at these key decisions, while failing choices can be reversed when this support overcomes the deficit. These findings support a common mechanistic view of ICL and OOC hallucination: each functional role defines the pattern of output decisions over which role span contributions must remain effective, and differences in this organization account for the seemingly opposing outcomes.
