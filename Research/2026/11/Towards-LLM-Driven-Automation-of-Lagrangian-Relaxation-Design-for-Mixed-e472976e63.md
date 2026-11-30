---
title: "Towards LLM-Driven Automation of Lagrangian Relaxation Design for Mixed-Integer Linear Programs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37386"
tags: ["AutoLR", "拉格朗日松弛", "MILP"]
---

# Towards LLM-Driven Automation of Lagrangian Relaxation Design for Mixed-Integer Linear Programs

AutoLR让LLM智能体评分拉格朗日松弛并生成原始启发式，在20个MILP基准上三次数内超越随机与专家基线。

[阅读原文](https://arxiv.org/abs/2611.37386)

## 内容

arXiv:2611.37386v1 Announce Type: cross
Abstract: Lagrangian relaxation (LR) exploits the structure of mixed-integer linear programs (MILPs), but choosing constraints to dualize and designing primal heuristics require problem- specific expertise. Existing automated methods rely on matrix structure and problem-independent rules rather than the algebraic formulation. Large language models (LLMs), by contrast, can reason over both formulations and solver feedback. We present AutoLR, a computational laboratory where LLM agents score relaxations via Dual AUC and generate solver-free primal recovery and improvement programs. Across twenty MILP benchmarks, ten from published LR studies and ten held-out, initial LLM proposals surpass random, expert, and structure-detection baselines within three evaluations and capture most relaxation gains. Generated heuristics restore feasibility on every call across all viable benchmarks, whereas generic heuristics often fail. Lagrangian dual information offers selective, problem-dependent improvements. Together, AutoLR and its benchmark suite provide a controlled testbed for integrating LLMs into Lagrangian relaxation.
