---
title: "From atomic events to material degradation across metre and year scales"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28559"
tags: ["AtomWorld", "动力学蒙特卡洛", "材料退化"]
---

# From atomic events to material degradation across metre and year scales

提出AtomWorld从多尺度结构与轨迹历史重建动力学状态，在KMC合法事件上学习，辐照压力容器钢中相同事件预算下持续演化提升最多420倍。

[阅读原文](https://arxiv.org/abs/2611.28559)

## 内容

arXiv:2611.28559v2 Announce Type: replace
Abstract: Material degradation emerges from microscopic events whose consequences accumulate over years, yet mechanism-resolved simulations remain confined below engineering timescales. The challenge is not just the sheer number of events: atomistic evolution is dominated by recurrent local motion, with only a tiny fraction driving lasting structural change. This distinction is not encoded in an instantaneous atomic configuration. Locally indistinguishable states can exhibit different event competition, escape times, and long-horizon outcomes, revealing missing kinetic context as a critical information bottleneck. This context spans space and time: the future consequence of a local transition depends on its surrounding defect environment and the kinetic history leading to its current state. To solve this, AtomWorld reconstructs a predictive kinetic state from multiscale structural observations and trajectory history, distinguishing transient fluctuations from microscopic pathways that drive persistent structural evolution. Learning operates only over transitions admitted by the underlying kinetic Monte Carlo (KMC) process, preserving event legality, state evolution, and physical time. Across BCC Fe-Cu precipitation, FCC Ni-Cr-Al ordering, and HCP Zr-H interstitial transport, restoring kinetic context consistently advances persistent evolution while maintaining physical fidelity and transferring to unseen conditions. In irradiated reactor-pressure-vessel steel, this approach achieves up to 420-fold greater persistent evolution under matched event budgets. Combined with scalable execution, it successfully extends mechanism-resolved trajectories to service-year timescales across metre-scale heterogeneous domains.
