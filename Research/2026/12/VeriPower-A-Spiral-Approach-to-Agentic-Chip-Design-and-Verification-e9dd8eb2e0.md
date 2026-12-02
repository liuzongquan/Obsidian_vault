---
title: "VeriPower: A Spiral Approach to Agentic Chip Design and Verification"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01084"
tags: ["VeriPower", "芯片验证", "编码智能体"]
---

# VeriPower: A Spiral Approach to Agentic Chip Design and Verification

提出螺旋式芯片前端开发方法VeriPower，智能体在两个任务上通过全部验收，单跑时为零。

[阅读原文](https://arxiv.org/abs/2612.01084)

## 内容

arXiv:2612.01084v1 Announce Type: cross
Abstract: We introduce VeriPower, a chip front-end development method for coding agents, implemented as a plugin for general-purpose agent harnesses. Based on a formal model and analysis of chip front-end development, VeriPower takes a spiral approach in which design and checking evolve together across iterations under shared requirements. Domain-specific skills guide technical work in design, verification, and PPA (power, performance, and area) evaluation. They support design refinement through early checking feedback grounded in the original requirements and guide revisions through diagnosis and change-impact assessment. The workflow engine coordinates affected work through artifact dependencies and maintains the correspondence between checking conclusions and current artifacts, supporting subsequent iterations and completion assessment for the current delivery. We evaluate VeriPower on three tasks: the Transformer inference core gateGPT, the FlashAttention core FSA, and the Coral-NPU processor subsystem. The coding agent passes full acceptance on two tasks with VeriPower, compared with none when running alone. On Coral-NPU, neither configuration passes full acceptance, but the agent passes 12 of 19 independent functional checks with VeriPower, compared with 6 alone. Code is available at https://github.com/chipweaver/veripower.
