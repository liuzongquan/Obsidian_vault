---
title: "NeuroMAS: Multi-Agent Systems as Neural Networks with Joint Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.16757"
tags: ["NeuroMAS", "多智能体", "联合强化学习"]
---

# NeuroMAS: Multi-Agent Systems as Neural Networks with Joint Reinforcement Learning

提出NeuroMAS，将多智能体语言系统视为可训练神经网络结构，用强化学习决定节点通信与分工，显著优于基线。

[阅读原文](https://arxiv.org/abs/2605.16757)

## 内容

arXiv:2605.16757v2 Announce Type: replace
Abstract: Multi-agent language systems are often built as hand-designed workflows, where agents are assigned semantic roles and communication protocols are specified in advance. We propose NeuroMAS, a method that first treats a multi-agent language system as a trainable and scalable neural-network-like architecture with LLM agents as nodes and intermediate textual signals as edges. In NeuroMAS, agent nodes are role-free but structure-aware: the topology only determines how information can flow in general, while reinforcement learning training determines how nodes communicate, specialize, and coordinate. This formulation shifts multi-agent design from workflow engineering toward architecture design, where depth, width, connectivity, and growth protocol become scalable sources of capability. Further, we provide a theoretical perspective showing why such modular textual computation is more parameter-efficient when tasks admit hierarchical decompositions. Experiments show that NeuroMAS improves significantly over both inference-time and trained multi-agent baselines. We further find that organizational scaling is path-dependent: larger systems can be challenging to train from scratch, but become feasible when grown progressively from smaller trained systems. These results suggest that learned neural multi-agent systems are a promising scaling axis for LLMs.
