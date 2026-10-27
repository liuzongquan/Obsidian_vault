---
title: "Detecting Differences Is Not Understanding Structure: Large Language Models Fail at Graph Isomorphism"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.09484"
tags: ["图同构", "结构推理", "置换不变性"]
---

# Detecting Differences Is Not Understanding Structure: Large Language Models Fail at Graph Isomorphism

发现LLM在图同构检测上的高准确率在节点标签置换后被破坏，说明其依赖模式而非拓扑结构推理。

[阅读原文](https://arxiv.org/abs/2606.09484)

## 内容

arXiv:2606.09484v2 Announce Type: replace
Abstract: Large language models (LLMs) have shown impressive performance on diverse reasoning tasks, yet their capacity for structural reasoning in graphs remains unclear. We investigate whether LLMs can genuinely understand graph isomorphism -a fundamental problem in graph theory. While LLMs achieve near-perfect accuracy on isomorphism detection, we show this performance is illusory. When identical graphs are presented with permuted node labels, LLMs fail to identify their isomorphism. This finding suggests that LLMs exploit patterns rather than reasoning about abstract graph structure. Since permutation invariance is a fundamental requirement for valid structural reasoning, these results indicate that success on graph reasoning benchmarks should not be interpreted as evidence of genuine topological understanding.
