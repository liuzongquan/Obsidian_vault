---
title: "Automated Theorem Generation in First-Order Logic by Construction from Triangular Standard Contradictions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00269"
tags: ["自动定理生成", "一阶逻辑", "标准矛盾"]
---

# Automated Theorem Generation in First-Order Logic by Construction from Triangular Standard Contradictions

基于三角标准矛盾构造极小不可满足子句集，生成无需额外证明即正确的定理。

[阅读原文](https://arxiv.org/abs/2611.00269)

## 内容

arXiv:2611.00269v1 Announce Type: new
Abstract: Automated theorem generation (ATG) seeks to construct new theorems rather than merely prove given conjectures. Existing approaches typically generate candidate statements that require subsequent proof or formal verification. We propose a constructive framework for ATG in first-order logic based on triangular standard contradictions. The method constructs minimally unsatisfiable clause sets from selected first-order literals, then forms theorems by retaining some clauses as premises and taking the negation of one clause, or a conjunction of clauses, as the conclusion. Minimal unsatisfiability ensures that the remaining premises are satisfiable, avoiding trivial inference by explosion, while unsatisfiability of the full set guarantees the resulting entailment. Theorems are therefore correct by construction, without a separate proof procedure for each instance. Extending the previously developed $\Delta\_1$ generator, we introduce seven methods, $\Delta\_2$--$\Delta\_8$, forming a unified family of eight theorem-generation methods. Four generators, $\Delta\_1$--$\Delta\_4$, have been implemented and released. We also formulate a general $\Delta$-class method encompassing the family. Combinatorial analysis demonstrates the capacity to generate large numbers of distinct theorems systematically. This framework offers a principled foundation for automated theorem discovery and the construction of logically guaranteed knowledge.
