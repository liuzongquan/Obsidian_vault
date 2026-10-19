---
title: "Algorithmic Primitives of Theory of Mind Benchmarks"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.17819"
tags: ["PDDL-Mind", "心智理论", "状态追踪"]
---

# Algorithmic Primitives of Theory of Mind Benchmarks

PDDL-Mind用规划语言显式重建心智理论基准的状态转移算法，表明基准难度主要来自解析与状态追踪而非信念推理。

[阅读原文](https://arxiv.org/abs/2604.17819)

## 内容

arXiv:2604.17819v2 Announce Type: replace
Abstract: Do Theory of Mind (ToM) benchmarks really test theory of mind, or are they actually testing parsing and algorithmic state tracking? While benchmarks vary modality and dialogue length, this paper finds that they re-encode the same few state transition algorithms. We create PDDL-Mind, a neuro-symbolic approach that recovers such algorithms and upstream inductive biases of ToM benchmarks explicitly by parsing narratives into the Planning Domain Definition Language (PDDL) and executes candidate actions against a predefined set of update algorithms. Doing so provides program-verified state traces to the model. We use our method's performance gain to audit how much of a benchmark's difficulty our inductive bias absorbs. Across MMToM, MuMA, and FanToM, outsourcing parsing to programs alone brings performance close to strong agentic pipelines, while outsourcing state tracking to PDDL moves GPT-4o to close-to-human performance. We demonstrate that complex ToM benchmarks primarily punishes Large Language Models' unreliable implicit implementation of state tracking and parsing algorithms rather than limitations in belief and counterfactual reasoning.
