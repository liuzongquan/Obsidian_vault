---
title: "From Agents to Edges: Paired Optimization for Multi-Agent Collaboration"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18069"
tags: ["PACO", "多智能体通信", "配对优化"]
---

# From Agents to Edges: Paired Optimization for Multi-Agent Collaboration

提出PACO，联合优化多智能体通信边两端指令与共享约定，提升多智能体协作并跨数据集迁移。

[阅读原文](https://arxiv.org/abs/2610.18069)

## 内容

arXiv:2610.18069v1 Announce Type: new
Abstract: Strong individual agents do not guarantee effective collaboration. Communication must align what one agent conveys with how another interprets and uses it. This dependency makes the communication edge a natural unit of optimization. We introduce Paired Automated Communication Optimization (PACO), which jointly optimizes the instructions at both ends of each edge and their shared communication convention in systems built on black-box language models. PACO keeps model weights, agent roles, and workflow topology fixed. A state-aware discounted bandit selects edges for refinement, while execution feedback guides paired revisions evaluated through staged end-to-end execution. The optimized instructions integrate into existing agent prompts without additional model calls at deployment. On a four-agent workflow evaluated across diverse multi-agent benchmarks, PACO consistently outperforms leading prompt-optimization and communication baselines. Configurations learned on HotpotQA retain their advantage in cross-dataset transfer without target-specific optimization. These results demonstrate that optimizing how agents communicate can substantially improve collaboration within an otherwise fixed system.
