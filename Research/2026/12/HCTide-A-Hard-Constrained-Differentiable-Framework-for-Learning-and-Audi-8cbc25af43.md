---
title: "HCTide: A Hard-Constrained Differentiable Framework for Learning and Auditing Tidal Dissipation Closures"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 65
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38770"
tags: ["HCTide", "潮汐耗散", "可微分框架"]
---

# HCTide: A Hard-Constrained Differentiable Framework for Learning and Auditing Tidal Dissipation Closures

提出HCTide硬约束可微分框架学习潮汐耗散闭合，并在226个验潮站上优于高斯过程插值17-29%。

[阅读原文](https://arxiv.org/abs/2611.38770)

## 内容

arXiv:2611.38770v1 Announce Type: new
Abstract: Dissipation closures are the main source of error in forward global tide models; learning them from data requires exact physics and evaluation of transferable skill. We present HCTide, to our knowledge the first framework that trains tidal dissipation closures, from physical laws to neural networks, through a round-off-exact global tidal solve and audits them with by-products of that same solve. The closure predicts only a drag field and a self-attraction-and-loading factor; the frequency-domain tidal equations are solved on an energy-consistent C-grid. Every parameter vector yields a dissipative, non-singular operator, discrete work equals discrete dissipation to $6\times10^{-16}$, and an implicit adjoint that reuses the forward factorization gives exact discrete gradients whose cost rises only 15% from 4 to 17,154 parameters. A five-axis admissibility audit (spatial extrapolation, frequency transfer, energy, interpretability, projection stability), an altimetric-atlas benchmark and a grid-refinement test run in about 100 min on a laptop CPU. On 226 UHSLC tide gauges, every constrained closure beats Gaussian-process interpolation by 17-29%. A 114-parameter neural closure leads a 4-parameter physical law by 3.3 cm under random cross-validation but trails it by 4.2 cm under spatial blocking; the audit links this penalty to a hemispherically asymmetric drag correction at northern shelf-sea latitudes. Replacing $\sin\varphi$ by $|\sin\varphi|$ yields the best random-CV closure, statistically level with the physical law under blocking. Refinement to 1 degree is consistent with the audit: the signed-latitude network loses its lead, while the symmetric one stays level. A global energy constraint brings the neural closure within 1% of the 2.4 TW altimetric target without losing skill relative to the physical law.
