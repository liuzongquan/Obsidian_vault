---
title: "Intern-Med: Step-Level Credit Assignment for Medical Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37274"
tags: ["Intern-Med", "MedState-GPO", "医疗推理"]
---

# Intern-Med: Step-Level Credit Assignment for Medical Reasoning

Intern-Med以步骤级数据与MedState-GPO强化学习优化医疗推理，MedBench得分62.4，较基座提升10.6%。

[阅读原文](https://arxiv.org/abs/2611.37274)

## 内容

arXiv:2611.37274v1 Announce Type: cross
Abstract: Clinical reasoning is inherently structured: physicians gather evidence, form hypotheses, compare alternatives, and commit to decisions under uncertainty. Yet most approaches to medical specialization of large language models treat reasoning as flat text, supervising and optimizing it only at the trajectory level. We present Intern-Med, a medicine-specialized language model initialized from Intern-S2-Preview and developed through a progressive pipeline that brings structure to both supervision and optimization. Rather than modifying the underlying architecture, we construct knowledge-complete, step-delimited training data at scale, and optimize medical reasoning with MedState-GPO, a reinforcement learning algorithm that tracks the reasoning state of sampled responses against prompt-specific clinical checkpoints and assigns step-level credit according to each step's contribution to reasoning progress. On MedBench, a comprehensive benchmark for medical capability, Intern-Med attains a score of 62.4, a 10.6% relative improvement over its base model (56.4); as of November 2026, this score would place fourth on the official MedBench open-source leaderboard for large language models. On six additional medical benchmarks, it reaches an average accuracy of 84.1%, comparable to or exceeding the external models across the board. On general-purpose and math benchmarks, Intern-Med remains comparable to its base model, with a remaining gap to external models on MATH. These results indicate that explicitly structured supervision and optimization can deliver strong medical specialization without compromising general competence. This technical report details the full development process of Intern-Med. By sharing our practical insights, we aim to establish a data-centric and structure-aware development methodology that advances healthcare AI.
