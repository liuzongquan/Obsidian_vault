---
title: "ProgramDistill: From Interactive Web Apps to Verifiable Reference-Guided SWE Tasks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.18805"
tags: ["ProgramDistill", "编码Agent基准", "GPT-6 Astra"]
---

# ProgramDistill: From Interactive Web Apps to Verifiable Reference-Guided SWE Tasks

发布ProgramDistill基准，从参考Web应用挖掘1975个可重放行为构建4063个任务，GPT-6 Astra完整重建成功率49.2%。

[阅读原文](https://arxiv.org/abs/2609.18805)

## 内容

arXiv:2609.18805v2 Announce Type: replace-cross
Abstract: Coding agents are typically evaluated with desired behavior specified through issues or instructions. In practical web development, however, agents may need to infer behavior from working software and implement it in an incomplete application. We introduce ProgramDistill, a benchmark evaluating coding agents on features discovered through interaction with fully functional reference applications. We build ProgramDistill by factorizing applications into features of different granularities, each associated with replayable behaviors executable via its gold patch. Our pipeline, mine-craft-patch, discovers 1,975 replay-verified behaviors across 26 applications and constructs 4,063 tasks without human intervention. Across nine frontier coding agents, GPT-6 Astra and Claude Opus 5 achieve 49.2% and 28.8% success on cumulative workflows in full-application reconstruction. In partial-application reconstruction, success falls from 100% to 64.0% and from 96% to 32% as restoration depth increases from 1 to 8. ProgramDistill thus provides a scalable benchmark with controlled difficulty for evaluating and diagnosing coding agents, and a natural basis for future curriculum-based training.
