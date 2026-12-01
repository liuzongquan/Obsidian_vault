---
title: "Mechanisms of speciation in generative Diffusion Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39958"
tags: ["扩散模型", "分岔理论", "对称破缺"]
---

# Mechanisms of speciation in generative Diffusion Models

用动力系统与奇点理论刻画扩散模型逆过程分化事件，将其定义为噪声对数密度的Hessian退化。

[阅读原文](https://arxiv.org/abs/2611.39958)

## 内容

arXiv:2611.39958v1 Announce Type: new
Abstract: During the reverse dynamics of generative diffusion models, trajectories evolve towards increasingly specificity of the data via speciation events. Recent works inspired by statistical mechanics have interpreted these events as symmetry breaking transitions related to the dynamics of the reverse process or according to information theory-related quantities. In this work we frame this mechanism by developing a local theory of speciation based on dynamical systems and singularity theory. Namely, we characterize a speciation event as a degeneracy of the Hessian of the noised log-density. We use a Lyapunov--Schmidt reduction on the score to single out the uniformly stable directions and yield a scalar bifurcation equation whose coefficients are explicit posterior cumulants. We show that a generic speciation is a nondegenerate fold, i.e.\ the birth of a mode--saddle pair, whereas a pitchfork requires symmetry of the data and is unfolded by any symmetry-breaking perturbation. Importantly, we show that the nature of the fold can be predicted via an explicit computation. When considering robustness with respect to perturbations in the score we find that, to first order, a score error affects a simple speciation only through its projection onto the critical direction: the speciation level shifts linearly at a fold and according to a cusp law near a symmetric configuration, while transverse errors are absorbed by the spectral gap. Experiments on Fashion-MNIST with exact and learned scores confirm these predictions and show that the speciation of a learned score is controlled by this single component of its error mediated by a measurable gain factor.
