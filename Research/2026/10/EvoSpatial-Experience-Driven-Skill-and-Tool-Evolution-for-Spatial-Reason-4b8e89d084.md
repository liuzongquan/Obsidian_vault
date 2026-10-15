---
title: "EvoSpatial: Experience-Driven Skill and Tool Evolution for Spatial Reasoning Agents"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16679"
tags: ["EvoSpatial", "技能演化", "空间推理智能体"]
---

# EvoSpatial: Experience-Driven Skill and Tool Evolution for Spatial Reasoning Agents

提出EvoSpatial，通过更新技能与工具库从执行经验中演化，在20个基准上平均63.9分、较SpatialClaw高4.0个百分点。

[阅读原文](https://arxiv.org/abs/2610.16679)

## 内容

arXiv:2610.16679v2 Announce Type: replace
Abstract: Spatial reasoning agents can inspect tool outputs and repair errors, but reusing these lessons requires preserving both the computation and the conditions that make it valid. We introduce EvoSpatial, a framework that learns from execution experience by updating a library of linked skills and tools. Skills describe procedures, geometric assumptions, and verification steps; tools implement the operations those procedures require. When solving a task, the agent retrieves relevant skills and synthesizes reusable computational functions if existing tools are insufficient. After each task, execution feedback and evidence checks guide skill revision and tool consolidation, without ground-truth answers or benchmark scores. Across 20 benchmarks, EvoSpatial averages 63.9, 4.0 percentage points above the average reported by SpatialClaw. The evolved library also improves held-out and cross-benchmark performance when updates are disabled, and trajectories generated with evolved skills improve supervised fine-tuning, even without external skills at evaluation. Keeping checked procedures on record, together with the tools that support them, lets an agent carry spatial reasoning experience from one task to the next.
