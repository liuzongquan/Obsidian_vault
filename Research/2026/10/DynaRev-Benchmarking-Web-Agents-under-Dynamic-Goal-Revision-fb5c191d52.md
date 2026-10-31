---
title: "DynaRev: Benchmarking Web Agents under Dynamic Goal Revision"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.40133"
tags: ["DynaRev", "Web Agent", "目标修订"]
---

# DynaRev: Benchmarking Web Agents under Dynamic Goal Revision

发布DynaRev基准，含181个任务，评估Web智能体在任务执行中动态修订目标时的适应能力。

[阅读原文](https://arxiv.org/abs/2610.40133)

## 内容

arXiv:2610.40133v1 Announce Type: new
Abstract: Web agents are typically evaluated with goals fully specified before execution and fixed thereafter, whereas real users often revise their requirements during interaction. To study such interactions, we introduce DynaRev, a benchmark of 181 tasks to evaluate web agents under dynamic goal revision. DynaRev uses semantic milestones to deliver revisions at task-defined stages, covers additive revisions, unconditional overrides, and runtime-conditioned overrides, and evaluates correctness, responsiveness, and efficiency through trajectory-grounded evaluation. Five-model evaluations show that agents often satisfy only part of the task requirements, with performance varying across task sources, revision types, and models. Further analyses reveal varied milestone timing, mixed effects of dynamic delivery, and contrasting revision-handling outcomes, with gains from instruction rewriting while preserving browser state and losses from browser resets. DynaRev provides a testbed for studying how web agents adapt to evolving user goals. The code and data are available at https://github.com/zsq259/DynaRev.
