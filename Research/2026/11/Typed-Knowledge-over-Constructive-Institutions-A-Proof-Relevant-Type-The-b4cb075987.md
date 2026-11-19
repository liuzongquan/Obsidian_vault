---
title: "Typed Knowledge over Constructive Institutions: A Proof-Relevant Type Theory for Verified Science"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.15108"
tags: ["类型论", "科学验证", "形式化"]
---

# Typed Knowledge over Constructive Institutions: A Proof-Relevant Type Theory for Verified Science

提出Eigenius验证型科学知识基底的类型论基础，含见证式证明无关性、可强制转换子类型判定与Lean 4机械化元理论。

[阅读原文](https://arxiv.org/abs/2611.15108)

## 内容

arXiv:2611.15108v3 Announce Type: replace-cross
Abstract: Mathematical proof assistants such as Coq, Agda, and Lean 4 build proof irrelevance into definitional conversion ($p \equiv q$ for $p, q : P$ with $P : Prop$), erasing which derivation established a theorem. While natural for mathematics over fixed axioms, judgmental proof irrelevance is incompatible with verified scientific stores, which must inspect and compare independent derivations of a claim to assess consilience and compute counterfactual retractions when an assay, reagent, or model is invalidated. Moreover, combining definitional proof irrelevance with subsingleton elimination breaks normalization and makes algorithmic conversion non-transitive.
We present the type-theoretic and institutional foundations of Eigenius, a verified knowledge substrate for science. First, we formulate a dependent kernel with cumulative universes ($Prop, Set, Type\_k$), impredicative $Prop$, inductive families with index-forced subsingleton elimination, and intensional identity types, where definitional equality $\equiv$ is untyped joinability under an orthogonal CRS and proof irrelevance is a witnessed axiom ($irrel : \Pi P{:}Prop.\,\Pi p,q{:}P.\,Id\,P\,p\,q$). Second, we unify universe cumulativity, $\Pi$-covariant subtyping, and ontology class inclusions in a coercion-free subsumption judgment whose bidirectional fragments ($\mathcal{K}\_0, \mathcal{K}\_1$) satisfy subject reduction, compile to unification-free checkers ($\mathcal{A}\_0, \mathcal{A}\_1$), and match declarative typing. Third, we organize external verifiers into a three-level institutional hierarchy with explicit axiom policies (Adopt, Discharge, Relativize), internalize a justification logic with Why-provenance support $supp(j,P)$, and embed Cooper's Type Theory with Records (TTR) for open-world knowledge graphs. Finally, we prove consistency in Grothendieck universes and mechanize the metatheory in Lean 4 with zero sorry axioms.
