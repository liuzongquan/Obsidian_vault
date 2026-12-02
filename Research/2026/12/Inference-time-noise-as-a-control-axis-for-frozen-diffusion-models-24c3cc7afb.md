---
title: "Inference-time noise as a control axis for frozen diffusion models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01015"
tags: ["扩散模型", "推理时噪声", "蛋白质构象"]
---

# Inference-time noise as a control axis for frozen diffusion models

表明推理时噪声幅度可作为冻结扩散模型的控制变量，Boltz-2上可切换23%结构的构象。

[阅读原文](https://arxiv.org/abs/2612.01015)

## 内容

arXiv:2612.01015v1 Announce Type: new
Abstract: Generative diffusion models synthesize samples by progressively removing noise,
yet the amount of noise injected at each step is fixed by convention rather than
chosen for the task. We show that this noise amplitude is a control variable:
with the trained network frozen, changing it---and compensating the drift so that
an exact model would be unaffected---reshapes the generated ensemble without
retraining. An optimal-control formulation yields a solvable Gaussian model in
which the optimal correction acts late in generation, is directed by the model's
variance error, and vanishes when the model is exact. The resulting two-parameter
controller is a two-line change to standard DDPM samplers. In the protein
structure model Boltz-2, opposite noise settings shift up to 23\% of generated
structures between the open and closed conformations of two-state proteins, with
the direction reversing on a fold-switching protein; controls matched on which
steps are modified attribute the shifts to noise injection itself. A late-noise
window selected on one peptide transfers to four further fast-folding proteins
and, with a reference-informed per-system gain, reduces divergence from
molecular-dynamics reference ensembles by 10--31\%. On a latent-diffusion model of
disordered proteins, strong gains compact ensembles, improving small-angle
X-ray-scattering agreement for over-expanded ensembles and degrading it for
already-compact ones, with no median change detected at any gain. Inference-time
noise is thus a tunable, theory-guided control axis of frozen generative models.
