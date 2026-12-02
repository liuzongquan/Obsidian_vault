---
title: "EvoSkill3D: Benchmarking Skill-Centric Recursive Self-Improvement in 3D Coding Agents"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38648"
tags: ["3D编码Agent", "技能自进化", "EvoSkill3D"]
---

# EvoSkill3D: Benchmarking Skill-Centric Recursive Self-Improvement in 3D Coding Agents

发布EvoSkill3D基准与递归自改进框架，评测3D建模智能体的技能获取与跨任务迁移。

[阅读原文](https://arxiv.org/abs/2611.38648)

## 内容

arXiv:2611.38648v2 Announce Type: replace
Abstract: Recent advances in LLM-based agents have enabled code-driven 3D modeling. Existing benchmarks evaluate diverse modeling tasks using geometric, structural, and visual metrics. However, they primarily focus on individual task outcomes, leaving skill acquisition from feedback, cross-task transfer, and multi-skill composition largely unexplored. We introduce \textbf{EvoSkill3D}, a unified benchmark and recursive self-improvement framework for studying skill evolution in 3D coding agents. EvoSkill3D-Bench comprises 1,000 reconstruction tasks organized around five foundational modeling skills, including challenging multi-skill scenarios. By integrating skill-oriented task organization with ground-truth-based evaluation, it provides fine-grained geometric feedback to diagnose modeling deficiencies and guide skill refinement. Building on this design, we develop EvoSkill3D-RSI, an Actor--Evaluator--Evolver framework that enables agents to learn from experience and accumulate reusable skills across tasks. These skills are maintained in a hierarchical Library--Tree--Graph structure to support skill organization, reuse, and cross-skill interaction. To assess these capabilities, EvoSkill3D-Bench further establishes evaluation protocols for skill acquisition, cross-task transfer, and multi-skill composition. Together, EvoSkill3D provides a unified testbed for evaluating and advancing self-improving 3D coding agents.
