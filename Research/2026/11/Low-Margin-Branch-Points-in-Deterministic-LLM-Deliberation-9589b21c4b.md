---
title: "Low-Margin Branch Points in Deterministic LLM Deliberation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00546"
tags: ["低裕度分支", "多智能体审议", "白盒审计"]
---

# Low-Margin Branch Points in Deterministic LLM Deliberation

白盒审计五代理LLM委员会，在低裕度token位置注入残差扰动更易引发转录分叉。

[阅读原文](https://arxiv.org/abs/2611.00546)

## 内容

arXiv:2611.00546v2 Announce Type: replace
Abstract: Deterministic multi-agent LLM deliberation can exactly re- play a fixed transcript, yet exact replay alone does not test local resistance to controlled internal interventions. Because each response becomes context for later agents, a changed greedy token can redirect a transcript-mediated execution. We present a white-box audit of this local failure mode in a five-agent committee under greedy decoding. We prospectively select low- and high-margin token positions, require exact no-op re- play, inject norm-relative residual displacements, and measure first transcript divergence within ten generated tokens. Low- margin positions are more branch-sensitive than high-margin controls, while matched margin-reducing gradient directions branch substantially more often than margin-increasing con- trols. We then continue selected realized branches through the committee to distinguish textual persistence from preference and final-decision changes. The contribution is a controlled audit for local branch susceptibility in this specified protocol, not an estimate of deployment frequency, decision correct- ness, or a phenomenon unique to multi-agent systems.
