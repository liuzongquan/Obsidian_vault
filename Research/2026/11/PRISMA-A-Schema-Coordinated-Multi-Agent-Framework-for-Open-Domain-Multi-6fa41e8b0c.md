---
title: "PRISMA: A Schema-Coordinated Multi-Agent Framework for Open-Domain Multi-Hop Question Answering"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.05465"
tags: ["PRISMA", "多跳问答", "多智能体"]
---

# PRISMA: A Schema-Coordinated Multi-Agent Framework for Open-Domain Multi-Hop Question Answering

提出计划-检索-审查-求解的多智能体框架，十项基准均优于训练基线。

[阅读原文](https://arxiv.org/abs/2601.05465)

## 内容

arXiv:2601.05465v2 Announce Type: replace
Abstract: Constructing reliable evidence chains across massive corpora is a core challenge in open-domain multi-hop question answering. Single-pass retrieval struggles to locate the bridge passages required for chained reasoning. In multi-step pipelines, early retrieval errors can cascade across hops, and trajectory-level training makes it hard to attribute errors to specific stages. We propose PRISMA, a multi-agent framework with a Plan-Retrieve-Inspect-Solve-Memoize Architecture that reflects expert information seeking behavior. PRISMA uses structured generation as an inter-agent communication schema. Each agent's output constrains its reasoning and defines the input interface for downstream agents. An Inspector audits the evidence chain at each hop and triggers targeted recovery. We adopt a decoupled training strategy with agent-specific rewards. Stage I specializes the Planner and Solver as task experts. Stage II freezes the trained pipeline and trains the Inspector on trajectory-conditioned verification. A recovery-gain analysis quantifies the net contribution of verification. Across all ten benchmarks, PRISMA consistently outperforms all trained baselines and delivers overall performance competitive with larger closed-source API models, supporting efficient real-world deployment. The code is available at https://github.com/prisma-research/PRISMA.
