---
title: "LASER: Defeasible Certificate Search for Long-Range Protocol Dependencies"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14552"
tags: ["LASER", "协议依赖", "可证搜索"]
---

# LASER: Defeasible Certificate Search for Long-Range Protocol Dependencies

提出带证明的搜索方法LASER，将缺失支撑与未决更正表示为显式义务并搜索类型化证据路径，在91个BehaviorCheck族上联合边与证明指标提升且误发现减少2-3倍。

[阅读原文](https://arxiv.org/abs/2610.14552)

## 内容

arXiv:2610.14552v1 Announce Type: cross
Abstract: Protocol specifications rarely justify executable behavior in one place: a transition may inherit its source state from a remote control block, name its events only by number, and remain subject to a later correction. Recovering the nearby clause is therefore insufficient; the system must assemble a source-linked certificate and determine whether any stronger rule applies. We introduce LASER, a proof-carrying search method for sparse, defeasible protocol evidence. LASER represents missing support and unresolved corrections as explicit obligations, searches typed evidence routes, and lets an occurrence-aware symbolic checker alone decide whether a certificate warrants, refutes, or leaves a behavior unresolved. On 91 BehaviorCheck families under a matched 2K budget, LASER improves Joint Edge+Proof over the strongest local reader on two model families ($\Delta=+.132$, $p=.017$; $\Delta=+.198$, $p<.001$) while cutting false discoveries by 2--3$\times$. Controlled replays attribute the gain and its limits: neither reference routing nor deterministic citation expansion alone exceeds the local baseline; whole-document reading (29--65K tokens), two-round iterative retrieval, and even oracle minimal-certificate evidence all fail to reach LASER, localizing the bottleneck in typed obligation closure rather than evidence access. An authority-corruption replay shows source-link errors only cause abstention, while the only unsafe-warrant mechanism is mis-recording a Held erratum as Verified, confined to that erratum's family. LASER thus improves long-range dependency recovery while converting incomplete evidence and uncertain authority into explicit residual obligations rather than unsupported behavior.
