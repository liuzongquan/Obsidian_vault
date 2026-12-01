---
title: "LookAheadOPD: Progress-Guided On-Policy Distillation for Agentic Tasks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38242"
tags: ["LookAheadOPD", "在线蒸馏", "Agentic任务"]
---

# LookAheadOPD: Progress-Guided On-Policy Distillation for Agentic Tasks

提出LookAheadOPD，用短程任务进展自适应加权教师监督，4B学生超过30B教师。

[阅读原文](https://arxiv.org/abs/2611.38242)

## 内容

arXiv:2611.38242v1 Announce Type: new
Abstract: On-policy distillation (OPD) has emerged as an effective approach for transferring the capabilities of large language models to smaller students by providing dense token-level supervision on student-generated trajectories. However, in multi-turn agentic tasks, not all decisions are equally consequential, and the teacher's preferred action may not always lead to better task progress. Existing OPD methods largely rely on token-level distributional differences or teacher interventions without explicitly evaluating the downstream consequences of competing actions. We propose LookAheadOPD, a simple framework that selectively adjusts distillation strength based on short-horizon task progress. Our method first identifies decision points where the teacher and student disagree on environment-level actions, then performs short-horizon lookahead along their respective continuations to assess the utility of teacher supervision. The resulting progress estimates are used to adaptively weight the distillation objective. We evaluate LookAheadOPD on three multi-turn agentic benchmarks, ALFWorld, ScienceWorld, and WebShop, using multiple teacher-student model configurations. LookAheadOPD consistently outperforms existing OPD baselines in most experiments, with the 4B student achieving better performance than its 30B teacher. Our results highlight the value of assessing downstream task progress when allocating teacher supervision in agentic on-policy distillation.
