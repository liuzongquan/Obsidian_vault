---
title: "MJ: Multi-turn LLM Jailbreaking via Decomposed Credit Assignment"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.11070"
tags: ["DC-GRPO", "多轮越狱", "信用分配"]
---

# MJ: Multi-turn LLM Jailbreaking via Decomposed Credit Assignment

提出DC-GRPO为多轮越狱分配回合级信用，在四个受害LLM和三个基准上平均ASR_5@3达98.26%，超过SEMA与TROJail。

[阅读原文](https://arxiv.org/abs/2607.11070)

## 内容

arXiv:2607.11070v2 Announce Type: replace
Abstract: Modern large language models (LLMs) operate in interactive multi-turn settings, making multi-turn jailbreaking a realistic threat model and an important setting for automated red teaming. A core challenge in learning multi-turn jailbreak attackers is credit assignment: different turns contribute differently to the final outcome, yet existing learning signals are often too coarse to identify their individual contributions.
We propose decomposed credit GRPO (DC-GRPO), a unified turn-level credit assignment framework for Group Relative Policy Optimization in multi-turn jailbreak learning. DC-GRPO assigns a separate group-relative learning signal to each turn by combining immediate and future credit, avoiding the credit misassignment induced by broadcasting a single trajectory-level score across the dialogue. We instantiate this framework with static and dynamic weighting rules that differ in how the two credit sources are balanced while sharing the same turn-level structure.
Across four victim LLMs and three benchmarks, DC-GRPO achieves up to 98.26% average ASR\_5@3, substantially outperforming the state-of-the-art methods, including SEMA (86.58%) and TROJail (86.23%), demonstrating the effectiveness of our turn-level group-relative credit assignment.
Warning: This paper contains examples of harmful content.
