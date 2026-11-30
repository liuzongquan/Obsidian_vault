---
title: "MolGPAO: Molecular Generative Pre-trained Autoregressive Octrees with Seamless Speculative Decoding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33985"
tags: ["MolGPAO", "八叉树生成", "分子生成"]
---

# MolGPAO: Molecular Generative Pre-trained Autoregressive Octrees with Seamless Speculative Decoding

提出八叉树自回归分子生成架构MolGPAO并配无缝投机解码，药物规模有效连通产率提升6.78倍至86.2%，100原子解码快至7.3倍。

[阅读原文](https://arxiv.org/abs/2611.33985)

## 内容

arXiv:2611.33985v2 Announce Type: replace-cross
Abstract: Autoregressive generation over adaptive three-dimensional octrees offers an intrinsic $\mathcal{O}(N \log N)$ spatial sparsity advantage over dense $\mathcal{O}(N^2)$ diffusion and flow-matching models on large drug-like molecules. In practice, however, unbonded octree autoregressive models have trailed explicit-bond flow-matching architectures in equilibrium geometry, closed-shell valence stability, and conditional property fidelity due to octant-seam coordinate jumps, leaf-dominated compute allocation, and target-shortcut collapse in internal process critics. Here we introduce MolGPAO, a standalone 3D octree autoregressive architecture with seamless speculative decoding that produces a single molecule per prompt using zero external surrogate predictors, zero reinforcement learning, and zero inference-time interatomic potential relaxation. MolGPAO combines scale-free atom-budget modulation and hierarchical packing priors, a vectorized pause-and-gather speculative octree funnel governed by a continuous combinatorial complexity law, an anti-shortcut equivariant multipole process critic supervised solely on dataset ground-truth labels, a sub-millisecond $SE(3)$ seam-healing refiner paired with zero-displacement valence reconciliation, and synchronization-free GPU leaf decoding. Across unconditional drug-scale generation on GEOM-Drugs, six-property conditional generation on QM9, and frontier-orbital inverse design on OE62, single-output MolGPAO lifts drug-scale valid-connected yield $6.78\times$ to 86.2%, decodes 100-atom structures up to $7.3\times$ faster than 100-step FlowMol, surpasses six-model PropMolFlow on QM9 frontier orbital and dipole benchmarks at $362\times$ lower training compute, and doubles live PBE0/def2-TZVP quantum hit yield on OE62 at $92.8\times$ lower training compute.
