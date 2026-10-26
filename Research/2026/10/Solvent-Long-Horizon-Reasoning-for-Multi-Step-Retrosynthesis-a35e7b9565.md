---
title: "Solvent: Long-Horizon Reasoning for Multi-Step Retrosynthesis"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32308"
tags: ["Solvent", "逆合成", "长程推理"]
---

# Solvent: Long-Horizon Reasoning for Multi-Step Retrosynthesis

8B模型Solvent通过两轮后训练把长程推理用于多步逆合成，四基准平均61.86%。

[阅读原文](https://arxiv.org/abs/2610.32308)

## 内容

arXiv:2610.32308v1 Announce Type: new
Abstract: Multi-step retrosynthesis requires recursively transforming a target molecule through successive reaction steps into purchasable building blocks, and recent work has begun to draw on large language model (LLM) reasoning to tackle the task. In its latest evolution, LLM reasoning has entered the long-horizon regime: models pursue objectives across interdependent steps, interact with environments, and adapt to feedback. This shift has markedly advanced LLM capabilities, as illustrated by breakthroughs in AI-driven mathematical research. At this frontier, we introduce Solvent, an 8B LLM that successfully extends long-horizon reasoning to multi-step retrosynthesis. Through a two-round post-training curriculum, Solvent learns to interleave iterative synthesis planning, external availability verification, and adaptive route revision. Experiments show that, following a $2.1\times$ performance boost from RL, Solvent scores 61.86% across four benchmarks, surpassing mid-scale language models and prior search-based retrosynthesis systems, and rivaling frontier trillion-parameter LLMs.
