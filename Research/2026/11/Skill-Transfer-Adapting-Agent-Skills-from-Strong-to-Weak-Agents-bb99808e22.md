---
title: "Skill Transfer: Adapting Agent Skills from Strong to Weak Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18624"
tags: ["技能迁移", "Agent技能", "强弱模型"]
---

# Skill Transfer: Adapting Agent Skills from Strong to Weak Agents

论文提出Skill Transfer，将强Agent技能适配给弱Agent，通过执行结构对齐和诊断-修补循环提升通过率。

[阅读原文](https://arxiv.org/abs/2611.18624)

## 内容

arXiv:2611.18624v1 Announce Type: new
Abstract: Agent skills are modular bundles of instructions, code, and resources that an agent loads on demand, increasingly authored and validated on frontier models and shared as an open standard. The same skill behaves differently across models: a strong model turns it into a large performance gain, while a weak model realizes little of that gain and sometimes does worse than with no skill at all. Cost and resource constraints, however, often restrict real deployments to exactly these weaker agents. We hypothesize that the strong model silently supplies procedural steps the skill leaves implicit, which the weak model omits, and formalize closing this gap as \emph{Skill Transfer}: holding the skill's capability ceiling and the model's parameters fixed, we adapt the skill so a specific weak agent can execute it well. Our method abstracts strong and weak trajectories into typed execution structures, localizes their structural divergence with a graph edit distance (GED), and repairs the skill through an iterative diagnoser-patcher loop. Across three benchmarks and two model families, Skill Transfer raises pass rate over the unmodified skill significantly and well over other skill-evolution baselines. The adapted skill also improves the strong agent it was never adapted for, and transfers out of distribution to a structurally related, unseen task. Code is available at https://github.com/Yifan-Lan/Skill-Transfer
