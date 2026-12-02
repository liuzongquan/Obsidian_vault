---
title: "First-Order Modal Logic in HOL: Deep and Shallow Embeddings with Automated Faithfulness (Extended Preprint)"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.10880"
tags: ["模态逻辑", "Isabelle/HOL", "形式化嵌入"]
---

# First-Order Modal Logic in HOL: Deep and Shallow Embeddings with Automated Faithfulness (Extended Preprint)

在Isabelle/HOL中实现一阶模态逻辑的深嵌入与浅嵌入，并机化下行Löwenheim-Skolem定理支撑faithfulness证明。

[阅读原文](https://arxiv.org/abs/2607.10880)

## 内容

arXiv:2607.10880v3 Announce Type: replace
Abstract: We extend, in Isabelle/HOL, the deep-and-shallow embedding methodology of our prior work from propositional to first-order modal logic (FML) with constant-domain Kripke semantics. Three embeddings of FML into classical higher-order logic (HOL) are provided side by side: a deep embedding, a heavyweight maximal-shallow embedding, and a lightweight minimal-shallow embedding. The minimal-shallow embedding is presented as an Isabelle/HOL locale, parametrised by an accessibility relation, a world-indexed interpretation, a universe of worlds, and a variable assignment; the locale form admits a global faithfulness theorem, stating that quantifying over all minimal-shallow interpretations recovers exactly deep validity.
A central technical contribution is a mechanisation, for FML under constant-domain Kripke semantics, of the (countable) downward L\"owenheim-Skolem theorem, which underpins the automation of our faithfulness proof between the deep and minimal-shallow embeddings. Deploying it inside an extension of the minimal-shallow locale resolves the surjectivity problem that arises against an uncountable domain of individuals - where the locale's variable assignment, having countable domain V = nat, cannot be surjective onto the domain - and thereby yields faithfulness over the full domain. The construction saturates the individual domain and the world universe simultaneously, so it applies to arbitrary, possibly uncountable, domains of both individuals and worlds.
Since prior work treats only propositional logics, with quantification at most over truth values, we develop here the substitution machinery (free/bound-variable predicates, the fresh-variable function, capture-avoiding substitution, alphabetic renaming, the substitutability predicate, the substitution lemma, and size-based induction principles) needed for the first-order quantifiers.
