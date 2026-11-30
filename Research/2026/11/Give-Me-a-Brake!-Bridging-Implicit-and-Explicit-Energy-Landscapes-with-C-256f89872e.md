---
title: "Give Me a Brake! Bridging Implicit and Explicit Energy Landscapes with Conformal Equilibrium Matching"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36846"
tags: ["CEqM", "平衡匹配", "能量模型"]
---

# Give Me a Brake! Bridging Implicit and Explicit Energy Landscapes with Conformal Equilibrium Matching

指出显式能量版平衡匹配的性能差距源于场对称性，提出共形EqM把FID从59.0降至46.1。

[阅读原文](https://arxiv.org/abs/2611.36846)

## 内容

arXiv:2611.36846v1 Announce Type: cross
Abstract: Equilibrium matching (EqM) is a generative modeling framework that learns a single time-invariant field that vanishes at the data. It admits two parameterizations: implicit EqM, which directly predicts the field, and EqM with an explicit energy (EqM-E), which parameterizes the field as an energy's gradient. EqM-E provides the scalar energy $E$ that makes energy-based models useful, but performs worse than implicit EqM. We show that this gap stems from the symmetry of the fields representable by EqM-E, which prevents it from fully expressing the field required by the EqM objective. Based on this insight, we propose conformal EqM (CEqM), which factorizes the field as $m\nabla E$. The positive gain $m$ is predicted by adding a scalar-output head to the EqM-E network, without changing the training objective or sampler. It can be interpreted as the reciprocal of the conformal metric on the energy's Riemannian gradient, acting as a brake on gradient descent during sampling, thereby restoring the vanishing field and step-size robustness of implicit EqM. At EqM-B/4, CEqM improves FID from 60.2 (EqM-E) and 59.0 (implicit EqM) to 46.1. It stays within 1.5 FID of implicit EqM at EqM-B/2 and on CIFAR-10, and within 2.7 on CIFAR-100, while keeping the benefits of an explicit energy, such as out-of-distribution detection and energy composition.
