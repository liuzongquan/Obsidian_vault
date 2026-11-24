---
title: "Typed Knowledge over Constructive Institutions: A Proof-Relevant Type Theory for Verified Science"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.15108"
tags: ["构造性机构", "证明相关性类型论", "科学溯源"]
---

# Typed Knowledge over Constructive Institutions: A Proof-Relevant Type Theory for Verified Science

提出保留证明溯源的依赖类型论内核Eigenius，并在Lean 4中机械化元理论。

[阅读原文](https://arxiv.org/abs/2611.15108)

## 内容

arXiv:2611.15108v4 Announce Type: replace-cross
Abstract: Proof-assistant kernels with strict propositions---Lean 4, Agda's Prop, and Coq/Rocq's SProp---build proof irrelevance into conversion ($p \equiv q$ for $p, q : P$), equating all derivations of a theorem. While natural for pure mathematics, judgmental proof irrelevance breaks provenance in verified scientific stores, where predicates, refinements, and institutional maps must distinguish independent derivations for consilience and counterfactual retraction; with subsingleton elimination, it also breaks normalization and algorithmic transitivity.
We present the type-theoretic and institutional foundations of Eigenius, a kernel for provenance-preserving scientific stores. First, we formulate a dependent kernel with cumulative universes (Prop, Set, $\mathsf{Type}\_k$ for $k \ge 1$), impredicative Prop, inductive families with index-forced subsingleton elimination, and intensional identity types: conversion $\equiv$ is untyped orthogonal-CRS joinability, while proof irrelevance is a witnessed axiom ($\mathsf{irrel} : \Pi P:\mathsf{Prop}.\,\Pi p,q:P.\,\mathsf{Id}\,P\,p\,q$). Second, coercion-free subsumption unifies cumulativity, $\Pi$-covariant subtyping, and ontology inclusions; its bidirectional fragments ($\mathcal{K}\_0, \mathcal{K}\_1$) satisfy subject reduction, match declarative typing, and compile to heuristic-free checkers ($\mathcal{A}\_0, \mathcal{A}\_1$) sound and complete relative to strong normalization. Third, we link external verifiers via constructive institutions (Adopt, Discharge, Relativize), internalize justification logic with Why-provenance $\mathsf{supp}(j,P)$, and type open-world knowledge graphs via TTR. Finally, we prove consistency in Grothendieck universes and mechanize the metatheory in Lean 4 with zero sorry.
