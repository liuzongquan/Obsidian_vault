---
title: "How Do Large Language Models Learn Concepts During Continual Pre-Training?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.03570"
tags: ["概念学习", "持续预训练", "概念电路"]
---

# How Do Large Language Models Learn Concepts During Continual Pre-Training?

研究LLM在持续预训练中概念的习得与遗忘，发现概念电路拓扑呈阶段性演化，并据此提出电路感知经验回放策略。

[阅读原文](https://arxiv.org/abs/2601.03570)

## 内容

arXiv:2601.03570v3 Announce Type: replace
Abstract: Human beings primarily understand the world through concepts (e.g., dog), abstract mental representations that structure perception, reasoning, and learning. However, how large language models (LLMs) acquire, retain, and forget such concepts during continual pretraining remains poorly understood. In this work, we study how individual concepts are acquired and forgotten, as well as how multiple concepts interact through interference and synergy. We link these behavioral dynamics to LLMs' internal concept circuits, computational subgraphs associated with specific concepts, and incorporate graph metrics to characterize circuit topology. Our analysis reveals: (1) LLMs' concept circuits provide a non-trivial, consistent signal of concept learning and forgetting; (2) concept circuit topology evolves stage-wise, rising during concept acquisition, and transiently rising before declining during concept forgetting; (3) semantically similar concepts induce stronger interference than weakly related ones; (4) conceptual knowledge differs in their transferability, with some significantly facilitating the learning of others. Together, our findings provide a circuit-level view of concept learning dynamics and motivate concept-aware training strategies, such as Circuit-aware Experience Replay, which uses circuit topology to prioritize concepts vulnerable to forgetting.
