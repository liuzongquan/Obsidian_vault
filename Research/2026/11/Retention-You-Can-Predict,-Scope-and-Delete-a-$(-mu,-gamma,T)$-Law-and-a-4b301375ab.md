---
title: "Retention You Can Predict, Scope and Delete: a $(\\mu,\\gamma,T)$ Law and a Structural Deletion Guarantee for a Physics-Structured Memory Store"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34987"
tags: ["记忆存储", "结构化删除", "保留率"]
---

# Retention You Can Predict, Scope and Delete: a $(\mu,\gamma,T)$ Law and a Structural Deletion Guarantee for a Physics-Structured Memory Store

将遗忘建模为记忆存储动力学，给出保留率V型曲线与结构化删除保证。

[阅读原文](https://arxiv.org/abs/2611.34987)

## 内容

arXiv:2611.34987v1 Announce Type: cross
Abstract: Deployed memory systems enforce retention with explicit bookkeeping: decay factors, expiry timestamps, or learned forget gates decide when an entry expires. However, these rules do not specify the rate at which a stored value degrades, how tuning a retention parameter changes that rate, or what state the store keeps after an item is removed. In this work, we treat forgetting as a dynamical property of a memory store built as a Latent Dynamics Model, in which a damped symplectic step of a learned Hamiltonian advances the latent state. A computable budget of three variables then sets retention: the stored direction's spectral mass $\mu$, the damping $\gamma$, and the temperature $T$. We show three properties. First, the retention dial has a computable critical point: the half-life is non-monotonic in friction and forms a V-curve minimized near $\gamma\_{\rm crit}\approx2\varepsilon\mu$, the small-step limit of the exact critical point; on learned units the measured minima sit at $\approx0.90\,\gamma\_{\rm crit}$. The curve spans approximately 11 orders of magnitude in $\mu^2$ and holds for both designed and emergent (learned-MLP) units. Second, retention can be scoped: at $T>0$, friction preserves memory while temperature erases it, so a local friction hole acts as a memory vault, with a $107.77\pm4.78\times$ retention factor on designed units. Third, removal is structural: under canonical \citet{blelloch\_strongly\_2007} placement, store-level deletion is exact. Under stated operational conditions, the store after deletion is byte-identical to a store that never held the item, on a designed, non-learned 3-dimensional datastore at capacities 8--64.
