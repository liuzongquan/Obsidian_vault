---
title: "EvoSkill-S1: Evolving Reusable Skills with Genetic-Inspired Operators"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22610"
tags: ["EvoSkill-S1", "技能进化", "遗传算子"]
---

# EvoSkill-S1: Evolving Reusable Skills with Genetic-Inspired Operators

将可复用技能作为进化对象，用五种遗传算子训练技能进化器，数学与代码基准相对提升最高12.39%。

[阅读原文](https://arxiv.org/abs/2611.22610)

## 内容

arXiv:2611.22610v1 Announce Type: new
Abstract: Reusable skills allow language-model agents to accumulate and reuse problem-solving experience. However, most existing methods improve a skill bank only indirectly through rollout-driven accumulation and heuristic reflection, often resulting in shallow and weakly controlled updates. We present EvoSkill-S1, an RL-driven framework that instead treats reusable skills themselves as the direct objects of evolution. Given hard-negative failures, EvoSkill-S1 selects parent skills and transforms them into candidate child skills through five genetic-inspired operators: revision, cross-revision, mutation, dual-reflection, and crossover. Downstream task rewards train the skill evolver to generate more effective child skills, while evaluator-guided write-back selectively retains beneficial updates. Complementary Skill Bank Fusion consolidates operator-specific banks to exploit their distinct recovery patterns, while a Procedural Skill Interface supports transfer to unseen problems. Across all reported math and code benchmarks, EvoSkill-S1 improves the corresponding initialized skill banks under both Qwen and GPT-family solvers, with relative gains of up to 12.39%. Compared with the strongest external baseline without direct skill evolution, the largest relative improvement reaches 20.39%.
