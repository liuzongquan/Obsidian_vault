---
title: "pi-Net: Empirical Latent Representations for Differentiable Physics Heads in Data-Scarce Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16504"
tags: ["pi-Net", "物理信息", "潜变量模型"]
---

# pi-Net: Empirical Latent Representations for Differentiable Physics Heads in Data-Scarce Systems

提出pi-Net物理信息潜变量模型，在数据稀缺的GMAW案例中仅用60样本达到R2=0.864。

[阅读原文](https://arxiv.org/abs/2610.16504)

## 内容

arXiv:2610.16504v1 Announce Type: cross
Abstract: Developing reliable predictive models for multi-physics systems often forces a compromise between computationally demanding physical simulators and data-hungry, opaque machine learning (ML) algorithms. While incorporating dimensional analysis into directed computation graphs offers a structurally sound alternative to explicitly solving partial differential equations (PDEs), such formulations typically yield underdetermined systems that act as imperfect simulators. We introduce pi-Net, a physics-informed latent variable model that resolves these imperfect simulators. The hybrid pi-Net architecture consists of an encoder that maps inputs into physically normalized latent space, which are then decoded into final predictions by a differentiable physics head. Evaluated on a real-world, data-scarce Gas Metal Arc Welding (GMAW) case study, the framework achieves an R2 of 0.864 with only 60 experimental samples. The results demonstrate that pi-Net significantly outperforms purely data-driven baselines in data-scarce regimes while providing causal, process-level explainability.
