---
title: "DeFAb: A Dataset for Grounded Scientific Discovery through Defeasible Abduction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.18557"
tags: ["DeFAb", "可废止溯因", "基因本体"]
---

# DeFAb: A Dataset for Grounded Scientific Discovery through Defeasible Abduction

发布基于基因本体的DeFAb数据集与符号验证框架，用于研究科学理论的可废止修正与例外范围。

[阅读原文](https://arxiv.org/abs/2606.18557)

## 内容

arXiv:2606.18557v2 Announce Type: replace
Abstract: A theory can accommodate a counterexample by adding an exception. The harder problem is deciding how far the exception should extend and which predictions should survive. We present DeFAb, a dataset and symbolic verification framework built from curated biological knowledge in the Gene Ontology. Models fill gaps in a theory or propose exceptions to its rules. A verifier checks the consequences of each edit, allowing different solutions to receive credit. Simple symbolic repairs solve all 336 tasks in the released evaluation panel. This result exposes a limitation of the revision test. An exception tied to one entity can succeed without identifying a pattern that applies to other cases. We develop a contextual task that requires an exception to reach the relevant cases and preserve predictions elsewhere. Two planned studies compare training with verified and rejected examples, and revision with and without feedback about consequences. DeFAb makes the scope of a proposed explanation testable, providing a controlled step toward studying theory revision in scientific reasoning.
