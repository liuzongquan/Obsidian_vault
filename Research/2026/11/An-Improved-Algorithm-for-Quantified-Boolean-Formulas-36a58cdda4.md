---
title: "An Improved Algorithm for Quantified Boolean Formulas"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10633"
tags: ["QBF", "记忆化搜索", "1.685^m"]
---

# An Improved Algorithm for Quantified Boolean Formulas

提出基于记忆化搜索的QBF算法，复杂度改进至1.685^m·poly(n)。

[阅读原文](https://arxiv.org/abs/2611.10633)

## 内容

arXiv:2611.10633v1 Announce Type: cross
Abstract: Quantified Boolean formula (QBF), the quantified version of Boolean satisfiability (SAT), is a fundamental problem in constraint solving. Due to the $\mathsf{PSPACE}$-complete nature of QBF, designing theoretically efficient QBF algorithms is much harder and receives less attention in academia. In this work, we present a new algorithm based on memoized search, which solves QBF with $n$ variables and $m$ clauses in $1.685^m\cdot\text{poly}(n)$ time and space. This is the first improvement over the $1.709^m\cdot\text{poly}(n)$ bound by Williams in over 20 years. Our technique is based on the minimum vertex cover of the conflict graphs, which was proposed to study the parameterized complexity of SAT. We extend this idea to QBF and further show that QBF is slicewise polynomial-time solvable using this parameter.
