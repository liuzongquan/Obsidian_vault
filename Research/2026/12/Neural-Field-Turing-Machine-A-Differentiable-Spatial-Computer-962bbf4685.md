---
title: "Neural Field Turing Machine: A Differentiable Spatial Computer"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2509.03370"
tags: ["NFTM", "神经场", "图灵完备"]
---

# Neural Field Turing Machine: A Differentiable Spatial Computer

提出神经场图灵机NFTM，在连续空间场上用局部读写实现可微计算，并通过Rule 110验证图灵完备性。

[阅读原文](https://arxiv.org/abs/2509.03370)

## 内容

arXiv:2509.03370v2 Announce Type: replace-cross
Abstract: We introduce the Neural Field Turing Machine (NFTM), a theoretical framework for computation on spatial fields through local, iterative updates. NFTM defines a computational model where a stateless neural controller performs read-write operations on a neurally continuous spatial memory field via movable heads with bounded support regions. Unlike Neural Turing Machines, which access discrete memory locations globally, or Neural Cellular Automata, which operate on discrete grids with fixed update rules, NFTM formalizes computation on neurally continuous domains, fields with finite parameterization, continuous evaluation, and differentiable dynamics. The framework supports both sequential and parallel update schedules, with Turing completeness under bounded error established through Rule 110 emulation. We demonstrate NFTM's practical realizability through three minimal instantiations using standard neural architectures: cellular automata (Rule 110), physics-informed PDE solvers (heat equation), and image inpainting (CIFAR-10). These examples, operating on discrete grids as practical approximations, show that the framework captures real computational patterns across symbolic, physical, and perceptual domains. NFTM provides a compelling perspective on local iterative computation over spatial fields.
