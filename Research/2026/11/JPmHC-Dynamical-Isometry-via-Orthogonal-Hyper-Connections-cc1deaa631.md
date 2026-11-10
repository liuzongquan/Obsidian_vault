---
title: "JPmHC Dynamical Isometry via Orthogonal Hyper-Connections"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.18308"
tags: ["超连接", "动态等距", "JPmHC"]
---

# JPmHC Dynamical Isometry via Orthogonal Hyper-Connections

提出JPmHC，用正交混合器与流形约束保持Transformer超连接的雅可比谱稳定。

[阅读原文](https://arxiv.org/abs/2602.18308)

## 内容

arXiv:2602.18308v3 Announce Type: replace-cross
Abstract: The hyper-connection paradigm separates the skip-connections of transformers into $n$ parallel streams on which a linear mixer acts.
Constraining the mixer to bistochastic matrices has proven effective in preventing gradient explosion but risk collapsing onto low-rank configurations, limiting expressivity.
We therefore propose JPmHC (Jacobian-spectrum Preserving manifold-constrained Hyper-Connections).
Our framework triages manifold constraints by computing the Jacobian singular spectrum of the end-to-end network in the mean-field limit and their spectral stability. It consists of: (i) an operator-valued free-probability library that predicts the Jacobian singular spectrum; (ii) an orthogonal mixer computed by a fixed-point Cayley iteration, which enables dynamical isometry; (iii) implicit differentiation of the Sinkhorn projection of the bistochastic baseline, with $O(1)$ backward operations; and (iv) a sensitivity theory giving the training budget before a bistochastic mixer collapses.
The library is written in Lean, which certifies the mathematics and the algorithms.
We validate JPmHC with TRM on ARC-AGI and nano-GPT on FineWeb-Edu: the theory predicts spectral collapse for TRM and stability for nano-GPT as observed in our experiments.
