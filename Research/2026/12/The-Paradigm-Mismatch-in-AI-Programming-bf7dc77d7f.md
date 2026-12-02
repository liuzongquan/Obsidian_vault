---
title: "The Paradigm Mismatch in AI Programming"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00410"
tags: ["AI编程", "范式错配", "OOP"]
---

# The Paradigm Mismatch in AI Programming

分析AI编程中的范式错配：需求跨对象而OOP代码按对象组织，导致生成脆弱。

[阅读原文](https://arxiv.org/abs/2612.00410)

## 内容

arXiv:2612.00410v1 Announce Type: cross
Abstract: Large language models (LLMs) and agentic coding tools have revived the vision of synthesizing software directly from requirements. Yet large-scale industrial experiments yield systems that remain brittle and hard to evolve. We argue that many of these difficulties stem from a \emph{paradigm mismatch}. Functional requirements are often \emph{inter-object}: scenarios in which several entities collaborate. In object-oriented programming (OOP), code is \emph{intra-object}: each class specifies one entity's complete behavior across all scenarios. To generate OOP code, an LLM must split each scenario across classes, an error-prone design task whose decisions are too many and come too fast for the developer to review. Better models will make fewer errors, but they cannot skip this task, because the target paradigm, not the model, demands it. We trace how five bodies of work, each examining a different part of AI-driven development, converge on this translation challenge: the specification, the model's reasoning, the generated code, its documentation, and human review. Through an illustrative example, we identify four resulting limitations: amplified over-specification, unmanageable cross-cutting concerns, loss of comprehension, and concealed hallucinations. We conclude with directions for mitigating the mismatch.
