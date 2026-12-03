---
title: "Information Is Not Implementation: Known Structure and Generative Learnability in Visual Latent Spaces"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40541"
tags: ["潜空间可学习性", "扩散模型", "理论分析"]
---

# Information Is Not Implementation: Known Structure and Generative Learnability in Visual Latent Spaces

从理论上区分学习负担来源、可用信息与利用操作，指出信息不等于实现，并给出容量感知参数化与混合建模原则。

[阅读原文](https://arxiv.org/abs/2611.40541)

## 内容

arXiv:2611.40541v2 Announce Type: replace
Abstract: Diffusion and flow models on high-dimensional representation latents can fail with velocity or noise targets when network width is comparable to token dimension, and each of a growing set of fixes has its own explanation. We develop a unified theoretical perspective on the generative learnability of visual latent spaces that separates what these explanations conflate: the source of a learning burden, the information available about the representation, and the operation that exploits it. Measuring burden by the reducible error of an output-rank-limited learner shows that information is not implementation: on low-rank latents with data and noise on the same sphere, adding the network output to an exact radial compensation leaves positive target variance in every direction the data do not occupy, whereas projecting the output with the same compensation costs nothing once the output rank accommodates the data. Three relations organise the perspective. First, clean-data prediction, preconditioning, tangent projection and learned skips act on one burden, the pass-through term proportional to the input; the norm constraint does not create it but makes its removal lossless. Second, the scalar offload that standard preconditioning chooses by total target variance carries almost the same radial information as the exact compensation and leaves almost the same variance in the directions the data do not occupy, since an output-rank-limited learner pays for the tail of the target's spectrum, not its trace. Third, second-order statistics and an exact constraint determine overlapping field components for any affine constraint, such as a subspace, whereas a constraint whose direction varies with the state, such as a fixed norm, can determine complementary ones. We derive principles for capacity-aware parameterisation, statistical-geometric hybrid formulations and decoder-aware allocation.
