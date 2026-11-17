---
title: "Dynamic Shaping: Acquiring Interfaces and Constructing Execution over Frozen Pretrained Components"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20573"
tags: ["动态整形", "冻结预训练", "ViZDoom"]
---

# Dynamic Shaping: Acquiring Interfaces and Constructing Execution over Frozen Pretrained Components

提出Dynamic Shaping方法，在冻结预训练组件上学习接口与重绑定，ViZDoom任务成功对从86/300提升至295/300。

[阅读原文](https://arxiv.org/abs/2611.20573)

## 内容

arXiv:2611.20573v1 Announce Type: new
Abstract: We introduce Dynamic Shaping, a method for constructing executable neural arrangements through acquired response and partial-derivative interfaces over frozen pretrained components. The method learns local descriptions of available computation, ranks component rebindings using task-gradient alignment, transports the current interface across a rebinding, and retains changes through behavioral feedback. Continuous interface acquisition uses proximal policy optimization; the source coefficients remain fixed. We derive an exact identity relating transport error in component responses and partials to changes in action logits and their sensitivities. A pixels-only ViZDoom Basic study evaluates first task acquisition without a competent reference controller, demonstrations or intact response targets. Across three initializations and 100 shared held-out game seeds, initial arrangements succeed on 86/300 controller/episode pairs; joint interface-and-binding construction succeeds on 295/300. Fixed-binding interface acquisition also reaches 295/300. Each policy executes four source fragments, with 110 acquired interface values and fixed random visual and action projections. The artifact includes all candidate trials, interventions and costs; all 1,200 recorded initial/retained outcomes replay exactly. The contribution is an explicit profile, rebind, transport and retain procedure and a reproducible reference-free acquisition case over frozen pretrained computation.
