---
title: "GraphCAD: Geometry-Aware Diffusion on Edge-Adjacency Graphs for CAD Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30974"
tags: ["GraphCAD", "边邻接图", "B-rep生成"]
---

# GraphCAD: Geometry-Aware Diffusion on Edge-Adjacency Graphs for CAD Generation

以边邻接图为中心做几何感知扩散，生成超过50个面的复杂CAD模型。

[阅读原文](https://arxiv.org/abs/2610.30974)

## 内容

arXiv:2610.30974v1 Announce Type: new
Abstract: Generative modeling for Computer-Aided Design (CAD) remains fundamentally challenged by the need to capture the intricate interplay between discrete topological connectivity and precise spatial geometry inherent in Boundary Representations (B-reps). Existing generative approaches largely formulate CAD construction as a sequence modeling problem, but consequently lack an explicit topological inductive bias. In this work, we present GraphCAD, a geometry-aware generative framework that centers modeling on the Edge-Adjacency Graph (EAG), a novel graph-based CAD representation tailored for generative tasks. GraphCAD adopts a hybrid graph diffusion formulation to jointly model the discrete and continuous components of EAG and introduces a geometry-aware denoising mechanism that renders node attributes into spatial point sets. These point sets are encoded by an SE(3)-equivariant backbone and fused into the node representations, thereby grounding the generative process in physical geometry. To support this study, we construct EAGBench, a large-scale dataset of engineering CAD models. Extensive experiments show that GraphCAD can generate complex CAD models with more than 50 faces and achieves state-of-the-art performance in geometric fidelity and distributional alignment compared with sequence-based baselines.
