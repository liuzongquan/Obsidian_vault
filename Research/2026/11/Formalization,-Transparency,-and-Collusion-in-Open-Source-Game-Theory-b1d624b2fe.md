---
title: "Formalization, Transparency, and Collusion in Open-Source Game Theory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33193"
tags: ["开源博弈论", "共谋", "Lean 4"]
---

# Formalization, Transparency, and Collusion in Open-Source Game Theory

为开源博弈论给出具体证明系统并在Lean 4中机械化，扩展到部分透明设定，实验显示透明度越高均衡与合作演化中的共谋越强。

[阅读原文](https://arxiv.org/abs/2611.33193)

## 内容

arXiv:2611.33193v2 Announce Type: replace-cross
Abstract: Cooperation among AI agents will undermine alignment protocols when it takes the form of collusion. Under these protocols, agents often have some information about one another, and how much they have may determine whether they collude. Open-source game theory studies the extreme case, in which each program reads its opponent's source code and acts based on what it can prove about it. We develop formal foundations for this theory: we specify a concrete proof system, resolve an open problem concerning DupocBot and CupodBot through a transposition argument, and mechanize the framework in Lean 4; to our knowledge, this is the first mechanization of resource-bounded open-source game theory. We then extend the framework to the more realistic setting of partial transparency, where each program receives only partial information about its opponent. In Prisoner's Dilemma experiments, where mutual cooperation models collusion, greater transparency increases both the cooperation sustainable in equilibrium and the cooperation selected by replicator dynamics. This suggests that controlling how much agents can know about one another matters for alignment protocols.
