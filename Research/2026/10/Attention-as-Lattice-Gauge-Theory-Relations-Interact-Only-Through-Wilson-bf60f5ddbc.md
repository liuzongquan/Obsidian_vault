---
title: "Attention as Lattice Gauge Theory: Relations Interact Only Through Wilson Loops"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37656"
tags: ["Wilson环", "规范场", "关系推理"]
---

# Attention as Lattice Gauge Theory: Relations Interact Only Through Wilson Loops

论证注意力中关系仅通过Wilson环交互，推导holonomy注意力形式并在稀疏图上免训练推断关系。

[阅读原文](https://arxiv.org/abs/2610.37656)

## 内容

arXiv:2610.37656v1 Announce Type: cross
Abstract: Relations compose through the entity they share - Alice is Bob's mother and Bob is Carol's father, so Alice is Carol's grandmother - and the order matters, since a father's mother is not a mother's father; verifying a composed relation means closing the loop. We show that if each entity's coordinate frame may be rotated independently (per-entity frame freedom), three things follow. In the pure-gauge sector, relations that share no cycle cannot interact at all. The only gauge-invariant score of a triangle is a class function of its holonomy $H = T\_{ij} T\_{jk} T\_{ki}$ - a Wilson loop. And the only equivariant update of an edge is $U = \Psi(H)\, T\_{ij}$ with $\Psi$ conjugation-equivariant. Edge attention by Wilson loops is therefore not one design among many but the unique form the symmetry permits. Three communities hold pieces of this form: the commuting-operator embeddings of knowledge graphs are its abelian (commuting) sector; AlphaFold's triangle update and the Edge Transformer have its shape - an edge updated through the third vertex - without its constraints; and lattice QCD builds it equivariantly on lattices. We instantiate the equivariant sub-family on general relational graphs as holonomy attention. With no training and composition alone, it infers unobserved $S\_4$ relations on sparse graphs at 0.88 with a fifth of the edges corrupted, at or slightly below specialist synchronization algorithms, where every commutative architecture is capped at 0.083; its holonomy score flags corrupted triangles at AUC 0.99 where commuting scores are capped at 0.76 by a second selection rule, and it separates clusters without labels.
