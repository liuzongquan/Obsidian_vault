---
title: "TERIM: Curriculum-Induced Compositional Specialists for Auditable Cooperative Multi-Agent Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00471"
tags: ["TERIM", "多智能体RL", "可解释"]
---

# TERIM: Curriculum-Induced Compositional Specialists for Auditable Cooperative Multi-Agent Reinforcement Learning

提出TERIM，用课程训练可命名专家策略并动态组合，提升MARL可审计性。

[阅读原文](https://arxiv.org/abs/2612.00471)

## 内容

arXiv:2612.00471v1 Announce Type: cross
Abstract: We study whether cooperative multi-agent reinforcement learning (MARL) policies can be decomposed into named, reusable compositional primitives, and whether such a decomposition can be made interpretable at deployment. We introduce \TERIM, a multi-head cooperative MARL architecture in which $K=4$ specialist policy decoders are bootstrapped through a reward-shaped curriculum and then dynamically composed by a hierarchical selector, with the active head recorded at each timestep. Each specialist is named by construction, the composition trace is discrete and human-readable, and the trained policy is structurally amenable to inspection by a general-purpose language model. On SMACv2 Protoss 5v5, the full model had a higher mean win rate than the no-curriculum and shared-decoder variants in a 12-condition ablation suite, with substantial variation across seeds. A MAPPO baseline trained with the same interaction budget reaches $0.463\pm0.057$ versus $0.433\pm0.074$ for \TERIM{}, under the same interaction budget. The three-seed comparison does not establish performance equivalence or a reliable difference. Forced-head behavioral diagnostics indicate that the learned specialists retain spatial and targeting signatures partially aligned with their intended behaviors. An LLM-mediated case study illustrates how the recorded routing decisions can be inspected alongside actions and positions in ten episodes from one checkpoint. Code and seed-level results for the ablation study are available at https://github.com/koezgen/terim
