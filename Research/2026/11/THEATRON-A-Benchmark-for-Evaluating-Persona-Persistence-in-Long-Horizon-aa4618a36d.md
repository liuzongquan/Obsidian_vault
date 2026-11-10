---
title: "THEATRON: A Benchmark for Evaluating Persona Persistence in Long-Horizon LLM Decision-Making"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11487"
tags: ["THEATRON", "人格保持", "长程决策"]
---

# THEATRON: A Benchmark for Evaluating Persona Persistence in Long-Horizon LLM Decision-Making

发布THEATRON基准，用金融回放评测LLM长程决策中的人格持续性，发现行为偏移不等于稳定策略。

[阅读原文](https://arxiv.org/abs/2611.11487)

## 内容

arXiv:2611.11487v1 Announce Type: new
Abstract: Existing evaluations often test persona expression rather than whether persona information persists in extended decision-making. We introduce THEATRON, a controlled benchmark that uses financial replay to evaluate persona persistence in long-horizon sequential decision-making. In these environments, models conditioned on fixed behavioral-finance personas observe shared daily market evidence and trajectory-specific account-state feedback and make sequential decisions over multi-month trajectories. We evaluate Zero-Shot, One-Shot, and Chain-of-Thought persona injection across four LLMs, using cumulative-return and action trajectories to diagnose within-persona stability, cross-persona separability, and action collapse. Persona conditioning produces systematic behavioral shifts beyond a no-persona baseline, and persona-level separation generally exceeds the variation induced by semantically equivalent descriptions. Nevertheless, these shifts do not reliably form coherent persona-specific policies: apparently stable separation can arise from stereotyped action collapse, while diverse policies can exhibit noisy trajectory switching. These findings expose a gap between observable persona-induced behavior and persistent, context-sensitive persona-conditioned decision policies. Code and benchmark data are publicly available at: https://github.com/yuyan12138/theatron
