---
title: "PrimAsm: A Benchmark and Learning Framework for Primitive Geometric Constraint Prediction in CAD Assembly"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03120"
tags: ["CAD装配", "几何约束", "GeCoNet"]
---

# PrimAsm: A Benchmark and Learning Framework for Primitive Geometric Constraint Prediction in CAD Assembly

发布88.4万零件与180万约束的PrimAsm基准，并提出GeCoNet预测装配几何约束。

[阅读原文](https://arxiv.org/abs/2612.03120)

## 内容

arXiv:2612.03120v1 Announce Type: cross
Abstract: In parametric CAD, assembly intent is specified through primitive geometric constraints, such as coincident and concentric relations between boundary-representation (B-Rep) entities. Existing learning-based assembly methods predict either global part poses or joint or mate labels, rather than primitive relations between specific B-Rep entities used by geometric constraint solvers. We introduce primitive geometric constraint prediction}, a structured task that takes two B-Rep parts in their local coordinate systems, without access to their assembled relative pose, and predicts a set of typed cross-part face-pair constraints with associated alignment attributes. We construct PrimAsm, a large-scale benchmark comprising 884K CAD part instances exported to STEP and 1.8M native, designer-authored inter-part constraints across seven primitive types. We further propose GeCoNet, which combines a topology-aware B-Rep encoder, a learned type-agnostic Top-$K$ face proposal, and a type-aware relational decoder to predict constraint types and associated alignment attributes for candidate cross-part face pairs. On the face-level evaluation track of PrimAsm, GeCoNet with AAGNet achieves 73.02% recall and 54.48% CoverAcc. At inference, GeCoNet is nearly unaffected by independent rotations of the input parts and degrades only modestly under additional random translations, without retraining or fine-tuning.
