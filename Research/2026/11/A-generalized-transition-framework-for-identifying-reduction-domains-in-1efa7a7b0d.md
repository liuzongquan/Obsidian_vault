---
title: "A generalized transition framework for identifying reduction domains in non-binary constituency parsing"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12020"
tags: ["成分句法分析", "非二叉", "转移系统"]
---

# A generalized transition framework for identifying reduction domains in non-binary constituency parsing

论文扩展分隔符引导的自底向上构造，给出覆盖自顶向下、中序与自底向上的统一转移框架并证明可靠完备，PTB与CTB上标注准确率相当。

[阅读原文](https://arxiv.org/abs/2611.12020)

## 内容

arXiv:2611.12020v1 Announce Type: new
Abstract: Direct non-binary constituency parsing must identify an ordered sequence of children at each phrase-level reduction. We extend our earlier delimiter-guided bottom-up construction to a common calculus for top-down, in-order, and bottom-up parsing. At reduction, the rightmost delimiter marks the left boundary, the nonterminal marker supplies the mother label, and the completed items in the delimited segment determine the children and arity. We use a stack invariant to prove soundness and completeness and derive the exact length of the static oracle's action sequence. A projection-and-lifting theorem shows that each delimiter-guided system and its canonical counterpart generate the same set of trees under both the structural and grammar-licensed transition relations. In controlled experiments on PTB and CTB, the delimiter-guided parsers achieve similar labeled accuracy to their canonical counterparts across all traversal orders. For bottom-up parsing, delimiter guidance reduces the number of action classes and increases the number of supervised decisions per tree.
