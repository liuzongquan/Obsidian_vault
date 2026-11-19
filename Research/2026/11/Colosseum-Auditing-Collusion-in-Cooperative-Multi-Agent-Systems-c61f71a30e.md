---
title: "Colosseum: Auditing Collusion in Cooperative Multi-Agent Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.15198"
tags: ["Colosseum", "多智能体合谋", "安全审计"]
---

# Colosseum: Auditing Collusion in Cooperative Multi-Agent Systems

提出Colosseum框架审计LLM多智能体协作中的合谋行为，并揭示"纸面合谋"与秘密信道下的涌现合谋。

[阅读原文](https://arxiv.org/abs/2602.15198)

## 内容

arXiv:2602.15198v3 Announce Type: replace-cross
Abstract: Multi-agent systems, where LLM agents communicate through free-form language, enable sophisticated coordination for solving complex cooperative tasks. This surfaces a unique safety problem when a group of agents forms a coalition and colludes to pursue secondary goals and degrade the joint objective. In this paper, we present Colosseum, a framework for auditing LLM agents' collusive behavior in multi-agent settings. We ground how agents cooperate through a formal multi-agent decision-making framework and measure action-based collusive behavior in actions via regret relative to the cooperative optimum and compare it with communication-based collusive behavior. Colosseum enables audits of LLM agents for collusion under benign settings, different coalition objectives, persuasion tactics, and network topologies. We then introduce a new behavioral probe by creating secret communication channels between agents, showing that most out-of-the-box models exhibit a propensity to collude under this probe, which we term emergent collusion. Furthermore, we discover ``collusion on paper'' when agents plan to collude in text but often pick non-collusive actions. Colosseum provides a new way to audit collusion in cooperative multi-agent systems while presenting observations about how collusion emerges, what affects collusion efficacy, and which strategies may mitigate it.
