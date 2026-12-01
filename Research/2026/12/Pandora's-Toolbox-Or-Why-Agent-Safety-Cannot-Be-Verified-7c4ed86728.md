---
title: "Pandora's Toolbox Or Why Agent Safety Cannot Be Verified"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25325"
tags: ["Agent安全", "不可判定", "PSPACE"]
---

# Pandora's Toolbox Or Why Agent Safety Cannot Be Verified

证明LLM加通用计算设备的Agent安全不可判定，有限约束下仍是PSPACE完全。

[阅读原文](https://arxiv.org/abs/2611.25325)

## 内容

arXiv:2611.25325v2 Announce Type: replace
Abstract: Present artificial intelligence agents are constructed by means of a coupling between a fixed language model with a general computing device. We show that this coupling makes safety undecidable. In particular, we show that given some dangerous program, no algorithm can predict whether an agent will run such a program that is semantically equivalent. In general, guardrails, blacklists, whitelists and certifications can only lead to imperfect safety solutions. Under finite constraints (bounded context, values and running time) safety is decidable but still intractable. Specifically, the problem is $\mathsf{PSPACE}$-complete even when the description of the agent is known. Finally, safety is not a compositional property, i.e., agents that can be proven safe on their own can still produce unsafe behavior when grouped together. We also discuss relaxed notions of safety that could be used in practice.
