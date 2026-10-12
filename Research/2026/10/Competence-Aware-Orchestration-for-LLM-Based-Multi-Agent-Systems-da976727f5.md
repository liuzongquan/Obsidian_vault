---
title: "Competence-Aware Orchestration for LLM-Based Multi-Agent Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13144"
tags: ["多智能体编排", "能力感知", "token成本"]
---

# Competence-Aware Orchestration for LLM-Based Multi-Agent Systems

提出两阶段能力感知的多智能体编排框架，先建模骨干模型对当前查询的能力再调整角色激活与通信图，六个基准平均93.81%，高能力骨干下token成本降低36.26%。

[阅读原文](https://arxiv.org/abs/2610.13144)

## 内容

arXiv:2610.13144v1 Announce Type: new
Abstract: LLM-based multi-agent systems (MAS) have emerged as a promising paradigm for enhancing complex reasoning through role specialization and collaboration, yet a key challenge remains: how can collaboration be adapted to a backbone's competence on the current query? This problem matters because more collaboration is not always better--richer coordination may help on difficult cases, but it also incurs additional token cost and redundant interactions. We propose a two-stage competence-aware framework for automatic MAS orchestration. It first models the LLM backbone's task-conditioned competence for the current query, and then uses this signal to adapt role activation and the communication graph. Across six benchmarks, our method achieves an average score of 93.81%. Experiments with six LLM backbones of varying competence levels further show that our method adjusts collaboration according to the inferred competence: for higher-competence backbones, it improves average accuracy from 87.22 to 89.97 while reducing token cost by 36.26%; for lower-competence backbones, it yields a further average gain of 4.58 points over existing methods. The same trend also holds on unseen backbones.
