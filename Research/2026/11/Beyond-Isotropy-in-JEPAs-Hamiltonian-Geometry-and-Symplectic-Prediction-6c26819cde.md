---
title: "Beyond Isotropy in JEPAs: Hamiltonian Geometry and Symplectic Prediction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.20107"
tags: ["HamJEPA", "哈密顿几何", "JEPA"]
---

# Beyond Isotropy in JEPAs: Hamiltonian Geometry and Symplectic Prediction

论证JEPA各向同性正则有闭式代价，提出以哈密顿蛙跳映射预测视图转换，CIFAR-100 kNN@20提升4.89点。

[阅读原文](https://arxiv.org/abs/2605.20107)

## 内容

arXiv:2605.20107v2 Announce Type: replace-cross
Abstract: JEPAs often regularize one-view embeddings toward an isotropic Gaussian, implicitly baking Euclidean symmetry into the representation. We show that this is not merely a benign default. For a known structured downstream geometry $H\succ0$, the minimax and maximum-entropy covariance under a Hamiltonian energy budget is $(c/d)H^{-1}$, and Euclidean isotropy incurs a closed-form price of isotropy. More importantly, when the downstream geometry is unknown, no geometry-independent fixed marginal target is canonical: every fixed covariance shape can be maximally misaligned for some structured geometry. We further show that even oracle one-view marginals do not identify the JEPA view-to-view predictive coupling. Within continuous linear phase-space flows, stationarity of the lifted oracle law, momentum reversal, and fixed-unit kinematics uniquely select Hamiltonian dynamics. These results suggest that the structural bias in JEPAs should enter the cross-view coupling rather than a fixed encoder marginal. We instantiate this principle with \textbf{HamJEPA}, which encodes each view as a phase-space state $(q,p)$ and predicts view-to-view transitions with a learned Hamiltonian leapfrog map, while non-isotropic scale and spectral floors discourage collapse. In a deliberately headless token protocol, HamJEPA improves over SIGReg on CIFAR-100 by $+4.89$ kNN@20 and $+3.52$ linear-probe points at 30 epochs, and, over two training seeds at 80 epochs, by $+7.24$ kNN@20 and $+9.67$ linear-probe points relative to the full 2048-dimensional SIGReg representation. Matched non-symplectic and non-reversible controls retain the gain, so the experiments do not identify either property as individually necessary. On ImageNet-100, HamJEPA-$q$ improves by $+4.82$ kNN@20 and $+7.52$ linear-probe points at 45 epochs.
