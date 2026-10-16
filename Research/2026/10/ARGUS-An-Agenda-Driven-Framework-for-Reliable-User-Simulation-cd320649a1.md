---
title: "ARGUS: An Agenda-Driven Framework for Reliable User Simulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21346"
tags: ["ARGUS", "用户模拟器", "神经符号"]
---

# ARGUS: An Agenda-Driven Framework for Reliable User Simulation

提出议程驱动的神经符号用户模拟器ARGUS，用议程栈维护目标状态，并提出复合行为分CBS评估行为保真度。

[阅读原文](https://arxiv.org/abs/2610.21346)

## 内容

arXiv:2610.21346v1 Announce Type: new
Abstract: High-fidelity user simulators are essential for evaluating and training agents in interactive environments. However, current LLM-based simulators struggle with reliability issues, such as goal omission and policy non-compliance. We propose ARGUS (Agenda-dRiven Goal-oriented User Simulator), a neuro-symbolic framework that maintains the user's goal state using a dynamic agenda stack manipulated via symbolic operations. By rigorously decoupling state tracking from natural language generation, ARGUS facilitates strict goal progression and constraint-aligned interactions. For cost-efficient deployment, we distill ARGUS into compact models using a unified pipeline: evaluator-guided SFT followed by online RL with dense step-level rewards. To rigorously evaluate behavioral fidelity, we introduce a rubric-based metric Composite Behavioral Score (CBS). Evaluations on $\tau^3$-Bench and MultiWOZ demonstrate the significant superiority of the ARGUS architecture and the efficacy of our training pipeline. Code and data will be released soon.
