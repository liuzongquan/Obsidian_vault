---
title: "Progressive Permutation Alignment with Temperature-Controlled Spectral Sharpening"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29396"
tags: ["置换对齐", "NeRF", "权重插值"]
---

# Progressive Permutation Alignment with Temperature-Controlled Spectral Sharpening

提出渐进式神经元置换对齐结合温度控制谱锐化，在MLP、CNN与NeRF上稳定对齐并降低权重插值损失障碍。

[阅读原文](https://arxiv.org/abs/2610.29396)

## 内容

arXiv:2610.29396v1 Announce Type: cross
Abstract: In implicit neural representations (INRs), 3D signals are encoded directly in network weights, making stable weight-space operations essential. However, permutation symmetry causes independently trained yet functionally equivalent models to appear distant in weight space, often inducing large loss barriers under linear interpolation. Existing neuron alignment methods either commit early to discrete matches and become trapped in inconsistent local optima or rely on computationally expensive gradient optimization over continuous relaxations, both of which are unreliable in challenging cases such as NeRF. We adopt progressive alignment, a layer-wise strategy that follows inter-layer dependencies from input to output. At each layer, a correlation matrix is estimated and aligned with a discrete anchor obtained by the Hungarian algorithm, after which temperature-controlled spectral annealing gradually sharpens the correlation structure toward a permutation matrix. This update is deterministic and lightweight, avoiding the inner-loop gradient optimization required by continuous relaxation methods. A final refinement stage further optimizes the network layer-by-layer via weight matching, starting from the aligned solution. Experiments on MLPs, CNNs, and Neural Radiance Fields (NeRFs) show that the proposed method reliably recovers neuron correspondences and achieves stable alignment across architectures. In practical experiments aligning independently trained NeRF models, our method reduces the loss barriers under weight interpolation compared with existing approaches.
