---
title: "Path Grammars: Separating Surface Order from Structure in Incremental Syntax"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 71
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06231"
tags: ["Path Grammars", "增量句法", "线性索引"]
---

# Path Grammars: Separating Surface Order from Structure in Incremental Syntax

提出Path Grammars重写系统，将表层顺序与结构分离，并证明其语言为线性索引语言。

[阅读原文](https://arxiv.org/abs/2612.06231)

## 内容

arXiv:2612.06231v1 Announce Type: new
Abstract: Human sentence processing is incremental, but phrase-structure grammars are usually given a semantics in which the order of rule applications plays no role. In this paper we introduce Path Grammars, a family of rewriting systems in which derivations follow a stack-controlled path traversing a phrase-structure tree from left to right. At each branching node, one child expands immediately while its right sister waits on a control stack, emitting words in surface order and maintaining a connected partial tree throughout. We prove that basic Path Grammars derive exactly the unlabelled derivation trees of context-free grammars. Extending the item structure with slashed categories (carrying filler terms) and LINK structures inspired by Dynamic Syntax enriches the assigned syntactic structures while preserving context-freeness and cubic-time recognition. Letting a slashed category carry a stack of pending fillers makes the formalism mildly context-sensitive: its languages are linear indexed languages, recognisable in polynomial time, and it generates cross-serial dependencies, as in Swiss German, with every argument placed in its canonical position. The crossing arises from the interaction between the filler stack and the control stack. The correspondence theorems, the incrementality results, the linear indexed upper bound and the cross-serial example are mechanised in the Rocq proof assistant.
