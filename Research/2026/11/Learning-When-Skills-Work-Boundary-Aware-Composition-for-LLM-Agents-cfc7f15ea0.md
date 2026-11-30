---
title: "Learning When Skills Work: Boundary-Aware Composition for LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36142"
tags: ["HBT", "技能组合", "Agent"]
---

# Learning When Skills Work: Boundary-Aware Composition for LLM Agents

论文提出基于历史的技能组合框架HBT，从优化历史提炼行为适用条件并选择性激活，在多个基准与优化器上优于单一最优技能和现有组合基线。

[阅读原文](https://arxiv.org/abs/2611.36142)

## 内容

arXiv:2611.36142v1 Announce Type: new
Abstract: Skill optimization enhances agent capabilities by iteratively refining reusable skill instructions from execution feedback. Guided by distinct strategies and priorities, different optimization methods yield specialized skills that each excel at specific behaviors. Skill composition has therefore been explored to consolidate these skills into a unified one. However, existing composition approaches suffer from three critical problems: instruction conflicts, behavioral granularity mismatches, and context-insensitive behavior transfer. To resolve these problems, we propose History-Based Behavior Transfer (HBT), a framework for conditional skill composition. First, HBT selects a main skill from a set of candidate optimized skills to establish a coherent structural foundation. Second, it isolates behavioral differences from the remaining optimized skills and links them to task-level gains and regressions in their optimization histories. Finally, by contrasting these beneficial and detrimental outcomes, HBT infers explicit applicability conditions for each candidate behavior and integrates the resulting condition-behavior pairs into the main skill for selective activation. Extensive evaluations across diverse benchmarks and skill optimizers demonstrate that HBT consistently outperforms both the best single optimized skills and existing composition baselines. Further ablations on historical evidence and conditional gating confirm the effectiveness of HBT in achieving reliable skill composition.
