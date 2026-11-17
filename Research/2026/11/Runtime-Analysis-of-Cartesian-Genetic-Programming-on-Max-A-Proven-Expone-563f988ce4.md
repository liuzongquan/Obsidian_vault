---
title: "Runtime Analysis of Cartesian Genetic Programming on Max: A Proven Exponential Speedup"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.16013"
tags: ["笛卡尔遗传编程", "运行时分析", "指数加速"]
---

# Runtime Analysis of Cartesian Genetic Programming on Max: A Proven Exponential Speedup

证明(1+1) CGP在Max问题上期望运行时间为O(log^9 n)，相较树式GP实现指数加速。

[阅读原文](https://arxiv.org/abs/2611.16013)

## 内容

arXiv:2611.16013v2 Announce Type: replace-cross
Abstract: Genetic Programming (GP) is a search paradigm inspired from natural evolution for the automated discovery of expressions, functions, and computer programs. Cartesian GP (CGP) is a flavor of GP that uses a graph-based model to encode candidate programs, as contrasted to the conventional Tree-based GP (TGP). Since its inception two decades ago, CGP has predominantly been analyzed empirically, thus little is known regarding its theoretical performance guarantees. This paper analyzes CGP for the Max problem, which has been only rigorously studied for TGP with a proven expected runtime superlinear in the optimal program length $n$. We prove that the expected time for the ($1$+$1$) CGP employing common mutation operators to evolve an equivalent optimal of the same output is polylogarithmic in $n$, specifically at most $O(\log^9{n})$. This is remarkable, as it shows an exponential speedup by switching to CGP. Our results shed light on the benefit and the compactness of the graph-based representation for programs, and on how CGP can navigate its search and fitness spaces efficiently. This is a first proven performance guarantee for CGP on an established benchmark problem. Experiments complement our theoretical findings.
