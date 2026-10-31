---
title: "AtomSteer: Test-Time Constraint Steering for Atomistic Generative Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38517"
tags: ["AtomSteer", "原子生成", "约束引导"]
---

# AtomSteer: Test-Time Constraint Steering for Atomistic Generative Models

提出AtomSteer在采样时施加晶体/分子约束，提升空间群覆盖与立体化学准确性。

[阅读原文](https://arxiv.org/abs/2610.38517)

## 内容

arXiv:2610.38517v1 Announce Type: cross
Abstract: Diffusion and flow matching models offer scalable approaches to generating crystalline materials, molecular conformers, and protein-ligand complexes. However, satisfying crystallographic symmetry, structural geometry, and accurate stereochemistry remains challenging. Satisfying these requirements calls for corrections that preserve the geometry already captured by the pretrained model. In this work, we propose AtomSteer, a test-time inference framework for steering pretrained atomistic generative models with structural constraints. During sampling, AtomSteer corrects intermediate structure predictions with bounded local projections, graph-rigid stereochemical transformations, and projections over periodic symmetries, accepting updates that improve constraint satisfaction while limiting changes to the rest of the structure. We demonstrate AtomSteer across three pretrained backbones, FlowMM, ET-Flow, and Boltz-2, spanning de novo crystal generation and crystal structure prediction, molecular conformer generation, and protein-ligand complex structure prediction. AtomSteer improves space-group distribution coverage in de novo crystal generation and improves target space-group recovery in crystal structure prediction. AtomSteer improves molecular validity and E/Z stereochemical accuracy while retaining conformer ensemble fidelity. For protein-ligand complexes, AtomSteer reduces ligand E/Z errors relative to experimental reference structures while achieving competitive docking success and PoseBusters validity. Our method provides a unified framework for adding chemical and crystallographic control to existing atomistic generative models without retraining or architectural changes.
